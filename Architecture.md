# Architecture

Qpedia runs as **two containers**: the Rust `app` and PostgreSQL (with
pgvector). An optional third container — the Marker sidecar — handles
high-fidelity PDFs.

```
┌─────────────────────── app (Rust) ───────────────────────────┐
│  axum HTTP API · ingest workers · retriever · linter         │
│  git     — wiki markdown at /data/wiki (one repo per tenant)  │
│  /data/raw — uploaded docs + extracted text                  │
│  fastembed-rs (bge-small-en-v1.5) — local embeddings         │
│  tesseract + pdfium + pandoc — extraction                    │
└──────────────────────────────┬───────────────────────────────┘
                               │ sqlx (pooled, RLS-aware)
┌──────────────────────────────▼─── postgres + pgvector ──────┐
│  tenants · sources · jobs · sessions · audit · folder_acls  │
│  folders · connectors · wiki_pages (vector(384) + tsvector) │
└─────────────────────────────────────────────────────────────┘
```

## Two sources of truth

- **Git is the source of truth for wiki content.** Every page is a
  Markdown file with YAML frontmatter, committed to a per-tenant git repo
  at `/data/wiki/<tenant>/`.
- **Postgres is the source of truth for state** (jobs, sources, sessions,
  audit, ACLs) **and a derived index** for search. The `wiki_pages` table
  is rebuildable from git at any time via the `reembed` job.

Blobs (raw uploads + extracted text) live on the filesystem under
`/data/raw/<source_id>/`.

## Tenant isolation via Postgres RLS

Every tenant-scoped table has a `tenant_id` column and a row-level
security policy comparing it to `current_setting('qpedia.tenant', true)`.
On each request the app opens a transaction and runs
`set_config('qpedia.tenant', $tenant, true)` before any query — RLS then
auto-filters every read and write.

The app connects as a role **without** `BYPASSRLS`, so a forgotten
`SET LOCAL` fails **closed**: every policy returns no rows, and the bug
surfaces loudly instead of leaking across tenants.

```sql
CREATE POLICY tenant_isolation ON sources FOR ALL TO qpedia_app
    USING      (tenant_id = current_setting('qpedia.tenant', true))
    WITH CHECK (tenant_id = current_setting('qpedia.tenant', true));
```

## Hybrid search

Vector similarity and BM25-ish keyword ranking are combined in a single
parameterized SQL statement (default vector weight `ALPHA = 0.7`):

```sql
SELECT p.path, p.title, left(p.content, 200) AS snippet,
  ($alpha * (1 - (p.embedding <=> $vec))
   + (1 - $alpha) * ts_rank_cd(p.tsv, $q)) AS score
FROM wiki_pages p
WHERE p.embedding IS NOT NULL
ORDER BY score DESC
LIMIT $k;
```

- `embedding` is a `vector(384)` (bge-small-en-v1.5) indexed with HNSW.
- `tsv` is a generated `tsvector` (title weighted `A`, body `B`) indexed
  with GIN.
- RLS scopes results to the tenant — no `WHERE tenant_id` in the query.

> The weighted-sum blend shown above is the original implementation. It has
> been **replaced by Reciprocal Rank Fusion + a mandatory cross-encoder
> reranker** — see **[[Retrieval]]** for the current ranking stack and
> **[[Retrieval Benchmark]]** for how changes are measured.

## Observability

The engine is instrumented with OpenTelemetry and **exports OTLP** (traces,
metrics, logs) to a deployment-configured endpoint
(`OTEL_EXPORTER_OTLP_ENDPOINT`); unset means console-only, and no collector is
bundled. Each request opens an `HTTP_Span` continuing the inbound W3C trace
context; background jobs run under a `Job_Span` linked to the originating
request through the job payload; datastore calls emit spans carrying the
tenant. Metrics include `jobs.completed`, `jobs.queue.depth`, and
`dependency.up`. `GET /api/v1/health` is a readiness probe that checks backing
dependencies; `GET /api/v1/version` reports the engine version. See
[[Configuration]] for the telemetry environment variables.

## Identifiers

Internal primary keys are sequential integers. User-facing handles are
Wikipedia-style **slugs**, unique per tenant (`quarterly-revenue-model`),
collisions resolved by appending `-2`, `-3`, …. URLs never carry a numeric
id.

## Crate map

| Crate | Purpose |
|---|---|
| `qpedia-core` | Domain types: `Source`, `WikiPage`, `Job`, `Acl`, `Tenant`, IDs |
| `qpedia-pg-store` | All SQL; tenant isolation via `SET LOCAL` + RLS |
| `qpedia-store` | Filesystem: blob store + per-tenant git wiki repos |
| `qpedia-extract` | Text extraction: PDF, DOCX, HTML, plain text, OCR |
| `qpedia-llm` | LLM provider abstraction (Anthropic / OpenAI / OpenRouter / Gemini / OpenAI-compatible) |
| `qpedia-embed` | Local embeddings via fastembed-rs |
| `qpedia-ingest` | Ingest pipeline: state machine, agent loop, validator, job runner |
| `qpedia-retriever` | Query-time RAG: gather (agent) + synthesize (streaming) |
| `qpedia-lint` | Wiki health: orphans, broken links, duplicates, contradictions |
| `qpedia-connectors` | External sync: Confluence (impl), GDrive/SharePoint (stubs) |
| `qpedia-api` | axum HTTP server, SSE chat, static SPA serving |
| `qpedia-cli` | Admin CLI (stubs) |

See [[Ingest Pipeline]] for the per-document flow and [[Authentication]]
for the identity layer.
