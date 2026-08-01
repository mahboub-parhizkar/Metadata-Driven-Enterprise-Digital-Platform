# /review-persistence-ownership

## Purpose

Review schema, migration, and repository ownership for module isolation.

## Code modification allowed

**NO**.

## Procedure

1. Execute `agent-skills/postgresql-module-ownership/SKILL.md`.
2. Apply ADR-002, ADR-P-006, ADR-017, rule `09-data-and-persistence-boundaries.mdc`.
3. Confirm Hub does not migrate/write domain tables.
4. Confirm Redis not used as SoR.

## Required output

```text
## Persistence Ownership Review
Modules / schemas touched: ...
Cross-module access risks: ...
Tenant columns: ...
Migration ownership: ...
Redis usage: ...
Verdict: PASS | FAIL
Code modification allowed: NO
```
