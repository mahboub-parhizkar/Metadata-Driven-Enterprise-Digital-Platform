# Controlled Revision Policy
Version: 1.0.0  
Status: In Force  
Last Updated: 2026-08-01  
Document ID: ARCH-FREEZE-013  
Owner: Enterprise Platform Architect  
Effective with: Architecture v1.0 — Accepted with Controlled Revision Expectation  

---

## 1. Purpose

This policy records that Architecture v1.0 is **formally accepted** while explicitly expecting future refinement of detailed domain lifecycle and status models.

It prevents two opposite errors:

1. treating the freeze as permanently frozen against all change;
2. silently rewriting platform boundaries without governance.

---

## 2. Acceptance Statement

```text
Enterprise Platform Architecture v1.0
Insurance Domain Architecture v1.0
Status: Accepted with Controlled Revision Expectation
Acceptance Date: 2026-08-01
Freeze Pack Revision: 1.4.0
```

Acceptance acknowledges:

- not every document was line-reviewed in full detail before sign-off;
- detailed **status / lifecycle / scenario** models (especially Policy, Endorsement, Claim, and related finance paths) are expected to deepen during delivery;
- such refinements are **planned and allowed** under this policy;
- hard platform boundaries remain binding until superseded by ADR.

---

## 3. What May Be Refined Without Reopening the Whole Platform

Compatible revisions (ADR required; baseline version remains v1.0 unless incompatible):

| Area | Examples |
|---|---|
| Domain lifecycle status models | Additional Policy / Endorsement / Claim / Renewal / Cancellation states and transitions |
| Domain command/event catalogues | New events, rename with aliases, consumer matrix updates |
| Scenario coverage | Compensation paths, exception paths, human-task steps |
| Aggregate packing within a context | Child vs separate aggregate where ownership stays the same |
| Read-model / reporting projections | Derived statuses for UI/reporting |
| Hub operation catalogue expansion | New canonical ops behind Hub boundary |
| BEFORE-PROD product choices | IdP, KMS, object store, SIEM, Flyway/Liquibase, numeric SLOs |

---

## 4. What Remains Hard (Incompatible Without Strong ADR + Council Review)

Do not change casually:

1. Product Studio is design-time only; Runtime never reads Drafts.  
2. Metadata Runtime owns Package Registry, promotion eligibility, activation, exact resolution.  
3. Integration Hub owns external I/O; Hub never writes domain business tables.  
4. Domains own business aggregates and state transitions.  
5. Billing ≠ Payment; Payment owns Payment Allocation.  
6. `PolicyIssuanceRequested` owned by Policy (not Proposal).  
7. Shared event envelope, error contract, tenant context, metadata manifest v1.  
8. Tenant context is an end-to-end security boundary.  
9. Identity Principal ≠ Party.  
10. Temporal is coordination only — never business SoR.  
11. No provider SDKs in domain services; no direct provider calls from domains.  
12. No undefined `latest` metadata resolution.  

Violating these requires an incompatible ADR and Architecture Council review (baseline bump to v1.1+ may be required).

---

## 5. Expected Refinement Backlog (Initial)

Tracked as expected future work — not freeze defects:

| ID | Topic | Notes |
|---|---|---|
| REV-001 | Policy lifecycle status model | Deepen states/transitions as issuance scenarios appear |
| REV-002 | Endorsement lifecycle status model | Conflict, effective dating, reversal paths |
| REV-003 | Claim lifecycle status model | FNOL → investigation → settlement exception paths |
| REV-004 | Renewal / Cancellation status models | Concurrent-change conflict policy (URI-OWN-009) |
| REV-005 | Billing / Payment / Collections status interactions | Keep ownership split; refine transition charts |
| REV-006 | Proposal / Quote status model | Align with M1 vertical only until Policy production gate |

---

## 6. Revision Process

1. Open or amend an ADR (or domain architecture revision note linked from the ADR register).  
2. Patch the owning source pack documents (do not leave contradictions).  
3. Update event/API catalogues and `event-name-map.md` if names change.  
4. Update `unresolved-items-register.md` if a residual closes or a new residual appears.  
5. Record the change in this policy’s revision log or the freeze summary revision history.  
6. If the change is incompatible (§4), escalate to Architecture Council and consider Architecture v1.1.

---

## 7. Implementation Permission Under This Acceptance

After this acceptance:

- implementation is **authorized** for the ADR-031 first vertical and platform foundations required by that vertical;
- production Policy / Billing / Payment / Claims / real connectors remain gated by workstream conditions and BEFORE-PROD residuals;
- lifecycle status refinements discovered during implementation must follow §6 — they must not silently diverge from catalogues.

---

## 8. References

- [`architecture-approval-checklist.md`](./architecture-approval-checklist.md)  
- [`architecture-freeze-summary.md`](./architecture-freeze-summary.md)  
- [`final-architecture-freeze-report.md`](./final-architecture-freeze-report.md)  
- [`deferred-capabilities.md`](./deferred-capabilities.md)  
- [`unresolved-items-register.md`](./unresolved-items-register.md)  
- [`adrs/ADR-031-canonical-first-vertical-scope.md`](./adrs/ADR-031-canonical-first-vertical-scope.md)  
