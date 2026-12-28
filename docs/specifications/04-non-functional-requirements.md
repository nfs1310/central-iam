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