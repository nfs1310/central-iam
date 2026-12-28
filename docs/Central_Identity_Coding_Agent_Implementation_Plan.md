# Central Identity Platform
## Coding Agent Implementation Specification

**Project:** Centralized Identity and Access Management (IAM)  
**Backend:** ASP.NET Core 10  
**Frontend:** React + TypeScript  
**Database:** PostgreSQL  
**Identity:** ASP.NET Core Identity  
**Authorization server:** OpenIddict  
**Architecture:** Clean Architecture + CQRS/MediatR  
**Deployment:** Hybrid (on-premises and cloud)

---

# 1. Project Objective

Build a production-grade centralized Identity and Access Management platform that provides authentication, authorization, and Single Sign-On (SSO) for multiple independent business applications.

The platform must support:

- Angular applications with ASP.NET Core APIs.
- React applications with ASP.NET Core APIs.
- Mobile applications.
- Desktop applications.
- Server-side web applications.
- Third-party OAuth 2.0 / OpenID Connect clients.
- Service-to-service authentication.

The platform must be independently deployable and must not depend on any particular business application. It must support on-premises and cloud deployment while maintaining one authoritative identity provider.

Do not implement authentication using custom JWT-generation endpoints. Use OpenIddict for OAuth 2.0 and OpenID Connect protocol implementation and ASP.NET Core Identity for user account management.

# 2. Mandatory Technology Stack

## Backend

- .NET 10 LTS
- ASP.NET Core Web API
- ASP.NET Core Identity
- OpenIddict
- Entity Framework Core
- Npgsql PostgreSQL provider
- MediatR for CQRS
- FluentValidation
- Serilog
- NSwag / OpenAPI

## Frontend

- React
- TypeScript
- Vite
- React Router
- TanStack Query
- Zustand
- React Hook Form
- Zod
- Material UI (MUI)
- Axios or Fetch API
- Vitest
- React Testing Library
- Playwright

## Database

- PostgreSQL
- UUID primary keys
- EF Core migrations
- Separate PostgreSQL schemas for logical modules
- Appropriate indexes, constraints, and foreign keys

## Deployment

- Docker
- Docker Compose for local development
- Linux and Windows hosting support where applicable
- Reverse proxy support
- HTTPS
- Environment-specific configuration

Keep EF Core, its design package, and the Npgsql provider on compatible versions. Pin and document tested package versions.

# 3. Architectural Principles

Implement Clean Architecture with these backend projects:

1. `CentralIdentity.Domain`
2. `CentralIdentity.Application`
3. `CentralIdentity.Infrastructure`
4. `CentralIdentity.Server`
5. `CentralIdentity.Admin.Api`

Create the React administration frontend:

6. `central-identity-admin`

The dependency direction must be:

```text
Domain <- Application <- Infrastructure

Server    -> Application + Infrastructure
Admin.Api -> Application + Infrastructure
```

- **Domain:** Core entities, enums, constants, and business rules. Must not depend on EF Core, ASP.NET Core, Identity, OpenIddict, or infrastructure implementations.
- **Application:** Use cases, interfaces, DTOs, validation, CQRS handlers, and authorization abstractions.
- **Infrastructure:** EF Core persistence, ASP.NET Core Identity implementation, OpenIddict persistence, repositories, and external integrations.
- **Server:** Interactive authentication, SSO, OAuth/OIDC endpoints, login, logout, and consent.
- **Admin.Api:** Secured administrative APIs for users, applications, roles, permissions, sessions, and audit logs.
- **React:** Administration UI. It must communicate with the Admin API and must never access PostgreSQL directly.

Keep authentication protocol handling separate from administrative business operations. Use dependency injection and extension methods to keep `Program.cs` maintainable. Use CQRS where it adds value, without unnecessary abstractions or overengineering.

# 4. Authentication Architecture

Use:

- ASP.NET Core Identity for users, password hashing, roles, account lockout, and account security.
- OpenIddict for OAuth 2.0 and OpenID Connect.
- Authorization Code Flow with PKCE for public browser, mobile, and desktop clients.
- Authorization Code Flow for confidential server-side clients.
- Client Credentials Flow for machine-to-machine communication.

Do not implement:

- Implicit flow.
- Resource Owner Password Credentials flow.
- Custom token-generation endpoints.
- Embedded client secrets in browser applications.
- Custom cryptographic implementations.

Configure the appropriate protocol endpoints:

- `/.well-known/openid-configuration`
- `/connect/authorize`
- `/connect/token`
- `/connect/logout`
- `/connect/userinfo`
- `/connect/revocation`

Configure appropriate scopes, including:

- `openid`
- `profile`
- `email`
- `roles`
- Application-specific scopes

Support access tokens, refresh tokens, token expiration, refresh-token rotation, and revocation.

Configure token issuer, audience, signing certificates, and encryption credentials. Never use development certificates or development signing keys in production.

Ensure all API consumers validate token signature, issuer, audience, and expiration.

Configure secure authentication cookies, including `Secure`, `HttpOnly`, and appropriate `SameSite` settings. Implement proper OIDC logout behavior, including application session cleanup and centralized sign-out.

# 5. Identity and User Management

Extend ASP.NET Core Identity using GUID keys:

```csharp
ApplicationUser : IdentityUser<Guid>
ApplicationRole : IdentityRole<Guid>
```

`ApplicationUser` should support:

- `Id`
- `UserName`
- `Email`
- `FirstName`
- `LastName`
- `DisplayName`
- `EmployeeId` (optional)
- `PhoneNumber`
- `IsActive`
- `IsDeleted`
- `CreatedAt`
- `UpdatedAt`
- `LastLoginAt`
- Security-related metadata

Use UUID identity keys consistently.

Do not replace ASP.NET Core Identity's password hashing implementation.

Implement:

- User creation and updates.
- User activation and deactivation.
- Account locking.
- Password changes and resets.
- Email confirmation and changes.
- MFA enrollment and verification.
- User search, filtering, pagination, and sorting.
- User-role assignments.
- Application access assignments.
- Login history.

Do not implement password storage manually. Do not use soft deletion as a replacement for account security controls. Deactivated accounts must be denied new authentication and appropriately handled during existing sessions.

# 6. Existing User Migration

Support migration of existing users from multiple independent applications.

Create an `ExternalUserIdentifier` entity with:

- `Id`
- `UserId`
- `ApplicationId`
- `ExternalUserId`
- `CreatedAt`

Add unique constraints to prevent duplicate external identifiers.

Migration requirements:

1. Support importing users from SQL Server and PostgreSQL.
2. Preserve existing application user IDs.
3. Identify duplicate users.
4. Support verified account linking.
5. Support legacy password-hash verification where technically compatible.
6. Rehash passwords using ASP.NET Core Identity after successful legacy authentication.
7. Support forced password resets when legacy hashes cannot be migrated safely.
8. Generate migration reports.
9. Log migration errors without logging credentials or password hashes.
10. Make migration operations repeatable and idempotent.

Never assume identical email addresses automatically prove that two accounts belong to the same person.

Do not delete existing application accounts during migration.

# 7. Application Management

Create application registration and management functionality.

Each application should support:

- Application ID.
- Application name.
- Description.
- Application type.
- Client ID.
- Client authentication method.
- Allowed redirect URIs.
- Allowed post-logout redirect URIs.
- Allowed scopes.
- Allowed grant types.
- Allowed response types.
- Client status.
- Created date.
- Updated date.

Support these client categories:

- Public SPA clients.
- Confidential server-side clients.
- Mobile clients.
- Desktop clients.
- Machine-to-machine clients.

Use OpenIddict application registrations as the authoritative protocol client registrations. Create application metadata entities and establish a reliable relationship between business application records and OpenIddict registrations.

Validate redirect URIs exactly against registered values. Never use wildcard redirect URI matching.

Do not store client secrets in plaintext. Use appropriate secret hashing or secure credential storage according to the OpenIddict client configuration. Implement client secret rotation and revocation.

# 8. Authorization Architecture

Implement hybrid authorization using:

1. Role-Based Access Control (RBAC).
2. Permission-Based Access Control.

Authorization must be application-specific. A user can have different roles in different applications.

Example:

| User | Application | Role |
|---|---|---|
| User A | Recruitment | Administrator |
| User A | Complaint Management | Officer |
| User A | Project Management | Viewer |

Being an Administrator in one application must not automatically grant administrative access to other applications.

Create these entities:

- `Application`
- `ApplicationUser`
- `ApplicationRole`
- `Permission`
- `ApplicationUserRole`
- `ApplicationRolePermission`
- `ApplicationUserPermission` (optional direct permission assignments)

Define permissions using a consistent naming convention.

Examples:

```text
Employee.View
Employee.Create
Employee.Update
Employee.Delete

Complaint.View
Complaint.Create
Complaint.Assign
Complaint.Resolve

Report.View
Report.Export
```

Implement:

- Application-specific role management.
- Permission creation and management.
- Role-permission assignments.
- User-role assignments.
- Optional direct user permissions.
- Permission evaluation services.
- Dynamic ASP.NET Core authorization policies.
- Authorization handlers.
- Permission caching with invalidation.
- Audit logging of authorization changes.

Create a permission requirement and authorization handler. Support policy usage such as:

```csharp
[Authorize(Policy = "Complaint.Assign")]
```

Ensure that the application context is validated. A permission granted in Application A must never automatically authorize the same operation in Application B.

Do not treat a role name supplied by a client as proof of authorization.

# 9. Database Architecture

Use PostgreSQL with Npgsql and EF Core.

Use these PostgreSQL schemas:

| Schema | Responsibility |
|---|---|
| `identity` | Users, roles, user-role relationships, claims, logins |
| `applications` | Applications, application users, application roles |
| `authorization` | Permissions, role permissions, user permissions |
| `openid` | OpenIddict applications, authorizations, tokens, scopes |
| `audit` | Audit logs, login history, security events |

Configure Identity and OpenIddict persistence using EF Core.

Use UUID primary keys consistently and `timestamptz` for UTC timestamps.

Configure:

- Foreign keys.
- Unique constraints.
- Indexes.
- Concurrency controls.
- Delete behaviors.
- Required field constraints.

Keep OpenIddict entities within its own schema. Do not manually recreate OpenIddict token, authorization, application, or scope tables. Use OpenIddict's EF Core integration and official entity configuration.

Implement database migrations. Use separate connection configurations for development, testing, and production.

Never hardcode credentials. Implement safe database initialization and controlled migration execution. Do not automatically delete or recreate production databases.

# 10. Audit and Security Monitoring

Create audit logging for:

- Successful and failed login.
- Logout.
- Password changes and resets.
- Account lockout.
- Account activation/deactivation.
- MFA changes.
- User creation and updates.
- Role creation and updates.
- Permission changes.
- Application registration.
- Client secret rotation.
- Token revocation.
- Administrative actions.
- User access changes.

Audit records should include:

- Event ID.
- User ID, if available.
- Application ID, if applicable.
- Event type.
- Event timestamp.
- IP address where available.
- User agent where appropriate.
- Result.
- Relevant resource identifiers.
- Correlation ID.

Never log passwords, raw tokens, client secrets, private keys, or other sensitive credentials.

Implement retention and archival strategies.

# 11. React Administration Portal

Build a production-grade React + TypeScript administration portal using MUI and a feature-based modular architecture.

Required modules:

1. Dashboard.
2. User Management.
3. Application Management.
4. Role Management.
5. Permission Management.
6. Application Access Management.
7. Session Management.
8. Audit Logs.
9. Security Settings.
10. System Configuration.

Implement:

- Responsive layout.
- Sidebar navigation.
- Header and account menu.
- Data tables.
- Server-side pagination.
- Search and filtering.
- Create/edit dialogs.
- Form validation.
- Loading indicators.
- Error handling.
- Toast notifications.
- Confirmation dialogs.
- Permission-based navigation.
- Protected routes.

Use TanStack Query for server state. Use Zustand only for appropriate client-side state. Use React Hook Form and Zod for form validation. Centralize API communication.

Do not duplicate authorization business logic in the frontend. Frontend permissions are for UI visibility; backend authorization is authoritative.

For browser authentication, prefer a secure Backend-for-Frontend (BFF)/session-cookie architecture for the administration portal. Do not store access tokens or refresh tokens in `localStorage`.

If using a direct SPA OIDC client instead of a BFF, use Authorization Code with PKCE and an explicitly reviewed token-storage strategy.

# 12. Authentication Interface

The Identity Server must provide an interactive login interface.

Initially, use ASP.NET Core-hosted Razor Pages for login, logout, and consent. This keeps authentication cookies and antiforgery protections within the Identity Server.

A React-based authentication interface can be introduced later if required, provided it integrates with the server-owned authentication session securely.

Required screens:

- Login.
- Logout.
- Access denied.
- Consent.
- Forgot password.
- Reset password.
- Email confirmation.
- MFA verification.
- Account locked.
- Session expired.

The authentication interface must be responsive and support enterprise branding.

# 13. API Standards

Use RESTful API conventions and consistent response structures.

Implement:

- Appropriate HTTP status codes.
- Pagination.
- Filtering.
- Sorting.
- Request validation.
- Global exception handling.
- Problem Details responses.
- API versioning.
- Correlation IDs.
- OpenAPI documentation.

Secure all administrative APIs. Use policy-based authorization for administrative operations.

Do not expose internal exceptions, database details, or secrets in API responses. Implement rate limiting on sensitive endpoints.

# 14. Logging and Error Handling

Use Serilog.

Implement:

- Structured logging.
- Console logging.
- Rolling file logging where appropriate.
- Correlation IDs.
- Request logging.
- Exception logging.
- Authentication event logging.

Use ASP.NET Core `IExceptionHandler` or a centralized exception middleware.

Never return stack traces or sensitive exception details to clients in production.

# 15. Deployment Architecture

Support:

- On-premises deployment.
- Cloud deployment.
- Docker-based deployment.
- Reverse proxy deployment.
- Multiple application instances.

Create Dockerfiles for backend services and frontend builds.

Create Docker Compose for local development with:

- PostgreSQL.
- Identity Server.
- Admin API.
- React Admin Portal.

Configure environment variables and secret management.

Use a canonical HTTPS issuer URL accessible to all applications.

Use shared signing and encryption credentials across Identity Server replicas. Configure shared ASP.NET Core Data Protection keys where required.

Use a managed or properly secured PostgreSQL primary/standby architecture for production high availability.

Do not create two independent writable identity databases for on-premises and cloud deployments.

# 16. Testing Requirements

Implement unit, integration, security, and end-to-end tests.

## Unit tests

- User management.
- Application management.
- Role management.
- Permission evaluation.
- Validators.
- Authorization handlers.

## Integration tests

- PostgreSQL persistence.
- Identity registration.
- Login.
- OIDC authorization.
- Token issuance.
- Refresh-token rotation.
- Token revocation.
- API authorization.
- Application-specific permissions.
- Account deactivation.
- Logout.

Use PostgreSQL-backed integration tests rather than relying exclusively on EF Core InMemory.

## Security tests

- Invalid credentials.
- Brute-force protection.
- Unauthorized application access.
- Invalid redirect URIs.
- Invalid issuer and audience.
- Expired tokens.
- Replayed refresh tokens.
- Cross-application permission escalation.
- Disabled account access.
- CSRF and CORS protections.

## Frontend tests

- Login behavior.
- Protected routes.
- Form validation.
- Permission-based navigation.
- User CRUD.
- Application CRUD.
- Role and permission management.

# 17. Coding Standards

- Follow SOLID principles.
- Use asynchronous APIs where appropriate.
- Use `CancellationToken` in application and infrastructure operations.
- Use dependency injection.
- Avoid static service locators.
- Avoid unnecessary repository abstractions over EF Core.
- Keep controllers thin.
- Put business rules in appropriate application/domain layers.
- Use DTOs instead of exposing EF entities.
- Validate all incoming requests.
- Use nullable reference types.
- Use consistent naming conventions.
- Avoid magic strings.
- Keep configuration out of source code.
- Add XML documentation to public API contracts.
- Keep code readable and maintainable.

# 18. Documentation Requirements

Maintain:

- `README.md`
- `ARCHITECTURE.md`
- `DATABASE.md`
- `SECURITY.md`
- `API.md`
- `IMPLEMENTATION_STATUS.md`
- `CHANGELOG.md`

Create Architecture Decision Records (ADRs) for significant architectural decisions.

# 19. Implementation Workflow

Implement the system incrementally. Do not generate the entire project in one step.

For every phase:

1. Inspect the existing repository and its current state.
2. Review the architecture and implementation plan.
3. Create or update the necessary files.
4. Implement the functionality.
5. Build the affected projects.
6. Run relevant automated tests.
7. Fix compilation and test failures.
8. Review security implications.
9. Update documentation.
10. Summarize the completed work.

Never silently skip failed tests. Never claim functionality is complete unless it has been implemented and verified.

Before making architectural changes, explain the reason and document the decision.

Update `IMPLEMENTATION_STATUS.md` after each completed phase.

# 20. Implementation Phases

## Phase 1 – Solution Structure and Development Environment

Deliverables:

- Create .NET solution and projects.
- Establish Clean Architecture references.
- Configure nullable reference types and common build settings.
- Create React + TypeScript + Vite application.
- Configure Git and `.gitignore`.
- Create initial documentation.

Acceptance criteria:

- All .NET projects compile.
- React application builds.
- No circular project references.
- No committed secrets.
- README contains setup instructions.

## Phase 2 – PostgreSQL, EF Core, and Database Configuration

Deliverables:

- Configure Npgsql.
- Create `ApplicationDbContext`.
- Configure UUID keys.
- Configure PostgreSQL schemas.
- Configure Identity and OpenIddict persistence.
- Add EF Core migrations.
- Add initial database setup.

Acceptance criteria:

- Database can be created from migrations.
- Constraints and indexes are verified.
- Development, test, and production configuration are separated.

## Phase 3 – ASP.NET Core Identity

Deliverables:

- Implement custom user and role entities.
- Configure password policy.
- Configure account lockout.
- Implement user and account management.
- Implement initial administrator provisioning.

Acceptance criteria:

- User creation and account management work.
- Identity password hashing is used.
- Disabled accounts cannot authenticate.

## Phase 4 – OpenIddict Authorization Server

Deliverables:

- Configure OpenIddict server.
- Implement OIDC discovery.
- Configure authorization, token, logout, userinfo, and revocation endpoints.
- Configure scopes and resources.
- Configure signing and encryption credentials.
- Implement client registration foundations.

Acceptance criteria:

- Discovery document is accessible.
- Authorization Code + PKCE works.
- Tokens are issued and validated.
- Refresh and revocation flows work.
- Production credentials are not hardcoded.

## Phase 5 – Authentication and SSO

Deliverables:

- Login and logout.
- Authentication cookies.
- Email verification.
- Password reset.
- MFA.
- Session handling.
- SSO integration with two test applications.

Acceptance criteria:

- Users can authenticate centrally.
- A second application can reuse the central SSO session.
- Logout behavior is tested.
- Disabled users cannot obtain new tokens.

## Phase 6 – Application and Client Management

Deliverables:

- Application registry.
- Client registration.
- Redirect URI management.
- Scope and grant management.
- Client credential management.
- Secret rotation and revocation.

Acceptance criteria:

- Applications can be registered and managed.
- Invalid redirect URIs are rejected.
- Public and confidential clients are handled appropriately.

## Phase 7 – RBAC and Permission-Based Authorization

Deliverables:

- Application-specific roles.
- Permission registry.
- Role-permission assignments.
- User-role assignments.
- Optional direct user permissions.
- Dynamic authorization policies.
- Permission caching and invalidation.

Acceptance criteria:

- Users can have different roles in different applications.
- Unauthorized application access is rejected.
- Permission checks work in .NET APIs.
- Cross-application permission escalation is prevented.

## Phase 8 – Administrative API

Deliverables:

- User APIs.
- Application APIs.
- Role APIs.
- Permission APIs.
- Application access APIs.
- Session APIs.
- Audit APIs.
- API documentation.

Acceptance criteria:

- All administrative APIs are secured.
- Validation and error handling are consistent.
- Pagination and filtering work.

## Phase 9 – React Administration Portal

Deliverables:

- Dashboard.
- User management.
- Application management.
- Role and permission management.
- Session management.
- Audit logs.
- Responsive UI.

Acceptance criteria:

- Management operations use secured APIs.
- Forms and tables have validation and error states.
- Frontend visibility respects permissions.
- Backend authorization remains authoritative.

## Phase 10 – Existing User Migration

Deliverables:

- SQL Server and PostgreSQL import tools.
- External identity mapping.
- Duplicate detection.
- Legacy password migration strategy.
- Migration reports.

Acceptance criteria:

- Existing user IDs remain mapped.
- Duplicate accounts are handled safely.
- Migration is repeatable and idempotent.
- Existing applications are not destructively modified.

## Phase 11 – External Application Integrations

Deliverables:

- Angular + .NET integration example.
- React + .NET integration example.
- Mobile integration documentation.
- Desktop integration documentation.
- Server-side web application example.
- Client Credentials service-to-service example.

Acceptance criteria:

- Multiple client types authenticate successfully.
- APIs validate tokens correctly.
- Application-specific authorization works.

## Phase 12 – Production Deployment and Security Testing

Deliverables:

- Docker deployment.
- Reverse proxy configuration.
- HTTPS and certificate management.
- Monitoring.
- Backup and recovery.
- High-availability design.
- Security testing.
- Deployment documentation.

Acceptance criteria:

- HTTPS is enforced.
- Production signing keys are secured.
- Multi-instance configuration is validated.
- Backup restoration is tested.
- Security tests pass.

# 21. Initial Execution Instruction

Start with **Phase 1 only**.

Inspect the repository before creating files.

If the repository is empty, create the solution structure and projects. If it already contains work, preserve existing implementation and adapt it rather than overwriting it.

Create the solution, establish project references, configure nullable reference types and common build settings, initialize Git configuration, and prepare the React application.

Do not implement authentication, database entities, or OpenIddict functionality in Phase 1.

At the end of Phase 1, provide:

1. Created directory structure.
2. Created project list.
3. Project dependency diagram.
4. Installed dependencies.
5. Build results.
6. Test results.
7. Outstanding issues.
8. Next implementation steps.

Wait for explicit approval before proceeding to Phase 2.

---

# 22. Additional Architectural Recommendations

Enforce the following architectural decisions throughout implementation.

## 22.1 Single authoritative identity provider

Although deployment is hybrid, on-premises and cloud applications should authenticate against one canonical issuer.

Do not independently deploy two identity providers with unrelated signing keys and user databases.

## 22.2 Separate identity from application authorization

The Identity Server establishes who the user is. Each application remains responsible for its own business rules and resource-level authorization.

The central authorization platform manages application access, application roles, and shared permission assignments.

## 22.3 Prefer BFF for sensitive browser applications

For the React administration portal, a Backend-for-Frontend architecture with secure, HttpOnly cookies is preferable to storing long-lived tokens in browser storage.

The OIDC protocol should remain server-side in this model.

## 22.4 Avoid oversized JWT permission claims

For a large enterprise platform, JWTs should contain essential identity and authorization context, not thousands of permissions.

Use a controlled permission service with caching and invalidation.

## 22.5 Plan for organizational units

Consider an organizational-unit abstraction for future departmental access controls, but do not introduce complex multi-tenancy unless there is a genuine requirement.

## 22.6 Keep protocol and application data responsibilities clear

OpenIddict owns protocol-level application, authorization, scope, and token persistence. The IAM application owns business metadata, user access, application roles, permissions, and audit records.

Maintain explicit relationships between these records rather than duplicating protocol state.

---

# 23. Instructions for OpenCode or Other Coding Agents

Create an `AGENTS.md` file in the repository root with the following instructions:

```markdown
# Agent Instructions

Before making code changes, read:

- docs/PROJECT_SPECIFICATION.md
- docs/ARCHITECTURE.md, if available
- docs/IMPLEMENTATION_STATUS.md, if available

Mandatory rules:

1. Follow the approved Clean Architecture design.
2. Use ASP.NET Core 10, React + TypeScript, and PostgreSQL.
3. Use ASP.NET Core Identity and OpenIddict for authentication.
4. Do not implement custom JWT generation.
5. Follow OAuth 2.0 and OpenID Connect best practices.
6. Implement application-specific RBAC and permission-based authorization.
7. Keep React independent of backend implementation.
8. Never store secrets in source code.
9. Never overwrite existing working code without justification.
10. Do not skip builds or tests.
11. Do not proceed to the next phase without completing and verifying the current phase.
12. Update IMPLEMENTATION_STATUS.md after each completed phase.
13. Document architectural decisions.
14. Report deviations from the specification.
15. Do not claim functionality is complete unless tested.

Start with Phase 1 only.

At the end of each phase, provide:
- Implementation summary.
- Files created or modified.
- Dependencies added.
- Build results.
- Test results.
- Security considerations.
- Outstanding issues.
- Next phase proposal.

Wait for explicit approval before proceeding to the next phase.
```

## 23.1 Recommended initial agent prompt

After creating `AGENTS.md` and `docs/PROJECT_SPECIFICATION.md`, instruct your agent:

```text
Read AGENTS.md and docs/PROJECT_SPECIFICATION.md completely.

Inspect the existing repository and determine whether any implementation already exists.

Begin Phase 1 only.

Establish the .NET 10 Clean Architecture solution, project references,
React + TypeScript frontend structure, common configuration and documentation.

Follow the project specification strictly.

Do not implement authentication, database entities or OpenIddict
functionality yet.

Build all .NET projects, build the React application, run available
tests and fix any issues.

Update docs/IMPLEMENTATION_STATUS.md with the actual implementation results.

At completion, present the directory structure, project dependencies,
installed packages, build/test results and outstanding architectural questions.

Do not proceed to Phase 2 without my approval.
```

# 24. Recommended Development Workflow

Work with the coding agent one phase at a time.

| Your instruction | Agent responsibility |
|---|---|
| Start Phase 1 | Create solution and frontend foundation |
| Approve Phase 1, start Phase 2 | Implement PostgreSQL and Identity |
| Approve Phase 2, start Phase 3 | Configure OpenIddict |
| Approve Phase 3, start Phase 4 | Implement authentication and SSO |
| Continue phase by phase | Build, test, document, and verify each module |

Do not instruct the agent to implement all phases in one execution.

The most important milestones are a reliable identity foundation, secure OIDC implementation, application-specific authorization, and a controlled migration path for existing applications.

---

**Final project principle:** Build a reusable enterprise identity platform, not merely a login service. Every business application should be able to delegate authentication to this platform while retaining control over its own business logic and resource-level authorization.
