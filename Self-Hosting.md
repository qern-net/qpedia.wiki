# Self Hosting

This repository is the **engine** — a Rust workspace. The production
container image and SvelteKit frontend are maintained in the deployment
overlay; for a one-command managed instance use
[Qpedia Cloud](https://qpedia.qern.net).

To run the engine from source you need a recent Rust toolchain and a
PostgreSQL 17 instance with the `pgvector` extension.

## 1. Start Postgres

The bundled `docker-compose.yml` brings up **only** Postgres + pgvector —
the engine's single external dependency:

```bash
docker compose up -d
```

(Or run any `pgvector/pgvector:pg17` instance and point `QPEDIA_DB_URL` at
it.)

## 2. Configure

```bash
cp .env.example .env
```

Set an LLM key (`OPENAI_API_KEY` or `ANTHROPIC_API_KEY`) and make sure
`QPEDIA_DB_URL` points at your Postgres (`sslmode=disable` for local). See
[[Configuration]] for the full variable list.

## 3. Run

```bash
cargo run -p qpedia-api
```

The API binds to `QPEDIA_BIND` (default `0.0.0.0:8080`). On first boot it
runs migrations — extensions, roles, tables, and RLS policies install in
one transaction, and a seeded `default` tenant lets dev mode work
immediately.

With no Firebase configured the server runs in dev mode (every request is
`dev:admin`). With no SPA build present it runs API-only; point
`QPEDIA_WEB_DIR` at a built frontend to serve a UI.

## Without an LLM

If no LLM provider is configured, the engine still extracts and stores
documents, but classify/distill can't run — affected sources are marked
`Tainted` (resumable) and listed in the Admin panel. Configure a provider
and re-enqueue to finish them. See [[Configuration]] for provider
auto-detection.

## Requirements

- A recent stable Rust toolchain.
- PostgreSQL 17 with `pgvector`.
- Outbound internet for the embedding model download on first run (cached
  under `QPEDIA_EMBED_CACHE_DIR`), and for whichever LLM provider you use.
- Optional: the Marker sidecar for scanned/complex PDFs (see
  [[Extraction]]).

See [[Backup and Restore]] for the backup story.
