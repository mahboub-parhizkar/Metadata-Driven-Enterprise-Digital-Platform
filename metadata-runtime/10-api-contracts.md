# Metadata Runtime API Contracts
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-API-010  
Owner: Metadata Runtime API Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the REST API contracts for Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

Metadata Runtime exposes production-critical interfaces for:

- package registration;
- package verification;
- package promotion;
- package lifecycle administration;
- activation administration;
- runtime resolution;
- historical resolution;
- package delivery;
- runtime-provider registration;
- provider compatibility evaluation;
- cache operations;
- reconciliation;
- operational inspection;
- support explanation;
- asynchronous operation tracking.

The API design shall ensure that Metadata Runtime remains:

- tenant-aware;
- secure;
- deterministic;
- versioned;
- observable;
- idempotent where required;
- concurrency-safe;
- compatible with generated clients;
- independent from Product Studio availability;
- aligned with immutable package and activation semantics.

All synchronous interfaces use REST over HTTP and are documented through OpenAPI.

Swagger UI may be enabled in controlled environments for developers, UI teams, runtime-provider teams, quality engineers, and approved support users.

The APIs shall not:

- expose Product Studio draft state;
- permit package mutation after registration;
- permit implicit latest-version selection;
- permit activation without package eligibility;
- permit cross-tenant access;
- expose secret values;
- allow runtime clients to gain administrative privileges;
- allow support inspection without scoped authorization;
- use undocumented error structures;
- rely on hidden client conventions.

This document defines:

- API principles;
- endpoint families;
- URI conventions;
- media types;
- request and response envelopes;
- package APIs;
- promotion APIs;
- activation APIs;
- resolution APIs;
- package-delivery APIs;
- provider APIs;
- compatibility APIs;
- cache APIs;
- reconciliation APIs;
- support APIs;
- asynchronous operations;
- pagination;
- filtering;
- concurrency;
- idempotency;
- security;
- errors;
- observability;
- versioning;
- deprecation;
- rate limiting;
- testing;
- governance.

The contracts are domain-neutral and support insurance-first implementation.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- [`06-runtime-provider-contract.md`](./06-runtime-provider-contract.md)
- [`07-cache-architecture.md`](./07-cache-architecture.md)
- [`08-security-model.md`](./08-security-model.md)
- [`09-data-model.md`](./09-data-model.md)

It depends on Product Studio documents governing:

- package publication;
- artifact identity;
- provider registration;
- tenant security;
- OpenAPI usage;
- test strategy.

It is governed by platform documents for:

- API-first design;
- integration;
- security;
- tenancy;
- data;
- observability;
- resilience;
- governance;
- cloud-native operation.

---

## 3. Audience

Primary readers include:

- Metadata Runtime API Architects;
- backend engineers;
- frontend and portal teams;
- runtime-provider teams;
- Product Studio teams;
- Integration Hub teams;
- security architects;
- QA engineers;
- operations engineers;
- technical writers;
- client SDK maintainers;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- REST endpoint families;
- request and response models;
- OpenAPI conventions;
- security requirements;
- tenancy;
- concurrency;
- idempotency;
- pagination;
- filtering;
- sorting;
- error contracts;
- asynchronous operation resources;
- package registration;
- verification;
- promotion;
- activation;
- resolution;
- package delivery;
- provider registration;
- compatibility;
- cache administration;
- reconciliation;
- support inspection;
- observability;
- testing;
- governance.

### 4.2 Out of Scope

- exact generated OpenAPI YAML;
- final API Gateway product configuration;
- final OAuth product selection;
- exact SDK generation tool;
- detailed runtime-provider business APIs;
- complete event schemas;
- final external partner API catalogue;
- full UI implementation;
- exact rate-limit values for production.

---

## 5. API Objectives

The Metadata Runtime API contracts shall:

1. Expose clear resource ownership.
2. Preserve immutable package semantics.
3. Preserve explicit activation semantics.
4. Support deterministic runtime resolution.
5. preserve tenant isolation.
6. enforce package and provider eligibility.
7. support safe asynchronous operations.
8. support optimistic concurrency.
9. support idempotent commands.
10. return stable machine-readable errors.
11. enable generated clients.
12. enable Swagger-based collaboration.
13. support observability and correlation.
14. support controlled deprecation.
15. support future service extraction without breaking logical contracts.
16. separate administrative and runtime APIs.
17. prevent secret and sensitive-content leakage.

---

# Part I — API Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| REST and OpenAPI | Every synchronous API is documented through OpenAPI |
| Resource-Oriented Design | Stable nouns identify packages, activations, providers, operations, and evidence |
| Commands Are Explicit | High-impact lifecycle changes use command subresources |
| Immutable Resources Stay Immutable | Package content has no update endpoint |
| Tenant Scope Is Mandatory | Every tenant-scoped request is authorized server-side |
| Idempotency Is Deliberate | Create and high-impact command requests use idempotency keys |
| Concurrency Is Explicit | Mutable aggregates use ETag and `If-Match` |
| Errors Are Stable | Machine-readable error codes remain versioned |
| Long Work Uses Operation Resources | Verification, export, reconciliation, and bulk actions may be asynchronous |
| Runtime and Administration Are Separate | Resolution clients cannot mutate package or activation state |
| Responses Are Minimal | APIs return required metadata, not unnecessary package content |
| Filtering Is Bounded | Query complexity and page size are controlled |
| Correlation Is End-to-End | Every request carries or receives a correlation identifier |
| Security Is Documented | OpenAPI describes required authentication and permissions |
| Backward Compatibility Is Governed | Breaking changes require a new major API version |

---

## 7. API Categories

Metadata Runtime APIs are divided into:

1. Administrative APIs;
2. Runtime Resolution APIs;
3. Package Delivery APIs;
4. Runtime Provider APIs;
5. Support APIs;
6. Operational APIs.

Each category may use:

- different authentication policies;
- different network paths;
- different rate limits;
- different availability objectives;
- different deployment scaling.

---

## 8. Base Paths

Recommended base paths:

```text
/api/metadata-runtime/v1
/api/metadata-runtime-admin/v1
/api/metadata-runtime-support/v1
```

A single gateway may expose these as separate route groups.

---

## 9. Resource Naming

Resource paths use:

- lowercase;
- hyphen-separated plural nouns;
- opaque IDs;
- no implementation-specific table names;
- no verbs except command subresources.

Examples:

```text
/packages
/activations
/provider-versions
/resolutions
/operations
/reconciliation-runs
```

---

## 10. Command Subresources

High-impact state changes use:

```text
POST /resources/{id}/commands/{command-name}
```

Examples:

```text
POST /packages/{packageId}/commands/verify
POST /packages/{packageId}/commands/revoke
POST /activations/{activationId}/commands/approve
POST /activations/{activationId}/commands/suspend
```

This makes authorization and audit intent explicit.

---

# Part II — Protocol and Media Conventions

---

## 11. Transport

All APIs use encrypted HTTP transport.

---

## 12. Media Types

Default:

```text
application/json
application/problem+json
```

Large package delivery may use:

```text
application/octet-stream
application/zip
```

The final package archive media type may be specialized later.

---

## 13. Character Encoding

JSON uses UTF-8.

---

## 14. Date and Time

Use ISO 8601 timestamps with timezone.

Example:

```text
2026-09-01T10:00:00Z
```

Business timezone may be represented separately.

---

## 15. Identifiers

Identifiers are opaque strings.

Clients shall not infer:

- tenant;
- date;
- package type;
- lifecycle state;
- database location;

from an identifier.

---

## 16. Money and Numeric Fields

Metadata Runtime should rarely expose money.

Where numeric values appear:

- precision is explicit;
- units are explicit;
- no floating-point ambiguity is introduced.

---

## 17. Boolean Semantics

Boolean fields should use clear positive names.

Avoid ambiguous null-as-false semantics.

---

## 18. Unknown Fields

Requests may reject unknown fields for command resources to prevent mass assignment.

Read models may tolerate additive response fields.

---

# Part III — Common Headers

---

## 19. Required and Standard Headers

Representative headers:

```text
Authorization
X-Correlation-Id
X-Tenant-Id
Idempotency-Key
If-Match
If-None-Match
Accept-Language
```

Header use depends on endpoint category.

---

## 20. Correlation Header

Clients may supply:

```text
X-Correlation-Id
```

If absent, Metadata Runtime generates one.

The response returns the effective correlation ID.

---

## 21. Tenant Header

`X-Tenant-Id` may carry requested tenant context.

The backend validates it against authenticated service or user authority.

The header is never trusted by itself.

---

## 22. Idempotency Header

Create and command endpoints may require:

```text
Idempotency-Key
```

The same key with different request content fails.

---

## 23. Concurrency Header

Mutable resource commands may require:

```text
If-Match
```

The value corresponds to the current ETag.

---

## 24. Conditional Reads

Read endpoints may support:

```text
If-None-Match
```

A valid unchanged resource may return:

```text
304 Not Modified
```

---

# Part IV — Common Response Conventions

---

## 25. Resource Metadata

Resources should include:

```text
id
createdAt
createdBy
updatedAt
updatedBy
version
links
```

Not every field applies to immutable resources.

---

## 26. Links

Responses may include discoverable links:

```json
{
  "links": {
    "self": "/api/metadata-runtime/v1/packages/pkg_001",
    "manifest": "/api/metadata-runtime/v1/packages/pkg_001/manifest",
    "integrity": "/api/metadata-runtime/v1/packages/pkg_001/integrity"
  }
}
```

---

## 27. ETag

Mutable resources return ETag.

Immutable package content may also return ETag derived from package hash.

---

## 28. Status Codes

Representative usage:

- `200 OK` — successful read or command result;
- `201 Created` — resource created;
- `202 Accepted` — asynchronous operation accepted;
- `204 No Content` — successful command without response body;
- `304 Not Modified` — conditional read unchanged;
- `400 Bad Request` — malformed or semantically invalid request;
- `401 Unauthorized` — authentication missing or invalid;
- `403 Forbidden` — authenticated but not permitted;
- `404 Not Found` — resource absent or intentionally concealed;
- `409 Conflict` — lifecycle, idempotency, or activation conflict;
- `412 Precondition Failed` — ETag mismatch;
- `422 Unprocessable Content` — structurally valid but domain-invalid command;
- `429 Too Many Requests` — rate limit;
- `500 Internal Server Error` — unexpected internal failure;
- `503 Service Unavailable` — dependency or service unavailable.

---

# Part V — Problem Details Error Contract

---

## 29. Error Format

Errors use a Problem Details-compatible structure.

Example:

```json
{
  "type": "https://errors.example.com/metadata-runtime/activation-conflict",
  "title": "Activation conflict",
  "status": 409,
  "detail": "The requested activation overlaps an existing eligible activation.",
  "instance": "/api/metadata-runtime/v1/activation-requests/actreq_100",
  "errorCode": "ACTIVATION_CONFLICT",
  "correlationId": "corr_001",
  "retryable": false,
  "fieldErrors": [
    {
      "field": "effectiveFrom",
      "code": "OVERLAPS_EXISTING_ACTIVATION",
      "message": "The effective interval overlaps another activation."
    }
  ]
}
```

---

## 30. Error Fields

Standard fields:

```text
type
title
status
detail
instance
errorCode
correlationId
retryable
fieldErrors
reasonCodes
metadata
```

---

## 31. Error Security

Errors shall not expose:

- stack traces;
- database names;
- internal object paths;
- signed URLs;
- secret references beyond safe identifiers;
- another tenant’s resource details;
- provider credentials.

---

## 32. Stable Error Codes

Representative package codes:

```text
PACKAGE_ALREADY_EXISTS
PACKAGE_HASH_MISMATCH
PACKAGE_MANIFEST_INVALID
PACKAGE_NOT_VERIFIED
PACKAGE_NOT_PROMOTED
PACKAGE_SUSPENDED
PACKAGE_REVOKED
PACKAGE_OBJECT_UNAVAILABLE
PACKAGE_PROVIDER_INCOMPATIBLE
```

Representative activation codes:

```text
ACTIVATION_SCOPE_INVALID
ACTIVATION_TIME_INVALID
ACTIVATION_CONFLICT
ACTIVATION_AMBIGUOUS
ACTIVATION_APPROVAL_REQUIRED
ACTIVATION_ALREADY_SUPERSEDED
ACTIVATION_ROLLBACK_TARGET_INVALID
```

Representative resolution codes:

```text
RESOLUTION_CONTEXT_INVALID
RESOLUTION_TENANT_UNAUTHORIZED
RESOLUTION_NO_ACTIVATION
RESOLUTION_AMBIGUOUS
RESOLUTION_PACKAGE_UNAVAILABLE
RESOLUTION_PROVIDER_INCOMPATIBLE
RESOLUTION_OVERLAY_INCOMPATIBLE
RESOLUTION_HISTORICAL_UNRESOLVABLE
```

---

# Part VI — Package APIs

---

## 33. Register Package

```text
POST /api/metadata-runtime-admin/v1/packages
```

Required permission:

```text
metadata.package.register
```

Required headers:

```text
Authorization
Idempotency-Key
X-Correlation-Id
```

Representative request:

```json
{
  "packageId": "pkg_001",
  "packageVersion": "1.0.0",
  "packageObjectRef": "object://packages/pkg_001/hash/package.bin",
  "manifestObjectRef": "object://packages/pkg_001/hash/manifest.json",
  "packageHash": "sha256:...",
  "manifestHash": "sha256:...",
  "publicationEvidenceRef": "evidence://publication/pub_001"
}
```

Response:

```text
201 Created
```

or:

```text
202 Accepted
```

when verification begins asynchronously.

---

## 34. Get Package

```text
GET /api/metadata-runtime/v1/packages/{packageId}
```

Returns package metadata, not package bytes.

---

## 35. List Packages

```text
GET /api/metadata-runtime/v1/packages
```

Supported filters may include:

- package type;
- root artifact ID;
- tenant;
- lifecycle status;
- environment eligibility;
- provider;
- created date;
- namespace.

---

## 36. Get Manifest Metadata

```text
GET /api/metadata-runtime/v1/packages/{packageId}/manifest
```

The response may provide:

- manifest metadata;
- included artifact list;
- provider requirements;
- dependency summary;
- integrity summary.

Restricted content may require stronger permission.

---

## 37. Get Package Integrity

```text
GET /api/metadata-runtime/v1/packages/{packageId}/integrity
```

Returns:

- package hash;
- manifest hash;
- verification state;
- last verification time;
- integrity-policy version;
- reconciliation status.

---

## 38. Get Package Lineage

```text
GET /api/metadata-runtime/v1/packages/{packageId}/lineage
```

Returns supersession, migration, composition, baseline, overlay, and rollback relationships.

---

## 39. Verify Package Command

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/commands/verify
```

May return an operation resource.

---

## 40. Deprecate Package

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/commands/deprecate
```

Requires:

- `If-Match`;
- idempotency key;
- reason;
- permission;
- audit.

---

## 41. Suspend Package

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/commands/suspend
```

Representative body:

```json
{
  "reasonCode": "SECURITY_REVIEW",
  "reason": "Temporary suspension during investigation.",
  "incidentRef": "inc_100"
}
```

---

## 42. Resume Package

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/commands/resume
```

---

## 43. Revoke Package

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/commands/revoke
```

Revocation is high impact.

It may require:

- step-up authentication;
- dual approval;
- incident reference;
- fallback assessment;
- broad invalidation.

---

## 44. Archive Package

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/commands/archive
```

The command validates retention and historical dependencies.

---

## 45. Package Export Request

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/export-requests
```

Returns an asynchronous operation or temporary authorized retrieval reference.

---

# Part VII — Verification APIs

---

## 46. List Verifications

```text
GET /api/metadata-runtime/v1/packages/{packageId}/verifications
```

---

## 47. Get Verification

```text
GET /api/metadata-runtime/v1/package-verifications/{verificationId}
```

---

## 48. Get Verification Checks

```text
GET /api/metadata-runtime/v1/package-verifications/{verificationId}/checks
```

Sensitive evidence is masked.

---

## 49. Reverify Package

Reverification uses the same verify command with a reason and policy override where authorized.

---

# Part VIII — Promotion APIs

---

## 50. Request Promotion

```text
POST /api/metadata-runtime-admin/v1/packages/{packageId}/promotion-requests
```

Representative request:

```json
{
  "sourceEnvironment": "staging",
  "targetEnvironment": "production",
  "testEvidenceRef": "evidence://tests/test_001",
  "securityEvidenceRef": "evidence://security/sec_001",
  "compatibilityEvidenceRef": "evidence://compatibility/comp_001",
  "releaseRef": "release_100",
  "reason": "Approved production release."
}
```

---

## 51. Get Promotion

```text
GET /api/metadata-runtime/v1/package-promotions/{promotionId}
```

---

## 52. Approve Promotion

```text
POST /api/metadata-runtime-admin/v1/package-promotions/{promotionId}/commands/approve
```

---

## 53. Cancel Promotion

```text
POST /api/metadata-runtime-admin/v1/package-promotions/{promotionId}/commands/cancel
```

---

## 54. List Environment Eligibility

```text
GET /api/metadata-runtime/v1/packages/{packageId}/environment-eligibility
```

---

# Part IX — Activation APIs

---

## 55. Create Activation Request

```text
POST /api/metadata-runtime-admin/v1/activation-requests
```

Representative request:

```json
{
  "packageId": "pkg_001",
  "tenantScopeType": "TENANT",
  "tenantId": "ten_001",
  "environment": "production",
  "artifactType": "FORM",
  "artifactKey": "motor-proposal",
  "effectiveFrom": "2026-09-01T00:00:00Z",
  "effectiveTo": null,
  "channel": "broker-portal",
  "locale": "en-CA",
  "jurisdiction": "CA-BC",
  "rolloutGroup": "pilot",
  "overlaySetId": "ovs_001",
  "rollbackPackageId": "pkg_000",
  "reason": "Pilot launch",
  "releaseRef": "release_100"
}
```

---

## 56. Activation Request Response

A synchronous validation may return:

```text
201 Created
```

A complex validation may return:

```text
202 Accepted
```

with an operation resource.

---

## 57. Get Activation

```text
GET /api/metadata-runtime/v1/activations/{activationId}
```

---

## 58. List Activations

```text
GET /api/metadata-runtime/v1/activations
```

Supported filters may include:

- tenant;
- environment;
- artifact type;
- artifact key;
- package;
- lifecycle status;
- effective-at;
- scheduled-from;
- scheduled-to;
- rollout group;
- channel;
- locale;
- jurisdiction.

---

## 59. Validate Activation

```text
POST /api/metadata-runtime-admin/v1/activations/{activationId}/commands/validate
```

---

## 60. Approve Activation

```text
POST /api/metadata-runtime-admin/v1/activations/{activationId}/commands/approve
```

Requires:

- `If-Match`;
- step-up where policy requires;
- independent approver;
- exact content hash;
- approval reason.

---

## 61. Cancel Activation

```text
POST /api/metadata-runtime-admin/v1/activations/{activationId}/commands/cancel
```

---

## 62. Suspend Activation

```text
POST /api/metadata-runtime-admin/v1/activations/{activationId}/commands/suspend
```

---

## 63. Resume Activation

```text
POST /api/metadata-runtime-admin/v1/activations/{activationId}/commands/resume
```

---

## 64. End Activation

```text
POST /api/metadata-runtime-admin/v1/activations/{activationId}/commands/end
```

This may set an explicit effective end subject to policy.

---

## 65. Create Rollback Request

```text
POST /api/metadata-runtime-admin/v1/rollback-requests
```

Representative request:

```json
{
  "sourceActivationId": "act_100",
  "targetPackageId": "pkg_000",
  "effectiveFrom": "2026-09-03T10:00:00Z",
  "reasonCode": "PRODUCTION_INCIDENT",
  "reason": "Rollback to last verified package.",
  "incidentRef": "inc_200"
}
```

---

## 66. Get Activation History

```text
GET /api/metadata-runtime/v1/activations/{activationId}/history
```

---

## 67. Get Activation Conflicts

```text
GET /api/metadata-runtime/v1/activations/{activationId}/conflicts
```

---

## 68. Explain Conflict

```text
GET /api/metadata-runtime-support/v1/activation-conflicts/{conflictId}
```

Requires support or administrative permission.

---

# Part X — Runtime Resolution APIs

---

## 69. Resolve Metadata

```text
POST /api/metadata-runtime/v1/resolutions
```

Required permission:

```text
metadata.resolution.execute
```

Representative request:

```json
{
  "tenantId": "ten_001",
  "environment": "production",
  "artifactType": "FORM",
  "artifactKey": "motor-proposal",
  "effectiveAt": "2026-09-01T10:00:00Z",
  "channel": "broker-portal",
  "locale": "en-CA",
  "jurisdiction": "CA-BC",
  "rolloutGroup": "pilot",
  "requestedProviderId": "form-runtime"
}
```

---

## 70. Resolution Response

Representative response:

```json
{
  "resolutionId": "res_001",
  "activationId": "act_001",
  "packageId": "pkg_001",
  "packageVersion": "1.0.0",
  "packageHash": "sha256:...",
  "artifactType": "FORM",
  "artifactKey": "motor-proposal",
  "effectiveAt": "2026-09-01T10:00:00Z",
  "overlaySetId": "ovs_001",
  "providerBindings": [
    {
      "providerId": "form-runtime",
      "providerVersion": "1.4.0",
      "contractVersion": "1.0.0"
    }
  ],
  "resolutionPolicyVersion": "1.0.0",
  "resolutionReason": "TENANT_EXACT_CHANNEL_EXACT_LOCALE_EXACT",
  "fallbackUsed": false,
  "cacheStatus": "MISS",
  "resolvedAt": "2026-09-01T10:00:00.025Z",
  "correlationId": "corr_001"
}
```

---

## 71. Resolution Semantics

The Resolution API shall:

- normalize context;
- validate tenant;
- apply activation;
- enforce package lifecycle;
- enforce provider compatibility;
- fail closed on ambiguity;
- return exact package evidence;
- never choose implicit latest.

---

## 72. Historical Resolution

```text
POST /api/metadata-runtime/v1/historical-resolutions
```

Supports:

- direct package evidence;
- reconstructed context;
- confidence;
- policy-version reference.

---

## 73. Verify Persisted Evidence

```text
POST /api/metadata-runtime/v1/package-evidence-verifications
```

Representative request:

```json
{
  "tenantId": "ten_001",
  "packageId": "pkg_001",
  "packageHash": "sha256:...",
  "activationId": "act_001",
  "artifactType": "FORM"
}
```

---

## 74. Explain Resolution

```text
GET /api/metadata-runtime-support/v1/resolutions/{resolutionId}/explanation
```

Returns privileged candidate and rejection evidence.

---

## 75. Direct Package Lookup

A direct package lookup API may be permitted when the caller already owns exact persisted evidence.

This is not contextual resolution.

---

# Part XI — Package Delivery APIs

---

## 76. Get Package Delivery Metadata

```text
POST /api/metadata-runtime/v1/package-delivery-requests
```

Representative request:

```json
{
  "tenantId": "ten_001",
  "environment": "production",
  "packageId": "pkg_001",
  "packageHash": "sha256:...",
  "providerId": "form-runtime",
  "providerVersion": "1.4.0",
  "resolutionId": "res_001"
}
```

---

## 77. Delivery Response

Possible response:

```json
{
  "packageId": "pkg_001",
  "packageHash": "sha256:...",
  "manifestHash": "sha256:...",
  "deliveryMode": "SIGNED_REFERENCE",
  "contentLocation": "temporary-authorized-reference",
  "expiresAt": "2026-09-01T10:05:00Z",
  "verificationTimestamp": "2026-09-01T10:00:00Z"
}
```

The reference is not logged.

---

## 78. Stream Package

```text
GET /api/metadata-runtime/v1/package-deliveries/{deliveryId}/content
```

May return package bytes.

---

## 79. Get Manifest Content

```text
GET /api/metadata-runtime/v1/package-deliveries/{deliveryId}/manifest
```

---

## 80. Delivery Authorization

Delivery verifies:

- provider identity;
- tenant;
- environment;
- package;
- package lifecycle;
- provider compatibility;
- resolution or persisted evidence;
- classification.

---

# Part XII — Runtime Provider Registry APIs

---

## 81. Register Provider Version

```text
POST /api/metadata-runtime-admin/v1/provider-versions
```

Representative request:

```json
{
  "providerId": "form-runtime",
  "providerName": "Form Runtime",
  "providerVersion": "1.4.0",
  "contractVersion": "1.0.0",
  "deploymentMode": "INDEPENDENT_SERVICE",
  "supportedArtifactTypes": [
    {
      "artifactType": "FORM",
      "minimumSchemaVersion": "1.0.0",
      "maximumSchemaVersion": "2.0.0"
    }
  ],
  "environmentSupport": [
    {
      "environment": "production",
      "tenantMode": "SHARED"
    }
  ],
  "documentationRef": "docs://providers/form-runtime/1.4.0"
}
```

---

## 82. Get Provider

```text
GET /api/metadata-runtime/v1/providers/{providerId}
```

---

## 83. Get Provider Version

```text
GET /api/metadata-runtime/v1/providers/{providerId}/versions/{providerVersion}
```

---

## 84. List Provider Versions

```text
GET /api/metadata-runtime/v1/providers/{providerId}/versions
```

---

## 85. Certify Provider Version

```text
POST /api/metadata-runtime-admin/v1/providers/{providerId}/versions/{providerVersion}/commands/certify
```

---

## 86. Activate Provider Version

```text
POST /api/metadata-runtime-admin/v1/providers/{providerId}/versions/{providerVersion}/commands/activate
```

---

## 87. Deprecate Provider Version

```text
POST /api/metadata-runtime-admin/v1/providers/{providerId}/versions/{providerVersion}/commands/deprecate
```

---

## 88. Suspend Provider Version

```text
POST /api/metadata-runtime-admin/v1/providers/{providerId}/versions/{providerVersion}/commands/suspend
```

---

## 89. Retire Provider Version

```text
POST /api/metadata-runtime-admin/v1/providers/{providerId}/versions/{providerVersion}/commands/retire
```

---

# Part XIII — Compatibility APIs

---

## 90. Evaluate Compatibility

```text
POST /api/metadata-runtime-admin/v1/provider-compatibility-evaluations
```

Representative request:

```json
{
  "packageId": "pkg_001",
  "providerId": "form-runtime",
  "providerVersion": "1.4.0",
  "environment": "production",
  "tenantMode": "SHARED"
}
```

---

## 91. Get Compatibility Evaluation

```text
GET /api/metadata-runtime/v1/provider-compatibility-evaluations/{evaluationId}
```

---

## 92. List Compatibility Findings

```text
GET /api/metadata-runtime/v1/provider-compatibility-evaluations/{evaluationId}/findings
```

---

## 93. Package Compatibility Summary

```text
GET /api/metadata-runtime/v1/packages/{packageId}/provider-compatibility
```

---

## 94. Provider Impact Inventory

```text
GET /api/metadata-runtime-support/v1/providers/{providerId}/versions/{providerVersion}/package-impact
```

---

# Part XIV — Cache APIs

---

## 95. Get Cache Status

```text
GET /api/metadata-runtime-support/v1/cache/status
```

Returns:

- layer health;
- generation health;
- hit-rate summary;
- preload summary;
- degraded status.

---

## 96. Get Cache Generations

```text
GET /api/metadata-runtime-support/v1/cache/generations
```

Filters may include:

- tenant;
- environment;
- artifact;
- provider;
- package;
- generation type.

---

## 97. Invalidate Cache

```text
POST /api/metadata-runtime-admin/v1/cache/commands/invalidate
```

Representative request:

```json
{
  "scopeType": "TENANT_ARTIFACT",
  "tenantId": "ten_001",
  "environment": "production",
  "artifactType": "FORM",
  "artifactKey": "motor-proposal",
  "reasonCode": "SUPPORT_CORRECTION",
  "reason": "Invalidate stale operational cache."
}
```

---

## 98. Preload Cache

```text
POST /api/metadata-runtime-admin/v1/cache/commands/preload
```

---

## 99. Reconcile Cache

```text
POST /api/metadata-runtime-admin/v1/cache/commands/reconcile
```

---

## 100. Inspect Cache Entry

```text
GET /api/metadata-runtime-support/v1/cache/entries/{keyHash}
```

Returns metadata only.

---

# Part XV — Reconciliation APIs

---

## 101. Start Reconciliation

```text
POST /api/metadata-runtime-admin/v1/reconciliation-runs
```

Representative types:

- package-object integrity;
- activation eligibility;
- provider compatibility;
- outbox;
- cache generation;
- archive inventory.

---

## 102. Get Reconciliation Run

```text
GET /api/metadata-runtime/v1/reconciliation-runs/{runId}
```

---

## 103. List Findings

```text
GET /api/metadata-runtime/v1/reconciliation-runs/{runId}/findings
```

---

## 104. Request Repair

```text
POST /api/metadata-runtime-admin/v1/reconciliation-findings/{findingId}/repair-requests
```

Repair invokes owning commands.

---

## 105. Resolve Finding

```text
POST /api/metadata-runtime-admin/v1/reconciliation-findings/{findingId}/commands/resolve
```

Requires evidence.

---

# Part XVI — Support APIs

---

## 106. Support Session Requirement

Support APIs require an active scoped support session.

---

## 107. Inspect Package Impact

```text
GET /api/metadata-runtime-support/v1/packages/{packageId}/impact
```

Returns affected:

- activations;
- tenants;
- providers;
- rollback relationships;
- scheduled use.

---

## 108. Inspect Activation Explanation

```text
GET /api/metadata-runtime-support/v1/activations/{activationId}/explanation
```

---

## 109. Inspect Resolution Explanation

```text
GET /api/metadata-runtime-support/v1/resolutions/{resolutionId}/explanation
```

---

## 110. Inspect Provider Health Context

```text
GET /api/metadata-runtime-support/v1/providers/{providerId}/health-context
```

---

## 111. Support Restrictions

Support APIs shall:

- remain read-only by default;
- mask restricted fields;
- enforce tenant scope;
- record reason;
- audit every access;
- expire with the support session.

---

# Part XVII — Asynchronous Operations

---

## 112. Operation Resource

Long-running tasks return:

```text
202 Accepted
Location: /api/metadata-runtime/v1/operations/{operationId}
```

---

## 113. Operation Fields

```text
operationId
operationType
status
resourceType
resourceId
progress
startedAt
completedAt
error
resultLinks
correlationId
```

---

## 114. Operation Status

Suggested states:

```text
PENDING
RUNNING
SUCCEEDED
FAILED
CANCELLED
PARTIALLY_SUCCEEDED
```

---

## 115. Get Operation

```text
GET /api/metadata-runtime/v1/operations/{operationId}
```

---

## 116. Cancel Operation

```text
POST /api/metadata-runtime-admin/v1/operations/{operationId}/commands/cancel
```

Cancellation is best effort and may be rejected after irreversible boundaries.

---

## 117. Operation Retention

Completed operations are retained according to operational and audit policy.

---

# Part XVIII — Pagination, Filtering, and Sorting

---

## 118. Pagination

Cursor pagination is preferred for large collections.

Representative parameters:

```text
pageSize
cursor
```

---

## 119. Page Size

Page size shall be bounded.

The response may include:

```json
{
  "items": [],
  "page": {
    "nextCursor": "opaque",
    "hasMore": false,
    "pageSize": 50
  }
}
```

---

## 120. Filtering

Filters shall be:

- documented;
- indexed where used frequently;
- bounded;
- tenant-safe;
- protected from arbitrary query construction.

---

## 121. Sorting

Supported sort fields are explicitly allowlisted.

---

## 122. Cursor Security

Cursors are opaque and validated.

A cursor from one tenant or filter set shall not be reusable in another context.

---

# Part XIX — Idempotency

---

## 123. Required Idempotency

Idempotency keys should be required for:

- package registration;
- promotion requests;
- activation creation;
- rollback requests;
- provider registration;
- cache preload;
- broad invalidation;
- reconciliation start;
- export request.

---

## 124. Idempotency Scope

The uniqueness scope includes:

- tenant where applicable;
- operation;
- authenticated actor or service;
- idempotency key.

---

## 125. Request Hash

The server stores a request hash.

Same key plus different request returns:

```text
409 Conflict
```

with:

```text
IDEMPOTENCY_KEY_REUSED_WITH_DIFFERENT_REQUEST
```

---

## 126. Idempotency Response

A replay returns the original resource or operation result.

---

# Part XX — Optimistic Concurrency

---

## 127. ETag Usage

Mutable resources expose ETag.

Examples:

- package lifecycle;
- promotion;
- activation;
- provider lifecycle;
- policy lifecycle;
- reconciliation finding.

---

## 128. `If-Match`

Commands changing mutable state require `If-Match` where concurrent updates are possible.

---

## 129. Stale Update

A stale ETag returns:

```text
412 Precondition Failed
```

with:

```text
RESOURCE_VERSION_MISMATCH
```

---

## 130. Immutable Package Content

Package content itself has no update operation.

Concurrency applies only to package lifecycle metadata.

---

# Part XXI — Authentication and Authorization

---

## 131. Authentication Schemes

OpenAPI should define approved schemes for:

- human interactive access;
- service-to-service access;
- provider service access;
- support access.

---

## 132. Scope Documentation

Each operation documents required permissions.

---

## 133. Tenant Authorization

Every tenant-scoped request validates:

- token or service authority;
- requested tenant;
- resource tenant;
- support session where applicable.

---

## 134. Environment Authorization

Production administration requires production-specific permission.

---

## 135. Separation of Duties

The API layer enforces:

- requester versus approver;
- publisher versus activator;
- support versus mutation;
- provider operator versus package publisher.

---

## 136. Step-Up Authentication

Step-up may be required for:

- production activation;
- rollback;
- package revocation;
- provider suspension;
- broad invalidation;
- package export.

---

# Part XXII — Rate Limiting and Abuse Protection

---

## 137. Rate Profiles

Rate profiles may differ for:

- resolution;
- historical resolution;
- package delivery;
- administration;
- support;
- reconciliation.

---

## 138. Tenant Fairness

Limits may apply by:

- service identity;
- tenant;
- endpoint;
- artifact type;
- operation type.

---

## 139. Candidate Protection

Resolution requests are bounded by:

- registered dimensions;
- payload size;
- candidate count;
- historical range;
- explanation size.

---

## 140. `429` Response

Rate-limit responses should include retry guidance where safe.

---

# Part XXIII — API Versioning

---

## 141. Major Versioning

Base path major version:

```text
/v1
```

Breaking changes require a new major version.

---

## 142. Additive Changes

Backward-compatible additions include:

- new optional response field;
- new endpoint;
- new optional request field with safe default;
- new error metadata;
- new filter.

---

## 143. Breaking Changes

Examples:

- removing field;
- changing meaning;
- making optional field required;
- changing identifier semantics;
- changing status codes;
- changing error code meaning;
- changing pagination model.

---

## 144. Schema Versioning

API version and package-manifest version are separate.

---

## 145. Provider Contract Versioning

Provider REST API version and provider contract version are separate.

---

# Part XXIV — Deprecation

---

## 146. Deprecation Policy

Deprecated endpoints or fields shall include:

- deprecation notice;
- replacement;
- removal date;
- migration guidance;
- telemetry on usage.

---

## 147. OpenAPI Deprecation

OpenAPI marks deprecated operations and fields.

---

## 148. Client Communication

Generated clients and release notes shall communicate deprecation.

---

## 149. Removal Gate

Removal requires:

- usage analysis;
- consumer migration;
- compatibility review;
- approval;
- major-version change where required.

---

# Part XXV — OpenAPI and Swagger

---

## 150. OpenAPI Ownership

Each logical API family has an owner.

The combined specification may be published as:

- one Metadata Runtime specification;
- separate administrative, runtime, provider, and support specifications.

---

## 151. Required OpenAPI Content

Every operation shall document:

- summary;
- description;
- security;
- permission;
- tenant behavior;
- request schema;
- response schema;
- errors;
- idempotency;
- concurrency;
- rate limit;
- examples;
- deprecation.

---

## 152. Swagger UI

Swagger UI may be enabled in:

- local development;
- integration;
- contract certification;
- controlled staging.

Production access requires authentication and policy approval.

---

## 153. Generated Clients

Generated clients should be available for:

- TypeScript;
- Java;
- other approved consumer languages.

Generated code shall be versioned and tested.

---

## 154. OpenAPI Linting

Automated linting shall verify:

- naming;
- security declaration;
- error responses;
- operation IDs;
- tags;
- examples;
- schema reuse;
- deprecation;
- no undocumented endpoints.

---

# Part XXVI — Observability

---

## 155. Request Telemetry

Every request should record:

- endpoint;
- method;
- status;
- duration;
- tenant where permitted;
- caller service;
- operation ID;
- package or activation ID where applicable;
- correlation ID;
- error code.

---

## 156. Tracing

Traces should cross:

- API Gateway;
- Metadata Runtime API;
- database;
- Redis;
- object storage;
- Kafka outbox;
- Tenant Management;
- Audit Service;
- provider compatibility.

---

## 157. Metrics

API metrics should include:

- request rate;
- latency;
- error rate;
- authorization denial;
- tenant denial;
- idempotency replay;
- concurrency failure;
- operation duration;
- payload size;
- page size;
- rate-limit response;
- package-delivery bytes.

---

## 158. Sensitive Logging

Request and response bodies are not logged by default.

Headers containing tokens or temporary references are redacted.

---

# Part XXVII — Resilience

---

## 159. Timeout Policy

Each endpoint category has a bounded timeout.

Resolution should have the strictest latency budget.

Administrative long work uses asynchronous operations.

---

## 160. Retry Guidance

Safe retries include:

- idempotent reads;
- idempotent command replays;
- operation polling.

Unsafe blind retries include:

- commands without idempotency key;
- non-idempotent external side effects.

---

## 161. Dependency Failures

The API returns controlled errors when:

- PostgreSQL unavailable;
- Redis unavailable;
- object storage unavailable;
- Tenant Management unavailable;
- Audit Service unavailable;
- Kafka unavailable.

The response indicates retryability without exposing internals.

---

## 162. Redis Degradation

Resolution may continue through authoritative stores.

The response may include internal telemetry indicating degraded cache, but public behavior remains stable.

---

# Part XXVIII — API Events and Correlation

---

## 163. State Change and Events

State-changing APIs commit:

- authoritative state;
- transition;
- outbox event;

in one local transaction.

---

## 164. Correlation

The API correlation ID propagates to:

- outbox event;
- audit record;
- Temporal workflow where used;
- provider request;
- logs;
- traces.

---

## 165. Causation

Commands triggered by prior events or operations preserve causation ID.

---

# Part XXIX — Testing Strategy

---

## 166. API Test Categories

- OpenAPI lint tests;
- schema validation tests;
- generated-client compile tests;
- controller tests;
- security tests;
- tenant-isolation tests;
- authorization-matrix tests;
- idempotency tests;
- concurrency tests;
- pagination tests;
- filtering tests;
- error-contract tests;
- operation-resource tests;
- package-delivery tests;
- rate-limit tests;
- performance tests;
- resilience tests;
- backward-compatibility tests.

---

## 167. Contract Tests

Consumer-provider contract tests shall cover:

- Product Studio to package registration;
- runtime clients to resolution;
- providers to package delivery;
- administrative UI to activation APIs;
- release tooling to promotion APIs;
- support tooling to explanation APIs.

---

## 168. Negative Tests

Tests shall attempt:

- missing authentication;
- invalid tenant;
- cross-tenant resource ID;
- package mutation;
- stale ETag;
- reused idempotency key with changed request;
- activation of revoked package;
- unsupported provider;
- malformed cursor;
- hidden-field mass assignment;
- oversized payload;
- unsupported content type;
- unauthorized support access;
- broad invalidation without privilege.

---

## 169. Generated Client Tests

Generated clients shall:

- compile;
- deserialize success and error responses;
- propagate correlation;
- support ETag;
- support idempotency key;
- support operation polling;
- preserve optional fields.

---

## 170. Backward Compatibility Tests

OpenAPI diff tooling should detect:

- removed endpoint;
- removed field;
- requiredness change;
- type change;
- status-code change;
- error-contract break;
- security-scope change.

---

## 171. Performance Tests

Measure:

- cache-hit resolution;
- cache-miss resolution;
- package metadata read;
- package delivery;
- activation listing;
- operation polling;
- large package manifest response;
- concurrent tenants.

---

## 172. Architecture Fitness Functions

Automated controls should verify:

- every endpoint appears in OpenAPI;
- every secured endpoint declares authentication;
- every tenant-scoped endpoint validates tenant;
- every command declares idempotency requirements;
- every mutable command uses ETag where required;
- package content has no update endpoint;
- runtime resolution cannot invoke administration;
- support APIs are separately authorized;
- errors use the standard contract;
- long-running work uses operation resources;
- temporary package references are never logged;
- generated clients compile;
- breaking OpenAPI changes fail the pipeline.

---

# Part XXX — Governance

---

## 173. API Ownership

Named owners are required for:

- package APIs;
- activation APIs;
- resolution APIs;
- package delivery;
- provider APIs;
- compatibility APIs;
- cache APIs;
- support APIs;
- operation resources;
- OpenAPI publication;
- generated clients.

---

## 174. API Change Review

A change requires review when it affects:

- security;
- tenant context;
- lifecycle semantics;
- idempotency;
- concurrency;
- error codes;
- package delivery;
- support access;
- provider compatibility;
- backward compatibility.

---

## 175. New Endpoint Admission

A new endpoint requires:

- owning capability;
- business use case;
- authorization;
- tenant behavior;
- request and response schemas;
- errors;
- tests;
- observability;
- deprecation plan.

---

## 176. Error Code Governance

A new error code requires:

- owner;
- stable meaning;
- retryability;
- HTTP status;
- consumer guidance;
- test coverage.

---

## 177. Exception Governance

Exceptions require:

- documented reason;
- risk assessment;
- compensating control;
- owner;
- expiry;
- approval;
- audit.

---

# Part XXXI — Risks and Trade-Offs

---

## 178. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| API-001 | Administrative and runtime APIs share privileges | Security exposure | Separate permissions and route groups |
| API-002 | Package update endpoint is introduced | Immutability violation | Command-only lifecycle changes |
| API-003 | Tenant header is trusted directly | Cross-tenant access | Server-side authority validation |
| API-004 | Idempotency is omitted | Duplicate package or activation | Required idempotency keys |
| API-005 | ETag is ignored | Lost update | `If-Match` enforcement |
| API-006 | Errors expose internal details | Security leakage | Standard protected errors |
| API-007 | Long work remains synchronous | Timeouts and retries | Operation resources |
| API-008 | Swagger UI is exposed broadly | Information disclosure | Controlled access |
| API-009 | Support API becomes mutation path | Governance bypass | Read-only scoped support contract |
| API-010 | Pagination cursor crosses tenant | Data exposure | Tenant-bound opaque cursors |
| API-011 | Provider delivery reference is logged | Package exposure | Redaction and short lifetime |
| API-012 | OpenAPI drifts from implementation | Consumer failure | Continuous conformance tests |

---

## 179. Trade-Offs

### 179.1 Command Subresources versus Generic Updates

Command subresources are more verbose.

They improve security, audit, and lifecycle clarity.

### 179.2 Synchronous versus Asynchronous Validation

Synchronous validation is simpler for small work.

Operation resources are safer for deep verification and reconciliation.

### 179.3 One Specification versus Several

One OpenAPI specification simplifies discovery.

Separate specifications improve privilege and ownership boundaries.

### 179.4 Rich Error Detail versus Security

Detailed errors improve usability.

Privileged support APIs should carry deeper diagnostics while public APIs remain minimal.

### 179.5 Cursor versus Offset Pagination

Cursor pagination improves stability and scale.

Offset pagination is simpler but weaker for large changing datasets.

---

# Part XXXII — Decisions Confirmed

---

## 180. API Contract Decisions

This document confirms:

1. Metadata Runtime synchronous APIs use REST and OpenAPI.
2. Administrative, runtime, delivery, provider, support, and operational APIs are distinct.
3. Package content has no update endpoint.
4. Lifecycle changes use explicit command subresources.
5. Tenant context is validated server-side.
6. Create and high-impact commands use idempotency keys.
7. Mutable aggregates use ETag and `If-Match`.
8. Long-running work uses operation resources.
9. Errors use a stable Problem Details-compatible contract.
10. Resolution returns exact package, activation, provider, and policy evidence.
11. Package Delivery separately authorizes transfer of package bytes.
12. Support APIs are scoped, read-only by default, and audited.
13. Cursor pagination is preferred.
14. OpenAPI conformance and backward compatibility are continuously tested.
15. Swagger UI is available only in controlled environments.

---

# Part XXXIII — Follow-On Documents

---

## 181. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/11-observability-and-operations.md`
2. `metadata-runtime/12-test-strategy.md`
3. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXXIV — Review and Approval

---

## 182. Review Questions

1. Are API categories clearly separated?
2. Are URI and media conventions consistent?
3. Are common headers sufficient?
4. Is the error contract stable and secure?
5. Are package APIs complete?
6. Are verification and promotion APIs complete?
7. Are activation APIs safe and governed?
8. Is runtime resolution deterministic and explicit?
9. Is package delivery securely separated?
10. Are provider and compatibility APIs complete?
11. Are cache and reconciliation APIs appropriately privileged?
12. Are support APIs constrained?
13. Are asynchronous operation resources sufficient?
14. Are pagination and filtering bounded?
15. Are idempotency and concurrency complete?
16. Are security and rate controls sufficient?
17. Are versioning and deprecation practical?
18. Are OpenAPI and Swagger governance complete?
19. Are tests and fitness functions enforceable?
20. Is the next document sequence correct?

---

## 183. Approval Criteria

This document may move from `Draft` to `Review` when:

- principles;
- categories;
- conventions;
- headers;
- responses;
- errors;
- package APIs;
- verification;
- promotion;
- activation;
- resolution;
- delivery;
- provider;
- compatibility;
- cache;
- reconciliation;
- support;
- operations;
- pagination;
- idempotency;
- concurrency;
- security;
- rate limiting;
- versioning;
- deprecation;
- OpenAPI;
- observability;
- resilience;
- testing;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Runtime API Architect approves;
- Metadata Runtime Platform Architect approves;
- Security Architect approves;
- Product Studio API Owner approves;
- Runtime Provider Owners approve;
- Operations Architect approves;
- Quality Architect approves;
- OpenAPI ownership is assigned;
- generated-client ownership is assigned;
- API Gateway route policy is approved;
- required API-contract ADRs are accepted.

---

## 184. References

### 184.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- [`06-runtime-provider-contract.md`](./06-runtime-provider-contract.md)
- [`07-cache-architecture.md`](./07-cache-architecture.md)
- [`08-security-model.md`](./08-security-model.md)
- [`09-data-model.md`](./09-data-model.md)
- Product Studio and platform documents referenced in Section 2;
- future Metadata Runtime documents listed in Section 181.

### 184.2 External References

- OpenAPI Specification
- JSON Schema
- Problem Details for HTTP APIs
- PostgreSQL
- Redis
- Apache Kafka
- OpenTelemetry
- Resilience4j
- Temporal durable-execution principles
- Docker
- Testcontainers
