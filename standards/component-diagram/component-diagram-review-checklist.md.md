# QA Review Checklist – UML Component Diagrams

This checklist must be completed before approving any component diagram.

## 1. Structural Validation

### Component Structure

- [ ] Each component represents a module/subsystem/deployable unit
- [ ] No class attributes inside components
- [ ] No method lists inside components
- [ ] Component names are nouns
- [ ] No vague names (Manager, Helper, Util)

Reject if component contains class-diagram content.

## 2. Interface Validation

### 2.1 Provided Interfaces (Lollipop)

- [ ] Interface represents a real service
- [ ] Provided by exactly one component
- [ ] No orphan provided interfaces
- [ ] Interface name reflects responsibility

### 2.2 Required Interfaces (Socket)

- [ ] Required interface corresponds to real dependency
- [ ] Connected to exactly one provided interface
- [ ] No floating required interfaces
- [ ] No required-to-required connections

Reject if interface binding is incorrect.

## 3. Assembly Connector Validation

- [ ] Required connects only to Provided
- [ ] No direct component-to-component connection
- [ ] No lollipop-to-lollipop connection
- [ ] No socket-to-socket connection
- [ ] Interfaces clearly separated visually

Reject malformed connectors.

## 4. Architectural Layering Validation

- [ ] UI depends on Application only
- [ ] Application depends on Domain
- [ ] Domain does NOT depend on Infrastructure
- [ ] Infrastructure does not depend on UI
- [ ] No circular dependencies

Reject circular dependency.

## 5. Dependency Minimalism

- [ ] Component depends only on necessary interfaces
- [ ] No “God component”
- [ ] No bidirectional dependencies

QA Question:

> Is this dependency essential for this component’s responsibility?

## 6. Interface Cohesion

- [ ] Each interface groups related responsibilities
- [ ] No mixed unrelated services
- [ ] Interface follows single responsibility principle

Reject bloated interfaces.

## 7. Encapsulation at Architectural Level

- [ ] Internal data structures are not exposed across boundaries
- [ ] No direct dependency bypassing declared interface
- [ ] Components interact only through interfaces

Reject boundary leakage.

## 8. External Systems Modeling

- [ ] Database accessed only via infrastructure component
- [ ] UI does not connect directly to DB
- [ ] External services modeled as components

Reject layer violations.

## 9. Diagram Clarity & Scope

- [ ] Diagram readable
- [ ] No excessive crossing lines
- [ ] Interfaces clearly visible
- [ ] Diagram does not mix viewpoints

## 10. Final QA Decision

- ☐ Approve
- ☐ Requires Revision
- ☐ Requires Redesign (Architectural Issue)
