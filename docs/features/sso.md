# Feature Specification: Organization-Scoped Single Sign-On

**Feature ID:** IAM-FEAT-006  
**Module:** Single Sign-On  
**Status:** Draft  
**Priority:** Critical

## 1. Objective

Provide Single Sign-On across enterprise applications belonging to the same organization.

Users should authenticate once and access other authorized applications within that organization without repeatedly entering credentials.

SSO sessions must remain isolated between organizations, even when the same human has accounts in multiple organizations.

## 2. Scope

### Included
- Organization-scoped SSO sessions.
- Cross-application authentication reuse.
- Organization-aware session validation.
- Concurrent organization sessions.
- Organization-wide logout.
- OIDC RP-Initiated Logout.
- Back-Channel Logout where supported.
- Refresh token family revocation.
- Application session termination coordination.

### Excluded
- Primary user authentication implementation.
- Application-specific authorization rules.
- User account creation.
- Third-party federation.
- Application business session implementation.

## 3. Actors and Permissions

| Actor | Permissions |
|---|---|
| Regular User | Use SSO for authorized applications |
| IAM Authorization Server | Validate and reuse SSO sessions |
| Enterprise Application | Initiate OIDC authorization and logout |
| Organization Administrator | Manage permitted session policies |
| Platform Administrator | Manage global SSO settings |
| System | Coordinate session termination |

## 4. Functional Requirements

**IAM-SSO-001:** The system shall support SSO between applications belonging to the same organization.

**IAM-SSO-002:** The system shall isolate SSO sessions between different organizations.

**IAM-SSO-003:** The system shall associate every SSO session with an organization-specific user account.

**IAM-SSO-004:** The system shall validate that the requesting application belongs to the session organization.

**IAM-SSO-005:** The system shall support multiple concurrent organization-specific sessions within one browser.

**IAM-SSO-006:** The system shall support organization-wide logout.

**IAM-SSO-007:** Logout from an organization shall not terminate unrelated sessions belonging to other organizations.

**IAM-SSO-008:** The system shall support OIDC RP-Initiated Logout.

**IAM-SSO-009:** The system shall support OIDC Back-Channel Logout where participating applications support it.

**IAM-SSO-010:** The system shall revoke refresh token families associated with a terminated session.

**IAM-SSO-011:** The system shall support configurable session expiration policies.

**IAM-SSO-012:** The system shall prevent suspended accounts and organizations from continuing to establish authenticated sessions.

**IAM-SSO-013:** The system shall maintain session termination history.

**IAM-SSO-014:** The system shall support session invalidation across multiple IAM instances.

## 5. Business Rules

1. SSO is organization-scoped.
2. Applications must belong to the same organization to share an SSO session.
3. A session belongs to one organization-specific user account.
4. A generic browser authentication state must not authenticate every organization.
5. Different organizations may have concurrent sessions.
6. Organization-wide logout must terminate the relevant organization session and participating application sessions.
7. Other organizations' sessions must remain unaffected.
8. Refresh token families must be revoked when the associated session is terminated.
9. Already-issued JWT access tokens may remain valid until expiry unless APIs perform central revocation or session checks.
10. Applications remain responsible for terminating their own local sessions upon receiving appropriate logout notification.

## 6. Workflows

### 6.1 Same-Organization SSO

1. User authenticates to App A in ORG-001.
2. IAM establishes an ORG-001 SSO session.
3. User opens App B in ORG-001.
4. App B redirects the user to IAM.
5. IAM resolves App B's OAuth client.
6. IAM identifies ORG-001.
7. IAM checks for a valid ORG-001 SSO session.
8. IAM finds the existing session.
9. IAM performs required application authorization checks.
10. IAM completes the OIDC authorization flow without requiring another primary login.

### 6.2 Cross-Organization Login

1. User is authenticated in ORG-001.
2. User opens an application belonging to ORG-002.
3. IAM resolves ORG-002 through its OAuth client.
4. IAM checks for an ORG-002 session.
5. The ORG-001 session is not accepted.
6. User authenticates using the ORG-002 account unless a valid ORG-002 session already exists.
7. IAM establishes an independent ORG-002 session.

### 6.3 Organization-Wide Logout

1. User initiates logout from an application.
2. Application initiates OIDC RP-Initiated Logout.
3. IAM validates the logout request.
4. IAM identifies the relevant organization session.
5. IAM invalidates that SSO session.
6. IAM revokes associated refresh token families.
7. IAM sends Back-Channel Logout notifications to participating applications where supported.
8. Applications terminate their local sessions.
9. IAM records the logout event.
10. Sessions belonging to other organizations remain active.

## 7. Database Requirements

### Proposed Tables

- `oauth_sessions`
- `oauth_session_clients`
- `oauth_refresh_tokens`
- `oauth_authorization_codes`
- `oauth_consents`
- `security_events`

Session records must include:

- Session identifier.
- Organization identifier.
- Organization-specific user identifier.
- Session status.
- Creation time.
- Last activity time.
- Expiration time.
- Termination time.

### Constraints

- Session organization and user must match.
- Associated OAuth clients must belong to the session organization.
- Refresh tokens must belong to valid sessions.
- Session and refresh token relationships must be maintained consistently.

Use transactional updates for session termination and refresh token revocation.

## 8. API Requirements

OIDC provider endpoints must support the applicable logout capabilities.

Additional administrative endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/sessions` | List permitted sessions |
| GET | `/api/v1/sessions/{id}` | Get session details |
| POST | `/api/v1/sessions/{id}/terminate` | Terminate session |
| POST | `/api/v1/sessions/terminate-organization` | Terminate organization sessions |

The final organization-wide termination API must enforce strict organization authorization.

## 9. Security Requirements

- Session cookies must be securely configured.
- Session ownership must be tenant-bound.
- Validate organization ownership for every session lookup.
- Prevent cross-organization session reuse.
- Protect logout endpoints against CSRF and logout abuse as applicable.
- Validate logout tokens and client relationships.
- Revoke refresh token families.
- Ensure multi-instance session invalidation.
- Avoid logging session secrets.
- Use appropriate access-token lifetime and revocation controls.

## 10. Error Handling

- Invalid session.
- Expired session.
- Session already terminated.
- Invalid logout request.
- Invalid client relationship.
- Organization mismatch.
- Failed back-channel notification.
- Refresh token revocation failure.
- Unauthorized session termination.

## 11. Acceptance Criteria

- Applications in the same organization share SSO.
- Applications in different organizations do not share SSO.
- The same browser can maintain multiple organization sessions.
- ORG-001 logout terminates ORG-001 session.
- ORG-002 session remains active after ORG-001 logout.
- Refresh token families are revoked on logout.
- Supported applications receive back-channel logout notifications.
- Session ownership is validated.
- Session behavior is consistent across multiple IAM instances.

## 12. Test Scenarios

- Same-organization SSO.
- Cross-organization isolation.
- Concurrent organization sessions.
- Organization-wide logout.
- Independent session preservation.
- Refresh token family revocation.
- Back-channel logout.
- Invalid session ownership.
- Multi-instance session invalidation.
- Expired and suspended account sessions.

## 13. Dependencies

- Authentication.
- OAuth/OIDC Provider.
- OAuth Client Management.
- Session Management.
- Identity Management.
- Application Management.
- Audit Management.

## 14. Out of Scope

- Primary credential verification.
- Application-specific business authorization.
- Third-party federation.
- Application-specific session storage implementation.