# /prepare-pull-request

## Purpose

Prepare a PR description and evidence package for an authorized ADR-031 change.

## Code modification allowed

**NO** to application logic. May draft PR text only unless human asks to open the PR.

## Procedure

1. Read `docs/implementation-control/pull-request-checklist.md`.
2. Execute `agent-skills/pull-request-review/SKILL.md`.
3. Confirm Definition of Done: `docs/implementation-control/definition-of-done.md`.
4. Confirm no architecture-freeze normative edits and no gated capabilities.
5. Include architecture traceability evidence.
6. Recommend `/review-architecture-compliance` before merge.

## Required output

```text
## Pull Request Package
Title suggestion: ...
Authorizing ADR: ADR-031 (and others if any)
Summary: ...
Traceability: Task → ADR → module → contracts → tests
Test evidence: ...
Fitness functions: ...
Risks / follow-ups: ...
Checklist status: ...
Code modification allowed: NO (draft only)
```
