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