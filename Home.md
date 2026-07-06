# Qpedia

**Drop documents in. The model writes the wiki. Ask anything.**

Qpedia is an LLM-powered knowledge base that implements Karpathy's "LLM
wiki" idea: an LLM ingests each uploaded document **once** and writes a
structured wiki of linked Markdown pages. The wiki **is** the semantic
layer — queries hit the already-distilled wiki, not raw chunks.

This is the documentation wiki for the open-source engine
([`qern-net/qpedia`](https://github.com/qern-net/qpedia), Apache-2.0).

> ☁️ **Don't want to run it yourself?** [Qpedia Cloud](https://qpedia.qern.net)
> is the managed, hosted version — connect Google Drive, SharePoint, or
> Confluence and get a living wiki in minutes.

---

## Why it's different

- **The wiki compounds.** Each new source can touch many existing pages —
  cross-references, syntheses, corrections — maintained in place by the
  model. Knowledge accumulates instead of being rediscovered per query.
- **It's human-inspectable.** Pages are Markdown files in a real git repo.
  Browse, diff, blame, `git clone`. No lock-in on the artifact.
- **Synthesis is paid once, not per query.** Cost scales with ingestion,
  not usage. Predictable LLM bills.
- **It's a platform, not a silo.** Other applications build on Qpedia over a
  versioned `/api/v1` contract and an `ExternalAuthProvider` extension point —
  see [[Integration]].
- **It's a platform, not a silo.** Other applications build on Qpedia over a
  versioned `/api/v1` contract and an `ExternalAuthProvider` extension point —
  see [[Integration]].

## How it works

```
Upload → Extract → Classify → Distill (agent) → Validate → Commit → Embed → Done
```

Queries run through an agentic chat retriever: hybrid search (BM25 +
vector in one SQL statement) → graph-walk over `[[wikilinks]]` →
streaming answer with inline citations.

## Start here

- **[[Architecture]]** — the two-container design, Postgres schema, RLS, hybrid search
- **[[Ingest Pipeline]]** — the state machine from upload to embedded
- **[[Configuration]]** — every environment variable
- **[[Self Hosting]]** — run the engine from source

## Going deeper

- **[[Retrieval]]** — hybrid search, RRF fusion, cross-encoder reranking
- **[[Extraction]]** — PDF / DOCX / HTML / OCR / archives / media
- **[[Models]]** — the embedder, reranker, and (local) LLM
- **[[Storage Model]]** — serve-to vs index-in-place; connectors as the primary path
- **[[Authentication]]** — Firebase federation, dev mode, workspaces
- **[[Integration]]** — build on Qpedia: the `/api/v1` contract, `AppBuilder` overlay, and M2M auth
- **[[Connectors]]** — Confluence and the connector extension points
- **[[Retrieval Benchmark]]** — the corpus + queries we tune ranking against
- **[[Roadmap]]** — what's shipped and what's next

---

_See also the [Architecture reference (`DESIGN.md`)](https://github.com/qern-net/qpedia/blob/main/DESIGN.md) and [Agent reference (`AGENTS.md`)](https://github.com/qern-net/qpedia/blob/main/AGENTS.md) in the repo._
