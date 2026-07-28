# Product Studio API Contracts
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: PST-API-010  
Owner: Product Studio API Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the REST API contract architecture for Product Studio within the Metadata-Driven Enterprise Digital Platform.

It establishes the resource model, command model, query model, security context, tenancy rules, concurrency controls, idempotency behavior, error model, pagination, filtering, versioning, validation, publication, promotion, activation, registry, preview, simulation, migration, export, observability, and OpenAPI governance for Product Studio APIs.

The API contract is the authoritative synchronous integration boundary between:

- Product Studio frontend;
- designer plugins through Studio host services;
- Product Studio backend modules;
- Metadata Service;
- Audit Service;
- Identity Platform;
- Tenant Management;
- validation and preview providers;
- Integration Hub;
- runtime-provider registries;
- support and release tooling.

Product Studio synchronous APIs shall use REST and JSON.

Kafka events may support asynchronous notifications and downstream processing.

Temporal may coordinate durable multi-step operations such as publication, promotion, activation, migration, and bulk validation.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- [`03-artifact-model.md`](./03-artifact-model.md)
- [`04-designer-plugin-contract.md`](./04-designer-plugin-contract.md)
- [`05-component-registry.md`](./05-component-registry.md)
- [`06-preview-and-simulation.md`](./06-preview-and-simulation.md)
- [`07-publication-and-promotion.md`](./07-publication-and-promotion.md)
- [`08-studio-security-model.md`](./08-studio-security-model.md)
- [`09-studio-data-model.md`](./09-studio-data-model.md)

It is governed by the platform architecture, security, tenancy, integration, data, and observability principles.

---

## 3. Audience

Primary readers include:

- Product Studio API architects;
- backend and frontend engineers;
- designer-plugin developers;
- metadata architects;
- security architects;
- QA engineers;
- integration engineers;
- operations engineers;
- support-tool developers;
- OpenAPI documentation owners.

---

## 4. Scope

### 4.1 In Scope

- URL and resource conventions;
- HTTP methods;
- security and tenant context;
- workspace, artifact, draft, and revision APIs;
- validation, review, and approval APIs;
- preview and simulation APIs;
- registry and discovery APIs;
- publication, promotion, and activation-request APIs;
- migration, documentation, import, and export APIs;
- concurrency;
- idempotency;
- pagination and filtering;
- errors;
- API versioning;
- OpenAPI;
- events;
- testing;
- governance.

### 4.2 Out of Scope

- final generated OpenAPI files;
- exact controller implementation;
- final API Gateway routes;
- complete Metadata Service APIs;
- complete Integration Hub APIs;
- final public developer portal.

---

## 5. API Objectives

The API contract shall:

1. Expose stable resource-oriented contracts.
2. Preserve tenant isolation.
3. Separate commands from queries conceptually.
4. Support optimistic concurrency.
5. Support idempotent command submission.
6. Avoid leaking persistence entities.
7. Preserve revision and publication immutability.
8. Support long-running operation tracking.
9. Provide machine-readable errors.
10. Support generated TypeScript clients.
11. Support governed OpenAPI documentation.
12. Preserve design-time and runtime separation.
13. Support compatibility evolution.
14. Expose end-to-end correlation.
15. Support audit and observability.
16. Support future artifact types without endpoint proliferation.

---

# Part I — API Principles

## 6. Core Principles

| Principle | Statement |
|---|---|
| REST Is the Synchronous Contract | Product Studio synchronous APIs use REST and JSON |
| Resources Are Stable | URLs identify business resources rather than database tables |
| Commands Are Explicit | High-impact lifecycle transitions use explicit command endpoints |
| Queries Are Side-Effect Free | Query endpoints do not mutate state |
| Tenant Context Is Trusted | Client input cannot establish tenant authority |
| Concurrency Is Checked | Mutable aggregates use version or revision preconditions |
| Idempotency Is Supported | Retried commands do not create duplicate effects |
| Published State Is Immutable | APIs never edit published versions |
| Errors Are Machine-Readable | Error codes and correlation are standardized |
| Long Operations Are Trackable | Publication, promotion, activation, and migration expose status resources |
| OpenAPI Is Mandatory | Every supported operation appears in governed OpenAPI |
| Audit Is Built In | Privileged and lifecycle-changing actions are auditable |

---

# Part II — API Topology

## 7. Logical API Families

1. Context API;
2. Workspace API;
3. Artifact API;
4. Revision API;
5. Validation API;
6. Review and Approval API;
7. Preview and Simulation API;
8. Registry API;
9. Publication API;
10. Promotion API;
11. Activation Request API;
12. Migration API;
13. Documentation API;
14. Import and Export API;
15. Search and Discovery API;
16. Support API.

```mermaid
flowchart LR
    Frontend["Product Studio Frontend"]
    Plugins["Designer Plugins"]
    Gateway["API Gateway"]
    Studio["Product Studio REST APIs"]
    Identity["Identity Platform"]
    Tenant["Tenant Management"]
    Metadata["Metadata Service"]
    Audit["Audit Service"]
    Kafka["Kafka"]
    Temporal["Temporal"]
    Providers["Validation and Preview Providers"]

    Plugins --> Frontend
    Frontend --> Gateway
    Gateway --> Studio
    Studio --> Identity
    Studio --> Tenant
    Studio --> Metadata
    Studio --> Audit
    Studio --> Kafka
    Studio --> Temporal
    Studio --> Providers
```

Designer plugins call APIs through host-provided frontend services. They shall not construct arbitrary backend calls.

---

# Part III — URL and HTTP Conventions

## 8. Base Path

```text
/api/product-studio/v1
```

Major API versions appear in the base path.

## 9. Resource Naming

Use lowercase plural nouns and hyphen-separated words:

```text
/workspaces
/artifacts
/artifact-revisions
/validation-runs
/review-requests
/publication-requests
/activation-requests
/component-definitions
```

## 10. HTTP Methods

| Method | Intended Use |
|---|---|
| GET | Retrieve resource or collection |
| POST | Create resource or submit command |
| PUT | Replace complete mutable resource where appropriate |
| PATCH | Apply controlled partial update |
| DELETE | Request logical deletion where policy permits |

Immutable revisions and published versions do not support mutation methods.

## 11. Explicit Commands

Examples:

```text
POST /artifacts/{artifactId}/commands/request-review
POST /review-requests/{reviewRequestId}/commands/approve
POST /workspaces/{workspaceId}/commands/freeze
POST /publication-requests
POST /activation-requests
POST /migration-requests
```

Explicit commands improve authorization, lifecycle clarity, audit, and error handling.

---

# Part IV — Request Context

## 12. Authentication Context

Every protected request resolves:

- principal ID;
- identity type;
- tenant membership;
- roles;
- permissions;
- authentication strength;
- support session where applicable.

Client-supplied user IDs are never authoritative.

## 13. Tenant Context

The selected tenant may be expressed through an approved header such as:

```text
X-Tenant-Id
```

The backend validates it against authenticated membership.

The header requests context; it does not prove authority.

## 14. Correlation Context

Supported headers should include:

```text
traceparent
X-Correlation-Id
X-Request-Id
```

Missing correlation values may be generated by the gateway or service.

## 15. Idempotency

Retriable command endpoints should accept:

```text
Idempotency-Key
```

The key is scoped by tenant, caller, operation, and target where applicable.

## 16. Conditional Updates

Mutable-resource updates should accept:

```text
If-Match
```

The ETag represents aggregate version, current revision, or content hash.

---

# Part V — Responses and Errors

## 17. Resource Response

```json
{
  "artifactId": "art_123",
  "artifactTypeId": "form",
  "lifecycleStatus": "DRAFT",
  "currentDraftId": "drf_456",
  "aggregateVersion": 12,
  "links": {
    "self": "/api/product-studio/v1/artifacts/art_123",
    "drafts": "/api/product-studio/v1/artifacts/art_123/drafts"
  }
}
```

## 18. Collection Response

```json
{
  "items": [],
  "page": {
    "size": 50,
    "nextCursor": "opaque-cursor",
    "hasMore": false
  }
}
```

## 19. Long-Running Operation Response

Long operations return `202 Accepted`:

```json
{
  "operationId": "pubreq_123",
  "operationType": "PUBLICATION",
  "status": "PENDING",
  "statusUrl": "/api/product-studio/v1/publication-requests/pubreq_123"
}
```

## 20. Error Envelope

A Problem Details-compatible structure is recommended:

```json
{
  "type": "https://errors.example.com/product-studio/revision-conflict",
  "title": "Revision conflict",
  "status": 409,
  "code": "REVISION_CONFLICT",
  "detail": "The draft changed after the supplied base revision.",
  "correlationId": "corr_789",
  "errors": [
    {
      "field": "baseRevisionId",
      "code": "STALE_REVISION",
      "message": "Reload or merge before saving."
    }
  ]
}
```

## 21. Error Categories

| Category | Typical Status |
|---|---:|
| Request validation | 400 or 422 |
| Authentication | 401 |
| Authorization | 403 |
| Not found | 404 |
| Conflict | 409 |
| Precondition failed | 412 |
| Rate limit | 429 |
| Dependency unavailable | 502 or 503 |
| Internal failure | 500 |

## 22. Stable Error Codes

```text
TENANT_CONTEXT_REQUIRED
TENANT_SCOPE_MISMATCH
WORKSPACE_NOT_FOUND
WORKSPACE_FROZEN
ARTIFACT_NOT_FOUND
ARTIFACT_TYPE_UNSUPPORTED
DRAFT_NOT_FOUND
REVISION_CONFLICT
REVISION_IMMUTABLE
VALIDATION_BLOCKING
REVIEW_POLICY_NOT_SATISFIED
APPROVAL_REQUIRED
SEPARATION_OF_DUTIES_VIOLATION
DEPENDENCY_INCOMPATIBLE
PLUGIN_INCOMPATIBLE
COMPONENT_RETIRED
PREVIEW_SIDE_EFFECT_PROHIBITED
PUBLICATION_ALREADY_IN_PROGRESS
PACKAGE_HASH_MISMATCH
PROMOTION_POLICY_FAILED
ACTIVATION_CONFLICT
MIGRATION_REQUIRED
EXPORT_NOT_AUTHORIZED
IDEMPOTENCY_KEY_REUSED_WITH_DIFFERENT_REQUEST
```

Raw stack traces and secrets shall not appear in responses.

---

# Part VI — Context and Workspace APIs

## 23. Current Context

```text
GET /context
```

Returns:

- current user summary;
- available tenants;
- selected tenant;
- permissions;
- entitlements;
- Studio version;
- locale;
- timezone;
- environment.

## 24. Capability Discovery

```text
GET /context/capabilities
```

Capabilities are filtered by tenant, permission, entitlement, and environment.

## 25. Create Workspace

```text
POST /workspaces
```

```json
{
  "workspaceKey": "motor-v2-development",
  "name": "Motor Product V2",
  "workspaceType": "PRODUCT_DEVELOPMENT",
  "reviewPolicyId": "review-policy-standard",
  "targetEnvironment": "integration",
  "classification": "INTERNAL"
}
```

Requires tenant context, permission, and idempotency key.

## 26. Workspace Queries and Updates

```text
GET /workspaces/{workspaceId}
GET /workspaces?status=ACTIVE&type=PRODUCT_DEVELOPMENT&cursor=...
PATCH /workspaces/{workspaceId}
POST /workspaces/{workspaceId}/commands/freeze
```

PATCH requires `If-Match`.

## 27. Workspace Members

```text
GET /workspaces/{workspaceId}/members
POST /workspaces/{workspaceId}/members
PATCH /workspaces/{workspaceId}/members/{membershipId}
DELETE /workspaces/{workspaceId}/members/{membershipId}
```

Workspace roles cannot grant privileges beyond platform policy.

---

# Part VII — Artifact and Revision APIs

## 28. Create Artifact

```text
POST /artifacts
```

```json
{
  "workspaceId": "wrk_123",
  "artifactKey": "proposal-form",
  "artifactTypeId": "form",
  "displayName": "Motor Proposal Form",
  "namespace": "insurance.motor",
  "classification": "INTERNAL"
}
```

Creates artifact identity, initial draft, optional initial revision, audit, and outbox event.

## 29. Artifact Queries

```text
GET /artifacts/{artifactId}
GET /artifacts?workspaceId=...&artifactTypeId=form&status=DRAFT&query=proposal
```

Search is tenant-, workspace-, permission-, and classification-aware.

## 30. Update Artifact Metadata

```text
PATCH /artifacts/{artifactId}
```

Mutable fields may include display name, description, tags, and ownership references.

Stable identity and tenant scope require dedicated migration or administrative commands.

## 31. Get Draft

```text
GET /drafts/{draftId}
```

Returns current revision, branch, status, base publication, allowed actions, and aggregate version.

## 32. Create Revision

```text
POST /drafts/{draftId}/revisions
```

```json
{
  "baseRevisionId": "rev_100",
  "content": {},
  "contentHash": "sha256:...",
  "changeSummary": "Add driver-history stage",
  "plugin": {
    "pluginId": "product-studio.form-designer",
    "pluginVersion": "1.3.0"
  },
  "schema": {
    "schemaId": "form",
    "schemaVersion": "2.0.0"
  }
}
```

The backend checks permission, tenant, base revision, schema, size, and compatibility.

## 33. Revision Conflict

A stale base revision returns `409 Conflict` with:

- current revision ID;
- submitted base revision ID;
- comparison link;
- merge guidance.

The server never overwrites silently.

## 34. Revision Queries and Commands

```text
GET /artifact-revisions/{revisionId}
POST /artifact-revisions/commands/compare
POST /drafts/{draftId}/commands/restore-revision
POST /drafts/{draftId}/commands/create-branch
```

Restoration creates a new revision and preserves history.

---

# Part VIII — Validation, Review, and Approval

## 35. Request Validation

```text
POST /validation-runs
```

```json
{
  "artifactId": "art_123",
  "revisionId": "rev_105",
  "validationPolicyId": "publication-readiness",
  "mode": "FULL"
}
```

Modes may include:

- FAST;
- FULL;
- PUBLICATION;
- MIGRATION;
- SECURITY;
- TENANT_COMPATIBILITY.

## 36. Validation Queries

```text
GET /validation-runs/{validationRunId}
GET /validation-runs/{validationRunId}/results?severity=ERROR&cursor=...
POST /validation-runs/{validationRunId}/commands/cancel
```

Results remain bound to exact content and dependency hashes.

## 37. Request Review

```text
POST /review-requests
```

The request includes artifact, revision, policy, proposed reviewers, due date, and message.

## 38. Review Commands

```text
GET /review-requests/{reviewRequestId}
POST /review-requests/{reviewRequestId}/comments
POST /review-requests/{reviewRequestId}/commands/request-changes
POST /review-requests/{reviewRequestId}/commands/approve
POST /review-requests/{reviewRequestId}/commands/reject
```

Approval checks:

- assigned reviewer;
- reviewer role;
- exact revision;
- passing validation;
- separation of duties;
- unresolved blocking comments;
- policy.

Approval returns an immutable approval record bound to the content hash.

---

# Part IX — Preview and Simulation APIs

## 39. Create Preview Session

```text
POST /preview-sessions
```

```json
{
  "artifactId": "art_123",
  "revisionId": "rev_105",
  "scenarioId": "scn_001",
  "previewProfile": "INTEGRATION_SANDBOX",
  "locale": "en-CA",
  "timezone": "America/Vancouver"
}
```

## 40. Preview Preconditions

The backend verifies:

- tenant;
- preview permission;
- revision and dependencies;
- provider availability;
- side-effect policy;
- input classification.

## 41. Preview Operations

```text
POST /preview-sessions/{previewSessionId}/inputs
POST /preview-sessions/{previewSessionId}/commands/execute
GET /preview-sessions/{previewSessionId}
GET /preview-sessions/{previewSessionId}/trace
GET /preview-sessions/{previewSessionId}/assertions
POST /preview-sessions/{previewSessionId}/commands/cancel
```

Large inputs may use object upload.

## 42. Attach Preview Evidence

```text
POST /review-requests/{reviewRequestId}/preview-evidence
```

Only immutable completed evidence may be attached.

---

# Part X — Registry and Discovery APIs

## 43. Artifact Types and Plugins

```text
GET /registry/artifact-types
GET /registry/artifact-types/{artifactTypeId}
GET /registry/designer-plugins?artifactTypeId=form&hostVersion=1.4.0
```

## 44. Component Discovery

```text
GET /registry/components?artifactTypeId=form&category=FORM_INPUT&pluginVersion=1.3.0
```

The backend filters by:

- tenant policy;
- permission;
- entitlement;
- artifact schema;
- plugin compatibility;
- runtime availability;
- lifecycle.

## 45. Compatibility Evaluation

```text
POST /registry/compatibility-evaluations
```

The request may include artifact type, schema, plugin, components, runtime providers, environment, and tenant.

## 46. Registry Administration

Privileged operations may include:

```text
POST /registry/artifact-type-versions
POST /registry/designer-plugin-versions
POST /registry/component-versions
POST /registry/runtime-provider-versions
POST /registry/validator-versions
```

Lifecycle commands are explicit:

```text
POST /registry/components/{componentId}/versions/{version}/commands/deprecate
POST /registry/designer-plugins/{pluginId}/versions/{version}/commands/suspend
```

---

# Part XI — Publication and Promotion APIs

## 47. Create Publication Request

```text
POST /publication-requests
```

```json
{
  "artifactId": "art_123",
  "revisionId": "rev_105",
  "requestedVersion": "2.0.0",
  "validationRunId": "val_200",
  "approvalRecordId": "apr_300",
  "releaseLine": "motor-2026"
}
```

## 48. Publication Preconditions

The backend verifies:

- exact revision and hash;
- approval binding;
- validation evidence;
- dependency closure;
- runtime-provider compatibility;
- tenant policy;
- secret scan;
- version rules;
- no conflicting operation.

## 49. Publication Status

```text
GET /publication-requests/{publicationRequestId}
GET /publication-requests/{publicationRequestId}/steps
```

Statuses may include:

- Pending;
- Validating;
- Locking Dependencies;
- Building Package;
- Registering Metadata;
- Publishing Event;
- Completed;
- Failed;
- Cancelled.

## 50. Publication Commands

```text
POST /publication-requests/{publicationRequestId}/commands/cancel
POST /publication-requests/{publicationRequestId}/commands/retry
```

Retry is allowed only for a safe failed state and unchanged evidence.

## 51. Package Queries

```text
GET /packages/{packageId}
GET /packages/{packageId}/manifest
GET /packages/{packageId}/integrity
```

Package downloads require explicit export permission.

## 52. Promotion Request

```text
POST /packages/{packageId}/promotion-requests
```

```json
{
  "sourceStage": "integration",
  "targetStage": "staging",
  "evidenceRefs": ["test_123"],
  "releaseNote": "Motor Product V2 candidate"
}
```

Promotion never changes package content.

## 53. Promotion Status

```text
GET /promotion-requests/{promotionRequestId}
```

Production promotion may require separate approval evidence.

---

# Part XII — Activation Request APIs

## 54. Create Activation Request

```text
POST /activation-requests
```

```json
{
  "packageId": "pkg_123",
  "environment": "production",
  "tenantId": "ten_001",
  "effectiveFrom": "2026-09-01T00:00:00Z",
  "channel": "broker-portal",
  "locale": "en-CA",
  "rolloutGroup": "pilot",
  "overlayRefs": ["ovl_100"],
  "rollbackPackageId": "pkg_100"
}
```

## 55. Activation Preconditions

The backend verifies:

- permission;
- production approval;
- tenant entitlement;
- package promotion;
- compatibility;
- effective dates;
- overlays;
- overlap;
- rollback readiness.

Product Studio owns the request. Metadata Service owns the activation used by runtime.

## 56. Activation Status

```text
GET /activation-requests/{activationRequestId}
```

The completed response includes the Metadata Service activation reference.

## 57. Rollback Request

```text
POST /rollback-requests
```

Rollback activates a prior immutable package and preserves historical activation records.

---

# Part XIII — Migration, Documentation, Import, and Export

## 58. Migration Evaluation

```text
POST /migration-evaluations
```

Evaluates artifact or package compatibility with target schema, plugin, provider, and tenant policy.

## 59. Migration Request

```text
POST /migration-requests
GET /migration-requests/{migrationRequestId}
GET /migration-requests/{migrationRequestId}/items
GET /migration-requests/{migrationRequestId}/report
```

Migration creates new drafts and revisions. It does not imply publication approval.

## 60. Documentation Request

```text
POST /documentation-requests
GET /documentation-requests/{documentationRequestId}
```

Documentation targets may include draft revision, published version, package, semantic diff, or dependency graph.

## 61. Import Session

```text
POST /import-sessions
POST /import-sessions/{importSessionId}/commands/validate
POST /import-sessions/{importSessionId}/commands/create-draft
```

Import validation checks:

- file type and size;
- malware scan;
- schema;
- tenant;
- provenance;
- references;
- secrets;
- compatibility.

Import never creates an active runtime artifact directly.

## 62. Export Request

```text
POST /export-requests
GET /export-requests/{exportRequestId}
```

Export requires permission, tenant scope, classification review, reason, audit, and retention.

Completed exports use short-lived signed access.

---

# Part XIV — Pagination, Filtering, and Search

## 63. Cursor Pagination

```text
?limit=50&cursor=opaque
```

Cursor pagination is preferred for large, changing collections.

## 64. Sorting

Use allowlisted fields:

```text
?sort=updatedAt:desc,name:asc
```

Arbitrary database expressions are prohibited.

## 65. Filtering

Use explicit fields:

```text
?status=ACTIVE
?artifactTypeId=form
?ownerId=...
?updatedFrom=...
```

## 66. Search Security

Full-text search shall be:

- tenant-aware;
- workspace-aware;
- permission-aware;
- classification-aware;
- server-filtered;
- based on a rebuildable index.

---

# Part XV — Concurrency and Idempotency

## 67. ETags

Mutable resources return ETags.

PATCH and critical mutation operations should require `If-Match`.

Missing required preconditions may return `428 Precondition Required`.

## 68. Revision Concurrency

Draft content uses `baseRevisionId`.

Aggregate metadata uses ETag.

A conflict response includes enough information for reload, compare, merge, or retry.

## 69. Idempotent Operations

Idempotency is required for:

- workspace creation;
- artifact creation;
- revision save;
- validation request;
- review request;
- publication request;
- promotion request;
- activation request;
- migration request;
- export request.

## 70. Idempotency Record

The server records:

- tenant;
- caller;
- key;
- operation;
- request hash;
- response reference;
- status;
- expiry.

The same key and request return the original result.

The same key with a different request returns conflict.

---

# Part XVI — Long-Running Operations

## 71. Operation Resource

```text
operationId
operationType
status
progress
currentStep
createdAt
startedAt
completedAt
requestedBy
resultRef
errorCode
```

## 72. Polling and Cancellation

Clients may poll with bounded frequency.

Cancellation semantics distinguish:

- cancellable;
- cancellation requested;
- cancelled;
- operation already completed;
- irreversible boundary crossed.

## 73. Retry

Safe retry is a command on the existing operation.

Idempotency prevents accidental parallel operations for the same intent.

---

# Part XVII — API Versioning and OpenAPI

## 74. API Versioning

Major versions appear in the URL.

Backward-compatible additions remain within the same major version.

Artifact schema version is separate from API version.

## 75. Breaking Changes

Breaking changes include:

- removing fields;
- changing meaning or type;
- incompatible requiredness;
- changed security expectations;
- changed lifecycle semantics;
- incompatible error behavior.

## 76. Deprecation

Deprecated operations shall document:

- replacement;
- deprecation date;
- removal target;
- migration guidance;
- usage telemetry.

## 77. OpenAPI Requirement

Every Product Studio REST operation shall appear in governed OpenAPI.

OpenAPI shall include:

- operation ID;
- summary and description;
- security;
- request and response schemas;
- error responses;
- examples;
- pagination;
- idempotency;
- concurrency;
- deprecation;
- tenant behavior.

## 78. Shared Schemas

Reusable schemas should include:

- Problem Details;
- Cursor Page;
- Operation Status;
- Artifact Reference;
- Revision Reference;
- Validation Result;
- Tenant Context Summary;
- Audit Reference.

## 79. Generated Clients

Approved OpenAPI may generate TypeScript clients.

Designer plugins consume wrapped host services rather than raw generated clients.

## 80. Swagger UI

Swagger UI may be exposed in controlled environments and protected administrative contexts.

Production exposure follows security policy.

---

# Part XVIII — Security and Observability

## 81. Authorization

Every operation declares required permissions.

Server-side object authorization validates tenant, workspace, classification, lifecycle, permission, and support scope.

## 82. Mass Assignment Protection

Create and PATCH endpoints use allowlisted request models.

Persistence entities are never bound directly.

## 83. Input Limits

APIs enforce:

- payload size;
- string length;
- page size;
- nesting depth;
- collection count;
- file size;
- preview duration;
- operation concurrency.

## 84. Sensitive Operations

Production activation, package export, registry administration, cross-tenant support, and revocation may require:

- step-up authentication;
- reason;
- approval;
- temporary privilege;
- audit.

## 85. Metrics

Monitor:

- request rate;
- error rate;
- latency;
- payload size;
- authorization denial;
- validation failure;
- conflict rate;
- idempotency reuse;
- long-operation duration;
- dependency failure;
- tenant throttling.

## 86. Tracing

Traces link gateway, Product Studio APIs, PostgreSQL, object storage, Temporal, Kafka, Metadata Service, validation providers, and preview providers.

## 87. Logging

Structured logs may include:

- operation ID;
- route;
- tenant ID where permitted;
- artifact ID;
- revision ID;
- publication request ID;
- activation request ID;
- correlation;
- error code.

Artifact content is not logged by default.

---

# Part XIX — Events

## 88. Event Families

Product Studio may publish:

- Workspace events;
- Artifact events;
- Revision events;
- Validation events;
- Review events;
- Registry events;
- Publication events;
- Promotion events;
- Activation-request events;
- Migration events;
- Export events.

## 89. Event Envelope

```text
eventId
eventType
eventVersion
occurredAt
tenantId
producer
correlationId
causationId
aggregateType
aggregateId
payload
```

Large and sensitive artifact content should be referenced rather than embedded.

Ordering is defined per aggregate when needed. Consumers shall not assume global ordering.

---

# Part XX — Testing

## 90. API Test Categories

- controller tests;
- request validation tests;
- authorization tests;
- tenant-isolation tests;
- OpenAPI contract tests;
- generated-client tests;
- concurrency tests;
- idempotency tests;
- error-contract tests;
- pagination tests;
- long-operation tests;
- event tests;
- security tests;
- performance tests.

## 91. Negative Tests

Tests shall attempt:

- missing tenant;
- manipulated tenant;
- stale ETag;
- stale revision;
- changed request under reused idempotency key;
- cross-tenant artifact ID;
- unauthorized publication;
- unauthorized activation;
- oversized payload;
- invalid cursor;
- hidden-field mass assignment;
- secret-like content.

## 92. Testcontainers

Integration testing should use Testcontainers for PostgreSQL, Kafka, Redis where relevant, and object-storage-compatible test services where practical.

## 93. Architecture Fitness Functions

Automated controls should verify:

- every endpoint appears in OpenAPI;
- every command declares permission;
- every tenant-scoped operation validates tenant;
- every mutable update uses concurrency control;
- every long-running command exposes a status resource;
- every idempotent operation accepts an idempotency key;
- every error uses the standard envelope;
- no API edits published versions;
- no plugin-facing API exposes secrets;
- every collection has bounded pagination;
- every privileged action emits audit;
- generated clients compile against approved OpenAPI.

---

# Part XXI — End-to-End Flow

## 94. Save, Validate, Review, Publish, and Activate

```mermaid
sequenceDiagram
    autonumber
    participant UI as Studio Frontend
    participant API as Product Studio API
    participant DB as Studio Database
    participant Temporal
    participant Metadata
    participant Kafka

    UI->>API: POST draft revision
    API->>DB: Insert immutable revision and update draft pointer
    API-->>UI: Revision created

    UI->>API: POST validation run
    API-->>UI: 202 validation operation
    API->>Temporal: Coordinate validation
    Temporal-->>API: Validation completed

    UI->>API: POST review request
    API->>DB: Create review
    UI->>API: POST approve command
    API->>DB: Store hash-bound approval

    UI->>API: POST publication request
    API->>Temporal: Start publication workflow
    Temporal->>Metadata: Register package
    Temporal->>Kafka: Publish ArtifactPublished
    API-->>UI: Publication completed

    UI->>API: POST activation request
    API->>Temporal: Start activation coordination
    Temporal->>Metadata: Create activation
    Temporal->>Kafka: Publish ArtifactActivated
    API-->>UI: Activation completed
```

---

# Part XXII — Risks and Trade-Offs

## 95. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| API-001 | Persistence entities leak into contracts | Tight coupling | Dedicated API models |
| API-002 | Tenant header is trusted | Cross-tenant breach | Membership validation |
| API-003 | Revision save lacks concurrency | Lost work | Base revision check |
| API-004 | Commands retry without idempotency | Duplicate effects | Idempotency records |
| API-005 | Publication is one blocking request | Timeout and ambiguity | Operation resource |
| API-006 | Errors expose internals | Security risk | Standard envelope |
| API-007 | Plugins call arbitrary endpoints | Governance bypass | Host-provided clients |
| API-008 | API and artifact versions are conflated | Upgrade confusion | Separate versions |
| API-009 | Collections are unbounded | Performance failure | Cursor pagination |
| API-010 | OpenAPI drifts from implementation | Client failures | Contract tests |
| API-011 | Activation endpoint owns runtime state | Boundary violation | Metadata Service ownership |
| API-012 | Search filtering occurs in frontend | Data exposure | Server-side filtering |

## 96. Trade-Offs

### 96.1 Resource Updates versus Commands

Resource updates suit ordinary mutable state.

Explicit commands suit meaningful lifecycle transitions.

### 96.2 Immediate Response versus Operation Resource

Small operations may complete synchronously.

Long or multi-step operations return trackable resources.

### 96.3 Generic Artifact APIs versus Type-Specific APIs

Generic APIs improve extensibility.

Type-specific semantics are supplied through registered providers.

### 96.4 Generated versus Handwritten Clients

Generated clients improve consistency.

Frontend host services wrap them to preserve plugin and UX boundaries.

---

# Part XXIII — Decisions Confirmed

## 97. Product Studio API Decisions

This document confirms:

1. Product Studio synchronous APIs use REST and JSON.
2. APIs are versioned through the base path.
3. API contracts do not expose persistence entities.
4. High-impact lifecycle transitions use explicit commands.
5. Tenant authority is validated server-side.
6. Draft saves use revision-based optimistic concurrency.
7. Mutable metadata updates use ETag preconditions.
8. Retriable commands support idempotency.
9. Long-running operations expose status resources.
10. Errors use a standard machine-readable envelope.
11. OpenAPI is mandatory.
12. Approved OpenAPI may generate TypeScript clients.
13. Publication and activation remain separate.
14. Metadata Service owns runtime activation records.
15. Designer plugins consume APIs through host services.

---

# Part XXIV — Follow-On Documents

## 98. Planned Documents

The next Product Studio documents are:

1. `product-studio/11-studio-frontend-architecture.md`
2. `product-studio/12-studio-test-strategy.md`
3. `product-studio/13-studio-delivery-roadmap.md`

---

# Part XXV — Review and Approval

## 99. Review Questions

1. Are API families complete?
2. Are resource and command conventions clear?
3. Is tenant context safely established?
4. Is the error contract sufficient?
5. Are workspace and artifact APIs complete?
6. Are revision concurrency rules safe?
7. Are validation and review APIs complete?
8. Is preview safely controlled?
9. Are registry APIs properly filtered?
10. Is publication modeled as a long operation?
11. Is promotion immutable?
12. Is activation ownership correctly separated?
13. Is migration non-destructive?
14. Are import and export secure?
15. Are pagination and filtering bounded?
16. Are idempotency and ETag rules sufficient?
17. Is API versioning clear?
18. Is OpenAPI governance complete?
19. Are testing and fitness functions enforceable?
20. Are follow-on documents correctly sequenced?

## 100. Approval Criteria

This document may move from `Draft` to `Review` when API principles, topology, resources, context, responses, errors, lifecycle APIs, concurrency, idempotency, versioning, OpenAPI, security, events, observability, and testing models are accepted.

This document may move from `Review` to `Approved` when:

- Product Studio API Architect approves;
- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Security Architect approves;
- Integration Architect approves;
- Frontend Architect approves;
- QA Architect approves;
- OpenAPI ownership is assigned;
- error catalogue version 1 is approved;
- idempotency and concurrency standards are approved;
- required API ADRs are accepted.

---

## 101. References

### 101.1 Repository References

- Product Studio documents listed in Section 2;
- `11-studio-frontend-architecture.md`;
- `12-studio-test-strategy.md`;
- `13-studio-delivery-roadmap.md`.

### 101.2 External References

- OpenAPI Specification
- HTTP Semantics
- Problem Details for HTTP APIs
- JSON Schema
- Spring Boot
- Spring Security
- Apache Kafka
- Temporal durable-execution principles
- OpenTelemetry
- Testcontainers
- Swagger UI
