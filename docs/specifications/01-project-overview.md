# Centralized Enterprise Identity and Access Management (IAM)
## Initial Project Specification Pack

**Project:** Centralized Enterprise IAM Platform  
**Status:** Initial Draft  
**Version:** 1.0  
**Backend:** Go  
**Frontend:** React + TypeScript  
**Database:** PostgreSQL  

---

# 1. Project Overview

## 1.1 Introduction

The objective of this project is to develop a centralized, multi-tenant Enterprise Identity and Access Management (IAM) platform.

The platform will provide centralized authentication, Single Sign-On (SSO), user identity management, application access management, and authorization services for multiple enterprise applications across different organizations.

Instead of implementing separate authentication and authorization mechanisms in every application, organizations will use a common IAM platform to manage their identities and application access.

The platform will act as a centralized Identity Provider (IdP), supporting OAuth 2.0 and OpenID Connect (OIDC) standards.

## 1.2 Project Goals

The primary goals are:

1. Provide centralized identity and authentication services.
2. Support multiple independent organizations.
3. Maintain organization-specific user identities and credentials.
4. Provide organization-scoped Single Sign-On.
5. Support application-specific roles and permissions.
6. Provide centralized user provisioning and synchronization.
7. Support integration with different application technologies.
8. Maintain comprehensive security and audit records.
9. Provide an administrative portal for managing organizations, users, applications, and access policies.
10. Establish a reusable and extensible enterprise identity infrastructure.

## 1.3 Target Users

The platform will support:

- Platform Super Administrators.
- Organization Administrators.
- Application Administrators.
- Security Administrators.
- Auditors.
- Regular Application Users.
- Backend Services and Third-Party Applications.

## 1.4 Project Scope

The platform will include:

- Organization Management.
- Organizational Unit Management.
- Identity and User Management.
- Authentication and Credential Management.
- Multi-Factor Authentication.
- Application Management.
- OAuth Client Management.
- OAuth 2.0 and OpenID Connect Provider.
- Organization-Scoped SSO.
- Role and Permission Management.
- User Provisioning and Synchronization.
- Session Management.
- Security Monitoring and Audit Logging.
- Administrative Dashboard.
- API Integration Support.

---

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

## 3.1 Organization Management

**IAM-ORG-001:** The system shall allow platform administrators to create organizations.

**IAM-ORG-002:** Each organization shall have a unique organization code.

**IAM-ORG-003:** The system shall support organization activation, suspension, and deactivation.

**IAM-ORG-004:** The system shall maintain organization-specific settings.

**IAM-ORG-005:** The system shall support organizational hierarchies through organizational units.

**IAM-ORG-006:** Organization administrators shall only manage their own organization.

**IAM-ORG-007:** Suspended organizations shall not be allowed to establish new authentication sessions or obtain new tokens.

## 3.2 Identity Management

**IAM-IDENTITY-001:** The system shall allow administrators to create organization-specific user accounts.

**IAM-IDENTITY-002:** Each user account shall belong to exactly one organization.

**IAM-IDENTITY-003:** The same username shall be permitted across different organizations.

**IAM-IDENTITY-004:** Duplicate usernames within the same organization shall be rejected.

**IAM-IDENTITY-005:** Multiple user accounts shall be allowed to share the same email address.

**IAM-IDENTITY-006:** Email addresses shall not be treated as globally unique identity identifiers.

**IAM-IDENTITY-007:** User credentials shall remain independent across organizations.

**IAM-IDENTITY-008:** The system shall support user activation, suspension, and deactivation.

**IAM-IDENTITY-009:** The system shall support password reset and email verification.

**IAM-IDENTITY-010:** Email verification shall be maintained independently for each user account.

**IAM-IDENTITY-011:** Account recovery shall identify the intended organization-specific account and shall not rely on email alone.

**IAM-IDENTITY-012:** The system shall support MFA methods.

## 3.3 Application Management

**IAM-APP-001:** The system shall allow administrators to register enterprise applications.

**IAM-APP-002:** Every application shall belong to exactly one organization.

**IAM-APP-003:** Each application shall have a unique identifier.

**IAM-APP-004:** Applications shall have configurable status and settings.

**IAM-APP-005:** Applications shall support organization-specific configuration.

**IAM-APP-006:** The system shall prevent applications from being assigned to another organization's users or authorization structures.

## 3.4 OAuth Client Management

**IAM-OAUTH-001:** The system shall support registering OAuth clients for applications.

**IAM-OAUTH-002:** Each OAuth client shall belong to an application.

**IAM-OAUTH-003:** OAuth clients shall support appropriate client types, including public and confidential clients.

**IAM-OAUTH-004:** The system shall maintain registered redirect URIs.

**IAM-OAUTH-005:** The system shall support client scopes and permissions.

**IAM-OAUTH-006:** Confidential client secrets shall be stored securely.

**IAM-OAUTH-007:** The system shall validate OAuth client registration during authorization requests.

**IAM-OAUTH-008:** Organization ownership shall be resolved through the registered OAuth client and its associated application.

## 3.5 Authentication

**IAM-AUTH-001:** The platform shall provide centralized user authentication.

**IAM-AUTH-002:** Authentication shall occur within the organization associated with the requesting application.

**IAM-AUTH-003:** The platform shall support username/password authentication.

**IAM-AUTH-004:** The platform shall support MFA.

**IAM-AUTH-005:** The platform shall support password recovery.

**IAM-AUTH-006:** The platform shall support account lockout and login throttling policies.

**IAM-AUTH-007:** The platform shall maintain login history.

## 3.6 OAuth 2.0 and OpenID Connect

**IAM-OAUTH-009:** The platform shall act as an OAuth 2.0 Authorization Server and OpenID Provider.

**IAM-OAUTH-010:** The platform shall expose OpenID Connect discovery metadata.

**IAM-OAUTH-011:** The platform shall support Authorization Code Flow with PKCE.

**IAM-OAUTH-012:** The platform shall support Client Credentials Flow for authorized machine-to-machine integrations.

**IAM-OAUTH-013:** The platform shall expose a JWKS endpoint.

**IAM-OAUTH-014:** The platform shall support token revocation and introspection where applicable.

**IAM-OAUTH-015:** Tokens shall contain application-specific audiences and relevant organization context.

**IAM-OAUTH-016:** Token subjects shall identify organization-specific IAM accounts.

## 3.7 Single Sign-On

**IAM-SSO-001:** The platform shall provide SSO between applications belonging to the same organization.

**IAM-SSO-002:** Applications belonging to different organizations shall not share authentication sessions.

**IAM-SSO-003:** The platform shall support concurrent authentication sessions for different organizations.

**IAM-SSO-004:** The platform shall support organization-wide logout.

**IAM-SSO-005:** Organization-wide logout shall invalidate participating application sessions where supported.

**IAM-SSO-006:** The platform shall support OIDC RP-Initiated Logout and Back-Channel Logout where applicable.

**IAM-SSO-007:** Refresh token families associated with a terminated organization session shall be revoked.

## 3.8 Authorization

**IAM-AUTHZ-001:** The platform shall support application-specific roles.

**IAM-AUTHZ-002:** The platform shall support permissions.

**IAM-AUTHZ-003:** The platform shall support role-permission assignments.

**IAM-AUTHZ-004:** The platform shall support assigning application roles to users.

**IAM-AUTHZ-005:** The platform shall support organizational-unit-based access scopes.

**IAM-AUTHZ-006:** The platform shall support resource-level access restrictions.

**IAM-AUTHZ-007:** Authorization assignments shall not cross organization boundaries.

**IAM-AUTHZ-008:** Administrative roles shall have explicitly defined scopes.

## 3.9 User Provisioning

**IAM-PROV-001:** The platform shall support manual user creation.

**IAM-PROV-002:** The platform shall support bulk user import.

**IAM-PROV-003:** The platform shall support external user synchronization.

**IAM-PROV-004:** Provisioning operations shall explicitly identify their target organization.

**IAM-PROV-005:** External users shall be matched using authoritative external identifiers.

**IAM-PROV-006:** Email addresses shall not be used as the sole user-matching identifier.

**IAM-PROV-007:** The platform shall maintain provisioning job history.

**IAM-PROV-008:** The platform shall support synchronization error handling and retries.

## 3.10 Session Management

**IAM-SESSION-001:** The platform shall maintain organization-scoped authentication sessions.

**IAM-SESSION-002:** Session ownership shall be associated with an organization-specific user account.

**IAM-SESSION-003:** The platform shall support session expiration and termination.

**IAM-SESSION-004:** Administrators shall be able to view relevant session information according to their permissions.

**IAM-SESSION-005:** Session termination shall revoke associated refresh token families.

## 3.11 Audit Management

**IAM-AUDIT-001:** The platform shall maintain audit records for administrative activities.

**IAM-AUDIT-002:** The platform shall record authentication events.

**IAM-AUDIT-003:** The platform shall record authorization and security-related events.

**IAM-AUDIT-004:** Audit records shall include relevant actor, organization, action, target, timestamp and outcome information.

**IAM-AUDIT-005:** Access to audit records shall be restricted according to administrative privileges.

---

# 4. Non-Functional Requirements

## 4.1 Security

- All external communication must use HTTPS.
- Passwords must use Argon2id hashing.
- OAuth/OIDC implementation must follow applicable standards.
- Tokens must be cryptographically signed.
- Signing keys must be protected and rotated.
- Refresh token rotation and reuse detection must be supported.
- Cross-organization access must be prevented.
- Sensitive administrative operations must be audited.

## 4.2 Performance

- Database queries must use appropriate indexes.
- Connection pooling must be configured.
- Redis may be used for caching and coordination.
- Authentication operations must be designed for low latency.
- Expensive operations must not block unrelated authentication requests.

## 4.3 Scalability

- Backend instances should be stateless where practical.
- Multiple Go application instances must be supported.
- PostgreSQL shall remain the primary source of truth.
- Redis shall support distributed coordination and caching.
- Session and token behavior must remain consistent across instances.

## 4.4 Reliability

- Implement graceful shutdown.
- Provide health and readiness endpoints.
- Configure database backups.
- Test backup restoration.
- Provide centralized application logging.
- Implement monitoring and alerting.

## 4.5 Maintainability

- Follow modular architecture.
- Maintain clear package boundaries.
- Use automated tests.
- Maintain API documentation.
- Use version-controlled migrations.
- Keep configuration external to source code.

## 4.6 Data Integrity and Tenant Isolation

- Every organization-owned record must have an organization context.
- Tenant-aware foreign keys must enforce data ownership.
- Service-level tenant validation must be mandatory.
- Database-level constraints must prevent invalid cross-tenant relationships.
- Automated tenant-isolation tests are mandatory.

---

# 5. System Architecture Specification

## 5.1 Architectural Style

The platform shall follow a Modular Monolith architecture with Clean Architecture principles.

The application shall initially be deployed as one logical platform, with independent internal modules and clear business boundaries.

Microservices are not required for the initial implementation.

## 5.2 Backend Modules

The backend shall contain the following logical modules:

1. Organization Management.
2. Organizational Unit Management.
3. Identity Management.
4. Authentication.
5. Application Management.
6. OAuth Client Management.
7. Authorization.
8. Session Management.
9. User Provisioning.
10. Audit Management.
11. Security and System Configuration.

## 5.3 Technology Responsibilities

### Go Backend

Responsible for:

- Business logic.
- Authentication.
- Authorization.
- OAuth/OIDC provider integration.
- Session management.
- Database operations.
- Provisioning.
- Audit logging.
- External integrations.

### React Administration Portal

Responsible for:

- Organization administration.
- User administration.
- Application registration.
- OAuth client configuration.
- Role and permission management.
- Provisioning management.
- Session monitoring.
- Audit and security monitoring.

### PostgreSQL

Primary persistent storage for:

- Organizations.
- Users and credentials.
- Applications.
- OAuth clients.
- Roles and permissions.
- Sessions and token persistence.
- Provisioning history.
- Audit records.

### Redis

Used for:

- Caching.
- Distributed coordination.
- Rate limiting support.
- Temporary data where appropriate.

Redis shall not be the only persistent storage for essential identity or session records.

## 5.4 High-Level Deployment Architecture

```text
                   Users
                     |
             Enterprise Applications
                     |
                     v
              Nginx / Load Balancer
                     |
                     v
              Go IAM Application
                     |
          +----------+----------+
          |                     |
          v                     v
      PostgreSQL              Redis
          |
          v
    Persistent IAM Data

              React Admin Portal
                     |
                     v
              Nginx / Load Balancer
                     |
                     v
              Go IAM Application
```

## 5.5 Organization Resolution

During normal OAuth/OIDC authorization:

1. The application redirects the user to IAM.
2. The authorization request contains its registered `client_id`.
3. IAM resolves the OAuth client from its database.
4. IAM resolves the associated application.
5. IAM retrieves the application's organization.
6. IAM establishes the trusted organization context.
7. IAM validates the user account and its organization.
8. Authentication continues within that organization.

The platform must never trust an arbitrary frontend-supplied organization identifier.

For direct administrative portal login without an initiating OAuth client, IAM must use an explicit organization resolution mechanism, such as an organization-specific login URL or controlled organization selection.

---

# 6. Database Specification

## 6.1 Database Design Principles

- Shared PostgreSQL database initially.
- Logical tenant isolation.
- UUID primary keys.
- Explicit relationships and constraints.
- Organization-aware composite foreign keys.
- Non-unique email indexes.
- Organization-scoped username uniqueness.
- UTC timestamps.
- Database migrations for all structural changes.

## 6.2 Organization Tables

Proposed tables:

- organizations
- organizational_units
- organization_settings
- organization_domains

## 6.3 Identity Tables

Proposed tables:

- users
- user_profiles
- user_emails
- user_credentials
- user_external_identities
- user_organizational_units
- user_mfa_methods
- user_security_settings

Important constraints:

```sql
UNIQUE (organization_id, id)

UNIQUE (organization_id, normalized_username)
```

The `users` table must permit the same username in different organizations.

The `user_emails` table must not have a unique constraint on email or normalized email.

Example index:

```sql
CREATE INDEX ix_user_emails_normalized_email
ON user_emails (normalized_email);
```

Email verification must be maintained per account.

## 6.4 Application and OAuth Tables

Proposed tables:

- applications
- oauth_clients
- oauth_client_secrets
- oauth_redirect_uris
- oauth_client_scopes
- application_settings

Every application must have a non-null organization identifier.

Required constraint:

```sql
UNIQUE (organization_id, id)
```

An OAuth client belongs to an application, and its organization is resolved through that application.

## 6.5 Authorization Tables

Proposed tables:

- application_roles
- permissions
- role_permissions
- user_application_roles
- user_application_permissions
- resource_scope_assignments
- access_policies

Role and permission assignments must be application-specific and organization-safe.

## 6.6 Session and OAuth Persistence Tables

Proposed tables:

- oauth_sessions
- oauth_session_clients
- oauth_authorization_codes
- oauth_refresh_tokens
- oauth_consents
- login_history
- security_events

Session ownership must be associated with the correct organization and organization-specific user.

## 6.7 Provisioning Tables

Proposed tables:

- provisioning_sources
- provisioning_jobs
- provisioning_job_items
- external_user_mappings

External identity matching must use authoritative external identifiers.

Example uniqueness:

```sql
UNIQUE (organization_id, source_id, external_user_id)
```

## 6.8 Audit and Configuration Tables

Proposed tables:

- audit_logs
- signing_keys
- system_settings
- notification_templates

The detailed schema, indexes, foreign keys and constraints must be documented in the dedicated database specification before implementation.

---

# 7. Authentication and Token Specification

## 7.1 Authentication Protocol

The platform shall support OAuth 2.0 and OpenID Connect.

The implementation must use a mature provider library.

## 7.2 Supported Client Types

- Browser-based SPA applications.
- Server-side web applications.
- Mobile applications.
- Backend services.
- Authorized third-party applications.

## 7.3 Supported Flows

- Authorization Code Flow with PKCE.
- Client Credentials Flow.
- OIDC authentication and identity claims.
- Refresh token flow.
- Token revocation.
- Token introspection where applicable.

## 7.4 Token Design

Tokens must include only relevant identity and authorization information.

Important claims:

- `iss`: Identity Provider issuer.
- `sub`: Organization-specific user account identifier.
- `aud`: Intended API or resource audience.
- `client_id`: Requesting OAuth client.
- `org_id`: Organization context derived from trusted IAM registration and authenticated identity.
- `scope`: Authorized OAuth scopes.
- `roles`: Relevant application roles, where appropriate.
- `permissions`: Relevant permissions, where appropriate.
- `iat`: Issued-at timestamp.
- `exp`: Expiration timestamp.

The ID token and access token must serve their distinct protocol purposes. Application authorization must use access tokens, not treat ID tokens as API credentials.

Access tokens should be short-lived. A proposed initial lifetime is 5–15 minutes, subject to final security design.

Refresh tokens must use rotation, secure persistence and reuse detection.

---

# 8. Authorization Specification

## 8.1 Authorization Model

The platform shall use a hybrid authorization model:

- Role-Based Access Control (RBAC).
- Permission-Based Authorization.
- Attribute-Based Access Control (ABAC).
- Organizational Unit Scope.
- Resource-Level Authorization.

## 8.2 Authorization Hierarchy

Authorization may be applied at these levels:

1. Organization.
2. Application.
3. Module.
4. Feature.
5. Action.
6. Organizational Unit.
7. Individual Resource.

## 8.3 Administrative Roles

### Platform Super Administrator

- Manage all organizations.
- Manage platform-level configuration.
- Manage global security settings.

### Organization Administrator

- Manage users within their organization.
- Manage organizational units.
- Manage their organization's applications and access policies according to assigned privileges.

### Application Administrator

- Manage a specific application.
- Manage its roles and permissions.
- Manage application user assignments.

### Auditor

- Access permitted audit and security records.
- Cannot perform unauthorized administrative modifications.

## 8.4 Authorization Enforcement

The backend must validate all permissions and resource scopes.

A role assignment in one application must never automatically grant equivalent privileges in another application.

---

# 9. Organization-Scoped SSO Specification

## 9.1 Core Principle

SSO shall be shared only between applications belonging to the same organization.

## 9.2 Example

ORG-001:

- Employee Portal.
- Finance System.
- Document Management System.

ORG-002:

- Employee Portal.
- Inventory System.

A successful login to Employee Portal under ORG-001 must allow access to the other authorized ORG-001 applications without another login.

It must not automatically authenticate the user into ORG-002.

## 9.3 Concurrent Sessions

The same browser may maintain independent sessions for multiple organizations.

Session validation must verify organization ownership.

A generic authenticated browser session must not be accepted as proof of authentication for every organization.

## 9.4 Logout

Logout shall be organization-wide.

The platform should support:

- OIDC RP-Initiated Logout.
- Back-Channel Logout where supported.
- Session invalidation.
- Refresh token family revocation.
- Application session termination where supported.

Already-issued self-contained JWT access tokens may remain valid until expiration unless APIs perform revocation, introspection or session checks. Sensitive operations should use appropriate central validation mechanisms.

---

# 10. User Provisioning Specification

The platform shall support three provisioning methods:

1. Manual user creation.
2. Bulk user import.
3. External system synchronization.

## 10.1 Bulk Import

- Support CSV initially.
- Validate required fields.
- Validate organization ownership.
- Detect duplicate usernames within the target organization.
- Permit duplicate emails.
- Generate import summaries.
- Record failed and successful records.
- Support retrying failed records where appropriate.

## 10.2 External Synchronization

- Integrate with authoritative external user sources.
- Maintain external identity mappings.
- Support initial synchronization.
- Support scheduled synchronization.
- Support incremental synchronization where available.
- Define source-of-truth ownership for synchronized fields.
- Handle conflicts and synchronization errors.
- Maintain job history.

## 10.3 Identity Matching

External users must be matched using authoritative external identifiers.

Email address alone must never be used as the identity matching key.

Every provisioning operation must explicitly target an organization.

---

# 11. API Specification

## 11.1 API Principles

- Use REST conventions for administrative APIs.
- Use versioned endpoints.
- Use JSON for request and response payloads.
- Use consistent error responses.
- Validate request data.
- Enforce authentication and authorization.
- Enforce organization boundaries.
- Document APIs using OpenAPI.

## 11.2 Proposed Endpoint Structure

```text
/api/v1/organizations
/api/v1/organizational-units
/api/v1/users
/api/v1/applications
/api/v1/oauth-clients
/api/v1/roles
/api/v1/permissions
/api/v1/user-access
/api/v1/sessions
/api/v1/provisioning
/api/v1/audit-logs
/api/v1/security
```

## 11.3 Protocol Endpoints

The OIDC provider must expose discovery metadata and the endpoints required by the selected provider implementation.

Expected capabilities include:

- OpenID Connect discovery.
- Authorization.
- Token issuance.
- UserInfo.
- JWKS.
- Token revocation.
- Token introspection where applicable.
- RP-Initiated Logout.

The discovery document is the canonical source for actual endpoint URLs.

---

# 12. Frontend Specification

## 12.1 Technology

- React.
- TypeScript.
- Reusable components.
- Centralized API client.
- Route-based navigation.
- Role- and permission-aware presentation.

## 12.2 Main Modules

### Dashboard

- Organization summary.
- User statistics.
- Application statistics.
- Security events.
- Recent activities.

### Organization Management

- Organization listing.
- Organization creation.
- Organization details.
- Organization settings.
- Organizational units.

### User Management

- User listing.
- User creation and editing.
- Profile management.
- Account status.
- Password reset.
- Email verification status.
- MFA management.

### Application Management

- Application registration.
- Application configuration.
- Application status.
- OAuth client registration.

### Authorization Management

- Role management.
- Permission management.
- Role-permission mapping.
- User application access.
- Resource scopes.

### Provisioning

- Bulk import.
- External source configuration.
- Synchronization jobs.
- Import and synchronization history.

### Session and Security Management

- Active sessions.
- Session termination.
- Login history.
- Security events.
- Audit logs.

The frontend must never be the sole enforcement layer for access control.

---

# 13. Security Specification

## 13.1 Password Security

- Argon2id hashing.
- No plaintext password storage.
- Secure password reset.
- Appropriate password policy.
- Rate limiting and login throttling.

## 13.2 OAuth/OIDC Security

- Authorization Code Flow with PKCE.
- Exact redirect URI validation.
- Appropriate client authentication.
- Secure token issuance.
- JWT signature and claim validation.
- Secure signing key storage.
- Key rotation.
- Refresh token rotation and reuse detection.

## 13.3 Session Security

- Secure HttpOnly cookies.
- Appropriate SameSite settings.
- CSRF protection where required.
- Organization-bound sessions.
- Session expiration.
- Secure logout behavior.

## 13.4 Tenant Isolation

- Organization context must be established server-side.
- All organization-owned operations must validate tenant ownership.
- Composite foreign keys must enforce database integrity.
- Cross-organization assignments must be rejected.
- Automated tenant-isolation tests are mandatory.
- PostgreSQL RLS may be used as defense in depth with transaction-safe tenant context handling.

## 13.5 Audit Security

Record security-sensitive events, including:

- Login success and failure.
- Logout.
- Password changes and resets.
- MFA changes.
- User creation and suspension.
- Application registration.
- Role and permission changes.
- Token revocation.
- Provisioning changes.
- Administrative operations.

---

# 14. Testing and Acceptance Specification

## 14.1 Testing Levels

- Unit Testing.
- Integration Testing.
- API Testing.
- Database Constraint Testing.
- Tenant Isolation Testing.
- Security Testing.
- OAuth/OIDC Conformance Testing.
- Load Testing.
- End-to-End Testing.

## 14.2 Mandatory Tenant Isolation Tests

**TENANT-001:** The same username can exist in different organizations.

**TENANT-002:** Duplicate usernames within one organization are rejected.

**TENANT-003:** Multiple accounts may share the same email address.

**TENANT-004:** Accounts in different organizations have independent credentials.

**TENANT-005:** A user cannot be assigned to an application belonging to another organization.

**TENANT-006:** A role from one application cannot be assigned to another application.

**TENANT-007:** ORG-001 sessions cannot authenticate ORG-002 applications.

**TENANT-008:** Logging out of ORG-001 does not invalidate ORG-002 sessions.

**TENANT-009:** Provisioning cannot create users in an unintended organization.

**TENANT-010:** Client-supplied organization identifiers cannot override the organization resolved from the registered OAuth client.

**TENANT-011:** An ORG-001 token must not be accepted by an ORG-002 API merely because the token is otherwise valid.

**TENANT-012:** Suspended organizations cannot initiate new sessions or obtain new tokens.

## 14.3 Completion Criteria

A feature may be considered complete only when:

- Requirements are implemented.
- Relevant database migrations are applied.
- Required tests pass.
- Security requirements are addressed.
- Acceptance criteria are verified.
- API documentation is updated.
- Relevant technical documentation is updated.

---

# 15. Implementation Roadmap

## Phase 1: Project Foundation

- Initialize Go project.
- Initialize React project.
- Configure PostgreSQL.
- Configure Redis.
- Configure Docker.
- Configure application settings.
- Configure logging.
- Configure database migrations.
- Establish testing conventions.

## Phase 2: Database and Tenant Isolation

- Implement organization tables.
- Implement identity tables.
- Implement application tables.
- Implement authorization tables.
- Implement session tables.
- Implement provisioning tables.
- Implement audit tables.
- Add composite foreign keys.
- Add indexes and constraints.
- Create tenant-isolation tests.
- Seed test data for multiple organizations.

This phase must be completed and verified before OAuth/OIDC implementation.

## Phase 3: Organization Management

- Organization CRUD.
- Organization status.
- Organization settings.
- Organizational units.
- Administrative authorization.

## Phase 4: Identity Management

- User CRUD.
- User profiles.
- Credentials.
- Email management.
- Password reset.
- Email verification.
- Account lifecycle.
- MFA foundation.

## Phase 5: Application and Client Management

- Application registration.
- OAuth client registration.
- Redirect URI management.
- Client configuration.
- Scope management.

## Phase 6: Authorization

- Role management.
- Permission management.
- Role-permission mapping.
- User application access.
- Organizational scopes.
- Resource-level authorization.

## Phase 7: OAuth/OIDC

- Select and integrate provider library.
- Discovery.
- Authorization Code + PKCE.
- Token issuance.
- UserInfo.
- JWKS.
- Client Credentials.
- Revocation and introspection.
- Signing key management.

## Phase 8: Organization-Scoped SSO

- Client-to-organization resolution.
- Organization-specific login.
- Organization-bound sessions.
- Same-organization SSO.
- Cross-organization session isolation.
- Organization-wide logout.
- Back-Channel Logout.
- Refresh token rotation.

## Phase 9: User Provisioning

- CSV import.
- External source configuration.
- External identity mapping.
- Synchronization.
- Retry and error handling.
- Job history.

## Phase 10: Administration Portal

- Dashboard.
- Organization management.
- User management.
- Application management.
- Authorization management.
- Provisioning.
- Session management.
- Security and audit.

## Phase 11: Production Readiness

- Security assessment.
- OAuth/OIDC conformance.
- Tenant-isolation verification.
- Load testing.
- Multi-instance deployment.
- Monitoring and alerting.
- Backup and recovery.
- Documentation.

---

# 16. Feature Specification Template

Use this template when preparing the detailed specification for an individual feature.

## Feature Name

[Enter feature name]

## 1. Objective

Describe the purpose of this feature.

## 2. Scope

Describe what is included and excluded.

## 3. Actors and Permissions

List the users or services that interact with the feature and their permissions.

## 4. Functional Requirements

Assign unique requirement IDs.

Example:

FEATURE-001: The system shall...

FEATURE-002: The system shall...

## 5. Business Rules

Describe the business rules that must be enforced.

## 6. Workflows

Describe the expected process step by step.

## 7. Database Requirements

List entities, tables, relationships, constraints and indexes.

## 8. API Requirements

List endpoints, methods, authorization requirements and expected behavior.

## 9. Security Requirements

Describe authentication, authorization, validation, tenant isolation and audit requirements.

## 10. Error Handling

Describe validation errors, business errors, conflicts and failure scenarios.

## 11. Acceptance Criteria

Write clear, testable conditions for successful implementation.

## 12. Test Scenarios

List unit, integration, API and security tests.

## 13. Dependencies

List other features or modules required.

## 14. Out of Scope

Explicitly list what this feature will not implement.

---

# 17. Architectural Decision Records

Important decisions must be documented so that future changes do not unintentionally contradict the approved architecture.

## ADR-001: Organization-Specific Identity Model

**Status:** Accepted

**Decision:**

Every user account belongs to exactly one organization.

The same human may have multiple independent accounts across organizations.

**Consequences:**

- Username uniqueness is organization-scoped.
- Emails are not unique identity identifiers.
- Credentials are independent.
- Accounts are not automatically linked by matching email or username.

## ADR-002: Organization Resolution

**Status:** Accepted

**Decision:**

For normal application-initiated OAuth/OIDC login, the organization is resolved through:

OAuth Client → Application → Organization.

The client must not be allowed to override the organization by supplying an arbitrary organization identifier.

**Consequences:**

- Every application has one organization.
- Every OAuth client belongs to an application.
- Organization context is established by trusted IAM records.
- Direct IAM administration login requires a separate organization resolution mechanism.

## ADR-003: Organization-Scoped SSO

**Status:** Accepted

**Decision:**

SSO sessions are isolated by organization.

Applications belonging to the same organization may share an authentication session. Different organizations require independent sessions.

**Consequences:**

- Multiple organization sessions may coexist in a browser.
- Logout terminates the relevant organization's session.
- Other organizations' sessions remain active.

## ADR-004: Technology Stack

**Status:** Accepted

**Decision:**

Use Go, Chi, PostgreSQL, pgx, sqlc, React, TypeScript and Redis.

Use OAuth 2.0 and OpenID Connect through a mature provider library.

**Consequences:**

- Go is the primary backend language.
- PostgreSQL is the source of truth.
- React is the administrative frontend.
- OAuth/OIDC protocol implementation must rely on an appropriately selected provider library.

---

# 18. Documentation Maintenance

The specifications are version-controlled project documents.

The following rules apply:

1. All approved specifications must be committed to Git.
2. Changes to requirements must update the relevant specification.
3. Architectural changes must be documented through ADRs.
4. Database changes must update the database specification.
5. API changes must update the API specification.
6. Acceptance criteria must remain traceable to their requirements.
7. Outdated specifications must not be used as implementation references.
8. The project constitution must remain consistent with all approved architecture decisions.

**End of Initial Specification Pack**