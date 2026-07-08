# Reverse Engineering Metadata

**Analysis Date**: 2026-07-08T10:20:00Z
**Analyzer**: AI-DLC
**Workspace**: /Users/mayank/Desktop/git/apptioconnect
**Scope**: DataDrop SFTP User Management subsystem (focused for CONNECT-9332)
**Total Files Analyzed**: 20+

## Artifacts Generated
- [x] business-overview.md
- [x] architecture.md
- [x] code-structure.md
- [x] api-documentation.md
- [x] component-inventory.md
- [x] technology-stack.md
- [x] dependencies.md

## Key Findings Summary

1. **MAX_DATADROP_USER = 3** (in ApptioConstants.java) — This was a legacy constraint from the 10-user-per-server limit on Transfer Family, divided conservatively across customers. With IDP/DynamoDB, this limit is artificial.

2. **Public key limit = 10 per user** — Enforced ONLY in the UI (`publicKey.length > 9` in DataDropUserAndKeys.tsx). No backend validation exists.

3. **IDP path removes server-level limits** — The DynamoDB-backed IdpSftpService has no inherent user count limit. The only theoretical ceiling is the 400KB DynamoDB item size.

4. **Dual enforcement needed** — User limit is backend-enforced (`enableAddUser` flag), key limit is UI-only. Both need review for IDP.
