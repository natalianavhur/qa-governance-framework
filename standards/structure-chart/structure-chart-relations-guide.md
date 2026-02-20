# QA Guide – Structure Chart Relationships

Use this guide when validating module interactions.

## 1. Module (Rectangle)

Represents a function or program unit.

Naming rules:

- Verb phrase (ProcessPayment)
- Single responsibility
- No vague names (Manager, Helper, Util)

## 2. Call Relationship (Line)

Represents invocation.

Important:

- The caller regains control automatically after callee finishes.
- Do NOT chain modules to indicate execution order.

## 3. Data Passed (Arrow)

Arrows indicate parameter passing.

Rules:

- Caller → Callee arrow = data sent
- Callee → Caller arrow = data returned
- Both arrows = send and return

Reject if arrows represent sequence instead of data flow.

## 4. Parameter Consistency Rule

If multiple modules call the same submodule:

- Parameter count must match
- Parameter type/meaning must match
- Return behavior must match

Reject if inconsistent.

## 5. Coupling & Cohesion Rules

High Cohesion:
- Module performs one logical task

Low Coupling:
- Minimal required parameters
- No unnecessary shared data

Reject if:
- Module coordinates too many unrelated tasks
- Module depends on excessive external data

## Chief QA Rule

Every module must answer:

> “What single responsibility does this function own?”

If it cannot be answered clearly, request revision.