# Code Summary - datadrop-limit-update (CONNECT-9332)

## Changes Overview

| Type | File | Change |
|---|---|---|
| Modified | `src/main/java/com/apptio/connect/commons/ApptioConstants.java` | `MAX_DATADROP_USER` 3→10, added `MAX_DATADROP_PUBLIC_KEYS_PER_USER = 10` |
| Modified | `src/main/java/com/apptio/connect/api/v1/datadrop/IdpSftpService.java` | Added key count validation in `importSshPublicKey()` |
| Modified | `src/main/java/com/apptio/connect/api/v1/datadrop/DataDropService.java` | Added user count validation in `createDataDropUserForAzure()` (IDP path) |
| Modified | `src/test/java/.../UT_IdpSftpServiceTest.java` | Added 3 key limit tests |
| Modified | `src/test/java/.../UT_DataDropService.java` | Updated comments for new limit value |
| Created | `src/test/java/.../PBT_IdpSftpService_KeyLimitInvariant.java` | jqwik PBT for key count invariant |
| Created | `src/test/java/.../PBT_DataDropService_UserLimitInvariant.java` | jqwik PBT for user count invariant |

## Requirement Traceability

| Requirement | Status | Implementation |
|---|---|---|
| FR-01: MAX_DATADROP_USER to 10 | ✅ Done | ApptioConstants.java |
| FR-02: Backend key count validation | ✅ Done | IdpSftpService.importSshPublicKey() |
| FR-03: Backend user count validation | ✅ Done | DataDropService.createDataDropUserForAzure() |
| FR-04: UI key limit unchanged | ✅ N/A | No change needed (already 10) |
| FR-05: UI enableAddUser reflects limit | ✅ Done | Already uses MAX_DATADROP_USER constant |
| NFR-04: Security validation | ✅ Done | Input validation, HTTP 400 errors, no internal details |
| NFR-05: PBT for invariants | ✅ Done | 2 PBT test classes with jqwik |

## Security Compliance (CONNECT-9332 scope)

| Rule | Status | Notes |
|---|---|---|
| SECURITY-05 (Input Validation) | Compliant | Key count validated before DynamoDB write, user count validated before creation |
| SECURITY-09 (Error Handling) | Compliant | Generic error messages, no stack traces or internal details exposed |
| SECURITY-11 (Secure Design) | Compliant | Backend is authoritative enforcement (defense in depth with UI) |
| SECURITY-15 (Exception Handling) | Compliant | ApptioServiceException re-thrown cleanly, no fail-open behavior |
| Others | N/A | No data stores added, no network changes, no auth changes |

## PBT Compliance (CONNECT-9332 scope)

| Rule | Status | Notes |
|---|---|---|
| PBT-01 (Property Identification) | Compliant | Key count invariant, user count invariant identified |
| PBT-03 (Invariant Properties) | Compliant | Both limits tested as invariants |
| PBT-07 (Generator Quality) | Compliant | Domain-specific generators for SSH keys and usernames |
| PBT-08 (Shrinking/Reproducibility) | Compliant | jqwik default shrinking enabled |
| PBT-09 (Framework Selection) | Compliant | jqwik already in project |
| PBT-10 (Complementary Strategy) | Compliant | PBT alongside example-based tests in UT_IdpSftpServiceTest |
| Others | N/A | No round-trip, idempotency, oracle, or stateful properties applicable |
