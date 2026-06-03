# Connectors

Connectors pull documents from external systems on a schedule, feeding
them into the same [[Ingest Pipeline]] as uploads. They are configured via
the `connectors` table; a scheduler enqueues `sync` jobs every N minutes.

## Status

| Connector | Status | Repo |
|---|---|---|
| Confluence Cloud | Implemented | OSS engine |
| Google Drive | Extension points wired | OSS engine |
| SharePoint Online + OneDrive | Planned | Managed offering |
| GitHub | Planned | OSS engine |
| Slack | Planned | Managed offering |
| Jira | Planned | Managed offering |

Confluence uses an API token stored in the connector config — the pattern
for self-hosters who don't run SSO.

## The connector trait

A connector enumerates changed documents and downloads their bytes:

- `list_changed(cursor)` → the documents added/changed since the cursor,
  each carrying a `remote_id` and `modified_at`.
- `download(remote_id)` → the raw bytes.

The sync handler hashes the bytes (SHA-256 dedup), mints a slug, inserts a
source, and enqueues ingest — identical to an upload once landed. See
[[Storage Model]] for the planned origin-linkage work that lets sync
become incremental and propagate deletions.

## SSO-aligned connectors (design direction)

Rather than each connector carrying its own ad-hoc OAuth setup, the design
direction is for connectors to ride on the user's SSO identity:

- **Org / admin scope.** When an admin sets up Google or Microsoft SSO,
  the same flow can optionally grant OAuth scopes for the corporate Drive
  or SharePoint — a single "connect" toggle, backed by the org's refresh
  token.
- **User scope.** A signed-in user can opt in to share their personal
  Drive; their session carries the additional scope, and their files
  appear as a folder visible only to them, under their own ACL.

This keeps one auth UX (set up SSO once; connectors become toggles) and
keeps tokens next to the session that granted them.

See the [[Roadmap]] for connector sequencing.
