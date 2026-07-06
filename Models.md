# Models

Qpedia uses three kinds of model: an **embedding model** for vectorization,
a **reranker** (cross-encoder) for final ranking, and an **LLM** for
classification, the ingest agent, chat synthesis, and image vision. The
embedder and reranker run locally and in-process; the LLM can too. All can
run fully on-prem.

## Embedding model (vectorization)

Embeddings are generated **locally** by `qpedia-embed` via
[fastembed-rs](https://github.com/Anush008/fastembed-rs) (ONNX Runtime) —
no API call, no data leaves the host. The model is downloaded from
HuggingFace into the cache directory on first use, then loaded from cache.

| Variable | Default | Purpose |
|---|---|---|
| `QPEDIA_EMBED_MODEL` | `bge-small-en-v1.5` | Embedding model |
| `QPEDIA_EMBED_CACHE_DIR` | `/data/models` | Download cache |

Supported models:

| Model name (aliases) | Dimensions | On-disk |
|---|---|---|
| `bge-small-en-v1.5` (`bge-small`) | 384 | ~130 MB |
| `bge-base-en-v1.5` (`bge-base`) | 768 | ~430 MB |

> **Switching dimensions needs a schema change.** The `wiki_pages.embedding`
> column is `vector(384)`, matching bge-small. Moving to bge-base (768) — or
> any non-384 model — requires altering that column (and its HNSW index) and
> re-embedding the corpus via the `reembed` admin job. The env var alone is
> not enough.
>
> **The embedder is English-only today.** Both supported models and the
> `tsvector` full-text config are English. Multilingual embedding (e.g.
> bge-m3) plus per-page language config is future work.

If the embedder can't initialize (no disk, download blocked), the app
degrades gracefully rather than crashing — affected pages simply aren't
indexed until it's available.

## Reranker (cross-encoder)

After hybrid search fuses the vector and lexical candidate lists (see
[[Retrieval]]), a **cross-encoder reranker** reorders the top candidates
for the final relevance gain. Unlike the bi-encoder embedder — which
encodes the query and each document independently — the cross-encoder
processes the query–document **pair jointly**, modeling token-level
interaction. That is why it consistently beats bi-encoders on relevance
benchmarks (BEIR), and why it's worth a forward pass per candidate over a
small post-fusion set.

| Property | Value |
|---|---|
| Model (default) | `jina-reranker-v2-base-multilingual` |
| Also selectable | `bge-reranker-v2-m3`, `bge-reranker-base`, `jina-reranker-v1-turbo-en` (via `QPEDIA_RERANK_MODEL`) |
| Runtime | local, in-process via fastembed-rs / ONNX Runtime |
| Multilingual | yes (matches the RTL / non-English content Qpedia ingests) |
| Cache | `QPEDIA_EMBED_CACHE_DIR` (downloaded on first use, like the embedder) |

The reranker is a **mandatory pipeline stage, not an optional sidecar** —
it ships inside the app image and is always on. It runs only on the ~30
candidates RRF produces (never as first-stage retrieval), then hands the
final top-K to the synthesis phase. No extra container, no GPU required
(GPU helps throughput but isn't needed for the small candidate set).

> **Model choice note.** The default is
> `jina-reranker-v2-base-multilingual`: a strong multilingual cross-encoder
> that packages as a single clean ONNX file, so it loads reliably
> in-process. `bge-reranker-v2-m3` is the strongest open BGE cross-encoder
> and is selectable, but its fastembed packaging splits weights into an
> external `model.onnx.data` file that the downloader doesn't fetch
> reliably — use it only if you pre-seed that file into the cache.

## LLM (inference)

The LLM provider is selected by `provider_from_env()` in `qpedia-llm`.
Detection order: explicit `QPEDIA_LLM_PROVIDER` → `ANTHROPIC_API_KEY` →
`OPENAI_API_KEY` → `OPENROUTER_API_KEY` → `GEMINI_API_KEY` → `QPEDIA_LLM_BASE_URL`.

| Provider | Selected by | Default model |
|---|---|---|
| `anthropic` | `ANTHROPIC_API_KEY` | `claude-haiku-4-5` |
| `openai` | `OPENAI_API_KEY` | `gpt-5.4-mini` |
| `openrouter` | `OPENROUTER_API_KEY` | `anthropic/claude-haiku-4-5` |
| `gemini` | `GEMINI_API_KEY` | `gemini-3.5-flash` |
| `openai-compatible` | `QPEDIA_LLM_BASE_URL` | `default` |

`gemini` talks to Google **natively** via Gemini's OpenAI-compatible endpoint
(reusing the same transport, no OpenRouter hop); set `GEMINI_BASE_URL` to
override the endpoint.

`QPEDIA_LLM_MODEL` overrides the model for any provider.

### Local / on-prem inference

The **`openai-compatible`** provider points at any server that speaks the
OpenAI chat-completions API — so local engines work directly:

```dotenv
# vLLM / Ollama / LM Studio / on-prem gateway
QPEDIA_LLM_BASE_URL=http://localhost:11434/v1   # e.g. Ollama
QPEDIA_LLM_API_KEY=                               # optional; many local servers ignore it
QPEDIA_LLM_MODEL=llama3.1:8b                      # whatever your server serves
```

`QPEDIA_LLM_PROVIDER` also accepts `vllm` and `ollama` as aliases for
`openai-compatible`.

### Fully air-gapped

Pair a **local LLM** (`openai-compatible`) with the **local embedder**
(fastembed, default) and **no document content leaves the host** — the
only network the engine needs is the one-time embedding-model download
(which you can pre-seed into `QPEDIA_EMBED_CACHE_DIR` for a true air-gap).

### No LLM configured

If no provider is configured, extraction and embedding still run, but the
classify and distill stages can't — affected sources are marked `Tainted`
(resumable) and listed in the Admin panel. Configure a provider and
re-enqueue to finish them.

## Vision (image OCR / description)

Image OCR and description reuse the LLM provider:

| Variable | Behavior |
|---|---|
| `QPEDIA_VISION_MODEL` | Explicit vision model (any provider) |
| `QPEDIA_VISION=0` | Disable image vision entirely |

For OpenAI / OpenRouter the current model is used automatically when it's
multimodal (`gpt-5.4-mini` and friends). Anthropic-direct and bare local
endpoints require an explicit `QPEDIA_VISION_MODEL` to opt in. On any
error, the image falls back to the metadata floor. See [[Extraction]].

See [[Configuration]] for the full environment-variable reference.
