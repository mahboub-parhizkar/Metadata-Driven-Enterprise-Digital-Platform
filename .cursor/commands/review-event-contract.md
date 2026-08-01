# /review-event-contract

## Purpose

Review Kafka/event contract changes against envelope, naming, and outbox rules.

## Code modification allowed

**NO**.

## Procedure

1. Read `architecture-freeze/contracts/shared-event-envelope-v1.md` (+ schema).
2. Read `architecture-freeze/event-name-map.md`.
3. Apply ADR-004 / ADR-024 and rule `08-api-event-and-contract-rules.mdc`.
4. Confirm Hub vs domain event ownership; Hub must not own domain business events.
5. Confirm outbox + consumer idempotency plan.

## Required output

```text
## Event Contract Review
Events touched: ...
Envelope compliance: ...
Name-map alignment: ...
Ownership (domain vs Hub integration facts): ...
Outbox / idempotency: ...
Verdict: PASS | FAIL
Code modification allowed: NO
```
