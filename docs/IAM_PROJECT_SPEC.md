# Centralized Enterprise IAM Platform

## Project Specification for AI Coding Agents

**Document purpose:** This is the authoritative architecture and
implementation brief for the IAM project. Read it before proposing or
changing architecture, database design, code structure, or security
behavior.

**Status:** Architecture decisions are finalized. Implementation should
proceed incrementally, beginning with the PostgreSQL tenant-aware schema
and its tests.

------------------------------------------------------------------------

# 1. Agent operating instructions

When working in this repository:

1.  Read this document and the repository's `AGENTS.md` (if present)
    before making changes.
2.  Treat the decisions in this document as requirements, not
    suggestions. Do not silently replace them with a different tenancy
    or identity model.
3.  Before implementing a feature, inspect the existing code and
    identify the relevant modules, migrations, tests, and interfaces.
4.  Work in small, reviewable steps. State the files you intend to
    change and the approach before large changes.
5.  Never implement OAuth 2.0 or OpenID Connect protocol behavior from
    scratch. Integrate a mature provider library and verify its current
    capabilities and maintenance status.
6.  Never weaken tenant isolation to simplify implementation.
7.  Add or update automated tests for every behavior and database
    constraint. Tenant-isolation tests are mandatory.
8.  Do not invent configuration values, secrets, credentials,
    external-system contracts, or production URLs. Use documented
    environment variables and safe placeholders.
9.  Keep secrets out of source control and logs.
10. If a requirement conflicts with this specification, stop and explain
    the conflict instead of silently choosing a behavior.
11. Do not implement future roadmap phases prematurely. Complete and
    test the current phase first.
12. Update this document or an architecture decision record when the
    owner explicitly approves a change to a finalized decision.

## Current implementation priority

**Phase 1: PostgreSQL schema and migrations.** Create the tenant-aware
relational schema, constraints, indexes, and seed/test data. Prove
isolation before implementing the OAuth/OIDC provider.

------------------------------------------------------------------------

# 2. Product overview

Build a centralized, production-oriented Identity and Access Management
(IAM) platform for multiple organizations and their enterprise
applications.

The platform provides:

-   Centralized authentication.
-   Organization-scoped Single Sign-On (SSO).
-   OAuth 2.0 and OpenID Connect (OIDC).
-   Organization-specific user identities.
-   Application-specific roles and permissions.
-   Organizational-unit and resource-level authorization.
-   Bulk user import and external identity synchronization.
-   Session, security-event, and audit management.
-   A React administration portal.

The platform is one central deployment with shared infrastructure, while
identity, applications, authorization, and sessions are isolated by
organization.

# 3. Technology stack

  -----------------------------------------------------------------------
  Area                                Selected technology
  ----------------------------------- -----------------------------------
  Backend                             Go

  HTTP router                         Chi

  PostgreSQL driver                   pgx

  SQL generation                      sqlc

  Database                            PostgreSQL

  Migrations                          golang-migrate or equivalent

  Cache / coordination                Redis

  Frontend                            React + TypeScript

  Identity protocols                  OAuth 2.0 + OpenID Connect

  Password hashing                    Argon2id

  Token signing                       Asymmetric signing; RS256 is the
                                      proposed initial algorithm

  API documentation                   OpenAPI

  Deployment                          Docker + Nginx / load balancer

  Architecture                        Modular Monolith + Clean
                                      Architecture
  -----------------------------------------------------------------------

Use a mature Go OIDC provider library. Evaluate current versions and
confirm support for the required provider, client, session, logout, and
tenant-aware behavior before selecting it. Ory Fosite and
ZITADEL-related libraries have been discussed as candidates and must be
re-evaluated against current requirements. `go-oidc` is primarily an
OIDC relying-party/client library, not a complete authorization server.

# 4. Final tenancy and identity decisions

These decisions are mandatory.

## 4.1 Organization-specific user identities

-   Each IAM user account belongs to exactly one organization.
-   The same human may have separate IAM accounts in different
    organizations.
-   Accounts remain distinct even if usernames, email addresses, or
    passwords are identical.
-   Never automatically link or merge accounts based on matching email,
    username, or password.
-   The account's organization is part of its identity boundary.

## 4.2 Application ownership

-   Every application belongs to exactly one organization.
-   An application cannot be shared by multiple organizations.
-   If the same software is deployed for two organizations, register two
    application instances, with separate OAuth clients, redirect URIs,
    and audiences.

## 4.3 Username uniqueness

Username uniqueness is scoped to an organization:

``` sql
UNIQUE (organization_id, normalized_username)
```

The same normalized username may exist in different organizations.

## 4.4 Email behavior

-   Email addresses are not required to be unique, even within one
    organization.
-   Multiple accounts may share the same email.
-   Email is not a unique identity key and is not sufficient evidence
    for account linking or merging.
-   Email verification belongs to an individual account.
-   Use non-unique indexes, for example:

``` sql
CREATE INDEX ix_user_emails_normalized_email
    ON user_emails (normalized_email);

CREATE INDEX ix_user_emails_org_normalized_email
    ON user_emails (organization_id, normalized_email);
```

-   Do not add a unique constraint to email.
-   Account recovery using a shared email must disambiguate the intended
    account using organization context and an account identifier such as
    username.

## 4.5 Organization resolution at login

For application-initiated login, derive the organization from trusted
server-side registration:

`OAuth client -> Application -> Organization`

-   Do not trust an arbitrary `org_id` supplied by the browser or OAuth
    client.
-   A client ID is public for public clients; resolving a tenant from a
    client ID does not authenticate that client.
-   Validate client registration, exact redirect URI, PKCE, and
    applicable client authentication.
-   Normal application-initiated login should not require the user to
    select an organization.
-   The direct IAM administration portal has no initiating OAuth client.
    Resolve its organization through an organization-specific admin URL
    or an authorized organization-selection flow.

## 4.6 Organization-scoped SSO

-   SSO is shared only among applications belonging to the same
    organization.
-   Applications in ORG-001 may reuse an ORG-001 SSO session.
-   Applications in ORG-002 require an independent authentication
    session.
-   A user may have concurrent sessions in multiple organizations in the
    same browser.
-   Session identifiers and cookies must be tenant-bound. A generic
    cookie must never act as proof of authentication across all
    organizations.

## 4.7 Logout

Logout is organization-wide:

-   Logging out from an application terminates the relevant
    organization's SSO session.
-   Invalidate participating application sessions using OIDC
    RP-Initiated Logout and Back-Channel Logout where supported.
-   Revoke associated refresh-token families.
-   Do not terminate sessions belonging to other organizations.
-   Already-issued JWT access tokens may remain valid until expiry
    unless APIs use introspection, revocation, or session checks. Use
    short-lived access tokens and stronger checks for sensitive
    operations.

## 4.8 Provisioning

Support all of the following:

-   Manual user creation and management.
-   Bulk CSV/Excel import.
-   External identity and employee-source synchronization.
-   Initial, scheduled, and incremental synchronization.
-   Explicit target organization for every provisioning operation.
-   Authoritative external source identifiers for matching; never use
    email alone.
-   Field ownership, conflict resolution, retries, execution history,
    and audit records.

# 5. Core modules

Organize the modular monolith around these business boundaries:

1.  Organization management.
2.  Organizational-unit management.
3.  Identity and user-profile management.
4.  Credential and authentication management.
5.  Application registry.
6.  OAuth client registry.
7.  OAuth 2.0 / OIDC provider integration.
8.  Organization-scoped sessions and logout.
9.  Application-specific authorization.
10. User provisioning and synchronization.
11. Security policy and audit management.
12. Notifications (email/SMS).
13. React administration portal.

# 6. Authentication and authorization flows

## 6.1 Application-initiated login

1.  Application redirects the browser to the IAM authorization endpoint
    with `client_id` and normal OAuth parameters.
2.  IAM resolves the registered OAuth client.
3.  IAM resolves the application that owns the client.
4.  IAM resolves the application's organization.
5.  IAM checks for a valid SSO session for that organization.
6.  If a valid session exists, reuse it; otherwise show the
    organization's login experience and authenticate an account
    belonging to that organization.
7.  Verify that the account is allowed to access the requesting
    application.
8.  Issue an authorization code and application-specific tokens.

Never accept an arbitrary tenant identifier from the frontend as
authoritative.

## 6.2 Supported client patterns

-   Angular / React SPAs: Authorization Code + PKCE (S256). Consider a
    Backend-for-Frontend (BFF) for sensitive browser applications.
-   .NET / Go / Java web applications: Authorization Code + PKCE; prefer
    server-side sessions/BFF where appropriate.
-   Android / iOS: Authorization Code + PKCE through the system browser
    and secure platform storage. Do not embed client secrets in mobile
    apps.
-   Backend services: Client Credentials with narrow scopes and
    appropriately protected credentials.
-   Third-party applications: Use the OAuth/OIDC flow appropriate to the
    client type and trust model.

## 6.3 OIDC endpoints

Use the selected provider library's canonical endpoint paths. Required
protocol capabilities include:

-   OIDC discovery: `/.well-known/openid-configuration`
-   Authorization endpoint.
-   Token endpoint.
-   UserInfo endpoint.
-   JWKS endpoint.
-   Token revocation.
-   Token introspection where required.
-   RP-Initiated Logout.
-   Back-Channel Logout where supported.

The discovery document is the canonical source for endpoint locations
and supported capabilities.

# 7. Token and claim design

-   `sub` identifies the organization-specific IAM account, not a global
    human identity.
-   `org_id` is derived from the registered client and authenticated
    account.
-   `aud` identifies the intended API/application.
-   `client_id` identifies the OAuth client.
-   Include only the roles and permissions relevant to the requesting
    application.
-   Do not expose all permissions across an organization or across
    applications.
-   Follow OAuth scope and OIDC claim semantics. ID tokens and access
    tokens have different purposes; do not treat them interchangeably.
-   Validate signature, issuer, audience, expiry, and allowed algorithm
    at APIs.

Illustrative **access-token** claim shape (use UUIDs in the actual
implementation):

``` json
{
  "iss": "https://identity.example.com",
  "sub": "organization-specific-user-uuid",
  "aud": "application-api-uuid",
  "client_id": "oauth-client-identifier",
  "org_id": "organization-uuid",
  "scope": "openid profile",
  "roles": ["ADMIN"],
  "permissions": ["user.view", "user.create", "user.update"],
  "iat": 1798370000,
  "exp": 1798370900
}
```

Token security requirements:

-   Short-lived JWT access tokens, for example 5--15 minutes.
-   Refresh-token rotation.
-   Store refresh tokens as hashes.
-   Detect refresh-token reuse and revoke the affected token family.
-   Secure signing-key storage and key rotation with an overlap period.
-   Use introspection or central session/revocation checks where
    immediate revocation is required.

# 8. Authorization model

Use a hybrid model:

-   RBAC (roles).
-   Fine-grained permissions.
-   ABAC and resource/organizational scope.

Authorization may apply at these levels:

-   Organization.
-   Application.
-   Module.
-   Feature.
-   Action.
-   Organizational unit.
-   Individual resource.

Important rules:

-   Roles and permissions are application-specific.
-   `ADMIN` in APP-001 does not grant administrator access to APP-002.
-   IAM manages identities, application access, role/permission
    assignments, and relevant policy claims.
-   Application APIs remain responsible for enforcing business-specific
    resource access.
-   Backend enforcement is mandatory; frontend visibility is not an
    authorization control.

Administrative categories:

-   Platform super administrator: platform configuration and all
    organizations.
-   Organization administrator: only their own organization.
-   Application administrator: assigned application only.
-   Auditor: permitted read-only audit/security access.

# 9. Database design requirements

Use one shared PostgreSQL database initially, with logical tenant
isolation.

General requirements:

-   UUID primary keys.
-   UTC timestamps.
-   Explicit foreign keys.
-   Tenant-aware indexes.
-   Composite unique keys and foreign keys to enforce tenant integrity.
-   No cross-organization assignments.
-   Use PostgreSQL Row-Level Security (RLS) as defense in depth only if
    tenant context is safely established and reset for every
    transaction/connection-pool checkout.

## 9.1 Organization tables

-   `organizations(id, code, name, status, ...)`
-   `organizational_units(id, organization_id, parent_id, name, ...)`
-   `organization_settings(organization_id, setting_key, setting_value)`
-   `organization_domains(organization_id, domain, verified)` (optional)

## 9.2 Identity tables

-   `users(id, organization_id, username, normalized_username, status, ...)`
-   `user_profiles(id, user_id, first_name, last_name, ...)`
-   `user_emails(id, user_id, organization_id, email, normalized_email, is_verified, ...)`
-   `user_credentials(id, user_id, password_hash, changed_at, ...)`
-   `user_external_identities(id, user_id, provider, provider_subject, ...)`
-   `user_organizational_units(user_id, organization_id, unit_id, ...)`
-   `user_mfa_methods(id, user_id, method_type, status, ...)`
-   `user_security_settings(user_id, setting_key, setting_value, ...)`

Required user keys:

``` sql
UNIQUE (organization_id, id),
UNIQUE (organization_id, normalized_username)
```

Do not make email unique.

## 9.3 Application and OAuth tables

-   `applications(id, organization_id, code, name, status, ...)`
-   `oauth_clients(id, application_id, client_id, client_type, ...)`
-   `oauth_client_secrets(id, oauth_client_id, secret_hash, ...)`
-   `oauth_redirect_uris(id, oauth_client_id, redirect_uri, ...)`
-   `oauth_client_scopes(oauth_client_id, scope, ...)`
-   `application_settings(application_id, setting_key, setting_value)`

Applications require `organization_id NOT NULL` and:

``` sql
UNIQUE (organization_id, id)
```

An application belongs to one organization. OAuth clients are owned by
an application.

## 9.4 Authorization tables

-   `application_roles(id, application_id, code, name, ...)`
-   `permissions(id, application_id, code, description, ...)`
-   `role_permissions(role_id, permission_id, ...)`
-   `user_application_roles(organization_id, user_id, application_id, role_id, ...)`
-   `user_application_permissions(organization_id, user_id, application_id, permission_id, ...)`
-   `resource_scope_assignments(organization_id, user_id, application_id, resource_type, resource_id, ...)`
-   `access_policies(organization_id, application_id, policy_definition, ...)`

Enforce in the database:

-   User and application belong to the same organization.
-   Role and permission belong to the same application.
-   An assignment cannot cross organization boundaries.
-   Composite foreign keys should be used rather than relying solely on
    application/service validation.
-   Role tables need composite keys such as `(application_id, id)` to
    support assignment integrity.

## 9.5 Session and OAuth persistence

-   `oauth_sessions(id, organization_id, user_id, session_hash, expires_at, ...)`
-   `oauth_session_clients(session_id, organization_id, oauth_client_id, ...)`
-   `oauth_authorization_codes(id, session_id, oauth_client_id, code_hash, expires_at, ...)`
-   `oauth_refresh_tokens(id, session_id, oauth_client_id, token_hash, family_id, expires_at, ...)`
-   `oauth_consents(organization_id, user_id, oauth_client_id, scopes, ...)`
-   `login_history(organization_id, user_id, ip_address, created_at, ...)`
-   `security_events(organization_id, user_id, event_type, created_at, ...)`

At minimum, enforce that the session's user belongs to its organization:

``` sql
FOREIGN KEY (organization_id, user_id)
REFERENCES users (organization_id, id)
```

Also enforce that every OAuth client associated with a session belongs
to an application in the same organization. Use composite constraints or
carefully designed transactional integrity.

## 9.6 Provisioning tables

-   `provisioning_sources`
-   `provisioning_jobs`
-   `provisioning_job_items`
-   `external_user_mappings`

Example uniqueness:

``` sql
UNIQUE (organization_id, source_id, external_user_id)
```

Never use email as the sole external identity matching key.

## 9.7 Audit and signing tables

-   `audit_logs(organization_id, actor_user_id, action, target_type, target_id, ...)`
-   `signing_keys(id, key_id, algorithm, status, created_at, ...)`
-   `system_settings(setting_key, setting_value, ...)`
-   `notification_templates(organization_id, event_type, template, ...)`

Signing keys are centrally managed initially. Tenant-specific signing
keys are optional and should be introduced only with a clear
requirement.

# 10. Go backend structure

Suggested structure:

``` text
iam/
├── cmd/
│   ├── api/
│   └── migrate/
├── internal/
│   ├── domain/
│   │   ├── organization/
│   │   ├── identity/
│   │   ├── organizationalunit/
│   │   ├── application/
│   │   ├── authorization/
│   │   ├── authentication/
│   │   ├── oauth/
│   │   ├── session/
│   │   ├── provisioning/
│   │   └── audit/
│   ├── application/
│   │   ├── organizations/
│   │   ├── users/
│   │   ├── organizationalunits/
│   │   ├── applications/
│   │   ├── clients/
│   │   ├── roles/
│   │   ├── permissions/
│   │   ├── authentication/
│   │   ├── sessions/
│   │   ├── provisioning/
│   │   └── audit/
│   ├── infrastructure/
│   │   ├── persistence/
│   │   ├── cache/
│   │   ├── cryptography/
│   │   ├── oidc/
│   │   ├── email/
│   │   ├── sms/
│   │   └── logging/
│   ├── interfaces/http/
│   │   ├── handlers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   └── dto/
│   └── config/
├── migrations/
├── web/admin/
├── deployments/docker/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── security/
├── docker-compose.yml
├── Makefile
└── go.mod
```

Use clear domain/application/infrastructure/interface boundaries. Keep
business logic out of HTTP handlers and SQL-generated code.

## 10.1 Tenant context

The request pipeline must:

1.  Resolve the OAuth client from the authorization request.
2.  Resolve its application and organization from trusted database
    registration.
3.  Validate redirect URI, PKCE, and client requirements.
4.  Establish a trusted tenant context.
5.  Verify that the authenticated user belongs to that organization.
6.  Pass validated organization context into application services and
    repositories.
7.  Validate token issuer, audience, organization, and expiry at APIs.
8.  Reject tenant or audience mismatches.

Do not rely only on developers remembering to add
`WHERE organization_id = ?`. Enforce tenant integrity in database
constraints and test it. If using PostgreSQL RLS, set and clear tenant
context transactionally and safely with connection pooling.

# 11. React administration portal

Required areas:

-   Dashboard.
-   Organizations and organization settings.
-   Organizational units.
-   Users and profiles.
-   Credentials, password reset, and MFA.
-   Provisioning: bulk import, external sources, sync jobs, history, and
    errors.
-   Applications and OAuth clients.
-   Roles and permissions.
-   User application access and resource scopes.
-   Session management.
-   Security events and audit logs.
-   System configuration.
-   Email/SMS configuration and templates.
-   Signing-key metadata and rotation operations.

The UI must reflect administrative scope, but all authorization must
also be enforced by backend APIs.

# 12. Deployment architecture

``` text
Users / Applications
        |
Nginx / Load Balancer
        |
  Go IAM instances (N)
       / \
PostgreSQL  Redis
        |
Secure Signing Key Store

React Admin -> Load Balancer
Email/SMS integrations from Go services
```

Requirements:

-   Multiple stateless Go instances.
-   PostgreSQL is the source of truth.
-   Redis supports caching and distributed coordination; it must not be
    the only persistence layer for essential sessions.
-   Authorization-code redemption and refresh-token rotation must be
    atomic.
-   Signing keys must be centrally and securely accessible.
-   HTTPS/TLS everywhere.
-   Health and readiness endpoints.
-   Graceful shutdown and controlled database connection pooling.
-   Backups, restoration tests, and disaster-recovery procedures.
-   Centralized logs, metrics, monitoring, and alerts.

# 13. Security requirements

-   Argon2id password hashing with appropriate parameters.
-   Login rate limiting, throttling, and sensible lockout protections.
-   Authorization Code + PKCE.
-   Client Credentials with narrow scopes.
-   Exact redirect URI validation.
-   JWT validation: signature, issuer, audience, expiry, and allowed
    algorithm.
-   Refresh-token rotation, hashed storage, reuse detection, and family
    revocation.
-   Secure HttpOnly cookies, appropriate SameSite settings, and CSRF
    protection.
-   Server-side tenant checks and database-enforced tenant integrity.
-   Least-privilege authorization.
-   Secure signing-key storage and rotation.
-   Tamper-resistant audit logging.
-   HTTPS/TLS.
-   Organization-aware account recovery.
-   Tenant-isolation and cross-tenant negative tests.
-   Avoid logging passwords, tokens, secrets, or sensitive
    authentication payloads.

# 14. Implementation roadmap

Implement in this order:

1.  **Project foundation:** Go and React setup, PostgreSQL/Redis,
    Docker, configuration, logging, migrations, and test framework.
2.  **Organization and identity:** tenant CRUD, organization-specific
    accounts, username uniqueness, duplicate email support, credentials,
    profiles, organizational hierarchy, and account lifecycle.
3.  **Provisioning:** CSV/Excel import, external sources, HR/directory
    synchronization, external ID mappings, scheduled/incremental sync,
    and conflict resolution.
4.  **Applications and clients:** application registry, mandatory
    organization ownership, OAuth client types, redirect URIs, scopes,
    and secret handling.
5.  **Authorization:** roles, permissions, mappings, user application
    access, organizational-unit/resource scope, and administrative
    controls.
6.  **OAuth/OIDC:** provider integration, discovery, Authorization
    Code + PKCE, token, UserInfo, JWKS, Client Credentials,
    revocation/introspection, and key management.
7.  **Organization-scoped SSO:** client-to-organization resolution,
    tenant-bound sessions, same-organization SSO, cross-organization
    isolation, organization-wide logout, refresh-token rotation, and
    Back-Channel Logout.
8.  **React admin:** organization, identity, provisioning,
    application/client, authorization, session, audit, and security
    screens.
9.  **Integrations:** Angular, React, .NET, Go, Java, mobile,
    service-to-service, and third-party OIDC clients.
10. **Production readiness:** security and isolation tests, OIDC
    conformance, load testing, multi-instance deployment, key rotation,
    monitoring, backups/DR, and documentation.

Do not start OAuth provider implementation before the tenant database
model and boundaries are established and tested.

# 15. Acceptance tests

The implementation is not acceptable until tests prove:

1.  The same username can exist in different organizations.
2.  A duplicate normalized username within one organization is rejected.
3.  Multiple accounts can share an email address.
4.  Credentials are independent between organization-specific accounts.
5.  An application in ORG-001 can SSO to another application in ORG-001.
6.  An application in ORG-002 requires its own organization session.
7.  Sessions for multiple organizations can coexist in the same browser.
8.  Logging out of ORG-001 invalidates its participating app sessions
    but leaves ORG-002 authenticated.
9.  An ORG-001 token is rejected by an ORG-002 API.
10. Cross-organization user, role, and application assignments are
    blocked by database constraints.
11. Provisioning operations cannot create or update users outside their
    target organization.
12. An OAuth client cannot arbitrarily choose its organization.
13. A suspended organization cannot create new sessions or tokens.
14. Authentication and session behavior remain consistent across
    multiple IAM instances.
15. Refresh-token rotation, reuse detection, revocation, and signing-key
    rotation work as intended.

# 16. Immediate task: PostgreSQL schema and migration package

The next task is to create the actual PostgreSQL DDL and migration
scripts.

Deliverables:

1.  Complete schema for organization, identity, organizational units,
    application, OAuth client, authorization, session, provisioning,
    audit, and signing-key metadata.
2.  Tenant-aware composite unique keys and foreign keys.
3.  Correct indexes and uniqueness constraints, especially **non-unique
    email indexes**.
4.  Check constraints, status constraints, timestamp conventions, and
    appropriate delete/update behavior.
5.  Seed data for two organizations and five applications.
6.  Seed cases demonstrating duplicate usernames and duplicate email
    addresses across organizations, plus shared email within an
    organization.
7.  Automated tests proving valid same-tenant relationships and
    rejecting cross-tenant relationships.
8.  Migration up/down scripts and clear local execution instructions.

Important schema design checks:

-   `users` must expose `(organization_id, id)` as a unique referenced
    key.
-   `applications` must expose `(organization_id, id)` as a unique
    referenced key.
-   Roles and permissions must expose application-scoped referenced keys
    such as `(application_id, id)`.
-   User/application assignments must reference the same organization.
-   Role/permission assignments must reference the same application.
-   OAuth clients resolve organization through their owning application.
-   OAuth session/client associations must prove that both belong to the
    same organization.
-   Email must not have a unique constraint.
-   All tenant ownership fields must be non-null where required.

Before writing migrations, present a concise schema relationship
overview and identify any PostgreSQL constraint limitations that require
triggers or transactional enforcement. Then implement the migrations and
tests. Do not proceed to the OAuth provider until this phase passes.

------------------------------------------------------------------------

# 17. Suggested repository documentation layout

Keep this specification at the repository root as `IAM_PROJECT_SPEC.md`.

Add:

``` text
iam/
├── AGENTS.md
├── IAM_PROJECT_SPEC.md
├── docs/
│   ├── architecture/
│   │   ├── system-overview.md
│   │   ├── tenancy-and-isolation.md
│   │   ├── authentication-and-sso.md
│   │   ├── authorization-model.md
│   │   └── architecture-decisions/
│   ├── database/
│   │   ├── schema-overview.md
│   │   └── data-dictionary.md
│   ├── security/
│   │   └── threat-model.md
│   └── implementation/
│       └── roadmap.md
└── ...
```

Use `AGENTS.md` for short, always-on repository instructions. Keep
detailed architecture and requirements in `IAM_PROJECT_SPEC.md`. As
implementation progresses, update the smaller topic documents and record
approved architectural changes as dated Architecture Decision Records
(ADRs).

# 18. First prompt to give the coding agent

``` text
Read AGENTS.md and IAM_PROJECT_SPEC.md completely before doing anything.

We are beginning Phase 1: PostgreSQL schema and migrations. Do not implement OAuth/OIDC yet.

First inspect the repository and report:
1. Existing project structure and relevant files.
2. Proposed database entities and relationships.
3. How composite tenant-aware foreign keys will prevent cross-organization assignments.
4. How application-scoped roles and permissions will be enforced.
5. How OAuth sessions and clients will be constrained to the same organization.
6. How duplicate email addresses will be supported without unique email constraints.
7. Which constraints can be implemented declaratively and which may require triggers or transactional enforcement.

Then propose a file-by-file implementation plan. Wait for approval before making large changes. Preserve every finalized decision in IAM_PROJECT_SPEC.md.
```
