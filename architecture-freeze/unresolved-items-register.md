# Unresolved Items Register
Version: 1.4.0  
Status: Accepted with Controlled Revision Expectation  
Last Updated: 2026-08-01  
Document ID: ARCH-FREEZE-003  
Owner: Enterprise Architecture Assurance Lead  
Revision: Formal acceptance 2026-08-01; Controlled Revision Expectation in force  
Freeze Pack Revision: 1.4.0  

---

## 1. Purpose

Freeze-relevant unresolved and closed items across Enterprise Platform and Insurance Domain packs, including Integration Hub.

| Gate | Meaning |
|---|---|
| **BLOCKING** | Must close before the named workstream proceeds beyond stated limit |
| **BEFORE-PROD** | Must close before production insurance traffic |
| **TRACKED** | Accepted residual; schedule remediation |
| **CLOSED** | Resolved — ID retained with evidence |

IDs are never deleted. Evidence companion: [`remediation-traceability-matrix.md`](./remediation-traceability-matrix.md).

---

## 2. Ownership Conflicts

| ID | Item | Evidence / Closure | Gate | Owner | Target / Closed |
|---|---|---|---|---|---|
| URI-OWN-001 | Promotion SoR dual-claimed | ADR-020; Studio `07`/`13`; Runtime | **CLOSED** 2026-07-29 | Platform + Studio | Runtime owns eligibility; Studio requests |
| URI-OWN-002 | Publication registry authority | ADR-020; ADR-021; Runtime Package Registry | **CLOSED** 2026-07-29 | Platform | Runtime SoR |
| URI-OWN-003 | `PolicyIssuanceRequested` dual-listed | ADR-030; Insurance `11` | **CLOSED** 2026-07-29 | Insurance Domain | Policy owns event |
| URI-OWN-004 | UW decision lifecycle hedged | Insurance `01` vs `02`/`04` | TRACKED | Insurance Domain | Restate vision |
| URI-OWN-005 | Cancellation lifecycle hedged | Insurance `01` vs `02`/`07` | TRACKED | Insurance Domain | Restate vision |
| URI-OWN-006 | Correction/admin change Endorsement vs Policy Admin | Insurance `07` | TRACKED | Insurance Domain | Governance ADR |
| URI-OWN-007 | Endorsement/Renewal/Cancellation contexts vs modules | Insurance `02` | TRACKED | Insurance Domain | Module map |
| URI-OWN-008 | Policy → Billing trigger unset | ADR-028; Insurance ownership | **CLOSED** 2026-07-29 | Insurance + Integration | Kafka fact → Billing obligation |
| URI-OWN-009 | Future-change conflict policy undefined | Insurance `07` | BEFORE-PROD | Insurance Domain | Conflict ADR |
| URI-OWN-010 | Foundation Studio→Metadata draft save | Foundation `07`; ADR-006/020/033 | **CLOSED** 2026-07-29 | Platform | Drafts stay in Studio |
| URI-OWN-015 | Studio connector timeout/retry vs Hub | ADR-022; Studio `13`; Hub | **CLOSED** 2026-07-29 | Studio + Hub | Hub owns resilience SoR |
| URI-OWN-016 | Runtime Provider vs Hub Connector Registry naming | Glossary; ADR-016 | TRACKED | Platform | Glossary polish |
| URI-OWN-017 | Hub vs domain Temporal ownership | ADR-023 | **CLOSED** 2026-07-29 | Platform + Hub + Domain | Multi-owner queues/IDs |
| URI-OWN-018 | Payment allocation Arch/Foundation mismatch | ADR-029; Arch `02`; Foundation | **CLOSED** 2026-07-29 | Platform | Payment owns allocation |
| URI-OWN-019 | Architecture omitted Payment context | ADR-029; Arch `02` | **CLOSED** 2026-07-29 | Platform | Payment context present |
| URI-OWN-020 | Document association ownership | ADR-032; Arch `01` | **CLOSED** 2026-07-29 | Platform | Three-layer model |
| URI-OWN-021 | Mapping Runtime listed as Runtime Provider | Runtime `06`; Hub `05`; ADR-022 | TRACKED | Runtime + Hub | Confirm Hub-only mapping execution |

---

## 3. Duplicated Capabilities

| ID | Item | Evidence / Closure | Gate | Owner | Target / Closed |
|---|---|---|---|---|---|
| URI-DUP-001 | Dual promotion APIs/state | ADR-020 | **CLOSED** 2026-07-29 | Platform | =OWN-001 |
| URI-DUP-002 | Dual package catalogues | ADR-020/021 | **CLOSED** 2026-07-29 | Platform | =OWN-002 |
| URI-DUP-003 | Dual metadata provider registration | Studio + Runtime | BEFORE-PROD | Studio + Runtime | Sync or single registry |
| URI-DUP-004 | Schema registry ownership unclear | Studio; Runtime; foundation `09` | BEFORE-PROD | Platform | ADR |
| URI-DUP-008 | Studio Mapping vs Hub Mapping Runtime | ADR-022; studio-hub-handoff-v1 | **CLOSED** 2026-07-29 | Studio + Hub | Publish→Hub execute |
| URI-DUP-009 | Edge API Gateway vs Hub Inbound/Callback | Glossary | TRACKED | Platform + Hub | Qualify names |
| URI-DUP-010 | Notification/Document vs Hub transport | ADR-032; intentional split | TRACKED | Keep intentional split |
| URI-DUP-011 | Notification routing/retry vs Hub resilience | Glossary; Hub `00` | TRACKED | Platform + Hub | Channel ≠ connector policy |

---

## 4. Missing APIs and Events

| ID | Item | Evidence / Closure | Gate | Owner | Target / Closed |
|---|---|---|---|---|---|
| URI-API-001 | Insurance Documents Part VII incomplete | Insurance `11` Part VII; ADR-032 | **CLOSED** 2026-07-29 | Insurance Domain | Design-level catalogue present |
| URI-API-002 | Insurance Reporting incomplete | Insurance `11` | BEFORE-PROD | Insurance Domain | Complete catalogue |
| URI-API-003 | Regulatory Evidence Part VII incomplete | Insurance `11`/`13` | BEFORE-PROD | Insurance Domain | Merge into `11` |
| URI-API-004 | Studio→Runtime registration not frozen | ADR-021; studio-runtime-handoff-v1 | **CLOSED** 2026-07-29 | Studio + Runtime | OpenAPI published |
| URI-API-005 | Platform event envelope missing | ADR-024; shared-event-envelope-v1 | **CLOSED** 2026-07-29 | Platform | Contract + schema |
| URI-API-006 | Shared error contract missing | ADR-025; shared-error-contract-v1 | **CLOSED** 2026-07-29 | Platform | Contract + schema |
| URI-API-007 | Audit Service platform API pack absent | Referenced widely | BEFORE-PROD | Platform | `platform/audit` |
| URI-API-013 | Insurance `12` diverge from Hub `10` | Insurance `12` aligned; ADR-015/016 | **CLOSED** 2026-07-29 | Insurance + Hub | Hub-canonical paths/events |
| URI-API-014 | Hub intra-pack event drift | Hub `03`/`07`/`10` | TRACKED | Hub | Canonicalize in `10` |
| URI-API-015 | Studio↔Hub OpenAPI missing | ADR-022; studio-hub-handoff-v1 | **CLOSED** 2026-07-29 | Studio + Hub | OpenAPI published |
| URI-API-016 | `QueryServiceStatus` first-slice alignment | Insurance `12`; Hub `00` | TRACKED | Align first-slice ops |

---

## 5. Terminology Inconsistencies

| ID | Item | Evidence / Closure | Gate | Owner | Target / Closed |
|---|---|---|---|---|---|
| URI-TERM-001 | Metadata Service vs Metadata Runtime | ADR-033; glossary | **CLOSED** 2026-07-29 | Platform | Canonical Metadata Runtime |
| URI-TERM-002 | Divergent publication/activation event names | event-name-map.md; ADR-024 | **CLOSED** 2026-07-29 | Platform | Canonical map |
| URI-TERM-003 | Package overloaded | glossary | **CLOSED** 2026-07-29 | Platform + Domain | Qualified package terms |
| URI-TERM-004 | Activation overloaded | glossary | TRACKED | Glossary polish |
| URI-TERM-010 | Connector vs Definition/Version/Instance | ADR-016; Insurance `12`; glossary | **CLOSED** 2026-07-29 | Hub + Domain | Hub triad adopted |
| URI-TERM-011 | Inbound vs API vs Callback Gateway | glossary | TRACKED | Glossary |
| URI-TERM-012 | Operation status enums diverge | Insurance `12` vs Hub `03` | TRACKED | Projection table |
| URI-TERM-013 | Adapter dual meaning | glossary | TRACKED | Glossary |

---

## 6. Unresolved Technology Decisions

| ID | Item | Evidence / Closure | Gate | Owner | Target / Closed |
|---|---|---|---|---|---|
| URI-TECH-001 | ADR markdown files missing | 46 ADRs in `adrs/`; register linked | **CLOSED** 2026-07-29 | Platform | Materialized |
| URI-TECH-002 | Flyway vs Liquibase | ADR-034 Accepted (Flyway) | **CLOSED** 2026-08-01 | Platform | Flyway required |
| URI-TECH-003 | Object-storage product | Runtime/Hub evidence | BEFORE-PROD | Ops | ADR |
| URI-TECH-004 | Identity provider product | Security packs | BEFORE-PROD | Security | ADR |
| URI-TECH-005 | Search engine product | Studio `09` | Before search feature | Platform | ADR |
| URI-TECH-006 | Package signing policy | Studio/Runtime | BEFORE-PROD | Platform | ADR |
| URI-TECH-007 | Schema registry product | foundation `09` | Before multi-team schema | Platform | ADR |
| URI-TECH-008 | Broker vs insurer tenancy | Insurance `00`/`10`; ADR-009 | **BLOCKING** multi-broker pilot | Tenancy + Domain | ADR-009 refine |
| URI-TECH-010 | Manifest JSON Schema v1 | ADR-027; metadata-manifest-v1 | **CLOSED** 2026-07-29 | Runtime | Schema published |
| URI-TECH-011 | Secret store / KMS product | Hub `09`; Insurance `13` | BEFORE-PROD | Security | ADR |
| URI-TECH-012 | SIEM tooling | Insurance `13` | BEFORE-PROD | Security/Ops | ADR |
| URI-TECH-016 | Shared provider account exception | Hub `09`/`13` | BEFORE-PROD shared accounts | Hub + Security | ADR |

---

## 7. Incomplete Security, Audit, Data, Testing Controls

| ID | Item | Evidence / Closure | Gate | Owner | Target / Closed |
|---|---|---|---|---|---|
| URI-CTL-001 | IdP/KMS/SIEM/retention products open | TECH-004/011/012 | BEFORE-PROD | Security | Product ADRs |
| URI-CTL-002 | Control catalogue instances not filled | Insurance `13` | BEFORE-PROD | Security | Control register |
| URI-CTL-003 | Semantic metric registry not instantiated | Insurance `14` | BEFORE-PROD analytics | Data | Metric registry |
| URI-CTL-004 | Performance thresholds non-numeric | Insurance `15`; Hub `12` | BEFORE-PROD | Ops + QA | SLO annex |
| URI-CTL-005 | Cross-pack contract test DoD missing | shared-contract-test-definition-of-done.md | **CLOSED** 2026-07-29 | QA | DoD published |
| URI-CTL-006 | Pilot scope drift | ADR-031; Insurance vision/roadmap | **CLOSED** 2026-07-29 | Program + Domain | Single M1 |
| URI-CTL-011 | Hub fitness functions not automated | Hub `00`/`12` | TRACKED | Hub + QA | Automate in CI |
| URI-CTL-012 | Hub certification + Payment unknown-outcome | Hub `13` | BEFORE-PROD payments | Hub + Payment | Phase gates |

---

## 8. Cross-Pack Gaps

| ID | Item | Evidence / Closure | Gate | Owner | Target / Closed |
|---|---|---|---|---|---|
| URI-GAP-001 | Integration Hub pack missing | Pack `00`–`13` present | **CLOSED** 2026-07-29 | — | Present (earlier); Ready for Formal Architecture Approval |
| URI-GAP-002 | Runtime Provider packs incomplete | Form + Rule provider docs; DEF-PLT-006 | **CLOSED (partial)** 2026-07-29 | Platform | M1 providers documented; full set deferred |
| URI-GAP-003 | Manifest v1 not frozen | ADR-027; contracts | **CLOSED** 2026-07-29 | Runtime | Published |
| URI-GAP-004 | Tenant-context contract not frozen | ADR-026; contracts | **CLOSED** 2026-07-29 | Platform | Published |
| URI-GAP-005 | Insurance map ≠ Hub contracts | Insurance `12`; Hub `10` | **CLOSED** 2026-07-29 | Insurance + Hub | Aligned |
| URI-GAP-006 | Insurance audit `00` stale | Insurance `00` | TRACKED | Assurance | Re-baseline |
| URI-GAP-008 | Temporal domain vs Hub boundary | ADR-023 | **CLOSED** 2026-07-29 | (=OWN-017) | Closed |
| URI-GAP-011 | Hub Draft→Approved | Formal acceptance 2026-08-01 under Controlled Revision Expectation | **CLOSED** 2026-08-01 | Project Owner | [`controlled-revision-policy.md`](./controlled-revision-policy.md); Hub refinements via ADR |
| URI-GAP-012 | Claims repair/towing/… joint appendix | Hub `00`; Insurance `12` | BEFORE-PROD claims externals | Claims + Hub | Joint appendix |

---

## 9. Closed Summary (2026-07-29)

| ID | Status | Evidence |
|---|---|---|
| URI-TECH-001 | **CLOSED** | `architecture-freeze/adrs/` (46 files) |
| URI-GAP-011 | **CLOSED** 2026-08-01 | Accepted with Controlled Revision Expectation |
| URI-GAP-001 | **CLOSED** | `integration-hub/00`–`13` |
| URI-GAP-003/004 | **CLOSED** | ADR-027/026 + contracts |
| URI-OWN-001/002/003/008/010/015/017/018/019/020 | **CLOSED** | ADR-020…033 + source packs |
| URI-DUP-001/002/008 | **CLOSED** | ADR-020/022 |
| URI-API-001/004/005/006/013/015 | **CLOSED** | Contracts + Insurance `11`/`12` |
| URI-TERM-001/002/003/010 | **CLOSED** | Glossary + event-name-map + ADR-033/016 |
| URI-CTL-005/006 | **CLOSED** | DoD + ADR-031 |
| URI-GAP-002 | **CLOSED (partial)** | Form + Rule provider architecture docs |
| URI-GAP-005/008 | **CLOSED** | Insurance `12`; ADR-023 |
| URI-TECH-010 | **CLOSED** | Manifest schema |

**Still open (not architecture freeze blockers for M1):** BEFORE-PROD product/SLO/reporting items; URI-TECH-008 for multi-broker; TRACKED polish items. Lifecycle/status refinements are expected under Controlled Revision Policy (REV-001…006), not unresolved freeze defects.

---

## 10. Priority Backlog (remaining)

### Priority 0 / architecture Priority-1

**Complete** for Final Freeze Candidate (see traceability matrix).

### Before production

All BEFORE-PROD URI-* items, including URI-CTL-012 certification gates, IdP/KMS/SIEM, numeric SLOs, Reporting/Regulatory depth.

### Assurance hygiene

URI-GAP-006, URI-API-014, glossary polish (TERM-004/011/013), URI-OWN-016/021.

---

## 11. Change Rules

1. New unresolved items require an ID here before work proceeds past their gate.  
2. Closing requires owner sign-off, evidence link, and status **CLOSED**.  
3. Waiving BLOCKING requires Architecture Council exception with expiry.  
4. Do not move BLOCKING items into Deferred Capabilities to avoid governance.
