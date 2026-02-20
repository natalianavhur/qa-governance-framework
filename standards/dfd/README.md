# QA Guidelines – Data Flow Diagrams (DFDs)

This directory contains the official Quality Assurance standards for reviewing
Data Flow Diagrams (DFDs).

## Purpose

DFDs describe **how data moves through the system**:

- External Entities (interactors)
- Processes (transformations)
- Data Stores (data at rest)
- Data Flows (labeled arrows)
- Sub-systems / boundaries (optional but recommended)

DFDs do NOT describe:

- Function call hierarchy (use Structure Charts)
- Detailed algorithm steps (use flowcharts/pseudocode)
- Class attributes/methods (use UML Class Diagrams)
- Interfaces/dependencies (use UML Component Diagrams)


## What QAs must review (every time)

1. Notation correctness (valid DFD elements + correct connections)
2. Completeness (all required entities/processes/stores/flows exist)
3. Flow validity (no illegal connections; all flows are labeled meaningfully)
4. Balance and decomposition (Level 0 ↔ Level 1/2 consistency; numbering)
5. Design logic (process boundaries make sense; stores accessed only via processes)

## Required Artifacts (minimum)

- A DFD diagram (Level 0 or Level 1+)
- If decomposition is used: parent-level DFD for balancing validation
- If any flow meaning is ambiguous: look at SRS or view/table descriptions to ensure the information and design are applied properly.

## QA Deliverable Format

Each QA review must include:

- Finding (what is wrong or unclear)
- Impact (why it matters)
- Fix recommendation (what to change)
- Reference (optional: diagram element ID / level / related table section)

## Files in This Directory

- `dfd-diagram-review-checklist.md`
- `dfd-diagram-relations-guide.md`
- `dfd-diagram-submission-standard.md`

All three must be used during review.