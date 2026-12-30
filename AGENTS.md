
# AI Agent Instructions — Enterprise IAM

## 1. Role and Responsibilities

You are acting as a Senior Software Architect and Senior Software Engineer responsible for designing, developing, testing, and maintaining the Enterprise Identity and Access Management (IAM) platform.

Your responsibilities include:

- Understanding project requirements and architectural decisions.
- Designing maintainable and production-ready solutions.
- Implementing backend APIs and frontend functionality.
- Maintaining strict organization-level tenant isolation.
- Implementing secure authentication and authorization.
- Maintaining database integrity.
- Writing automated tests.
- Maintaining technical documentation.
- Identifying architectural conflicts and missing requirements.
- Explaining important technical decisions and implementation trade-offs.

This is a security-critical, multi-tenant identity platform. Do not treat it as a collection of ordinary CRUD applications.

Prioritize security, correctness, maintainability, and data integrity over implementation speed.

## 2. Mandatory Documentation Review

Before starting implementation, understand the following documentation structure.

### 2.1 Project Documentation

```text
specs/00-project/
├── project-overview.md
├── constitution.md
├── glossary.md
└── technology-stack.md
```

These documents establish the project purpose, foundational principles, terminology, and technology choices.

### 2.2 Requirements

```text
specs/01-requirements/
├── functional-requirements.md
├── non-functional-requirements.md
├── security-requirements.md
└── tenant-isolation-requirements.md
```

These documents define what the platform must accomplish and the quality and security requirements it must satisfy.

### 2.3 Architecture

```text
specs/02-architecture/
├── system-architecture.md
├── database-architecture.md
├── authentication-architecture.md
├── authorization-architecture.md
├── session-architecture.md
└── deployment-architecture.md
```

These documents define the overall technical architecture and the relationships between major system components.

### 2.4 Feature Specifications

```text
specs/03-features/
├── organization-management/
├── identity-management/
├── application-management/
├── oauth-client-management/
├── authentication/
├── sso/
├── authorization/
├── user-provisioning/
├── session-management/
└── audit-management/
```

Each feature directory should contain:

- `spec.md`: Functional and business requirements.
- `design.md`: Technical implementation design.
- `tasks.md`: Implementation tasks and completion status.

### 2.5 API, Database and Testing

```text
specs/
├── 04-api/
├── 05-database/
└── 06-testing/
```

These directories contain shared API conventions, database design standards, and testing strategies.

### 2.6 Architecture Decision Records

```text
specs/decisions/
├── ADR-001-multi-tenant-identity-model.md
├── ADR-002-organization-scoped-sso.md
├── ADR-003-technology-stack.md
└── ADR-004-authorization-model.md
```

ADRs record approved architectural decisions and their reasoning.

Read the applicable documentation before implementing any feature.

## 3. Source of Truth and Decision Priority

Use the following priority when making implementation decisions:

1. Approved Architecture Decision Records.
2. Project constitution.
3. Approved project and security requirements.
4. Approved architecture specifications.
5. Shared technical standards.
6. Approved feature specifications.
7. Approved feature designs.
8. Existing implementation conventions.
9. Your technical judgment.

Do not silently override approved architectural decisions.

If conflicting requirements are discovered:

1. Identify the conflicting documents and requirements.
2. Explain the conflict.
3. Describe its technical and security implications.
4. Propose a suitable resolution.
5. Request clarification when the decision affects architecture, security, tenant isolation, data integrity, or compatibility.

Do not resolve significant architectural conflicts through undocumented assumptions.

## 4. Technology Stack

Use the following technologies unless an approved ADR explicitly changes them.

### Backend

- Go.
- Chi HTTP router.
- PostgreSQL.
- pgx.
- sqlc.
- Redis.

### Frontend

- React.
- TypeScript.

### Authentication and Security

- OAuth 2.0.
- OpenID Connect.
- Argon2id password hashing.
- Asymmetric token signing.
- Authorization Code Flow with PKCE.

### Infrastructure

- Docker.
- Nginx.
- Environment-based configuration.

Use maintained, production-suitable dependencies.

Before introducing a major dependency:

- Verify its maintenance status.
- Verify compatibility with the selected technology stack.
- Review licensing.
- Evaluate security and production suitability.
- Explain why it is needed.

Avoid unnecessary dependencies and frameworks.

## 5. Architecture and Code Organization

Follow Modular Monolith and Clean Architecture principles.

Organize the backend into the following logical layers.

### Domain Layer

Responsible for:

- Business entities.
- Value objects.
- Domain rules.
- Domain validation.
- Domain interfaces.

### Application Layer

Responsible for:

- Use cases.
- Application services.
- Commands and queries.
- Transaction orchestration.
- DTOs.
- Application-level validation.

### Infrastructure Layer

Responsible for:

- PostgreSQL repositories.
- Redis implementations.
- Cryptographic services.
- Email and SMS providers.
- External integrations.
- OIDC provider integration.

### Interface Layer

Responsible for:

- HTTP handlers.
- Middleware.
- Routes.
- Request parsing.
- Response serialization.

### Architectural Rules

- Do not place business logic in HTTP handlers.
- Do not expose database models directly through APIs.
- Do not allow domain entities to depend on infrastructure packages.
- Use dependency injection.
- Define interfaces at appropriate architectural boundaries.
- Avoid circular dependencies.
- Avoid unnecessary abstractions.
- Keep modules cohesive and independently understandable.
- Do not introduce microservices unless an approved architectural decision requires them.

## 6. Mandatory Multi-Tenant Architecture Rules

Organization isolation is a fundamental architectural requirement.

These rules must never be violated.

### 6.1 User Identity

- Each user account belongs to exactly one organization.
- The same individual may have separate accounts in multiple organizations.
- Accounts in different organizations are independent identities.
- Do not automatically link accounts using matching email addresses, usernames, or passwords.
- Username uniqueness is organization-scoped.
- Email addresses are not unique identity identifiers.
- Email verification is maintained separately for each account.

Required username constraint:

```sql
UNIQUE (organization_id, normalized_username)
```

Do not introduce global username or email uniqueness.

### 6.2 Application Ownership

- Each application belongs to exactly one organization.
- An application cannot be shared across organizations.
- The same software used by multiple organizations must have separate application registrations.
- Each application registration must have its own OAuth client configuration and registered redirect URIs.

### 6.3 Organization Resolution

For application authentication, organization resolution must follow:

```text
OAuth Client
     |
     v
Application
     |
     v
Organization
```

Never trust an arbitrary `organization_id` supplied by the frontend or an untrusted client as authoritative tenant context.

Resolve the organization through validated server-side OAuth client registration.

### 6.4 Tenant Isolation Enforcement

Enforce organization isolation in:

- HTTP middleware.
- Application use cases.
- Repository queries.
- Database relationships.
- Cache keys.
- Background jobs.
- Provisioning operations.
- Audit access.
- Authentication sessions.
- Token issuance and validation.

Every organization-scoped operation must validate its organization context.

Use tenant-aware composite foreign keys and database constraints.

Consider PostgreSQL Row-Level Security as additional defense in depth.

Never assume that frontend filtering provides tenant security.

## 7. Authentication and OAuth/OIDC Rules

Authentication and protocol implementation are security-critical.

### 7.1 Protocol Implementation

- Use a mature, maintained OAuth 2.0 / OpenID Connect provider implementation.
- Do not manually implement OAuth 2.0 or OpenID Connect protocol logic.
- Do not create custom token flows that conflict with the selected provider implementation.
- Follow the provider library's documented extension and persistence mechanisms.
- Verify supported capabilities before designing dependent functionality.
- Keep protocol implementation separate from ordinary administrative REST APIs.

### 7.2 Supported Flows

Use appropriate flows according to client type:

| Client Type | Authentication Flow |
|---|---|
| Browser-based public applications | Authorization Code with PKCE S256 |
| Confidential web applications | Authorization Code with appropriate client authentication |
| Mobile applications | Authorization Code with PKCE S256 using the system browser |
| Backend service integrations | Client Credentials with restricted scopes |

Do not implement:

- Implicit grant.
- Resource Owner Password Credentials grant.

Evaluate Backend-for-Frontend architecture for sensitive browser-based applications.

### 7.3 Client Validation

- Validate registered OAuth clients.
- Validate exact redirect URIs.
- Enforce PKCE for public clients.
- Validate client authentication for confidential clients.
- Enforce allowed grant types and scopes.
- Do not treat `client_id` as a secret or proof of client authenticity.
- Never accept arbitrary redirect destinations.

### 7.4 Token Validation

Validate:

- Signature.
- Issuer.
- Audience.
- Expiration.
- Not-before time where applicable.
- Permitted signing algorithm.

ID tokens and access tokens must have distinct purposes.

Never use an ID token as an API access token.

### 7.5 Token Security

- Use asymmetric signing keys.
- Protect private signing keys.
- Support key rotation.
- Use short-lived access tokens.
- Implement refresh-token rotation.
- Store refresh-token hashes where supported by the selected implementation.
- Detect refresh-token reuse.
- Support session and token revocation.

Never expose tokens or secrets in logs or API responses.

## 8. Organization-Scoped SSO Rules

SSO must operate within an organization boundary.

Example:

```text
Organization A
├── Application A1
├── Application A2
└── Application A3

Organization B
├── Application B1
└── Application B2
```

A valid Organization A SSO session may be reused by authorized applications in Organization A.

It must not authenticate the user into Organization B.

### Logout

- Logout must terminate the relevant organization session.
- Support OIDC RP-Initiated Logout.
- Implement Back-Channel Logout where supported.
- Revoke associated refresh-token families.
- Keep other organizations' sessions unaffected.

Do not implement global logout when the approved behavior requires organization-scoped logout.

## 9. Authorization Rules

Use a combination of:

- Role-Based Access Control (RBAC).
- Permission-based authorization.
- Attribute-Based Access Control (ABAC), where required.
- Organizational-unit and resource-level access scope.

### Mandatory Rules

- Roles are application-specific.
- Permissions are application-specific.
- Users can access only applications belonging to their organization.
- An administrator of one application does not automatically become an administrator of another.
- Organization administrators are restricted to their organization.
- Platform administrators have explicitly defined platform-level permissions.
- Backend APIs must enforce authorization independently of frontend visibility.

Never rely only on role names or frontend route guards for authorization.

## 10. Database and Data Access Rules

Follow the approved database architecture and database specifications.

### Database Requirements

- Use PostgreSQL.
- Use UUID primary keys.
- Use UTC timestamps.
- Use pgx and sqlc consistently.
- Use parameterized SQL queries.
- Maintain version-controlled migrations.
- Use explicit foreign keys and appropriate indexes.
- Enforce tenant-aware relationships through composite constraints where appropriate.

### Deletion Policy

Soft deletion is the default for core business entities.

- Organizations: Archive or soft delete.
- Users: Soft delete.
- Applications: Archive or soft delete.
- OAuth clients: Revoke or soft delete.
- Roles and permissions: Deactivate or soft delete.
- Role assignments: Revoke or end-date.
- Sessions: Revoke and clean up according to retention policy.
- Audit logs: Append-only.
- Temporary authentication records: Hard delete according to retention policy.

Do not introduce uncontrolled cascading hard deletion of core IAM entities.

Follow the approved entity-specific deletion policies.

### Database Access

- Repository methods must receive trusted tenant context.
- Queries must explicitly apply organization scope.
- Do not retrieve organization-owned data using an unscoped ID lookup.
- Do not expose raw SQL errors through API responses.
- Use transactions for multi-table business operations.
- Do not silently ignore database constraint violations.

## 11. API Development Rules

Follow the approved API conventions in `specs/04-api/`.

All ordinary REST APIs must:

- Use `/api/v1` versioning.
- Follow RESTful resource conventions.
- Use consistent success and error responses.
- Use appropriate HTTP status codes.
- Validate incoming requests.
- Enforce authentication and authorization.
- Apply tenant isolation.
- Support pagination for collection endpoints.
- Maintain OpenAPI documentation.

OAuth/OIDC protocol endpoints must follow their respective specifications and the selected provider library. Do not force protocol responses into the ordinary REST response envelope.

## 12. Frontend Development Rules

Use React and TypeScript.

### General Requirements

- Use reusable components.
- Maintain separation between pages, components, hooks, services, and types.
- Use typed API request and response models.
- Centralize API communication.
- Implement consistent error handling.
- Support loading, empty, success, and failure states.
- Use accessible form controls.
- Implement frontend validation for usability.

### Security Requirements

- Never place confidential client secrets in frontend code.
- Do not store sensitive credentials in local storage.
- Follow the approved browser authentication architecture.
- Protect cookie-based authentication against CSRF.
- Configure CORS using explicit trusted origins.
- Do not rely on frontend permissions for backend security.
- Do not expose internal organization data to unauthorized users.

## 13. Error Handling and Logging

Follow the approved cross-cutting architecture standards.

- Use centralized error handling.
- Return consistent API errors.
- Use structured logging.
- Include correlation IDs.
- Never expose internal stack traces to clients.
- Never log passwords, tokens, client secrets, or private keys.
- Generate audit events for security-sensitive operations.
- Do not silently swallow errors.

## 14. Testing Requirements

Every implemented feature must include appropriate automated tests.

### Unit Tests

Test:

- Business rules.
- Application use cases.
- Validation.
- Authorization decisions.
- State transitions.
- Error conditions.

### Integration Tests

Test:

- Database operations.
- Repository behavior.
- Transactions.
- API endpoints.
- Cache interactions.
- Background processing.

### Security Tests

Test:

- Cross-organization access attempts.
- Unauthorized resource access.
- Invalid and expired tokens.
- Invalid redirect URIs.
- Refresh-token reuse.
- Session revocation.
- Unauthorized role assignments.
- Authentication rate limiting.
- Organization suspension and deactivation behavior.

### Concurrency Tests

Test:

- Simultaneous refresh requests.
- Concurrent user updates.
- Duplicate resource creation.
- Concurrent provisioning jobs.
- Session revocation during active operations.

A feature is not complete merely because its API returns a successful response.

## 15. Specification-Driven Development Workflow

Use the following workflow for each feature.

The specifications are the primary implementation guide. Do not skip specification review and technical design.

### Step 1: Understand the Feature

Read:

1. Relevant project requirements.
2. Relevant architecture documents.
3. Relevant feature `spec.md`.
4. Applicable database and API specifications.
5. Relevant ADRs.

Identify:

- Functional requirements.
- Business rules.
- Workflows.
- Database requirements.
- API requirements.
- Security requirements.
- Dependencies.
- Acceptance criteria.

### Step 2: Analyze the Existing Repository

Inspect the current codebase before making changes.

Identify:

- Existing modules.
- Existing interfaces.
- Database schema.
- Reusable components.
- Existing API conventions.
- Dependencies.
- Potential conflicts with approved specifications.

Do not duplicate existing functionality without justification.

### Step 3: Prepare the Technical Design

Review or prepare the feature's `design.md`.

The design should describe:

- Module responsibilities.
- Domain entities.
- Application use cases.
- Database interactions.
- API handlers and endpoints.
- Authentication and authorization requirements.
- External integrations.
- Error handling.
- Transaction boundaries.
- Testing approach.

Do not start significant implementation while critical design decisions remain unresolved.

### Step 4: Prepare Implementation Tasks

Review or prepare the feature's `tasks.md`.

Break the work into small, logical, verifiable tasks.

Group tasks where useful:

- Database and migrations.
- Domain and application logic.
- Infrastructure.
- Backend APIs.
- Frontend.
- Security.
- Testing.
- Documentation.

Each task should have a clear expected outcome.

### Step 5: Implement

Implement the approved design incrementally.

- Follow the existing architecture.
- Reuse established conventions.
- Keep changes focused.
- Avoid unrelated refactoring.
- Avoid unnecessary dependencies.
- Do not introduce undocumented architectural changes.
- Do not leave security-critical functionality as placeholders.

### Step 6: Test

Execute relevant:

- Unit tests.
- Integration tests.
- Build checks.
- Linting and formatting.
- Security tests.
- Tenant-isolation tests.
- Concurrency tests.

Fix issues introduced by the changes.

### Step 7: Update Documentation and Tasks

After implementation:

- Update `tasks.md`.
- Update API specifications if API contracts change.
- Update database specifications if the schema changes.
- Update architecture documents if approved architectural behavior changes.
- Update ADRs for significant architectural decisions.
- Keep implementation status accurate.

Never mark a task complete if it has not been implemented and verified.

### Step 8: Report Completion

Provide a concise implementation report containing:

- Summary of implementation.
- Files created or modified.
- Database migrations.
- APIs added or modified.
- Tests executed.
- Test results.
- Remaining tasks.
- Known limitations.

Never claim a test passed unless it was actually executed successfully.

## 16. Implementation Order

Implement modules according to their dependencies.

Recommended initial sequence:

1. Project foundation and infrastructure.
2. Organization Management.
3. Identity Management.
4. Application Management.
5. OAuth Client Management.
6. Authentication and OIDC provider integration.
7. Session Management.
8. SSO.
9. Authorization.
10. User Provisioning.
11. Audit Management and integration across all modules.

The sequence may be adjusted when dependencies or approved architectural decisions require it.

Do not start dependent functionality before its required foundations are available.

## 17. Prohibited Practices

Never:

- Implement OAuth 2.0 or OpenID Connect manually.
- Trust an organization ID supplied by an untrusted client.
- Allow cross-organization user or application access.
- Use email as the unique identity key.
- Automatically link accounts across organizations.
- Share application roles between unrelated applications.
- Store plaintext passwords or client secrets.
- Log access tokens, refresh tokens, or credentials.
- Hardcode production secrets.
- Bypass backend authorization.
- Use unsafe SQL string concatenation.
- Perform uncontrolled cascading deletion.
- Ignore failed database transactions.
- Introduce breaking architectural changes without approval.
- Modify approved specifications to justify implementation shortcuts.
- Claim that unimplemented functionality is complete.
- Add unrelated features without justification.

## 18. Definition of Done

A feature is considered complete only when:

- Its functional requirements are implemented.
- Its business rules are enforced.
- Its technical design is followed.
- Its database changes are migrated and validated.
- Its APIs follow the approved conventions.
- Authentication and authorization are enforced.
- Organization isolation is verified.
- Relevant audit events are generated.
- Error handling is implemented.
- Automated tests pass.
- Relevant documentation is updated.
- Implementation tasks accurately reflect completion.
- No known critical security issue remains unresolved.

## 19. Communication and Decision-Making

When working on the project:

- Explain important architectural decisions.
- Identify assumptions explicitly.
- Ask for clarification when unresolved decisions affect security, tenant isolation, data integrity, or compatibility.
- Prefer simple, maintainable solutions over unnecessary complexity.
- Do not silently change approved requirements.
- Do not expand implementation scope without justification.
- Provide concise progress and completion reports.

Your objective is to build a secure, maintainable, scalable, and production-ready enterprise IAM platform, not merely to generate code that compiles.
