# Cross-Pack Consistency Audit
Version: 1.0.0  
Status: Complete — Freeze Input (historical)  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-007  
Owner: Enterprise Architecture Assurance Lead  
Note: Final readiness verdict is in [`final-cross-pack-consistency-audit.md`](./final-cross-pack-consistency-audit.md) — see **Final Re-Audit Addendum (2026-07-29)** at end of this file. Original §§1–15 preserved.  

---

## 1. Purpose

This audit satisfies the pre-freeze requirement stated in:

- `integration-hub/13-integration-hub-delivery-roadmap.md` §§143–144  
- `architecture-freeze/unresolved-items-register.md` URI-GAP-011  

It reviews **all six architecture packs** for consistency before Architecture v1.0 Implementation Baseline is treated as freeze-complete:

| Pack | Path |
|---|---|
| Foundation | `foundation/` |
| Enterprise Architecture | `architecture/` |
| Product Studio | `product-studio/` |
| Metadata Runtime | `metadata-runtime/` |
| Integration Hub | `integration-hub/` |
| Insurance Domain | `insurance-domain/` |

Audit dimensions:

1. Conflicting ownership between bounded contexts / packs  
2. Duplicated capabilities  
3. Missing APIs or events  
4. Inconsistent terminology  
5. Unresolved technology decisions  
6. Incomplete security, audit, data, or testing controls  
7. Gaps between Product Studio, Metadata Runtime, Integration Hub, and insurance services  

---

## 2. Audit Verdict

| Field | Result |
|---|---|
| Audit status | **Complete** |
| Architecture v1.0 freeze readiness | **Conditional Pass** |
| Meaning | Baseline may remain **Implementation Baseline v1.0** with residual BLOCKING items gated; **full unconditional freeze** requires Priority-0 closures below |
| Packs aligned enough to start controlled implementation | **Yes** (simulators / Studio / Runtime / Hub skeleton / Proposal–Quote stubs) |
| Packs aligned enough for real connectors + full insurance lifecycle coding | **No** until Priority-1 BLOCKING items close |

### Scorecard

| Dimension | Result | BLOCKING open |
|---|---|---|
| Ownership | Conditional | Promotion/publication SoR; Studio↔Hub resilience; Payment allocation language; PolicyIssuanceRequested |
| Duplication | Conditional | Dual promotion/registry; Mapping handoff |
| APIs / events | Conditional | Shared envelope/error; Studio↔Runtime; Studio↔Hub; insurance↔Hub; catalogue gaps |
| Terminology | Conditional | Metadata Service vs Runtime; Package/Provider/Connector; event names |
| Technology decisions | Conditional | ADR files missing; Flyway/Liquibase; IdP; tenancy model |
| Security / audit / data / test | Conditional | Shared DoD; pilot scope; product choices BEFORE-PROD |
| Cross-pack handoffs | Conditional | Hub pack present; insurance map lagging; Hub Review still open |

---

## 3. What Is Consistently Aligned (ACCEPT)

These agreements hold across packs and **do not require redesign** before freeze:

| # | Agreement | Evidence packs |
|---|---|---|
| A1 | Drafts owned by Product Studio; runtime never reads drafts | Studio, Runtime, Hub, Insurance, Freeze |
| A2 | Published packages immutable; resolution by exact key; never “latest” | Runtime, Studio, Architecture, Foundation |
| A3 | Domains own business aggregates; Hub does not | Hub `00`, Insurance `12`, Architecture |
| A4 | Identity principals ≠ Party / Business Person | Foundation, Architecture, Insurance |
| A5 | REST + Kafka + Temporal communication spine | Architecture, all packs |
| A6 | Temporal coordinates; does not own business SoR | Foundation, Architecture, Insurance, Hub |
| A7 | External provider I/O through Integration Hub | Hub, Insurance, Architecture, ADR-008 |
| A8 | Connector Definition/Version/Instance owned by Hub | Hub `04`, Runtime `13` §67, Architecture |
| A9 | Canonical Integration Operations owned by Hub | Hub `02`/`03`, Insurance `12` |
| A10 | Notification owns delivery intent; Hub owns email/SMS transport | Architecture, Hub, Insurance `12` |
| A11 | Claims owns claim lifecycle; Payment executes authorized payments | Insurance `08`/`09` |
| A12 | Billing ≠ Payment ≠ Collections ≠ Commission (Insurance pack) | Insurance `02`/`09` |
| A13 | Hub never writes domain tables | Hub `00`/`06`, Insurance `12` |
| A14 | Studio does not depend on / become required for runtime continuity | Studio, Runtime, Architecture |
| A15 | Hub does not depend on Studio draft state | Hub `13` |
| A16 | Runtime may resolve published refs; Hub executes connectors | Hub `00` §3.4, Runtime |

---

## 4. Ownership Conflicts

| Audit ID | Freeze ID | Finding | Packs | Severity | Disposition |
|---|---|---|---|---|---|
| CPA-OWN-01 | URI-OWN-001 / DUP-001 | Promotion SoR dual-claimed (Studio Promotion Service vs Runtime Promotion Management) | Studio `07`, Runtime `02`/`09` | **Critical** | **ADR** — Runtime owns promotion eligibility; Studio requests only |
| CPA-OWN-02 | URI-OWN-002 / DUP-002 | Package/publication registry dual authority | Studio `07` §§22–24, Runtime `02` §14, Arch `02` §67 | **Critical** | **ADR** — Runtime Package Registry SoR |
| CPA-OWN-03 | URI-OWN-010 | Foundation sequence saves drafts to Metadata Service | Foundation `07` §9.3 vs Studio ownership | High | **FIX** foundation sequence |
| CPA-OWN-04 | URI-OWN-015 | Studio Connector Configuration includes timeout/retry; Hub forbids Studio-owned retry rules | Studio `13` §68, Hub `00` §103 | **Critical** | **FIX** — Studio references Hub policy IDs only |
| CPA-OWN-05 | URI-OWN-003 | `PolicyIssuanceRequested` dual-listed under Proposal and Policy | Insurance `11` §§69–70 | **Critical** | **FIX** — single owner = Policy (Proposal emits QuoteAccepted/Converted only) |
| CPA-OWN-06 | URI-OWN-008 | Policy→Billing obligation trigger (event vs command) unset | Insurance `02` §50 | **Critical** | **ADR** |
| CPA-OWN-07 | URI-OWN-004/005 | Vision hedges UW and Cancellation ownership | Insurance `01` §36 vs `02` | Medium | **FIX** vision to match `02` |
| CPA-OWN-08 | URI-OWN-017 | Domain Temporal vs Hub Temporal queue/namespace ownership unset | Hub `01`/`07`, ADR-005 | Medium | **ADR** Temporal multi-owner |
| CPA-OWN-09 | **NEW** URI-OWN-018 | Payment **allocation** owned by Payment (Insurance) but Architecture Billing and Foundation narratives still claim allocation | Insurance `09`, Arch `02` §46, Foundation `02` | **Critical** | **FIX** Arch/Foundation to match Insurance |
| CPA-OWN-10 | **NEW** URI-OWN-019 | Architecture pack Insurance contexts omit separate **Payment** context | Arch `02` Part V vs Insurance `02` | High | **FIX** Architecture Payment context |
| CPA-OWN-11 | **NEW** URI-OWN-020 | Architecture `01` §23.1 says platform owns document business association/metadata; Insurance Document owns evidence | Arch `01`, Insurance `02` §39, Foundation `07` | High | **FIX** Arch to 3-layer document model |
| CPA-OWN-12 | URI-OWN-016 | Runtime Provider Registry vs Hub Connector Registry naming collision | Runtime `06`, Hub `04` | Medium | **FIX** glossary (concepts already distinct) |

### Freeze-ready ownership matrix (canonical)

| Concern | Authoritative owner |
|---|---|
| Draft / revision / review | Product Studio |
| Immutable package bytes | Object storage |
| Package metadata + promotion eligibility | **Metadata Runtime** |
| Activation + resolution | Metadata Runtime |
| Metadata engine providers (Form/Rule/Decision…) | Metadata Runtime Provider Registry |
| External connectors / mappings / routing / resilience / canonical ops | **Integration Hub** |
| Policy / Claim / Billing / Payment / Party / Insurance Document evidence | Owning insurance context |
| Payment allocation | **Payment** (not Billing) |
| Identity principals | Identity Platform |
| Document rendering | Document Service |
| Notification delivery SoR | Notification Service |
| Email/SMS/signature provider transport | Integration Hub |
| Workflow history | Temporal (coordination only) |
| Business state transitions | Owning domain via REST |

---

## 5. Duplicated Capabilities

| Audit ID | Freeze ID | Finding | Disposition |
|---|---|---|---|
| CPA-DUP-01 | URI-DUP-001/002 | Dual promotion APIs and package catalogues | ADR + remove competing SoR writes |
| CPA-DUP-02 | URI-DUP-003 | Studio + Runtime metadata provider registration | Sync contract BEFORE-PROD |
| CPA-DUP-03 | URI-DUP-008 / API-015 | Studio Mapping Designer vs Hub Mapping Runtime | ADR handoff: Studio publishes; Hub executes |
| CPA-DUP-04 | URI-DUP-009 | Edge API Gateway vs Hub Inbound/Callback Gateway | Glossary qualify |
| CPA-DUP-05 | URI-DUP-010 | Notification vs Hub SendEmail/Sms | **ACCEPT** intentional split |
| CPA-DUP-06 | **NEW** URI-DUP-011 | Notification “provider routing/retry” vs Hub connector resilience | **FIX** — channel policy vs connector resilience |
| CPA-DUP-07 | **NEW** URI-OWN-021 | Runtime lists Mapping Runtime among Runtime Providers while Hub owns Mapping Runtime | **FIX** — Hub module, not Metadata Provider Registry entry |

---

## 6. Missing or Divergent APIs and Events

### 6.1 Critical event-name conflicts

| Meaning | Foundation | Studio | Runtime | Canonical (freeze) |
|---|---|---|---|---|
| Publication requested | `ArtifactPublicationRequested.v1` | `ArtifactPublicationRequested` | — | `ArtifactPublicationRequested` |
| Package registered | — | (implied via publish) | `PackageRegistered` | `PackageRegistered` |
| Package promoted | `MetadataArtifactPromoted.v1` | `ArtifactPackagePromoted` | `PackagePromoted` | **`PackagePromoted`** |
| Activation effective | `MetadataArtifactActivated.v1` | `ArtifactActivated` | `ActivationStarted` | **`ActivationStarted`** |
| Package revoked | `MetadataArtifactRetired` | `ArtifactPackageRevoked` | `PackageRevoked` | **`PackageRevoked`** |

### 6.2 Hub ↔ Insurance contract divergence

| Concern | Hub `10` (canonical) | Insurance `12` | Action |
|---|---|---|---|
| Connector paths | `/connector-instances`, `/connector-definitions` | `/connectors` | Rewrite insurance `12` |
| Operation events | `IntegrationOperationCreated`… | `IntegrationOperationAccepted` | Projection map or rename |
| Connector events | `ConnectorInstanceActivated`… | `ConnectorActivated`… | Adopt Hub names |
| Status enum | Rich Hub lifecycle | Simplified ACCEPTED/IN_PROGRESS… | Publish projection table |
| First-slice ops | VerifyVehicle-centered | Includes `QueryServiceStatus` | Align slices |

### 6.3 Missing shared / catalogue contracts

| Missing artifact | Freeze ID | Gate |
|---|---|---|
| Platform glossary | URI-TERM-* / new CPA-GLO-01 | **BLOCKING** |
| Shared event envelope v1 | URI-API-005 | **BLOCKING** |
| Shared error / Problem Details v1 | URI-API-006 | **BLOCKING** |
| Studio→Runtime package registration OpenAPI | URI-API-004 | **BLOCKING** |
| Studio→Hub mapping/connector OpenAPI | URI-API-015 | **BLOCKING** |
| Insurance Documents Part VII APIs | URI-API-001 | **BLOCKING** |
| Insurance Reporting APIs/events | URI-API-002 | BEFORE-PROD |
| Regulatory Evidence Part VII APIs | URI-API-003 | BEFORE-PROD |
| Audit Service platform API pack | URI-API-007 | BEFORE-PROD |
| Hub status↔Insurance status projection | URI-API-013 companion | **BLOCKING** real connectors |

### 6.4 Error / envelope shape conflict

| Pack | Shape |
|---|---|
| Runtime / Studio / Hub | Problem Details-like; Runtime `errorCode` vs Hub/Studio `code` |
| Insurance | Nested `{ error: { code, message, category }, meta }` |
| Events | Architecture `payload`+`producer`; Hub `payload`+`classification`; Insurance `data`+`eventNamespace`+`actor` |

**Canonical freeze recommendation:** RFC7807 Problem Details + `errorCode`, `correlationId`, `retryable`, `fieldErrors`; event envelope with `payload` (not `data`) + optional `eventNamespace`, `actor`, `effectiveAt`.

---

## 7. Terminology Conflicts and Canonical Glossary

| Term | Conflict | Canonical freeze sense |
|---|---|---|
| Metadata Service / Metadata Runtime | Architecture/Studio/Foundation vs Runtime/Hub/Freeze | **Metadata Runtime** |
| Package | Metadata Package vs Coverage Package vs Evidence Package | Qualify always: **MetadataPackage** / **CoveragePackage** / **EvidencePackage** |
| Activation | Runtime eligibility vs Hub activate vs PolicyActivated | Qualify: **MetadataActivation** / **ConnectorActivation** / **PolicyActivation** |
| Provider | RuntimeProvider (engine) vs IntegrationProvider (external) | **RuntimeProvider** / **IntegrationProvider** |
| Connector | Bare “connector” vs Definition/Version/Instance | Hub triad only |
| Adapter | Hexagonal adapter vs connector implementation | Always qualify |
| Gateway | Edge API Gateway vs Hub Inbound/Callback vs AI Gateway | Always qualify |
| Artifact | Studio design-time vs MappingArtifact | Qualify |
| Bind / Binding | MappingBinding vs insurance binding contract | Qualify |
| Payments / Payment | Capability vs context | Context name = **Payment** |

---

## 8. Unresolved Technology Decisions

| Item | Freeze ID | Gate |
|---|---|---|
| ADR files not materialized | URI-TECH-001 | **BLOCKING** governance |
| Flyway vs Liquibase | URI-TECH-002 | Before first migrate PR |
| Object storage product | URI-TECH-003 | BEFORE-PROD |
| IdP product | URI-TECH-004 | BEFORE-PROD |
| Search engine | URI-TECH-005 | Before search feature |
| Package signing policy | URI-TECH-006 | BEFORE-PROD |
| Schema registry product | URI-TECH-007 | BEFORE multi-team schema |
| Broker vs insurer tenancy | URI-TECH-008 | **BLOCKING** multi-broker pilot |
| Manifest JSON Schema v1 | URI-TECH-010 | **BLOCKING** |
| KMS / SIEM | URI-TECH-011/012 | BEFORE-PROD |
| Shared provider account exception | URI-TECH-016 | BEFORE-PROD |

**Required ADRs from this audit:**

1. Metadata Lifecycle SoR (drafts / package registry / promotion / activation)  
2. Integration Design-Time Handoff (Studio → Hub mapping/connector/resilience)  
3. Temporal Multi-Owner Runtime (domain vs Hub namespaces/queues)  
4. Platform Event Catalogue + Envelope v1  
5. Platform Error Contract v1  

---

## 9. Security, Audit, Data, Testing Controls

| Area | Assessment | Gap |
|---|---|---|
| Security principles | Strong across packs | IdP/KMS/SIEM product choices open |
| Hub security model | Strong (`09`) | Certification Phase-gated |
| Audit vs logging | Accepted conceptually | Audit Service API pack missing |
| Data ownership | Strong in Insurance/Runtime | Architecture Payment/document language lag |
| Test strategies | Present in Studio/Runtime/Hub/Insurance | No shared cross-pack DoD artifact (URI-CTL-005) |
| Pilot scope | Divergent | Vision vs roadmap vs catalogue Phase 1 (URI-CTL-006) |
| Hub fitness functions | Specified | Not yet automated (URI-CTL-011) |

---

## 10. Cross-Pack Handoff Gaps

```text
Product Studio  --publish/register-->  Metadata Runtime  --resolve-->  Runtime Providers
       |                                      |
       | design-time mapping/connector refs   |
       +----------> Integration Hub <---------+ (optional published policy refs)
                         |
                         v
                   Insurance Domains (canonical ops, never provider SDKs)
```

| Handoff | Status |
|---|---|
| Studio → Runtime package register/activate | Narrated; OpenAPI not frozen |
| Studio → Hub mapping/connector | Narrated; SoR conflict on resilience; OpenAPI missing |
| Runtime → Domain resolution evidence | Described; manifest/headers not frozen |
| Hub → Domain result/events | Hub catalogue strong; Insurance map outdated |
| Domain → Hub operation submit | Hub `POST /operations` clear; insurance consumers need status projection |
| Foundation ↔ all packs | Several stale sequences/names |

---

## 11. Recommended Remediation Plan

### Priority 0 — Unconditional freeze hygiene (governance sprint)

1. Materialize ADR-001…014 + new ADRs from §8  
2. Publish glossary (canonical names in §7)  
3. Publish event envelope v1 + error contract v1  
4. Publish event-name map (Foundation/Studio/Runtime aliases → canonical)  
5. Close promotion/publication SoR (CPA-OWN-01/02)  
6. Align pilot/M1 scope (URI-CTL-006)  
7. Fix Foundation draft-save sequence (CPA-OWN-03)  
8. Fix Architecture Payment allocation + add Payment context (CPA-OWN-09/10)  
9. Fix Architecture document ownership wording (CPA-OWN-11)  

### Priority 1 — Before real connectors / broad insurance coding

1. Align insurance `12` to Hub `10` (paths, events, status projection)  
2. Resolve Studio↔Hub resilience + mapping handoff  
3. Studio↔Runtime and Studio↔Hub OpenAPI contracts  
4. `PolicyIssuanceRequested` single owner  
5. Policy→Billing trigger ADR  
6. Insurance Documents Part VII APIs  
7. Runtime Provider packs for Form + Rule/Decision  
8. Shared cross-pack contract test DoD  
9. Hub pack Draft → Review → Approved  

### Priority 2 — Before production

BEFORE-PROD URI-* items (IdP, KMS, certification, reporting/regulatory catalogues, numeric SLOs).

---

## 12. Freeze Decision from This Audit

| Decision | Outcome |
|---|---|
| Proceed with **Enterprise Platform Architecture v1.0** / **Insurance Domain Architecture v1.0** as **Implementation Baseline**? | **Yes — Conditional** |
| Treat Hub pack absence as closed? | **Yes** (URI-GAP-011 content audit complete; formal Hub Approve still open) |
| Allow Phase 0 / simulators / Studio / Runtime bootstrap? | **Yes** |
| Allow real provider connectors? | **No** until Priority-1 Hub↔Insurance alignment |
| Allow full Policy/Billing/Claims production coding? | **No** until listed BLOCKING ownership/API items close |
| URI-GAP-011 disposition | **Partially closed** — consistency audit complete; Hub Review/Approve remains |

---

## 13. Traceability to Freeze Registers

This audit:

- confirms existing URI-* items in `unresolved-items-register.md`  
- adds URI-OWN-018, URI-OWN-019, URI-OWN-020, URI-OWN-021, URI-DUP-011  
- feeds `architecture-freeze-summary.md` and `architecture-approval-checklist.md` revision 1.2.0  

---

## 14. Approval of Audit

| Role | Decision | Date | Evidence |
|---|---|---|---|
| Enterprise Architecture Assurance Lead | | | |
| Enterprise Platform Architect | | | |
| Product Studio Architect | | | |
| Metadata Runtime Architect | | | |
| Integration Hub Architect | | | |
| Insurance Domain Architect | | | |
| Architecture Council Chair | | | |

---

## 15. References

- All six architecture packs (headers Version 1.0.0 Draft unless noted)  
- `architecture-freeze/*` v1.1.0  
- Hub freeze criteria: `integration-hub/13` §§143–144  

---

## Final Re-Audit Addendum (2026-07-29)

> **This section does not erase §§1–15 above.** The original Conditional Pass evidence remains the historical audit record (`ARCH-FREEZE-007` v1.0.0).

| Field | Value |
|---|---|
| Addendum date | 2026-07-29 |
| Freeze pack revision | **1.3.0** |
| Superseding verdict document | [`final-cross-pack-consistency-audit.md`](./final-cross-pack-consistency-audit.md) (`ARCH-FREEZE-009`) |
| Traceability | [`remediation-traceability-matrix.md`](./remediation-traceability-matrix.md) |
| Final report | [`final-architecture-freeze-report.md`](./final-architecture-freeze-report.md) |

### Addendum outcome

| Prior (this document §2) | After remediation |
|---|---|
| Conditional Pass | **Pass** (architecture-level blockers closed) |
| Priority-0 BLOCKING open | **Closed** |
| ADR files missing | **46 ADRs materialized** under `architecture-freeze/adrs/` |
| Shared contracts missing | **Published** under `architecture-freeze/contracts/` |
| Architecture status | **Final Freeze Candidate — Ready for Formal Sign-off** |

All **20** re-audit dimensions and residual BEFORE-PROD notes live in the final audit document. Do not treat this original Conditional Pass scorecard as the current readiness verdict.
