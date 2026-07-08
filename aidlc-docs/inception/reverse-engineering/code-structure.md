# Code Structure - DataDrop Subsystem (CONNECT-9332)

## Build System
- **Type**: Maven
- **Configuration**: `pom.xml` at project root
- **Java Version**: 21
- **Framework**: Dropwizard 4.0.14

## Key Classes/Modules

### Backend (Java)

#### Service Layer
- `src/main/java/com/apptio/connect/api/v1/datadrop/DataDropService.java` - Main orchestrator for all DataDrop operations (user CRUD, key management, settings retrieval)
- `src/main/java/com/apptio/connect/api/v1/datadrop/ISftpService.java` - Interface for SFTP user management backends
- `src/main/java/com/apptio/connect/api/v1/datadrop/IdpSftpService.java` - DynamoDB-backed IDP implementation (new path)
- `src/main/java/com/apptio/connect/api/v1/datadrop/AwsTransferService.java` - Legacy AWS Transfer Family SDK implementation
- `src/main/java/com/apptio/connect/api/v1/datadrop/SftpService.java` - HTTP-based SFTP service implementation
- `src/main/java/com/apptio/connect/api/v1/datadrop/DataDropViewerService.java` - File browsing service for DataDrop S3 folders
- `src/main/java/com/apptio/connect/api/v1/datadrop/DataDropViewerResource.java` - REST endpoint for file browsing
- `src/main/java/com/apptio/connect/api/v1/datadrop/DatadropProvisioningResource.java` - REST endpoint for user/key provisioning

#### Models
- `src/main/java/com/apptio/connect/api/model/DatadropSettings.java` - Response model: users, keys, enableAddUser flag
- `src/main/java/com/apptio/connect/api/model/DatadropUserAndKeys.java` - User + public keys list model
- `src/main/java/com/apptio/connect/api/v1/datadrop/DatadropUser.java` - Backend user representation with SshPublicKey inner class

#### Constants
- `src/main/java/com/apptio/connect/commons/ApptioConstants.java` - Contains `MAX_DATADROP_USER = 3` (line 86)

#### Configuration
- `src/main/java/com/apptio/connect/modules/aws/AwsConfiguration.java` - AWS config including `featureIdpEnabled` flag and `idpTableName`
- `src/main/java/com/apptio/connect/modules/ServiceModule.java` - Guice bindings for ISftpService selection based on IDP flag

#### Persistence
- `src/main/java/com/apptio/connect/persist/dao/datadrop/DataDropDao.java` - DAO interface
- `src/main/java/com/apptio/connect/persist/dao/datadrop/MySqlDataDropDao.java` - MySQL JOOQ implementation

### Frontend (React/TypeScript)

#### Components
- `ui-client/packages/datalink-app/src/ApptioConnect/components/Datadrop/DataDropUserAndKeys.tsx` - User card with key list and Add Key button (enforces `publicKey.length > 9` limit)
- `ui-client/packages/datalink-app/src/ApptioConnect/components/Datadrop/DataDropAddUser.tsx` - New user creation form
- `ui-client/packages/datalink-app/src/ApptioConnect/components/ListDatadropPublicKey/List.tsx` - Public key list display
- `ui-client/packages/datalink-app/src/ApptioConnect/components/slideOutPanels/DataDropUserPanel.tsx` - Side panel for user management

#### Redux State
- `ui-client/packages/focus-mapping/src/FocusMapping/reducers/ui/datadrop.tsx` - Redux reducer managing DataDrop state, actions for add/delete keys/users

### Tests

#### Unit Tests
- `src/test/java/com/apptio/connect/api/v1/datadrop/UT_DataDropService.java` - Comprehensive DataDropService tests
- `src/test/java/com/apptio/connect/api/v1/datadrop/UT_DatadropProvisioningResource.java` - Resource layer tests
- `src/test/java/com/apptio/connect/api/v1/datadrop/UT_DataDropViewerResource.java` - Viewer resource tests
- `src/test/java/com/apptio/connect/api/v1/datadrop/UT_DataDropViewerService.java` - Viewer service tests
- `ui-client/packages/datalink-app/src/ApptioConnect/components/Datadrop/DataDropUserAndKeys.test.tsx` - UI component tests
- `ui-client/packages/datalink-app/src/ApptioConnect/components/Datadrop/DataDropAddUser.test.tsx` - Add user form tests

## Design Patterns

### Strategy Pattern (ISftpService)
- **Location**: `ISftpService` interface with `IdpSftpService`, `AwsTransferService`, `SftpService` implementations
- **Purpose**: Swap SFTP backend without changing business logic
- **Implementation**: Guice binding selected at startup based on `featureIdpEnabled` flag

### Feature Flag Pattern
- **Location**: `AwsConfiguration.featureIdpEnabled`
- **Purpose**: Toggle between IDP (DynamoDB) and legacy (Transfer Family API) paths
- **Implementation**: Boolean in YAML configuration, checked in ServiceModule for binding and in DataDropService for DR skip

### Soft Delete Pattern
- **Location**: `MySqlDataDropDao.deleteDataDropUser()`
- **Purpose**: Non-destructive deletion with ISDELETED flag
- **Implementation**: Sets `ISDELETED = true` with fallback hard-delete for backward compatibility

## Critical Dependencies

| Dependency | Version | Usage | Purpose |
|---|---|---|---|
| AWS SDK Transfer | 1.x (via BOM) | AwsTransferService | Transfer Family CRUD operations |
| NoSqlDbApi (Nephology) | Internal | IdpSftpService | DynamoDB operations via internal API |
| JOOQ | 3.14.11 | MySqlDataDropDao | Type-safe SQL generation |
| Dropwizard | 4.0.14 | REST endpoints | HTTP framework |
| React | 18.x | UI components | Frontend rendering |
| Redux | 4.x | State management | UI state for DataDrop |
