# Retrieval Benchmark

A fixed corpus + labeled query set so every change to ranking ([[Retrieval]])
can be **measured**, not guessed. If you touch the hybrid query, RRF
constant, reranker, or tsvector config, you run this first and compare the
numbers.

> Rule: **no ranking change merges without a before/after run of this
> benchmark.** Hybrid retrieval is a distribution-level win, not a
> guaranteed per-query win — the only way to know a change helped is to
> measure it on a representative set.

## What it measures

For each query we know the **relevant page(s)** (the "qrels"). We run the
retriever, take the ranked list, and compute standard IR metrics:

| Metric | Question it answers |
|---|---|
| **Recall@K** | Did the right page make the top K at all? |
| **MRR** | How high was the *first* relevant page? (1/rank) |
| **nDCG@10** | Are the relevant pages ranked near the top, graded by relevance? |
| **Exact@1** | For identifier queries: is the *exact* page rank 1? |

We report each metric per **query category** (semantic / exact-match /
hybrid), because the whole point is that different methods win different
categories. A change that helps hybrid queries but wrecks exact-match
queries is a regression, and a single global average would hide it.

## Query categories (from the failure analysis)

- **Semantic** — concept questions, no shared vocabulary required.
  Vector search should carry these.
- **Exact-match** — a pasted identifier / code / version. Lexical (BM25)
  should carry these; embeddings can actively mislead.
- **Hybrid** — semantic intent + a distinguishing token (the majority of
  real queries). Needs both signals fused.

## Corpus design

The corpus deliberately plants **near-duplicate distractors** — pages
that differ by one operationally critical token — because that is exactly
where vector-only ranking fails:

- `enable` vs `disable` of the same feature flag
- `ERR_*_TIMEOUT` vs `ERR_*_REJECTED` vs `ERR_*_UNAUTHORIZED`
- `rollback` vs `rollout`, `v3.2` vs `v3.1`
- two pages on the same concept, one current and one deprecated

A ranker that can't separate these will score well on easy queries and
fail the ones that matter.

### Sample corpus (`bench/corpus/*.md`)

Each file is a normal Qpedia wiki page (YAML frontmatter + body), so the
benchmark ingests through the real pipeline.

| Path | Gist | Distractor of |
|---|---|---|
| `runbooks/payment-v2-enforce-enable.md` | Enable the `payment_v2_enforce` flag in prod | — |
| `runbooks/payment-v2-enforce-disable.md` | Disable the `payment_v2_enforce` flag in prod | enable ↔ disable |
| `runbooks/err-payment-gateway-timeout.md` | Resolve `ERR_PAYMENT_GATEWAY_TIMEOUT` | — |
| `runbooks/err-payment-gateway-rejected.md` | Resolve `ERR_PAYMENT_GATEWAY_REJECTED` | sibling error code |
| `runbooks/err-payment-gateway-unauthorized.md` | Resolve `ERR_PAYMENT_GATEWAY_UNAUTHORIZED` | sibling error code |
| `runbooks/rollback-v3-2.md` | Roll **back** the v3.2 deployment | rollback ↔ rollout |
| `runbooks/rollout-v3-2.md` | Roll **out** the v3.2 deployment | rollback ↔ rollout |
| `runbooks/rollback-v3-1.md` | Roll back the v3.1 deployment | version v3.2 ↔ v3.1 |
| `concepts/disaster-recovery.md` | Region failover, active-active, DR strategy | — |
| `concepts/failover-runbook.md` | Operational steps when a region goes offline | — |
| `concepts/oauth-token-refresh.md` | Token refresh + expiration handling in auth | — |
| `concepts/oauth-flow-design.md` | OAuth authorization-code flow design | semantic neighbor |
| `concepts/session-rotation.md` | System token rotation runbook | lexical neighbor of "token" |
| `entities/bge-small.md` | The embedding model Qpedia uses | — |
| `entities/bge-reranker.md` | The cross-encoder reranker Qpedia uses | — |
| ... | grow to ~50–100 pages over real ingested content | — |

### Sample query set (`bench/queries.jsonl`)

One JSON object per line: the query, its category, and the set of
acceptable relevant pages with graded relevance (`2` = the exact answer,
`1` = acceptable supporting context, used by nDCG).

```jsonl
{"id":"q1","category":"hybrid","query":"runbook to enable the payment_v2_enforce feature flag in production","qrels":{"runbooks/payment-v2-enforce-enable.md":2}}
{"id":"q2","category":"exact","query":"ERR_PAYMENT_GATEWAY_TIMEOUT","qrels":{"runbooks/err-payment-gateway-timeout.md":2}}
{"id":"q3","category":"hybrid","query":"rollback runbook for v3.2 deployment","qrels":{"runbooks/rollback-v3-2.md":2,"runbooks/rollback-v3-1.md":1}}
{"id":"q4","category":"semantic","query":"what's our protocol when a region goes offline?","qrels":{"concepts/failover-runbook.md":2,"concepts/disaster-recovery.md":2}}
{"id":"q5","category":"semantic","query":"how does our auth system handle expired tokens?","qrels":{"concepts/oauth-token-refresh.md":2,"concepts/oauth-flow-design.md":1}}
{"id":"q6","category":"hybrid","query":"how do I turn off payment_v2_enforce","qrels":{"runbooks/payment-v2-enforce-disable.md":2}}
{"id":"q7","category":"exact","query":"ERR_PAYMENT_GATEWAY_REJECTED","qrels":{"runbooks/err-payment-gateway-rejected.md":2}}
{"id":"q8","category":"hybrid","query":"roll out v3.2 not roll back","qrels":{"runbooks/rollout-v3-2.md":2}}
```

The two flag queries (`q1` enable / `q6` disable) and the three error
codes are the acid test: a ranker that returns the wrong sibling scores
`Exact@1 = 0` even if Recall@10 looks fine.

## How a run works

1. Spin up a throwaway Postgres (pgvector) — the CI service container
   works (see [[Architecture]] / the `migrate` CI job).
2. Ingest `bench/corpus/` into a `bench` tenant through the normal
   pipeline (extract → embed → upsert), so the index is built exactly as
   production builds it.
3. For each query in `bench/queries.jsonl`, call the retriever and capture
   the ranked paths.
4. Compute Recall@K, MRR, nDCG@10, Exact@1 — overall and **per category**.
5. Emit a JSON report and a one-line summary with non-zero exit on
   regression against a stored baseline.

### Proposed layout

```
bench/
├─ corpus/            # the wiki pages above (committed)
├─ queries.jsonl      # labeled queries + qrels (committed)
├─ baseline.json      # last accepted metric scores (committed)
└─ run.(rs|sh)        # builds the index, runs queries, prints metrics
```

A natural home is a `qpedia-bench` test/example in the workspace, reusing
`qpedia-pg-store` + `qpedia-embed` + `qpedia-retriever` directly so it
exercises the real ranking path, not a reimplementation.

### Report shape

```json
{
  "generated_at": "2026-06-03T...",
  "config": { "rrf_k": 60, "reranker": "bge-reranker-v2-m3", "alpha": null },
  "overall": { "recall@10": 0.94, "mrr": 0.81, "ndcg@10": 0.88, "exact@1": 0.75 },
  "by_category": {
    "semantic": { "ndcg@10": 0.91, "mrr": 0.86 },
    "exact":    { "exact@1": 0.83, "mrr": 0.83 },
    "hybrid":   { "ndcg@10": 0.84, "exact@1": 0.71 }
  },
  "regressions": []
}
```

## Using it to tune

| Change | Watch |
|---|---|
| Weighted-sum → RRF | `exact@1` and hybrid `ndcg@10` should rise sharply |
| `QPEDIA_RRF_K` lower (20–30) | exact-match precision up; check recall didn't drop |
| `QPEDIA_RRF_K` higher (80–100) | consensus/recall up; check exact-match didn't soften |
| Add `bge-reranker-v2-m3` | overall `ndcg@10` and hybrid `exact@1` up |
| `simple` tsvector for identifiers | exact-match category up |

Commit `baseline.json` whenever an improvement is accepted, so the next
change is measured against the new bar.

## Status

🟢 Spec defined here. Next: commit `bench/corpus` + `bench/queries.jsonl`,
implement `bench/run`, wire it as a non-blocking CI job (informational at
first, gating once the baseline stabilizes). See [[Retrieval]] for the
ranking changes it will measure and [[Roadmap]].
