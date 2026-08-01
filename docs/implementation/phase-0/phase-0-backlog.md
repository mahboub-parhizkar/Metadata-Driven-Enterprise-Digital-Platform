# Phase 0 Backlog

Relative size: S / M / L / XL. No hour estimates. **No implementation in this planning task.**

## Epic index

| Epic ID | Name |
|---|---|
| P0-EPIC-001 | Repository Foundation |
| P0-EPIC-002 | Build and Module Boundaries |
| P0-EPIC-003 | Shared Contracts |
| P0-EPIC-004 | Tenant Context |
| P0-EPIC-005 | Persistence and Migration |
| P0-EPIC-006 | Kafka and Outbox |
| P0-EPIC-007 | OpenAPI and Swagger |
| P0-EPIC-008 | Testing Foundation |
| P0-EPIC-009 | Observability |
| P0-EPIC-010 | Architecture Fitness Functions |
| P0-EPIC-011 | Local Environment |
| P0-EPIC-012 | CI Quality Gates |

---

### P0-EPIC-001 Repository Foundation

| Field | Content |
|---|---|
| Capability | Create approved empty tree + README pointers |
| Story | P0-S-001 Scaffold backend/frontend/contracts/deploy/tests directories and parent POM/README (no business code) |
| Dependencies | Human approval of `repository-target-structure.md`; Control Pack acceptance |
| Authorization | REQUIRED_FOUNDATION (ADR-031 spine) |
| Affected Modules | All planned roots |
| Artifacts | Empty modules; docs links |
| Tests | Structure smoke (paths exist) |
| Exit Evidence | Tree matches map |
| Owner Role | Repository Foundation Agent |
| Recommended Branch | `feature/p0-repository-foundation` |
| Merge Order | 1 |
| Size | M |

### P0-EPIC-002 Build and Module Boundaries

| Field | Content |
|---|---|
| Story | P0-S-002 Wire Maven modules; empty Spring Boot apps for Studio/Runtime/Hub/Insurance-Core; Proposal module jar |
| Dependencies | P0-S-001 |
| Authorization | REQUIRED_FOUNDATION |
| Affected Modules | All backend modules |
| Artifacts | Parent POM; module POMs; package-info boundaries |
| Tests | `mvn -q verify` empty modules |
| Exit Evidence | Build green; no cyclic deps |
| Owner Role | Repository Foundation Agent |
| Branch | `feature/p0-repository-foundation` or `feature/p0-build-modules` |
| Merge Order | 2 |
| Size | L |

### P0-EPIC-003 Shared Contracts

| Field | Content |
|---|---|
| Story | P0-S-003 Copy freeze schemas into `contracts/schemas`; platform-shared-contracts module; validation helpers |
| Dependencies | P0-S-002 |
| Authorization | REQUIRED_FOUNDATION (ADR-024/025/026/027) |
| Affected Modules | platform-shared-contracts; contracts/ |
| Artifacts | Schema resources; versioned artifact |
| Tests | Schema parse/validate unit tests |
| Exit Evidence | Envelope/error/tenant/manifest loadable |
| Owner Role | Shared Contracts Agent |
| Branch | `feature/p0-shared-contracts` |
| Merge Order | 3 |
| Size | M |

### P0-EPIC-004 Tenant Context

| Field | Content |
|---|---|
| Story | P0-S-004 Tenant context model + filter/interceptor skeleton + reject-closed behavior |
| Dependencies | P0-S-003 |
| Authorization | REQUIRED_FOUNDATION (ADR-009/026) |
| Affected Modules | platform-tenant-context; sample wiring in one service |
| Artifacts | Library + negative tests |
| Tests | Missing/untrusted tenant rejected |
| Exit Evidence | Negative tests pass |
| Owner Role | Tenant and Security Agent |
| Branch | `feature/p0-tenant-context` |
| Merge Order | 4 |
| Size | M |

### P0-EPIC-005 Persistence and Migration

| Field | Content |
|---|---|
| Story | P0-S-005 After **approved** migration tool: per-module migration folders; empty baseline migrations; naming convention |
| Dependencies | Migration-tool human approval; P0-S-002 |
| Authorization | REQUIRED_FOUNDATION (ADR-002) |
| Affected Modules | Each service module |
| Artifacts | Migration dirs; convention doc executed |
| Tests | Testcontainers apply empty migrations |
| Exit Evidence | Tool + ownership proven |
| Owner Role | Persistence Agent |
| Branch | `feature/p0-persistence-migrations` |
| Merge Order | 5 |
| Size | L |

> Persistence migrations unblocked: ADR-034 Accepted; Phase 0 Planning Authorization 2026-08-01.

### P0-EPIC-006 Kafka and Outbox

| Field | Content |
|---|---|
| Story | P0-S-006 Outbox table convention + library; sample publish atomicity test in one module |
| Dependencies | P0-S-005 |
| Authorization | REQUIRED_FOUNDATION (ADR-004/024) |
| Affected Modules | platform-outbox; one service |
| Artifacts | Outbox SPI; publisher skeleton |
| Tests | Same-TX outbox insert test |
| Exit Evidence | Atomicity proven |
| Owner Role | Kafka and Outbox Agent |
| Branch | `feature/p0-kafka-outbox` |
| Merge Order | 6 |
| Size | L |

### P0-EPIC-007 OpenAPI and Swagger

| Field | Content |
|---|---|
| Story | P0-S-007 Contract-first OpenAPI layout under `contracts/openapi`; Springdoc/Swagger wiring; CI validation hook plan |
| Dependencies | P0-S-003 |
| Authorization | REQUIRED_FOUNDATION (ADR-003/025) |
| Affected Modules | All services (wiring); contracts/openapi |
| Artifacts | Placeholder OpenAPI per service; error examples |
| Tests | Spec lint/validate |
| Exit Evidence | Swagger UI up in local plan |
| Owner Role | OpenAPI Agent |
| Branch | `feature/p0-openapi-swagger` |
| Merge Order | 3–4 (parallel with tenant after contracts) |
| Size | M |

### P0-EPIC-008 Testing Foundation

| Field | Content |
|---|---|
| Story | P0-S-008 Testcontainers base; JUnit conventions; sample IT |
| Dependencies | P0-S-005 |
| Authorization | REQUIRED_FOUNDATION (ADR-013) |
| Affected Modules | tests; each service test | 
| Artifacts | Base IT class; docs |
| Tests | Postgres container smoke |
| Exit Evidence | Harness green |
| Owner Role | Testing Foundation Agent |
| Branch | `feature/p0-test-foundation` |
| Merge Order | 7 |
| Size | M |

### P0-EPIC-009 Observability

| Field | Content |
|---|---|
| Story | P0-S-009 OTel SDK baseline wiring; log correlation; no PII in logs |
| Dependencies | P0-S-002 |
| Authorization | REQUIRED_FOUNDATION |
| Affected Modules | platform-observability; services |
| Artifacts | Starter module |
| Tests | Trace context smoke |
| Exit Evidence | Baseline operational |
| Owner Role | Observability Agent |
| Branch | `feature/p0-observability` |
| Merge Order | Parallel after 2 |
| Size | M |

### P0-EPIC-010 Architecture Fitness Functions

| Field | Content |
|---|---|
| Story | P0-S-010 ArchUnit/dependency rules for FF-01…FF-16 skeleton |
| Dependencies | P0-S-002 |
| Authorization | REQUIRED_FOUNDATION |
| Affected Modules | tests/architecture-fitness |
| Artifacts | Fitness tests |
| Tests | Self-test allowlist |
| Exit Evidence | Violations fail build |
| Owner Role | Architecture Compliance Reviewer + Testing |
| Branch | `feature/p0-architecture-fitness` |
| Merge Order | Parallel after 2; tighten as modules grow |
| Size | L |

### P0-EPIC-011 Local Environment

| Field | Content |
|---|---|
| Story | P0-S-011 Compose file for PostgreSQL, Kafka, Redis; Temporal optional profile; no production secrets |
| Dependencies | P0-S-002 |
| Authorization | REQUIRED_FOUNDATION (ADR-P-011) |
| Affected Modules | deploy/compose |
| Artifacts | compose YAML (scaffolding task) |
| Tests | `compose up` healthchecks |
| Exit Evidence | Reproducible local spine |
| Owner Role | Repository Foundation / Ops |
| Branch | `feature/p0-local-environment` |
| Merge Order | Parallel mid-P0 |
| Size | M |

### P0-EPIC-012 CI Quality Gates

| Field | Content |
|---|---|
| Story | P0-S-012 PR pipeline: build, tests, OpenAPI validate, fitness |
| Dependencies | P0-S-008, P0-S-010, P0-S-007 |
| Authorization | REQUIRED_FOUNDATION |
| Affected Modules | `.github/workflows` or equivalent (scaffolding) |
| Artifacts | CI config |
| Tests | Pipeline on sample PR |
| Exit Evidence | Gates red on failure |
| Owner Role | Testing + Human Merge Authority |
| Branch | `feature/p0-ci-gates` |
| Merge Order | Last of Phase 0 foundations |
| Size | L |

## Explicitly excluded from Phase 0 backlog

VerifyVehicle simulator implementation · Proposal business commands · Real connectors · Policy/Billing/Payment/Claims · Full ADR-031 E2E
