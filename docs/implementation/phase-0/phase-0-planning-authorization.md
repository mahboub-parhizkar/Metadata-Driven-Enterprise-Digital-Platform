# Phase 0 Planning Authorization

## Architecture Baseline

* Enterprise Platform Architecture: v1.0
* Insurance Domain Architecture: v1.0
* Freeze Pack Revision: 1.4.0
* Binding Date: 2026-08-01
* Authorized Vertical: ADR-031

## Cursor Implementation Control Pack

**Decision:** Accepted for controlled implementation governance.

The Cursor Implementation Control Pack v1.0, including `AGENTS.md`, Cursor Rules, Commands, Agent Skills, quality gates, scope controls, and stop conditions, is accepted as the binding AI-assisted engineering control baseline.

## Phase 0 Planning Pack

**Decision:** Approved for Phase 0 repository scaffolding.

The Phase 0 Planning Pack is approved as the implementation plan for repository structure, module foundations, shared contracts, tenant context, persistence, migration, OpenAPI, Kafka/outbox, testing, observability, architecture fitness functions, local development environment, and CI quality gates.

Approval of this plan does not authorize ADR-031 business implementation before the Phase 0 Exit Gate is passed.

## Migration Tool

**Decision:** Flyway is approved as the database migration tool for the v1.0 implementation baseline.

Flyway shall be used with:

* PostgreSQL;
* module-owned migrations;
* deterministic migration ordering;
* Testcontainers validation;
* forward-fix production policy;
* no cross-module database ownership;
* no direct modification of another module’s schema.

The accepted Flyway decision is materialized as:

```text
architecture-freeze/adrs/ADR-034-flyway-migration-tool.md
```

Status: **Accepted** (closes URI-TECH-002).

## Authorized Next Activity

The following activity is now authorized:

```text
Phase 0 Repository Scaffolding
```

This authorization includes only the foundations explicitly approved by the Phase 0 Planning Pack.

## Not Yet Authorized

The following remain unauthorized:

* ADR-031 business implementation before the Phase 0 Exit Gate;
* production Policy;
* production Billing;
* production Payment;
* production Claims;
* real external provider connectors;
* production deployment;
* legacy migration.

## Approval

| Field | Value |
|---|---|
| Approved by | Mahboub Parhizkar |
| Role | Architecture Owner |
| Decision date | 2026-08-01 |
| Evidence | See below |

Evidence:

* `docs/implementation-control/control-pack-acceptance.md`
* `docs/implementation/phase-0/phase-0-readiness-report.md`
* `docs/implementation/phase-0/planning-pack-validation-report.md`
* `docs/implementation/adr-031/adr-031-readiness-report.md`
* This file: `docs/implementation/phase-0/phase-0-planning-authorization.md`
* `architecture-freeze/adrs/ADR-034-flyway-migration-tool.md`
