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
