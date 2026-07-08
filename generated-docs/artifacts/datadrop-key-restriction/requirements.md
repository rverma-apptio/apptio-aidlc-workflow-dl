# Requirements - CONNECT-9332: User Limit and Public Key Per User Limit Review for IDP

## Intent Analysis

| Attribute | Value |
|---|---|
| **User Request** | Review and update DataDrop SFTP user limit and public key per user limit for the new IDP-based DynamoDB approach |
| **Request Type** | Enhancement |
| **Scope** | Multiple Components (backend constant, service validation, UI logic) |
| **Complexity** | Moderate |
| **JIRA Ticket** | CONNECT-9332 (Epic: CONNECT-9043 - Datadrop IP Allowlist Enforcement) |

## Functional Requirements

### FR-01: Increase Maximum DataDrop Users Per Customer Domain
- **Description**: Update `MAX_DATADROP_USER` constant from 3 to 10
- **Current State**: `ApptioConstants.MAX_DATADROP_USER = 3`
- **Target State**: `ApptioConstants.MAX_DATADROP_USER = 10`
- **Scope**: Global limit — same value for all customers in all environments
- **Path**: IDP path only (legacy Transfer Family path retains current behavior)
- **Acceptance Criteria**:
  - Constant updated to 10
  - `DataDropService.fetchDataDropSettings()` uses updated constant for `enableAddUser` flag on IDP path
  - UI "Add User" button enabled when user count < 10 on IDP path
  - Legacy Transfer Family path behavior unchanged

### FR-02: Backend Validation for Public Key Count Limit
- **Description**: Add backend enforcement of maximum 10 public keys per user
- **Current State**: Key limit of 10 enforced only in UI (`publicKey.length > 9`). No backend validation exists.
- **Target State**: Backend validates key count before allowing `importSshPublicKey` operation
- **Limit Value**: 10 keys per user
- **Scope**: IDP path (IdpSftpService)
- **Acceptance Criteria**:
  - `IdpSftpService.importSshPublicKey()` checks current key count before appending
  - If user already has 10 keys, operation is rejected
  - HTTP 400 (Bad Request) returned with clear error message: "Maximum public key limit (10) reached for user {username}"
  - Existing UI limit of 10 remains unchanged for proactive UX

### FR-03: Backend Validation for User Count Limit
- **Description**: Add explicit backend validation that rejects user creation when limit is reached
- **Current State**: Backend sets `enableAddUser` flag but does not reject requests exceeding the limit
- **Target State**: `DataDropService.createDataDropUser()` validates user count before creation
- **Acceptance Criteria**:
  - Before creating a user, service counts existing active users for the customer domain
  - If count >= 10, return HTTP 400 with message: "Maximum DataDrop user limit (10) reached for this domain"
  - Validation occurs on IDP path only

### FR-04: UI Add Key Button Disable Logic (Unchanged)
- **Description**: The UI "Add Key" button remains disabled when a user has 10 or more keys
- **Current State**: `disabled={this.props.publicKey.length > 9}` in DataDropUserAndKeys.tsx
- **Target State**: No change required (limit value stays at 10)
- **Acceptance Criteria**:
  - UI behavior unchanged — button disabled when keys >= 10
  - UI continues to proactively prevent exceeding limit for good UX

### FR-05: UI Add User Button Disable Logic
- **Description**: Update the UI to reflect new user limit of 10
- **Current State**: Backend returns `enableAddUser` based on `MAX_DATADROP_USER` (currently 3)
- **Target State**: Backend returns correct `enableAddUser` flag based on new limit of 10
- **Acceptance Criteria**:
  - "Add User" button enabled when active user count < 10
  - "Add User" button disabled when active user count >= 10
  - Behavior driven by backend `enableAddUser` flag (no hardcoded UI limit)

## Non-Functional Requirements

### NFR-01: Error Messaging
- Backend error responses MUST include a clear, user-friendly message indicating the specific limit exceeded
- Error response format: HTTP 400 with JSON body `{ "error": "...", "message": "..." }`

### NFR-02: Backward Compatibility
- Legacy Transfer Family path MUST NOT be affected by these changes
- Existing DataDrop users with < 10 keys MUST continue to function without disruption
- No data migration required

### NFR-03: Performance
- Key count validation MUST NOT require additional network calls beyond what `importSshPublicKey` already performs
- For IDP path: count can be derived from the `describeUser` call already present in the flow

### NFR-04: Security (Extension Enabled)
- Input validation on all limit-related parameters (SECURITY-05)
- Error responses MUST NOT expose internal details (SECURITY-09, SECURITY-15)
- Backend validation is the authoritative enforcement (defense in depth, SECURITY-11)

### NFR-05: Testability (PBT Extension Enabled)
- Limit validation logic MUST be testable with property-based tests
- Key count invariant: after any valid addKey operation, `user.keyCount <= MAX_KEYS_PER_USER`
- User count invariant: after any valid createUser operation, `domain.userCount <= MAX_DATADROP_USER`

## Technical Constraints

| Constraint | Detail |
|---|---|
| DynamoDB item size | 400KB theoretical max — 10 SSH keys (~500 bytes each) = ~5KB, well within limits |
| IDP path only | Changes scoped to `IdpSftpService` and IDP-related code paths |
| No config change | Limit is a constant (not configurable per environment per Q3 answer) |
| Existing tests | Must update existing unit tests that assume MAX_DATADROP_USER = 3/5 |

## Files Requiring Changes

| File | Change Description |
|---|---|
| `ApptioConstants.java` | Update `MAX_DATADROP_USER` from 3 to 10 |
| `DataDropService.java` | Add user count validation before `createDataDropUser()` on IDP path |
| `IdpSftpService.java` | Add key count validation in `importSshPublicKey()` |
| `UT_DataDropService.java` | Update tests for new limit value and add validation tests |
| `UT_IdpSftpService.java` (new or existing) | Add tests for key count validation |
| `DataDropUserAndKeys.tsx` | No change needed (key limit stays at 10) |

## Out of Scope

- Per-domain or per-environment configurable limits (explicitly rejected in Q3)
- Legacy Transfer Family path changes (explicitly rejected in Q6)
- UI redesign or new UI components
- DynamoDB table schema changes
- Key rotation or key expiry features
