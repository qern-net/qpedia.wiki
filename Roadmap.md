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
- ✅ Hybrid search (vector + BM25-ish) in one SQL statement
- ✅ Agentic chat retriever (gather + streaming synthesis) with citations
- ✅ Lint pass: orphans, broken links, index drift, near-duplicates, contradictions
- ✅ Remove pipeline with full multi-store cleanup
- ✅ Extraction: PDF (+Marker OCR fallback), DOCX/PPTX/ODT, HTML distillation, image OCR/vision, zip expansion, media metadata
- ✅ Confluence connector + sync scheduler
- ✅ Multi-worker job runner, chat rate limiting, backup/restore scripts, migration CI
- ✅ Deeper wiki taxonomy; bulk folder upload; replace-in-place

## In progress

- 🟢 DNS-TXT + IdP-admin domain verification for org workspaces
- 🟢 Audio/video transcription sidecar
- 🟢 List pagination for very large corpora

## Planned

- ⚪ **Retrieval: RRF fusion** — replace the weighted-sum hybrid score with Reciprocal Rank Fusion ([[Retrieval]]); highest priority
- ⚪ **Retrieval: cross-encoder reranking** — mandatory `bge-reranker-v2-m3` stage, in-process ([[Models]])
- ⚪ **Retrieval: `simple` tsvector** for verbatim identifier matching
- ⚪ **Retrieval benchmark** — commit the corpus + query set and wire it to CI ([[Retrieval Benchmark]])
- ⚪ Origin linkage on sources → incremental sync + deletion propagation ([[Storage Model]])
- ⚪ Blob-as-cache and a `localfs` zero-copy connector
- ⚪ Remote HTML / URL source (paste a URL → fetch → distill → ingest)
- ⚪ Google Drive and GitHub connectors ([[Connectors]])
- ⚪ Multi-language wiki (per-page tsvector config + multilingual embedder)
- ⚪ OpenTelemetry export wiring
- ⚪ Native / non-Docker packaging (embedded Postgres + Marker)

See the [Architecture reference](https://github.com/qern-net/qpedia/blob/main/DESIGN.md)
and [CHANGELOG](https://github.com/qern-net/qpedia/blob/main/CHANGELOG.md)
in the repo for detail.
