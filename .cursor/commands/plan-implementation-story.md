# /plan-implementation-story

## Purpose

Produce an implementation plan for an authorized story. **Do not write application code.**

## Preconditions

- `/verify-authorized-scope` result is AUTHORIZED or REQUIRED_FOUNDATION.
- Human may supply story text; otherwise ask for it.

## Code modification allowed

**NO** — plan only.

## Procedure

1. Confirm authorization via scope matrix.
2. Execute `agent-skills/vertical-slice-planning/SKILL.md`.
3. Execute `agent-skills/architecture-traceability/SKILL.md`.
4. Use templates:
   - `docs/implementation-control/implementation-story-template.md`
   - `docs/implementation-control/architecture-traceability-template.md`
5. Consult `docs/implementation-control/adr-031-delivery-boundary.md` and `module-dependency-matrix.md`.
6. Identify contracts, persistence, tenant/security, tests, branch, merge order.
7. List stop conditions.

## Required output sections

```text
Story
Authorization
Affected bounded contexts
Architecture references
APIs
Events
Persistence
Tenant/security
Observability
Tests
Branch
Dependencies
Risks
Stop conditions
Code modification allowed: NO
```
