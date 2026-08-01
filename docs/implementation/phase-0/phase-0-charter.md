# Phase 0 Charter

## Purpose

Establish governed engineering foundations so ADR-031 can be implemented without violating freeze boundaries.

## Authorization

- Architecture baseline: Enterprise Platform Architecture v1.0 / Insurance Domain Architecture v1.0
- Freeze Pack Revision: **1.4.0** (Accepted with Controlled Revision Expectation)
- Binding Date: 2026-08-01
- Implementation authorization: ADR-031 **required foundations only** for Phase 0 execution after human approval
- Control Pack: Cursor Implementation Control Pack v1.0 (`docs/implementation-control/`)

## Relationship to ADR-031

Phase 0 creates the **platform spine and module skeletons** needed by ADR-031. It must **not** silently deliver the full Motor Proposal → VerifyVehicle business vertical. That work is planned in `docs/implementation/adr-031/` and starts only after **Phase 0 Exit Gate**.

## Planning assumptions

1. Java 21 + Spring Boot backend; React/TS/Mantine frontend (ADR-P-012).
2. Insurance Core starts as modular monolith (ADR-001); Studio, Runtime, Hub are separate deployables.
3. PostgreSQL authoritative; Redis non-authoritative; Kafka + outbox; Compose baseline (ADR-P-011).
4. Migration tool (Flyway vs Liquibase) is **URI-TECH-002** — proposal only until human approval (`ADR-PROPOSAL-migration-tool.md`).
5. Simulators before real connectors (ADR-019).
6. Architecture packs under `foundation/`…`insurance-domain/` and `architecture-freeze/` remain documentation SoT; application code lives under planned `backend/`, `frontend/`, `contracts/`, `deploy/` trees.

## Participating workstreams

Repository foundation · Shared contracts · Tenant/security · Persistence/migrations · Kafka/outbox · OpenAPI · Testing · Observability · Fitness functions · Local Compose plan · CI quality-gate plan · Agent/branch orchestration

## Non-goals

- Production Policy/Billing/Payment/Claims
- Real provider connectors
- Full ADR-031 journey implementation in Phase 0
- Kubernetes, RabbitMQ primary, MongoDB default
- Closing BEFORE-PROD product choices (IdP, KMS) unless already approved
- Modifying frozen ADRs/contracts

## Governance

- Precedence: ADRs → contracts → freeze reports → packs → Control Pack → this planning pack
- Agents follow `AGENTS.md` and `.cursor/rules/`
- Architecture changes via ADR proposal only (ADR-014)
- Human merge authority required for scaffolding PRs

## Phase-entry criteria

- Control Pack prepared for human acceptance
- Freeze Pack 1.4.0 understood
- This Planning Pack reviewed
- Migration-tool recommendation reviewed (approval required before migrate PR)
- No requirement to implement gated capabilities

## Phase-exit criteria

See `phase-0-exit-gate.md` (measurable). Documented here as charter intent: structure, contracts, tenant, persistence ownership, outbox, OpenAPI/Swagger, Testcontainers, fitness, observability, Compose, CI gates — all operational for foundations — **without** gated capabilities.
