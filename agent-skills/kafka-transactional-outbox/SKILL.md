# Kafka Transactional Outbox

## 1. Skill name

Kafka Transactional Outbox

## 2. Purpose

Publish SoR-backed facts atomically via outbox; consume idempotently.

## 3. When to use

Any aggregate change that must emit Kafka facts.

## 4. Required inputs

- Aggregate owner
- Event name (from event-name-map)
- Envelope fields

## 5. Authoritative architecture references

- ADR-004, ADR-024
- `contracts/shared-event-envelope-v1.*`
- `event-name-map.md`

## 6. Preconditions

- Event ownership clear (domain vs Hub integration fact)

## 7. Step-by-step procedure

1. In same DB transaction: persist aggregate + outbox row.
2. Async publisher reads outbox → Kafka.
3. Envelope must validate against shared schema.
4. Consumers handle duplicates via business/idempotency keys.
5. Tests: atomicity, duplicate delivery, failure before publish.

## 8. Required outputs

Outbox design + consumer idempotency plan + tests.

## 9. Validation checklist

- [ ] Same-transaction outbox
- [ ] Envelope compliance
- [ ] Idempotent consumer tests

## 10. Prohibited actions

- Dual-write without outbox
- Hub publishing domain business events as domain owner
- Using Temporal as event bus

## 11. Stop and escalation conditions

Stop if event ownership unclear or envelope conflict.

## 12. Example invocation

Outbox: IntegrationAttemptCompleted (Hub) and Proposal vehicle-verification applied (domain) separately.
