# Phase 0 Agent Work Allocation

Roles are functional — not named people.

| Role | Allowed scope | Forbidden scope | Input docs | Owned files (planned) | Output | Branch | Required reviewer | Stop conditions |
|---|---|---|---|---|---|---|---|---|
| Repository Foundation Agent | Empty trees, parent POM, module shells | Business APIs; migrations before tool approval; freeze edits | charter, target structure, physical map | `backend/*` shells, `frontend/*` shell, `deploy/` plan | Green empty build | `feature/p0-repository-foundation` | Human Merge Authority | Scope expands to ADR-031 business |
| Shared Contracts Agent | Schema copy into contracts/; shared module | Editing freeze sources as SoT rewrite | freeze contracts, ADR-024…027 | `contracts/`, `platform-shared-contracts` | Validated schemas | `feature/p0-shared-contracts` | Architecture Compliance | Contract incompatibility |
| Tenant and Security Agent | Tenant library + negative tests | Production IdP/KMS product selection unless approved | ADR-009/026, tenant plan | `platform-tenant-context` | Reject-closed tests | `feature/p0-tenant-context` | Security reviewer | Tenant model ambiguous |
| Persistence Agent | Migration layout after approval | Choosing tool unilaterally; cross-module schemas | DB plan, ADR proposal | per-module migrations | Testcontainers apply | `feature/p0-persistence-migrations` | Architecture + Merge | Tool not approved |
| Kafka and Outbox Agent | Outbox lib + sample | Dual-write; Temporal-as-bus | ADR-004/024 | `platform-outbox` | Atomicity test | `feature/p0-kafka-outbox` | Compliance | Event ownership unclear |
| OpenAPI Agent | Spec layout, swagger wiring | Controller-first APIs | ADR-003/025 | `contracts/openapi` | Spec validation | `feature/p0-openapi-swagger` | Compliance | Breaking change w/o ADR |
| Testing Foundation Agent | Testcontainers harness | Real provider CI | ADR-013 | test bases | Harness green | `feature/p0-test-foundation` | Quality | Gated systems required |
| Observability Agent | OTel baseline | Logging secrets/PII | observability plan | `platform-observability` | Smoke traces | `feature/p0-observability` | Security (logs) | Secret in logs |
| Architecture Compliance Reviewer | Fitness tests; PR reviews | Implementing features | fitness plan, FF list | `tests/architecture-fitness` | Failing fitness on violations | `feature/p0-architecture-fitness` | Architecture owner | Freeze edit requested |
| Integration Owner | Hub skeleton boundaries only in P0 | Simulator business modes; real connectors | Hub pack, physical map | `integration-hub-service` shell | Empty Hub app | via foundation branch | Compliance | Real connector ask |
| Human Merge Authority | Approvals, merges | Delegating freeze changes to agents | readiness reports | — | Merge decisions | — | — | — |
