# Form Provider Architecture
Version: 1.0.0  
Status: Architecture Design — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-PRV-FORM-001  
Owner: Metadata Runtime / Form Provider Architect  

---

## 1. Purpose

Architecture-only definition of the **Form Runtime Provider** for the Metadata-Driven Enterprise Digital Platform.

This document closes the Form half of URI-GAP-002 for the canonical first vertical (**ADR-031**): Motor Proposal/Quote with Form + Rule/Decision providers and VerifyVehicle Hub simulator.

It does **not** prescribe implementation code, schemas beyond contract references, or UI frameworks.

---

## 2. Relationship to Other Artifacts

| Artifact | Relationship |
|---|---|
| `metadata-runtime/06-runtime-provider-contract.md` | Parent Runtime Provider contract |
| ADR-020 | Metadata lifecycle ownership |
| ADR-021 | Studio → Runtime handoff |
| ADR-022 | Studio → Hub handoff (Form is **not** Hub Mapping Runtime) |
| ADR-027 | Metadata manifest v1 hints |
| ADR-031 | First vertical includes Form provider |
| `architecture-freeze/contracts/shared-error-contract-v1.md` | Synchronous error shape |
| `architecture-freeze/contracts/tenant-context-contract-v1.md` | Tenant propagation |
| `architecture-freeze/contracts/metadata-manifest-v1.md` | Package manifest |

---

## 3. Provider Contract

Form Provider is a **Metadata Runtime Provider Registry** entry.

| Aspect | Decision |
|---|---|
| Registry | Metadata Runtime Provider Registry |
| Not | Integration Hub Connector Registry |
| Not | Hub Mapping Runtime |
| Artifact types | Form definitions, Form stages, field schemas, validation bindings declared in published packages |
| Resolve-before-execute | Mandatory — package version selected only by Metadata Runtime resolution |
| Domain write path | Form Provider may propose validated payloads; **Proposal (or owning domain)** commits aggregates via domain commands |

Contract obligations follow Runtime Provider contract § Provider Principles: immutable packages, explicit compatibility, normalized errors, observable health, governed lifecycle.

---

## 4. Package Type

| Item | Architecture rule |
|---|---|
| Package class | Published immutable metadata package sections for Form artifacts |
| Manifest | Declares Form engine hints / required provider capabilities (`metadataEngineHints` per ADR-027) |
| Content | Form structure, stage machine, field metadata, localization keys, client/server validation references — **not** live credentials |
| Immutability | Published bytes never mutated; new versions only |
| Studio role | Authors drafts; drafts never execute in production (ADR-006 / ADR-020) |

---

## 5. Resolution

1. Caller supplies tenant/context + business selectors (product, channel, locale, effective time, …).
2. Metadata Runtime resolves the **exact** activated package version.
3. Form Provider receives package evidence (identity, version, integrity metadata).
4. Form Provider verifies integrity, loads Form artifact(s), and executes.
5. Form Provider must **not** select an arbitrary package version or read Product Studio drafts.

---

## 6. Execution Boundary

**In scope**

- Render/describe Form model for a resolved package.
- Client- and server-side field validation as declared by Form metadata.
- Stage navigation rules that do not own domain aggregates.
- Emit validation outcomes and structured field errors to the caller.
- Request domain commands (for example Save Draft / Validate Proposal) through approved APIs.

**Out of scope**

- Owning Proposal/Quote/Policy SoR tables.
- Calling external providers directly (vehicle verification goes through Integration Hub — ADR-008 / ADR-031).
- Executing Hub mapping pipelines.
- Approving underwriting or issuing policies.
- Storing secrets or provider credentials.

---

## 7. Caching

- Providers may cache **verified** package content with tenant-aware keys.
- Cache entries must include package id/version and integrity fingerprint.
- Revocation / deactivation generation must invalidate or refuse stale cache use.
- Cache misses fall back to governed package delivery; cache must not invent versions.

---

## 8. Errors

- Synchronous failures use **shared-error-contract-v1** (`errorCode` canonical).
- Categories include: package not found/revoked, integrity failure, schema/compatibility mismatch, validation failure, authorization/tenant rejection, dependency unavailable.
- Field-level validation uses `fieldErrors[]` where applicable.
- Provider must not leak package bytes, PII, or internal stack traces in public `detail`.

---

## 9. Evidence

Form execution evidence (architecture expectation):

- package id / version / checksum reference;
- provider id / provider version / contract version;
- tenant and correlation ids;
- form artifact id / stage;
- validation outcome summary (pass/fail + reason codes);
- timestamps.

Evidence supports audit and support replay; it is not a substitute for domain audit of Proposal commands.

---

## 10. Versioning

| Version axis | Meaning |
|---|---|
| Provider version | Deployable Form Runtime implementation |
| Contract version | Runtime Provider contract compatibility |
| Package / Form artifact version | Immutable authored content |
| Schema compatibility | Explicit matrix in provider registration |

Upgrades must preserve historical package executability within the declared compatibility window; breaking support requires deprecation governance.

---

## 11. Tenant Context

- Every resolve/execute path requires tenant context per **tenant-context-contract-v1**.
- Cache, logs, metrics, and evidence are tenant-partitioned.
- Cross-tenant package leakage is a hard failure.
- Authorization remains with gateway/domain services; Form Provider does not become an authorization SoR.

---

## 12. Tests (Architecture Expectations)

Architecture-level test obligations (not implementation suites):

| Class | Intent |
|---|---|
| Contract | Provider registration advertises Form artifact types and schema versions |
| Resolve | Executes only Runtime-resolved package versions |
| Integrity | Rejects tampered / revoked packages |
| Tenant | Negative tests for cross-tenant cache and resolution |
| Validation | Field errors map to shared error contract |
| Boundary | No direct external provider I/O; no domain table writes |
| First vertical | Motor proposal form path works with activated Form package (ADR-031) |

---

## 13. First Vertical Scope

In scope for M1: one motor proposal Form package path sufficient for Proposal capture and validation UX.

Out of scope: multi-line Forms, advanced dynamic questionnaires requiring unregistered providers, production Policy issuance Forms.

---

## 14. Decisions Confirmed

1. Form Provider is a Metadata Runtime Provider, not a Hub module.
2. Mapping Runtime remains Hub-owned (ADR-022).
3. Form Provider does not own insurance aggregates.
4. Shared error and tenant contracts are mandatory.
5. First vertical includes Form Provider (ADR-031).
