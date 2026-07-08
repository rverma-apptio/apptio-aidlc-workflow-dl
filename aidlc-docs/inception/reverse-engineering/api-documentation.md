# API Documentation - DataDrop Subsystem (CONNECT-9332)

## REST APIs

### Fetch DataDrop Settings
- **Method**: GET
- **Path**: `/api/v1/datadrop/settings`
- **Purpose**: Retrieve all DataDrop users, their public keys, and UI control flags for the authenticated customer
- **Request**: No body (uses authenticated user context)
- **Response**:
```json
{
  "serverId": "s-xxxxxx.server.transfer.us-west-2.amazonaws.com",
  "enableAddUser": true,
  "storageAccountName": null,
  "customerDomain": "acme.com",
  "datadropUserAndKeysList": [
    {
      "userName": "user1",
      "publicKey": ["ssh-rsa AAAA...", "ssh-rsa BBBB..."],
      "editMode": true
    }
  ],
  "dlClassicMigrated": null
}
```

### Create DataDrop User
- **Method**: POST
- **Path**: `/api/v1/datadrop/users`
- **Purpose**: Provision a new SFTP user with initial public key
- **Request**:
```json
{
  "userName": "newuser",
  "publicKey": "ssh-rsa AAAA...",
  "serverId": ""
}
```
- **Response**: HTTP 200 (success) / 4xx-5xx (error)
- **Validation**: User count must be < MAX_DATADROP_USER (currently 3)

### Add Public Key
- **Method**: POST
- **Path**: `/api/v1/datadrop/publickey`
- **Purpose**: Add an SSH public key to an existing DataDrop user
- **Request**:
```json
{
  "userName": "existinguser",
  "publicKey": "ssh-rsa CCCC...",
  "serverId": ""
}
```
- **Response**: HTTP 200 (success)
- **Validation**: UI prevents adding when keys > 9 (no backend validation currently)

### Delete Public Key
- **Method**: DELETE
- **Path**: `/api/v1/datadrop/publickey`
- **Purpose**: Remove a specific SSH public key from a user
- **Request**:
```json
{
  "userName": "existinguser",
  "publicKey": "ssh-rsa CCCC...",
  "serverId": ""
}
```
- **Response**: HTTP 200 (success)

### Delete DataDrop User
- **Method**: DELETE
- **Path**: `/api/v1/datadrop/users/{userName}`
- **Purpose**: Remove a DataDrop SFTP user and all their keys
- **Response**: HTTP 200 (success)

### Get DataDrop Viewer (File Browser)
- **Method**: GET
- **Path**: `/api/v1/datadrop/viewer?path={path}`
- **Purpose**: List files in SFTP home directory
- **Response**: List of DataDropViewer objects

## Internal APIs (Java)

### ISftpService Interface
```java
public interface ISftpService {
  void importSshPublicKey(String publicKey, String serverId, String username);
  void deleteSshPublicKey(String keyId, String serverId, String username);
  boolean deleteUser(String serverId, String username);
  void createUser(String publicKey, String serverId, String username, String role, String homeDirectoryTarget, HomeDirectoryMapEntry hm);
  void createUser(String publicKey, String serverId, String username, String role, String homeDirectoryTarget, HomeDirectoryMapEntry hm, String domainId, String environmentId);
  DatadropUser describeUser(String serverId, String username);
}
```

### DataDropDao Interface
```java
public interface DataDropDao {
  DatadropSettings getDataDropSettings(String customerName);
  DatadropSettings getDataDropSettings();
  void addDataDropSettings(String userName, String publicKey, String homeDir, String customerName);
  void deleteDataDropUser(String userName);
}
```

## Data Models

### DatadropSettings
- **Fields**: serverId, datadropUserAndKeysList, dlClassicMigrated, enableAddUser, storageAccountName, customerDomain
- **Relationships**: Contains list of DatadropUserAndKeys
- **Key Flag**: `enableAddUser` — controls whether UI "Add User" button is enabled

### DatadropUserAndKeys
- **Fields**: userName (String), publicKey (List of String), editMode (boolean), isSoftDeleted (boolean)
- **Relationships**: Part of DatadropSettings.datadropUserAndKeysList
- **Purpose**: Serialized to JSON for UI consumption

### DatadropUser
- **Fields**: homeDirectory (String), username (String), sshPublicKeys (List of SshPublicKey)
- **Inner Class**: SshPublicKey { keyBody, keyId }
- **Purpose**: Backend representation returned by ISftpService.describeUser()

### DynamoDB Item Schema (IDP Path)
```json
{
  "username": "string (partition key)",
  "domainId": "string",
  "publicKeys": ["string array"],
  "roleArn": "string",
  "homeDirectory": "string",
  "enabled": "boolean",
  "environmentId": "string",
  "updatedAt": "ISO timestamp"
}
```
