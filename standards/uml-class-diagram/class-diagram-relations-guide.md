# QA Guide – Class Relationships

Reference:
Software Design Second Edition – Unit 3 ()

## 1. Inheritance (Is-A)

Symbol:
Solid line + hollow triangle pointing to parent.

QA Checks:

- [ ] Child truly "is a" type of parent
- [ ] Substitution principle holds
- [ ] No misuse for code reuse only

Red Flag:
If relationship reads "has a", inheritance is wrong.


## 2. Composition

Symbol:
Solid diamond at owner side.

Meaning:
Owner creates and destroys the object.

QA Checks:

- [ ] Member stored as attribute
- [ ] Lifecycle tied to owner
- [ ] Not shared externally

## 3. Aggregation

Symbol:
Hollow diamond at owner side.

Meaning:
Owner references object but does not control lifecycle.

QA Checks:

- [ ] Object can exist independently
- [ ] Shared across classes
- [ ] Not created/destroyed by owner

## 4. Association

Symbol:
Solid line with arrow.

Meaning:
Used in parameters or local variables.

QA Checks:

- [ ] Not stored as attribute
- [ ] Represents method-level usage

## 5. Dependency

Symbol:
Dashed arrow.

Meaning:
Temporary usage (static calls, global access, etc.)

QA Checks:

- [ ] Not stored as attribute
- [ ] No stronger relationship justified

## Chief QA Rule

If the relationship is stored as a field → Composition or Aggregation.

If it appears only in parameters → Association.

If it is a static/helper use → Dependency.

If the arrow type is wrong, reject.
