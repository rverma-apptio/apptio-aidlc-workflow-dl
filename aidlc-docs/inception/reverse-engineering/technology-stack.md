# Technology Stack - DataDrop Subsystem (CONNECT-9332)

## Programming Languages
| Language | Version | Usage |
|---|---|---|
| Java | 21 | Backend service |
| TypeScript | 4.x | Frontend UI components |

## Frameworks
| Framework | Version | Purpose |
|---|---|---|
| Dropwizard | 4.0.14 | REST API framework |
| React | 18.x | UI component library |
| Redux | 4.x | Frontend state management |
| Material UI (MUI) | 5.x | UI component library |

## Infrastructure
| Service | Purpose |
|---|---|
| AWS Transfer Family | Managed SFTP server endpoint |
| AWS DynamoDB | IDP user store (table: datadrop-sftp-users) |
| AWS S3 | File storage for SFTP home directories |
| MySQL | Application metadata (AC_DATADROPSETTINGS table) |

## Build Tools
| Tool | Version | Purpose |
|---|---|---|
| Maven | 3.x | Java build |
| Yarn | 1.x | Frontend dependency management and build |

## Testing Tools
| Tool | Version | Purpose |
|---|---|---|
| JUnit | 4.x | Java unit tests |
| Mockito | 4.x | Java mocking |
| Jest | 29.x | TypeScript/React testing |
| React Testing Library | 14.x | UI component testing |

## Dependency Injection
| Tool | Version | Purpose |
|---|---|---|
| Google Guice | 7.0.0 | Java DI container |

## Data Access
| Tool | Version | Purpose |
|---|---|---|
| JOOQ | 3.14.11 | Type-safe SQL generation |
| NoSqlDbApi (Nephology) | Internal | DynamoDB access abstraction |
