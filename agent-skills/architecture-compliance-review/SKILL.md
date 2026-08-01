# Architecture Compliance Review

## 1. Skill name

Architecture Compliance Review

## 2. Purpose

Defect-first review of a change set against ADRs, contracts, ownership, and scope.

## 3. When to use

PR review; `/review-architecture-compliance`.

## 4. Required inputs

- Diff / PR / branch

## 5. Authoritative architecture references

- Control pack rules 00–15
- Fitness functions doc
- Authorized scope matrix

## 6. Preconditions

- Change set identifiable

## 7. Step-by-step procedure

1. Classify scope of every capability in the diff.
2. Check ADR citations.
3. Check ownership and dependencies.
4. Check contracts (OpenAPI, envelope, error, tenant).
5. Check secrets and tenant isolation.
6. Check quality evidence.
7. Emit PASS / PASS_WITH_FOLLOWUPS / FAIL.

## 8. Required outputs

Structured compliance report with blockers.

## 9. Validation checklist

- [ ] Gated capabilities flagged as blockers
- [ ] Architecture file edits flagged
- [ ] Real connector introduction blocked under ADR-031

## 10. Prohibited actions

- Approving silent architecture edits
- Waiving fitness failures without Architecture Exception Gate

## 11. Stop and escalation conditions

FAIL and stop merge recommendation if PROHIBITED capability present.

## 12. Example invocation

Review branch `feat/adr-031-verify-vehicle-simulator`.
