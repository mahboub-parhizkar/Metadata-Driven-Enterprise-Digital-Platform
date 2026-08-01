# ADR-034: Flyway Migration Tool

## Title

Flyway as Default Schema Migration Tool

## Status

Accepted

## Date

2026-08-01

## Context

URI-TECH-002 left Flyway versus Liquibase open until the first migrate PR. Phase 0 scaffolding and module-owned PostgreSQL schemas require a single binding choice. Human Phase 0 Planning Authorization (2026-08-01) approved Flyway for the v1.0 implementation baseline.

## Problem

Which schema migration tool is mandatory for Implementation Baseline v1.0 services?

## Decision

**Flyway** is the default and required schema migration tool for platform and domain services under Architecture v1.0.

Mandatory usage constraints:

1. PostgreSQL as the target transactional store (ADR-002).
2. Module-owned migrations only — each deployable/module owns its migration path and schema.
3. Deterministic version ordering (`V1__…`, `V2__…`, …).
4. Testcontainers validation of migrations (ADR-013).
5. Forward-fix production policy (expand/contract); do not rely on Flyway undo as the production rollback strategy.
6. No cross-module database ownership.
7. No direct modification of another module’s schema.

## Decision Details

1. Parent BOM manages the Flyway version for Java/Spring Boot modules.
2. Migration resources live under each owning module (planned: `backend/**/src/main/resources/db/migration/`).
3. Introducing Liquibase (or any alternate migration tool) as a parallel or replacement default requires a superseding ADR.
4. Hibernate `ddl-auto` (or equivalent) must not replace Flyway for authoritative schema evolution.
5. This ADR closes **URI-TECH-002**.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Liquibase | Capable, but higher ceremony; not selected by Phase 0 authorization |
| Defer tool choice | Blocks Phase 0 persistence scaffolding |
| Hibernate DDL as SoR migrations | Non-auditable for enterprise baseline |

## Consequences

**Positive:** Unblocks Phase 0 persistence; uniform SQL-first migrations; clear Testcontainers path.  
**Negative:** Less built-in rollback tooling than Liquibase — mitigated by forward-fix discipline.  
**Neutral:** ADR-P-012 technology baseline refine item for migrations is now decided.

## Affected Packs

- All implementable backend modules
- Phase 0 Planning Pack
- ADR-002 / ADR-P-012 (migration product choice)

## Affected Contracts

- Migration path conventions per module
- CI / Testcontainers migrate-on-test patterns

## Migration or Remediation Notes

Prior proposal: `docs/implementation/phase-0/ADR-PROPOSAL-migration-tool.md` (superseded by this Accepted ADR).  
First migration files may be authored only under Phase 0 scaffolding authorization and module ownership rules.

## Validation Criteria

- [ ] Services use Flyway only for schema migrations
- [ ] Migrations are module-owned and ordered deterministically
- [ ] Testcontainers apply migrations in CI/local tests
- [ ] No cross-module schema edits
- [ ] URI-TECH-002 marked closed in unresolved-items register

## References

- URI-TECH-002
- ADR-002, ADR-P-012, ADR-013
- `docs/implementation/phase-0/phase-0-planning-authorization.md`
- `docs/implementation/phase-0/database-and-migration-plan.md`
