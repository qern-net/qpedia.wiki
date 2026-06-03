# Storage Model

> How documents get into Qpedia, and what it keeps. Companion to
> [[Architecture]] and [[Connectors]].

## Two independent axes

The question "do documents need to be *served to* Qpedia, or can we *point
at a folder and index in place*?" splits into two independent axes:

| Axis | Options | Where the engine is today |
|---|---|---|
| **Trigger** | push (upload) ↔ pull (connector / watch) | both exist |
| **Ownership** | copy-and-own ↔ reference-and-cache | currently copy-and-own |

Point-at-a-folder ingestion already exists via connectors. The open design
question is the *ownership* axis.

## What's true today

- **Upload (push):** `POST /sources` → hash → store the original blob →
  insert the source row → enqueue ingest. The blob is the system of
  record.
- **Connector (pull):** the sync handler enumerates a remote folder,
  downloads each document's bytes, hashes, mints a slug, inserts a source,
  and stores the blob — i.e. pull-and-copy, identical to an upload once
  landed.
- **Derived artifacts** — the wiki pages, embeddings, and extracted text —
  are small, owned, and the actual value-add. They're kept regardless.

Because the derived artifacts are small and owned, the only thing a
"stop copying" change touches is the **raw original bytes**.

## The direction

1. **Keep upload.** It's the right onboarding / ad-hoc / self-hosted path.
2. **Make connectors the primary enterprise path.** Nobody hand-uploads
   50k files.
3. **Persist origin linkage** on sources (`origin`, `connector_id`,
   `remote_id`, `remote_version`) — additive and cheap. This unlocks
   precise incremental sync and deletion propagation, and is the
   prerequisite for ever dereferencing a remote original.
4. **Reframe blob storage as a cache** (not the system of record) for
   connector-sourced docs — serve from cache if present, else re-fetch.
   Extracted text is always kept, so re-OCR is avoided.
5. **A `localfs` zero-copy connector** for self-hosters: point Qpedia at a
   bind-mounted folder, index in place, serve originals straight from the
   mount.

## Honest framing

- The derived wiki is itself retained, transformed data — it summarizes
  and quotes sources, and embeddings encode them. The defensible claim is
  "we don't retain duplicate *originals* as a system of record," not "we
  never copy."
- **Source-ACL passthrough** (defer to Drive/SharePoint ACLs at query
  time) is a separate, hard problem — a derived page blends facts from
  many differently-permissioned sources. The engine keeps its own folder
  ACLs + tenant isolation; it does not promise source-ACL passthrough.

See the [[Roadmap]] for the staged plan.
