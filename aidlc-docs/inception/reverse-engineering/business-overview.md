# Business Overview - DataDrop SFTP User Management (CONNECT-9332)

## Business Context

ApptioConnect (DataLink) provides a secure file drop mechanism called "DataDrop" that enables customers to upload data files via SFTP. The system provisions SFTP users with SSH public keys, enforced by AWS Transfer Family servers. A new IDP-based DynamoDB approach replaces the legacy per-server user model, removing previous hardware limits.

## Business Transactions

| Transaction | Description |
|---|---|
| Create DataDrop User | Provisions an SFTP user for a customer domain with a home directory and initial SSH public key |
| Add Public Key | Appends an additional SSH public key to an existing DataDrop user |
| Delete Public Key | Removes a specific SSH public key from a user's authorized keys list |
| Delete DataDrop User | Removes a DataDrop SFTP user entirely (soft-delete in MySQL, hard-delete in DynamoDB) |
| Fetch DataDrop Settings | Retrieves all DataDrop users and their public keys for a customer domain, along with UI state flags |
| View DataDrop Files | Lists files in the customer's SFTP home directory |

## Business Dictionary

| Term | Meaning |
|---|---|
| DataDrop | The feature allowing customers to push files to ApptioConnect via SFTP |
| SFTP User | A provisioned user identity on AWS Transfer Family that can connect via SFTP protocol |
| Public Key | An SSH RSA/ED25519 public key used to authenticate an SFTP user |
| IDP (Identity Provider) | The new DynamoDB-backed custom identity provider for AWS Transfer Family (replaces per-server user limits) |
| Transfer Family | AWS managed SFTP service that hosts customer-facing SFTP endpoints |
| Customer Domain | The unique tenant identifier (e.g., "acme.com") used to scope DataDrop resources |
| MAX_DATADROP_USER | A constant limiting the number of SFTP users per customer domain (currently 3) |
| Apptio User | A special system-managed SFTP user prefixed `apptio_` used by Apptio staff for support |

## Component Level Business Descriptions

### DataDropService
- **Purpose**: Orchestrates all DataDrop business operations including user CRUD and settings retrieval
- **Responsibilities**: User provisioning, key management, enforcing user limits, delegating to SFTP service implementation

### IdpSftpService
- **Purpose**: DynamoDB-backed SFTP user management for IDP-enabled environments
- **Responsibilities**: CRUD operations on DynamoDB `datadrop-sftp-users` table, key append/remove via list operations

### AwsTransferService
- **Purpose**: Legacy AWS Transfer Family API-based user management
- **Responsibilities**: Direct AWS Transfer Family SDK calls for user/key CRUD (non-IDP path)

### SftpService
- **Purpose**: Alternative SFTP service implementation (non-AWS path)
- **Responsibilities**: HTTP-based SFTP operations for environments not using AWS Transfer directly

### DataDropDao / MySqlDataDropDao
- **Purpose**: MySQL persistence for DataDrop user metadata
- **Responsibilities**: Stores username, public key, home directory, customer name in AC_DATADROPSETTINGS table

### DataDropUserAndKeys (UI Component)
- **Purpose**: React component for displaying and managing a user's SSH keys
- **Responsibilities**: Add/delete keys, enforces UI-level key limit (max 10 per user)
