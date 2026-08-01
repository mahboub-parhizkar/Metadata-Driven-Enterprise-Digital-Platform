# Rule and Decision Provider Architecture
Version: 1.0.0  
Status: Architecture Design — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-PRV-RULE-DEC-001  
Owner: Metadata Runtime / Rule-Decision Provider Architect  

---

## 1. Purpose

Architecture-only definition of the **Rule Engine** and **Decision Engine** Metadata Runtime Providers for the Metadata-Driven Enterprise Digital Platform.

For the canonical first vertical (**ADR-031**), Rule/Decision providers evaluate eligibility and simple underwriting outcomes on the Motor Proposal/Quote path. This document addresses the Rule/Decision half of URI-GAP-002.

It does **not** prescribe implementation code, DMN/product-specific dialects beyond architecture constraints, or domain SoR tables.

---

## 2. Relationship to Other Artifacts

| Artifact | Relationship |
|---|---|
| `metadata-runtime/06-runtime-provider-contract.md` | Parent Runtime Provider contract |
| ADR-020 | Metadata lifecycle ownership |
| ADR-021 | Studio → Runtime handoff |
| ADR-022 | Mapping Runtime is Hub — **not** these providers |
| ADR-027 | Manifest engine hints |
| ADR-031 | First vertical includes Rule/Decision |
| Insurance Underwriting / Proposal contexts | Consume decision *outputs*; own business records |
| `architecture-freeze/contracts/shared-error-contract-v1.md` | Synchronous error shape |
| `architecture-freeze/contracts/tenant-context-contract-v1.md` | Tenant propagation |
| `architecture-freeze/contracts/metadata-manifest-v1.md` | Package manifest |

---

## 3. Provider Contract

Rule Engine and Decision Engine are **Metadata Runtime Provider Registry** entries (may be one deployable with explicit capability boundaries, or separate providers).

| Aspect | Decision |
|---|---|
| Registry | Metadata Runtime Provider Registry |
| Not | Integration Hub Connector Registry |
| Not | Hub Mapping Runtime |
| Artifact types | Rule sets, decision tables/graphs, eligibility models, reason-code catalogues declared in published packages |
| Resolve-before-execute | Mandatory |
| Domain write path | Providers **calculate or recommend**; they do **not** commit Proposal, Underwriting Case, or Policy state. Owning contexts apply outcomes via commands |

---

## 4. Package Type

| Item | Architecture rule |
|---|---|
| Package class | Published immutable metadata package sections for Rule/Decision artifacts |
| Manifest | Declares Rule/Decision engine hints and required capabilities |
| Content | Rule definitions, decision models, input/output schemas, reason codes, explanation templates — **not** live credentials or provider payloads |
| Determinism | Given identical package version + inputs + declared reference data version, evaluation should be reproducible |
| Studio role | Authors and simulates; production uses only activated published packages |

---

## 5. Resolution

1. Domain or orchestration supplies tenant/context + selectors and evaluation inputs.
2. Metadata Runtime resolves the exact activated package version for the evaluation purpose.
3. Provider verifies package integrity and loads Rule/Decision artifacts.
4. Provider evaluates and returns structured results (outcome, reason codes, evidence references).
5. Provider must not read Studio drafts or pin undeclared package versions.

---

## 6. Execution Boundary

**In scope**

- Evaluate rules/decisions for resolved packages.
- Produce outcomes: accept / refer / decline / conditional recommendation (as modeled).
- Attach reason codes and limited explanation references.
- Support preview/simulation modes where declared (non-authoritative).

**Out of scope**

- Owning Underwriting Case or Proposal SoR (Underwriting owns UW decisions as business records; Proposal consumes).
- Issuing policies or creating Billing obligations.
- Direct external provider calls (use Integration Hub canonical operations when external facts are required).
- Hub request/response field mapping (Hub Mapping Runtime).
- Silent mutation of domain aggregates.

---

## 7. Caching

- Cache verified Rule/Decision package content with tenant-aware keys including package version and integrity fingerprint.
- Reference data used by rules must be versioned; cache keys must include reference-data generation where evaluation depends on it.
- Revocation/deactivation invalidates cache eligibility.
- Cached evaluation *results* are optional and must respect idempotency and tenant isolation if used.

---

## 8. Errors

- Use **shared-error-contract-v1** for synchronous API failures.
- Distinguish: package/integrity/compatibility failures vs business evaluation outcomes (refer/decline are **results**, not transport errors).
- Retryable flags apply to infrastructure/dependency failures, not to definitive business declines.
- Do not embed unrestricted underwriting notes or sensitive personal data in error payloads.

---

## 9. Evidence

Evaluation evidence (architecture expectation):

- package id / version / checksum reference;
- provider id / provider version / contract version;
- tenant and correlation ids;
- rule/decision artifact ids and versions;
- input fingerprint or minimized input references (not full PII dumps);
- outcome + reason codes;
- timestamps;
- preview vs production mode flag.

Domain Underwriting/Proposal records remain authoritative for business decision persistence.

---

## 10. Versioning

| Version axis | Meaning |
|---|---|
| Provider version | Deployable Rule/Decision runtime |
| Contract version | Runtime Provider contract compatibility |
| Package / model version | Immutable authored Rule/Decision content |
| Reference data version | External-to-model inputs that affect determinism |

Incompatible engine upgrades require compatibility certification against inventory of activated packages.

---

## 11. Tenant Context

- Tenant context required on every evaluation per **tenant-context-contract-v1**.
- Tenant overlays, if any, are applied only through governed activation/resolution — not ad-hoc provider forks.
- Metrics and evidence are tenant-safe.
- Cross-tenant evaluation is forbidden.

---

## 12. Tests (Architecture Expectations)

| Class | Intent |
|---|---|
| Contract | Registration lists Rule/Decision artifact types and schemas |
| Determinism | Same package + inputs → same outcome |
| Resolve | No draft or arbitrary version selection |
| Boundary | No domain table writes; no Hub mapping execution |
| Error taxonomy | Transport errors vs business outcomes separated |
| First vertical | Eligibility / simple UW evaluation on motor Proposal path (ADR-031) |
| Negative | Mapping Runtime not registered as this provider |

---

## 13. First Vertical Scope

In scope for M1: Rule/Decision packages sufficient for motor Proposal eligibility and simple underwriting outcome recommendation.

Out of scope: full actuarial Rating engine productization (may be separate provider later), autonomous AI decisioning, production Claims adjudicators.

---

## 14. Relationship to Underwriting Context

- **Underwriting** bounded context owns underwriting decision *business records*.
- Rule/Decision Provider supplies calculated recommendations/evidence.
- Proposal may request evaluation and apply journey effects without owning the UW decision SoR.

---

## 15. Decisions Confirmed

1. Rule and Decision engines are Metadata Runtime Providers.
2. Mapping Runtime is Hub-only (ADR-022) and must not appear in this registry.
3. Providers recommend; domains commit.
4. Shared error and tenant contracts are mandatory.
5. First vertical includes Rule/Decision (ADR-031).
