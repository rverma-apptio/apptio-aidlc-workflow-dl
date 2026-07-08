# Execution Plan - CONNECT-9332

## Detailed Analysis Summary

### Transformation Scope
- **Transformation Type**: Single component modification (within existing DataDrop subsystem)
- **Primary Changes**: Constant update, validation logic additions in existing service classes
- **Related Components**: ApptioConstants, DataDropService, IdpSftpService, UI DataDropUserAndKeys

### Change Impact Assessment
- **User-facing changes**: Yes — users can now create up to 10 SFTP users (was 3)
- **Structural changes**: No — no new classes or architectural changes
- **Data model changes**: No — DynamoDB schema unchanged, MySQL schema unchanged
- **API changes**: No — existing endpoints, new error response for limit violations
- **NFR impact**: Yes — new backend validation (security defense-in-depth)

### Component Relationships
```
ApptioConstants.MAX_DATADROP_USER
        |
        +-- DataDropService.fetchDataDropSettings() [reads constant]
        +-- DataDropService.createDataDropUser() [needs new validation]
        |
IdpSftpService.importSshPublicKey() [needs new key count validation]
        |
        +-- describeUser() [already called, provides key count]
```

### Risk Assessment
- **Risk Level**: Low
- **Rollback Complexity**: Easy (revert constant and remove validation)
- **Testing Complexity**: Moderate (need PBT + example-based tests for both limits)

## Workflow Visualization

```mermaid
flowchart TD
    Start(["CONNECT-9332"])

    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection<br/>COMPLETED"]
        RE["Reverse Engineering<br/>COMPLETED"]
        RA["Requirements Analysis<br/>COMPLETED"]
        US["User Stories<br/>SKIP"]
        WP["Workflow Planning<br/>COMPLETED"]
        AD["Application Design<br/>SKIP"]
        UG["Units Generation<br/>SKIP"]
    end

    subgraph CONSTRUCTION["CONSTRUCTION PHASE"]
        FD["Functional Design<br/>SKIP"]
        NFRA["NFR Requirements<br/>SKIP"]
        NFRD["NFR Design<br/>SKIP"]
        ID["Infrastructure Design<br/>SKIP"]
        CG["Code Generation<br/>EXECUTE"]
        BT["Build and Test<br/>EXECUTE"]
    end

    Start --> WD
    WD --> RE
    RE --> RA
    RA --> WP
    WP --> CG
    CG --> BT
    BT --> End(["Complete"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RE fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style AD fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style UG fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style FD fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style ID fill:#BDBDBD,stroke:#424242,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000

    linkStyle default stroke:#333,stroke-width:2px
```

### Text Alternative
```
INCEPTION PHASE:
  - Workspace Detection (COMPLETED)
  - Reverse Engineering (COMPLETED)
  - Requirements Analysis (COMPLETED)
  - User Stories (SKIP)
  - Workflow Planning (COMPLETED)
  - Application Design (SKIP)
  - Units Generation (SKIP)

CONSTRUCTION PHASE:
  - Functional Design (SKIP)
  - NFR Requirements (SKIP)
  - NFR Design (SKIP)
  - Infrastructure Design (SKIP)
  - Code Generation (EXECUTE)
  - Build and Test (EXECUTE)
```

## Phases to Execute

### INCEPTION PHASE
- [x] Workspace Detection (COMPLETED)
- [x] Reverse Engineering (COMPLETED)
- [x] Requirements Analysis (COMPLETED)
- [x] User Stories - SKIP
  - **Rationale**: Internal enhancement, no new user personas, clear scope from JIRA ticket
- [x] Workflow Planning (COMPLETED)
- [x] Application Design - SKIP
  - **Rationale**: No new components or services. Changes are within existing class boundaries (constant update + validation additions to existing methods)
- [x] Units Generation - SKIP
  - **Rationale**: Single unit of work. All changes are in one codebase (apptioconnect) with tightly coupled modifications across 3-4 files

### CONSTRUCTION PHASE
- [x] Functional Design - SKIP
  - **Rationale**: No new data models, no complex business logic. Changes are straightforward limit value update and count-check validation
- [x] NFR Requirements - SKIP
  - **Rationale**: NFR requirements already captured in requirements.md (security validation, error handling). No new tech stack selection needed
- [x] NFR Design - SKIP
  - **Rationale**: NFR Requirements skipped; existing patterns (HTTP 400, input validation) are well-established in codebase
- [x] Infrastructure Design - SKIP
  - **Rationale**: No infrastructure changes. DynamoDB table unchanged, no new AWS resources
- [ ] Code Generation - EXECUTE
  - **Rationale**: Implementation needed: constant update, backend validation in DataDropService and IdpSftpService, unit tests, PBT tests
- [ ] Build and Test - EXECUTE
  - **Rationale**: Build verification and comprehensive test execution instructions needed

## Single Unit of Work

This project is a single unit — no decomposition needed:
- **Unit**: `datadrop-limit-update`
- **Scope**: Update constant + add backend validation + tests
- **Target workspace**: `/Users/mayank/Desktop/git/apptioconnect`

## Estimated Timeline
- **Total Stages Remaining**: 2 (Code Generation + Build and Test)
- **Estimated Duration**: 1 session
- **Complexity**: Low-Moderate

## Success Criteria
- **Primary Goal**: DataDrop user limit updated to 10 with backend validation for both user count and key count
- **Key Deliverables**:
  - Updated `MAX_DATADROP_USER` constant
  - Backend validation in `DataDropService.createDataDropUser()` (user count)
  - Backend validation in `IdpSftpService.importSshPublicKey()` (key count)
  - Unit tests for validation logic
  - Property-based tests for limit invariants
- **Quality Gates**:
  - All existing tests pass with updated constant
  - New validation tests pass
  - PBT tests demonstrate limit properties hold for all valid inputs
  - Security compliance verified (input validation, error handling)
