# Remediation Traceability Matrix
Version: 1.3.0  
Status: Final Freeze Candidate — Ready for Formal Sign-off  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-008  
Owner: Enterprise Architecture Assurance Lead  
Freeze Pack Revision: 1.3.0  

---

## 1. Purpose

Maps closed Priority-0 and architecture-level Priority-1 findings from the Cross-Pack Consistency Audit (`ARCH-FREEZE-007`) to canonical decisions, ADRs/contracts, source corrections, and validation. Companion: [`final-cross-pack-consistency-audit.md`](./final-cross-pack-consistency-audit.md), [`final-architecture-freeze-report.md`](./final-architecture-freeze-report.md).

**Closure rule:** CLOSED only with source correction (or explicit N/A with ADR/contract evidence), evidence link, and validation.

---

## 2. Legend

| Field | Meaning |
|---|---|
| Final Status | **CLOSED** = architecture remediation complete |
| Residual Risk | Remaining BEFORE-PROD / TRACKED / deferred; not architecture blockers |

---

## 3. Priority-0 Closures

| Finding ID | Description | Sources | Canonical Decision | ADR/Contract | Files Modified (summary) | Validation | Final Status | Residual Risk |
|---|---|---|---|---|---|---|---|---|
| URI-TECH-001 | ADR markdown files missing | Insurance `16`; Hub decision lists; register | Materialize ADR-P-001…013, ADR-001…033 under `architecture-freeze/adrs/` | All `adrs/*.md`; register links | 46 ADR files created; `architecture-decision-register.md` | File inventory = 46 Accepted ADRs | **CLOSED** 2026-07-29 | None for governance materialization |
| URI-TERM-001 | “Metadata Service” vs “Metadata Runtime” | Arch/Foundation/Studio vs Runtime pack | Canonical name = **Metadata Runtime** | ADR-033; `canonical-glossary.md` | Arch/Foundation patches; glossary | Glossary + ADR-033 Accepted | **CLOSED** 2026-07-29 | Editorial sweep of residual aliases TRACKED |
| URI-TERM-002 | Divergent publication/activation event names | Studio/Runtime/Foundation | Canonical names via event-name map | `event-name-map.md`; ADR-024 | Glossary + event map | Map lists Canonical vs Alias | **CLOSED** 2026-07-29 | Pack-text alias scrub TRACKED |
| URI-TERM-003 | “Package” overloaded | Insurance `04`/`13`; Runtime `03` | Qualify: MetadataPackage / CoveragePackage / EvidencePackage | `canonical-glossary.md` | Glossary | Qualified terms published | **CLOSED** 2026-07-29 | None architecture-level |
| URI-TERM-010 | Connector vs Definition/Version/Instance | Hub `04`; Insurance `12` | Adopt Hub triad | ADR-016; glossary; Insurance `12` | Hub + Insurance alignment | Insurance uses Hub terms | **CLOSED** 2026-07-29 | Status-enum projection TRACKED (URI-TERM-012) |
| URI-API-005 | Shared event envelope + catalogue missing | Insurance `00`; Hub local envelopes | Shared envelope v1 + event-name map | ADR-024; `contracts/shared-event-envelope-v1.*`; `event-name-map.md` | Contracts + ADRs | Schema + narrative published | **CLOSED** 2026-07-29 | Consumer migration TRACKED |
| URI-API-006 | Shared error contract missing | Insurance nested error; Hub/Studio `code` | RFC7807 Problem Details + `errorCode` | ADR-025; `contracts/shared-error-contract-v1.*` | Contracts + ADRs | Schema published | **CLOSED** 2026-07-29 | Pack error-shape scrub TRACKED |
| URI-GAP-003 | Manifest v1 + evidence headers not frozen | Runtime; Insurance P0 | Metadata Manifest v1 | ADR-027; `contracts/metadata-manifest-v1.*` | Contracts | Schema + narrative | **CLOSED** 2026-07-29 | Signing product BEFORE-PROD (URI-TECH-006) |
| URI-GAP-004 | Tenant-context contract not frozen | Insurance P0; ADR-009 | Tenant Context Contract v1 | ADR-026; `contracts/tenant-context-contract-v1.md` | Contract + ADR | Contract published | **CLOSED** 2026-07-29 | Broker/insurer tenancy URI-TECH-008 BEFORE multi-broker |
| URI-OWN-001 | Promotion SoR dual-claimed | Studio `07`/`10`; Runtime `02`/`10` | Runtime owns promotion eligibility; Studio requests only | ADR-020; ADR-021 | Studio `07`/`13`; Runtime; ownership matrix | Dual SoR direction removed | **CLOSED** 2026-07-29 | Deployable service packaging refine |
| URI-OWN-002 | Publication registry authority ambiguous | Studio `07`; Runtime Package Registry | Runtime Package Registry is SoR | ADR-020; ADR-007 | Studio/Runtime patches | Studio queries Runtime | **CLOSED** 2026-07-29 | None architecture-level |
| URI-DUP-001 | Dual promotion APIs/state | Studio + Runtime | Single eligibility SoR = Runtime | ADR-020 | Studio/Runtime | Same as OWN-001 | **CLOSED** 2026-07-29 | API surface cleanup TRACKED |
| URI-DUP-002 | Dual package catalogues | Studio + Runtime | Studio does not host competing catalogue | ADR-020; ADR-021 | Studio/Runtime | Same as OWN-002 | **CLOSED** 2026-07-29 | None architecture-level |
| URI-OWN-018 / CPA-OWN-09 | Payment allocation claimed by Billing in Arch/Foundation | Insurance `09` vs Arch `02` / Foundation | **Payment owns allocation** | ADR-029 | Arch `02`; Foundation ownership docs | Language matches Insurance | **CLOSED** 2026-07-29 | None |
| URI-OWN-010 | Foundation Studio→Metadata draft-save sequence | Foundation `07` §9.3 | Drafts stay in Studio only | ADR-006; ADR-020; ADR-033 | Foundation `07` | Sequence corrected | **CLOSED** 2026-07-29 | None |
| URI-CTL-006 | Pilot scope drift across vision/roadmap/catalogue | Insurance `01`/`16`/`11` | Canonical M1 = Motor Proposal/Quote + Form/Rule + Hub simulator | ADR-031 | Insurance vision/roadmap/catalogue | Single M1 definition | **CLOSED** 2026-07-29 | Wider phases remain gated |
| URI-GAP-001 | Integration Hub pack missing | Freeze v1.0 | Pack `00`–`13` present | ADR-008; ADR-P-013 | `integration-hub/*` | Pack present; Ready for Formal Architecture Approval | **CLOSED** 2026-07-29 | Formal Hub Approve = human sign-off |

---

## 4. Priority-1 Architecture Closures

| Finding ID | Description | Sources | Canonical Decision | ADR/Contract | Files Modified (summary) | Validation | Final Status | Residual Risk |
|---|---|---|---|---|---|---|---|---|
| URI-OWN-015 | Studio connector timeout/retry vs Hub resilience SoR | Studio `13`; Hub `00` | Hub owns live resilience; Studio references policy IDs only | ADR-022 | Studio `13`; Hub alignment | Studio disallows live SoR | **CLOSED** 2026-07-29 | UI detail TRACKED |
| URI-DUP-008 | Studio Mapping Designer vs Hub Mapping Runtime | Studio; Hub `05` | Studio publishes design; Hub executes | ADR-022; `studio-hub-handoff-v1` | Studio/Hub; contracts | Handoff OpenAPI published | **CLOSED** 2026-07-29 | None architecture-level |
| URI-API-015 | Studio↔Hub OpenAPI missing | Hub gates; Studio roadmap | Frozen handoff contract | ADR-022; `contracts/studio-hub-handoff-v1.*` | Contracts | OpenAPI + narrative | **CLOSED** 2026-07-29 | Implementation binding TRACKED |
| URI-API-004 | Studio→Runtime package registration not frozen | Studio `07`/`10`; Runtime `10` | Frozen handoff | ADR-021; `contracts/studio-runtime-handoff-v1.*` | Contracts; Studio promotion | OpenAPI + narrative | **CLOSED** 2026-07-29 | None architecture-level |
| URI-GAP-005 | Insurance integration map ≠ Hub contracts | Insurance `12` vs Hub `10` | Hub `10` canonical; Insurance binds | ADR-015…019; Insurance `12` | Insurance `12`; Hub docs | Paths/events aligned to Hub | **CLOSED** 2026-07-29 | Claims externals appendix URI-GAP-012 BEFORE-PROD |
| URI-API-013 | Insurance paths/events diverge from Hub | Insurance `12`; Hub `10` | Adopt Hub paths/events; projection table for status | ADR-015; ADR-016; event-name-map | Insurance `12` | Catalogue aligned | **CLOSED** 2026-07-29 | Intra-Hub AttemptCreated vs Started TRACKED (URI-API-014) |
| URI-OWN-003 | `PolicyIssuanceRequested` dual-listed | Insurance `11` | Single owner = **Policy**; Proposal emits QuoteAccepted/Converted | ADR-030 | Insurance `11` | Single catalogue owner | **CLOSED** 2026-07-29 | None |
| URI-OWN-008 | Policy→Billing trigger unset | Insurance `02` | Kafka fact `PolicyIssued` → Billing creates obligation | ADR-028 | Insurance ownership docs | Event-driven ownership clear | **CLOSED** 2026-07-29 | Additional billable events catalogue TRACKED |
| URI-API-001 | Insurance Documents Part VII incomplete | Insurance `11` | Design-level Documents catalogue under ADR-032 layers | ADR-032; Insurance `11` Part VII | Insurance `11` | Documents APIs listed | **CLOSED** 2026-07-29 | Reporting/Regulatory depth BEFORE-PROD (URI-API-002/003) |
| URI-GAP-002 | Runtime Provider packs incomplete | Insurance `00`; Runtime `06` | Form + Rule/Decision architecture docs for first vertical; full set deferred | `providers/form-provider-architecture.md`; `providers/rule-decision-provider-architecture.md`; DEF-PLT-006 | Provider docs created | Partial architecture close for M1 | **CLOSED (partial)** 2026-07-29 | Full provider pack set = DEF-PLT-006 |
| URI-CTL-005 | Cross-pack contract test DoD missing | Studio/Runtime/Hub/Insurance test packs | Shared DoD published | `shared-contract-test-definition-of-done.md` | Freeze artifact | DoD gates defined | **CLOSED** 2026-07-29 | CI automation TRACKED (URI-CTL-011) |
| URI-OWN-017 / URI-GAP-008 | Domain vs Hub Temporal ownership | Hub `07`; ADR-005 | Distinct namespaces/queues/IDs | ADR-023 | Hub/ADR | Multi-owner rules Accepted | **CLOSED** 2026-07-29 | Ops runbook detail TRACKED |
| URI-OWN-020 / CPA-OWN-11 | Document association ownership conflict | Arch `01` vs Insurance Document | Three-layer model | ADR-032 | Arch `01`; Insurance | Layers consistent | **CLOSED** 2026-07-29 | None |
| URI-OWN-019 / CPA-OWN-10 | Architecture omits Payment context | Arch `02` vs Insurance `02` | Payment context present; allocation = Payment | ADR-029; Arch `02` | Architecture pack | Payment context visible | **CLOSED** 2026-07-29 | None |
| CPA-OWN-01…12 | Ownership audit items | Cross-pack audit §4 | See matrix rows OWN-* / ADR-020…033 | ADR-020…033 | Source packs + freeze | All Critical CPA-OWN closed | **CLOSED** 2026-07-29 | Medium TRACKED items remain where noted |
| ADR-015…033 series | Hub + lifecycle + contracts + domain ownership ADRs | Audit §8 / Priority-0–1 | Accepted decisions materialized | `adrs/ADR-015`…`ADR-033` | ADR files | Status Accepted | **CLOSED** 2026-07-29 | Product ADRs BEFORE-PROD |

---

## 5. Hub Formal Status (not a finding close)

| Item | Status | Note |
|---|---|---|
| URI-GAP-011 | **CLOSED for audit; formal Approve open** | Hub pack status: **Ready for Formal Architecture Approval** — not Approved until human sign-off |
| DEF-PLT-005 | Deferred (marketplace) | Minimum certification remains mandatory before real connectors (see deferred-capabilities) |

---

## 6. Explicitly Not Closed (still open gates)

| ID | Gate | Reason retained |
|---|---|---|
| URI-TECH-002 | Before first migrate PR | Flyway vs Liquibase product |
| URI-TECH-003/004/011/012 | BEFORE-PROD | Object store / IdP / KMS / SIEM products |
| URI-TECH-008 | BLOCKING multi-broker pilot | Broker vs insurer tenancy detail |
| URI-API-002/003/007 | BEFORE-PROD | Reporting / Regulatory / Audit API depth |
| URI-CTL-001…004, 012 | BEFORE-PROD | Control instances, numeric SLOs, certification gates |
| URI-GAP-012 | BEFORE-PROD claims externals | Joint Claims↔Hub appendix |
| URI-DUP-003/004 | BEFORE-PROD | Provider/schema registry sync |

These are **not** architecture-level blockers for Final Freeze Candidate sign-off of controlled M1 scope.

---

## 7. References

- [`unresolved-items-register.md`](./unresolved-items-register.md)
- [`architecture-decision-register.md`](./architecture-decision-register.md)
- [`final-cross-pack-consistency-audit.md`](./final-cross-pack-consistency-audit.md)
- [`cross-pack-consistency-audit.md`](./cross-pack-consistency-audit.md) (original evidence)
