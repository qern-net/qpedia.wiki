# Retrieval

How Qpedia turns a question into an answer, why the ranking is built the
way it is, and the staged plan to make it best-in-class. Companion to
[[Architecture]] (the hybrid-search SQL) and [[Models]] (embedder +
reranker).

## The two-phase retriever

Answering a chat question is two phases (see `qpedia-retriever`):

1. **Gather (agentic).** A bounded tool loop (`search_wiki`, `read_page`,
   `follow_links`, `done`) collects the most relevant wiki pages, walking
   `[[wikilinks]]` between them. ACL-filtered at every tool call.
2. **Synthesize (streaming).** The gathered pages are injected into a
   plain streaming completion; tokens stream out via SSE with inline
   citations back to the source documents.

Retrieval quality is decided in phase 1 — specifically in how
`search_wiki` ranks candidates. Everything below is about that ranking.

## Hybrid search: why both halves matter

Qpedia ranks with **two complementary signals** computed in Postgres:

- **Dense / vector** (`pgvector`, `embedding <=> query`) — finds
  *semantically* similar pages even when no words match. Great for
  conceptual questions ("what's our protocol when a region goes
  offline?").
- **Lexical / BM25-ish** (`tsvector`, `ts_rank_cd`) — matches *exact*
  tokens. Essential for identifiers: error codes, version numbers,
  feature-flag names, source ULIDs, product SKUs.

Neither alone is sufficient. Embeddings are **approximation engines**:
they find *similar*, not *identical*. When the distinguishing token is
small relative to the surrounding text — `enable` vs `disable`,
`ERR_..._TIMEOUT` vs `ERR_..._REJECTED`, `v3.2` vs `v3.1` — the embedding
collapses the distinction and can rank the wrong page first. Lexical
search is what breaks that tie. Most real queries are **hybrid**: a
semantic intent plus one or more exact tokens.

> Background reading: *Why Vector Search Alone Isn't Enough: Hybrid
> Retrieval for RAG* (InfoQ, Jun 2026). This page is Qpedia's response to
> that analysis.

## The fusion problem (and the fix)

Combining the two signals is the hard part, because their scales differ:

| Signal | Range | Typical magnitude |
|---|---|---|
| `1 - cosine_distance` | `[0, 1]` | 0.5 – 0.8 |
| `ts_rank_cd` | unbounded | 0.0x (tiny) |

**A naïve weighted sum is broken.** `alpha*cosine + (1-alpha)*ts_rank_cd`
adds two numbers that aren't on the same scale: the cosine term dominates
by 1–2 orders of magnitude, so the lexical signal becomes rounding noise
and the `alpha` knob doesn't mean what it claims. That is a *vector-only*
ranker wearing a hybrid costume — exactly the failure the InfoQ article
describes.

**The fix is Reciprocal Rank Fusion (RRF).** RRF ignores raw scores and
fuses on **rank position**:

```
RRF_score(d) = Σ_retrievers  1 / (k + rank_r(d))
```

- Each retriever (vector, lexical) produces its own ranked list.
- A document's fused score sums `1/(k+rank)` across the lists it appears
  in; `k` (default 60) smooths the decay.
- Documents **both** retrievers rank highly win — RRF rewards consensus.
- No score normalization, no per-query weight calibration.

Lowering `k` (≈20–30) sharpens precision (good for identifier-heavy
corpora); raising it (≈80–100) favors recall / consensus. Exposed as
`QPEDIA_RRF_K`.

## Reranking is a required stage, not an add-on

RRF produces a strong candidate set; a **cross-encoder reranker** then
reorders the top candidates for the final relevance gain. Unlike the
bi-encoder embedder (which encodes query and document independently), a
cross-encoder processes the query–document **pair jointly**, modeling
token-level interaction — which is why it consistently beats bi-encoders
on relevance benchmarks (BEIR).

Qpedia treats reranking as a **mandatory pipeline stage**, not an optional
sidecar:

- **Model:** `jina-reranker-v2-base-multilingual` (default) — a strong
  multilingual cross-encoder that packages as a single clean ONNX file, so
  it loads reliably in-process. `bge-reranker-v2-m3` (the strongest open
  BGE cross-encoder) is selectable via `QPEDIA_RERANK_MODEL` but its
  fastembed packaging needs an external `model.onnx.data` file that the
  downloader doesn't fetch reliably — use it only if pre-seeded.
- **Runtime:** in-process via fastembed-rs / ONNX Runtime — the same way
  the embedder runs. **No extra container, no sidecar.** It ships inside
  the app image and is always on.
- **Flow:** gather → RRF fuse → take top ~30 → rerank → keep top K → feed
  the synthesis phase.

The model is downloaded into `QPEDIA_EMBED_CACHE_DIR` on first use (like
the embedder). It costs a forward pass per candidate, which is why it runs
only on the small post-fusion set, never as first-stage retrieval.

## The full retrieval stack

```
query
  ├── vector search (pgvector HNSW)   → ranked list A
  └── lexical search (tsvector GIN)   → ranked list B
        │
        ▼   Reciprocal Rank Fusion (k = QPEDIA_RRF_K)
   fused candidate set  (top ~30)
        │
        ▼   cross-encoder rerank (jina-reranker-v2 multilingual, in-process)
   final top-K
        │
        ▼   gather agent → streaming synthesis (SSE + citations)
   answer
```

## Identifier matching

`websearch_to_tsquery('english', …)` stems and drops stop-words, which
mangles exact identifiers (`payment_v2_enforce`, `v3.2`, `ERR_...`). For
identifier-heavy corpora, a `simple`-config tsvector (no stemming)
alongside the `english` one preserves verbatim tokens. Tracked on the
[[Roadmap]]. Note the embedder + default tsvector are English-only today;
multilingual ranking is future work.

## Measure before you tune

**Every ranking change must be validated against the
[[Retrieval Benchmark]] before shipping.** Hybrid retrieval is a
*distribution-level* improvement, not strictly better on every single
query (a pure-identifier paste can be cleaner under BM25 alone). The only
way to know a change helps *our* query distribution is to measure it.
Sequence: change ranking → run the benchmark → compare nDCG@10 / Recall@K
/ MRR before-and-after → tune `QPEDIA_RRF_K` → re-measure.

## Implementation status

| Stage | Status |
|---|---|
| Vector + lexical signals in one SQL query | ✅ shipped |
| RRF fusion (replaces the weighted sum) | ✅ shipped |
| `bge-reranker-v2-m3` cross-encoder stage | ✅ shipped (mandatory, in-process; default `jina-reranker-v2-base-multilingual`) |
| `QPEDIA_RRF_K` tuning knob | ✅ shipped |
| Retrieval benchmark (`qpedia-bench`) | ✅ shipped — corpus + queries + metrics |
| `simple` tsvector for verbatim identifiers | ⚪ planned |
| Benchmark wired into CI | ⚪ planned |
