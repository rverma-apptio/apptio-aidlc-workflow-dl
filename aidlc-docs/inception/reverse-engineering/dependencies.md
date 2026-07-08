# Dependencies - DataDrop Subsystem (CONNECT-9332)

## Internal Dependencies

```
+----------------------+          +-------------------+
| DatadropProvisioning |--------->| DataDropService   |
| Resource (REST)      |          | (Orchestrator)    |
+----------------------+          +-------------------+
                                     |     |      |
                           +---------+     |      +----------+
                           |               |                 |
                           v               v                 v
                    +----------+    +-----------+    +-------------+
                    | ISftp    |    | DataDrop  |    | FrontDoor   |
                    | Service  |    | Dao       |    | Client      |
                    +----------+    +-----------+    +-------------+
                    /    |    \          |
                   /     |     \         v
                  v      v      v   +--------+
       +-------+ +------+ +-----+  | MySQL  |
       | Idp   | | Aws  | | Sftp|  | (JOOQ) |
       | Sftp  | | Xfer | | Svc |  +--------+
       +-------+ +------+ +-----+
           |         |
           v         v
       +-------+ +--------+
       |DynamoDB| |Transfer|
       |  API   | |Family  |
       +-------+ +--------+
```

### DataDropService depends on:
- **ISftpService** (Compile) - User/key CRUD delegation
- **DataDropDao** (Compile) - MySQL metadata operations
- **ServiceConfiguration** (Compile) - Configuration access (serverId, region, IDP flag)
- **FrontDoorClient** (Compile) - User authentication/authorization
- **ConfigurationSettingsCache** (Compile) - Override list access

### IdpSftpService depends on:
- **NoSqlDbApi** (Compile) - DynamoDB operations
- **ServiceConfiguration** (Compile) - IDP table name

### AwsTransferService depends on:
- **AWSTransfer** (Compile) - AWS Transfer Family SDK client

### DataDropUserAndKeys.tsx depends on:
- **Redux store** (Runtime) - DataDrop state slice
- **ApptioConnect app module** (Compile) - Actions, constants, utilities

## External Dependencies

| Dependency | Version | Purpose | License |
|---|---|---|---|
| AWS SDK (Transfer) | 1.x (BOM managed) | Transfer Family API calls | Apache 2.0 |
| AWS SDK (DynamoDB) | 1.x (BOM managed) | DynamoDB operations (via NoSqlDbApi) | Apache 2.0 |
| JOOQ | 3.14.11 | SQL generation for MySQL | Apache 2.0 |
| Guice | 7.0.0 | Dependency injection | Apache 2.0 |
| Jackson | 2.21.2 | JSON serialization | Apache 2.0 |
| React | 18.x | UI rendering | MIT |
| Redux | 4.x | State management | MIT |
| MUI | 5.x | UI component library | MIT |
