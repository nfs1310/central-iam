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
