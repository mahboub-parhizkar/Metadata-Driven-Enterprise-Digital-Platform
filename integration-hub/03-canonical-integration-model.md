# Integration Hub Canonical Integration Model
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-CIM-003  
Owner: Integration Hub Domain Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the canonical integration model for the Integration Hub.

The canonical model provides the stable internal language used by platform and domain services when requesting, executing, observing, and reconciling external integrations.

It defines:

- canonical operation definitions;
- integration operation instances;
- execution attempts;
- connector and mapping references;
- routing decisions;
- provider references;
- normalized results;
- normalized errors;
- callback receipts;
- file-batch references;
- integration evidence;
- reconciliation references;
- idempotency;
- lifecycle transitions;
- tenant and security context;
- persistence ownership;
- APIs;
- events;
- invariants;
- first motor-insurance examples.

The model intentionally separates:

- business intent from provider implementation;
- Integration Hub state from domain state;
- canonical data from provider-specific payloads;
- execution evidence from business audit;
- provider acknowledgment from authoritative domain acceptance;
- retry from duplicate side effects;
- callback receipt from business completion;
- file receipt from successful business processing;
- reconciliation exception from silent correction.

The model shall be reusable across enterprise domains while supporting insurance as the first proving domain.

---

## 2. Relationship to Other Documents

This document follows:

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`

It precedes:

1. `integration-hub/04-connector-and-provider-architecture.md`
2. `integration-hub/05-mapping-and-transformation-runtime.md`
3. `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
4. `integration-hub/07-outbound-integration-orchestration.md`
5. `integration-hub/08-routing-resilience-and-idempotency.md`
6. `integration-hub/09-security-secrets-and-tenant-isolation.md`
7. `integration-hub/10-integration-api-and-event-catalogue.md`
8. `integration-hub/11-observability-reconciliation-and-operations.md`
9. `integration-hub/12-integration-test-strategy.md`
10. `integration-hub/13-integration-hub-delivery-roadmap.md`

It aligns with:

- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

---

## 3. Audience

Primary readers include:

- Integration Hub Architects;
- Domain Architects;
- Backend Engineers;
- Integration Engineers;
- API Architects;
- Event Architects;
- Data Architects;
- Security Architects;
- Workflow Architects;
- Operations Engineers;
- Quality Engineers;
- Architecture Review Boards.

---

## 4. Objectives

The canonical model shall:

1. provide provider-neutral integration semantics;
2. preserve strict tenant isolation;
3. support synchronous, asynchronous, callback, polling, event, and file patterns;
4. support retry without duplicate external side effects;
5. support versioned mapping and routing evidence;
6. support connector certification and provider replacement;
7. preserve operation history;
8. support reconciliation;
9. keep provider data outside domain aggregates;
10. keep Integration Hub status separate from domain status;
11. support PostgreSQL persistence;
12. support Kafka event publication through outbox;
13. support Temporal coordination;
14. support operational query and support actions;
15. support the first `VerifyVehicle` use case.

---

# Part I — Core Concepts

## 5. Canonical Operation Definition

A Canonical Operation Definition describes a provider-neutral external capability.

Examples:

```text
VerifyVehicle
ValidateAddress
AuthorizePayment
ExecuteRefund
AssignRepairAssessment
CreateSignatureRequest
SubmitRegulatoryReport
```

It defines:

```text
canonicalOperationDefinitionId
operationName
operationVersion
businessPurpose
requestSchemaReference
resultSchemaReference
errorCatalogueReference
classification
idempotencyPolicyReference
timeoutPolicyReference
reconciliationPolicyReference
evidencePolicyReference
supportedExecutionModes
status
effectiveInterval
```

---

## 6. Canonical Operation Definition Status

Recommended statuses:

```text
DRAFT
REVIEW
APPROVED
ACTIVE
DEPRECATED
RETIRED
```

Only active versions may be used for new Integration Operations.

Historical operations continue to reference the exact version used.

---

## 7. Integration Operation

An Integration Operation is the aggregate root representing one requested external integration execution.

It answers:

> What canonical external action was requested, for which tenant and business context, under which versioned policies, and what is the current integration outcome?

Canonical fields:

```text
operationId
tenantId
operationName
operationVersion
executionMode
status
businessContext
requestPayload
requestSchemaVersion
requestedAt
effectiveAt
createdBy
correlationId
causationId
idempotencyKey
classification
routingDecisionId
selectedConnectorInstanceId
selectedConnectorVersion
requestMappingVersion
responseMappingVersion
providerReference
normalizedResult
normalizedErrors
evidenceReference
reconciliationStatus
aggregateVersion
```

---

## 8. Integration Attempt

An Integration Attempt represents one external execution attempt associated with an Integration Operation.

It answers:

> How many times did the Hub attempt the provider interaction, and what happened in each attempt?

Canonical fields:

```text
attemptId
operationId
attemptNumber
connectorInstanceId
connectorVersion
mappingVersion
startedAt
submittedAt
completedAt
status
providerRequestHash
providerResponseHash
providerReference
normalizedError
retryDecision
retryScheduledAt
```

---

## 9. Routing Decision

A Routing Decision records how a Connector Instance was selected.

Canonical fields:

```text
routingDecisionId
operationId
routingPolicyId
routingPolicyVersion
candidateConnectorInstanceIds
selectedConnectorInstanceId
excludedCandidates
selectionReasonCodes
fallbackUsed
decidedAt
```

---

## 10. Provider Reference

A Provider Reference associates canonical operation state with an external identifier.

Examples:

- payment transaction ID;
- external assessment case ID;
- signature envelope ID;
- regulatory submission ID;
- file batch reference.

Canonical fields:

```text
providerReferenceId
tenantId
operationId
connectorInstanceId
providerCode
referenceType
referenceValue
effectiveInterval
status
createdAt
```

A provider reference does not grant access and is never globally unique without provider and tenant context.

---

## 11. Normalized Result

A Normalized Result is the provider-neutral output returned to the owning domain.

Canonical fields:

```text
resultType
resultVersion
resultStatus
data
warnings
providerReference
completedAt
evidenceReference
```

The exact `data` schema belongs to the Canonical Operation Version.

---

## 12. Normalized Error

A Normalized Error converts provider-specific failure into a stable internal error.

Canonical fields:

```text
errorCode
errorCategory
retryable
message
providerCode
providerMessageReference
details
occurredAt
```

Recommended categories:

```text
VALIDATION
AUTHENTICATION
AUTHORIZATION
RATE_LIMIT
TIMEOUT
DEPENDENCY_UNAVAILABLE
PROVIDER_REJECTED
MAPPING
SECURITY
DUPLICATE
UNKNOWN
```

---

## 13. Integration Evidence

Integration Evidence records execution traceability.

Canonical fields:

```text
evidenceId
tenantId
operationId
attemptId
evidenceType
connectorInstanceId
connectorVersion
mappingVersion
routingPolicyVersion
requestHash
responseHash
providerReference
fileReference
classification
retentionClass
createdAt
```

Evidence may reference securely retained payloads, but ordinary APIs and events expose only evidence references and metadata.

---

## 14. Callback Receipt

A Callback Receipt records one inbound provider callback before or after it is applied to an Integration Operation.

Canonical fields:

```text
callbackReceiptId
tenantId
connectorInstanceId
providerEventId
providerReference
callbackType
receivedAt
signatureStatus
replayStatus
schemaValidationStatus
payloadHash
mappingVersion
operationId
processingStatus
quarantineReason
evidenceReference
```

---

## 15. File Batch

A File Batch represents one external file intake or outbound file generation lifecycle.

Canonical fields:

```text
fileBatchId
tenantId
sourceOrTarget
connectorInstanceId
batchType
businessDate
fileName
fileHash
schemaVersion
recordCount
acceptedCount
rejectedCount
status
archiveReference
evidenceReference
aggregateVersion
```

---

## 16. Reconciliation Reference

An Integration Operation may reference reconciliation state.

Canonical fields:

```text
reconciliationReferenceId
operationId
reconciliationRunId
reconciliationType
status
exceptionCount
lastCheckedAt
```

The full Reconciliation aggregate is owned by the Reconciliation module.

---

# Part II — Aggregate Boundaries

## 17. Integration Operation Aggregate

The Integration Operation aggregate owns:

- operation identity;
- lifecycle;
- execution mode;
- canonical request;
- selected Connector Instance reference;
- current provider reference;
- normalized result;
- normalized errors;
- reconciliation status;
- transition history reference;
- idempotency link.

It does not own:

- Connector Definition;
- Mapping Artifact;
- Routing Policy;
- provider credentials;
- domain business state;
- full reconciliation details.

---

## 18. Connector Definition Aggregate

The Connector Definition aggregate owns:

- connector identity;
- connector family;
- supported operation versions;
- supported execution modes;
- authentication capabilities;
- callback capabilities;
- file capabilities;
- required configuration schema;
- implementation version;
- lifecycle status.

---

## 19. Connector Instance Aggregate

The Connector Instance aggregate owns:

- tenant scope;
- environment;
- provider account;
- endpoint configuration;
- secret references;
- jurisdiction scope;
- product and channel scope;
- resilience-policy references;
- rate-limit references;
- effective interval;
- activation state;
- health classification.

It does not own raw credentials.

---

## 20. Mapping Artifact Aggregate

The Mapping Artifact aggregate owns:

- mapping type;
- source schema;
- target schema;
- version;
- transformation definition;
- test examples;
- validation status;
- lifecycle;
- effective interval.

---

## 21. File Batch Aggregate

The File Batch aggregate owns:

- file identity;
- source;
- batch type;
- lifecycle;
- counts;
- record-processing summary;
- archive reference;
- transition history.

Individual batch items may be modeled as child entities or separately partitioned records depending on scale.

---

## 22. Reconciliation Aggregate

The Reconciliation aggregate owns:

- reconciliation scope;
- source totals;
- provider totals;
- tolerances;
- exceptions;
- resolution evidence;
- lifecycle.

It does not own domain correction.

---

# Part III — Value Objects

## 23. Tenant Integration Context

```text
tenantId
environment
jurisdiction
dataResidencyPolicy
businessUnit
channel
```

---

## 24. Business Context

Business Context links an Integration Operation to the requesting domain without importing domain aggregates.

Recommended fields:

```text
domain
resourceType
resourceId
resourceVersion
purpose
productId
policyId
claimId
partyId
paymentId
```

Only relevant references are populated.

---

## 25. Execution Mode

Recommended values:

```text
SYNCHRONOUS
ASYNCHRONOUS_CALLBACK
ASYNCHRONOUS_POLLING
EVENT_TRIGGERED
FILE_INBOUND
FILE_OUTBOUND
SCHEDULED
```

---

## 26. Data Classification

Recommended values:

```text
PUBLIC
INTERNAL
CONFIDENTIAL
RESTRICTED
HIGHLY_RESTRICTED
```

Classification affects routing, logging, evidence, support access, provider eligibility, and retention.

---

## 27. Effective Interval

```text
effectiveFrom
effectiveTo
```

Intervals are inclusive-exclusive unless the platform standard defines otherwise.

---

## 28. Request Fingerprint

A Request Fingerprint is derived from:

- tenant;
- operation name;
- operation version;
- canonical request;
- relevant business context.

It supports idempotency without storing sensitive plaintext duplicates.

---

## 29. Provider Account Reference

```text
providerCode
providerAccountId
connectorInstanceId
environment
```

---

## 30. Retry Decision

```text
retryable
reasonCode
attemptLimit
nextAttemptAt
businessDeadline
```

---

# Part IV — Integration Operation Lifecycle

## 31. Operation Status

Recommended values:

```text
CREATED
VALIDATING
VALIDATION_FAILED
ROUTING
QUEUED
SUBMITTING
SUBMITTED
AWAITING_RESPONSE
AWAITING_CALLBACK
POLLING
COMPLETED
COMPLETED_WITH_WARNINGS
FAILED_RETRYABLE
FAILED_PERMANENT
CANCELLATION_REQUESTED
CANCELLED
RECONCILIATION_REQUIRED
RECONCILED
EXPIRED
```

---

## 32. Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> VALIDATING
    VALIDATING --> VALIDATION_FAILED
    VALIDATING --> ROUTING
    ROUTING --> QUEUED
    ROUTING --> SUBMITTING
    QUEUED --> SUBMITTING
    SUBMITTING --> SUBMITTED
    SUBMITTED --> AWAITING_RESPONSE
    SUBMITTED --> AWAITING_CALLBACK
    SUBMITTED --> POLLING
    AWAITING_RESPONSE --> COMPLETED
    AWAITING_RESPONSE --> COMPLETED_WITH_WARNINGS
    AWAITING_RESPONSE --> FAILED_RETRYABLE
    AWAITING_RESPONSE --> FAILED_PERMANENT
    AWAITING_CALLBACK --> COMPLETED
    AWAITING_CALLBACK --> FAILED_RETRYABLE
    POLLING --> COMPLETED
    POLLING --> FAILED_RETRYABLE
    FAILED_RETRYABLE --> QUEUED
    FAILED_RETRYABLE --> RECONCILIATION_REQUIRED
    SUBMITTED --> RECONCILIATION_REQUIRED
    RECONCILIATION_REQUIRED --> RECONCILED
    RECONCILIATION_REQUIRED --> FAILED_PERMANENT
    CREATED --> CANCELLED
    QUEUED --> CANCELLED
    AWAITING_CALLBACK --> CANCELLATION_REQUESTED
    CANCELLATION_REQUESTED --> CANCELLED
```

---

## 33. Transition Rules

Examples:

- `CREATED → VALIDATING` requires active Canonical Operation Version.
- `VALIDATING → ROUTING` requires valid tenant, request schema, classification, and idempotency reservation.
- `ROUTING → SUBMITTING` requires eligible active Connector Instance.
- `SUBMITTING → SUBMITTED` requires persisted Integration Attempt.
- `SUBMITTED → COMPLETED` requires normalized result.
- `FAILED_RETRYABLE → QUEUED` requires Retry Decision approval.
- `FAILED_PERMANENT` is terminal unless a new operation is created.
- `RECONCILIATION_REQUIRED` indicates uncertain or mismatched provider state.
- `RECONCILED` records resolution of integration uncertainty, not automatic domain correction.

---

## 34. Terminal States

Terminal states include:

```text
VALIDATION_FAILED
COMPLETED
COMPLETED_WITH_WARNINGS
FAILED_PERMANENT
CANCELLED
RECONCILED
EXPIRED
```

A terminal Integration Operation remains immutable except for append-only operational annotations and linked reconciliation evidence.

---

# Part V — Attempt Lifecycle

## 35. Attempt Status

Recommended values:

```text
CREATED
PREPARING
SUBMITTING
SUBMITTED
RESPONSE_RECEIVED
CALLBACK_RECEIVED
SUCCEEDED
FAILED_RETRYABLE
FAILED_PERMANENT
TIMED_OUT
CANCELLED
UNKNOWN
```

---

## 36. Attempt Invariants

- Attempt Number starts at 1.
- Attempt Number is unique within the Operation.
- each provider submission has one Attempt record.
- retries create a new Attempt.
- provider idempotency reference may be reused according to policy.
- a completed Attempt is immutable.
- `UNKNOWN` requires reconciliation or polling.
- an Attempt cannot change the canonical request semantics.

---

# Part VI — Canonical Request Model

## 37. Request Envelope

Representative structure:

```json
{
  "operationName": "VerifyVehicle",
  "operationVersion": 1,
  "tenantId": "tenant-123",
  "correlationId": "corr-123",
  "causationId": "proposal-command-456",
  "idempotencyKey": "proposal-789-vehicle-verification",
  "requestedAt": "2026-07-29T10:00:00Z",
  "effectiveAt": "2026-08-01T00:00:00Z",
  "executionMode": "SYNCHRONOUS",
  "classification": "RESTRICTED",
  "businessContext": {
    "domain": "INSURANCE_PROPOSAL",
    "resourceType": "Proposal",
    "resourceId": "proposal-789",
    "resourceVersion": 3,
    "purpose": "UNDERWRITING_INPUT"
  },
  "data": {}
}
```

---

## 38. Request Validation

Validation includes:

- active operation version;
- schema;
- tenant;
- classification;
- purpose;
- required business context;
- execution mode;
- idempotency key;
- effective time;
- data residency;
- provider eligibility;
- size limits.

---

## 39. Request Immutability

Once an Integration Operation moves beyond `VALIDATING`, its canonical request is immutable.

A changed business request requires a new Integration Operation and idempotency key.

---

# Part VII — Canonical Result Model

## 40. Result Envelope

Representative structure:

```json
{
  "operationId": "operation-123",
  "status": "COMPLETED",
  "operationName": "VerifyVehicle",
  "operationVersion": 1,
  "providerReference": {
    "providerCode": "VEHICLE_SIMULATOR",
    "referenceType": "VERIFICATION_CASE",
    "referenceValue": "sim-456"
  },
  "connector": {
    "connectorInstanceId": "connector-instance-1",
    "connectorVersion": "1.0.0"
  },
  "mapping": {
    "requestMappingVersion": "1.0.0",
    "responseMappingVersion": "1.0.0"
  },
  "data": {},
  "warnings": [],
  "evidenceReference": "evidence-123",
  "completedAt": "2026-07-29T10:00:01Z"
}
```

---

## 41. Result Status

Recommended values:

```text
SUCCESS
SUCCESS_WITH_WARNINGS
REJECTED
UNAVAILABLE
UNKNOWN
```

This status is operation-specific and does not replace the Integration Operation lifecycle status.

---

## 42. Warnings

Warnings may include:

- incomplete provider data;
- confidence below threshold;
- non-material unmapped field;
- stale external data;
- fallback provider used;
- provider response delay;
- reconciliation pending.

Warnings do not silently become success conditions in the domain.

---

# Part VIII — Idempotency Model

## 43. Idempotency Record

Canonical fields:

```text
idempotencyRecordId
tenantId
operationName
operationVersion
idempotencyKey
requestFingerprint
operationId
status
providerIdempotencyReference
responseReference
createdAt
completedAt
expiresAt
```

---

## 44. Idempotency Status

```text
RESERVED
IN_PROGRESS
COMPLETED
FAILED_REPLAYABLE
CONFLICT
EXPIRED
```

---

## 45. Idempotency Invariants

- key uniqueness is tenant and operation scoped;
- same key and same fingerprint returns existing Operation;
- same key and different fingerprint returns conflict;
- completed response may be replayed safely;
- expiration does not delete business evidence;
- provider idempotency does not replace local idempotency.

---

# Part IX — Callback Model

## 46. Callback Processing Lifecycle

Recommended statuses:

```text
RECEIVED
AUTHENTICATING
AUTHENTICATION_FAILED
REPLAY_REJECTED
SCHEMA_INVALID
MAPPED
OPERATION_MATCHED
APPLIED
QUARANTINED
IGNORED_DUPLICATE
```

---

## 47. Callback Matching

A callback may match an Integration Operation through:

- provider event ID;
- provider transaction reference;
- callback correlation token;
- provider account;
- Connector Instance;
- tenant;
- operation-specific reference.

Ambiguous matching results in quarantine.

---

## 48. Callback Invariants

- raw callback is untrusted until verified;
- duplicate callback does not duplicate operation completion;
- callback may complete only an eligible Operation;
- callback cannot change tenant;
- callback evidence is immutable;
- callback cannot directly mutate domain state.

---

# Part X — File Batch Model

## 49. File Batch Status

```text
RECEIVED
SCANNING
REJECTED_SECURITY
VALIDATING
SCHEMA_INVALID
PROCESSING
PROCESSED_WITH_ERRORS
COMPLETED
RECONCILIATION_REQUIRED
ARCHIVED
QUARANTINED
```

---

## 50. File Batch Item

Canonical fields:

```text
fileBatchItemId
fileBatchId
recordNumber
businessKey
payloadHash
status
normalizedOperationReference
errorCodes
createdAt
processedAt
```

---

## 51. File Batch Invariants

- file hash is immutable;
- duplicate file is detected before side effects;
- accepted and rejected counts reconcile with total records;
- each material record is idempotent;
- archive occurs only after required retention and security processing;
- malicious or untrusted files remain quarantined;
- batch completion does not imply every domain action succeeded unless explicitly defined.

---

# Part XI — Evidence Model

## 52. Evidence Types

Recommended values:

```text
CANONICAL_REQUEST
ROUTING_DECISION
PROVIDER_REQUEST
PROVIDER_RESPONSE
CALLBACK
FILE
MAPPING_RESULT
ERROR
RETRY_HISTORY
RECONCILIATION
CERTIFICATION
```

---

## 53. Evidence Storage

Evidence metadata remains relational.

Large or restricted payloads may be stored in approved object storage with:

- encryption;
- Tenant ID;
- classification;
- retention;
- hash;
- access policy;
- Legal Hold support.

---

## 54. Evidence Access

Evidence access requires:

- authenticated identity;
- tenant permission;
- purpose;
- classification access;
- support session where applicable;
- audit.

---

## 55. Evidence Immutability

Evidence is append-only.

Corrections create new evidence items and references.

---

# Part XII — Reconciliation Model

## 56. Reconciliation Status

```text
NOT_REQUIRED
PENDING
MATCHED
MATCHED_WITH_TOLERANCE
EXCEPTION
FAILED
RESOLVED
```

---

## 57. Reconciliation Trigger

Reconciliation may be triggered by:

- uncertain Attempt;
- provider settlement file;
- scheduled control;
- external acknowledgment;
- callback mismatch;
- missing callback;
- amount discrepancy;
- status discrepancy;
- manual request.

---

## 58. Reconciliation Invariants

- mismatch is preserved as evidence;
- source and provider values remain immutable;
- resolution is explicit;
- domain correction uses owned commands;
- financial amount and currency are compared together;
- tenant scope is mandatory.

---

# Part XIII — Security and Tenant Model

## 59. Actor Context

Canonical fields:

```text
actorType
actorId
servicePrincipalId
supportSessionId
representedPartyId
```

The Integration Hub derives trusted actor context from Foundation security services.

---

## 60. Secret Reference

Canonical fields:

```text
secretReferenceId
secretPurpose
secretProvider
secretVersionReference
activationTime
expiryTime
```

Raw secret values never enter the canonical model.

---

## 61. Tenant Isolation Invariants

- every aggregate has Tenant ID where tenant-scoped;
- Connector Instance lookup is tenant-scoped;
- provider reference queries are tenant-scoped;
- callback resolution validates tenant;
- evidence retrieval validates tenant;
- idempotency keys cannot collide across tenants;
- cross-tenant reconciliation is prohibited except approved aggregate reporting.

---

# Part XIV — Temporal and Versioning Model

## 62. Time Semantics

The model distinguishes:

```text
createdAt
requestedAt
effectiveAt
submittedAt
providerOccurredAt
callbackReceivedAt
completedAt
reconciledAt
recordedAt
```

---

## 63. Version References

Every material Operation preserves:

- canonical operation version;
- connector version;
- Connector Instance version where applicable;
- request mapping version;
- response mapping version;
- callback mapping version;
- routing-policy version;
- resilience-policy version;
- package version where invoked from Metadata Runtime.

---

## 64. Historical Reproducibility

Historical evidence must allow reconstruction of:

- which canonical request was used;
- which provider was selected;
- which mapping transformed the data;
- which connector executed;
- which policy controlled retries;
- which normalized result was returned.

---

# Part XV — Persistence Model

## 65. Suggested PostgreSQL Tables

```text
integration_catalogue.canonical_operation_definition
integration_catalogue.canonical_operation_version
integration_execution.integration_operation
integration_execution.integration_attempt
integration_execution.integration_transition
integration_execution.integration_outbox
integration_routing.routing_decision
integration_idempotency.integration_idempotency
integration_inbound.callback_receipt
integration_file.file_batch
integration_file.file_batch_item
integration_evidence.integration_evidence
integration_evidence.provider_reference
integration_reconciliation.reconciliation_reference
```

---

## 66. Integration Operation Table

Recommended columns:

```text
operation_id
tenant_id
operation_name
operation_version
execution_mode
status
business_context_json
request_payload_json
request_fingerprint
requested_at
effective_at
correlation_id
causation_id
idempotency_key
classification
routing_decision_id
connector_instance_id
connector_version
request_mapping_version
response_mapping_version
provider_reference_id
normalized_result_json
normalized_errors_json
evidence_reference_id
reconciliation_status
aggregate_version
created_at
updated_at
```

---

## 67. Indexes

Important indexes:

- tenant and operation ID;
- tenant, operation name, status;
- tenant and idempotency key;
- provider reference;
- correlation ID;
- status and age;
- callback provider event ID;
- file hash;
- reconciliation status;
- outbox status and age.

---

## 68. Constraints

Important constraints:

- Tenant ID is immutable;
- operation name and version are immutable after validation;
- idempotency uniqueness is tenant-scoped;
- Attempt Number is unique per Operation;
- completed Operations cannot return to active execution states;
- provider references are scoped by provider and Connector Instance;
- evidence hashes are immutable;
- file hash and source identify duplicates;
- reconciliation status cannot become matched without evidence.

---

# Part XVI — Transaction Boundaries

## 69. Operation Creation Transaction

One transaction may include:

- Integration Operation;
- Idempotency reservation;
- initial Transition;
- Outbox event.

---

## 70. Attempt Start Transaction

One transaction may include:

- Attempt creation;
- Operation status transition;
- Transition record;
- Outbox event.

---

## 71. Provider Call Boundary

Provider call occurs outside the database transaction.

After completion, a new local transaction records:

- Attempt result;
- Operation result;
- evidence references;
- Transition;
- Outbox event.

---

## 72. Callback Transaction

One callback-processing transaction may include:

- Callback Receipt update;
- duplicate check;
- Operation result application;
- Transition;
- evidence reference;
- Outbox event.

The owning domain still applies its own business transition separately.

---

# Part XVII — APIs

## 73. Operation APIs

Representative endpoints:

```text
POST /api/integration-hub/v1/operations
GET  /api/integration-hub/v1/operations/{operationId}
GET  /api/integration-hub/v1/operations/{operationId}/attempts
GET  /api/integration-hub/v1/operations/{operationId}/evidence
POST /api/integration-hub/v1/operations/{operationId}/commands/retry
POST /api/integration-hub/v1/operations/{operationId}/commands/cancel
POST /api/integration-hub/v1/operations/{operationId}/commands/reconcile
```

---

## 74. Catalogue APIs

```text
GET  /api/integration-hub/v1/catalogue/operations
GET  /api/integration-hub/v1/catalogue/operations/{operationName}/versions/{version}
POST /api/integration-hub/v1/catalogue/operations/{id}/commands/validate
POST /api/integration-hub/v1/catalogue/operations/{id}/commands/activate
POST /api/integration-hub/v1/catalogue/operations/{id}/commands/deprecate
```

---

## 75. Callback APIs

Provider callback endpoints are connector-specific behind the Inbound Gateway.

They do not expose generic domain commands.

---

# Part XVIII — Events

## 76. Operation Events

```text
IntegrationOperationCreated
IntegrationOperationValidated
IntegrationOperationRouted
IntegrationOperationSubmitted
IntegrationOperationCompleted
IntegrationOperationCompletedWithWarnings
IntegrationOperationFailed
IntegrationOperationCancelled
IntegrationOperationReconciliationRequired
IntegrationOperationReconciled
```

---

## 77. Attempt Events

```text
IntegrationAttemptCreated
IntegrationAttemptSubmitted
IntegrationAttemptTimedOut
IntegrationAttemptFailed
IntegrationAttemptSucceeded
```

---

## 78. Callback and File Events

```text
IntegrationCallbackReceived
IntegrationCallbackRejected
IntegrationCallbackApplied
IntegrationFileBatchReceived
IntegrationFileBatchValidated
IntegrationFileBatchCompleted
IntegrationFileBatchQuarantined
```

---

## 79. Event Envelope Requirements

Every event includes:

- Event ID;
- Event Type;
- Event Version;
- Tenant ID;
- aggregate type;
- aggregate ID;
- occurred time;
- correlation;
- causation;
- classification;
- minimized payload.

---

# Part XIX — Example: VerifyVehicle

## 80. Canonical Request Data

Representative fields:

```text
vehicleIdentificationNumber
registrationReference
make
model
modelYear
jurisdiction
verificationPurpose
```

Only necessary fields are included.

---

## 81. Canonical Result Data

Representative fields:

```text
verificationOutcome
normalizedVehicleIdentity
registrationStatus
technicalAttributes
theftIndicator
valueReference
confidence
discrepancies
dataAsOf
```

---

## 82. VerifyVehicle Outcome

Recommended values:

```text
MATCHED
MATCHED_WITH_WARNINGS
DISCREPANCY
NOT_FOUND
MANUAL_REVIEW_REQUIRED
PROVIDER_UNAVAILABLE
```

The Proposal context decides what these outcomes mean for progression or Underwriting referral.

---

## 83. VerifyVehicle Flow

```mermaid
sequenceDiagram
    autonumber
    participant Proposal as Proposal Context
    participant Hub as Integration Hub
    participant Route as Routing
    participant Map as Mapping
    participant Connector as Vehicle Connector
    participant Provider as Simulator
    participant Evidence as Evidence

    Proposal->>Hub: VerifyVehicle canonical request
    Hub->>Hub: Validate and reserve idempotency
    Hub->>Route: Resolve Connector Instance
    Route-->>Hub: Selected connector
    Hub->>Map: Transform request
    Map-->>Hub: Provider request
    Hub->>Connector: Execute
    Connector->>Provider: Verify
    Provider-->>Connector: Provider response
    Connector-->>Hub: Provider result
    Hub->>Map: Normalize
    Map-->>Hub: Canonical result
    Hub->>Evidence: Store evidence
    Hub-->>Proposal: Normalized result
    Proposal->>Proposal: Apply owned verification command
```

---

## 84. VerifyVehicle Invariants

- request is tenant-scoped;
- same idempotency key and request does not call provider twice;
- changed request with same key conflicts;
- provider DTO never reaches Proposal;
- result preserves Connector and Mapping Versions;
- discrepancy does not overwrite declared vehicle data silently;
- Proposal records both declaration and verification evidence;
- provider unavailable does not become a false match;
- logs exclude full vehicle identifiers where policy requires masking.

---

# Part XX — Testing Model

## 85. Aggregate Tests

Test:

- operation lifecycle;
- transition rules;
- terminal-state immutability;
- retry eligibility;
- cancellation;
- reconciliation requirement;
- normalized result application.

---

## 86. Repository Tests

Use PostgreSQL through Testcontainers to verify:

- migrations;
- constraints;
- tenant isolation;
- optimistic locking;
- idempotency uniqueness;
- Attempt Number uniqueness;
- outbox atomicity;
- JSON serialization;
- indexes.

---

## 87. Contract Tests

Test:

- request schema;
- result schema;
- normalized errors;
- unknown optional fields;
- version compatibility;
- classification;
- OpenAPI examples;
- event schemas.

---

## 88. Property-Based Tests

Useful for:

- idempotency;
- operation transition sequences;
- retry limits;
- callback duplicates;
- file counts;
- amount and currency reconciliation.

---

## 89. Architecture Fitness Functions

Automated checks shall verify:

1. canonical model has no provider-specific types.
2. Integration Operation includes Tenant ID.
3. operation version is immutable.
4. completed operations are immutable.
5. provider calls occur outside database transactions.
6. state and outbox commit atomically.
7. idempotency uniqueness is tenant-scoped.
8. callback cannot mutate domain tables.
9. evidence records connector and mapping versions.
10. normalized errors do not expose raw secrets.
11. file batches preserve hash and counts.
12. reconciliation does not directly change domain state.
13. Money values include currency.
14. every event uses the standard envelope.
15. historical operations preserve version references.

---

# Part XXI — Risks and Trade-Offs

## 90. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-CIM-001 | canonical model becomes provider-specific | vendor lock-in | connector isolation |
| INTHUB-CIM-002 | operation status is treated as business status | state corruption | explicit separation |
| INTHUB-CIM-003 | idempotency is scoped incorrectly | duplicate side effects | tenant-operation uniqueness |
| INTHUB-CIM-004 | provider reference is treated as globally unique | cross-provider mismatch | provider and connector scope |
| INTHUB-CIM-005 | JSON hides critical lifecycle data | weak querying and controls | relational critical fields |
| INTHUB-CIM-006 | callback applies to wrong operation | incorrect completion | strict matching and quarantine |
| INTHUB-CIM-007 | evidence exposes restricted payloads | security breach | references, masking, classification |
| INTHUB-CIM-008 | reconciliation changes domain state silently | business corruption | owned correction commands |
| INTHUB-CIM-009 | operation model becomes too generic | weak semantics | versioned operation-specific schemas |
| INTHUB-CIM-010 | attempt history is overwritten | poor support and audit | immutable attempts |
| INTHUB-CIM-011 | file completion is mistaken for business success | false reporting | batch and domain separation |
| INTHUB-CIM-012 | first implementation models every future case | delivery delay | motor-first scope |

---

## 91. Trade-Offs

### 91.1 Generic Operation Aggregate versus Typed Operations

A generic aggregate supports reuse.

Typed operation schemas preserve semantic safety.

The architecture uses a generic lifecycle with versioned operation-specific payload schemas.

### 91.2 JSON Payloads versus Relational Modeling

JSON supports varied operation payloads.

Critical lifecycle, routing, connector, tenant, and evidence references remain relational.

### 91.3 Rich Evidence versus Storage Cost

Evidence increases storage and retention cost.

Material integrations require traceability, disputes support, and reconciliation.

### 91.4 Local Idempotency versus Provider Idempotency

Provider idempotency improves external safety.

Local idempotency remains necessary for consistent platform behavior.

### 91.5 One Operation versus Multiple Attempts

Separate Attempts increase model complexity.

They preserve retry history and uncertain provider outcomes.

---

# Part XXII — Confirmed Decisions

## 92. Architecture Decisions

This document confirms:

1. Canonical Operation Definition is versioned and provider-neutral.
2. Integration Operation is the primary execution aggregate.
3. Integration Attempt records each provider submission.
4. Routing Decision is explicit and auditable.
5. Provider Reference is scoped by tenant, connector, and provider.
6. Normalized Result is separate from domain business state.
7. Normalized Errors use stable categories.
8. Callback Receipt is a separate inbound aggregate.
9. File Batch is a separate aggregate.
10. Evidence is append-only and classification-aware.
11. Reconciliation is linked but separately owned.
12. Tenant ID is mandatory.
13. idempotency is tenant and operation scoped.
14. completed operations and attempts are immutable.
15. PostgreSQL is the default persistence technology.
16. critical fields remain relational.
17. provider calls occur outside database transactions.
18. events publish through transactional outbox.
19. the first canonical model implementation is `VerifyVehicle`.
20. the next document is `integration-hub/04-connector-and-provider-architecture.md`.

---

# Part XXIII — Review and Approval

## 93. Review Questions

1. Are aggregate boundaries correct?
2. Is Integration Operation sufficiently provider-neutral?
3. Are Attempt, Callback, File Batch, and Evidence separated correctly?
4. Is lifecycle state complete?
5. Is idempotency modeled safely?
6. Are version references sufficient for historical evidence?
7. Is tenant isolation explicit?
8. Are normalized errors and results stable?
9. Is reconciliation sufficiently separated?
10. Are persistence and transaction boundaries clear?
11. Are APIs and events aligned?
12. Is `VerifyVehicle` modeled correctly?
13. Are fitness functions enforceable?
14. Are risks and trade-offs acceptable?
15. Can connector architecture proceed from this model?

---

## 94. Approval Criteria

This document may move from `Draft` to `Review` when:

- core concepts;
- aggregates;
- value objects;
- lifecycles;
- requests;
- results;
- idempotency;
- callbacks;
- files;
- evidence;
- reconciliation;
- security;
- temporal model;
- persistence;
- transactions;
- APIs;
- events;
- `VerifyVehicle`;
- testing;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Foundation Architect approves;
- Security Architect approves;
- API and Event Architects approve;
- Data Architect approves;
- Workflow Architect approves;
- Quality Architect approves;
- Operations Architect approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 95. References

### 95.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 95.2 Technology References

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

### 95.3 Architecture Reference Areas

- canonical integration models;
- aggregate design;
- anti-corruption layers;
- idempotency;
- callback processing;
- file-batch processing;
- transactional outbox;
- reconciliation;
- multi-tenant persistence;
- effective-dated versioning.
