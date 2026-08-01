# ADR-005: Temporal Coordination Boundary

## Title

Temporal as Coordination Only — Not Business System of Record

## Status

Accepted

## Date

2026-07-29

## Context

Long-running processes (issuance orchestration, Hub outbound connector retries, multi-step integrations) need durable workflows. Packs risk treating Temporal workflow state as business truth or writing SoR tables from Activities.

## Problem

What is Temporal allowed to own, and what must remain outside Temporal?

## Decision

**Temporal coordinates** multi-step processes only. Business systems of record remain domain (and Hub operation/attempt SoR for integration mechanics). Activities perform I/O via **REST** (and Hub APIs); Activities **must not** write domain databases directly. Workflows must be deterministic.

## Decision Details

1. Temporal stores workflow history and timers — not Policy, Claim, Invoice, or Party truth.
2. Activities call OpenAPI-governed REST endpoints on owning services or Hub.
3. Domain business transitions happen inside owning services via commands.
4. Hub may use Temporal for **connector/outbound orchestration only** (HUB-D-007).
5. Domain and Hub Temporal ownership must be separated (queues/namespaces/ID prefixes) — see ADR-023 / URI-OWN-017.
6. Secrets must not appear in workflow histories (ADR-018).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Temporal as SoR | Violates permanently disallowed rule |
| Saga only via Kafka without Temporal | Harder timers/compensation for first vertical |
| Activities writing JDBC to domain DBs | Breaks service-owned data and auditability |

## Consequences

**Positive:** Clear recovery/retry semantics without corrupting SoR.  
**Negative:** More REST hops; requires careful idempotent Activities.  
**Neutral:** Multi-owner Temporal topology refined in ADR-023.

## Affected Packs

- Enterprise Architecture Views
- Integration Hub
- Insurance Domain
- Foundation

## Affected Contracts

- Activity HTTP contracts (OpenAPI)
- Workflow ID / task-queue ownership (ADR-023)
- Idempotency keys on Activity-invoked commands

## Migration or Remediation Notes

Any Activity with direct DB access to another service’s schema is a defect: replace with REST command to owner. Align Hub and domain queues per ADR-023 before shared Temporal cluster production use.

## Validation Criteria

- [ ] No Activity opens connections to foreign service databases
- [ ] Workflow code is deterministic (no random/clock side effects without Temporal APIs)
- [ ] Business assertions in tests read domain/Hub SoR, not only workflow status
- [ ] Domain vs Hub task queues are distinct in Compose baseline

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-005
- ADR-023 Temporal Multi-Owner
- `integration-hub/07`
- `architecture-freeze/deferred-capabilities.md` §7 (Temporal not SoR)
