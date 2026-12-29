# central-identity
Centralized Enterprise IAM Platform providing secure authentication, SSO, OAuth 2.0 / OpenID Connect, and application-specific role and permission management using ASP.NET Core 10, OpenIddict, React, and PostgreSQL.

## Mandatory Development Standards

Before implementing any feature, read and follow:

1. `standards/database-design.md`
2. `standards/api-conventions.md`
3. `standards/cross-cutting-concerns.md`

These documents define mandatory database, API, security,
and implementation conventions for the entire IAM platform.

Feature specifications define individual module requirements
and must remain consistent with these shared standards.

If a conflict or missing technical decision is identified,
report it before implementing the affected functionality.
