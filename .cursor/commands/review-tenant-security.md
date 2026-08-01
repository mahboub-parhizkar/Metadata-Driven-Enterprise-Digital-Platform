# /review-tenant-security

## Purpose

Review tenant isolation and secrets hygiene for a change set.

## Code modification allowed

**NO**.

## Procedure

1. Execute `agent-skills/tenant-isolation/SKILL.md`.
2. Apply ADR-009, ADR-026, ADR-018, rule `10-security-and-tenant-isolation.mdc`.
3. Check REST, DB, Kafka, Redis, Temporal, evidence, support-access paths.
4. Reject any production credentials or raw secrets.

## Required output

```text
## Tenant / Security Review
Tenant context handling: ...
Negative test coverage: ...
Secrets handling: ...
Logging / event data risks: ...
Verdict: PASS | FAIL
Code modification allowed: NO
```
