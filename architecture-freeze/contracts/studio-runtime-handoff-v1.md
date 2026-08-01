# Studio → Runtime Handoff Contract v1
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact (Design-Only)  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-016  
Owner: Enterprise Platform Architect  
OpenAPI: [`studio-runtime-handoff-v1.openapi.yaml`](./studio-runtime-handoff-v1.openapi.yaml)  

---

## 1. Purpose

Design-only OpenAPI boundary for Product Studio ↔ Metadata Runtime package lifecycle handoff:

1. Publication request (Studio)
2. Package registration (Runtime)
3. Promotion request (Studio → Runtime)
4. Activation request (Studio → Runtime)
5. Resolution query (Runtime; consumers include domains and Studio verification)

Closes URI-API-004 for architecture freeze. **No implementation** is implied by this document.

---

## 2. Ownership

| Concern | Owner |
|---|---|
| Drafts, publication request UX, evidence assembly | Product Studio |
| Package Registry, integrity, promotion eligibility, activation eligibility, resolution | Metadata Runtime |
| Immutable bytes | Object store (referenced by manifest) |

Studio never asks Runtime to read drafts. Runtime never becomes draft SoR.

---

## 3. Base Paths

| Plane | Base path |
|---|---|
| Product Studio | `/api/product-studio/v1` |
| Metadata Runtime (read/resolve) | `/api/metadata-runtime/v1` |
| Metadata Runtime (admin/write gates) | `/api/metadata-runtime-admin/v1` |

---

## 4. Operations Summary

| Operation | Method / Path | Notes |
|---|---|---|
| Create publication request | `POST /api/product-studio/v1/publication-requests` | Validates draft readiness; produces bytes+manifest candidates; emits `ArtifactPublicationRequested` |
| Get publication request | `GET /api/product-studio/v1/publication-requests/{publicationRequestId}` | Status/evidence |
| Register package | `POST /api/metadata-runtime-admin/v1/packages` | Requires manifest v1 + hashes; emits `PackageRegistered` |
| Get package | `GET /api/metadata-runtime/v1/packages/{packageId}` | Registry metadata |
| Create promotion request | `POST /api/metadata-runtime-admin/v1/packages/{packageId}/promotion-requests` | Same bytes; eligibility only; may be initiated via Studio proxy `POST /api/product-studio/v1/packages/{packageId}/promotion-requests` that forwards |
| Create activation request | `POST /api/metadata-runtime-admin/v1/activation-requests` | Studio may call Runtime or Studio proxy equivalent |
| Resolve metadata | `POST /api/metadata-runtime/v1/resolution-queries` | Exact key; never latest |

Shared requirements on mutating calls:

- `Authorization`
- `Idempotency-Key`
- `X-Correlation-Id`
- Trusted Tenant Context (see tenant-context-contract-v1)

Errors: shared-error-contract-v1 (`errorCode`).

---

## 5. Sequence (Normative)

```text
Draft (Studio) 
  → PublicationRequest (Studio) 
  → immutable bytes + Manifest v1 
  → Register Package (Runtime) → PackageRegistered 
  → PromotionRequest (optional per env) → PackagePromoted 
  → ActivationRequest → ActivationStarted 
  → ResolutionQuery (exact key) → resolved package refs
```

Promotion must not rebuild. Activation must not mutate package content.

---

## 6. Non-Goals

- Live connector credentials
- Hub mapping execution
- Domain aggregate writes
- “Resolve latest” APIs
