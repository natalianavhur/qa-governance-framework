# QA Guide – DFD Relationships & Rules

Use this guide when validating whether a connection is legal and meaningful.

## 1. External Entity

**Meaning:** An actor/system outside the boundary that provides or consumes data.

**Allowed connections:**
- External Entity → Process
- Process → External Entity

**Illegal connections (Reject):**
- External Entity → Data Store
- External Entity → External Entity

**QA Rule:**
> Entities never touch data stores directly.

## 2. Process

**Meaning:** A transformation step (data is created, validated, filtered, derived, or routed).

**Allowed connections:**
- Entity ↔ Process
- Process ↔ Store
- Process ↔ Process

**Integrity rules:**
- Must have at least one input and one output
- Must be named as a verb phrase
- Must not exist only to “pass through” without transformation (unless explicitly acting as a router/dispatcher)

**QA Rule:**
> If a process has only one input and one output with the same label, ask why it exists.

## 3. Data Store (D1, D2, D3…)

**Meaning:** Data at rest (DB table, file store, persistent cache).

**Allowed connections:**
- Store ↔ Process

**Illegal connections (Reject):**
- Store ↔ Store
- Store ↔ External Entity

**QA Rule:**
> Stores are accessed only via processes.

## 4. Data Flow (Arrow)

**Meaning:** Named payload moving between elements.

**Rules:**
- Must be labeled (payload name)
- Must represent data, not control sequence
- If direction is bidirectional, model as two arrows (recommended)

**QA Rule:**
> If the label is “data” or “info,” request revision.


## 5. Sub-system / Boundary

**Meaning:** A grouping boundary used to show scope or modular separation.

**Rules:**
- External entities must remain outside boundary
- All internal processes/stores must be inside boundary

**QA Rule:**
> The boundary clarifies what your system owns.


## Chief QA Rule

Every arrow must answer:

> “What data is moving?”  
If it cannot be answered from the label, the diagram is not QA-approvable.