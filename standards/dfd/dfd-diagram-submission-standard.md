# DFD Diagram Submission Standard

Every DFD submission must include enough information to implement and test the system
without guessing.

## Required Deliverables

### 1. Diagram Level Declaration

Submissions must clearly state:

- DFD Level (Context / Level 0 / Level 1 / Level 2)
- The system boundary name
- Which parent process (if this is a decomposition)

### 2. Element Inventory

Each submission must include:

- External Entities list (E1, E2… or explicit names)
- Processes list with numbering (1.0, 2.0…)
- Data Stores list (D1, D2…)
- Data Flows list with labels

Purpose:
Traceability and completeness checking.

### 3. Flow Definitions (No Guessing Rule)

For each flow label, provide 1–2 lines:

- What the payload contains
- Why it flows that direction

Example:
- “Login Request” = username/password input from User to Authenticate Process
- “Authenticated User” = user identity + session token output

### 4. Balancing Evidence (if decomposition exists)

If submitting Level 1+:

- Provide the parent-level diagram link/reference
- Confirm parent inputs/outputs match the child inputs/outputs

## Common Rejection Reasons

- Unlabeled flows
- Illegal connections (Entity↔Store, Store↔Store, Entity↔Entity)
- Processes with only inputs or only outputs
- Mixed notation (component/class symbols in a DFD)
- Missing boundary definition
- Decomposition breaks balancing
- Vague flow labels (“data”, “info”, “updates”)

## Review Flow

1. Structural validation (elements + naming)
2. Illegal connection scan
3. Process integrity scan (I/O completeness)
4. Store integrity scan (process-only access)
5. Flow label quality verification
6. Leveling + balancing (if applicable)
7. Final readability review

Only after all steps pass may a DFD be approved.