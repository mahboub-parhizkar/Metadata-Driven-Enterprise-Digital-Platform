# Phase 0 Planning Pack

Freeze Pack Revision: **1.4.0** · Binding Date: **2026-08-01** · Authorized ADR: **ADR-031** (foundations only in Phase 0)

## Purpose

Plan and govern **implementation foundations** required before ADR-031 business vertical coding. This pack is **no-code planning**. It does not scaffold the repository and does not implement Motor Proposal/Quote end-to-end.

## Relationship

| Layer | Path |
|---|---|
| Constitution | `AGENTS.md` |
| Control Pack | `docs/implementation-control/` |
| Phase 0 plans | `docs/implementation/phase-0/` (this pack) |
| ADR-031 plans | `docs/implementation/adr-031/` |
| Frozen architecture | `architecture-freeze/`, six packs |

## How to use

1. Read `phase-0-charter.md` and `phase-0-scope.md`.
2. Confirm physical structure in `repository-target-structure.md` + `physical-module-map.md`.
3. Resolve blockers in `phase-0-readiness-report.md` (especially migration tool).
4. After human approval and Control Pack acceptance, execute scaffolding stories per `phase-0-backlog.md` on planned branches — **not** during this planning task.

## Documents

See sibling files in this directory. Entry/exit: `phase-0-exit-gate.md`. Validation: `planning-pack-validation-report.md`.
