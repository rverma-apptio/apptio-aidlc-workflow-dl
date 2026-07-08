# Requirements Verification Questions - CONNECT-9332

Please answer the following questions to help clarify the requirements for the user limit and public key limit review.

---

## Question 1
What should the new maximum number of DataDrop SFTP users per customer domain be? (Currently MAX_DATADROP_USER = 3, old Transfer Family limit was 10 per server shared across customers)

A) Remove the limit entirely (no cap — bounded only by DynamoDB 400KB item size)

B) Increase to 10 users per customer domain

C) Increase to 20 users per customer domain

D) Keep at 3 but make it configurable per environment (via YAML config)

E) Other (please describe after [Answer]: tag below)

[Answer]: 
B)

---

## Question 2
What should the maximum number of public keys per user be? (Currently 10, enforced only in UI with no backend validation)

A) Keep at 10 keys per user (add backend validation to match UI)

B) Increase to 20 keys per user

C) Increase to 50 keys per user

D) Remove the limit entirely (bounded only by DynamoDB item size ~400KB)

E) Other (please describe after [Answer]: tag below)

[Answer]: 
A)

---

## Question 3
Should the user limit be enforced globally (same for all environments) or should per-domain/per-environment overrides be supported?

A) Global limit — same for all customers in all environments

B) Per-environment limit — different limits for prod vs non-prod (e.g., higher in dev/staging)

C) Per-domain limit — individual customers can have custom limits (stored in config or DB)

D) Other (please describe after [Answer]: tag below)

[Answer]: 
A)

---

## Question 4
Where should the new limits be enforced?

A) Backend only — single source of truth, return appropriate error to UI

B) Both backend and frontend — backend validates and returns errors, UI also disables buttons proactively for better UX

C) Frontend only — keep current pattern (UI-only for keys, backend for users)

D) Other (please describe after [Answer]: tag below)

[Answer]: 
B)

---

## Question 5
When the user limit is reached, what should happen on the backend when a create-user request arrives?

A) Return HTTP 400 (Bad Request) with a clear error message explaining the limit

B) Return HTTP 409 (Conflict) indicating a resource constraint violation

C) Return HTTP 403 (Forbidden) indicating the action is not allowed

D) Other (please describe after [Answer]: tag below)

[Answer]: 
A)

---

## Question 6
Does this change apply ONLY to the IDP (DynamoDB) path, or should it also update limits for the legacy Transfer Family path?

A) IDP path only — legacy path keeps current behavior (will eventually be deprecated)

B) Both paths — update limits consistently across IDP and legacy

C) Other (please describe after [Answer]: tag below)

[Answer]: 
A)

---

## Question 7: Security Extensions
Should security extension rules be enforced for this project?

A) Yes — enforce all SECURITY rules as blocking constraints (recommended for production-grade applications)

B) No — skip all SECURITY rules (suitable for PoCs, prototypes, and experimental projects)

C) Other (please describe after [Answer]: tag below)

[Answer]: 
A)
---

## Question 8: Property-Based Testing Extension
Should property-based testing (PBT) rules be enforced for this project?

A) Yes — enforce all PBT rules as blocking constraints (recommended for projects with business logic, data transformations, serialization, or stateful components)

B) Partial — enforce PBT rules only for pure functions and serialization round-trips (suitable for projects with limited algorithmic complexity)

C) No — skip all PBT rules (suitable for simple CRUD applications, UI-only projects, or thin integration layers with no significant business logic)

D) Other (please describe after [Answer]: tag below)

[Answer]: 
A)

---
