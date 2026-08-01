# ADR-002: PostgreSQL Default Persistence

## Title

PostgreSQL as Default Persistence Store

## Status

Accepted

## Date

2026-07-29

## Context

Platform and Insurance services need a transactional system of record for aggregates, outbox rows, activation eligibility, Hub operation attempts, and Studio drafts. Multiple packs already assume relational semantics (ACID, foreign keys, migrations).

## Problem

What is the default primary datastore for Implementation Baseline v1.0, and when may alternatives be introduced?

## Decision

**PostgreSQL is the default persistence** for all transactional services. MongoDB (or any other primary store) is allowed only by a justified, service-specific ADR. Redis remains cache-only and non-authoritative.

## Decision Details

1. Each service owns its PostgreSQL schema/database; no cross-service DB access (ADR-P-006).
2. Schema migrations use Flyway or Liquibase (product choice tracked as URI-TECH-002; pick before first migrate PR).
3. Object/binary content may live in object storage; metadata and indexes remain in PostgreSQL where appropriate.
4. Analytical stores and search indexes are derived projections, not SoR.
5. MongoDB is deferred as default (DEF-PLT-003).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| MongoDB as default | Weaker fit for relational aggregates/outbox; deferred |
| Polyglot default without governance | Increases ops and consistency risk |
| Shared enterprise database | Violates service-owned data |

## Consequences

**Positive:** Uniform ops, Testcontainers patterns, outbox support, SQL skill reuse.  
**Negative:** Document-heavy workloads may need justified exceptions later.  
**Neutral:** Object store product remains open (URI-TECH-003).

## Affected Packs

- Foundation
- Enterprise Architecture Views
- Product Studio
- Metadata Runtime
- Integration Hub
- Insurance Domain

## Affected Contracts

- Persistence technology baseline
- Migration tooling assumption
- Testcontainers PostgreSQL fixtures

## Migration or Remediation Notes

Services that introduce a non-PostgreSQL primary store must publish an ADR with workload justification, consistency model, backup/DR plan, and Testcontainers strategy. Existing PostgreSQL schemas are not rewritten for preference.

## Validation Criteria

- [ ] New services default to PostgreSQL without exception tickets
- [ ] Redis used only as cache/ephemeral coordination
- [ ] Any MongoDB (or alternate SoR) PR references a superseding ADR
- [ ] Repository tests use production-like PostgreSQL via Testcontainers (ADR-013)

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-002
- `architecture-freeze/deferred-capabilities.md` DEF-PLT-003
- `architecture-freeze/implementation-assumptions.md` §3
- ADR-P-012 Technology Baseline
