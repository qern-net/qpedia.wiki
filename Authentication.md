# Authentication

The engine supports three auth modes via `QPEDIA_AUTH_MODE`: `dev`,
`firebase`, and `oidc`.

## Dev mode (default)

With no Firebase project and no OIDC issuer configured, every request is
the synthetic `dev:admin` user with the `admin` group, in the tenant from
`QPEDIA_DEV_TENANT` (default `default`). Sessions are ignored. This keeps
local development and smoke tests zero-config.

## Firebase federation (recommended)

Firebase Auth is the only identity provider the backend integrates with,
and it brokers Google / Apple / Microsoft / GitHub / X / Facebook plus
generic OIDC and SAML for enterprise SSO — so the variety comes for free.

The flow:

1. The SPA loads the Firebase JS SDK and the project config.
2. The user signs in with a provider; Firebase returns an ID token (JWT).
3. The SPA POSTs the token to `/api/v1/auth/firebase/login`.
4. The backend verifies the JWT against Google's published JWKS (cached),
   checks issuer / audience / expiry, and extracts claims (uid, email,
   name, provider, and custom `tenant_id` / `groups`).
5. The backend creates a session row, sets a `Secure` `HttpOnly` cookie,
   and returns the resolved tenant, user, and groups.
6. Subsequent calls use the cookie; the session drives the per-request
   tenant GUC for RLS.

Verification is pure Rust (the `jsonwebtoken` crate) — the backend holds
no Firebase client secrets; all provider config lives in the Firebase
console.

Set `QPEDIA_FIREBASE_PROJECT_ID` to enable this mode. The frontend also
needs the public `VITE_FIREBASE_*` config at build time.

## Tenancy and workspaces

Every login starts in an isolated individual workspace (`u-<uid>`), even a
corporate-domain email. Joining or creating a shared **org** is an
explicit, separately-authorized flow. There is no env-var domain
auto-org.

The guiding rule: **identity is separate from org membership.** Everyone
signs up individual; running an org is a separate action; any
*domain-based* privilege (auto-join, SSO enforcement) is gated on
**proving you control the domain** (DNS-TXT, or IdP-admin verification for
Google Workspace / Microsoft Entra).

> The one security rule that matters: a domain must be **verified** before
> any domain-scoped privilege. Otherwise an attacker could create an
> "acme.com org," wire it to an IdP they control, and force real acme.com
> users onto it. Verification — DNS TXT, or confirmed IdP-admin status
> reading the provider's already-verified domain list — closes that hole.

Enterprise SSO federation (SAML/SCIM, GCIP/WorkOS) is part of the managed
[Qpedia Cloud](https://qpedia.qern.net) offering; the open engine ships
dev mode, Firebase federation, individual + invite-based org workspaces,
and DNS-TXT domain verification.

## ACLs

Per-folder ACLs (managed in the Admin UI) and source-union ACLs on wiki
pages are enforced on every read and write, backstopped by RLS at the
database.
