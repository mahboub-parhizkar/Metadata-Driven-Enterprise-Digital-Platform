# Integration Hub API and Event Catalogue
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-AEC-010  
Owner: Integration Hub API and Event Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the Integration Hub API and Event Catalogue.

It provides the implementation baseline for:

- REST APIs;
- OpenAPI contracts;
- Swagger documentation;
- command endpoints;
- query endpoints;
- callback endpoints;
- file and batch endpoints;
- routing and mapping management APIs;
- connector and certification APIs;
- operational APIs;
- evidence and reconciliation APIs;
- standard request and response envelopes;
- error contracts;
- pagination;
- filtering;
- idempotency;
- optimistic concurrency;
- event envelopes;
- event ownership;
- topic design;
- event versioning;
- compatibility;
- security;
- observability;
- testing;
- UI-team integration.

The catalogue establishes a stable public and internal contract model for the Integration Hub.

It shall prevent:

- repository-shaped APIs;
- generic table CRUD;
- provider-specific DTO exposure;
- raw secret exposure;
- inconsistent lifecycle commands;
- hidden side effects;
- undocumented callback contracts;
- domain events being published by Integration Hub;
- inconsistent error payloads;
- unbounded list responses;
- missing idempotency;
- mutable event semantics;
- events without owners;
- events carrying restricted payloads;
- UI teams depending on internal database fields;
- undocumented version changes;
- operation APIs that bypass lifecycle validation;
- administrative APIs that bypass tenant checks;
- synchronous APIs for long-running work;
- callback endpoints that expose internal identifiers;
- one shared event topic without ownership or partitioning rules;
- direct Kafka publication without transactional outbox;
- compatibility assumptions without automated contract tests.

---

## 2. Relationship to Other Documents

This document follows:

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`
- `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
- `integration-hub/07-outbound-integration-orchestration.md`
- `integration-hub/08-routing-resilience-and-idempotency.md`
- `integration-hub/09-security-secrets-and-tenant-isolation.md`

It precedes:

1. `integration-hub/11-observability-reconciliation-and-operations.md`
2. `integration-hub/12-integration-test-strategy.md`
3. `integration-hub/13-integration-hub-delivery-roadmap.md`

It aligns with:

- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

---

## 3. Audience

Primary readers include:

- API Architects;
- Event Architects;
- Integration Hub Architects;
- Backend Engineers;
- Connector Engineers;
- UI Engineers;
- Product Studio Engineers;
- Metadata Runtime Engineers;
- Domain Engineers;
- Security Architects;
- Operations Engineers;
- Quality Engineers;
- Partner Integration Teams;
- Provider Integration Teams;
- Architecture Review Boards.

---

## 4. Objectives

The API and Event architecture shall:

1. expose stable canonical contracts;
2. separate command and query intent;
3. preserve lifecycle ownership;
4. support UI teams through complete OpenAPI and Swagger documentation;
5. support synchronous and asynchronous operation submission;
6. provide safe administrative and operational controls;
7. standardize errors;
8. standardize idempotency;
9. standardize optimistic concurrency;
10. standardize pagination and filtering;
11. define event ownership and topic structure;
12. publish facts rather than commands;
13. minimize event payloads;
14. preserve tenant and security context;
15. support automated contract and compatibility testing.

---

# Part I — API Design Principles

## 5. REST and OpenAPI

REST is the synchronous API style for the Integration Hub.

Every supported API shall have:

- OpenAPI specification;
- Swagger UI exposure;
- examples;
- authentication requirements;
- authorization requirements;
- tenant behavior;
- idempotency behavior;
- error catalogue;
- pagination rules;
- versioning policy;
- compatibility policy.

---

## 6. Resource-Oriented Queries, Command-Oriented Actions

Query APIs expose resources and projections.

Lifecycle actions use explicit command endpoints.

Preferred:

```text
POST /connector-instances/{id}/commands/activate
POST /operations/{id}/commands/retry
POST /routing-policy-versions/{id}/commands/validate
```

Avoid:

```text
PATCH /connector-instances/{id} { "status": "ACTIVE" }
```

Lifecycle transitions must pass domain and application-service invariants.

---

## 7. Provider Neutrality

Public and internal canonical APIs shall not expose:

- provider request DTOs;
- provider response DTOs;
- provider status codes as primary semantics;
- provider credential fields;
- provider SDK types;
- provider callback internals.

Provider references may be exposed as safe metadata where operationally required.

---

## 8. Tenant Context

Tenant context is derived from authenticated context.

Tenant ID shall not be accepted as an arbitrary client-controlled value for normal tenant-scoped endpoints.

Platform-level administrative APIs may include tenant filters only for authorized cross-tenant roles.

---

## 9. Safe Asynchrony

Long-running operations return:

```text
202 Accepted
```

with:

- Operation ID;
- current status;
- status URL;
- correlation;
- submission time.

They shall not block an HTTP request until provider completion.

---

## 10. Idempotent Commands

Material commands require an idempotency key.

The key may be provided through:

```text
Idempotency-Key
```

The API shall document:

- scope;
- retention;
- same-key same-request behavior;
- same-key changed-request conflict;
- in-progress response behavior.

---

## 11. Optimistic Concurrency

Mutable administrative resources shall expose a version or entity tag.

Commands may require:

```text
If-Match
```

or a request field:

```text
expectedVersion
```

Concurrent modifications return conflict rather than silently overwriting changes.

---

## 12. No Raw Secret APIs

APIs may create or update secret references.

They shall never return raw secret values.

Secret creation may occur through the approved secrets platform outside the Integration Hub API.

---

# Part II — API Classification

## 13. API Classes

Recommended classifications:

```text
INTERNAL_EXECUTION
INTERNAL_QUERY
TENANT_ADMINISTRATION
PLATFORM_ADMINISTRATION
OPERATIONS
PARTNER
PROVIDER_CALLBACK
FILE_TRANSFER
CERTIFICATION
```

---

## 14. Internal Execution APIs

Used by:

- insurance domains;
- Metadata Runtime providers;
- approved workflows;
- scheduled platform services.

They expose canonical operation submission and status.

---

## 15. Tenant Administration APIs

Used by tenant administrators to manage approved tenant-level:

- Connector Instances;
- provider account references;
- tenant routing preferences;
- operational contacts;
- allowed configuration within policy.

---

## 16. Platform Administration APIs

Used by platform administrators to manage:

- Providers;
- Connector Definitions;
- Connector Versions;
- Canonical Operation Definitions;
- Mapping Artifacts;
- platform Routing Policies;
- certifications;
- global resilience policies.

---

## 17. Operations APIs

Used for:

- retry;
- cancellation;
- health;
- quarantine;
- reconciliation;
- evidence;
- runbook-oriented actions.

Operations APIs require stronger audit and support-session rules.

---

## 18. Partner APIs

Partner-facing APIs are business-facing and should remain domain-meaningful.

They may use Integration Hub controls but shall not expose generic provider execution unnecessarily.

---

## 19. Provider Callback APIs

Provider callback endpoints are connector-specific or securely tokenized.

They shall not be listed as ordinary tenant APIs.

OpenAPI may be maintained separately for provider onboarding and testing.

---

# Part III — Standard API Envelope

## 20. Standard Metadata

Canonical responses may include:

```text
requestId
correlationId
timestamp
tenantReference
resourceVersion
links
```

---

## 21. Success Response

Example:

```json
{
  "data": {
    "operationId": "op-123",
    "status": "COMPLETED"
  },
  "meta": {
    "requestId": "req-123",
    "correlationId": "corr-123",
    "timestamp": "2026-07-29T12:00:00Z"
  }
}
```

---

## 22. Error Response

The standard error structure shall follow the platform error model.

Representative fields:

```json
{
  "type": "https://errors.example.com/integration/duplicate-conflict",
  "title": "Idempotency conflict",
  "status": 409,
  "code": "INTEGRATION_IDEMPOTENCY_CONFLICT",
  "detail": "The idempotency key was already used with different request content.",
  "instance": "/api/integration-hub/v1/operations",
  "requestId": "req-123",
  "correlationId": "corr-123",
  "errors": []
}
```

---

## 23. Error Categories

```text
VALIDATION
AUTHENTICATION
AUTHORIZATION
NOT_FOUND
CONFLICT
DUPLICATE
RATE_LIMIT
TIMEOUT
DEPENDENCY_UNAVAILABLE
MAPPING
ROUTING
SECURITY
RECONCILIATION
INTERNAL
```

---

## 24. Validation Errors

Field validation errors shall include:

```text
field
code
message
rejectedValueReference
```

Restricted rejected values shall not be echoed.

---

## 25. Safe Error Detail

Errors shall not expose:

- stack traces;
- SQL;
- provider secrets;
- internal endpoint addresses;
- raw provider payloads;
- unrestricted identifiers;
- certificate details;
- internal package names.

---

# Part IV — Versioning and Compatibility

## 26. API Versioning

Recommended URI versioning:

```text
/api/integration-hub/v1
```

A new major version is required for incompatible contract changes.

---

## 27. Backward-Compatible Changes

Normally compatible:

- adding optional response fields;
- adding optional request fields with no changed default behavior;
- adding new enum values when clients are required to tolerate unknown values;
- adding new endpoints;
- adding new error codes under an existing category.

---

## 28. Incompatible Changes

Require major version or explicit migration:

- removing a field;
- changing a field type;
- making optional input required;
- changing lifecycle semantics;
- changing idempotency scope;
- changing tenant behavior;
- changing monetary precision;
- changing error meaning;
- changing event ownership.

---

## 29. Deprecation

Deprecation shall include:

- deprecation date;
- replacement contract;
- migration guidance;
- expected retirement date;
- affected consumers;
- telemetry of remaining use.

---

## 30. Consumer Compatibility

Consumers shall:

- ignore unknown optional response fields;
- handle unknown enum values safely;
- use documented error codes;
- not depend on field order;
- not parse human-readable error text;
- not depend on internal IDs where external references are provided.

---

# Part V — Operation APIs

## 31. Submit Integration Operation

```text
POST /api/integration-hub/v1/operations
```

Required context:

- authenticated principal;
- Tenant Context;
- `Idempotency-Key`;
- correlation.

Representative request:

```json
{
  "operationName": "VerifyVehicle",
  "operationVersion": 1,
  "executionMode": "SYNCHRONOUS",
  "effectiveAt": "2026-08-01T00:00:00Z",
  "businessDeadline": "2026-07-29T12:05:00Z",
  "classification": "RESTRICTED",
  "businessContext": {
    "domain": "INSURANCE_PROPOSAL",
    "resourceType": "Proposal",
    "resourceId": "proposal-789",
    "resourceVersion": 3,
    "purpose": "UNDERWRITING_INPUT"
  },
  "data": {
    "vehicleIdentificationNumber": "MASKED",
    "jurisdiction": "CA-BC"
  }
}
```

---

## 32. Synchronous Operation Response

For a completed synchronous operation:

```text
200 OK
```

Response includes:

- Operation ID;
- status;
- normalized result;
- warnings;
- evidence reference;
- Connector and Mapping Version references where authorized.

---

## 33. Asynchronous Operation Response

```text
202 Accepted
```

Representative response:

```json
{
  "data": {
    "operationId": "op-123",
    "status": "QUEUED",
    "statusUrl": "/api/integration-hub/v1/operations/op-123"
  }
}
```

---

## 34. Query Operation

```text
GET /api/integration-hub/v1/operations/{operationId}
```

Returns:

- operation identity;
- lifecycle status;
- execution mode;
- operation name and version;
- timestamps;
- business-context references;
- normalized result summary;
- normalized error summary;
- provider-reference summary;
- reconciliation state;
- safe links.

---

## 35. List Operations

```text
GET /api/integration-hub/v1/operations
```

Filters may include:

```text
status
operationName
executionMode
connectorInstanceId
providerId
correlationId
businessResourceType
businessResourceId
requestedFrom
requestedTo
reconciliationStatus
```

List responses are paginated.

---

## 36. Query Attempts

```text
GET /api/integration-hub/v1/operations/{operationId}/attempts
```

Returns immutable Attempt summaries.

---

## 37. Query Timeline

```text
GET /api/integration-hub/v1/operations/{operationId}/timeline
```

Returns ordered lifecycle and operational events.

---

## 38. Retry Operation

```text
POST /api/integration-hub/v1/operations/{operationId}/commands/retry
```

Requires:

- retry eligibility;
- authorization;
- idempotency key;
- expected resource version;
- reason.

---

## 39. Cancel Operation

```text
POST /api/integration-hub/v1/operations/{operationId}/commands/cancel
```

Request includes:

```text
cancellationType
reasonCode
expectedVersion
```

---

## 40. Compensate Operation

```text
POST /api/integration-hub/v1/operations/{operationId}/commands/compensate
```

Only supported operations and connectors expose this command.

---

## 41. Reconcile Operation

```text
POST /api/integration-hub/v1/operations/{operationId}/commands/reconcile
```

Creates or links a Reconciliation Run.

---

# Part VI — Catalogue APIs

## 42. List Canonical Operations

```text
GET /api/integration-hub/v1/catalogue/operations
```

Filters:

- status;
- name;
- supported execution mode;
- classification;
- domain.

---

## 43. Get Canonical Operation Version

```text
GET /api/integration-hub/v1/catalogue/operations/{operationName}/versions/{version}
```

Returns:

- purpose;
- request schema reference;
- result schema reference;
- supported execution modes;
- idempotency policy reference;
- timeout policy reference;
- evidence policy reference;
- status;
- compatibility metadata.

---

## 44. Create Operation Definition

```text
POST /api/integration-hub/v1/catalogue/operations
```

Platform administration only.

---

## 45. Add Operation Version

```text
POST /api/integration-hub/v1/catalogue/operations/{operationName}/versions
```

---

## 46. Validate and Activate Operation Version

```text
POST /api/integration-hub/v1/catalogue/operation-versions/{id}/commands/validate
POST /api/integration-hub/v1/catalogue/operation-versions/{id}/commands/activate
POST /api/integration-hub/v1/catalogue/operation-versions/{id}/commands/deprecate
```

---

# Part VII — Provider and Connector APIs

## 47. Provider APIs

```text
POST /api/integration-hub/v1/providers
GET  /api/integration-hub/v1/providers/{providerId}
GET  /api/integration-hub/v1/providers
POST /api/integration-hub/v1/providers/{providerId}/commands/activate
POST /api/integration-hub/v1/providers/{providerId}/commands/suspend
POST /api/integration-hub/v1/providers/{providerId}/commands/retire
```

---

## 48. Connector Definition APIs

```text
POST /api/integration-hub/v1/connector-definitions
GET  /api/integration-hub/v1/connector-definitions
GET  /api/integration-hub/v1/connector-definitions/{connectorDefinitionId}
POST /api/integration-hub/v1/connector-definitions/{connectorDefinitionId}/versions
```

---

## 49. Connector Version APIs

```text
GET  /api/integration-hub/v1/connector-versions/{connectorVersionId}
POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/validate
POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/release
POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/deprecate
POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/revoke
```

---

## 50. Connector Instance APIs

```text
POST /api/integration-hub/v1/connector-instances
GET  /api/integration-hub/v1/connector-instances
GET  /api/integration-hub/v1/connector-instances/{connectorInstanceId}
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/validate
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/activate
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/suspend
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/retire
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/probe-health
```

---

## 51. Connector Instance Response

May include:

- tenant-safe identity;
- provider;
- Connector Version;
- environment;
- jurisdiction scope;
- operation scope;
- endpoint aliases;
- secret-reference metadata;
- resilience-policy references;
- health;
- status;
- effective interval;
- resource version.

It shall not include raw secrets.

---

# Part VIII — Mapping APIs

## 52. Mapping Artifact APIs

```text
POST /api/integration-hub/v1/mappings
GET  /api/integration-hub/v1/mappings
GET  /api/integration-hub/v1/mappings/{mappingArtifactId}
POST /api/integration-hub/v1/mappings/{mappingArtifactId}/versions
```

---

## 53. Mapping Version Commands

```text
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/validate
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/certify
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/release
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/revoke
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/simulate
```

---

## 54. Mapping Binding APIs

```text
POST /api/integration-hub/v1/mapping-bindings
GET  /api/integration-hub/v1/mapping-bindings
GET  /api/integration-hub/v1/mapping-bindings/{mappingBindingId}
POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/validate
POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/activate
POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/suspend
```

---

## 55. Mapping Simulation Response

Includes:

- output preview;
- warnings;
- unmapped values;
- source and target schema validation;
- hashes;
- Mapping Version.

Restricted data is masked.

---

# Part IX — Routing and Resilience APIs

## 56. Routing Policy APIs

```text
POST /api/integration-hub/v1/routing-policies
GET  /api/integration-hub/v1/routing-policies
GET  /api/integration-hub/v1/routing-policies/{routingPolicyId}
POST /api/integration-hub/v1/routing-policies/{routingPolicyId}/versions
```

---

## 57. Routing Policy Version Commands

```text
POST /api/integration-hub/v1/routing-policy-versions/{id}/commands/validate
POST /api/integration-hub/v1/routing-policy-versions/{id}/commands/activate
POST /api/integration-hub/v1/routing-policy-versions/{id}/commands/suspend
POST /api/integration-hub/v1/routing-policy-versions/{id}/commands/simulate
```

---

## 58. Routing Decision Query

```text
GET /api/integration-hub/v1/operations/{operationId}/routing-decision
```

Returns:

- policy version;
- selected Connector Instance;
- safe candidate summary;
- exclusion reason codes;
- fallback indicator;
- health snapshot summary;
- override reference.

---

## 59. Resilience Policy APIs

```text
POST /api/integration-hub/v1/timeout-policies
POST /api/integration-hub/v1/retry-policies
POST /api/integration-hub/v1/bulkhead-policies
POST /api/integration-hub/v1/rate-limit-policies
GET  /api/integration-hub/v1/resilience-policies
GET  /api/integration-hub/v1/resilience-policies/{policyId}
```

---

## 60. Circuit Operations

```text
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/force-open-circuit
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/release-circuit
GET  /api/integration-hub/v1/connector-instances/{connectorInstanceId}/circuit-state
```

---

# Part X — Callback and Inbound APIs

## 61. Callback Endpoints

Illustrative provider-specific endpoint:

```text
POST /callbacks/v1/{connectorAlias}
```

The actual route may be:

- connector-family scoped;
- provider scoped;
- tokenized;
- Connector Instance scoped.

It shall not expose Tenant ID directly.

---

## 62. Callback Response

The callback response shall be provider-compatible and minimal.

Examples:

```text
200 OK
202 Accepted
400 Bad Request
401 Unauthorized
409 Conflict
```

It does not reveal domain outcome.

---

## 63. Callback Receipt Query

```text
GET /api/integration-hub/v1/callback-receipts/{callbackReceiptId}
GET /api/integration-hub/v1/callback-receipts
```

Filters:

- status;
- Connector Instance;
- provider event ID;
- Operation ID;
- received time;
- quarantine state.

---

## 64. Callback Commands

```text
POST /api/integration-hub/v1/callback-receipts/{id}/commands/reprocess
POST /api/integration-hub/v1/callback-receipts/{id}/commands/quarantine
POST /api/integration-hub/v1/callback-receipts/{id}/commands/reject
```

---

## 65. Partner Application APIs

```text
POST /api/integration-hub/v1/partner-applications
GET  /api/integration-hub/v1/partner-applications
GET  /api/integration-hub/v1/partner-applications/{partnerApplicationId}
POST /api/integration-hub/v1/partner-applications/{partnerApplicationId}/commands/activate
POST /api/integration-hub/v1/partner-applications/{partnerApplicationId}/commands/suspend
```

---

# Part XI — File and Batch APIs

## 66. File Batch APIs

```text
POST /api/integration-hub/v1/file-batches
GET  /api/integration-hub/v1/file-batches
GET  /api/integration-hub/v1/file-batches/{fileBatchId}
GET  /api/integration-hub/v1/file-batches/{fileBatchId}/items
```

---

## 67. File Batch Commands

```text
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/validate
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/process
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/reconcile
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/archive
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/cancel
```

---

## 68. Outbound Batch APIs

```text
POST /api/integration-hub/v1/batch-exports
GET  /api/integration-hub/v1/batch-exports
GET  /api/integration-hub/v1/batch-exports/{batchExportId}
POST /api/integration-hub/v1/batch-exports/{batchExportId}/commands/generate
POST /api/integration-hub/v1/batch-exports/{batchExportId}/commands/transfer
POST /api/integration-hub/v1/batch-exports/{batchExportId}/commands/cancel
```

---

## 69. File Error Report

A safe error-report endpoint may provide:

```text
GET /api/integration-hub/v1/file-batches/{fileBatchId}/error-report
```

Restricted fields are masked.

---

# Part XII — Evidence, Quarantine, and Reconciliation APIs

## 70. Evidence APIs

```text
GET  /api/integration-hub/v1/evidence/{evidenceId}
GET  /api/integration-hub/v1/operations/{operationId}/evidence
POST /api/integration-hub/v1/evidence/{evidenceId}/commands/export
```

---

## 71. Quarantine APIs

```text
GET  /api/integration-hub/v1/quarantine
GET  /api/integration-hub/v1/quarantine/{quarantineId}
POST /api/integration-hub/v1/quarantine/{quarantineId}/commands/approve-reprocessing
POST /api/integration-hub/v1/quarantine/{quarantineId}/commands/reject
POST /api/integration-hub/v1/quarantine/{quarantineId}/commands/resolve
```

---

## 72. Reconciliation APIs

```text
POST /api/integration-hub/v1/reconciliations
GET  /api/integration-hub/v1/reconciliations
GET  /api/integration-hub/v1/reconciliations/{reconciliationId}
GET  /api/integration-hub/v1/reconciliations/{reconciliationId}/items
POST /api/integration-hub/v1/reconciliations/{reconciliationId}/commands/start
POST /api/integration-hub/v1/reconciliations/{reconciliationId}/commands/resolve
POST /api/integration-hub/v1/reconciliations/{reconciliationId}/commands/close
```

---

# Part XIII — Security and Support APIs

## 73. Secret Reference APIs

```text
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/secret-references
GET  /api/integration-hub/v1/connector-instances/{connectorInstanceId}/secret-references
POST /api/integration-hub/v1/secret-references/{secretReferenceId}/commands/validate
POST /api/integration-hub/v1/secret-references/{secretReferenceId}/commands/schedule-rotation
POST /api/integration-hub/v1/secret-references/{secretReferenceId}/commands/revoke
```

---

## 74. Certificate APIs

```text
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/certificate-references
GET  /api/integration-hub/v1/certificate-references/{certificateReferenceId}
POST /api/integration-hub/v1/certificate-references/{certificateReferenceId}/commands/validate
POST /api/integration-hub/v1/certificate-references/{certificateReferenceId}/commands/schedule-rotation
POST /api/integration-hub/v1/certificate-references/{certificateReferenceId}/commands/revoke
```

---

## 75. Support Session APIs

```text
POST /api/integration-hub/v1/support-sessions
GET  /api/integration-hub/v1/support-sessions/{supportSessionId}
POST /api/integration-hub/v1/support-sessions/{supportSessionId}/commands/approve
POST /api/integration-hub/v1/support-sessions/{supportSessionId}/commands/revoke
POST /api/integration-hub/v1/support-sessions/{supportSessionId}/commands/close
```

---

# Part XIV — Certification APIs

## 76. Certification APIs

```text
POST /api/integration-hub/v1/certifications
GET  /api/integration-hub/v1/certifications
GET  /api/integration-hub/v1/certifications/{certificationCaseId}
POST /api/integration-hub/v1/certifications/{certificationCaseId}/commands/start-testing
POST /api/integration-hub/v1/certifications/{certificationCaseId}/commands/approve
POST /api/integration-hub/v1/certifications/{certificationCaseId}/commands/reject
POST /api/integration-hub/v1/certifications/{certificationCaseId}/commands/revoke
```

---

## 77. Certification Evidence Query

```text
GET /api/integration-hub/v1/certifications/{certificationCaseId}/evidence
```

---

# Part XV — Pagination, Filtering, and Sorting

## 78. Pagination

Recommended cursor-based pagination for large operational resources.

Response fields:

```text
items
nextCursor
previousCursor
limit
```

Offset pagination may be used for small administrative catalogues.

---

## 79. Default and Maximum Limits

Example policy:

```text
default limit: 50
maximum limit: 200
```

Large evidence or file-item queries may use smaller limits.

---

## 80. Filtering

Filters shall be:

- documented;
- bounded;
- indexed where operationally material;
- tenant-scoped;
- resistant to unrestricted free-form query injection.

---

## 81. Sorting

Allowed sort fields are explicitly documented.

Arbitrary database column sorting is prohibited.

---

## 82. Time Filters

Time filters use ISO 8601 timestamps.

Examples:

```text
createdFrom
createdTo
completedFrom
completedTo
```

---

# Part XVI — Idempotency and Concurrency Contracts

## 83. Idempotency Header

Material command endpoints use:

```text
Idempotency-Key
```

---

## 84. Idempotency Response Headers

Possible response headers:

```text
Idempotency-Replayed: true
Original-Request-Id: req-123
```

These are optional platform conventions and must be documented.

---

## 85. In-Progress Duplicate

A repeated request while the original is in progress may return:

```text
202 Accepted
```

with the original Operation reference.

---

## 86. Idempotency Conflict

Changed request under the same key returns:

```text
409 Conflict
```

with code:

```text
INTEGRATION_IDEMPOTENCY_CONFLICT
```

---

## 87. Concurrency Conflict

Optimistic concurrency failure returns:

```text
409 Conflict
```

or:

```text
412 Precondition Failed
```

The platform shall standardize one behavior per API family.

---

# Part XVII — OpenAPI and Swagger Requirements

## 88. OpenAPI Ownership

Each API-owning module maintains its OpenAPI fragment.

The application assembly publishes a combined Integration Hub specification.

---

## 89. Required OpenAPI Content

Every operation documents:

- summary;
- description;
- tags;
- authentication;
- required permissions;
- headers;
- request schema;
- response schemas;
- error responses;
- examples;
- idempotency;
- concurrency;
- tenant behavior;
- classification;
- deprecation.

---

## 90. Swagger UI

Swagger UI shall support UI and integration teams with:

- environment-specific server URLs;
- grouped tags;
- operation examples;
- schema examples;
- error examples;
- lifecycle descriptions;
- callback examples where appropriate;
- downloadable OpenAPI specification.

Production Swagger access may require authentication and authorization.

---

## 91. Generated Client Support

The OpenAPI contract should support generated clients for:

- TypeScript UI teams;
- Java internal consumers;
- partner SDK generation where approved.

Generated clients shall not expose internal provider DTOs.

---

## 92. Contract Source of Truth

The approved OpenAPI specification is the contract source of truth for synchronous APIs.

Implementation and contract must remain synchronized through automated tests.

---

# Part XVIII — Event Architecture Principles

## 93. Events Are Facts

Event names use past tense.

Examples:

```text
IntegrationOperationCompleted
ConnectorInstanceActivated
MappingVersionReleased
IntegrationCallbackRejected
```

---

## 94. Commands Are Not Events

Do not publish command-shaped events such as:

```text
RetryIntegrationOperation
ActivateConnector
```

Commands are invoked through application services, REST commands, workflow signals, or controlled internal messages.

---

## 95. Event Ownership

Each event has one owning bounded capability.

Ownership determines:

- schema;
- version;
- publication;
- compatibility;
- documentation;
- deprecation.

---

## 96. Integration Events versus Domain Events

Integration Hub publishes integration facts.

Owning domains publish business facts.

Example:

```text
IntegrationOperationCompleted
```

may lead to:

```text
PaymentConfirmed
```

only after Payment Context validation.

---

## 97. Event Minimization

Events carry:

- identifiers;
- lifecycle facts;
- safe references;
- normalized summary;
- correlation;
- tenant;
- classification.

They do not carry full restricted payloads.

---

# Part XIX — Standard Event Envelope

## 98. Event Envelope

Representative structure:

```json
{
  "eventId": "evt-123",
  "eventType": "IntegrationOperationCompleted",
  "eventVersion": 1,
  "occurredAt": "2026-07-29T12:00:00Z",
  "tenantId": "tenant-123",
  "aggregateType": "IntegrationOperation",
  "aggregateId": "op-123",
  "aggregateVersion": 7,
  "correlationId": "corr-123",
  "causationId": "attempt-2",
  "classification": "INTERNAL",
  "payload": {}
}
```

---

## 99. Required Envelope Fields

```text
eventId
eventType
eventVersion
occurredAt
tenantId
aggregateType
aggregateId
aggregateVersion
correlationId
causationId
classification
payload
```

Platform-level non-tenant events may use an approved platform scope rather than an arbitrary null.

---

## 100. Event ID

Event ID is globally unique.

Consumers use Event ID for deduplication.

---

## 101. Aggregate Version

Aggregate Version supports ordering and stale-event detection within one aggregate.

It does not provide global ordering.

---

## 102. Classification

Classification informs:

- topic eligibility;
- payload minimization;
- consumer authorization;
- retention;
- logging.

---

# Part XX — Topic and Partition Design

## 103. Topic Categories

Recommended logical topics:

```text
integration.operation.events
integration.connector.events
integration.mapping.events
integration.routing.events
integration.inbound.events
integration.file.events
integration.reconciliation.events
integration.security.events
integration.certification.events
```

Environment separation is handled through platform deployment and naming standards.

---

## 104. Topic Ownership

| Topic | Owner |
|---|---|
| integration.operation.events | Integration Execution |
| integration.connector.events | Connector Management |
| integration.mapping.events | Mapping |
| integration.routing.events | Routing |
| integration.inbound.events | Inbound Gateway |
| integration.file.events | File and Batch |
| integration.reconciliation.events | Reconciliation |
| integration.security.events | Integration Security |
| integration.certification.events | Certification |

---

## 105. Partition Keys

Recommended keys:

- Operation ID for operation events;
- Connector Instance ID for connector events;
- Mapping Artifact or Version ID for mapping events;
- Routing Policy ID for routing-policy events;
- Callback Receipt ID for callback events;
- File Batch ID for file events;
- Reconciliation ID for reconciliation events;
- Certification Case ID for certification events.

---

## 106. Ordering

Ordering is guaranteed only within one partition key.

Consumers shall not assume global ordering.

---

## 107. Retention

Retention varies by event category and platform policy.

Kafka is not the long-term evidence store.

PostgreSQL and approved evidence storage remain authoritative.

---

# Part XXI — Event Catalogue

## 108. Integration Operation Events

```text
IntegrationOperationCreated
IntegrationOperationValidated
IntegrationOperationQueued
IntegrationOperationRouted
IntegrationOperationSubmissionStarted
IntegrationOperationSubmitted
IntegrationOperationAwaitingCallback
IntegrationOperationPollingStarted
IntegrationOperationCompleted
IntegrationOperationCompletedWithWarnings
IntegrationOperationFailed
IntegrationOperationExpired
IntegrationOperationCancellationRequested
IntegrationOperationCancelled
IntegrationOperationCompensationRequested
IntegrationOperationCompensated
IntegrationOperationReconciliationRequired
IntegrationOperationReconciled
```

---

## 109. Integration Attempt Events

```text
IntegrationAttemptStarted
IntegrationAttemptSubmitted
IntegrationAttemptTimedOut
IntegrationAttemptFailed
IntegrationAttemptSucceeded
```

---

## 110. Connector Events

```text
ConnectorDefinitionCreated
ConnectorVersionCreated
ConnectorVersionValidated
ConnectorVersionCertified
ConnectorVersionReleased
ConnectorVersionDeprecated
ConnectorVersionRevoked
ConnectorInstanceCreated
ConnectorInstanceValidated
ConnectorInstanceActivated
ConnectorInstanceDegraded
ConnectorInstanceSuspended
ConnectorInstanceRetired
ConnectorInstanceSecretRotationScheduled
ConnectorInstanceSecretRotated
```

---

## 111. Mapping Events

```text
MappingArtifactCreated
MappingVersionCreated
MappingVersionValidated
MappingVersionCertified
MappingVersionReleased
MappingVersionDeprecated
MappingVersionRevoked
MappingBindingCreated
MappingBindingValidated
MappingBindingActivated
MappingBindingSuspended
MappingExecutionFailed
MappingUnknownValueDetected
```

---

## 112. Routing and Resilience Events

```text
RoutingPolicyVersionCreated
RoutingPolicyVersionValidated
RoutingPolicyVersionActivated
RoutingPolicyVersionSuspended
RoutingDecisionRecorded
RoutingFallbackSelected
RoutingNoEligibleConnectorDetected
ConnectorCircuitOpened
ConnectorCircuitHalfOpened
ConnectorCircuitClosed
ConnectorRateLimitReached
ConnectorBulkheadRejected
IntegrationRetryScheduled
IntegrationRetryExhausted
IntegrationTimeoutDetected
IntegrationDeadlineExpired
```

---

## 113. Inbound Events

```text
IntegrationCallbackReceived
IntegrationCallbackVerified
IntegrationCallbackRejected
IntegrationCallbackDuplicateDetected
IntegrationCallbackQuarantined
IntegrationCallbackApplied
ExternalEventReceived
ExternalEventRejected
ExternalEventDuplicateDetected
ExternalEventMapped
ExternalEventCheckpointAdvanced
```

---

## 114. File Events

```text
IntegrationFileBatchReceived
IntegrationFileBatchSecurityRejected
IntegrationFileBatchValidated
IntegrationFileBatchProcessingStarted
IntegrationFileBatchCompleted
IntegrationFileBatchCompletedWithErrors
IntegrationFileBatchReconciliationRequired
IntegrationFileBatchArchived
OutboundBatchCreated
OutboundBatchGenerated
OutboundBatchTransferStarted
OutboundBatchTransferred
OutboundBatchAcknowledged
OutboundBatchFailed
OutboundBatchReconciliationRequired
```

---

## 115. Reconciliation Events

```text
IntegrationReconciliationCreated
IntegrationReconciliationStarted
IntegrationReconciliationMatched
IntegrationReconciliationMatchedWithTolerance
IntegrationReconciliationExceptionDetected
IntegrationReconciliationResolutionRecorded
IntegrationReconciliationCompleted
IntegrationReconciliationFailed
```

---

## 116. Security Events

```text
ConnectorSecretReferenceCreated
ConnectorSecretValidated
ConnectorSecretRotationScheduled
ConnectorSecretActivated
ConnectorSecretRevoked
ConnectorCertificateValidated
ConnectorCertificateRotationScheduled
ConnectorCertificateActivated
ConnectorCertificateRevoked
SupportSessionRequested
SupportSessionApproved
SupportSessionStarted
SupportSessionExpired
SupportSessionRevoked
RestrictedEvidenceAccessed
EvidenceExportCreated
DataResidencyPolicyActivated
CrossBorderExceptionApproved
CrossBorderExceptionExpired
ConnectorSecuritySuspensionApplied
CallbackAuthenticationFailureDetected
TenantIsolationViolationDetected
IntegrationSecurityIncidentOpened
IntegrationSecurityIncidentResolved
```

---

## 117. Certification Events

```text
ConnectorCertificationStarted
ConnectorCertificationPassed
ConnectorCertificationPassedWithLimitations
ConnectorCertificationFailed
ConnectorCertificationExpired
ConnectorCertificationRevoked
```

---

# Part XXII — Event Schema Rules

## 118. Event Payload Design

Payloads shall include only information required by consumers.

Prefer:

```text
operationId
status
operationName
evidenceReference
providerReferenceSummary
```

Avoid:

```text
full request
full response
full file content
full Party record
```

---

## 119. Monetary Values

When monetary values are required, represent:

```text
amount
currency
```

Never publish amount without currency.

---

## 120. Time Values

Use ISO 8601 timestamps with timezone or offset.

Preserve provider occurrence time separately from platform occurrence time where needed.

---

## 121. Enum Evolution

Consumers must tolerate unknown enum values.

A new enum value is compatible only when consumers implement safe fallback.

---

## 122. Nullability

Schema shall distinguish:

- absent;
- explicit null;
- empty collection;
- unknown.

---

## 123. Sensitive Field Prohibition

Events shall not contain:

- credentials;
- payment tokens;
- bank account numbers;
- government identifiers;
- unrestricted medical data;
- full provider payloads;
- private certificate details;
- raw callback body;
- file content.

---

# Part XXIII — Event Publication

## 124. Transactional Outbox

All material Integration Hub events publish through transactional outbox.

The local state transition and outbox record commit atomically.

---

## 125. Outbox Record

Representative fields:

```text
outboxId
aggregateType
aggregateId
aggregateVersion
eventType
eventVersion
tenantId
payload
classification
createdAt
publishedAt
status
attemptCount
```

---

## 126. Outbox Publication

Publisher behavior:

- reads committed records;
- publishes to owned topic;
- preserves key;
- marks published;
- retries transient broker failure;
- alerts on age;
- does not change event identity.

---

## 127. At-Least-Once Delivery

Consumers must be idempotent.

Duplicate publication shall not duplicate business side effects.

---

## 128. Event Publication Failure

A broker outage does not roll back the committed aggregate transition.

Outbox backlog remains observable and retryable.

---

# Part XXIV — Event Consumption

## 129. Consumer Responsibilities

Consumers shall:

- authenticate broker access;
- validate event schema;
- validate Tenant ID;
- deduplicate Event ID;
- validate aggregate version where relevant;
- process idempotently;
- preserve correlation;
- handle unknown optional fields;
- avoid using event as unrestricted data source.

---

## 130. Poison Events

Poison events shall:

- retry under bounded policy;
- move to controlled dead-letter handling;
- preserve original event;
- alert owner;
- support replay after fix;
- never be edited in place.

---

## 131. Dead-Letter Handling

Dead-letter records include:

- Event ID;
- topic;
- partition;
- offset;
- error category;
- attempt count;
- first and last failure time;
- consumer owner;
- replay status.

---

## 132. Consumer Lag

Consumer lag is monitored by:

- topic;
- consumer group;
- partition;
- age;
- business criticality.

---

# Part XXV — Compatibility and Contract Governance

## 133. API Governance

API changes require:

- owner;
- OpenAPI change;
- review;
- compatibility assessment;
- examples;
- contract tests;
- release note;
- consumer notification for incompatible change.

---

## 134. Event Governance

Event changes require:

- owner;
- schema version;
- compatibility assessment;
- producer test;
- consumer contract tests;
- topic documentation;
- retention review;
- security review.

---

## 135. Schema Registry

The platform should maintain a governed event-schema registry.

Schemas are:

- versioned;
- immutable;
- owner-assigned;
- compatibility-checked;
- documented.

---

## 136. Consumer Registration

Critical event consumers should register:

- owner;
- consumer group;
- purpose;
- required event versions;
- service objective;
- support contact;
- replay procedure.

---

## 137. Deprecation Telemetry

Before retiring an API or event version, verify:

- no remaining API traffic;
- no active consumer group;
- no active callback registration;
- migration completed;
- support and runbooks updated.

---

# Part XXVI — Security

## 138. API Authentication

Internal APIs use approved service or user identity.

Partner APIs use approved partner authentication.

Provider callbacks use connector-specific verification.

---

## 139. API Authorization

Every API documents required permissions.

Tenant-scoped endpoints validate resource Tenant ID.

---

## 140. Rate Limiting

Rate limits apply to:

- partner APIs;
- callback endpoints;
- administrative APIs;
- operations APIs;
- evidence export;
- mapping simulation;
- routing simulation.

---

## 141. Payload Protection

Controls include:

- request-size limits;
- schema validation;
- sensitive-field masking;
- content-type validation;
- denial of unknown media types;
- no unrestricted payload logging.

---

## 142. Event Security

Kafka access is least-privileged by topic and consumer group.

Security-sensitive topics require stronger access controls.

---

## 143. Swagger Security

Swagger UI access in production requires authentication and role checks.

Provider callback examples shall not reveal secret structure.

---

# Part XXVII — Observability

## 144. API Metrics

Recommended metrics:

```text
integration_api_requests_total
integration_api_errors_total
integration_api_duration_seconds
integration_api_idempotency_replays_total
integration_api_concurrency_conflicts_total
integration_api_rate_limited_total
integration_api_deprecated_version_calls_total
```

---

## 145. Event Metrics

```text
integration_events_published_total
integration_event_publish_failures_total
integration_outbox_age_seconds
integration_outbox_backlog
integration_event_consumer_lag
integration_event_dead_letter_total
integration_event_schema_failures_total
integration_event_duplicates_total
```

---

## 146. Trace Correlation

REST request, Integration Operation, Attempt, outbox event, Kafka event, and consumer processing shall share correlation.

---

## 147. Logs

API logs may include:

- route;
- status;
- duration;
- principal type;
- tenant-safe reference;
- request ID;
- correlation;
- error code.

Event logs may include:

- Event ID;
- Event Type;
- topic;
- partition;
- aggregate reference;
- correlation.

Restricted payloads remain excluded.

---

## 148. Alerts

Alert on:

- OpenAPI implementation drift;
- deprecated API use beyond threshold;
- high API error rate;
- idempotency conflict spike;
- callback unauthorized spike;
- outbox age;
- publication failure;
- consumer lag;
- dead-letter growth;
- event-schema incompatibility;
- unowned consumer group;
- topic authorization failure.

---

# Part XXVIII — Testing

## 149. API Unit and Component Tests

Test:

- request validation;
- authorization;
- tenant scope;
- idempotency;
- optimistic concurrency;
- lifecycle commands;
- pagination;
- filtering;
- safe errors;
- masking;
- OpenAPI examples.

---

## 150. OpenAPI Contract Tests

Automated tests shall verify:

- implementation paths match specification;
- request and response schemas match;
- documented status codes exist;
- error schemas are standard;
- examples validate;
- authentication is documented;
- idempotency and concurrency headers are documented.

---

## 151. Consumer Contract Tests

Internal and UI consumers shall run contract tests against:

- operation APIs;
- connector-management APIs;
- mapping and routing APIs;
- file and reconciliation APIs;
- operations APIs.

---

## 152. Event Producer Tests

Test:

- envelope;
- Event ID;
- Tenant ID;
- aggregate version;
- topic;
- key;
- schema;
- classification;
- minimized payload;
- outbox atomicity.

---

## 153. Event Consumer Tests

Test:

- duplicate event;
- unknown optional field;
- unknown enum;
- out-of-order aggregate version;
- schema-invalid event;
- wrong tenant;
- poison event;
- replay;
- consumer restart.

---

## 154. Compatibility Tests

Test:

- old client against new compatible API;
- new optional response field;
- new enum value;
- deprecated field;
- event version evolution;
- consumer tolerance;
- rejected incompatible change.

---

## 155. Security Tests

Test:

- unauthorized endpoint;
- wrong tenant;
- Swagger access;
- callback endpoint enumeration;
- oversized payload;
- secret exposure;
- evidence export;
- event-topic authorization;
- restricted payload in event;
- injection through filters.

---

## 156. Performance Tests

Measure:

- operation submission;
- operation query;
- list pagination;
- routing simulation;
- mapping simulation;
- callback burst;
- file-item query;
- outbox throughput;
- event-consumer lag;
- Swagger generation time where relevant.

---

## 157. Architecture Fitness Functions

Automated checks shall verify:

1. every public API has OpenAPI documentation.
2. lifecycle actions use explicit command endpoints.
3. provider DTOs do not appear in canonical APIs.
4. secret values do not appear in schemas.
5. material commands document idempotency.
6. mutable administrative commands document concurrency.
7. list endpoints are paginated.
8. filters are bounded and tenant-scoped.
9. callbacks do not expose Tenant ID directly.
10. standard error schema is used.
11. events use the standard envelope.
12. each event has one owner.
13. domain events are not published by Integration Hub.
14. events exclude restricted payloads.
15. state and outbox commit atomically.
16. consumers deduplicate Event ID.
17. topic keys follow ownership rules.
18. event schema compatibility is tested.
19. Swagger UI is available to authorized UI teams.
20. deprecated API and event use is observable.

---

# Part XXIX — First End-to-End Contracts

## 158. VerifyVehicle API

```text
POST /api/integration-hub/v1/operations
```

Request:

```json
{
  "operationName": "VerifyVehicle",
  "operationVersion": 1,
  "executionMode": "SYNCHRONOUS",
  "classification": "RESTRICTED",
  "businessContext": {
    "domain": "INSURANCE_PROPOSAL",
    "resourceType": "Proposal",
    "resourceId": "proposal-789",
    "resourceVersion": 3,
    "purpose": "UNDERWRITING_INPUT"
  },
  "data": {
    "vehicleIdentificationNumber": "MASKED",
    "registrationReference": "REG-123",
    "jurisdiction": "CA-BC"
  }
}
```

---

## 159. VerifyVehicle Response

```json
{
  "data": {
    "operationId": "op-vehicle-001",
    "status": "COMPLETED",
    "operationName": "VerifyVehicle",
    "operationVersion": 1,
    "result": {
      "verificationOutcome": "MATCHED",
      "confidence": 0.98,
      "discrepancies": []
    },
    "evidenceReference": "evidence-vehicle-001"
  }
}
```

---

## 160. VerifyVehicle Event

```text
IntegrationOperationCompleted
```

Payload summary:

```text
operationId
operationName
operationVersion
status
businessContextReference
evidenceReference
warningCount
```

Proposal Context then applies its own command and publishes its own domain event where appropriate.

---

## 161. Payment Callback Contract

Provider endpoint:

```text
POST /callbacks/v1/payment-provider-a
```

After verification and normalization, Integration Hub publishes:

```text
IntegrationCallbackApplied
IntegrationOperationCompleted
```

Payment Context validates:

- Payment Attempt;
- amount;
- currency;
- provider reference;
- current Payment state.

---

## 162. File Batch Contract

```text
POST /api/integration-hub/v1/file-batches
GET  /api/integration-hub/v1/file-batches/{fileBatchId}
GET  /api/integration-hub/v1/file-batches/{fileBatchId}/items
```

Relevant events:

```text
IntegrationFileBatchReceived
IntegrationFileBatchValidated
IntegrationFileBatchCompleted
IntegrationFileBatchReconciliationRequired
```

---

## 163. Connector Management UI Contract

UI teams require:

- Connector Instance list;
- create draft;
- validate;
- activate;
- suspend;
- health;
- secret-reference status;
- certification status;
- routing usage;
- audit timeline.

All are documented through Swagger.

---

## 164. First Contract Acceptance Criteria

- OpenAPI validates;
- Swagger UI renders all contract groups;
- TypeScript client generation succeeds;
- Java client generation succeeds where required;
- VerifyVehicle request and response examples pass;
- operation events pass schema validation;
- callback endpoint verification tests pass;
- file-batch APIs paginate;
- connector-management UI contracts expose no secrets;
- all command APIs use idempotency and concurrency where required;
- architecture fitness functions pass.

---

# Part XXX — Migration and Coexistence

## 165. Existing API Inventory

Inventory:

- direct provider endpoints;
- internal callers;
- UI calls;
- partner APIs;
- callback URLs;
- current error models;
- current authentication;
- pagination behavior;
- versioning;
- direct database reads;
- event topics;
- consumers;
- undocumented dependencies.

---

## 166. API Migration Pattern

1. define canonical contract;
2. publish OpenAPI;
3. create compatibility adapter;
4. add contract tests;
5. migrate one consumer;
6. monitor old endpoint use;
7. deprecate;
8. remove after confirmed migration.

---

## 167. Event Migration Pattern

1. identify current producer and consumers;
2. define owner;
3. define envelope;
4. create versioned schema;
5. publish through outbox;
6. run dual publication if necessary;
7. migrate consumers;
8. monitor lag and use;
9. retire old topic.

---

## 168. UI Migration

UI teams shall depend on generated or documented API clients.

They shall not depend on:

- direct database views;
- internal persistence entities;
- provider DTOs;
- hidden status codes;
- undocumented admin endpoints.

---

## 169. Coexistence

During coexistence:

- one contract is designated target;
- old and new versions have separate telemetry;
- idempotency spans equivalent command paths where required;
- events preserve one logical fact identity;
- retirement criteria are explicit.

---

# Part XXXI — Risks and Trade-Offs

## 170. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-AEC-001 | APIs mirror database tables | weak lifecycle control | explicit commands |
| INTHUB-AEC-002 | provider DTOs leak to clients | vendor lock-in | canonical contracts |
| INTHUB-AEC-003 | OpenAPI drifts from implementation | client failures | automated contract tests |
| INTHUB-AEC-004 | long-running work uses blocking APIs | timeout and resource risk | asynchronous contracts |
| INTHUB-AEC-005 | list APIs are unbounded | performance degradation | pagination |
| INTHUB-AEC-006 | event payloads contain restricted data | privacy breach | minimized schemas |
| INTHUB-AEC-007 | Integration Hub publishes domain events | ownership corruption | event ownership rules |
| INTHUB-AEC-008 | consumers assume global ordering | incorrect processing | partition-key rules |
| INTHUB-AEC-009 | events publish without outbox | lost facts | transactional outbox |
| INTHUB-AEC-010 | incompatible change is released silently | consumer outages | compatibility governance |
| INTHUB-AEC-011 | Swagger exposes sensitive examples | security leak | safe examples and access control |
| INTHUB-AEC-012 | catalogue over-specifies future APIs | delivery delay | first-slice implementation priority |

---

## 171. Trade-Offs

### 171.1 Rich Administrative APIs versus Security

Rich APIs improve UI and operational productivity.

They require explicit permissions, audit, and masking.

### 171.2 One Combined OpenAPI versus Module Specifications

A combined specification improves discoverability.

Module-owned fragments preserve ownership and maintainability.

### 171.3 Event Granularity versus Consumer Simplicity

Fine-grained events improve observability.

Too many public events create coupling; only stable facts should be public.

### 171.4 Cursor Pagination versus Simplicity

Cursor pagination handles large operational datasets safely.

Offset pagination may remain acceptable for small catalogues.

### 171.5 Event Payload Richness versus Privacy

Rich payloads reduce follow-up queries.

References and summaries preserve security and ownership.

---

# Part XXXII — Confirmed Decisions

## 172. Architecture Decisions

This document confirms:

1. REST and OpenAPI are the synchronous contract standards.
2. Swagger UI is mandatory for UI and integration teams.
3. lifecycle actions use explicit command endpoints.
4. canonical APIs do not expose provider DTOs or secrets.
5. long-running operations use asynchronous contracts.
6. material commands require idempotency.
7. mutable administrative commands use optimistic concurrency.
8. list endpoints are paginated and filters are bounded.
9. standard errors use stable codes and safe details.
10. API versioning uses explicit major versions.
11. Integration Hub events represent integration facts only.
12. all events use the standard tenant-aware envelope.
13. event ownership is explicit.
14. topic structure follows bounded capabilities.
15. partition keys preserve aggregate-local ordering.
16. events are minimized and classification-aware.
17. transactional outbox is mandatory.
18. consumers are idempotent and duplicate-aware.
19. OpenAPI and event schemas are compatibility-tested.
20. the next document is `integration-hub/11-observability-reconciliation-and-operations.md`.

---

# Part XXXIII — Review and Approval

## 173. Review Questions

1. Are API classifications complete?
2. Are command and query boundaries clear?
3. Is the standard error model sufficient?
4. Are idempotency and concurrency contracts complete?
5. Are all module API groups covered?
6. Are callback and file contracts safe?
7. Are OpenAPI and Swagger requirements sufficient for UI teams?
8. Is the event envelope complete?
9. Are topic ownership and partitioning correct?
10. Are event payload restrictions strong enough?
11. Is transactional outbox applied consistently?
12. Are compatibility and deprecation rules complete?
13. Are security and observability controls adequate?
14. Are first end-to-end contracts representative?
15. Can operations and reconciliation architecture proceed from this catalogue?

---

## 174. Approval Criteria

This document may move from `Draft` to `Review` when:

- API principles;
- classifications;
- envelopes;
- errors;
- versioning;
- Operation APIs;
- Catalogue APIs;
- Connector APIs;
- Mapping APIs;
- Routing APIs;
- callback APIs;
- file APIs;
- evidence APIs;
- security APIs;
- certification APIs;
- pagination;
- idempotency;
- OpenAPI;
- Swagger;
- event principles;
- envelope;
- topics;
- catalogue;
- publication;
- consumption;
- governance;
- security;
- observability;
- testing;
- first contracts;
- migration;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- API Architect approves;
- Event Architect approves;
- Security Architect approves;
- Connector Platform Lead approves;
- Mapping Platform Lead approves;
- Operations Architect approves;
- Quality Architect approves;
- UI Architecture Lead approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 175. References

### 175.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`
- `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
- `integration-hub/07-outbound-integration-orchestration.md`
- `integration-hub/08-routing-resilience-and-idempotency.md`
- `integration-hub/09-security-secrets-and-tenant-isolation.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 175.2 Technology References

- Java 21;
- Spring Boot;
- Spring Security;
- Spring Data;
- Spring Kafka;
- PostgreSQL;
- Kafka;
- Redis;
- Temporal Java SDK;
- OpenTelemetry;
- Flyway or Liquibase;
- Testcontainers;
- Resilience4j;
- Docker Compose;
- OpenAPI and Swagger.

### 175.3 Architecture Reference Areas

- REST API design;
- command and query separation;
- OpenAPI governance;
- Swagger documentation;
- transactional outbox;
- event envelopes;
- topic ownership;
- event compatibility;
- idempotent consumers;
- contract testing.
