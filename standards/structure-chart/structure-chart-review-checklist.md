# QA Review Checklist – Structure Charts

This checklist must be completed before approving any Structure Chart.

## 1. Structural Hierarchy Validation

### 1.1 Top-Level Control Module

- [ ] There is a clear root module (main controller)
- [ ] Root module represents system-level coordination
- [ ] No multiple unrelated top-level roots (unless justified)

Reject if hierarchy is unclear.

### 1.2 Decomposition Correctness

- [ ] Each module decomposes into meaningful submodules
- [ ] Decomposition reflects functional breakdown (not sequencing)
- [ ] No unnecessary intermediate modules
- [ ] No “God module” coordinating unrelated logic

QA Question:
> Does this breakdown reflect responsibilities or just steps?

## 2. Parameter & Arrow Validation

Structure charts represent **data passed between modules**, not control sequencing.

- [ ] Arrows are used only when data is passed
- [ ] No arrows used to indicate execution order
- [ ] If data is returned, arrow direction is shown correctly
- [ ] If both send and return exist, both directions are modeled

Reject if arrows represent control flow instead of data.

## 3. Signature Consistency (Critical Check)

For each callee:

- [ ] All callers pass the same parameter structure
- [ ] Parameter meaning is consistent across callers
- [ ] Return values are consistent across callers
- [ ] No contradictory parameter usage

QA Question:
> Could this module have a single function signature that satisfies all callers?

Reject if not consistent.

## 4. Module Cohesion

A module is a function, procedure, or program unit that performs a specific task.

For each module:

- [ ] Function has a single clear responsibility
- [ ] Function name is a verb phrase (ValidateInput)
- [ ] Function is not performing unrelated tasks
- [ ] Function is not simply delegating without purpose

Reject low-cohesion modules.

## 5. Coupling Validation

- [ ] Modules depend only on necessary parameters
- [ ] No unnecessary global data passing
- [ ] No excessive parameter lists (data clumps)
- [ ] No hidden dependencies not shown in chart

QA Question:
> Is this module tightly coupled to too many other modules?

## 6. Control Flow Misuse Check

Reject if:

- [ ] Modules are chained left-to-right to show sequence
- [ ] Chart resembles a flowchart
- [ ] Decision logic is embedded visually

Structure charts show hierarchy, not sequence.

## 7. Data Passing Integrity

- [ ] Parameters passed are meaningful domain values
- [ ] No ambiguous parameter names (“data”, “info”)
- [ ] Return values are explicitly modeled when needed

## 8. Diagram Clarity & Scope

- [ ] Hierarchy visually readable (top → down)
- [ ] No excessive crossing lines
- [ ] Decomposition depth reasonable
- [ ] No mixing with DFD or UML symbols


## 9. Final QA Decision

- ☐ Approve
- ☐ Requires Revision
- ☐ Requires Redesign (Major Functional Architecture Issue)