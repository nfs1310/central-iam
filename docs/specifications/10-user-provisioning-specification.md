# 10. User Provisioning Specification

The platform shall support three provisioning methods:

1. Manual user creation.
2. Bulk user import.
3. External system synchronization.

## 10.1 Bulk Import

- Support CSV initially.
- Validate required fields.
- Validate organization ownership.
- Detect duplicate usernames within the target organization.
- Permit duplicate emails.
- Generate import summaries.
- Record failed and successful records.
- Support retrying failed records where appropriate.

## 10.2 External Synchronization

- Integrate with authoritative external user sources.
- Maintain external identity mappings.
- Support initial synchronization.
- Support scheduled synchronization.
- Support incremental synchronization where available.
- Define source-of-truth ownership for synchronized fields.
- Handle conflicts and synchronization errors.
- Maintain job history.

## 10.3 Identity Matching

External users must be matched using authoritative external identifiers.

Email address alone must never be used as the identity matching key.

Every provisioning operation must explicitly target an organization.
