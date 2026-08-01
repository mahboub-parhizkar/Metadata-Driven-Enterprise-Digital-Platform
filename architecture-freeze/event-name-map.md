# Event Name Map
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-011  
Owner: Enterprise Platform Architect  
Applies to: Metadata-Driven Enterprise Digital Platform Architecture v1.0  

---

## 1. Purpose

This map freezes **canonical Kafka / domain event type names** and records legacy or alias names found across Foundation, Product Studio, Metadata Runtime, Integration Hub, and Insurance Domain packs.

Rules:

1. Producers **must emit** the Canonical Name in `eventType` (shared envelope v1).
2. Consumers **may** temporarily accept aliases listed as Status = `Alias-Accepted` during migration windows; new code must not publish aliases.
3. Status = `Projection` means the alias is a read-model or insurance-map convenience name, not a second SoR event.
4. Status = `Deprecated` means do not emit; document-only until pack text is scrubbed.
5. Envelope, versioning, tenant, and idempotency rules live in [`contracts/shared-event-envelope-v1.md`](./contracts/shared-event-envelope-v1.md).

---

## 2. Status Legend

| Status | Meaning |
|---|---|
| **Canonical** | Required emit name for Architecture v1.0 |
| **Alias-Accepted** | Historical name; map to Canonical on consume; do not emit in new code |
| **Projection** | Derived/view name; Hub or domain SoR event remains authoritative |
| **Deprecated** | Remove from catalogues; treat mentions as defects |
| **Owned** | Single owning producer confirmed |

---

## 3. Metadata Lifecycle Events

| Legacy or Alias Name | Canonical Name | Owning Context | Event Type | Producer | Consumers | Status | Notes |
|---|---|---|---|---|---|---|---|
| `ArtifactPublicationRequested.v1`, `ArtifactPublicationRequested` | `ArtifactPublicationRequested` | Product Studio (design-time coordination) | Domain Event (platform lifecycle) | Product Studio Publication | Metadata Runtime (optional), Audit, Studio workflows | Canonical | Publication **request** stays this name; does **not** mean the package is registered. |
| `MetadataArtifactPublished.v1`, `ArtifactPackagePublished`, `ArtifactPublished`, `MetadataArtifactPublished` | `PackageRegistered` | Metadata Runtime — Package Registry | Integration/Platform Event | Metadata Runtime Package Registry | Runtime Providers, caches, Hub (ref consumers), Audit, Studio UI projections | Canonical | Registration of immutable MetadataPackage is the fact of record. Foundation/Studio “published” aliases map here. |
| `MetadataArtifactPromoted.v1`, `ArtifactPackagePromoted`, `MetadataArtifactPromoted` | `PackagePromoted` | Metadata Runtime — Promotion | Platform Event | Metadata Runtime Promotion | Studio, Ops, Audit, environment eligibility projectors | Canonical | Same package bytes; eligibility change only. |
| `MetadataArtifactActivated.v1`, `ArtifactActivated`, `MetadataArtifactActivated` | `ActivationStarted` | Metadata Runtime — Activation | Platform Event | Metadata Runtime Activation | Resolution, Runtime Providers, Studio, Audit | Canonical | Activation eligibility lifecycle **starts**; subsequent Activation* events may refine state. Not PolicyActivation. |
| `ArtifactPackageRevoked`, `MetadataArtifactRetired` (when meaning package revoke) | `PackageRevoked` | Metadata Runtime — Package Registry | Platform Event | Metadata Runtime Package Registry | Resolution, Providers, Studio, Audit, Hub ref consumers | Canonical | Prefer `PackageRevoked` over “retired” for revoke semantics. Deprecation may use separate `PackageDeprecated` if emitted. |
| — | `PackageDeprecated` | Metadata Runtime — Package Registry | Platform Event | Metadata Runtime | Studio, Ops, Audit | Canonical | Soft deprecate; distinct from revoke. |
| — | `ActivationApproved` | Metadata Runtime — Activation | Platform Event | Metadata Runtime Activation | Resolution, Audit | Canonical | Optional mid-lifecycle; packs may emit when approval gate exists. |
| — | `ActivationEnded` | Metadata Runtime — Activation | Platform Event | Metadata Runtime Activation | Resolution, Audit | Canonical | Eligibility ended / rolled forward via new activation. |

---

## 4. Integration Hub Events

| Legacy or Alias Name | Canonical Name | Owning Context | Event Type | Producer | Consumers | Status | Notes |
|---|---|---|---|---|---|---|---|
| `IntegrationOperationAccepted` | `IntegrationOperationCreated` / `IntegrationOperationQueued` | Integration Hub | Integration Event | Integration Hub | Domain ACL consumers, Audit, Ops | **Projection** | Hub `10` is SoR. Insurance `IntegrationOperationAccepted` is a **projection** of create/queue acceptance—not a second lifecycle truth. Prefer consuming Hub canonical names; projection tables may expose ACCEPTED for UI. |
| `IntegrationOperationCreated` | `IntegrationOperationCreated` | Integration Hub | Integration Event | Integration Hub | Domains, Audit, recon | Canonical | Operation record created. |
| `IntegrationOperationQueued` | `IntegrationOperationQueued` | Integration Hub | Integration Event | Integration Hub | Domains, Ops | Canonical | Accepted into Hub processing queue. |
| `IntegrationAttemptCreated` | `IntegrationAttemptStarted` | Integration Hub | Integration Event | Integration Hub | Domains, Ops, Evidence | Canonical | Hub `10` uses Started; Created is alias only. |
| `IntegrationAttemptStarted` | `IntegrationAttemptStarted` | Integration Hub | Integration Event | Integration Hub | Domains, Ops, Evidence | Canonical | |
| `IntegrationAttemptSubmitted` | `IntegrationAttemptSubmitted` | Integration Hub | Integration Event | Integration Hub | Ops, Evidence | Canonical | |
| `IntegrationAttemptTimedOut` | `IntegrationAttemptTimedOut` | Integration Hub | Integration Event | Integration Hub | Domains, Ops, recon | Canonical | |
| `IntegrationAttemptFailed` | `IntegrationAttemptFailed` | Integration Hub | Integration Event | Integration Hub | Domains, Ops, recon | Canonical | |
| `IntegrationAttemptSucceeded` | `IntegrationAttemptSucceeded` | Integration Hub | Integration Event | Integration Hub | Domains, Ops, Evidence | Canonical | Domain still applies business outcome. |
| `ConnectorActivated` | `ConnectorInstanceActivated` | Integration Hub | Integration Event | Integration Hub | Routing, Ops, Audit, Studio projections | Canonical | Always Instance-qualified. |
| `ConnectorInstanceActivated` | `ConnectorInstanceActivated` | Integration Hub | Integration Event | Integration Hub | Routing, Ops, Audit | Canonical | |
| `MappingArtifactCreated` | `MappingArtifactCreated` | Integration Hub | Integration Event | Integration Hub | Studio projections, Ops | Canonical | Design/registry fact in Hub. |
| — | `MappingBindingActivated` | Integration Hub | Integration Event | Integration Hub | Mapping Runtime, Ops | Canonical | Binding live for execution. |

---

## 5. Insurance Domain Events (Selected Ownership Fixes)

| Legacy or Alias Name | Canonical Name | Owning Context | Event Type | Producer | Consumers | Status | Notes |
|---|---|---|---|---|---|---|---|
| `PolicyIssuanceRequested` (listed under Proposal) | `PolicyIssuanceRequested` | **Policy Administration only** | Domain Event | **Policy** | Billing (future), Documents, Audit, Temporal Domain Workflows | **Owned** | Proposal must **not** own or dual-emit this event. Proposal emits `QuoteAccepted` / `QuoteConverted` (or equivalent); Policy owns issuance request. Closes URI-OWN-003 / CPA-OWN-05. |
| `QuoteAccepted` | `QuoteAccepted` | Proposal / Quote | Domain Event | Proposal | Policy (may react), Audit | Canonical | Does not replace `PolicyIssuanceRequested`. |
| `QuoteConverted` | `QuoteConverted` | Proposal / Quote | Domain Event | Proposal | Policy, Audit | Canonical | Conversion fact; Policy still owns issuance request when applicable. |

---

## 6. Cross-Cutting Platform Events (Reference)

| Legacy or Alias Name | Canonical Name | Owning Context | Event Type | Producer | Consumers | Status | Notes |
|---|---|---|---|---|---|---|---|
| — | `TenantContextRejected` | Platform Security / Gateway or owning service | Platform Event | Edge or service | Security Ops, Audit | Canonical | Optional emit on systematic rejection; not a substitute for sync 401/403. |
| — | `BusinessAuditRecorded` | Audit Service | Platform Event | Audit Service | Reporting (derived) | Canonical | If Audit emits; logs never substitute. |

---

## 7. Consumer Migration Guidance

1. **Update producers first** for Studio, Runtime, and Hub new topics/schemas to Canonical names.
2. **Alias-tolerant consumers** may map:
   - `MetadataArtifactPublished*` / `ArtifactPackagePublished` / `ArtifactPublished` → `PackageRegistered`
   - `MetadataArtifactPromoted*` / `ArtifactPackagePromoted` → `PackagePromoted`
   - `MetadataArtifactActivated*` / `ArtifactActivated` → `ActivationStarted`
   - `ArtifactPackageRevoked` → `PackageRevoked`
   - `ConnectorActivated` → `ConnectorInstanceActivated`
   - `IntegrationAttemptCreated` → `IntegrationAttemptStarted`
3. For `IntegrationOperationAccepted`, implement a **projection** from Hub `IntegrationOperationCreated` and/or `IntegrationOperationQueued` (and status fields)—do not invent a parallel Hub producer.
4. Scrub Foundation sequences that still say `MetadataArtifactPublished` or “Metadata Service” as Priority-0 pack fixes (tracked outside this map).

---

## 8. Change Control

Adding a new canonical event requires catalogue update in the owning pack plus this map. Renaming a Canonical Name is an incompatible change and requires Architecture Council approval.
