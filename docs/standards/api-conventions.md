
# API Development and Design Conventions

## 1. Purpose

This document defines the API design and implementation standards for the Centralized Enterprise IAM Platform.

All backend modules must follow these conventions to ensure consistent request handling, response structures, validation, authentication, authorization, error handling, and API documentation.

## 2. API Architecture

- Backend language: Go
- HTTP router: Chi
- API style: RESTful JSON APIs
- API format: OpenAPI
- API versioning: URL-based versioning
- Default API version: `/api/v1`
- Content type: `application/json`
- Character encoding: UTF-8
- All public API endpoints must use HTTPS in deployed environments.

OAuth 2.0 and OpenID Connect protocol endpoints must follow their protocol specifications and the selected provider library's implementation. They are not required to use the application's ordinary REST response envelope.

## 3. URL and Resource Naming

Use lowercase, plural resource names.

Examples:

```text
/api/v1/organizations
/api/v1/users
/api/v1/applications
/api/v1/oauth-clients
/api/v1/roles
/api/v1/permissions
/api/v1/provisioning-sources
/api/v1/audit-logs
```

Use nested routes when the parent-child relationship is meaningful.

Examples:

```text
/api/v1/organizations/{organizationID}/users
/api/v1/organizations/{organizationID}/applications
/api/v1/applications/{applicationID}/oauth-clients
/api/v1/applications/{applicationID}/roles
```

Avoid deeply nested routes. Prefer a maximum of two or three resource levels.

Use:

- `GET` to retrieve resources.
- `POST` to create resources or initiate actions.
- `PUT` to replace a resource.
- `PATCH` to partially update a resource.
- `DELETE` to delete or deactivate a resource, according to the resource lifecycle policy.

Use action endpoints only when an operation is not naturally represented by ordinary resource updates.

Examples:

```text
POST /api/v1/users/{userID}/activate
POST /api/v1/users/{userID}/reset-password
POST /api/v1/sessions/{sessionID}/revoke
POST /api/v1/oauth-clients/{clientID}/rotate-secret
```

## 4. Standard Success Response

Use a consistent response structure for ordinary REST APIs.

Example:

```json
{
  "success": true,
  "message": "User retrieved successfully.",
  "data": {
    "id": "uuid",
    "username": "john.doe",
    "status": "ACTIVE"
  },
  "meta": null
}
```

For collection responses:

```json
{
  "success": true,
  "message": "Users retrieved successfully.",
  "data": [
    {
      "id": "uuid",
      "username": "john.doe",
      "status": "ACTIVE"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 100,
      "total_pages": 5
    }
  }
}
```

Rules:

- `success` indicates whether the request succeeded.
- `message` provides a human-readable summary.
- `data` contains the requested resource or result.
- `meta` contains pagination or additional metadata.
- Do not expose internal database entities directly.
- Use dedicated request and response DTOs.
- Do not include password hashes, client secret hashes, refresh tokens, private keys, or internal security data.

## 5. Standard Error Response

Use a consistent error structure.

```json
{
  "success": false,
  "message": "The request could not be processed.",
  "error": {
    "code": "VALIDATION_ERROR",
    "details": [
      {
        "field": "username",
        "message": "Username is required."
      }
    ],
    "correlation_id": "request-correlation-id"
  }
}
```

Error responses must not expose stack traces, SQL statements, secrets, internal file paths, or sensitive implementation details.

## 6. HTTP Status Codes

Use appropriate HTTP status codes.

| Status | Meaning | Example |
|---|---|---|
| 200 | OK | Resource retrieved or updated |
| 201 | Created | Resource created |
| 202 | Accepted | Background job accepted |
| 204 | No Content | Successful deletion or action without response body |
| 400 | Bad Request | Invalid request format |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Authenticated user lacks permission |
| 404 | Not Found | Resource not found or not accessible |
| 409 | Conflict | Duplicate username or conflicting state |
| 422 | Unprocessable Entity | Business-rule validation failure |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server error |
| 503 | Service Unavailable | Required service temporarily unavailable |

Do not use `200 OK` for failed operations.

## 7. Error Code Standards

Use stable machine-readable error codes.

Recommended common codes:

| Code | Description |
|---|---|
| VALIDATION_ERROR | Request validation failed |
| UNAUTHENTICATED | Authentication required |
| INVALID_TOKEN | Token is invalid |
| TOKEN_EXPIRED | Token has expired |
| ACCESS_DENIED | Insufficient permissions |
| RESOURCE_NOT_FOUND | Resource not found |
| RESOURCE_CONFLICT | Resource conflicts with existing data |
| DUPLICATE_USERNAME | Username already exists in organization |
| ORGANIZATION_SUSPENDED | Organization is suspended |
| USER_INACTIVE | User account is not active |
| APPLICATION_INACTIVE | Application is not active |
| CLIENT_INVALID | OAuth client is invalid |
| REDIRECT_URI_INVALID | Redirect URI is not registered |
| RATE_LIMIT_EXCEEDED | Request limit exceeded |
| INTERNAL_ERROR | Unexpected internal error |

Feature modules may define additional codes. Codes must remain stable once exposed to API consumers.

## 8. Pagination, Sorting and Filtering

Collection endpoints must support pagination when results may be large.

Recommended query parameters:

```text
?page=1&page_size=20
```

Optional parameters:

```text
?search=john
&status=ACTIVE
&sort_by=created_at
&sort_order=desc
```

Rules:

- Default page: `1`.
- Default page size: `20`.
- Maximum page size: `100`, unless a specific endpoint has a documented exception.
- Validate page and page size.
- Use allowlisted sorting fields.
- Never concatenate raw client-provided sort expressions into SQL.
- Apply organization scope before filtering, sorting, and pagination.
- Return pagination metadata.
- Use cursor pagination for high-volume or frequently changing datasets when appropriate.

## 9. Request Validation

Validate all incoming requests at the API boundary and enforce business rules in the application/domain layer.

Validation must cover:

- Required fields.
- Data types and formats.
- String length limits.
- UUID format.
- Email syntax.
- Password policy.
- Enum and status values.
- Array sizes and duplicate items.
- Date/time validity.
- Resource ownership and organization scope.
- Allowed state transitions.
- OAuth redirect URI and client configuration rules.

Do not rely on frontend validation for security or data integrity.

Use parameterized SQL queries. Never construct SQL from untrusted input.

## 10. Authentication Middleware

Protected APIs must use centralized authentication middleware.

The middleware must:

1. Read the bearer token or supported authenticated session.
2. Validate token signature using trusted signing keys.
3. Validate issuer.
4. Validate audience.
5. Validate expiry and relevant time claims.
6. Validate permitted signing algorithm.
7. Extract the authenticated subject and trusted organization context.
8. Build a request-scoped authentication context.
9. Reject invalid or expired credentials.

Do not trust an organization ID supplied in an ordinary request body or query string as proof of tenant access.

The organization context must come from a validated token or an authorized server-side resolution process.

## 11. Authorization Middleware

Authorization must be enforced on the backend.

Support:

- Role-based authorization.
- Permission-based authorization.
- Organization-level scope.
- Application-level scope.
- Organizational-unit scope.
- Resource-level authorization where required.

Example permission identifiers:

```text
organization.view
organization.update
user.view
user.create
user.update
user.suspend
application.view
application.create
oauth_client.manage
role.assign
audit.view
provisioning.execute
```

The final permission catalogue is managed by the authorization module.

Frontend route guards and hidden UI controls are not security boundaries.

## 12. Tenant Context

Every authenticated request must have a trusted organization context when accessing organization-owned resources.

The backend must:

- Resolve the organization from trusted authentication/client context.
- Confirm the user's organization membership.
- Apply tenant filters to repository queries.
- Validate the organization relationship of referenced resources.
- Reject cross-organization access.
- Avoid leaking whether inaccessible resources exist in another organization.

For direct IAM administration, organization selection must be validated against the administrator's authorized organization scope.

## 13. API Versioning

Use URL-based versioning:

```text
/api/v1/...
```

Rules:

- Introduce a new major API version for breaking changes.
- Maintain backward compatibility within the same major version where practical.
- Document deprecated endpoints.
- Provide a migration period before removing deprecated endpoints.
- Keep OAuth/OIDC protocol versioning separate from internal REST API versioning.

## 14. Idempotency

Operations that may be retried by clients or external systems should support idempotency where appropriate.

Examples:

- Provisioning job submission.
- Bulk user import.
- External synchronization.
- Sensitive administrative operations that may be retried after a network timeout.

For supported endpoints, accept an `Idempotency-Key` header and persist the result for a defined retention period.

Repeated requests using the same key and equivalent request must not create duplicate effects.

## 15. File and Bulk Data APIs

For CSV or Excel imports:

- Enforce file size and type restrictions.
- Validate file content, not only extension or MIME type.
- Use safe temporary storage.
- Prevent path traversal and unsafe filenames.
- Scan uploaded files where supported.
- Provide a preview or validation stage before execution.
- Return a job identifier for long-running processing.
- Provide row-level success and failure information.
- Never include passwords or secrets in import files or logs.

## 16. Rate Limiting

Apply rate limiting to sensitive and resource-intensive endpoints.

At minimum, protect:

- Login and authentication attempts.
- Password recovery.
- MFA verification.
- Token issuance and refresh.
- Client credential authentication.
- Bulk provisioning.
- Administrative export operations.

Use Redis or another suitable shared mechanism when multiple IAM instances are deployed.

Return `429 Too Many Requests` with an appropriate retry indication when applicable.

## 17. API Documentation

- Maintain OpenAPI documentation.
- Document request and response schemas.
- Document authentication requirements.
- Document permission requirements for administrative endpoints.
- Document status codes and error codes.
- Provide examples for important operations.
- Do not publish internal-only administrative endpoints as public APIs without authorization.

The OpenAPI specification must be updated with each API change.

## 18. Logging and Correlation

Every API request should have a correlation ID.

- Accept a validated incoming correlation ID or generate one.
- Include it in response error details where appropriate.
- Include it in structured request logs.
- Propagate it to internal services and background jobs.
- Do not log access tokens, passwords, client secrets, or other sensitive credentials.

## 19. Acceptance Criteria

- All ordinary REST APIs follow the standard response structure.
- Error responses use stable error codes.
- HTTP status codes are used correctly.
- Collection endpoints support consistent pagination.
- Authentication and authorization are enforced on protected endpoints.
- Tenant context cannot be overridden by untrusted request data.
- Request validation is implemented on the backend.
- SQL queries are parameterized.
- Sensitive endpoints have appropriate rate limits.
- OpenAPI documentation is maintained.
- API integration tests cover success, validation, authorization, and tenant-isolation scenarios.
