
# Database Design Standards

## 1. Purpose

This document defines the database architecture, entity relationships, table conventions, constraints, indexes, and data-integrity requirements for the Centralized Enterprise Identity and Access Management (IAM) Platform.

All feature modules must follow these standards. Feature-specific specifications may introduce additional tables and fields, but must not contradict the rules defined here.

## 2. Database Technology

- Database: PostgreSQL
- Primary key: UUID
- Database access: pgx and sqlc
- Schema migration: Version-controlled migration scripts
- Timestamps: UTC
- Database architecture: One shared database with logical organization-level tenant isolation.
- Transaction management: Explicit database transactions for operations involving multiple related records.

## 3. Core Database Principles

### 3.1 Organization Isolation

Every organization-owned record must be associated with an `organization_id`, directly or through a parent entity.

The system must ensure that:

- Users belong to one organization.
- Applications belong to one organization.
- OAuth clients belong to applications.
- Application roles and permissions belong to applications.
- User application-role assignments cannot cross organization boundaries.
- Sessions cannot associate a user with an application belonging to another organization.
- Provisioning mappings and audit records remain organization-scoped.

Organization isolation must be enforced at both application and database levels.

### 3.2 Identity Separation

The same individual may have separate user accounts in multiple organizations.

These accounts must be independent identities.

The system must not automatically link accounts based on matching email addresses, usernames, or passwords.

### 3.3 Naming Conventions

- Table names: plural, lowercase snake_case.
- Column names: lowercase snake_case.
- Primary keys: `id`.
- Foreign keys: `{referenced_entity}_id`.
- Boolean fields: descriptive names such as `is_active` or `is_verified`.
- Timestamp fields: `created_at`, `updated_at`, `deleted_at`.
- Status fields: use a documented set of values.
- Indexes: `ix_{table}_{column}`.
- Unique constraints: `uq_{table}_{columns}`.
- Foreign key constraints: `fk_{table}_{referenced_table}`.

### 3.4 Common Columns

Organization-owned tables should normally include:

- `id UUID PRIMARY KEY`
- `organization_id UUID NOT NULL`
- `created_at TIMESTAMPTZ NOT NULL`
- `updated_at TIMESTAMPTZ NOT NULL`
- `created_by UUID NULL`
- `updated_by UUID NULL`

Not every table requires every common column. Junction tables, immutable audit records, and protocol persistence tables may use a more appropriate structure.

## 4. Entity Groups and Table Definitions

The following represents the logical database model. Feature modules may extend these entities when necessary.

### 4.1 Organization Management

#### organizations

Stores registered organizations.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| code | VARCHAR(50) | Required, unique, normalized |
| name | VARCHAR(200) | Required |
| status | VARCHAR(30) | Required |
| description | TEXT | Optional |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

#### organization_settings

Stores organization-specific configuration.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required, FK |
| setting_key | VARCHAR(150) | Required |
| setting_value | JSONB | Required |
| updated_at | TIMESTAMPTZ | Required |

Unique constraint: `(organization_id, setting_key)`.

#### organization_domains

Stores verified domains associated with an organization, if domain verification is enabled.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required, FK |
| domain | VARCHAR(255) | Required |
| is_verified | BOOLEAN | Required |
| verified_at | TIMESTAMPTZ | Optional |

Domain ownership must be verified before it can be used for any domain-based organization discovery or policy.

#### organizational_units

Stores an organization's internal organizational hierarchy.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required, FK |
| parent_id | UUID | Optional, self-reference |
| code | VARCHAR(100) | Required |
| name | VARCHAR(200) | Required |
| status | VARCHAR(30) | Required |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Unique constraint: `(organization_id, code)`.

Parent and child units must belong to the same organization.

### 4.2 Identity Management

#### users

Stores organization-specific user accounts.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required, FK |
| username | VARCHAR(150) | Required |
| normalized_username | VARCHAR(150) | Required |
| status | VARCHAR(30) | Required |
| is_email_verified | BOOLEAN | Default false |
| last_login_at | TIMESTAMPTZ | Optional |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Constraints:

- Unique `(organization_id, normalized_username)`.
- Unique `(organization_id, id)` to support tenant-aware composite foreign keys.
- Do not enforce global username uniqueness.
- Do not enforce email uniqueness through this table.

#### user_profiles

Stores profile information separately from authentication credentials.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Required, FK |
| first_name | VARCHAR(150) | Optional |
| last_name | VARCHAR(150) | Optional |
| display_name | VARCHAR(200) | Optional |
| phone_number | VARCHAR(30) | Optional |
| profile_image_url | TEXT | Optional |
| updated_at | TIMESTAMPTZ | Required |

One profile per user.

#### user_emails

Stores one or more email addresses for a user.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required |
| user_id | UUID | Required |
| email | VARCHAR(320) | Required |
| normalized_email | VARCHAR(320) | Required |
| is_verified | BOOLEAN | Default false |
| is_primary | BOOLEAN | Default false |
| created_at | TIMESTAMPTZ | Required |

Email addresses must not have a uniqueness constraint. Multiple accounts, including accounts in the same organization, may share an email address.

Use a non-unique index on `normalized_email`.

#### user_credentials

Stores password credential information.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| user_id | UUID | Required, unique FK |
| password_hash | TEXT | Required |
| password_changed_at | TIMESTAMPTZ | Required |
| must_change_password | BOOLEAN | Default false |

Passwords must never be stored in plain text or reversible encrypted form.

#### user_external_identities

Stores mappings to external identity providers.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required |
| user_id | UUID | Required |
| provider | VARCHAR(100) | Required |
| provider_subject | VARCHAR(255) | Required |
| created_at | TIMESTAMPTZ | Required |

Unique constraint: `(organization_id, provider, provider_subject)`.

External identity matching must use a stable provider subject, not email alone.

#### user_organizational_units

Associates users with organizational units.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required |
| user_id | UUID | Required |
| organizational_unit_id | UUID | Required |
| is_primary | BOOLEAN | Default false |

Use composite foreign keys to ensure that the user and organizational unit belong to the same organization.

### 4.3 Application Management

#### applications

Stores application registrations.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | Required, FK |
| code | VARCHAR(100) | Required |
| name | VARCHAR(200) | Required |
| description | TEXT | Optional |
| base_url | TEXT | Optional |
| status | VARCHAR(30) | Required |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Constraints:

- Unique `(organization_id, code)`.
- Unique `(organization_id, id)`.
- Each application belongs to exactly one organization.
- The same software deployed for multiple organizations must have separate application records.

#### application_settings

Stores application-specific settings.

Fields: `id`, `application_id`, `setting_key`, `setting_value JSONB`, `updated_at`.

Unique constraint: `(application_id, setting_key)`.

### 4.4 OAuth Client Management

#### oauth_clients

Stores OAuth 2.0 / OpenID Connect client registrations.

| Column | Type | Rules |
|---|---|---|
| id | UUID | Primary key |
| application_id | UUID | Required, FK |
| client_id | VARCHAR(255) | Required, unique |
| client_name | VARCHAR(200) | Required |
| client_type | VARCHAR(30) | Public or confidential |
| token_endpoint_auth_method | VARCHAR(100) | Required |
| status | VARCHAR(30) | Required |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

#### oauth_client_secrets

Stores confidential client secret hashes and their lifecycle information.

Fields:

- `id`
- `oauth_client_id`
- `secret_hash`
- `created_at`
- `expires_at`
- `revoked_at`

Never store plaintext client secrets.

#### oauth_redirect_uris

Stores exact permitted redirect URIs.

Fields: `id`, `oauth_client_id`, `redirect_uri`, `created_at`.

#### oauth_client_scopes

Stores scopes permitted for each client.

Fields: `id`, `oauth_client_id`, `scope`.

Unique constraint: `(oauth_client_id, scope)`.

### 4.5 Authorization Management

#### application_roles

Stores application-specific roles.

Fields: `id`, `application_id`, `code`, `name`, `description`, `created_at`, `updated_at`.

Unique constraint: `(application_id, code)`.

#### permissions

Stores application-specific permissions.

Fields: `id`, `application_id`, `code`, `description`, `created_at`.

Unique constraint: `(application_id, code)`.

#### role_permissions

Associates permissions with roles.

Fields: `id`, `application_id`, `role_id`, `permission_id`.

Use composite foreign keys to ensure both the role and permission belong to the same application.

#### user_application_roles

Associates organization-specific users with application roles.

Fields: `id`, `organization_id`, `user_id`, `application_id`, `role_id`, `created_at`, `created_by`.

Use composite foreign keys to ensure:

- User belongs to the specified organization.
- Application belongs to the same organization.
- Role belongs to the specified application.

#### user_application_permissions

Stores direct permission assignments, if direct assignments are enabled by the authorization policy.

Fields: `id`, `organization_id`, `user_id`, `application_id`, `permission_id`, `created_at`, `created_by`.

#### resource_scope_assignments

Stores resource-level or organizational-unit-level access assignments.

Fields: `id`, `organization_id`, `user_id`, `application_id`, `resource_type`, `resource_id`, `created_at`.

Resource ownership and access must be validated by the relevant application.

### 4.6 Authentication and Session Management

#### oauth_sessions

Stores organization-scoped IAM browser sessions.

Fields:

- `id`
- `organization_id`
- `user_id`
- `session_hash`
- `created_at`
- `last_activity_at`
- `expires_at`
- `revoked_at`

The session user must belong to the session organization.

#### oauth_session_clients

Associates sessions with OAuth clients.

Fields: `id`, `session_id`, `organization_id`, `oauth_client_id`, `created_at`.

The OAuth client must belong to an application in the session organization.

#### oauth_authorization_codes

Stores authorization-code persistence where required by the selected OIDC provider implementation.

Fields: `id`, `session_id`, `oauth_client_id`, `code_hash`, `expires_at`, `consumed_at`, `created_at`.

Authorization codes must be short-lived, single-use, and securely stored.

#### oauth_refresh_tokens

Stores refresh-token persistence.

Fields:

- `id`
- `session_id`
- `oauth_client_id`
- `token_hash`
- `family_id`
- `expires_at`
- `revoked_at`
- `replaced_by_token_id`
- `created_at`

Implement refresh-token rotation and reuse detection.

#### oauth_consents

Stores user consent records when consent is required.

Fields: `id`, `organization_id`, `user_id`, `oauth_client_id`, `scopes JSONB`, `created_at`, `updated_at`.

### 4.7 Provisioning

#### provisioning_sources

Stores external provisioning source configurations.

Fields: `id`, `organization_id`, `name`, `source_type`, `configuration JSONB`, `status`, `created_at`, `updated_at`.

Credentials and secrets must be stored using an appropriate secure secret-management mechanism, not exposed in ordinary configuration responses.

#### provisioning_jobs

Stores provisioning job execution history.

Fields: `id`, `organization_id`, `source_id`, `job_type`, `status`, `started_at`, `completed_at`, `created_by`, `summary JSONB`.

#### provisioning_job_items

Stores individual record processing results.

Fields: `id`, `job_id`, `external_user_id`, `action`, `status`, `error_code`, `error_message`, `processed_at`.

#### external_user_mappings

Maps external source identities to IAM users.

Fields: `id`, `organization_id`, `source_id`, `external_user_id`, `user_id`, `created_at`, `updated_at`.

Unique constraint: `(organization_id, source_id, external_user_id)`.

Never use email as the sole external identity mapping key.

### 4.8 Audit and Security

#### audit_logs

Stores administrative and security audit events.

Fields:

- `id`
- `organization_id` (nullable only for genuinely platform-wide events)
- `actor_user_id`
- `actor_type`
- `action`
- `target_type`
- `target_id`
- `outcome`
- `source_ip`
- `user_agent`
- `correlation_id`
- `metadata JSONB`
- `created_at`

Audit records should be append-only. Do not expose update or delete operations through normal application APIs.

#### signing_keys

Stores signing-key metadata, not private key material.

Fields: `id`, `key_id`, `algorithm`, `status`, `created_at`, `activated_at`, `retired_at`.

Private keys must be protected through an appropriate secret store or key-management mechanism.

## 5. Tenant-Aware Constraints

Application-level tenant checks are mandatory. Database constraints must provide additional protection.

Where appropriate, create composite unique keys and foreign keys.

Example:

```sql
ALTER TABLE users
ADD CONSTRAINT uq_users_organization_id_id
UNIQUE (organization_id, id);

ALTER TABLE applications
ADD CONSTRAINT uq_applications_organization_id_id
UNIQUE (organization_id, id);

ALTER TABLE user_application_roles
ADD CONSTRAINT fk_user_application_roles_user
FOREIGN KEY (organization_id, user_id)
REFERENCES users (organization_id, id);

ALTER TABLE user_application_roles
ADD CONSTRAINT fk_user_application_roles_application
FOREIGN KEY (organization_id, application_id)
REFERENCES applications (organization_id, id);
```

Apply equivalent constraints to other tenant-owned relationships.

## 6. Indexing Requirements

Create indexes for common lookup and relationship paths.

Minimum recommended indexes include:

- `users (organization_id, normalized_username)` — unique.
- `user_emails (normalized_email)` — non-unique.
- `applications (organization_id, code)` — unique.
- `oauth_clients (client_id)` — unique.
- `oauth_clients (application_id)`.
- `oauth_redirect_uris (oauth_client_id)`.
- `user_application_roles (organization_id, user_id, application_id)`.
- `role_permissions (application_id, role_id)`.
- `oauth_sessions (organization_id, user_id)`.
- `oauth_sessions (expires_at)`.
- `oauth_refresh_tokens (family_id)`.
- `provisioning_jobs (organization_id, created_at)`.
- `audit_logs (organization_id, created_at)`.
- `audit_logs (actor_user_id, created_at)`.
- `audit_logs (correlation_id)`.

Use partial indexes for active or non-revoked records where they improve query performance.

Index selection must be reviewed using actual query patterns and execution plans.


## 7. Data Integrity and Deletion Policy

### 7.1 General Policy

The IAM platform must use soft deletion as the default deletion strategy for core business entities.

Hard deletion must only be performed when explicitly permitted by the entity's retention policy, legal requirements, security requirements, and dependency rules.

Every entity must have a clearly defined lifecycle and deletion policy.

### 7.2 Soft Deletion

Soft-deletable entities should use:

- `deleted_at TIMESTAMPTZ NULL`
- `deleted_by UUID NULL`

A record is considered soft deleted when `deleted_at` is not null.

Normal queries must exclude soft-deleted records unless the operation explicitly requires historical or deleted records.

Soft-deleted records must not be treated as active resources.

### 7.3 Entity-Specific Deletion Rules

- Organizations: Archive or soft delete. Do not physically delete organizations with dependent records.
- Users: Soft delete. Revoke sessions and access while preserving necessary historical records.
- Applications: Soft delete or archive. Disable associated OAuth clients and prevent new authorization.
- OAuth Clients: Revoke or soft delete. Disable authentication and token issuance.
- Organizational Units: Soft delete while preserving historical relationships.
- Roles and Permissions: Soft delete or deactivate. Preserve historical assignment information.
- User Role Assignments: Revoke or end-date instead of physically deleting assignment history.
- Sessions: Revoke immediately and remove expired records according to retention policy.
- Refresh Tokens: Revoke immediately and delete after the defined retention period.
- Authorization Codes: Delete after expiry and consumption according to protocol persistence requirements.
- User Credentials: Remove obsolete credentials when required by account deletion or credential replacement policies.
- User Emails and Profile Data: Delete or anonymize according to approved privacy and retention policies.
- Audit Logs: Append-only; never physically delete through ordinary application operations.
- Signing Keys: Retire old keys and retain them for the required token-validation and audit period before secure destruction.

### 7.4 Lifecycle and Deletion Are Different

The `status` field represents the business lifecycle of an entity.

The `deleted_at` field represents whether the record has entered the deletion state.

Suspension, deactivation, revocation, archival, and deletion must have distinct meanings.

A soft-deleted record must not become active simply by changing its status.

### 7.5 Unique Constraints and Reuse

Define username, organization code, application code, and OAuth client identifier reuse policies explicitly.

By default, identifiers should remain reserved after soft deletion to avoid identity confusion and historical ambiguity.

If reuse is permitted, implement appropriate partial unique indexes and ensure historical references remain unambiguous.

### 7.6 Relationship Integrity

- Do not use cascading hard deletion for core IAM entities.
- Do not delete audit records when deleting their associated users or organizations.
- Preserve historical relationships where required.
- Revoke dependent sessions and credentials when an account or organization is deactivated or deleted.
- Use transactions for multi-entity lifecycle changes.

### 7.7 Hard Deletion

Hard deletion is permitted only for:

- Expired temporary authentication records.
- Consumed or expired authorization codes.
- Expired temporary files and import data.
- Expired operational records after their retention period.
- Personal information that must be erased under an approved privacy policy.
- Other records explicitly approved for physical deletion.

Hard deletion must check dependencies and must not compromise audit integrity or security investigations.

### 7.8 Deletion Authorization and Audit

Deletion operations must require appropriate permissions.

The system must record:

- Actor.
- Target entity.
- Organization context.
- Deletion or lifecycle action.
- Timestamp.
- Reason, where required.
- Correlation ID.

Physical deletion and personal-data erasure must be separately authorized and auditable.


## 8. Tenant Isolation at Database Access

Every tenant-scoped repository operation must receive a trusted organization context.

Repositories must not rely on an arbitrary organization ID supplied by an untrusted request.

PostgreSQL Row-Level Security (RLS) may be introduced as defense in depth. If enabled, tenant context must be set safely for each transaction or connection checkout to prevent connection-pool tenant leakage.

## 9. Migration Standards

- Every schema change must be version-controlled.
- Never modify an already-applied production migration.
- Use a new migration for schema changes.
- Include appropriate indexes and constraints in migrations.
- Test migrations against a clean database and an existing database.
- Provide rollback scripts where practical.
- Avoid destructive migrations without an explicit data migration and recovery plan.
- Use sqlc-generated code consistently with the current schema.

## 10. Acceptance Criteria

- All organization-owned entities have a valid organization relationship.
- Users can have the same email address without violating database constraints.
- Usernames are unique within an organization.
- Applications cannot be associated with multiple organizations.
- Cross-organization user/application assignments are rejected by database constraints.
- Application roles and permissions cannot be mixed across applications.
- Sessions cannot associate users and applications from different organizations.
- Refresh tokens are stored securely and support rotation and revocation.
- Audit records are not editable through normal application operations.
- Migrations can build the database from an empty state.
- Database constraints and indexes are covered by integration tests.

## 11. Dependencies

This document applies to:

- Organization Management
- Identity Management
- Application Management
- OAuth Client Management
- Authentication
- SSO
- Authorization
- Provisioning
- Audit Management
