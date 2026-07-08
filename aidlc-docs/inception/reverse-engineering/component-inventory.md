# Component Inventory - DataDrop Subsystem (CONNECT-9332)

## Application Packages (Relevant to CONNECT-9332)

### Backend
- `com.apptio.connect.api.v1.datadrop` - DataDrop service layer (user/key CRUD, settings retrieval)
- `com.apptio.connect.api.model` - Data transfer objects (DatadropSettings, DatadropUserAndKeys)
- `com.apptio.connect.commons` - Constants including MAX_DATADROP_USER
- `com.apptio.connect.modules.aws` - AWS configuration (AwsConfiguration with IDP settings)
- `com.apptio.connect.modules` - DI module (ServiceModule with ISftpService binding)
- `com.apptio.connect.persist.dao.datadrop` - DataDrop persistence layer

### Frontend
- `ui-client/packages/datalink-app/src/ApptioConnect/components/Datadrop/` - DataDrop UI components
- `ui-client/packages/datalink-app/src/ApptioConnect/components/ListDatadropPublicKey/` - Public key list components
- `ui-client/packages/focus-mapping/src/FocusMapping/reducers/ui/` - DataDrop Redux state

## Infrastructure Packages
- None specific to DataDrop (AWS resources managed externally)

## Shared Packages
- `com.apptio.nephology.NoSqlDbApi` - DynamoDB access abstraction (internal library)
- `com.amazonaws.services.transfer` - AWS Transfer Family SDK

## Test Packages
- `src/test/java/com/apptio/connect/api/v1/datadrop/` - Unit tests for all DataDrop services
- `ui-client/packages/datalink-app/src/ApptioConnect/components/Datadrop/*.test.tsx` - UI component tests

## Files Requiring Modification for CONNECT-9332

| File | Change Type | Reason |
|---|---|---|
| `ApptioConstants.java` | Modify constant | Update `MAX_DATADROP_USER` value |
| `DataDropService.java` | Add validation | Backend validation for public key count limit |
| `DataDropUserAndKeys.tsx` | Modify logic | Update `publicKey.length > 9` if key limit changes |
| `IdpSftpService.java` | Possibly modify | Add key count check on `importSshPublicKey` |

## Total Count (DataDrop-relevant)
- **Backend Service Classes**: 7
- **Backend Model Classes**: 3
- **Frontend Components**: 4+
- **Test Classes**: 6+
