# System Architecture - DataDrop Subsystem (CONNECT-9332)

## System Overview

The DataDrop subsystem provides SFTP-based file ingestion for ApptioConnect customers. It manages SFTP user provisioning, SSH public key lifecycle, and file browsing. The system supports two execution paths: legacy AWS Transfer Family API and new IDP-based DynamoDB identity provider.

## Architecture Diagram

```
+------------------+     +----------------------+     +--------------------+
|   React UI       | --> | DatadropProvisioning | --> |  DataDropService   |
| (DataDropUser    |     | Resource (JAX-RS)    |     |  (Orchestrator)    |
|  AndKeys.tsx)    |     +----------------------+     +--------------------+
+------------------+                                       |          |
        |                                                  |          |
        |  UI Limits:                          +-----------+          |
        |  - Add User disabled                 |                      |
        |    when users >= MAX_DATADROP_USER    v                      v
        |  - Add Key disabled              +--------+          +-----------+
        |    when keys > 9 (i.e. 10 max)   | ISftp  |          | DataDrop  |
        |                                  | Service |          | Dao       |
        +------>  fetchDataDropSettings    +--------+          | (MySQL)   |
                                               |               +-----------+
                              +----------------+----------------+
                              |                |                |
                              v                v                v
                    +-------------+  +---------------+  +------------+
                    | IdpSftp     |  | AwsTransfer   |  | SftpService|
                    | Service     |  | Service       |  | (HTTP)     |
                    | (DynamoDB)  |  | (Legacy TF)   |  |            |
                    +-------------+  +---------------+  +------------+
                          |                 |
                          v                 v
                   +-----------+    +---------------+
                   | DynamoDB  |    | AWS Transfer  |
                   | Table:    |    | Family Server |
                   | datadrop- |    | (10 users/    |
                   | sftp-users|    |  server limit)|
                   +-----------+    +---------------+
```

## Component Descriptions

### DataDropService (Orchestrator)
- **Purpose**: Central business logic for DataDrop operations
- **Responsibilities**: User creation/deletion, key add/remove, settings retrieval, limit enforcement
- **Dependencies**: ISftpService, DataDropDao, ServiceConfiguration, FrontDoorClient
- **Type**: Application Service

### ISftpService (Interface)
- **Purpose**: Abstraction over SFTP user management backends
- **Responsibilities**: CRUD for SFTP users and SSH keys
- **Implementations**: IdpSftpService (DynamoDB), AwsTransferService (Transfer Family API), SftpService (HTTP)
- **Type**: Application Interface

### IdpSftpService (New IDP Path)
- **Purpose**: DynamoDB-backed user management for IDP-enabled environments
- **Responsibilities**: User CRUD via NoSqlDbApi, key list management via DynamoDB update expressions
- **Dependencies**: NoSqlDbApi, ServiceConfiguration
- **Type**: Application Service
- **Key Detail**: No server-level user limit since DynamoDB has no per-server constraint

### AwsTransferService (Legacy Path)
- **Purpose**: Direct AWS Transfer Family SDK calls
- **Responsibilities**: CreateUser, DeleteUser, ImportSshPublicKey, DeleteSshPublicKey
- **Dependencies**: AWSTransfer SDK client
- **Type**: Application Service
- **Key Detail**: Subject to 10 users per server hard limit

### DataDropDao / MySqlDataDropDao
- **Purpose**: MySQL persistence for DataDrop metadata
- **Responsibilities**: Store/retrieve user records from AC_DATADROPSETTINGS table
- **Dependencies**: JOOQ, DataSource
- **Type**: Persistence

## Service Binding Logic (ServiceModule.java)

```
if (!isAzure && awsConfiguration != null && awsConfiguration.isFeatureIdpEnabled()) {
    bind(ISftpService.class).to(IdpSftpService.class);        // IDP path
} else {
    bind(ISftpService.class).to(SftpService.class);           // Non-IDP AWS path
}
// Legacy direct Transfer binding:
bind(ISftpService.class).to(AwsTransferService.class);        // Legacy AWS Transfer path
```

## Data Flow - Fetch DataDrop Settings

```
UI: GET /api/v1/datadrop/settings
        |
        v
DataDropService.fetchDataDropSettings()
        |
        +-- 1. Get customer domain from FrontDoor
        +-- 2. Check override list
        +-- 3. Get users from MySQL (DataDropDao)
        +-- 4. For each user:
        |       +-- ISftpService.describeUser()
        |       +-- Get public keys from backend
        +-- 5. Set enableAddUser = (userCount < MAX_DATADROP_USER)
        +-- 6. Return DatadropSettings to UI
        |
        v
UI receives: { enableAddUser, datadropUserAndKeysList, serverId }
```

## Data Flow - Add Public Key

```
UI: POST addDatadropPublicKey({ userName, publicKey })
        |
        v
DataDropService.addPublicKey(DataDropSource)
        |
        +-- 1. Determine serverId and region
        +-- 2. ISftpService.importSshPublicKey(publicKey, serverId, username)
        |       +-- [IDP]: DynamoDB list_append to publicKeys attribute
        |       +-- [Legacy]: AWS Transfer ImportSshPublicKey API
        +-- 3. Return success
```

## Integration Points

- **AWS Transfer Family**: Managed SFTP server hosting customer endpoints
- **DynamoDB**: IDP user store (table: `datadrop-sftp-users`)
- **MySQL**: Local metadata store (table: AC_DATADROPSETTINGS)
- **FrontDoor**: Authentication/authorization service for user identity
- **S3**: File storage backend for SFTP home directories

## Current Limits

| Limit | Current Value | Location | Enforcement |
|---|---|---|---|
| Max users per customer | 3 | `ApptioConstants.MAX_DATADROP_USER` | Backend (DataDropService) |
| Max public keys per user | 10 | UI: `publicKey.length > 9` | Frontend only (DataDropUserAndKeys.tsx) |
| DynamoDB item size | 400KB | AWS limit | Theoretical ceiling for key storage |
