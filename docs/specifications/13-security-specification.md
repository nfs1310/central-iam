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
