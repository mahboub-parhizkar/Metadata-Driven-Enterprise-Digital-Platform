# Implementation Assumptions
Version: 1.4.0  
Status: Accepted with Controlled Revision Expectation  
Last Updated: 2026-08-01  
Document ID: ARCH-FREEZE-004  
Owner: Enterprise Platform Architect  
Revision: Post formal acceptance; implementation authorized for ADR-031 under Controlled Revision Policy  
Freeze Pack Revision: 1.4.0  

---

## 1. Purpose

Assumptions implementers may rely on after formal acceptance of:

- **Enterprise Platform Architecture v1.0**
- **Insurance Domain Architecture v1.0**
- **Status: Accepted with Controlled Revision Expectation**

```text
Implementation is AUTHORIZED for the ADR-031 first vertical and required
platform foundations. Controlled revision of domain lifecycle/status models
is expected (see controlled-revision-policy.md). Hard platform boundaries
remain binding.
```

Companions: [`controlled-revision-policy.md`](./controlled-revision-policy.md), [`architecture-approval-checklist.md`](./architecture-approval-checklist.md), [`architecture-decision-register.md`](./architecture-decision-register.md), [`unresolved-items-register.md`](./unresolved-items-register.md), [`contracts/`](./contracts/), [`adrs/`](./adrs/).

---

## 2. Organizational Assumptions

1. Architecture change control follows ADRs and the Controlled Revision Policy (ADR-014 + ARCH-FREEZE-013).  
2. Product Studio, Metadata Runtime, and Integration Hub proceed under frozen contracts (ADR-021/022).  
3. Insurance is the first domain (ADR-P-001).  
4. Cursor/agent-assisted delivery follows ADR-014 — agents must not silently alter hard boundaries.  
5. Domain lifecycle/status charts (Policy, Endorsement, Claim, …) will be refined during delivery (REV-001…006) without invalidating this acceptance.  
6. Hub pack is accepted under Controlled Revision Expectation; connector certification remains gated.

---

## 3. Technology Stack Assumptions

Bound by **ADR-P-012** and related ADRs:

| Concern | Assumption | Binding |
|---|---|---|
| Backend | Java 21 + Spring Boot | ADR-P-012 |
| Frontend | React, TypeScript, Mantine | ADR-P-012 |
| Transactional DB | PostgreSQL | ADR-002 |
| Cache | Redis (non-authoritative) | ADR-P-012 |
| Events | Apache Kafka + transactional outbox | ADR-004 |
| Workflows | Temporal | ADR-005, ADR-023 |
| Sync APIs | REST + OpenAPI | ADR-003 |
| Observability | OpenTelemetry | ADR-P-012 |
| Resilience | Resilience4j | ADR-P-012 |
| Migrations | **Flyway** (module-owned; forward-fix; Testcontainers) | ADR-034 (URI-TECH-002 closed) |
| Tests | Testcontainers | ADR-013 |
| Deploy | Docker Compose | ADR-P-011 |
| Hub API base | `/api/integration-hub/v1` | Hub pack / ADR-008 |
| Optional later | MongoDB / RabbitMQ / K8s only by ADR | DEF-PLT-* |

---

## 4. Runtime Behavior Assumptions

1. Trusted tenant context per [`contracts/tenant-context-contract-v1.md`](./contracts/tenant-context-contract-v1.md) (ADR-026).  
2. Gateway coarse checks; owning service final authorization.  
3. Domain commands: aggregate + outbox, then Kafka (ADR-004).  
4. Kafka at-least-once; consumers idempotent; envelope per ADR-024.  
5. Temporal deterministic; Activities via REST/Hub; domain vs Hub isolation per ADR-023.  
6. Metadata resolution exact keys; never “latest”; never drafts (ADR-007, ADR-020).  
7. Studio outage does not stop runtime of activated packages (ADR-006).  
8. Search/reporting derived and rebuildable.  
9. AI outputs untrusted until validated (ADR-P-009).  
10. Degraded modes never weaken authz, tenant isolation, or invariants.  
11. No silent last-write-wins on critical aggregates (ADR-010).  
12. API errors use shared error contract (ADR-025).

---

## 5. Design-Time / Metadata Assumptions

1. Drafts live only in Product Studio (ADR-006, ADR-020).  
2. Publication produces immutable hashed packages (ADR-007); manifest per ADR-027.  
3. Promotion moves the same package bytes; Runtime owns eligibility (ADR-020).  
4. Activation creates eligibility; does not mutate package content.  
5. **Metadata Runtime Package Registry** is authoritative package metadata SoR (ADR-020) — no longer a temporary assumption.  
6. Coverage Package ≠ Metadata Package ≠ Evidence Package ([`canonical-glossary.md`](./canonical-glossary.md)).  
7. First vertical providers: Form + Rule/Decision ([`providers/`](./providers/); ADR-031); further providers per DEF-PLT-006.  
8. Studio→Runtime handoff: [`contracts/studio-runtime-handoff-v1.md`](./contracts/studio-runtime-handoff-v1.md).

---

## 6. Integration Hub Assumptions

1. ADR-008 in force; Hub pack `00`–`13` is the detailed reference.  
2. Domains must not embed provider SDKs or call providers directly.  
3. Hub never writes domain tables (ADR-017).  
4. Phase 1 uses simulators (ADR-019); VerifyVehicle-first path for M1 (ADR-031).  
5. Real connectors require certification (DEF-PLT-005 minimum cert mandatory; marketplace deferred) and URI-CTL-012.  
6. Hub owns Definition/Version/Instance, mapping execution, routing, resilience, callbacks, files, evidence, recon support (ADR-015/016/018/022).  
7. Studio may author design-time artifacts only; Hub owns live resilience (ADR-022).  
8. Runtime Provider Registry ≠ Hub Connector Registry (ADR-016).  
9. Edge API Gateway ≠ Hub Inbound/Callback Gateway (glossary).  
10. Payment/Claim business status remains domain-owned.  
11. Hub does not depend on Product Studio draft state.  
12. **Hub `10` catalogue** is API/event SoR for integration; Insurance `12` binds to it (URI-API-013 closed).  
13. Studio→Hub handoff: [`contracts/studio-hub-handoff-v1.md`](./contracts/studio-hub-handoff-v1.md).

---

## 7. Insurance Domain Assumptions

1. Modular monolith starting shape (ADR-001).  
2. Bounded contexts are ownership boundaries.  
3. Motor first product line; M1 = Proposal/Quote + Form/Rule + Hub simulator (ADR-031).  
4. Party master ≠ Identity (ADR-P-008); snapshots are copies.  
5. Billing ≠ Payment ≠ Collections ≠ Commission (ADR-011).  
6. Payment owns allocation (ADR-029); Billing owns invoices/receivables.  
7. Policy→Billing via Kafka fact (ADR-028).  
8. Policy owns `PolicyIssuanceRequested` (ADR-030).  
9. Claims owns payment authorization; Payment owns execution.  
10. Document layers per ADR-032.  
11. Reinsurance out of scope (DEF-INS-001).  
12. GL external/future; Billing exports obligations.

---

## 8. Security and Tenancy Assumptions

1. IdP product selectable (URI-TECH-004 BEFORE-PROD); authorization remains platform/domain-owned.  
2. Tenant isolation mandatory (ADR-009); broker vs insurer detail URI-TECH-008.  
3. Support/break-glass: privileged, time-limited, reason-coded, audited.  
4. Secrets by reference only (ADR-018).  
5. Hub callback authentication/signature validation required before trust.  
6. Telemetry must not leak secrets or unnecessary PII.  
7. KMS/SIEM products open BEFORE-PROD (URI-TECH-011/012).

---

## 9. Data and Audit Assumptions

1. Each service owns its persistence (ADR-P-006).  
2. Analytical products are derived (ADR-P-010).  
3. Business audit ≠ technical logging (ADR-012).  
4. Document dual/triple ownership per ADR-032.  
5. Hub evidence supports recon; does not replace domain financial truth.

---

## 10. Testing Assumptions

1. Pack test strategies remain the quality baseline.  
2. Fitness: draft isolation, tenant isolation, immutability, idempotency, Hub no domain DB writes.  
3. Cross-pack paths must meet [`shared-contract-test-definition-of-done.md`](./shared-contract-test-definition-of-done.md) (URI-CTL-005 closed).  
4. Numeric SLOs may be filled later (URI-CTL-004 BEFORE-PROD) but paths must be measurable.

---

## 11. Delivery Assumptions

1. Insurance `16` and Hub `13` phase plans are directional under ADR-031 M1 definition.  
2. **No coding start** until formal Freeze Sign-off.  
3. After sign-off: bootstrap may follow ADR-031 vertical; real connectors and production Policy/Billing/Claims remain gated.  
4. Architecture freeze docs + packs are source of truth; contradictory code is a defect unless excepted.

---

## 12. Assumption Invalidation Process

1. Log URI or ADR amendment.  
2. Stop dependent work if gate is BLOCKING.  
3. Update this document in the same change set.  
4. Notify Studio, Runtime, Hub, Insurance, Security, Data, Ops leads.
