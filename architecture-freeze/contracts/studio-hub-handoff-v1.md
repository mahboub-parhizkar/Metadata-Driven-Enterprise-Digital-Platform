# Studio → Integration Hub Handoff Contract v1
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact (Design-Only)  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-017  
Owner: Enterprise Platform Architect  
OpenAPI: [`studio-hub-handoff-v1.openapi.yaml`](./studio-hub-handoff-v1.openapi.yaml)  

---

## 1. Purpose

Design-only OpenAPI boundary for Product Studio ↔ Integration Hub design-time handoff:

1. Integration-design draft validation (Studio → Hub validate)
2. Package reference binding (published MetadataPackage refs)
3. Mapping Binding creation
4. Connector Version compatibility checks
5. Connector Instance / Mapping Binding activation requests

Closes URI-API-015 directionally. **No implementation** in this repository is implied.

---

## 2. Ownership Split (Normative)

| Concern | Owner |
|---|---|
| Mapping/connector **design-time** authoring, draft validation UX | Product Studio |
| Mapping Artifact/Version registry used for execution, Mapping Binding, Connector Definition/Version/Instance | **Integration Hub** |
| Live resilience (timeouts, retries, circuit breakers, bulkheads) | **Integration Hub** — Studio must reference Hub policy IDs only; Studio must not own live retry/timeout SoR (URI-OWN-015) |
| Credentials / secrets | Hub secret references only — **Studio never sends credentials** |
| Canonical Integration Operations | Integration Hub |
| Published package bytes / MetadataPackage registry | Metadata Runtime (Hub consumes refs) |

Hub does not depend on Studio draft state for production execution (HUB-D-013).

---

## 3. Base Paths

| Plane | Base path |
|---|---|
| Product Studio | `/api/product-studio/v1` |
| Integration Hub | `/api/integration-hub/v1` |

---

## 4. Operations Summary

| Operation | Method / Path | Notes |
|---|---|---|
| Validate integration design draft | `POST /api/integration-hub/v1/design-validations` | Hub validates shapes/compatibility; does not persist draft SoR |
| Studio proxy validate | `POST /api/product-studio/v1/integration-designs/{designId}/commands/validate` | Forwards to Hub; still no credentials |
| Register package reference | `POST /api/integration-hub/v1/package-references` | Exact MetadataPackage id/hash from Runtime |
| Create mapping binding | `POST /api/integration-hub/v1/mapping-bindings` | Binds mapping version to connector version/instance scope |
| Check connector version compatibility | `POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/validate` | Compatibility evidence |
| Activate mapping binding | `POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/activate` | Hub execution eligibility |
| Activate connector instance | `POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/activate` | Emits `ConnectorInstanceActivated` |

All mutating calls require Authorization, Idempotency-Key, X-Correlation-Id, and trusted Tenant Context.

Errors use shared-error-contract-v1.

---

## 5. Credential Rule (Hard)

Request and response bodies in this handoff **must not** include:

- passwords, API keys, client secrets, certificates/private keys, session tokens;
- raw provider credentials of any kind.

Allowed: `secretReferenceId` / `secretUri` already managed by Hub secret store, opaque to Studio.

---

## 6. Resilience Rule (Hard)

Studio may send:

- `resiliencePolicyId` references owned by Hub.

Studio must not send ad-hoc live retry/timeout/circuit configuration intended as SoR for production connectors.

---

## 7. Sequence (Normative)

```text
Studio integration design (draft)
  → Hub design validation (no draft persistence as Hub SoR)
  → Publish MetadataPackage (Studio→Runtime) containing mapping/connector design artifacts
  → Hub package-reference (exact packageId/hash)
  → Hub Mapping Binding create + validate
  → Hub Connector Version compatibility validate
  → Hub activate binding / connector instance
  → Hub owns runtime routing + resilience + evidence
```

---

## 8. Non-Goals

- Domain table writes
- Payment/Claim business status ownership
- Metadata Runtime Provider engine registration (distinct registry)
- Real provider certification marketplace (deferred)
