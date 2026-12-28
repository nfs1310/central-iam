# 14. Testing and Acceptance Specification

## 14.1 Testing Levels

- Unit Testing.
- Integration Testing.
- API Testing.
- Database Constraint Testing.
- Tenant Isolation Testing.
- Security Testing.
- OAuth/OIDC Conformance Testing.
- Load Testing.
- End-to-End Testing.

## 14.2 Mandatory Tenant Isolation Tests

**TENANT-001:** The same username can exist in different organizations.

**TENANT-002:** Duplicate usernames within one organization are rejected.

**TENANT-003:** Multiple accounts may share the same email address.

**TENANT-004:** Accounts in different organizations have independent credentials.

**TENANT-005:** A user cannot be assigned to an application belonging to another organization.

**TENANT-006:** A role from one application cannot be assigned to another application.

**TENANT-007:** ORG-001 sessions cannot authenticate ORG-002 applications.

**TENANT-008:** Logging out of ORG-001 does not invalidate ORG-002 sessions.

**TENANT-009:** Provisioning cannot create users in an unintended organization.

**TENANT-010:** Client-supplied organization identifiers cannot override the organization resolved from the registered OAuth client.

**TENANT-011:** An ORG-001 token must not be accepted by an ORG-002 API merely because the token is otherwise valid.

**TENANT-012:** Suspended organizations cannot initiate new sessions or obtain new tokens.

## 14.3 Completion Criteria

A feature may be considered complete only when:

- Requirements are implemented.
- Relevant database migrations are applied.
- Required tests pass.
- Security requirements are addressed.
- Acceptance criteria are verified.
- API documentation is updated.
- Relevant technical documentation is updated.
