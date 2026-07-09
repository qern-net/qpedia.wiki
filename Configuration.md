# Configuration

All configuration is via environment variables, loaded from `.env`. This
is the reference; the canonical template is
[`.env.example`](https://github.com/qern-net/qpedia/blob/main/.env.example)
in the repo.

## LLM provider

Auto-detected from whichever key is present; set `QPEDIA_LLM_PROVIDER` to
override. Detection order: explicit `QPEDIA_LLM_PROVIDER` → `ANTHROPIC_API_KEY`
→ `OPENAI_API_KEY` → `OPENROUTER_API_KEY` → `GEMINI_API_KEY` →
`QPEDIA_LLM_BASE_URL` (OpenAI-compatible). If none is set, classify/distill are skipped and
affected sources are marked `Tainted`. For the full picture — including
**local/on-prem inference** and **air-gapped** operation — see [[Models]].

| Variable | Purpose |
|---|---|
| `QPEDIA_LLM_PROVIDER` | `anthropic` / `openai` / `openrouter` / `openai-compatible` (aliases `vllm`, `ollama`) |
| `QPEDIA_LLM_MODEL` | Override the per-provider default model |
| `ANTHROPIC_API_KEY` | Anthropic direct |
| `OPENAI_API_KEY` | OpenAI direct |
| `OPENROUTER_API_KEY` | OpenRouter |
| `GEMINI_API_KEY` / `GEMINI_BASE_URL` | Google Gemini (native, via its OpenAI-compatible endpoint); base URL optional |
| `QPEDIA_LLM_BASE_URL` / `QPEDIA_LLM_API_KEY` | OpenAI-compatible endpoint (vLLM / Ollama / LM Studio) — fully local |

## Storage

| Variable | Default | Purpose |
|---|---|---|
| `QPEDIA_DATA_DIR` | `/data` | Root for blobs, wiki repos, model cache |
| `QPEDIA_DB_URL` | — | Postgres DSN |
| `QPEDIA_DB_PASSWORD` | `qpedia-dev` | Postgres password (single source of truth) |
| `QPEDIA_DB_MAX_CONN` | `16` | sqlx pool max connections |
| `QPEDIA_WIKI_AUTHOR_NAME` | `qpedia-bot` | Git commit author name |
| `QPEDIA_WIKI_AUTHOR_EMAIL` | `bot@qpedia.cloud` | Git commit author email |
| `QPEDIA_SECRET_KEY` | — | Master key (pgcrypto) encrypting per-tenant BYO LLM API keys at rest; only needed when tenants store their own keys |

## Embedding

| Variable | Default | Purpose |
|---|---|---|
| `QPEDIA_EMBED_MODEL` | `bge-small-en-v1.5` | Local embedding model (`bge-small` 384-dim or `bge-base` 768-dim) |
| `QPEDIA_EMBED_CACHE_DIR` | `/data/models` | Model download cache |

Embeddings run locally via fastembed-rs (no API). Note that switching to a
non-384-dim model requires a schema change to `wiki_pages.embedding` plus a
`reembed` — see [[Models]].

## Retrieval ranking

| Variable | Default | Purpose |
|---|---|---|
| `QPEDIA_RRF_K` | `60` | Reciprocal Rank Fusion rank-decay constant (clamped `1..=1000`); lower sharpens precision, higher favors recall |
| `QPEDIA_RERANK_MODEL` | `jina-reranker-v2-base-multilingual` | Cross-encoder reranker model (see [[Models]]) |

## Auth

| Variable | Default | Purpose |
|---|---|---|
| `QPEDIA_AUTH_MODE` | `dev` | `dev` / `firebase` / `oidc` |
| `QPEDIA_FIREBASE_PROJECT_ID` | — | Enables Firebase federation |
| `QPEDIA_DEV_TENANT` | `default` | Tenant for the dev-mode user |
| `QPEDIA_ADMIN_EMAILS` | — | Break-glass platform-admin allowlist |

See [[Authentication]] for the full model.

## Extraction (Marker + vision)

| Variable | Purpose |
|---|---|
| `QPEDIA_MARKER_URL` | Address of the Marker PDF sidecar |
| `QPEDIA_MARKER_PREFER` | `1` routes every PDF through Marker first |
| `QPEDIA_VISION` | `0` disables image OCR/vision |
| `QPEDIA_VISION_MODEL` | Override the vision model |

## HTTP, workers, limits

| Variable | Default | Purpose |
|---|---|---|
| `QPEDIA_BIND` | `0.0.0.0:8080` | Listen address |
| `QPEDIA_WEB_DIR` | — | Static SPA directory; API-only if unset/empty |
| `QPEDIA_WORKERS` | `1` | Concurrent ingest workers (clamped to 1–32) |
| `QPEDIA_CHAT_RPM` / `QPEDIA_CHAT_BURST` | `30` / `10` | Per-tenant chat rate limit |
| `RUST_LOG` | `qpedia=info,tower_http=info` | Log filter |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | — | OTLP endpoint for traces/metrics/logs; unset = console-only (no bundled collector) |
| `OTEL_EXPORTER_OTLP_HEADERS` | — | Headers for the OTLP endpoint (e.g. `Authorization=Basic …`) |
| `QPEDIA_TELEMETRY_ENABLED` | `1` | Set `0`/`false`/`off`/`no` to skip OTLP export even when an endpoint is set |
| `QPEDIA_QUEUE_DEPTH_SAMPLE_SECS` | `15` | Interval (seconds) for sampling the `jobs.queue.depth` gauge |
