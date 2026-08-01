# /review-architecture-compliance

## Purpose

Review a branch or change set for architecture compliance under the control pack.

## Input

Branch name, PR URL, or local change description.

## Code modification allowed

**NO** by default (report findings). Fixes only if human explicitly requests and scope remains authorized.

## Procedure

1. Execute `agent-skills/architecture-compliance-review/SKILL.md`.
2. Check against ADRs, shared contracts, ownership, authorized scope, prohibited dependencies, quality gates.
3. Read `docs/implementation-control/architecture-fitness-functions.md`.
4. Read `docs/implementation-control/pull-request-checklist.md`.
5. Flag any gated capability introduction as **blocker**.

## Required output

```text
## Architecture Compliance Review
Scope classification: ...
ADR citations: ...
Ownership findings: ...
Contract findings: ...
Dependency / fitness findings: ...
Quality gate status: ...
Blockers: ...
Non-blocking recommendations: ...
Verdict: PASS | PASS_WITH_FOLLOWUPS | FAIL
Code modification allowed: NO (unless human requested authorized fixes)
```
