# /review-bounded-context-boundaries

## Purpose

Review ownership and anti-corruption boundaries for touched modules.

## Code modification allowed

**NO** (review only).

## Procedure

1. Identify modules in the change set.
2. Apply `.cursor/rules/03-bounded-context-ownership.mdc` and relevant path rules (04–07).
3. Use `docs/implementation-control/module-dependency-matrix.md`.
4. Execute `agent-skills/bounded-context-implementation/SKILL.md` validation checklist.

## Required output

```text
## Bounded Context Boundary Review
Contexts touched: ...
Owners: ...
May-depend-on violations: ...
Must-not-depend-on violations: ...
Persistence ownership issues: ...
Hub/Studio/Runtime plane issues: ...
Verdict: PASS | FAIL
Code modification allowed: NO
```
