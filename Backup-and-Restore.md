# Backup and Restore

Git is the source of truth for wiki content; Postgres holds state and a
derived search index. Back up both, plus the raw blobs.

| Data | Method | Frequency |
|---|---|---|
| Postgres (jobs / sources / sessions / audit / ACLs / `wiki_pages`) | `pg_dump -Fc` | Hourly |
| `/data/wiki/<tenant>/.git` | `git bundle` per tenant | Daily |
| `/data/raw` | rsync | Continuous |

**Restore order:** raw → Postgres → wiki. The wiki repo is the source of
truth for page content; `wiki_pages` is a derived index — if it's lost,
trigger the `reembed` admin job to rebuild it from git.

## Scripts

The repo ships scripts that do this in dependency order:

```bash
# Back up Postgres (pg_dump -Fc), one git bundle per tenant wiki, and a
# tar of /data/raw — into ./backups/<timestamp>/
bash scripts/backup.sh

# Restore from a backup directory (DROPS + recreates the target DB).
bash scripts/restore.sh ./backups/<timestamp>
```

Both default to a `postgres` service and the `./data` directory; override
with `QPEDIA_DATA_DIR`, `QPEDIA_BACKUP_DIR`, or
`QPEDIA_PG_MODE=dsn QPEDIA_DB_URL=…` for a direct connection. See the
header comments in each script for the full env surface.

## Why the wiki is recoverable

Because the wiki is a real git repo, page history survives independently
of the database. Even a total Postgres loss is recoverable: restore the
git repos, then run `reembed` to rebuild the search index from the
Markdown. See [[Architecture]] for the two-sources-of-truth split.
