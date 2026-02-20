# Component Diagram Submission Standard

Based on:
Software Design Second Edition – Unit 2 and Unit 3

---

## Required Deliverables

Every architectural feature submission must include:

---

## 1. High-Level Architecture Diagram

- All major components
- All provided interfaces
- All required interfaces
- No internal implementation details

Purpose:
Architectural clarity and dependency visualization.

---

## 2. Interface Responsibility Justification

For each interface:

- Who provides it?
- Who requires it?
- What responsibility does it expose?
- Why is it cohesive?

---

## 3. Dependency Justification

For each dependency:

- Why does it exist?
- Is it necessary?
- Could it be abstracted?
- Does it violate layering?

---

## 4. Layer Enforcement Confirmation

Explicit confirmation that:

- UI does not depend on DB
- Domain is independent of Infrastructure
- No circular dependencies exist

---

## Common Rejection Reasons

- Circular dependency
- Wrong dependency direction
- Missing interface binding
- Direct component-to-component wiring
- Interface exposing internal structures
- Diagram mixing class-level details
- Architectural layer violation

---

## Review Flow

1. Structural validation
2. Interface validation
3. Dependency validation
4. Layering validation
5. Cohesion validation
6. Final readability review

Only after all steps pass may a diagram be approved.
