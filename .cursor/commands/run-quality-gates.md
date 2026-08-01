# /run-quality-gates

## Purpose

Identify and (when tooling exists) run the applicable quality gates for the current gate level.

## Code modification allowed

**NO** unless fixing test/config within authorized scope after human request.

## Procedure

1. Read `docs/implementation-control/quality-gates.md`.
2. Read `docs/implementation-control/architecture-fitness-functions.md`.
3. Execute `agent-skills/testcontainers-quality/SKILL.md` for persistence/test evidence expectations.
4. Determine gate level: Plan | Branch | Pull Request | Main | Release Candidate | Architecture Exception.
5. If CI/scripts do not yet exist, produce a **manual evidence checklist** — do not invent CI workflows in this command unless separately authorized.

## Required output

```text
## Quality Gates
Gate level: ...
Checks required: ...
Executed: ... (or "tooling not yet present — checklist only")
Failures: ...
Fitness functions relevant: ...
Code modification allowed: NO
```
