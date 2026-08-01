# Metadata Manifest v1
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-015  
Owner: Enterprise Platform Architect  
Schema: [`metadata-manifest-v1.schema.json`](./metadata-manifest-v1.schema.json)  

---

## 1. Purpose

Freezes **Metadata Manifest Version 1** for immutable MetadataPackage publication and registration.

Closes URI-GAP-003 / URI-TECH-010 for architecture freeze. Aligns with ADR-007 and Metadata Runtime package model.

This manifest describes a **MetadataPackage** only—not CoveragePackage or EvidencePackage (see glossary).

---

## 2. Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `packageId` | string | Yes | Opaque globally unique package identity. |
| `packageType` | string | Yes | Artifact/package kind (for example `FORM`, `RULE`, `DECISION`, `PRODUCT_METADATA`, `INTEGRATION_DESIGN`). |
| `packageName` | string | Yes | Human-readable name; not a resolution key. |
| `semanticVersion` | string | Yes | SemVer label for humans/governance. **Not** a mutable “latest” pointer. |
| `manifestVersion` | string | Yes | Manifest format version; for this contract always `1.0.0` (or `1`). |
| `schemaVersion` | string | Yes | Schema/profile version of included artifact payloads. |
| `artifactHash` | string | Yes | Content hash of the immutable package bytes (for example `sha256:…`). |
| `artifactReference` | string | Yes | Object-store reference to package bytes (URI/ref). |
| `tenantScope` | object | Yes | Declared tenant applicability (`mode`, `tenantIds`). |
| `classification` | string | Yes | Data classification of package content. |
| `createdAt` | string (date-time) | Yes | Publication/manifest creation time (UTC). |
| `createdBy` | object | Yes | Actor snapshot (`actorType`, `actorId`, optional `servicePrincipalId`). |
| `dependencies` | array | Yes | **Exact** dependency lock entries (may be empty). |
| `compatibility` | object | Yes | Provider/engine and platform compatibility declarations. |
| `effectiveMetadata` | object | No | Non-authoritative summary hints for catalogue UX; Resolution does not trust this over activation records. |
| `signatureReference` | string | No | Reference to detached signature / signing evidence (product choice URI-TECH-006). |
| `evidenceHeaders` | object | Yes | Publication evidence headers/refs required for registration auditability. |

### tenantScope

```json
{
  "mode": "SINGLE",
  "tenantIds": ["ten_001"]
}
```

`mode`: `SINGLE` | `EXPLICIT_SET` | `PLATFORM` (platform-only packages; rare; governed).

### dependencies[]

| Field | Required | Description |
|---|---|---|
| `packageId` | Yes | Exact dependency package id |
| `artifactHash` | Yes | Exact hash lock |
| `semanticVersion` | No | Descriptive |
| `relationship` | No | `REQUIRED` \| `OPTIONAL` |

### compatibility

| Field | Required | Description |
|---|---|---|
| `runtimeProviders` | Yes | List of `{ providerId, versionRange }` |
| `platformApiVersion` | No | Minimum platform contract version |
| `hubConnectorVersions` | No | When package is integration-design related |

### evidenceHeaders

| Field | Required | Description |
|---|---|---|
| `publicationRequestId` | Yes | Studio publication request id |
| `validationReportRef` | Yes | Ref to validation evidence |
| `approvalRefs` | No | Approval record refs |
| `correlationId` | Yes | Correlation at publication |
| `contentType` | No | Package media type |

---

## 3. Immutability and Lifecycle Rules

1. **Immutable:** After registration, manifest bytes and package bytes do not change. Corrections require a new `packageId` (new publication).
2. **No latest:** Resolution and activation must reference exact `packageId` / hashes. Queries named “latest” are forbidden as authoritative selectors.
3. **Promotion without rebuild:** Promotion copies eligibility for the same `packageId` + `artifactHash`; it must not regenerate artifacts or alter the manifest.
4. **Dependency lock:** `dependencies` must list exact `packageId` + `artifactHash`. Floating ranges inside the lock are forbidden.
5. **Activation ≠ mutation:** Activation records reference the package; they do not rewrite the manifest.
6. **Draft isolation:** Manifests are never produced from unpublished draft pointers; publication materializes exact bytes first.

---

## 4. Example

```json
{
  "packageId": "pkg_form_motor_pp_001",
  "packageType": "FORM",
  "packageName": "Motor PP Proposal Form",
  "semanticVersion": "1.0.0",
  "manifestVersion": "1.0.0",
  "schemaVersion": "form-schema-1.0.0",
  "artifactHash": "sha256:0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "artifactReference": "object://packages/pkg_form_motor_pp_001/sha256-0123…/package.bin",
  "tenantScope": {
    "mode": "SINGLE",
    "tenantIds": ["ten_001"]
  },
  "classification": "internal",
  "createdAt": "2026-07-29T12:00:00.000Z",
  "createdBy": {
    "actorType": "USER",
    "actorId": "user_42"
  },
  "dependencies": [
    {
      "packageId": "pkg_rule_eligibility_001",
      "artifactHash": "sha256:abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789",
      "semanticVersion": "1.2.0",
      "relationship": "REQUIRED"
    }
  ],
  "compatibility": {
    "runtimeProviders": [
      { "providerId": "form-provider", "versionRange": ">=1.0.0 <2.0.0" }
    ],
    "platformApiVersion": "1.0.0"
  },
  "effectiveMetadata": {
    "rootArtifactKey": "motor.pp.proposal.form",
    "locale": "en"
  },
  "signatureReference": null,
  "evidenceHeaders": {
    "publicationRequestId": "pubreq_001",
    "validationReportRef": "evidence://validation/val_001",
    "approvalRefs": ["evidence://approval/apr_001"],
    "correlationId": "corr_abc123",
    "contentType": "application/vnd.platform.package+bin"
  }
}
```

---

## 5. Registration Obligations

Metadata Runtime Package Registry must:

1. Verify `artifactHash` against stored bytes.
2. Persist manifest metadata immutably.
3. Reject duplicate `packageId` with different hash.
4. Reject manifests with unlocked/floating dependencies.
5. Emit `PackageRegistered` on success (see event-name map).

Product Studio must:

1. Produce manifest + bytes before calling registration.
2. Never send draft workspace ids as `artifactReference`.
3. Include `evidenceHeaders.publicationRequestId` and validation refs.

---

## 6. Change Control

Breaking manifest field changes require `metadata-manifest-v2` and dual-read strategy. Additive optional fields may revise v1 with compatibility tests.
