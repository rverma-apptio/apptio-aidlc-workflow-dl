# Application Design - CONNECT-9332

## Status: Stage Skipped

Application Design was intentionally skipped for this feature. The workflow planning assessment determined that no new components or services are needed.

## Rationale

- **No new components**: All changes are modifications within existing class boundaries
- **No new services**: No new service layer, API endpoints, or infrastructure required
- **Scope**: Constant update + validation logic additions to existing methods

## Affected Components (Existing)

| Component | Type | Change |
|---|---|---|
| `ApptioConstants` | Constants class | Update `MAX_DATADROP_USER` (3→10), add `MAX_DATADROP_PUBLIC_KEYS_PER_USER` |
| `IdpSftpService` | Service (existing) | Add key count validation in `importSshPublicKey()` |
| `DataDropService` | Service (existing) | Add user count validation in `createDataDropUserForAzure()` |

## Component Interaction (Unchanged)

The existing component interaction pattern remains:

```
DatadropProvisioningResource → DataDropService → ISftpService (IdpSftpService)
                                     ↓
                               DataDropDao (MySQL metadata)
```

No new components, interfaces, or dependencies are introduced by this change.

## Design Decision

The IDP-based DynamoDB approach removes the legacy Transfer Family server-level user limit constraint. The new limits (10 users, 10 keys) are enforced programmatically in the existing service layer rather than by infrastructure constraints.
