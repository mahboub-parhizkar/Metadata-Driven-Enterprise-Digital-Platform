# Testing Foundation Plan

## Conventions

| Level | Phase 0 |
|---|---|
| Unit | JUnit 5; AssertJ |
| Component | Spring slice / module tests |
| Architecture | ArchUnit fitness |
| Contract | OpenAPI + JSON Schema |
| Persistence | Testcontainers PostgreSQL |
| Event | Envelope schema validation |
| Tenant negatives | Required for tenant lib |
| Idempotency / outbox | Sample in outbox epic |
| Workflow replay | Only if Temporal enabled |
| Simulator | ADR-031 — not P0 |

## Evidence / ownership

Testing Foundation Agent owns harness; Quality reviewer owns gate evidence; CI epic wires execution.

## No test code in this planning task.
