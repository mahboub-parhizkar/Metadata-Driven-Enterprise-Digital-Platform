# /architecture-context

## Purpose

Load the binding architecture and implementation-control context for the current task.

## Code modification allowed

**NO** — context only.

## Procedure

1. Read `AGENTS.md`.
2. Read `docs/implementation-control/implementation-authorization.md`.
3. Read `architecture-freeze/architecture-freeze-summary.md`.
4. Read `architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md`.
5. Read `docs/implementation-control/source-of-truth-index.md`.
6. Skim `architecture-freeze/unresolved-items-register.md` for BEFORE-PROD items relevant to the user’s task.
7. Apply skill `agent-skills/architecture-traceability/SKILL.md` if a specific capability is named.

## Required output

```text
## Architecture Context
Baseline: Enterprise Platform Architecture v1.0 / Insurance Domain Architecture v1.0
Freeze Date: 2026-08-01
Freeze Pack Revision: 1.4.0
Status: Accepted with Controlled Revision Expectation

Authorized ADR: ADR-031 (architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md)

Source-of-truth documents:
- (list paths actually used)

Prohibited / gated scope (summary):
- ...

BEFORE-PROD / open items relevant to this task:
- (from unresolved-items-register, or "none identified")

Code modification allowed: NO
```
