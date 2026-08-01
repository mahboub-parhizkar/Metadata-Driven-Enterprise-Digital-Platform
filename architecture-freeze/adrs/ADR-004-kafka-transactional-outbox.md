# ADR-004: Kafka and Transactional Outbox

## Title

Kafka as Primary Event Bus with Transactional Outbox

## Status

Accepted

## Date

2026-07-29

## Context

Domain and platform services must publish business facts reliably after aggregate state changes (e.g. PolicyIssued, IntegrationAttemptCompleted). Dual-write to DB and broker is a classic consistency failure mode. RabbitMQ as primary bus is deferred.

## Problem

How are asynchronous facts published and consumed reliably across packs?

## Decision

**Apache Kafka is the primary event bus.** Domain commands that change aggregates **prefer transactional outbox**: persist aggregate + outbox row in one DB transaction, then publish asynchronously to Kafka. Delivery is **at-least-once**; all consumers must be **idempotent**.

## Decision Details

1. Outbox is the preferred publisher pattern for SoR-backed facts.
2. Event payloads conform to the shared event envelope (ADR-024) once materialized.
3. Consumers handle duplicates via business keys / idempotency stores.
4. Temporal is not used as an event bus substitute (ADR-005).
5. RabbitMQ is not primary (DEF-PLT-002); introduction requires ADR.
6. Hub may emit integration evidence/operation events; domains apply business state via their own commands/handlers — Hub does not write domain tables (ADR-017).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Direct dual-write DB + Kafka | Lost events / inconsistency under failure |
| RabbitMQ primary | Deferred; Kafka already baseline |
| Temporal signals as enterprise events | Misuses coordination for fact distribution |
| Exactly-once platform-wide | Not achievable end-to-end; prefer idempotent at-least-once |

## Consequences

**Positive:** Reliable publication aligned with aggregates; uniform consumer discipline.  
**Negative:** Consumers must implement idempotency; ops must run Kafka.  
**Neutral:** Schema registry product remains open (URI-TECH-007).

## Affected Packs

- Foundation
- Enterprise Architecture Views
- Integration Hub
- Insurance Domain
- Metadata Runtime (activation/publication facts)
- Product Studio (publication coordination facts where applicable)

## Affected Contracts

- Shared event envelope v1 (ADR-024)
- Outbox table conventions per service
- Topic naming and ownership catalogue

## Migration or Remediation Notes

Services currently dual-writing must remediate to outbox before production insurance traffic. Existing topics keep names until event catalogue ADR freezes renames (URI-TERM-002).

## Validation Criteria

- [ ] Aggregate-changing commands write outbox in same transaction
- [ ] Consumer tests prove duplicate-safe handling
- [ ] No domain relies on Temporal history as the event catalogue
- [ ] Fitness function detects direct Kafka publish without outbox for SoR commands (where instrumented)

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-004
- ADR-P-003 Communication Spine
- ADR-028 Policy→Billing trigger
- `architecture-freeze/implementation-assumptions.md` §4
