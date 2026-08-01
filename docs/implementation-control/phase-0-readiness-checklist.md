# Phase-0 Readiness Checklist

Phase-0 = controlled engineering readiness **before** ADR-031 business implementation. Phase 0 repository scaffolding is authorized by `phase-0-planning-authorization.md`.

## Control pack readiness

- [x] `AGENTS.md` present
- [x] `.cursor/rules/` 00–15 present
- [x] `.cursor/commands/` present
- [x] `agent-skills/` present
- [x] `docs/implementation-control/` present
- [x] Dry-run recorded (`dry-run-scenarios.md`)
- [x] Validation report recorded (`control-pack-validation-report.md`)
- [x] Freeze alignment note (`freeze-version-alignment.md`)
- [x] Human acceptance recorded in `control-pack-acceptance.md` (2026-08-01)

## Phase 0 / ADR-031 planning packs

- [x] `docs/implementation/phase-0/` Planning Pack present
- [x] `docs/implementation/adr-031/` Planning Pack present
- [x] Human approval of Phase 0 plan (`phase-0-planning-authorization.md`)
- [x] Migration-tool decision approved — **ADR-034 Flyway** (URI-TECH-002 closed)

## Human gates before Phase-0 scaffolding

- [x] Architecture baseline Freeze Pack **1.4.0** binding confirmed in authorization
- [x] Control Pack human acceptance completed
- [x] ADR-031 boundary: business implementation still gated until Phase 0 Exit Gate
- [x] Phase 0 Planning Pack approved for scaffolding
- [x] Branch/worktree strategy defined in Phase 0 pack
- [x] URI-TECH-002 closed via ADR-034 (Flyway)
- [ ] BEFORE-PROD items affecting first scaffolding story reviewed as needed (`unresolved-items-register.md`)
- [x] No authorization for real connectors or production Policy/Billing/Payment/Claims

## Explicit non-goals (still)

- Not starting ADR-031 business vertical before Phase 0 Exit Gate
- Not adding real providers
- Not implementing production Policy/Billing/Payment/Claims

**Status:** `READY TO BEGIN PHASE-0 SCAFFOLDING` — execute only foundations in the Phase 0 Planning Pack. See `phase-0-planning-authorization.md` and `phase-0-readiness-report.md`.
