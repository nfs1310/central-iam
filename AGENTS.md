# AGENTS.md

## Repo state

- Specification-only repository: no Go/React code, manifests, CI, or build/test commands exist yet. Do not assume an app scaffold or run guessed commands.
- Read `docs/IAM_PROJECT_SPEC.md` first, then `docs/standards/*.md`, the relevant `docs/features/*.md`, and `docs/specifications/*.md`.

## Authoritative sources vs stale docs

- **Authoritative:** `docs/IAM_PROJECT_SPEC.md`, `docs/specifications/` (01–15), `docs/standards/` (api-conventions, database-design, cross-cutting-concerns), `docs/features/`.
- **Stale/conflicting — do not follow:** `README.md` and `docs/Central_Identity_Coding_Agent_Implementation_Plan.md` describe an older **ASP.NET Core 10 / EF Core / OpenIddict / MediatR** design. The plan also references nonexistent `docs/PROJECT_SPECIFICATION.md` and `docs/IMPLEMENTATION_STATUS.md`. Root `.gitignore` is an unmodified Visual Studio template.
- Approved stack is **Go** (Chi, pgx, sqlc, golang-migrate or equivalent, Redis), **PostgreSQL**, **React + TypeScript**, **Argon2id**, OpenAPI, Docker + Nginx. Never introduce ASP.NET Core, EF Core, OpenIddict, or Identity.
- `docs/decisions/ADR-00*.md` and `docs/features/P3-Implementation-Order.txt` are empty 0-byte placeholders. The actual accepted ADR text (org-specific identity, org resolution, org-scoped SSO, Go stack) lives in `docs/full-spec.txt` and `docs/specifications/00-initial-specification-pack.md`.
- `docs/full-spec.txt` and `docs/specifications/00-initial-specification-pack.md` use CR-only line endings (`wc -l` reports 0, diffs look like one line). Avoid reformatting them; if editing, preserve/normalize deliberately.

## Architecture and non-negotiable rules

- Modular Monolith + Clean Architecture layers (domain → application → infrastructure → HTTP interface); keep SQL/business logic out of HTTP handlers.
- Organization is the tenant boundary. Every user, application, and OAuth client belongs to exactly one organization. Same human may have independent accounts per org.
- Username unique per organization via `UNIQUE (organization_id, normalized_username)`; email is **never** unique (no unique constraint) and never used to auto-link/merge accounts.
- Resolve organization for OAuth login server-side via `OAuth client → Application → Organization`. Never trust client-supplied `org_id`.
- Same-organization SSO only; tenant-bound sessions/cookies; org-wide logout must not invalidate other orgs' sessions. Refresh-token rotation with reuse detection; store token hashes.
- Application-specific RBAC + permissions + org-unit/resource scope. Enforce on backend; frontend visibility is not authorization.
- OAuth 2.0/OIDC must use a mature Go provider library (evaluate current options such as Ory Fosite; `go-oidc` is client-only) — never implement the protocol from scratch.
- Database: UUID PKs, UTC `TIMESTAMPTZ`, explicit/composite tenant-aware FKs (e.g. `(organization_id, id)` keys), versioned migrations, transaction-safe tenant context; RLS only as defense in depth.
- Never store secrets in source/logs; never invent credentials, production URLs, or external contracts. Never weaken tenant isolation.

## Working expectations

- Current priority (`docs/IAM_PROJECT_SPEC.md` §1/§16): PostgreSQL schema + migrations + seed data (two orgs, five apps, duplicate usernames/emails) and automated cross-tenant constraint tests. Do not start OAuth/OIDC until tenant model is tested.
- Specs are finalized requirements, not suggestions. If a requirement conflicts, stop and surface the conflict instead of silently choosing. Architectural changes need an approved ADR + spec update.
- Update the relevant spec/feature doc/OpenAPI when behavior changes; add integration tests against real PostgreSQL (not InMemory equivalents); tenant-isolation tests are mandatory.
- All feature specs are `Status: Draft`; treat requirement IDs (e.g. `IAM-ORG-*`, `TENANT-*`) as traceable acceptance tests.
