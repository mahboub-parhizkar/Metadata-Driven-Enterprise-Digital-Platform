# ADR-P-003: Communication Spine

## Title

Communication Spine — REST, Kafka, Temporal

## Status

Accepted

## Date

2026-07-29

## Context

Distributed and modular components need a single communication doctrine. Misusing workflows as event buses or events as synchronous commands causes fragile systems.

## Problem

What are the canonical communication mechanisms?

## Decision

The communication spine is:

1. **REST + OpenAPI** for synchronous commands/queries (ADR-003)
2. **Kafka** for asynchronous business/integration **facts** (ADR-004)
3. **Temporal** for **coordination only** (ADR-005)

No other primary sync/async/orchestration backbone is baseline without ADR.

## Decision Details

1. Prefer transactional outbox for SoR-backed Kafka publication.
2. Temporal Activities use REST for I/O; not direct foreign DB writes.
3. RabbitMQ is deferred as primary (DEF-PLT-002).
4. Shared envelope/error/tenant contracts apply across the spine (ADR-024…026).
5. Hub and domain both use the spine; Hub does not replace domain commands.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Events for all interaction | Poor for request/response UX and command ACK |
| Orchestrator-only integration | Temporal not SoR; not a fact bus |
| Heterogeneous per-team choices | Prevents cross-pack contracts |

## Consequences

**Positive:** Predictable integration patterns.  
**Negative:** Teams must learn all three and their boundaries.  
**Neutral:** Schema registry product open.

## Affected Packs

- All packs

## Affected Contracts

- OpenAPI catalogues
- Event envelope + catalogue
- Workflow/task-queue ownership (ADR-023)

## Migration or Remediation Notes

Replace ad-hoc RPC or DB-linking with spine patterns. Align event names via catalogue work (URI-TERM-002 / URI-API-005).

## Validation Criteria

- [ ] Design reviews classify each interaction as REST, Kafka, or Temporal
- [ ] No new primary broker without ADR
- [ ] Activities do not publish “enterprise facts” instead of domain outbox where SoR changed

## References

- `architecture/01`, `architecture/03`
- ADR-003, ADR-004, ADR-005
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-003
