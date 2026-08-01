# Temporal Foundation Plan

## Decision for Phase 0

**Temporal is not required to complete Phase 0 Exit Gate.**  
Prepare Compose optional profile and documentation only. Enable runtime Temporal when a justified ADR-031 (or foundation) story needs durable coordination.

## Approved use cases (later)

- Hub outbound connector retry/orchestration (HUB-D-007) when timers/compensation exceed simple retries
- Long-running multi-step processes that cannot be expressed safely with sync REST + outbox alone

## Prohibited use cases

- Temporal as business SoR
- Activities with foreign JDBC
- Substituting Temporal for Kafka facts
- Mixing domain and Hub task queues (ADR-023)

## Boundaries when enabled

| Concern | Rule |
|---|---|
| Domain workflows | Domain task queue / namespace |
| Hub workflows | Hub task queue / namespace |
| Workflow IDs | Prefixed by owner + business key |
| Activities | Call owning REST/Hub APIs only |
| Secrets | Never in histories (ADR-018) |
| Tests | Replay tests mandatory |

## Decision gate

Enable Temporal in a story only with explicit justification in the story plan; otherwise keep optional.
