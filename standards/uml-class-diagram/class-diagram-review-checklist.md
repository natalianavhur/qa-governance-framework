# QA Review Checklist – UML Class Diagrams

This checklist must be completed before approving any class diagram.

## 1. Structural Validation

### Class Box Structure

* [ ] Class name is in the top compartment
* [ ] Attributes are in the middle compartment
* [ ] Operations are in the bottom compartment
* [ ] Attributes appear above operations
* [ ] No mixing of attributes and operations

Reject if compartments are incorrectly structured.

### 1.2 Naming Rules

* [ ] Class names are nouns (classes represent “things”)
* [ ] Names are singular
* [ ] No verb-based class names (`ProcessManager`) unless justified
* [ ] No vague names (`Helper`, `Manager`, `Util`) without domain meaning
* [ ] If relevant, class is fully qualified (namespace, nesting, inheritance context included)

**QA Question:**

> Does this name reflect a domain concept, or an implementation trick?

## 2. Attribute Validation (State Integrity)

### 2.1 State Correctness

* [ ] Attributes represent persistent state (member variables)
* [ ] No temporary/local variables shown as attributes
* [ ] No computed values stored unnecessarily

**QA Question:**

> Is this true state, or derived/calculated data that shouldn’t be stored?

### 2.2 Type & Multiplicity

* [ ] Every attribute includes a type
* [ ] Collections specify multiplicity (`[*]`, `0..*`, `1..*`, etc.)
* [ ] Ranges are logical and consistent

Reject if types or multiplicity are ambiguous.


### 2.3 Visibility & Data Protection (Encapsulation Check)

* [ ] Visibility symbols are valid (`+ - # ~ /`)
* [ ] Member variables are private unless strong justification exists
* [ ] No uncontrolled public state

**QA Questions:**

* Who needs to read this?
* Who needs to modify this?
* What prevents invalid state?

If any outside class can directly modify critical state → strong warning.

## 3. Operation Validation (Behavior Integrity)

### 3.1 Signature Quality

* [ ] Parameters include types
* [ ] Return types are specified
* [ ] Visibility modifiers are correct
* [ ] No implementation details in names

### 3.2 Responsibility Alignment

For each public method:

* [ ] It satisfies a clear requirement
* [ ] It supports the class responsibility
* [ ] It is cohesive (does one logical task)
* [ ] It does not coordinate too many unrelated responsibilities

**QA Questions:**

* What requirement justifies this method?
* If we delete this method, what breaks?
* Does this method belong in this class?

### 3.3 Accessor / Mutator Discipline

For each public method, classify:

* [ ] Constructor (initializes state)
* [ ] Accessor (retrieves state)
* [ ] Mutator (changes state)

Then verify:

* [ ] Constructors fully initialize required state
* [ ] Mutators validate inputs and preserve invariants
* [ ] Accessors do NOT modify state

Reject if mutators allow invalid states.

## 4. Responsibility Analysis

### 4.1 Single Responsibility

* [ ] Class has a clear, focused purpose
* [ ] No “God Class” coordinating unrelated subsystems
* [ ] Attributes support operations
* [ ] Operations justify attributes

**QA Question:**

> Does this class have one mission, or multiple unrelated roles?

### 4.2 Variant Justification

* [ ] Class has unique behavior or state
* [ ] It is not redundant with another class

**QA Question:**

> What is unique about this class? Why does it exist?

If no clear variant exists → challenge its necessity.

## 5. Relationship Verification (Has-a vs Is-a)

### 5.1 Inheritance (Is-a)

* [ ] Child truly specializes parent concept
* [ ] Substitution principle logically holds
* [ ] Inheritance is not used just for code reuse

**QA Question:**

> Is the child truly a type of the parent, or are we forcing inheritance?

Reject misuse of inheritance.

### 5.2 Composition vs Aggregation vs Association vs Dependency

### Composition

* [ ] Owner controls lifecycle
* [ ] Object is part of identity

### Aggregation

* [ ] Object exists independently
* [ ] Shared reference

### Association

* [ ] Used temporarily (parameters/local variables)
* [ ] Not part of identity

### Dependency

* [ ] Only indirect/static/helper usage

**QA Question:**

> Is this relation part of identity, or temporary usage?

Wrong relation type → requires correction.

### 5.3 Nested Class Check

* [ ] Nested class only makes sense within enclosing class
* [ ] It is not artificially hidden

**QA Question:**

> Could this class logically exist outside this container?

## 6. Multiplicity & Constraint Validation

* [ ] All relevant associations include multiplicity
* [ ] Multiplicity values are realistic
* [ ] No missing constraints

Reject diagrams that omit multiplicity where required.

## 7. Design Smell Detection (Automatic Red Flags)

Reject or escalate if you see:

* Public attributes without justification
* “Manager” classes doing everything
* Inheritance used where composition is clearer
* Classes with no unique responsibility
* Methods that coordinate many unrelated objects
* Circular dependencies
* Excessive getters/setters exposing entire internal state

## 8. Diagram Quality & Scope

* [ ] Diagram is readable
* [ ] No unnecessary line crossings
* [ ] Proper UML arrow types used
* [ ] Large systems are broken into multiple diagrams
* [ ] Holistic overview diagram exists (names + relations only)

## 9. QA Self-Interrogation Block (Mandatory)

Before approving, answer these explicitly:

### Encapsulation

* What prevents invalid state?
* Are we exposing too much internal structure?
* Does this class feel “tight” and focused?
* Is any method acting like a controller for other objects?

### Necessity

* What requirement does this class serve?
* Could two classes be merged?
* Could one class be abstracted?

### Relations

* Is this truly “is-a”?
* Is this “has-a” identity or temporary usage?
* Are we over-modeling?

## 10. Final QA Decision

* ☐ Approve
* ☐ Requires Revision (Minor Issues)
* ☐ Requires Redesign (Major Structural/Logical Problems)