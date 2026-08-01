# Architecture Fitness Function Plan

Maps to Control Pack FF list. Detection via ArchUnit / classpath / dependency rules / custom checks.

| Rule ID | Architecture Requirement | Affected Paths | Detection Method | Planned Test Type | Failure Message | Execution Gate | Owner |
|---|---|---|---|---|---|---|---|
| FF-01 | No provider SDK outside Integration Hub | `backend/**` except `integration-hub-**` | Dependency deny list | ArchUnit | Provider SDK outside Hub | PR / Main | Compliance |
| FF-02 | No Hub write to domain tables | `integration-hub-**` | No domain package imports / datasource | ArchUnit + IT | Hub must not write domain | PR | Compliance |
| FF-03 | No Runtime access to Studio Draft persistence | `metadata-runtime-**` | Forbid studio draft packages/datasources | ArchUnit | Runtime must not read Drafts | PR | Compliance |
| FF-04 | No Studio production side effects | `product-studio-**` | Forbid payment/policy SDKs; preview flags | ArchUnit + tests | Studio side effect violation | PR | Compliance |
| FF-05 | No cross-module repository access | all modules | Package dependency rules | ArchUnit | Cross-module persistence access | PR | Compliance |
| FF-06 | No real connector under ADR-031 | `integration-hub-**` | Allowlist only `*-simulator` | ArchUnit / path | Real connector forbidden | PR | Compliance |
| FF-07 | No production Policy/Billing/Payment/Claims under ADR-031 | `insurance-core-**` | Forbid modules/packages | ArchUnit | Gated domain module | PR | Compliance |
| FF-08 | Tenant-scoped data has tenantId | persistence entities | Annotation/AST or schema test | Unit/IT | Missing tenantId | PR | Security |
| FF-09 | Material events use Shared Event Envelope | publishers | Schema validate | Contract | Envelope required | PR | Contracts |
| FF-10 | APIs use Shared Error Contract | controllers/advice | Schema/OpenAPI | Contract | Error contract required | PR | OpenAPI |
| FF-11 | Kafka facts use transactional outbox | publishers | Pattern check / IT | Component | Outbox required | PR | Outbox |
| FF-12 | No undefined latest package resolution | `metadata-runtime-**` | Code forbid + tests | Unit | latest forbidden | PR | Runtime |
| FF-13 | No raw secret persistence | all | Pattern scan | CI secret scan | Raw secret detected | PR | Security |
| FF-14 | No unversioned Mapping or Connector | `integration-hub-**` | Model constraints | Unit/IT | Version required | PR | Hub |

Phase 0 creates skeleton tests; tighten as code appears.
