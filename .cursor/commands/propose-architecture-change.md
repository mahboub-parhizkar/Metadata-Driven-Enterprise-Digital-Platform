# /propose-architecture-change

## Purpose

Create an **ADR proposal only** for an incompatible or ownership-changing architecture need.

## Code modification allowed

**NO** — never implement the proposed architecture change in this command.

## Procedure

1. Execute `agent-skills/architecture-change-control/SKILL.md`.
2. Read ADR-014 and `architecture-freeze/controlled-revision-policy.md`.
3. Draft ADR proposal markdown (suggested path under a proposals area or as chat/PR doc — **do not** silently edit accepted ADRs).
4. Stop after proposal. Do not modify frozen contracts or packs.

## Required output

```text
## Architecture Change Proposal
Proposed ADR title: ...
Problem: ...
Why current baseline blocks work: ...
Decision options: ...
Recommended decision: ...
Impacted packs / contracts: ...
Compatibility: incompatible | controlled-revision candidate
Implementation authorization impact: ...
Code modification allowed: NO
STOP: awaiting Architecture Council / human review
```
