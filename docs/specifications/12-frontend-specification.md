# 12. Frontend Specification

## 12.1 Technology

- React.
- TypeScript.
- Reusable components.
- Centralized API client.
- Route-based navigation.
- Role- and permission-aware presentation.

## 12.2 Main Modules

### Dashboard

- Organization summary.
- User statistics.
- Application statistics.
- Security events.
- Recent activities.

### Organization Management

- Organization listing.
- Organization creation.
- Organization details.
- Organization settings.
- Organizational units.

### User Management

- User listing.
- User creation and editing.
- Profile management.
- Account status.
- Password reset.
- Email verification status.
- MFA management.

### Application Management

- Application registration.
- Application configuration.
- Application status.
- OAuth client registration.

### Authorization Management

- Role management.
- Permission management.
- Role-permission mapping.
- User application access.
- Resource scopes.

### Provisioning

- Bulk import.
- External source configuration.
- Synchronization jobs.
- Import and synchronization history.

### Session and Security Management

- Active sessions.
- Session termination.
- Login history.
- Security events.
- Audit logs.

The frontend must never be the sole enforcement layer for access control.