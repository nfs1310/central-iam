# 2. Project Constitution

This document defines the mandatory architectural and development principles of the project.

All implementation decisions must comply with these rules unless an approved architectural decision explicitly changes them.

## 2.1 Architectural Principles

- Use Modular Monolith architecture.
- Follow Clean Architecture principles.
- Maintain clear separation between business logic, application services, infrastructure, and HTTP interfaces.
- Maintain independent business modules.
- Avoid unnecessary microservice complexity.
- Follow SOLID principles where applicable.
- Use dependency injection.
- Keep the application extensible and maintainable.

## 2.2 Technology Stack

| Component | Technology |
|---|---|
| Backend Language | Go |
| HTTP Framework | Chi |
| Database | PostgreSQL |
| PostgreSQL Driver | pgx |
| SQL Generation | sqlc |
| Database Migration | golang-migrate |
| Frontend | React |
| Frontend Language | TypeScript |
| Cache and Coordination | Redis |
| Authentication Protocol | OAuth 2.0 |
| Identity Protocol | OpenID Connect |
| Password Hashing | Argon2id |
| Token Signing | Asymmetric Cryptography |
| API Documentation | OpenAPI |
| Containerization | Docker |
| Reverse Proxy | Nginx |

The implementation must use a mature OAuth 2.0/OIDC provider library. The project must not implement these security protocols manually.

## 2.3 Multi-Tenancy Rules

1. Every user account must belong to exactly one organization.
2. A human may have separate accounts in multiple organizations.
3. User accounts must remain independent across organizations.
4. Every application must belong to exactly one organization.
5. Applications cannot be shared across organizations.
6. The same software deployed for different organizations must have separate application registrations and OAuth clients.
7. Username uniqueness is enforced within an organization.
8. Email addresses are not required to be unique, either globally or within an organization.
9. Matching email addresses must never automatically link or merge user accounts.
10. Organization context must be resolved and validated server-side.
11. Client-supplied organization identifiers must never be trusted as the authoritative tenant context.
12. Database relationships must enforce organization boundaries.

## 2.4 Authentication Rules

- Use OAuth 2.0 and OpenID Connect.
- Use Authorization Code Flow with PKCE for browser and mobile public clients.
- Use appropriate client authentication for confidential clients.
- Validate exact registered redirect URIs.
- Maintain organization-specific authentication sessions.
- Support SSO only between applications belonging to the same organization.
- Implement organization-wide logout.
- Use secure token storage and refresh token rotation.
- Do not implement OAuth/OIDC protocol behavior manually.

## 2.5 Authorization Rules

- Use a combination of RBAC, permissions, and ABAC/resource-level restrictions.
- Roles and permissions must be application-specific.
- Access must be enforced by backend services.
- Frontend visibility must never be treated as an authorization mechanism.
- Administrative permissions must be scoped to the appropriate organization or application.

## 2.6 Database Rules

- Use PostgreSQL.
- Use UUID primary keys.
- Use explicit foreign keys.
- Use composite tenant-aware foreign keys wherever necessary.
- Use database constraints for data integrity.
- Store timestamps in UTC.
- Use migrations for every schema change.
- Never introduce a unique email constraint.
- Enforce username uniqueness within an organization.
- Consider PostgreSQL Row-Level Security as defense in depth.

## 2.7 Security Rules

- Use Argon2id for password hashing.
- Never store plaintext passwords.
- Store refresh tokens as hashes.
- Implement refresh token rotation and reuse detection.
- Validate JWT signatures, issuers, audiences, expiration and permitted algorithms.
- Protect signing keys.
- Implement login rate limiting.
- Protect administrative operations.
- Maintain audit logs for security-sensitive operations.
- Apply least-privilege principles.

## 2.8 Development Rules

- Specifications are the source of truth.
- Do not implement undocumented functionality.
- Do not silently change approved architecture.
- Do not introduce new dependencies without justification.
- Write tests for business logic and security boundaries.
- Use database migrations.
- Update documentation when requirements change.
- Do not mark a feature complete without satisfying its acceptance criteria.

---

# 3. Functional Requirements

Requirements use the following identification convention:

- IAM-ORG: Organization Management.
- IAM-IDENTITY: Identity Management.
- IAM-APP: Application Management.
- IAM-AUTH: Authentication.
- IAM-OAUTH: OAuth/OIDC.
- IAM-SSO: Single Sign-On.
- IAM-AUTHZ: Authorization.
- IAM-PROV: Provisioning.
- IAM-SESSION: Session Management.
- IAM-AUDIT: Audit Management.