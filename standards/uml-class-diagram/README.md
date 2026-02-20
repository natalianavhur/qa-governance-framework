# QA Guidelines – UML Class Diagrams

This directory contains the official Quality Assurance standards for reviewing
UML Class Diagrams.

All QAs must follow these standards when reviewing diagrams.

## Purpose

Class diagrams describe nouns (classes), their state (attributes), their behavior (operations), and their relationships. They do not describe method internals (that belongs in pseudocode/flowcharts/structure charts). 

**What QAs must review (every time)**

1. Notation correctness (is the diagram “valid UML class diagram language”?)

2. Completeness (does the diagram reflect what the system needs at the right abstraction?)

3. Design logic (cohesion, encapsulation/data protection, relation correctness, and “is this class/method justified?”)

**Required artifacts (minimum)**

- A class diagram (UML)
- If behavior is ambiguous: link to pseudocode/flowchart/structure chart (as needed) 

**QA deliverable format**

Each QA review comment must include:

- Finding (what’s wrong / what’s missing)
- Impact (why it matters)
- Fix recommendation (what to change)
- Reference (optional but preferred: section/unit citation above)

## Files in This Directory

- `class-diagram-review-checklist.md`
- `class-diagram-relations-guide.md`
- `class-diagram-submission-standard.md`

All three must be used during review.
