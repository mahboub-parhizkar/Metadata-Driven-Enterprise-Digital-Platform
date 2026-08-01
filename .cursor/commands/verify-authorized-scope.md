# /verify-authorized-scope

## Purpose

Classify a proposed task against ADR-031 authorization before any implementation.

## Input

Proposed task description (required).

## Code modification allowed

**NO**.

## Procedure

1. Read `docs/implementation-control/authorized-scope-matrix.md`.
2. Read `docs/implementation-control/implementation-authorization.md`.
3. Read ADR-031 and ADR-019.
4. Execute skill `agent-skills/authorized-scope-validation/SKILL.md`.
5. If UNKNOWN or PROHIBITED/CONDITIONALLY_GATED without new ADR → stop per `stop-and-escalation-policy.md`.

## Required output

```text
## Authorization Result
Result: AUTHORIZED | REQUIRED_FOUNDATION | DESIGN_REFERENCE_ONLY | CONDITIONALLY_GATED | PROHIBITED | DEFERRED | UNKNOWN

Relevant ADR: ...
Authorized modules / contexts: ...
Prohibited modules / capabilities: ...
Required foundations (if any): ...
Stop conditions: ...
Code modification allowed: NO (verification only)
Next command if authorized: /plan-implementation-story
```
