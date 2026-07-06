# Integration

Qpedia is not only an end-user product — it is a **foundational knowledge
layer other applications build on**. It owns the hard, amortizable parts of a
retrieval system (ingestion, extraction, classification, the LLM-authored
wiki, embeddings, hybrid search, RAG chat) behind a small, stable surface, so
an application on top doesn't reimplement any of it.

As of **v1.3.0**, integration is a first-class, stable capability: a versioned
`/api/v1` HTTP contract plus an `ExternalAuthProvider` extension point for
machine-to-machine auth. The canonical contract lives at
[`qpedia-openapi.yaml`](https://github.com/qern-net/qpedia/blob/main/qpedia-openapi.yaml)
(OpenAPI 3.1); the long-form guide is
[`INTEGRATION.md`](https://github.com/qern-net/qpedia/blob/main/INTEGRATION.md)
in the repo.

## Two ways to build on Qpedia

There are exactly two sanctioned modes. Pick by language and coupling.

| | **A — In-process overlay** | **B — External application** |
|---|---|---|
| Shape | A Rust binary composing `qpedia_api::AppBuilder`, mounting extra routes/state into the *same* process | A separate service (any language) calling `/api/v1` over HTTP |
| Coupling | Tight: shares `AppState`, the RLS-aware Postgres pool, wiki/blob stores, embedder | Loose: only the HTTP contract |
| Use when | Extending the engine with first-party features, or reusing the wiki/embeddings primitives directly | A distinct product with its own lifecycle and language |
| Auth | In-process; no token between overlay and core | A non-interactive credential via `ExternalAuthProvider` |

### Mode A — the `AppBuilder` overlay

The engine exposes its whole application as a composable builder. An overlay
stays flat — additive composition, never a `main.rs` fork:

```rust
qpedia_api::AppBuilder::from_env().await?
    .with_state_extension(my_service)   // typed value in AppState.extensions
    .with_routes(my_router())           // merge a Router<AppState>
    .with_event_sink(my_sink)           // fires after every db.write_audit
    .with_tenant_hook(my_hook)          // fires after every db.upsert_tenant
    .with_auth_provider(my_provider)    // machine-to-machine auth (see below)
    .serve().await
```

Overlay handlers take `State<AppState>` and pull their service from
`state.extensions`. Because the overlay shares the RLS-aware pool, an
overlay-owned table inherits tenant isolation as long as it follows the
storage rules (PostgreSQL, `FORCE ROW LEVEL SECURITY`, `BIGINT` PK +
`external_id UUID` where externally referenced). This is the only mode that
reuses the git-backed wiki and summary embeddings without going over the wire.

### Mode B — the external application

A separate service speaks only the contract: `/api/v1` for ingest → search →
chat. It runs its own database (even its own schema in the same Postgres
instance) and never reaches into Qpedia's tables — the engine stays free to
evolve its schema without breaking consumers.

## The contract is the SDK source of truth

`qpedia-openapi.yaml` (repo root, OpenAPI 3.1) is the canonical, versioned
description of the external surface. **Generate clients from it; do not
hand-write HTTP calls** — `openapi-typescript`/`openapi-generator` (TS),
`openapi-generator` (Java), `progenitor` (Rust).

The `/api/v1` contract is **frozen within a major**: its version tracks the
engine major only and does not change within the `1.x` line — the next
revision lands only at a `2.x` major. Additive `1.x` behavior is described in
the engine source, not the contract. Pin the contract version you generated
against.

## Authentication & identity

Every request resolves to the **same identity shape** — a tenant + groups —
which is what drives RLS. There is deliberately no bare API-key path: a
credential that carries no tenant cannot set the `qpedia.tenant` setting that
isolation depends on.

| Credential | For | How |
|---|---|---|
| Session cookie (`qpedia_session`) | Browser users | Minted by OIDC/Firebase login — see [[Authentication]]. |
| External auth (M2M) | Service-to-service | A non-interactive credential resolved by an `ExternalAuthProvider` the deployment registers (`AppBuilder::with_auth_provider`); it returns a `User` with resolved tenant + groups so RLS scoping is identical to a session. The open engine ships **no** concrete scheme. |

By convention external calls carry scopes that map to authorization on
`/api/v1` (`qpedia.sources.write`, `qpedia.search.read`, `qpedia.chat`); how
strictly they are enforced is up to the registered provider.

## API notes

- **Versioning.** The surface is `/api/v1`; additive changes only within a
  major, breaking changes bump to `/api/v2` and the contract major.
- **Errors.** `401` no/invalid credential, `403` insufficient scope or
  cross-tenant denial (RLS), `404` not found *within the caller's tenant*,
  `429` rate-limited, `5xx` engine fault. Treat `401/403` as terminal,
  `429/5xx` as retryable with backoff.
- **Chat is streaming.** `POST /api/v1/chat` returns Server-Sent Events — read
  it as a stream, not a single JSON body.
- **Health & version.** `GET /api/v1/health` is a readiness probe (checks
  backing dependencies); `GET /api/v1/version` reports the engine version.

See [[Authentication]] for the identity model and [[Configuration]] for
environment variables.
