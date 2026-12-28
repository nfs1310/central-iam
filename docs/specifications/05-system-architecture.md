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
