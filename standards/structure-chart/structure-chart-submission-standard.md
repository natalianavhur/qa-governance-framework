# Structure Chart Submission Standard

Every structure chart must provide enough clarity to implement the system
without guessing function responsibilities or signatures.

## Required Deliverables

### 1. Root-Level Chart

- One clear top-level control module
- All first-level submodules
- All data passed clearly labeled

Purpose:
System-level functional clarity.

### 2. Decomposition Charts (if applicable)

If modules decompose further:

- Provide lower-level structure charts
- Maintain signature consistency
- Preserve parameter meaning across levels

### 3. Module Responsibility Summary

For each function, provide:

- Short description (1–2 sentences)
- Inputs (parameters)
- Outputs (return values)
- Why module exists

### 4. Signature Declaration

For each module, specify:

- Parameter list (name + meaning)
- Return value (if any)
- Any constraints

Purpose:
QA validation of signature consistency.

## Common Rejection Reasons

- Misuse of arrows to indicate sequence
- Inconsistent parameters across callers
- Low-cohesion modules
- Overly large “God” control module
- Missing return arrows when values are returned
- Excessive parameter passing (data clumps)
- Diagram resembling a flowchart
- Mixing DFD/class diagram notation

## Review Flow

1. Hierarchy validation
2. Parameter direction validation
3. Signature consistency check
4. Cohesion & coupling evaluation
5. Clarity and readability check
6. Final approval decision

Only after all steps pass may a structure chart be approved.