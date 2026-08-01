# Database and Migration Plan

## PostgreSQL baseline

ADR-002: PostgreSQL default SoR. Redis non-authoritative.

## Ownership approach

**Schema-per-module within service database** (or dedicated DB per deployable):

| Deployable | Schemas / ownership |
|---|---|
| product-studio-service | `studio` |
| metadata-runtime-service | `mrt` |
| integration-hub-service | `hub` |
| insurance-core | `proposal` (Proposal/Quote module); future contexts get own schemas later |

No cross-module JDBC. Hub never migrates domain schemas (ADR-017).

## Migration ownership

Migrations live **inside the owning module/service** repository path, e.g. `backend/product-studio-service/src/main/resources/db/migration/`.

## Naming / ordering

- Versioned sequential migrations per module (`V1__…`, `V2__…` if Flyway; equivalent Liquibase changesets)
- Never renumber applied migrations
- Forward-fix preferred; rollback scripts only where explicitly justified (see tool proposal)

## Local / CI

- Local: Compose Postgres + migrate on startup or explicit task
- CI: Testcontainers apply migrations (ADR-013)

## Tenant-aware constraints

Tenant-scoped tables include `tenant_id` (or equivalent) NOT NULL; unique constraints are tenant-scoped where required (ADR-009/026).

## Outbox tables

Each service that publishes SoR facts owns `outbox` (or equivalent) in **its** schema (ADR-004).

## Initial sequencing

1. Tool approved
2. Empty baseline migration per service
3. Outbox table migration where publisher exists
4. ADR-031 domain/Hub tables in later stories — not Phase 0 business vertical DDL beyond foundations

## URI-TECH-002 / ADR-034

**Closed.** Flyway is Accepted (`architecture-freeze/adrs/ADR-034-flyway-migration-tool.md`). Phase 0 migration scaffolding is unblocked under Phase 0 Planning Authorization.
