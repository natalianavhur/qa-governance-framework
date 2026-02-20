# QA Review Checklist – Data Flow Diagrams (DFDs)

This checklist must be completed before approving any DFD diagram.

## 1. Structural Validation

### 1.1 Correct DFD Elements Present

- [ ] External Entities (Interactors) are shown (outside the system boundary)
- [ ] Processes are shown (transformations)
- [ ] Data Stores are shown (data at rest)
- [ ] Data Flows are shown as arrows
- [ ] Sub-system boundary is shown when scope separation is needed

Reject if the diagram uses component/class notation for a DFD submission.

### 1.2 Naming Rules

**External Entities**
- [ ] Entities are nouns (User, Admin, Payment Provider)
- [ ] Entities represent actors outside the system
- [ ] Entities are placed around the diagram perimeter for readability

**Processes**
- [ ] Processes are verb phrases (“Validate Credentials”, “Save Shopping List”)
- [ ] Processes have a unique ID/number (1.0, 2.0, 3.0 …)

**Data Stores**
- [ ] Stores are nouns (User Store, ShoppingList Store)
- [ ] Stores have a unique ID label (D1, D2, D3 …)

**Flows**
- [ ] Every flow is labeled with meaningful data content (not generic “data”)

## 2. Connection Validity (Illegal Connections Check)

Reject immediately if ANY of the following exist:

- [ ] External Entity ↔ External Entity (illegal)
- [ ] External Entity ↔ Data Store (illegal)
- [ ] Data Store ↔ Data Store (illegal)
- [ ] Process ↔ Process is allowed only if the flow label is meaningful and justified
- [ ] Any unlabeled flow arrows (unless legend explicitly defines a single universal meaning)

**QA Question:**
> Can every flow be traced as “data moving” rather than “control sequencing”?

## 3. Process Integrity Checks

For each process:

- [ ] Has at least one incoming flow
- [ ] Has at least one outgoing flow
- [ ] Incoming/outgoing flows are logically related (no “teleport data”)
- [ ] Process name matches transformation being performed
- [ ] Process is not acting as a “god process” doing everything

Reject if a process has only inputs or only outputs.

## 4. Data Store Integrity Checks

For each data store:

- [ ] Store represents persistent data (not temporary variables)
- [ ] Store is accessed only through processes
- [ ] Store flows are labeled as read/write intent (recommended)
- [ ] Store name matches domain meaning

**QA Question:**
> If this is “data at rest,” where is it stored and who owns access?


## 5. Flow Label Quality (No Guessing Rule)

- [ ] Flow labels specify the payload (“Login Request”, “Validated User”, “Updated Settings”)
- [ ] Flow labels are consistent across levels (same meaning if reused)
- [ ] Bidirectional flows are represented as two labeled arrows (recommended)

Reject if flow labels are vague and force implementers to guess.

## 6. Leveling, Numbering, and Balancing

If the diagram has multiple levels:

- [ ] Level 0 exists (context diagram) or is referenced
- [ ] Level 1 processes are numbered consistently (1.0, 2.0, 3.0 …)
- [ ] Child DFD preserves the parent process boundary (decomposition integrity)
- [ ] Parent inputs/outputs balance with child inputs/outputs (no missing/extra flows)

Reject if decomposition breaks balancing.

## 7. Diagram Clarity & Scope

- [ ] Diagram is readable (minimal crossing lines)
- [ ] Boundary/scope is visible (system vs outside)
- [ ] No mixing with component diagram symbols (lollipops/sockets)
- [ ] No mixing with class diagram content (attributes/methods)

## 8. Final QA Decision

- ☐ Approve
- ☐ Requires Revision
- ☐ Requires Redesign (Major DFD Structure Issue)