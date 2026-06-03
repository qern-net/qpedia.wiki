# Ingest Pipeline

Every uploaded document moves through a state machine. Each transition is
**idempotent** — a worker crash at any point is safe; on restart the job
re-enters from the last recorded state.

```
Pending → Extracting → Extracted
                            ↓ (requires LLM)
                       Classifying → Classified
                                          ↓
                                   AgentDistilling → Committed
                                                          ↓
                                                     Embedding → Done

Any step → Failed (retried up to max_attempts, then Dead)
No LLM   → Tainted (resumable once an LLM is configured)
```

`Tainted` is **not** terminal — it is resumable. `Failed` is retried.
`Dead` is terminal. Tainted and failed sources are both visible in the
Admin panel.

## Stages

### Extract
Text is pulled from the raw upload. See [[Extraction]] for the per-format
strategy (PDF text layer + OCR fallback, DOCX/HTML via pandoc, etc.).

### Classify
One cheap LLM call produces `{doc_type, language, sensitivity, hints}`,
stored on the source row and fed to the agent as priors.

### Distill (agent)
A bounded tool-using LLM loop reads the source, searches the existing
wiki, and proposes new pages or patches to existing ones. Budgets are
hard-capped (turns, staged ops, bundle size). Nothing touches disk until
the validator approves the staged bundle.

The agent's tools: `search_wiki`, `list_pages`, `read_page`,
`read_source`, `propose_new`, `propose_patch`, `done`.

### Validate
Deterministic checks before any commit:
- Frontmatter present, with `title` + `kind` (system files exempt).
- Every `[[wikilink]]` resolves to an existing or newly-created page.
- Bundle within size caps.

System files exempt from frontmatter and wikilink checks: `index.md`,
`log.md`, `QPEDIA.md`, `_meta/*`.

### Commit
Git commit first (durable), then the `wiki_pages` upsert in Postgres
(derived: title, content, tags, source slugs, the 384-dim embedding, and
a generated tsvector). If the upsert fails, the job retries from
`Committed` — git is the source of truth and the index is rebuildable.

### Embed
Pages are embedded locally with fastembed-rs and upserted into the search
index.

## Idempotency rules

- Duplicate uploads are detected by SHA-256 before enqueueing.
- A page is never created without first checking it doesn't exist.
- Stable frontmatter IDs are injected if the agent omits them.
- Any new pipeline stage must be safe to re-enter after a crash.

## Remove pipeline

Deleting a source runs a complete, ordered cleanup: plan which pages
reference the source → delete pages whose only source it was → patch pages
that have other sources (strip the id) → update `index.md` → append to
`log.md` → one git commit → update the search index → delete blobs →
delete the DB row last. The pipeline is idempotent on retry.

## Jobs

All background work runs through a Postgres job queue (`jobs` table).
Workers claim via `UPDATE … FOR UPDATE SKIP LOCKED`, so multiple workers
never claim the same job. Job kinds: `ingest`, `remove`, `lint`,
`reembed`, `sync`. Nothing runs silently outside the queue.
