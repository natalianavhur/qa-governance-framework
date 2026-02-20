# QA Guide – Component Relationships

## 1. Dependency

Symbol:
Dashed arrow

Meaning:
Component uses service of another component.

QA Checks:

- [ ] Dependency direction respects layering
- [ ] No circular dependency
- [ ] No hidden dependency not shown in diagram

Red Flag:
If A depends on B and B depends on A → reject.

## 2. Provided Interface

Symbol:
Lollipop

Meaning:
Component exposes service.

QA Checks:

- [ ] Interface is cohesive
- [ ] Matches real API/service
- [ ] Does not expose internal models unnecessarily

## 3. Required Interface

Symbol:
Socket

Meaning:
Component depends on external service.

QA Checks:

- [ ] Required interface bound to provided interface
- [ ] No unbound sockets
- [ ] No incorrect direction

## 4. Assembly Connector

Symbol:
Line connecting required → provided

Meaning:
Service contract binding.

QA Checks:

- [ ] Required connects only to provided
- [ ] No direct component-to-component wiring
- [ ] No multiple providers for one required (unless explicitly modeled)

## Chief QA Rule

Components interact ONLY through interfaces.

If a component bypasses its declared interface, reject.