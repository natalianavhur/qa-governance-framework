# QA Guidelines – UML Component Diagrams

This directory contains the official Quality Assurance standards for reviewing
UML Component Diagrams.

All QAs must follow these standards when reviewing component diagrams.

## Purpose

Component diagrams describe:

- Architectural modules
- Interfaces (provided / required)
- Dependencies
- Layering
- Deployment boundaries

They do NOT describe:

- Class attributes
- Method implementations
- Internal logic

## What QAs must review (every time)

1. Notation correctness (valid UML component notation)
2. Architectural correctness (dependency direction and layering)
3. Interface clarity (contracts are cohesive and justified)
4. Encapsulation at module level (no boundary leakage)

## Required Artifacts (minimum)

- A component diagram (UML)
- If ambiguity exists: link to class diagram or SRS section

## QA Deliverable Format

Each QA review must include:

- Finding (what is wrong or unclear)
- Impact (architectural consequence)
- Fix recommendation
- Reference (unit/chapter if applicable)

## Files in This Directory

- `component-diagram-review-checklist.md`
- `component-diagram-relations-guide.md`
- `component-diagram-submission-standard.md`

All three must be used during review.