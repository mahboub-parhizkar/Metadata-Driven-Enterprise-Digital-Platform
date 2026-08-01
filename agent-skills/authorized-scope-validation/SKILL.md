# Authorized Scope Validation

## 1. Skill name

Authorized Scope Validation

## 2. Purpose

Classify work as AUTHORIZED, REQUIRED_FOUNDATION, CONDITIONALLY_GATED, PROHIBITED, or UNKNOWN.

## 3. When to use

Before any plan that may lead to code; on every new story.

## 4. Required inputs

- Proposed task
- Optional claimed ADR

## 5. Authoritative architecture references

- `docs/implementation-control/authorized-scope-matrix.md`
- `docs/implementation-control/implementation-authorization.md`
- ADR-031, ADR-019
- `architecture-freeze/deferred-capabilities.md`

## 6. Preconditions

- Task text available

## 7. Step-by-step procedure

1. Extract capabilities and modules implied by the task.
2. Look up each in the authorized-scope matrix.
3. Assign one status per capability.
4. If any capability is UNKNOWN → overall UNKNOWN.
5. If any is PROHIBITED or CONDITIONALLY_GATED without new ADR → fail closed.
6. REQUIRED_FOUNDATION allowed only when justified by ADR-031 path need.
7. Emit authorization result block.

## 8. Required outputs

Authorization result with ADR, modules, foundations, stop conditions.

## 9. Validation checklist

- [ ] Every capability classified
- [ ] UNKNOWN treated as stop
- [ ] Real connectors classified PROHIBITED under ADR-031
- [ ] Production Policy/Billing/Payment/Claims not AUTHORIZED

## 10. Prohibited actions

- Reclassifying gated work as foundation
- Using control docs to override ADRs

## 11. Stop and escalation conditions

UNKNOWN must stop implementation. Escalate with STOP block.

## 12. Example invocation

Classify: 'Add Stripe payment capture to quote acceptance'.
