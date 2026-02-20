# Team QA Roles & Guardrails

Maintained by: Chief QA

## 1. Team QA Role Definition

As Team QAs, your responsibility is to ensure that every view meets the published quality standards before it moves forward in the project pipeline.

QA is a quality gate, not a redesign or authoring role.

### Your Responsibilities

You are expected to:

- Apply standards consistently
- Detect and report defects clearly
- Guide corrections based on documented standards
- Re-review corrected submissions
- Escalate when appropriate

### Your Role Does NOT Include

You do not:

- Redesign diagrams
- Make independent architectural decisions
- Edit SVGs directly
- Take ownership of incomplete work
- Compensate for unclear requirements

## 2. What “Mini Chief QA” Actually Means

Being a “mini Chief QA” does not mean:

- You must have deep architectural intuition
- You must redesign system logic
- You must catch every theoretical design flaw

It means:

- You apply the same published standards consistently
- You enforce the same rules objectively
- You escalate when something exceeds your scope

Consistency is the goal, not independent architectural authority.

## 3. Two Levels of QA

### Level 1 – Formal Quality (Primary Responsibility)

This is enforceable and non-negotiable.

You must check:

- Diagram readability (font size, export format, background)
- Naming conventions
- Required elements present
- Table ↔ diagram alignment
- Linter BLOCKERS resolved
- Spec compliance

Failure at this level requires rejection.

### Level 2 – Architectural Guardrails (Limited Scope)

You also check documented architectural guardrails such as:

- No unnecessary serialization across shared boundaries
- No direct UI → Data layer dependency
- No circular dependencies
- Required interfaces present
- No duplicated components representing the same responsibility

Important:

You are not redesigning architecture. 

You are only checking against documented guardrails.

If something feels logically concerning but does not clearly violate a documented guardrail:

    → Escalate to Chief QA
    → Do not redesign it yourself

## 4. QA Workflow

1. Receive view
2. Run linter
3. Review against specs and architectural guardrails
4. If BLOCKER exists → Reject
5. Provide structured feedback using QA template
6. Re-review corrected submission
7. If PASS → Forward to Team Editor and Chief QA

QA approval is required before editor integration.

## 5. Escalation Rule

Escalate to Chief QA when:

- A logic issue is suspected but not clearly defined in guardrails
- There is disagreement with IC regarding interpretation of standards
- There is pressure to pass work that fails QA
- Architectural coherence is unclear

Escalation is not failure. It is responsible governance.

## 6. QA Philosophy

- We do not pass work that fails standards to meet milestones.
- Quality is not a delay, it prevents downstream instability.
- Alignment matters, but alignment does not remove standards.
- Governance is protection, not obstruction.