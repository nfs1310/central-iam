# 6. Database Specification

## 6.1 Database Design Principles

- Shared PostgreSQL database initially.
- Logical tenant isolation.
- UUID primary keys.
- Explicit relationships and constraints.
- Organization-aware composite foreign keys.
- Non-unique email indexes.
- Organization-scoped username uniqueness.
- UTC timestamps.
- Database migrations for all structural changes.

## 6.2 Organization Tables

Proposed tables:

- organizations
- organizational_units
- organization_settings
- organization_domains

## 6.3 Identity Tables

Proposed tables:

- users
- user_profiles
- user_emails
- user_credentials
- user_external_identities
- user_organizational_units
- user_mfa_methods
- user_security_settings

Important constraints:

```sql
UNIQUE (organization_id, id)

UNIQUE (organization_id, normalized_username)
```

The `users` table must permit the same username in different organizations.

The `user_emails` table must not have a unique constraint on email or normalized email.

Example index:

```sql
CREATE INDEX ix_user_emails_normalized_email
ON user_emails (normalized_email);
```

Email verification must be maintained per account.

## 6.4 Application and OAuth Tables

Proposed tables:

- applications
- oauth_clients
- oauth_client_secrets
- oauth_redirect_uris
- oauth_client_scopes
- application_settings

Every application must have a non-null organization identifier.

Required constraint:

```sql
UNIQUE (organization_id, id)
```

An OAuth client belongs to an application, and its organization is resolved through that application.

## 6.5 Authorization Tables

Proposed tables:

- application_roles
- permissions
- role_permissions
- user_application_roles
- user_application_permissions
- resource_scope_assignments
- access_policies

Role and permission assignments must be application-specific and organization-safe.

## 6.6 Session and OAuth Persistence Tables

Proposed tables:

- oauth_sessions
- oauth_session_clients
- oauth_authorization_codes
- oauth_refresh_tokens
- oauth_consents
- login_history
- security_events

Session ownership must be associated with the correct organization and organization-specific user.

## 6.7 Provisioning Tables

Proposed tables:

- provisioning_sources
- provisioning_jobs
- provisioning_job_items
- external_user_mappings

External identity matching must use authoritative external identifiers.

Example uniqueness:

```sql
UNIQUE (organization_id, source_id, external_user_id)
```

## 6.8 Audit and Configuration Tables

Proposed tables:

- audit_logs
- signing_keys
- system_settings
- notification_templates

The detailed schema, indexes, foreign keys and constraints must be documented in the dedicated database specification before implementation.
