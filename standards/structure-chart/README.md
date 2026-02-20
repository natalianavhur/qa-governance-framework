# QA Guidelines – Structure Charts

This directory contains the official Quality Assurance standards for reviewing
Structure Charts.

## Purpose

Structure Charts describe:

- Functional decomposition
- Call hierarchy (who calls whom)
- Parameter passing
- Return values
- Control modules vs worker modules

Structure Charts do NOT describe:

- Data movement (use DFD)
- Internal algorithms (use pseudocode/flowcharts)
- Object relationships (use UML Class Diagrams)
- Interface contracts (use Component Diagrams)

## What QAs must review (every time)

1. Structural hierarchy correctness
2. Parameter direction correctness
3. Signature consistency across callers
4. Functional cohesion and responsibility clarity
5. Absence of control-flow misuse

## Required Artifacts (minimum)

- A Structure Chart diagram
- If decomposition continues: lower-level structure charts
- If ambiguity exists: look at SRS or view/table descriptions to ensure the information and design are applied properly.

## QA Deliverable Format

Each QA review must include:

- Finding (what is wrong or unclear)
- Impact (design consequence)
- Fix recommendation
- Element reference (function/module name)

## Files in This Directory

- `structure-chart-review-checklist.md`
- `structure-chart-relations-guide.md`
- `structure-chart-submission-standard.md`

All three must be used during review.