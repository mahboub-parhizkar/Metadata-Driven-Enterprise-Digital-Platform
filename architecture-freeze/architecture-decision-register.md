# Architecture Decision Register
Version: 1.3.0  
Status: Final Freeze Candidate — Ready for Formal Sign-off  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-002  
Owner: Enterprise Platform Architect  
Revision: ADR files materialized and linked; ADR-015…033 added  
Freeze Pack Revision: 1.3.0  

---

## 1. Purpose

This register freezes architecture decisions for:

- **Enterprise Platform Architecture v1.0**
- **Insurance Domain Architecture v1.0**
- **Status: Final Freeze Candidate — Ready for Formal Sign-off**

**All ADR markdown files are materialized** under [`adrs/`](./adrs/). Each register row links to its ADR file. ADR status **Accepted** matches the linked files. This register indexes decisions; the ADR files are the binding decision text.

Implementation remains **prohibited** until formal Freeze Sign-off.

---

## 2. Decision Status Legend

| Status | Meaning |
|---|---|
| **Accepted** | Frozen for Architecture v1.0 Final Freeze Candidate; linked ADR file present |
| **Accepted — refine** | Accepted direction; product/ops detail may refine without reversing the decision |
| **Deferred** | Explicitly not in v1.0 (see deferred-capabilities) |
| **Closed note** | Prior residual closed by remediation |

---

## 3. Platform Kernel Decisions (ADR-P-*)

| ADR ID | Title | Decision | Status | ADR file |
|---|---|---|---|---|
| ADR-P-001 | System of interest | Platform is SoI; Insurance first domain, not kernel | **Accepted** | [`adrs/ADR-P-001-system-of-interest.md`](./adrs/ADR-P-001-system-of-interest.md) |
| ADR-P-002 | Logical layers | Seven layers | **Accepted** | [`adrs/ADR-P-002-logical-layers.md`](./adrs/ADR-P-002-logical-layers.md) |
| ADR-P-003 | Communication spine | REST+OpenAPI; Kafka facts; Temporal coordination only | **Accepted** | [`adrs/ADR-P-003-communication-spine.md`](./adrs/ADR-P-003-communication-spine.md) |
| ADR-P-004 | Design-time / runtime separation | Studio design-time; runtime never drafts; packages immutable | **Accepted** | [`adrs/ADR-P-004-design-time-runtime-separation.md`](./adrs/ADR-P-004-design-time-runtime-separation.md) |
| ADR-P-005 | Domain vs platform ownership | Domains own aggregates; platform neutral capabilities | **Accepted** | [`adrs/ADR-P-005-domain-vs-platform-ownership.md`](./adrs/ADR-P-005-domain-vs-platform-ownership.md) |
| ADR-P-006 | Service-owned data | No cross-service DB access | **Accepted** | [`adrs/ADR-P-006-service-owned-data.md`](./adrs/ADR-P-006-service-owned-data.md) |
| ADR-P-007 | Tenant as security boundary | Tenant context end to end | **Accepted** | [`adrs/ADR-P-007-tenant-security-boundary.md`](./adrs/ADR-P-007-tenant-security-boundary.md) |
| ADR-P-008 | Identity ≠ Party | Explicit linkage only | **Accepted** | [`adrs/ADR-P-008-identity-not-party.md`](./adrs/ADR-P-008-identity-not-party.md) |
| ADR-P-009 | AI Gateway | All model access via Gateway; non-authoritative | **Accepted** | [`adrs/ADR-P-009-ai-gateway.md`](./adrs/ADR-P-009-ai-gateway.md) |
| ADR-P-010 | Analytics boundary | Governed data products only | **Accepted** | [`adrs/ADR-P-010-analytics-boundary.md`](./adrs/ADR-P-010-analytics-boundary.md) |
| ADR-P-011 | Deployment baseline | Docker Compose now | **Accepted** | [`adrs/ADR-P-011-deployment-compose-baseline.md`](./adrs/ADR-P-011-deployment-compose-baseline.md) |
| ADR-P-012 | Technology baseline | Java 21, Spring Boot, React/TS/Mantine, PostgreSQL, Redis, Kafka, Temporal, OTel, Testcontainers, Resilience4j | **Accepted — refine** | [`adrs/ADR-P-012-technology-baseline.md`](./adrs/ADR-P-012-technology-baseline.md) |
| ADR-P-013 | Six architecture packs | Foundation, Architecture, Studio, Runtime, Hub, Insurance | **Accepted** | [`adrs/ADR-P-013-six-architecture-packs.md`](./adrs/ADR-P-013-six-architecture-packs.md) |

---

## 4. Named ADRs (ADR-001 … ADR-014)

| ADR ID | Title | Decision statement | Status | ADR file |
|---|---|---|---|---|
| ADR-001 | Modular Monolith Starting Model | Insurance Core starts modular monolith | **Accepted** | [`adrs/ADR-001-modular-monolith-starting-model.md`](./adrs/ADR-001-modular-monolith-starting-model.md) |
| ADR-002 | PostgreSQL Default Persistence | PostgreSQL default; MongoDB only by ADR | **Accepted** | [`adrs/ADR-002-postgresql-default-persistence.md`](./adrs/ADR-002-postgresql-default-persistence.md) |
| ADR-003 | REST and OpenAPI Contract Standard | Sync APIs REST+OpenAPI | **Accepted** | [`adrs/ADR-003-rest-openapi-contract-standard.md`](./adrs/ADR-003-rest-openapi-contract-standard.md) |
| ADR-004 | Kafka and Transactional Outbox | Kafka primary; outbox; at-least-once; idempotent consumers | **Accepted** | [`adrs/ADR-004-kafka-transactional-outbox.md`](./adrs/ADR-004-kafka-transactional-outbox.md) |
| ADR-005 | Temporal Coordination Boundary | Temporal coordinates; not business SoR; refined by ADR-023 | **Accepted** | [`adrs/ADR-005-temporal-coordination-boundary.md`](./adrs/ADR-005-temporal-coordination-boundary.md) |
| ADR-006 | Product Studio Design-Time Isolation | Studio owns drafts; no production aggregate mutation | **Accepted** | [`adrs/ADR-006-product-studio-design-time-isolation.md`](./adrs/ADR-006-product-studio-design-time-isolation.md) |
| ADR-007 | Immutable Published Metadata Packages | Immutable hashed packages; exact resolution | **Accepted** | [`adrs/ADR-007-immutable-published-metadata-packages.md`](./adrs/ADR-007-immutable-published-metadata-packages.md) |
| ADR-008 | Integration Hub External-System Boundary | All external I/O via Hub; Hub ≠ business SoR | **Accepted** | [`adrs/ADR-008-integration-hub-external-system-boundary.md`](./adrs/ADR-008-integration-hub-external-system-boundary.md) |
| ADR-009 | Tenant Isolation Model | Tenant isolation; missing tenant rejects | **Accepted — refine** | [`adrs/ADR-009-tenant-isolation-model.md`](./adrs/ADR-009-tenant-isolation-model.md) |
| ADR-010 | Policy Versioning and Effective Dating | Policy Admin owns version/snapshot; no silent LWW | **Accepted** | [`adrs/ADR-010-policy-versioning-effective-dating.md`](./adrs/ADR-010-policy-versioning-effective-dating.md) |
| ADR-011 | Payment and Billing Separation | Billing ≠ Payment ≠ Collections ≠ Commission | **Accepted** | [`adrs/ADR-011-payment-and-billing-separation.md`](./adrs/ADR-011-payment-and-billing-separation.md) |
| ADR-012 | Business Audit versus Technical Logging | Business audit first-class | **Accepted — refine** | [`adrs/ADR-012-business-audit-versus-technical-logging.md`](./adrs/ADR-012-business-audit-versus-technical-logging.md) |
| ADR-013 | Testcontainers Repository Tests | Testcontainers for production-like deps | **Accepted** | [`adrs/ADR-013-testcontainers-repository-tests.md`](./adrs/ADR-013-testcontainers-repository-tests.md) |
| ADR-014 | Cursor Agent and Branch Governance | Freeze not silently altered by agents | **Accepted — refine** | [`adrs/ADR-014-cursor-agent-branch-governance.md`](./adrs/ADR-014-cursor-agent-branch-governance.md) |

---

## 5. Integration Hub ADRs (ADR-015 … ADR-019)

| ADR ID | Title | Decision | Status | ADR file |
|---|---|---|---|---|
| ADR-015 | Hub Canonical Operations | Canonical Integration Operation + Attempt model | **Accepted** | [`adrs/ADR-015-hub-canonical-operations.md`](./adrs/ADR-015-hub-canonical-operations.md) |
| ADR-016 | Connector Definition / Version / Instance | Hub triad; ≠ Runtime Provider Registry | **Accepted** | [`adrs/ADR-016-hub-connector-definition-version-instance.md`](./adrs/ADR-016-hub-connector-definition-version-instance.md) |
| ADR-017 | Hub No Domain Table Writes | Inbound/callback/file never write domain tables | **Accepted** | [`adrs/ADR-017-hub-no-domain-table-writes.md`](./adrs/ADR-017-hub-no-domain-table-writes.md) |
| ADR-018 | Hub Secrets by Reference | Secrets by reference only | **Accepted** | [`adrs/ADR-018-hub-secrets-by-reference.md`](./adrs/ADR-018-hub-secrets-by-reference.md) |
| ADR-019 | Simulators Before Real Connectors | Phase-1 simulators; real connectors certified | **Accepted** | [`adrs/ADR-019-hub-simulators-before-real-connectors.md`](./adrs/ADR-019-hub-simulators-before-real-connectors.md) |

Former HUB-D-001…013 map into ADR-008 and ADR-015…019 (plus Hub pack `00`–`13`).

---

## 6. Lifecycle, Handoff, Contracts, Domain Ownership (ADR-020 … ADR-034)

| ADR ID | Title | Decision | Status | ADR file |
|---|---|---|---|---|
| ADR-020 | Metadata Lifecycle Ownership | Drafts=Studio; registry/promotion/activation/resolution=Runtime | **Accepted** | [`adrs/ADR-020-metadata-lifecycle-ownership.md`](./adrs/ADR-020-metadata-lifecycle-ownership.md) |
| ADR-021 | Studio → Runtime Handoff | Frozen package registration/activation handoff | **Accepted** | [`adrs/ADR-021-studio-runtime-handoff.md`](./adrs/ADR-021-studio-runtime-handoff.md) |
| ADR-022 | Studio → Hub Design Handoff | Studio designs; Hub executes resilience/mapping | **Accepted** | [`adrs/ADR-022-studio-hub-integration-design-handoff.md`](./adrs/ADR-022-studio-hub-integration-design-handoff.md) |
| ADR-023 | Temporal Multi-Owner | Distinct domain vs Hub namespaces/queues/IDs | **Accepted** | [`adrs/ADR-023-temporal-multi-owner.md`](./adrs/ADR-023-temporal-multi-owner.md) |
| ADR-024 | Shared Event Envelope v1 | Platform envelope + catalogue discipline | **Accepted** | [`adrs/ADR-024-shared-event-envelope-v1.md`](./adrs/ADR-024-shared-event-envelope-v1.md) |
| ADR-025 | Shared Error Contract v1 | Problem Details + `errorCode` | **Accepted** | [`adrs/ADR-025-shared-error-contract-v1.md`](./adrs/ADR-025-shared-error-contract-v1.md) |
| ADR-026 | Tenant Context Contract v1 | Trusted tenant propagation | **Accepted** | [`adrs/ADR-026-tenant-context-contract-v1.md`](./adrs/ADR-026-tenant-context-contract-v1.md) |
| ADR-027 | Metadata Manifest v1 | Manifest + evidence headers | **Accepted** | [`adrs/ADR-027-metadata-manifest-v1.md`](./adrs/ADR-027-metadata-manifest-v1.md) |
| ADR-028 | Policy → Billing Trigger | Kafka `PolicyIssued` → Billing creates obligation | **Accepted** | [`adrs/ADR-028-policy-to-billing-trigger.md`](./adrs/ADR-028-policy-to-billing-trigger.md) |
| ADR-029 | Payment Allocation Ownership | Payment owns allocation; Billing owns invoice/receivable | **Accepted** | [`adrs/ADR-029-payment-allocation-ownership.md`](./adrs/ADR-029-payment-allocation-ownership.md) |
| ADR-030 | Policy Issuance Event Ownership | Policy owns `PolicyIssuanceRequested` | **Accepted** | [`adrs/ADR-030-policy-issuance-event-ownership.md`](./adrs/ADR-030-policy-issuance-event-ownership.md) |
| ADR-031 | Canonical First Vertical Scope | Motor Proposal/Quote + Form/Rule + Hub simulator | **Accepted** | [`adrs/ADR-031-canonical-first-vertical-scope.md`](./adrs/ADR-031-canonical-first-vertical-scope.md) |
| ADR-032 | Document Ownership Layers | File mechanics / business evidence / Hub transport | **Accepted** | [`adrs/ADR-032-document-ownership-layers.md`](./adrs/ADR-032-document-ownership-layers.md) |
| ADR-033 | Metadata Service Rename | Canonical name = Metadata Runtime | **Accepted** | [`adrs/ADR-033-metadata-service-rename.md`](./adrs/ADR-033-metadata-service-rename.md) |
| ADR-034 | Flyway Migration Tool | Flyway required for schema migrations; module-owned; forward-fix | **Accepted** | [`adrs/ADR-034-flyway-migration-tool.md`](./adrs/ADR-034-flyway-migration-tool.md) |

---

## 7. Product Studio / Metadata Runtime / Insurance (derived)

Studio, Runtime, and Insurance confirmed decisions in packs remain in force and are now anchored by ADR-006/007/020–022/031–033 and Insurance ADRs above. Provisional promotion/registry items from freeze 1.2.0 are **closed** via ADR-020/021.

---

## 8. Ownership Matrix Freeze (v1.3)

| Concern | Authoritative owner (v1.0) | ADR |
|---|---|---|
| Draft artifacts | Product Studio | ADR-006, ADR-020 |
| Package metadata / registry | Metadata Runtime Package Registry | ADR-020, ADR-007 |
| Promotion eligibility | Metadata Runtime | ADR-020 |
| Activation / resolution | Metadata Runtime | ADR-020 |
| Metadata engine providers | Runtime Provider Registry | ADR-020 |
| External connectors / mappings / resilience | Integration Hub | ADR-008, ADR-016, ADR-022 |
| Canonical integration operations | Integration Hub | ADR-015 |
| Payment allocation | **Payment** | ADR-029 |
| PolicyIssuanceRequested | **Policy** | ADR-030 |
| Policy→Billing obligation | Billing (event-triggered) | ADR-028 |
| Temporal domain vs Hub | Distinct ownership | ADR-023 |
| Document layers | Per ADR-032 | ADR-032 |

---

## 9. Explicit Non-Decisions (remain open)

1. ~~Flyway vs Liquibase product (URI-TECH-002)~~ — **CLOSED** 2026-08-01 by ADR-034 (Flyway).  
2. IdP, object store, search engine, schema registry, KMS, SIEM products.  
3. Broker-as-tenant vs insurer-as-tenant detail (URI-TECH-008).  
4. Full connector marketplace / self-service SDK (DEF-PLT-005) — **minimum certification still mandatory**.  
5. Numeric SLO thresholds and filled control-instance registers.  
6. Full Reporting / Regulatory / Audit API pack depth.

These do **not** reopen closed architecture ownership/contract decisions.

---

## 10. ADR Inventory Complete

| Series | Count | Location |
|---|---|---|
| ADR-P-001…013 | 13 | `architecture-freeze/adrs/` |
| ADR-001…014 | 14 | `architecture-freeze/adrs/` |
| ADR-015…033 | 19 | `architecture-freeze/adrs/` |
| **Total** | **46** | Linked above |

URI-TECH-001 is **CLOSED**.
