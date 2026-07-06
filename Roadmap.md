# Roadmap

A distilled view of the engine roadmap. This wiki tracks the **open-source
engine**; the managed [Qpedia Cloud](https://qpedia.qern.net) offering
adds premium connectors, enterprise SSO (SAML/SCIM), compliance exports,
and hosted-LLM operations on top.

Legend: ✅ shipped · 🟢 in progress · ⚪ planned

## Shipped

- ✅ Postgres + pgvector storage with RLS tenant isolation
- ✅ Firebase Auth federation; dev mode; individual + invite-based org workspaces
- ✅ Ingest state machine with idempotent stages and a visible job queue
- ✅ Hybrid search: **RRF fusion** + a mandatory cross-encoder reranker (default `jina-reranker-v2-base-multilingual`) ([[Retrieval]])
- ✅ Agentic chat retriever (gather + streaming synthesis) with citations
- ✅ Lint pass: orphans, broken links, index drift, near-duplicates, contradictions
- ✅ Remove pipeline with full multi-store cleanup
- ✅ Extraction: PDF (+Marker OCR fallback), DOCX/PPTX/ODT, HTML distillation, image OCR/vision, zip expansion, media metadata
- ✅ Confluence connector + sync scheduler
- ✅ Multi-worker job runner, chat rate limiting, backup/restore scripts, migration CI
- ✅ Deeper wiki taxonomy; bulk folder upload; replace-in-place
- ✅ Retrieval benchmark (`qpedia-bench`): labeled corpus + queries, per-category metrics ([[Retrieval Benchmark]])
- ✅ External-app integration: versioned, frozen `/api/v1` contract + `ExternalAuthProvider` (M2M) extension point ([[Integration]])
- ✅ OpenTelemetry observability (OTLP export-only): HTTP / job / datastore spans, job + queue-depth + dependency metrics, `/api/v1/health` readiness
- ✅ Native Google Gemini provider ([[Models]]); per-tenant BYO LLM config (encrypted at rest)
- ✅ **Platform integration** — versioned `/api/v1` contract (frozen at v1) + `ExternalAuthProvider` machine-to-machine extension point ([[Integration]])
- ✅ **OpenTelemetry observability** (OTLP export-only): HTTP / job / datastore spans, job-outcome / queue-depth / dependency metrics, and a `GET /api/v1/health` readiness probe
- ✅ Per-tenant BYO LLM config (RLS-isolated, key encrypted at rest); native Google **Gemini** provider

## In progress

- 🟢 DNS-TXT + IdP-admin domain verification for org workspaces
- 🟢 Audio/video transcription sidecar
- 🟢 List pagination for very large corpora

## Planned

- ⚪ **Retrieval: `simple` tsvector** for verbatim identifier matching ([[Retrieval]])
- ⚪ **Retrieval benchmark in CI** — run `qpedia-bench` against the pgvector service container, gate on regression
- ⚪ Origin linkage on sources → incremental sync + deletion propagation ([[Storage Model]])
- ⚪ Blob-as-cache and a `localfs` zero-copy connector
- ⚪ Remote HTML / URL source (paste a URL → fetch → distill → ingest)
- ⚪ Google Drive and GitHub connectors ([[Connectors]])
- ⚪ Multi-language wiki (per-page tsvector config + multilingual embedder)
- ⚪ Native / non-Docker packaging (embedded Postgres + Marker)

See the [Architecture reference](https://github.com/qern-net/qpedia/blob/main/DESIGN.md)
and [CHANGELOG](https://github.com/qern-net/qpedia/blob/main/CHANGELOG.md)
in the repo for detail.
