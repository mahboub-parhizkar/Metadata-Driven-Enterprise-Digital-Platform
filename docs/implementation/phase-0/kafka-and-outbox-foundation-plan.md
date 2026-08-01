# Kafka and Transactional Outbox Foundation Plan

## Rules

- Kafka primary bus (ADR-004); RabbitMQ not primary
- Aggregate TX + outbox row; async publish
- Envelope v1 on material facts (ADR-024)
- Consumers idempotent; at-least-once
- Hub emits **integration** facts; domains emit **domain** facts — Hub does not own Proposal events

## Ownership

| Concern | Owner |
|---|---|
| Outbox table | Owning service schema |
| Publisher | Owning service |
| Topic naming | `{domain|hub|mrt|studio}.{entity}.{event}` (finalize in catalogue alignment) |
| Partition key | Aggregate id + tenant where applicable |

## Retries / DLQ

Consumer retry with backoff; DLQ topic per consumer group for poison messages; no silent drop.

## Local / Testcontainers

Kafka Testcontainers or Compose Kafka for ITs; outbox atomicity unit/IT without requiring full cluster where possible.

## First ADR-031 events (design later)

See adr-031 event plan — e.g. Hub attempt completed; Proposal verification applied. Phase 0 only proves outbox mechanism.

## Prohibited

Cross-context event ownership; using Kafka as sync request/response; Temporal as event bus.
