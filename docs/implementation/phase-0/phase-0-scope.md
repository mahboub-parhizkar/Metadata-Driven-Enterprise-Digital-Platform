# Phase 0 Scope

## Classification legend

`IN_SCOPE` · `REQUIRED_FOUNDATION` · `PLANNING_ONLY` · `CONDITIONALLY_GATED` · `OUT_OF_SCOPE` · `DEFERRED`

| Work item | Class | Notes |
|---|---|---|
| Repository physical structure plan | IN_SCOPE / PLANNING_ONLY (this task) | Execute after human approval |
| Build/module strategy (Maven multi-module) | REQUIRED_FOUNDATION | ADR-P-012, ADR-001 |
| Dependency direction + fitness | REQUIRED_FOUNDATION | |
| Shared Error/Envelope/Tenant/Manifest consumption | REQUIRED_FOUNDATION | Frozen contracts |
| PostgreSQL ownership + migration strategy | REQUIRED_FOUNDATION | Tool decision blocked on approval |
| Outbox + Kafka conventions | REQUIRED_FOUNDATION | ADR-004 |
| OpenAPI + Swagger foundation | REQUIRED_FOUNDATION | ADR-003 |
| Testcontainers foundation | REQUIRED_FOUNDATION | ADR-013 |
| OpenTelemetry foundation | REQUIRED_FOUNDATION | ADR-P-012 |
| Architecture fitness functions | REQUIRED_FOUNDATION | |
| Local Docker Compose **plan** | REQUIRED_FOUNDATION | ADR-P-011; no compose file this task |
| CI quality-gate **plan** | REQUIRED_FOUNDATION | No workflows this task |
| Cursor Rule physical globs | IN_SCOPE | Updated to planned paths |
| Branch/worktree model | IN_SCOPE | |
| Module **skeletons** (empty apps) | REQUIRED_FOUNDATION | After approval — not this task |
| Temporal **prepare-only** (optional deps/docs) | PLANNING_ONLY | Not required in Phase 0 runtime path |
| Full Motor Proposal business APIs | OUT_OF_SCOPE for Phase 0 exec | ADR-031 pack |
| VerifyVehicle simulator **implementation** | OUT_OF_SCOPE for Phase 0 | ADR-031 Increment 7 |
| Real providers / production Policy/Billing/Payment/Claims | CONDITIONALLY_GATED / OUT_OF_SCOPE | |
| K8s / RabbitMQ primary / MongoDB | DEFERRED | DEF-PLT-* |

## Explicit out of scope for this planning task

No implementation code, scaffolding directories for apps, migrations, Docker services, or CI workflows.
