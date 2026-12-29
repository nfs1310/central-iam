# Feature Specification: OAuth Client Management

**Feature ID:** IAM-FEAT-004  
**Module:** OAuth Client Management  
**Status:** Draft  
**Priority:** Critical

## 1. Objective

Provide centralized registration, configuration and lifecycle management of OAuth 2.0/OIDC clients belonging to registered applications.

OAuth clients identify applications participating in the IAM authentication and authorization process.

IAM shall resolve the organization associated with an authorization request through the registered relationship:

**OAuth Client → Application → Organization**

## 2. Scope

### Included
- OAuth client registration.
- Public and confidential client types.
- Client configuration.
- Redirect URI management.
- Scope configuration.
- Client secret generation, rotation and revocation.
- Client lifecycle management.
- Client-to-application ownership.
- Client validation.

### Excluded
- OAuth provider protocol implementation.
- User login.
- Application business authorization.
- User provisioning.
- Application registration itself.

## 3. Actors and Permissions

| Actor | Permissions |
|---|---|
| Platform Super Administrator | Manage all OAuth clients |
| Organization Administrator | Manage clients belonging to own organization |
| Application Administrator | Manage clients of assigned application |
| IAM Authorization Server | Validate clients during OAuth transactions |
| System | Enforce client ownership and configuration |

## 4. Functional Requirements

### Client Registration

**IAM-CLIENT-001:** The system shall allow authorized administrators to register OAuth clients.

**IAM-CLIENT-002:** Every OAuth client shall belong to exactly one application.

**IAM-CLIENT-003:** The system shall support public and confidential client types.

**IAM-CLIENT-004:** The system shall generate a unique client identifier.

**IAM-CLIENT-005:** Client registration shall include the permitted grant types and response types supported by the selected provider.

**IAM-CLIENT-006:** The system shall support configuring allowed OAuth scopes.

### Redirect URI Management

**IAM-CLIENT-007:** The system shall support registering redirect URIs.

**IAM-CLIENT-008:** Authorization requests shall use an exact registered redirect URI.

**IAM-CLIENT-009:** Wildcard redirect URIs shall not be permitted unless a narrowly scoped, explicitly approved exception is justified.

**IAM-CLIENT-010:** Redirect URI changes shall require appropriate administrative permission.

### Client Credentials

**IAM-CLIENT-011:** Confidential clients shall support secure client authentication.

**IAM-CLIENT-012:** Client secrets shall be securely generated.

**IAM-CLIENT-013:** Client secrets shall never be stored or displayed in plaintext after initial issuance.

**IAM-CLIENT-014:** The system shall support client secret rotation.

**IAM-CLIENT-015:** The system shall support revoking compromised credentials.

**IAM-CLIENT-016:** Public clients shall not depend on a client secret for authentication.

### Client Lifecycle

**IAM-CLIENT-017:** The system shall support Active, Suspended and Inactive client statuses.

**IAM-CLIENT-018:** Suspended clients shall not initiate new authorization transactions or obtain new tokens.

**IAM-CLIENT-019:** The system shall record client configuration changes.

**IAM-CLIENT-020:** Client ownership shall be resolved through its registered application.

## 5. Business Rules

1. Every OAuth client belongs to exactly one application.
2. An application belongs to exactly one organization.
3. An OAuth client's organization is derived through its application.
4. The frontend cannot override the organization associated with a client.
5. Client ID is an identifier, not proof of client authentication.
6. Public clients must use PKCE for authorization code flow.
7. Confidential clients must authenticate according to their registered authentication method.
8. Redirect URI matching must be exact.
9. Client secrets must be hashed or otherwise securely protected according to the selected provider's requirements.
10. Client secrets must not be returned by ordinary read APIs.
11. Client suspension must prevent new authorization and token issuance.

## 6. Workflows

### 6.1 Client Registration

1. Administrator selects an application.
2. Administrator chooses client type.
3. Administrator configures redirect URIs.
4. Administrator selects permitted scopes and grant types.
5. System validates configuration.
6. System creates the client.
7. For confidential clients, system generates credentials.
8. Credentials are presented securely at issuance.
9. System records the operation.

### 6.2 Authorization Client Validation

1. Application sends an authorization request with `client_id`.
2. IAM locates the registered client.
3. IAM verifies client status.
4. IAM resolves the associated application.
5. IAM resolves the application's organization.
6. IAM validates redirect URI.
7. IAM validates requested response type, scopes and applicable PKCE/client requirements.
8. IAM establishes trusted organization context.
9. Authorization processing continues.

### 6.3 Client Secret Rotation

1. Authorized administrator requests rotation.
2. System validates administrative permission.
3. System generates a new secret.
4. System securely stores its verifier/hash.
5. System securely presents the new secret once.
6. System applies the configured overlap or immediate replacement policy.
7. System records the event.

## 7. Database Requirements

### Proposed Tables

- `oauth_clients`
- `oauth_client_secrets`
- `oauth_redirect_uris`
- `oauth_client_scopes`
- Provider-specific client configuration tables where necessary.

### Important Fields

`oauth_clients`:

- id
- application_id
- client_id
- client_type
- status
- token_endpoint_auth_method
- created_at
- updated_at

`oauth_client_secrets`:

- id
- oauth_client_id
- secret_hash
- created_at
- expires_at
- revoked_at

`oauth_redirect_uris`:

- id
- oauth_client_id
- redirect_uri

### Constraints

- Unique client identifier.
- Client must reference a valid application.
- Redirect URI records must reference a valid client.
- Client secret records must reference a valid confidential client.
- Client ownership must be resolved through the application.
- Client and application lifecycle must be checked during authorization.

## 8. API Requirements

Base path: `/api/v1/applications/{applicationId}/oauth-clients`

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/` | Register OAuth client |
| GET | `/` | List clients |
| GET | `/{clientId}` | Get client configuration |
| PUT | `/{clientId}` | Update client |
| PATCH | `/{clientId}/status` | Change status |
| POST | `/{clientId}/secrets` | Rotate secret |
| DELETE | `/{clientId}/secrets/{secretId}` | Revoke secret |
| POST | `/{clientId}/redirect-uris` | Add redirect URI |
| DELETE | `/{clientId}/redirect-uris/{id}` | Remove redirect URI |
| PUT | `/{clientId}/scopes` | Update scopes |

## 9. Security Requirements

- Validate client registration for every authorization transaction.
- Validate redirect URIs exactly.
- Require PKCE for public authorization code clients.
- Do not trust client ID as authentication.
- Protect confidential client credentials.
- Do not expose secrets in logs or API responses.
- Support credential rotation and revocation.
- Validate organization ownership through trusted database relationships.
- Prevent cross-organization client/application relationships.
- Audit configuration and credential changes.

## 10. Error Handling

- Duplicate client ID.
- Unknown client.
- Suspended client.
- Invalid client type.
- Invalid redirect URI.
- Unsupported grant type.
- Invalid scope.
- Failed confidential client authentication.
- Missing or invalid PKCE parameters.
- Unauthorized client configuration change.

## 11. Acceptance Criteria

- OAuth clients can be registered for applications.
- Public and confidential client types are supported.
- Client IDs are unique.
- Redirect URI validation is exact.
- Public clients use PKCE.
- Confidential client credentials are protected.
- Secret rotation works.
- Suspended clients cannot obtain new tokens.
- Organization is resolved through client and application registration.
- Client configuration changes are audited.

## 12. Test Scenarios

- Public client registration.
- Confidential client registration.
- Duplicate client ID rejection.
- Redirect URI validation.
- PKCE validation.
- Client authentication.
- Secret rotation and revocation.
- Suspended client behavior.
- Client-to-application ownership validation.
- Organization resolution.
- Cross-organization configuration access.

## 13. Dependencies

- Organization Management.
- Application Management.
- Authentication.
- OAuth/OIDC Provider.
- Audit Management.

## 14. Out of Scope

- OAuth authorization server protocol implementation.
- User authentication interface.
- User management.
- Application business permissions.
- Third-party identity federation.