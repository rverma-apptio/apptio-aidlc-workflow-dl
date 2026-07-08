# Code Generation Plan - datadrop-limit-update

## Unit Context
- **Unit Name**: datadrop-limit-update
- **JIRA**: CONNECT-9332
- **Target Workspace Root**: `/Users/mayank/Desktop/git/apptioconnect`
- **Project Type**: Brownfield (Java 21 / Maven / Dropwizard)
- **Existing Structure**: `src/main/java/...` and `src/test/java/...`

## Requirements Traceability
| Requirement | Implementation |
|---|---|
| FR-01: Increase MAX_DATADROP_USER to 10 | Step 1 |
| FR-02: Backend key count validation | Steps 2, 4, 6 |
| FR-03: Backend user count validation | Steps 3, 5, 7 |
| NFR-04: Security (input validation) | Steps 2, 3 |
| NFR-05: PBT for limit invariants | Steps 6, 7 |

## Generation Steps

### Step 1: Update MAX_DATADROP_USER Constant
- [x] Modify `src/main/java/com/apptio/connect/commons/ApptioConstants.java`
  - Change `MAX_DATADROP_USER` from 3 to 10
  - Add `MAX_DATADROP_PUBLIC_KEYS_PER_USER = 10` constant (for backend validation reference)

### Step 2: Add Key Count Validation to IdpSftpService
- [x] Modify `src/main/java/com/apptio/connect/api/v1/datadrop/IdpSftpService.java`
  - In `importSshPublicKey()` method:
    - After verifying user exists (existing `describeUser` call)
    - Check `existingUser.getSshPublicKeys().size() >= ApptioConstants.MAX_DATADROP_PUBLIC_KEYS_PER_USER`
    - If limit reached, throw `ApptioServiceException` with HTTP 400 and message: "Maximum public key limit (10) reached for user {username}"
  - No additional network calls needed — `describeUser()` already returns keys

### Step 3: Add User Count Validation to DataDropService
- [x] Modify `src/main/java/com/apptio/connect/api/v1/datadrop/DataDropService.java`
  - In `createDataDropUser()` method (IDP path):
    - Before calling `createUser()`, retrieve current user count from `dataDropDao.getDataDropSettings()`
    - Check if active user count >= `ApptioConstants.MAX_DATADROP_USER`
    - If limit reached, throw `ApptioServiceException` with HTTP 400 and message: "Maximum DataDrop user limit (10) reached for this domain"
  - Only enforce on IDP path (check `serviceConfiguration.getAwsConfiguration().isFeatureIdpEnabled()`)

### Step 4: Unit Tests for Key Count Validation (IdpSftpService)
- [x] Modify `src/test/java/com/apptio/connect/api/v1/datadrop/UT_IdpSftpServiceTest.java`
  - Add test: `testImportSshPublicKey_KeyLimitReached_ThrowsException`
    - Mock user with 10 existing keys
    - Call `importSshPublicKey()`
    - Assert `ApptioServiceException` thrown with HTTP 400
  - Add test: `testImportSshPublicKey_BelowKeyLimit_Succeeds`
    - Mock user with 9 existing keys
    - Call `importSshPublicKey()`
    - Assert success (no exception)

### Step 5: Unit Tests for User Count Validation (DataDropService)
- [x] Modify `src/test/java/com/apptio/connect/api/v1/datadrop/UT_DataDropService.java`
  - Add test: `testCreateDataDropUser_UserLimitReached_IdpPath_ThrowsException`
    - Mock IDP enabled, mock DAO returning 10 users
    - Call `createDataDropUser()`
    - Assert `ApptioServiceException` thrown with HTTP 400
  - Add test: `testCreateDataDropUser_BelowUserLimit_IdpPath_Succeeds`
    - Mock IDP enabled, mock DAO returning 9 users
    - Call `createDataDropUser()`
    - Assert success
  - Update existing tests that assume `MAX_DATADROP_USER = 5` or `MAX_DATADROP_USER = 3`
    - Find and update assertions referencing the old limit value

### Step 6: Property-Based Test for Key Count Invariant
- [x] Create `src/test/java/com/apptio/connect/api/v1/datadrop/PBT_IdpSftpService_KeyLimitInvariant.java`
  - Use jqwik framework (`net.jqwik.api.*`)
  - Property: For any valid user with N keys (0 ≤ N ≤ 10), after importSshPublicKey:
    - If N < 10: operation succeeds, key count = N + 1
    - If N >= 10: operation fails with ApptioServiceException
  - Generator: Random SSH public keys (valid format), random key counts 0-15
  - Verify invariant: key count never exceeds MAX_DATADROP_PUBLIC_KEYS_PER_USER after a successful operation

### Step 7: Property-Based Test for User Count Invariant
- [x] Create `src/test/java/com/apptio/connect/api/v1/datadrop/PBT_DataDropService_UserLimitInvariant.java`
  - Use jqwik framework (`net.jqwik.api.*`)
  - Property: For any domain with N users (0 ≤ N ≤ 15), createDataDropUser:
    - If N < 10: operation proceeds (no limit exception)
    - If N >= 10: operation fails with ApptioServiceException
  - Generator: Random user counts 0-15, random usernames
  - Verify invariant: user count never exceeds MAX_DATADROP_USER after a successful creation

### Step 8: Code Summary Documentation
- [x] Create `aidlc-docs/construction/datadrop-limit-update/code/code-summary.md`
  - Document all modifications and new files
  - Include modified vs created file listing
  - Reference requirement traceability

## Execution Notes
- Steps 1-3 are implementation (source code modifications)
- Steps 4-5 are example-based unit tests
- Steps 6-7 are property-based tests (PBT extension compliance)
- Step 8 is documentation only
- Total files modified: 4 (ApptioConstants, IdpSftpService, DataDropService, UT_DataDropService)
- Total files modified: 1 (UT_IdpSftpServiceTest)
- Total files created: 2 (PBT tests) + 1 (documentation)
