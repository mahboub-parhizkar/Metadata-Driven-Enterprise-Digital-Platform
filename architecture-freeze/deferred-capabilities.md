# Deferred Capabilities
Version: 1.3.0  
Status: Final Freeze Candidate — Ready for Formal Sign-off  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-005  
Owner: Enterprise Platform Architect  
Revision: DEF-PLT-005 certification vs marketplace clarified; no BLOCKING items hidden  
Freeze Pack Revision: 1.3.0  

---

## 1. Purpose

Capabilities **explicitly deferred** from Enterprise Platform Architecture v1.0 and Insurance Domain Architecture v1.0 (Status: Final Freeze Candidate).

Deferred means: not required for Architecture v1.0 freeze candidate; must not be invented ad hoc; promote only via governed baseline revision.

**Deferred ≠ unresolved.** Unresolved items stay in [`unresolved-items-register.md`](./unresolved-items-register.md). **No architecture BLOCKING item is hidden here.**

---

## 2. Insurance Domain — Deferred

| ID | Capability | Why deferred | Promotion trigger |
|---|---|---|---|
| DEF-INS-001 | Reinsurance | Explicit deferred context | Commercial treaty/facultative demand |
| DEF-INS-002 | Full salvage / advanced recoveries | Beyond first Claims slice | After FNOL→settlement baseline |
| DEF-INS-003 | Autonomous high-impact AI agents | Violates AI non-authority | Separate AI architecture approval |
| DEF-INS-004 | Multi-jurisdiction full regulatory certification | Pilot is controlled motor slice | Jurisdiction expansion |
| DEF-INS-005 | Internal general ledger | Billing exports; GL external | Finance mandate |
| DEF-INS-006 | Full partner/broker external API product | Out of catalogue Phase 1 | Partner channel program |
| DEF-INS-007 | Full fraud platform | Referral refs only | Dedicated fraud program |
| DEF-INS-008 | Advanced Commission dispute/clawback suite | Core commission first | After Statement baseline |
| DEF-INS-009 | Non-motor lines | Motor first (ADR-031) | Product-line ADR |
| DEF-INS-010 | Advanced market Bind Authority model | Not a separate Bind aggregate in v1.0 | Intermediary authority program |

---

## 3. Platform — Deferred

| ID | Capability | Why deferred | Promotion trigger |
|---|---|---|---|
| DEF-PLT-001 | Kubernetes / cluster orchestrator | Compose baseline (ADR-P-011) | Scale/ops ADR |
| DEF-PLT-002 | RabbitMQ primary/parallel | Kafka primary (ADR-004) | Explicit ADR |
| DEF-PLT-003 | MongoDB as default store | PostgreSQL default (ADR-002) | Per-service ADR |
| DEF-PLT-004 | Full package signing PKI | Hash integrity now (ADR-007/027) | Supply-chain policy |
| DEF-PLT-005 | Integration Hub connector **marketplace / full self-service SDK** | See §3.1 | Certification demand + Hub Phase 6 |
| DEF-PLT-006 | Complete Runtime Provider pack set | M1 = Form + Rule/Decision only | Each artifact type on critical path |
| DEF-PLT-007 | Enterprise search product deep integration | Search engine unresolved | Search product ADR |
| DEF-PLT-008 | Full AI platform at scale | Gateway pattern frozen (ADR-P-009) | AI architecture completion |
| DEF-PLT-009 | Multi-region active-active DR | Not first ops target | Continuity tier upgrade |
| DEF-PLT-010 | Dedicated deployments for all tenants | Shared-first | Entitlement demand |
| DEF-PLT-011 | Second business domain | Insurance first | Domain onboarding checklist |
| DEF-PLT-012 | Unrestricted low-code scripting | Governed metadata only | Never without principle change |
| DEF-PLT-013 | SCM-linked metadata as SoR | Studio/Runtime model preferred | Explicit ADR |
| DEF-PLT-014 | Full SIEM/SOAR suite | Principles frozen; product open (URI-TECH-012) | Security ops maturity |
| DEF-PLT-015 | Shadow/production dual-write connector rollout | Hub Phase-gated | After certification |

### 3.1 DEF-PLT-005 clarification (mandatory vs deferred)

| Layer | Status | Rule |
|---|---|---|
| **Minimum real-connector certification** | **Mandatory** before production real providers | Not deferred — gated by URI-CTL-012 / Hub Phase 4+ / ADR-019 |
| **Full marketplace / self-service connector SDK / broad certification environment** | **Deferred** (DEF-PLT-005 / DEF-HUB-001) | May wait for Phase 6 / commercial demand |

Do not treat DEF-PLT-005 as permission to skip minimum certification.

---

## 4. Integration Hub — Deferred (pack-specific)

| ID | Capability | Why deferred | Promotion trigger |
|---|---|---|---|
| DEF-HUB-001 | Full connector certification environment | Phase 4+ in Hub roadmap | Before real financial connectors (min cert still required) |
| DEF-HUB-002 | Broad claims-service network production | Ops exist as examples; URI-GAP-012 open | URI-GAP-012 + Claims phase |
| DEF-HUB-003 | Shared provider accounts as default | Exception-only | URI-TECH-016 + Security approval |
| DEF-HUB-004 | Unrestricted partner generic provider execution APIs | Restricted in Hub `10` | Never without principle change |

---

## 5. Product Studio — Deferred

| ID | Capability | Why deferred | Promotion trigger |
|---|---|---|---|
| DEF-STU-001 | Full designer set for every artifact type | Subset for first vertical | Artifact on critical path |
| DEF-STU-002 | Advanced CRDT collaboration | Basic collab sufficient | Concurrent authoring pain |
| DEF-STU-003 | Production-side-effect previews | Forbidden | Permanently disallowed |
| DEF-STU-004 | Tenant-specific source forks | Forbidden | Permanently disallowed |
| DEF-STU-005 | Studio-owned live connector resilience SoR | Conflicts with Hub (ADR-022) | Permanently disallowed |

---

## 6. Metadata Runtime — Deferred / Disallowed

| ID | Capability | Why deferred | Promotion trigger |
|---|---|---|---|
| DEF-MRT-001 | Complex overlays beyond agreed dims | Keep first key set small | Overlay ADR |
| DEF-MRT-002 | Hot package mutation | Violates immutability | Permanently disallowed |
| DEF-MRT-003 | Rebuild on promote | Violates promotion principle | Permanently disallowed |
| DEF-MRT-004 | Draft fallback on cache/store failure | Violates plane separation | Permanently disallowed |
| DEF-MRT-005 | Hub connector execution inside Runtime | Hub owns execution | Permanently disallowed |

---

## 7. Permanently Disallowed

1. Runtime reading Studio drafts.  
2. Channels or Hub owning domain invariants/aggregates.  
3. Cross-service direct database access.  
4. AI writing domain databases or owning domain decisions.  
5. Unrestricted low-code scripts in production.  
6. Provider SDK embedded in domain services.  
7. Tenant-specific source-code forks.  
8. Silent last-write-wins on critical aggregates.  
9. Undefined “latest” metadata resolution.  
10. Temporal or Hub becoming business system of record.  
11. Studio holding live connector credentials or resilience SoR.  
12. Hub writing domain tables directly.  
13. Inbound callbacks mutating Payment/Claim aggregates without domain command.

---

## 8. Promotion Process

1. Open ADR with business trigger, risk, affected packs.  
2. Update this register (Promoted; baseline bump).  
3. Update decision register and unresolved items if new gaps appear.  
4. Architecture Council approval for baseline revision.  
5. Update delivery roadmaps that absorb the capability.

---

## 9. Relationship to Unresolved Items

Deferred = out of scope by choice.  
Unresolved = in-scope gaps/conflicts that must close or be waived.  
**Do not reclassify BLOCKING unresolved items as deferred to bypass gates.**

Closed architecture remediations (OWN/API/TERM Priority-0/1) remain in the unresolved register as **CLOSED**, not moved here.
