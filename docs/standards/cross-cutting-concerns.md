
# Cross-Cutting Concerns and Implementation Standards

## 1. Purpose

This document defines technical and operational standards that apply across all modules of the Centralized Enterprise IAM Platform.

These standards ensure consistent handling of logging, transactions, auditing, configuration, caching, concurrency, notifications, exception handling, and background processing.

All feature modules must follow these requirements.

## 2. Backend Architecture

The backend must follow a Modular Monolith architecture with Clean Architecture principles.

### 2.1 Architectural Layers

- **Domain Layer:** Business entities, value objects, domain rules, and interfaces.
- **Application Layer:** Use cases, application services, commands, queries, and DTOs.
- **Infrastructure Layer:** PostgreSQL, Redis, cryptography, email, SMS, and external integrations.
- **Interface Layer:** HTTP handlers, middleware, request validation, and API routing.

### 2.2 Dependency Rules

- Domain must not depend on infrastructure or HTTP frameworks.
- Application depends on domain abstractions.
- Infrastructure implements interfaces defined by the inner layers.
- HTTP handlers invoke application use cases.
- Database access must not be placed directly inside HTTP handlers.
- Business rules must not be implemented exclusively in frontend components.

## 3. Logging

Use structured logging throughout the application.

### 3.1 Logging Requirements

Logs must include relevant contextual fields:

- Timestamp.
- Log level.
- Service/component.
- Environment.
- Message.
- Correlation ID.
- Organization ID, where applicable.
- User ID, where applicable.
- Request or job identifier.

Use consistent log levels:

| Level | Purpose |
|---|---|
| DEBUG | Detailed development and diagnostic information |
| INFO | Normal application operations |
| WARN | Unexpected but recoverable situations |
| ERROR | Failed operations requiring investigation |

### 3.2 Security Logging Restrictions

Never log:

- Passwords.
- Access tokens.
- Refresh tokens.
- Authorization codes.
- Client secrets.
- Private signing keys.
- MFA secrets or recovery codes.
- Database credentials.
- Sensitive personal information unless strictly necessary and protected.

Do not log complete HTTP authorization headers or raw authentication cookies.

### 3.3 Request Logging

HTTP middleware should record:

- HTTP method.
- Route pattern.
- Status code.
- Execution duration.
- Correlation ID.
- Organization context, if available.
- Authenticated user ID, if available.

Avoid logging sensitive request and response bodies.

### 3.4 Log Storage

Logs should be written to standard output in structured JSON format so that Docker and centralized log-management systems can collect them.

Production logs should be retained and rotated according to operational policy.

Application logs and security audit records are separate systems. Security-sensitive actions must also generate audit events.

## 4. Transaction Management

Use database transactions for operations involving multiple related database changes.

Examples include:

- Creating an organization and its default settings.
- Creating a user and associated profile and credentials.
- Creating an application and its initial configuration.
- Assigning roles and permissions.
- Rotating OAuth client secrets.
- Revoking a session and its associated refresh-token family.
- Executing provisioning batches.

### 4.1 Transaction Rules

- Begin transactions at the application use-case boundary where practical.
- Keep transactions as short as possible.
- Commit only when all required database operations succeed.
- Roll back when any required operation fails.
- Do not perform slow external network calls while holding database locks.
- Use appropriate isolation levels.
- Handle transaction and serialization conflicts with controlled retries.
- Ensure retries do not produce duplicate side effects.

### 4.2 External Operations

When an operation involves both database changes and an external service, use an appropriate reliable integration pattern.

Examples:

- Transactional outbox for publishing events.
- Background jobs for email and SMS delivery.
- Retry mechanisms for temporary external-service failures.

Do not assume a database transaction can roll back an email, SMS, or external API request that has already succeeded.

## 5. Audit Integration

All modules must integrate with the centralized audit-management mechanism.

### 5.1 Auditable Operations

At minimum, audit:

- Organization creation, update, suspension, and activation.
- User creation, update, suspension, activation, and deletion requests.
- Password changes and reset operations.
- MFA enrollment, removal, and verification failures where appropriate.
- Application registration and configuration changes.
- OAuth client creation, update, suspension, and secret rotation.
- Role and permission creation, assignment, and revocation.
- Login success and failure.
- Logout and session revocation.
- Provisioning execution and results.
- Security policy changes.

### 5.2 Audit Event Structure

Audit events should contain:

- Event ID.
- Organization ID, when applicable.
- Actor ID and actor type.
- Action.
- Target type and target ID.
- Outcome.
- Timestamp in UTC.
- Correlation ID.
- Source IP, when appropriate.
- Safe contextual metadata.

### 5.3 Audit Reliability

- Important audit events must not be silently discarded.
- Audit records must not be editable through ordinary administrative APIs.
- Failed operations must be audited when they represent meaningful security or administrative events.
- Secrets and credentials must never be included in audit metadata.
- Platform-wide events must be distinguishable from organization-specific events.

For critical operations, define whether the audit record must be committed in the same database transaction as the business change or through a reliable transactional outbox.

## 6. Configuration Management

Use environment-based configuration.

### 6.1 Configuration Categories

Configuration should cover:

- Application environment.
- HTTP server settings.
- PostgreSQL connection settings.
- Redis connection settings.
- Logging configuration.
- Token lifetimes.
- Session lifetimes.
- Password and MFA policies.
- Email and SMS provider settings.
- OAuth/OIDC provider settings.
- Rate limits.
- CORS settings.
- External integration settings.

### 6.2 Configuration Rules

- Do not hardcode environment-specific values.
- Do not commit production secrets to source control.
- Validate required configuration at application startup.
- Fail fast when critical configuration is missing or invalid.
- Use secure secret-management mechanisms for production credentials.
- Separate development, testing, staging, and production configuration.
- Do not expose secrets through diagnostic endpoints.

Organization-specific policies should be stored in the database rather than environment variables when they need to be managed through the IAM administration interface.

## 7. Caching

Use Redis for distributed caching and coordination where appropriate.

### 7.1 Suitable Cache Data

Potential cache candidates include:

- Organization configuration.
- Application metadata.
- OAuth client metadata.
- Public signing-key metadata.
- Role and permission definitions.
- Frequently accessed policy information.
- Rate-limit counters.
- Temporary distributed coordination data.

### 7.2 Cache Rules

- Cache keys must include the appropriate organization and application context.
- Never allow cached tenant data to be returned to another organization.
- Define expiration periods.
- Invalidate or update caches after relevant database changes.
- Use versioning or another invalidation strategy for authorization policies.
- Do not treat Redis as the authoritative source for permanent identity or authorization data.

### 7.3 Authentication and Session Caching

Authentication-related caching must be designed carefully.

- Do not rely on stale cached permissions for sensitive authorization decisions.
- Revocation-sensitive operations must use a mechanism that provides the required freshness.
- Essential session state must have a durable persistence strategy.
- Redis availability failures must be handled according to the security requirements of the affected operation.

## 8. Concurrency and Distributed Coordination

The IAM platform may run multiple backend instances behind a load balancer.

The application must not depend on in-memory state for coordination across instances.

### 8.1 Concurrency Controls

Use appropriate mechanisms for:

- Optimistic locking.
- Unique database constraints.
- Atomic updates.
- Transaction isolation.
- Distributed locks, only when necessary.
- Idempotent background jobs.

### 8.2 Important Concurrent Operations

Pay particular attention to:

- Simultaneous login attempts.
- Refresh-token rotation.
- Refresh-token reuse detection.
- Password changes and resets.
- Concurrent role assignments.
- OAuth client secret rotation.
- Provisioning synchronization.
- Session revocation.
- Organization suspension.

### 8.3 Refresh-Token Rotation

Refresh-token rotation must be atomic.

When a refresh token is successfully used:

1. Validate the token and its family.
2. Ensure it has not already been consumed or revoked.
3. Issue the replacement token.
4. Mark the previous token as consumed or revoked.
5. Persist the replacement and its relationship to the previous token.
6. Detect reuse of an already-consumed token.
7. Revoke the token family when reuse indicates a security violation, according to the configured security policy.

Concurrent refresh requests must not allow the same token to produce multiple valid replacement chains.

## 9. Background Jobs

Use background processing for long-running or retryable operations.

Examples:

- User provisioning and synchronization.
- Bulk imports.
- Email delivery.
- SMS delivery.
- Audit archival.
- Expired-session cleanup.
- Expired authorization-code cleanup.
- Refresh-token cleanup.
- Security notifications.

### 9.1 Job Requirements

Each job should support:

- Unique job ID.
- Organization context, where applicable.
- Job type.
- Status.
- Creation and execution timestamps.
- Retry count.
- Error information.
- Execution summary.

### 9.2 Reliability

- Jobs must be idempotent where possible.
- Retry temporary failures using controlled backoff.
- Define maximum retry attempts.
- Distinguish permanent failures from temporary failures.
- Avoid logging secrets or sensitive user data.
- Provide operational visibility into failed jobs.
- Ensure a job cannot process data belonging to an unauthorized organization.

## 10. Notifications

Use a centralized notification service for email and SMS delivery.

### 10.1 Notification Types

Potential notifications include:

- Account activation.
- Email verification.
- Password reset.
- Password change confirmation.
- MFA-related security alerts.
- New login or suspicious activity alerts.
- Organization administrator notifications.
- Provisioning job completion or failure.
- OAuth client secret rotation notifications.

### 10.2 Notification Templates

Templates should support:

- Organization branding.
- Event-specific content.
- Configurable language.
- Dynamic but validated template parameters.
- Secure links with expiration.
- Clear sender information.

Do not include passwords, raw tokens, or confidential credentials in notification content.

### 10.3 Delivery Handling

- Queue notifications for background processing.
- Record delivery status.
- Retry temporary failures.
- Prevent duplicate notifications where possible.
- Apply rate limits to sensitive notification types.
- Avoid exposing sensitive account information through email or SMS.

## 11. Exception Handling

Use centralized error handling.

### 11.1 Error Categories

Handle at least:

- Validation errors.
- Authentication errors.
- Authorization errors.
- Business-rule violations.
- Resource-not-found errors.
- Database errors.
- External-service errors.
- Unexpected internal errors.

### 11.2 Error Handling Rules

- Return consistent API error responses.
- Map known application errors to appropriate HTTP status codes.
- Log unexpected exceptions with correlation IDs.
- Never expose stack traces to API consumers.
- Never return raw database errors to clients.
- Preserve useful internal diagnostic information in secure logs.
- Ensure transactions are rolled back when required.
- Do not silently ignore unexpected errors.

### 11.3 Error Ownership

Domain and application layers should return meaningful application errors.

The HTTP layer should translate those errors into API responses.

Infrastructure errors should be wrapped or translated without exposing implementation details.

## 12. Security Standards

Security must be considered across all modules.

### 12.1 Password Security

- Use Argon2id for password hashing.
- Use appropriate parameters based on deployment capacity and security policy.
- Never store plaintext passwords.
- Use secure password-reset workflows.
- Apply password policy and rate limiting.

### 12.2 Token and Key Security

- Use asymmetric signing keys.
- Protect private keys using a suitable secret store or key-management service.
- Support key rotation.
- Validate issuer, audience, signature, expiry, and permitted algorithm.
- Use short-lived access tokens.
- Rotate refresh tokens.
- Never log token values.

### 12.3 Web Security

- Enforce HTTPS in deployed environments.
- Configure secure, HttpOnly, SameSite cookies.
- Apply CSRF protection where cookie-based authentication is used.
- Configure CORS using explicit trusted origins.
- Prevent open redirects.
- Apply appropriate security headers.
- Validate all untrusted input.
- Apply rate limiting to sensitive endpoints.

### 12.4 Multi-Tenant Security

- Resolve organization context from trusted server-side information.
- Validate organization membership for every relevant operation.
- Prevent cross-organization database queries.
- Include tenant context in cache keys.
- Prevent cross-organization session associations.
- Test tenant isolation explicitly.

## 13. Health Checks and Observability

Expose operational health endpoints.

Recommended endpoints:

```text
/health/live
/health/ready
```

### Liveness

Indicates whether the application process is running.

### Readiness

Indicates whether the instance can accept requests based on required dependencies and startup initialization.

Readiness checks may verify PostgreSQL and other critical dependencies. Avoid exposing detailed infrastructure information publicly.

### Observability

Monitor:

- Request count and latency.
- HTTP error rates.
- Authentication success and failure rates.
- Token issuance and refresh failures.
- Active sessions.
- Database connection pool utilization.
- Redis availability and latency.
- Background job failures.
- Email and SMS delivery failures.
- Provisioning performance.
- Security events.

Use correlation IDs to connect logs, audit events, and background job activity.

## 14. Graceful Shutdown

When the application receives a shutdown signal:

1. Stop accepting new requests.
2. Allow in-flight requests to complete within a configured timeout.
3. Stop accepting new background jobs.
4. Complete or safely release active jobs.
5. Close database and Redis connections.
6. Flush logs and other buffered output.
7. Exit cleanly.

Do not terminate active operations in a way that leaves partially committed business data.

## 15. Data Retention and Cleanup

Define retention policies for:

- Expired sessions.
- Consumed authorization codes.
- Expired and revoked refresh tokens.
- Login history.
- Audit records.
- Provisioning job history.
- Temporary import files.
- Notification delivery records.

Cleanup operations must not remove records that are still required for security investigations, legal retention, or operational recovery.

Audit retention must follow the organization's approved retention policy.

## 16. Testing Standards

All modules must include appropriate tests.

### Unit Tests

Test:

- Domain rules.
- Application use cases.
- Validation.
- Permission evaluation.
- Token-related business logic.
- State transitions.
- Error mapping.

### Integration Tests

Test:

- PostgreSQL operations.
- Redis integration.
- Transaction behavior.
- Background jobs.
- Notification integrations.
- Database constraints.
- Cache invalidation.

### Security Tests

Test:

- Cross-organization access attempts.
- Unauthorized role assignments.
- Invalid and expired tokens.
- Refresh-token reuse.
- Session revocation.
- Password-reset abuse.
- Rate-limit enforcement.
- Invalid redirect URIs.
- Unauthorized application access.

### Concurrency Tests

Test:

- Simultaneous refresh requests.
- Concurrent user updates.
- Concurrent provisioning jobs.
- Duplicate resource creation.
- Simultaneous role assignment and revocation.

## 17. Deployment and Environment Standards

The deployment architecture should support:

- Nginx or an equivalent reverse proxy/load balancer.
- Multiple stateless Go API instances.
- PostgreSQL as the primary persistent database.
- Redis for distributed caching and coordination.
- React-based administration interface.
- Centralized logging and monitoring.
- Protected signing-key storage.
- Automated database migration execution.
- Database backup and restoration procedures.

Production deployment must include TLS, secure environment configuration, resource limits, health checks, and graceful shutdown.

## 18. Acceptance Criteria

- All modules use the defined architectural layers.
- Structured logging is implemented consistently.
- Sensitive credentials are never written to logs.
- Multi-table operations use appropriate transactions.
- Important administrative and security actions generate audit events.
- Configuration is externalized and validated.
- Cache keys respect organization and application boundaries.
- Cache invalidation is implemented for relevant changes.
- Concurrent security-sensitive operations are handled safely.
- Background jobs support status tracking and controlled retries.
- Notifications are delivered through a centralized service.
- Exception handling provides consistent API errors.
- Health and readiness endpoints are available.
- Graceful shutdown is implemented.
- Unit, integration, security, and concurrency tests cover relevant behavior.
