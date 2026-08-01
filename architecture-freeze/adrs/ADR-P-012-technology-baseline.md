# ADR-P-012: Technology Baseline

## Title

Technology Baseline for Implementation Baseline v1.0

## Status

Accepted

## Date

2026-07-29

## Context

Implementation teams need a default stack. Some product choices remain open (Flyway vs Liquibase, IdP, object store, search, schema registry) but core languages and systems are frozen directionally.

## Problem

What technologies are baseline defaults?

## Decision

Baseline stack:

| Concern | Technology |
|---|---|
| Backend | Java 21 + Spring Boot |
| Frontend | React, TypeScript, Mantine |
| Transactional DB | PostgreSQL (ADR-002) |
| Cache | Redis (non-authoritative) |
| Events | Apache Kafka + transactional outbox (ADR-004) |
| Workflows | Temporal (ADR-005) |
| Sync APIs | REST + OpenAPI (ADR-003) |
| Observability | OpenTelemetry |
| Resilience | Resilience4j |
| Tests | Testcontainers (ADR-013) |
| Packaging / deploy | Docker images; Docker Compose (ADR-P-011) |

Optional later (MongoDB, RabbitMQ, Kubernetes) only by ADR. Status may be refined as open URI-TECH items close.

## Decision Details

1. Hub API base `/api/integration-hub/v1`.
2. Migrations: Flyway or Liquibase before first migrate PR (URI-TECH-002).
3. Object store, IdP, search, schema registry, KMS/SIEM: product ADRs later; principles already bind.
4. Frontend stack applies to Studio shell and operational UIs unless a specific ADR says otherwise.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Polyglot defaults without governance | Delivery fragmentation |
| MongoDB default | ADR-002 / DEF-PLT-003 |
| Node backend default | Not aligned to pack assumptions |

## Consequences

**Positive:** Shared hiring/skills and templates.  
**Negative:** Exceptions need ADRs.  
**Neutral:** “Accepted — refine” until remaining product URIs close.

## Affected Packs

- All packs

## Affected Contracts

- Engineering templates
- CI language/runtime versions

## Migration or Remediation Notes

Introducing alternate primary stacks requires ADR and Council review. Do not silently add RabbitMQ as parallel primary bus.

## Validation Criteria

- [ ] New services use Java 21/Spring Boot unless excepted by ADR
- [ ] UIs use React/TS/Mantine baseline
- [ ] Compose includes Kafka, PostgreSQL, Temporal, Redis as needed

## References

- `architecture/01`
- `architecture-freeze/implementation-assumptions.md` §3
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-012
