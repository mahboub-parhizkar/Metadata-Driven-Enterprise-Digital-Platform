# Integration Hub Inbound API, Callback, and File Ingestion Architecture
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-ICF-006  
Owner: Integration Hub Inbound Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the inbound integration architecture for the Integration Hub.

Inbound integration includes external interactions initiated outside the enterprise platform and delivered through:

- partner-facing APIs;
- provider callbacks;
- external events;
- webhook-style notifications;
- secure file transfer;
- scheduled file pickup;
- polling of provider status;
- acknowledgment files;
- regulatory responses;
- settlement reports;
- legacy-system extracts.

The inbound architecture shall ensure that all external input is:

- authenticated;
- source-verified;
- tenant-resolved;
- schema-validated;
- size-limited;
- replay-protected;
- deduplicated;
- classified;
- mapped;
- quarantined when uncertain;
- evidenced;
- observable;
- routed to the correct internal owner;
- prevented from mutating domain business state directly.

This document defines:

- inbound entry points;
- partner API architecture;
- callback gateway;
- external event intake;
- file and batch ingestion;
- secure transfer;
- polling;
- idempotency;
- replay protection;
- quarantine;
- routing to Integration Operations;
- owning-domain handoff;
- security controls;
- persistence;
- workflows;
- APIs;
- events;
- observability;
- operations;
- testing;
- first motor and payment examples.

The architecture prevents common failures such as:

- accepting callbacks without signature verification;
- trusting tenant identifiers in callback payloads;
- using provider references without Connector Instance context;
- allowing duplicate callbacks to duplicate business side effects;
- writing domain tables directly from public endpoints;
- treating successful file receipt as successful business processing;
- executing file records before malware scanning;
- storing raw files without classification;
- allowing partner APIs to bypass domain authorization;
- accepting arbitrary file names or paths;
- polling providers without checkpoints or rate limits;
- losing acknowledgments and provider references;
- accepting oversized or malformed payloads;
- logging sensitive callback and file content;
- allowing ambiguous callbacks to select the wrong tenant;
- sharing one replay cache across incompatible provider contexts;
- manually editing callback or file records to force success;
- processing provider events as trusted domain events;
- treating external timestamps as authoritative without validation;
- retrying permanent inbound validation failures indefinitely.

---

## 2. Relationship to Other Documents

This document follows:

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`

It precedes:

1. `integration-hub/07-outbound-integration-orchestration.md`
2. `integration-hub/08-routing-resilience-and-idempotency.md`
3. `integration-hub/09-security-secrets-and-tenant-isolation.md`
4. `integration-hub/10-integration-api-and-event-catalogue.md`
5. `integration-hub/11-observability-reconciliation-and-operations.md`
6. `integration-hub/12-integration-test-strategy.md`
7. `integration-hub/13-integration-hub-delivery-roadmap.md`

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
- Inbound Gateway Engineers;
- API Engineers;
- Connector Engineers;
- File Processing Engineers;
- Security Architects;
- Identity and Access Engineers;
- Workflow Engineers;
- Data Architects;
- Operations Engineers;
- Quality Engineers;
- Partner Onboarding Teams;
- Provider Integration Teams;
- Domain Architects;
- Architecture Review Boards.

---

## 4. Objectives

The inbound architecture shall:

1. treat all external input as untrusted until verified;
2. resolve tenant and Connector Instance safely;
3. verify partner and provider identity;
4. prevent replay and duplicate processing;
5. separate callback receipt from business completion;
6. separate file receipt from record processing;
7. preserve immutable inbound evidence;
8. support secure quarantine;
9. support partner APIs without exposing provider detail;
10. support external events without treating them as internal domain events;
11. support polling when callbacks are unavailable;
12. support operational inspection and recovery;
13. support independent reconciliation;
14. support horizontal scale;
15. support the first motor, payment, and regulatory inbound scenarios.

---

# Part I — Inbound Channel Model

## 5. Inbound Channel Types

Recommended channel types:

```text
PARTNER_API
PROVIDER_CALLBACK
EXTERNAL_EVENT
FILE_PUSH
FILE_PULL
STATUS_POLLING
ACKNOWLEDGMENT_FILE
REGULATORY_RESPONSE
LEGACY_EXTRACT
```

Each channel type has distinct authentication, idempotency, latency, and evidence requirements.

---

## 6. Inbound Architecture Overview

```mermaid
flowchart LR
    Partner["Partner or Provider"]
    Gateway["Inbound Gateway"]
    Auth["Authentication and Source Verification"]
    Replay["Replay and Duplicate Control"]
    Schema["Schema Validation"]
    Quarantine["Quarantine"]
    Mapping["Inbound Mapping"]
    Exec["Integration Execution"]
    File["File and Batch Processing"]
    Domain["Owning Domain Command or Event Consumer"]
    Evidence["Integration Evidence"]

    Partner --> Gateway
    Gateway --> Auth
    Auth --> Replay
    Replay --> Schema
    Schema -- Invalid --> Quarantine
    Schema -- Valid Callback/Event --> Mapping
    Schema -- Valid File --> File
    Mapping --> Exec
    File --> Exec
    Exec --> Domain
    Auth --> Evidence
    Replay --> Evidence
    Schema --> Evidence
    Mapping --> Evidence
    File --> Evidence
```

---

## 7. Inbound Trust Boundary

Before an inbound message becomes eligible for normalization, the platform shall establish:

- source identity;
- Connector Instance or partner application;
- environment;
- tenant;
- message or event identity;
- receipt time;
- allowed contract version;
- payload-size compliance;
- transport security;
- signature or credential validity;
- replay eligibility.

A payload field alone shall not establish these facts.

---

# Part II — Partner API Architecture

## 8. Partner API Purpose

Partner APIs support external organizations or channels that initiate platform capabilities.

Examples:

- broker or aggregator Proposal submission;
- partner Quote request;
- external FNOL submission;
- payment status query;
- document submission;
- partner Policy inquiry;
- delegated-authority transaction.

Partner APIs are not provider callbacks.

They are business-facing external contracts and therefore require both:

- Integration Hub entry controls;
- owning-domain business authorization.

---

## 9. Partner Application

A Partner Application represents one external client integration.

Canonical fields:

```text
partnerApplicationId
tenantId
partnerPartyId
applicationName
environment
authenticationProfile
allowedApiProducts
allowedOperations
rateLimitPolicy
callbackRegistrationReferences
status
effectiveInterval
```

---

## 10. Partner API Authentication

Supported mechanisms may include:

- signed access token;
- client credentials;
- mutual certificate authentication;
- signed message;
- approved API key for low-risk cases.

Authentication shall establish:

- external application;
- tenant;
- partner Party;
- scopes;
- environment;
- authentication strength.

---

## 11. Partner Authorization

Partner API access requires:

- active Partner Application;
- active tenant;
- allowed API product;
- allowed operation;
- Party relationship where required;
- broker Appointment and Authority where relevant;
- resource-level authorization;
- amount or transaction authority where relevant.

The Integration Hub verifies partner-level access.

The owning domain verifies business authorization and invariants.

---

## 12. Partner Request Envelope

Representative fields:

```text
partnerRequestId
partnerApplicationId
tenantContext
operationName
operationVersion
idempotencyKey
requestedAt
businessContext
data
```

Trusted tenant and partner identity are derived from authentication.

---

## 13. Partner Idempotency

Material partner requests shall require an idempotency key.

Behavior:

- same key and same request returns the existing response or operation reference;
- same key and changed request returns conflict;
- keys are scoped by partner application, tenant, and operation;
- retention follows operation risk and partner contract;
- idempotency evidence is auditable.

---

## 14. Partner Rate Limits

Rate limits may be applied by:

- Partner Application;
- tenant;
- API product;
- operation;
- source network;
- time window.

Responses shall use the platform standard error model and may expose safe retry guidance.

---

## 15. Partner Error Handling

Partner-facing errors shall be:

- safe;
- stable;
- documented in OpenAPI;
- non-sensitive;
- correlated;
- actionable.

Provider-specific errors shall not leak to partners.

---

## 16. Partner API Handoff

A valid partner request may:

1. call an owning-domain API;
2. create a canonical Integration Operation when the partner itself is the external source;
3. publish a minimized internal event after validation;
4. start a Temporal workflow for long-running processing.

The Inbound Gateway shall not write domain tables directly.

---

# Part III — Callback Gateway

## 17. Callback Gateway Purpose

The Callback Gateway receives asynchronous provider notifications for previously submitted Integration Operations.

Examples:

- payment confirmation;
- refund result;
- digital-signature completion;
- repair-assessment completion;
- regulatory acknowledgment;
- document-delivery status;
- external investigation result.

---

## 18. Callback Endpoint Patterns

Supported patterns:

```text
Shared Connector Endpoint
Provider-Specific Endpoint
Connector-Instance Endpoint
Tokenized Registration Endpoint
```

Endpoint design shall minimize exposure of:

- Tenant ID;
- provider account;
- secret identifiers;
- internal Operation ID.

---

## 19. Callback Processing Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Provider as External Provider
    participant Gateway as Callback Gateway
    participant Security as Callback Security
    participant Idem as Replay and Idempotency
    participant Mapping as Callback Mapping
    participant Exec as Integration Execution
    participant Evidence as Evidence Module
    participant Domain as Owning Domain

    Provider->>Gateway: Callback
    Gateway->>Security: Verify source and signature
    Security-->>Gateway: Verified Connector Instance
    Gateway->>Idem: Check provider event and replay token
    Idem-->>Gateway: New callback
    Gateway->>Mapping: Validate and normalize
    Mapping-->>Gateway: Canonical callback
    Gateway->>Exec: Match and apply to operation
    Exec->>Evidence: Store callback evidence
    Exec-->>Domain: Integration result event
    Domain->>Domain: Validate and apply owned command
```

---

## 20. Callback Authentication

Callback authentication may use:

- mutual certificate;
- message signature;
- signed token;
- shared secret signature;
- provider certificate chain;
- source allowlist as a supplementary control.

Source network allowlisting alone is insufficient for material callbacks.

---

## 21. Signature Verification

Signature verification shall define:

- signing algorithm;
- canonical payload representation;
- header or field locations;
- timestamp;
- nonce;
- key version;
- maximum clock skew;
- replay window;
- failure behavior.

---

## 22. Callback Timestamp

The platform preserves:

- provider event time;
- provider sent time;
- gateway received time;
- verification time;
- applied time.

Provider timestamps are validated but do not replace platform receipt time.

---

## 23. Replay Protection

Replay protection may use:

- provider event ID;
- nonce;
- timestamp window;
- signature digest;
- provider reference;
- payload hash;
- Connector Instance.

A callback outside the allowed replay window is rejected or quarantined according to policy.

---

## 24. Callback Duplicate Behavior

Duplicate callback handling:

- exact accepted duplicate → record as duplicate and return provider-compatible acknowledgment;
- same provider event ID with changed payload → quarantine and alert;
- duplicate after Operation completion → preserve receipt and avoid duplicate side effect;
- duplicate across Connector Instances → reject due to context mismatch.

---

## 25. Callback Matching

Matching inputs may include:

- Connector Instance;
- provider event ID;
- provider transaction reference;
- callback correlation token;
- tenant;
- provider account;
- operation type.

The platform shall never match solely by a non-scoped external reference.

---

## 26. Ambiguous Callback

If more than one candidate Operation matches:

- do not apply;
- quarantine;
- preserve evidence;
- alert operations;
- require controlled resolution.

---

## 27. Unmatched Callback

An unmatched callback may result from:

- provider delay after retention boundary;
- earlier legacy submission;
- incorrect environment;
- wrong account;
- missing operation;
- provider error;
- replay.

It shall be quarantined or held for reconciliation.

It shall not create domain state automatically.

---

## 28. Callback Acknowledgment

The Callback Gateway shall return a provider-compatible acknowledgment that does not reveal:

- internal tenant information;
- business state;
- domain validation result;
- sensitive errors.

Acknowledgment means receipt processing status, not domain acceptance.

---

# Part IV — External Event Intake

## 29. External Events Are Untrusted

An external event source may deliver:

- provider event;
- partner event;
- regulatory event;
- legacy-system event;
- external service-network event.

These are integration inputs, not internal domain events.

---

## 30. External Event Envelope

The Hub shall preserve:

```text
externalEventId
sourceSystem
sourceAccount
sourceEventType
sourceEventVersion
sourceOccurredAt
receivedAt
payloadHash
checkpoint
tenantResolution
connectorInstanceId
```

---

## 31. Source Verification

Verification may include:

- authenticated event subscription;
- signed event;
- secure broker identity;
- certificate;
- source topic or subscription binding;
- account and environment match.

---

## 32. External Event Mapping

The event is mapped into:

- canonical callback;
- canonical integration result;
- canonical file-batch trigger;
- canonical partner request.

It does not map directly into a domain event unless the owning domain explicitly validates and republishes a business fact.

---

## 33. Event Checkpointing

The intake adapter shall track:

- source partition or shard;
- source offset or cursor;
- last successful checkpoint;
- duplicate event IDs;
- processing lag;
- reset and replay.

Checkpoint progress shall occur only after durable local processing according to the connector contract.

---

## 34. External Event Ordering

Ordering assumptions shall be explicit.

When the source does not guarantee ordering:

- preserve source timestamps;
- apply idempotency;
- validate Operation transition;
- quarantine invalid sequence;
- support replay.

---

# Part V — File and Batch Ingestion

## 35. File Ingestion Purpose

File ingestion supports external systems that exchange data in batches.

Examples:

- bank settlement;
- accounting acknowledgment;
- regulatory response;
- payment reconciliation;
- broker statement;
- legacy extract;
- claims service report;
- document archive manifest.

---

## 36. File Intake Modes

Supported modes:

```text
PUSH_TO_GATEWAY
SECURE_TRANSFER_UPLOAD
SECURE_TRANSFER_PICKUP
OBJECT_STORAGE_DROP
MANUAL_CONTROLLED_UPLOAD
```

Manual upload is restricted to approved operational use.

---

## 37. File Ingestion Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Source as External Source
    participant Transfer as Secure Transfer Adapter
    participant Intake as File Intake
    participant Scan as Security Scan
    participant Schema as File Schema Validator
    participant Mapping as File Mapping
    participant Batch as Batch Processor
    participant Recon as Reconciliation
    participant Archive as Evidence Archive

    Source->>Transfer: Deliver file
    Transfer->>Intake: Register receipt
    Intake->>Scan: Scan file
    Scan-->>Intake: Safe
    Intake->>Schema: Validate file structure
    Schema-->>Intake: Valid
    Intake->>Mapping: Parse and map records
    Mapping-->>Batch: Canonical records
    Batch->>Batch: Process idempotently
    Batch->>Recon: Compare counts and amounts
    Recon->>Archive: Preserve batch evidence
```

---

## 38. File Registration

Before content processing, register:

- File Batch ID;
- tenant;
- source;
- Connector Instance;
- transfer reference;
- original file name;
- safe internal file name;
- file size;
- file hash;
- received time;
- business date if available;
- classification;
- archive reference;
- status.

---

## 39. File Name Safety

External file names shall be treated as untrusted.

Controls include:

- path stripping;
- allowed character policy;
- length limits;
- extension validation;
- content-type validation;
- internal generated storage name;
- no direct path construction from external values.

---

## 40. Malware and Content Scanning

Before parsing:

- malware scan;
- archive-bomb protection;
- decompression limits;
- nested archive limits;
- file-type verification;
- macro policy where applicable;
- encryption handling.

Failed files enter security quarantine.

---

## 41. File Hash and Duplicate Detection

Duplicate detection uses:

- source;
- Connector Instance;
- file hash;
- business date;
- provider batch reference;
- file type.

Same file delivered again shall not repeat material record side effects.

---

## 42. File Schema Validation

Validation includes:

- format;
- encoding;
- delimiter;
- column count;
- header;
- trailer;
- schema version;
- required fields;
- record limits;
- amount and count totals;
- line length;
- invalid characters.

---

## 43. Batch Processing Policies

Supported policies:

```text
ALL_OR_NOTHING
VALID_RECORDS_ONLY
MANUAL_APPROVAL_REQUIRED
QUARANTINE_ON_THRESHOLD
```

The selected policy is versioned by batch type.

---

## 44. Record-Level Idempotency

Every material record shall have an idempotency identity derived from:

- tenant;
- batch type;
- provider business key;
- business date;
- record hash where needed.

---

## 45. Batch Counts

The system preserves:

```text
declaredRecordCount
parsedRecordCount
acceptedRecordCount
rejectedRecordCount
duplicateRecordCount
processedRecordCount
```

Counts must reconcile before completion.

---

## 46. Batch Amounts

Financial batches preserve:

```text
declaredAmount
calculatedAmount
currency
acceptedAmount
rejectedAmount
duplicateAmount
```

Currency is mandatory.

---

## 47. Partial Processing

For `VALID_RECORDS_ONLY`:

- valid records may proceed;
- invalid records remain quarantined;
- batch becomes `PROCESSED_WITH_ERRORS`;
- counts and amounts remain visible;
- correction file or reprocessing policy is explicit.

---

## 48. File Acknowledgment

The platform may generate an acknowledgment containing:

- provider batch reference;
- File Batch ID or safe external reference;
- accepted count;
- rejected count;
- processing status;
- error-file reference;
- timestamp.

It shall not expose internal domain detail unnecessarily.

---

## 49. File Archive

Archive requirements:

- immutable object reference;
- hash;
- encryption;
- tenant;
- classification;
- retention;
- Legal Hold;
- access audit;
- source and transfer evidence.

---

# Part VI — Polling Architecture

## 50. Polling Purpose

Polling supports providers that:

- do not send callbacks;
- send unreliable callbacks;
- require status query after submission;
- publish delayed results;
- expose batch completion status.

---

## 51. Polling Model

A Polling Schedule defines:

```text
operationName
connectorInstanceId
initialDelay
minimumInterval
maximumInterval
backoff
jitter
maximumAttempts
businessDeadline
terminalStatuses
reconciliationTrigger
```

---

## 52. Polling Workflow

```mermaid
stateDiagram-v2
    [*] --> WAITING
    WAITING --> QUERYING
    QUERYING --> COMPLETED
    QUERYING --> WAITING
    QUERYING --> FAILED_RETRYABLE
    QUERYING --> FAILED_PERMANENT
    WAITING --> EXPIRED
    EXPIRED --> RECONCILIATION_REQUIRED
```

---

## 53. Polling Checkpoint

Polling preserves:

- last query time;
- attempt number;
- provider reference;
- last provider status;
- next query time;
- deadline;
- terminal-status detection.

---

## 54. Polling Rate Safety

Polling shall respect:

- provider rate limit;
- tenant quota;
- connector bulkhead;
- business criticality;
- queue age;
- operation deadline.

---

## 55. Polling Stop Conditions

Stop polling when:

- terminal provider result is received;
- Operation is cancelled;
- business deadline expires;
- Connector Instance is suspended;
- retry limit is reached;
- reconciliation takes ownership.

---

# Part VII — Tenant Resolution

## 56. Trusted Tenant Resolution Sources

Tenant may be resolved from:

- authenticated Partner Application;
- Connector Instance encoded in secure endpoint configuration;
- provider account mapping;
- certificate identity;
- signed callback token;
- secure file-transfer account;
- external event subscription.

---

## 57. Untrusted Tenant Sources

The platform shall not trust tenant solely from:

- callback body;
- query parameter;
- file content;
- arbitrary header;
- provider reference;
- file name.

These may be validated after trusted resolution.

---

## 58. Tenant Resolution Failure

Failure results in:

- rejection or quarantine;
- evidence;
- security alert where appropriate;
- no domain handoff;
- no automatic tenant creation.

---

## 59. Shared Provider Accounts

Shared provider accounts across tenants require explicit architecture approval.

If used, tenant resolution must rely on a secure secondary discriminator and preserve strict separation.

---

# Part VIII — Security Controls

## 60. Public Attack Surface

Inbound endpoints are security-sensitive because they may be internet-facing.

Controls include:

- API gateway;
- denial by default;
- transport encryption;
- request-size limits;
- connection limits;
- authentication;
- signature verification;
- replay protection;
- rate limits;
- schema validation;
- safe errors;
- security logging;
- web application firewall where appropriate.

---

## 61. Payload Limits

Limits shall exist for:

- callback body size;
- partner request body;
- event size;
- file size;
- record count;
- decompressed size;
- nested archive depth;
- field length;
- array length.

---

## 62. Input Sanitization

Sanitization and validation shall address:

- malformed encodings;
- control characters;
- injection content;
- unsafe file paths;
- invalid Unicode;
- duplicate JSON keys;
- numeric overflow;
- date overflow;
- deeply nested payloads.

---

## 63. Callback Secret Rotation

Callback verification may support overlapping current and next keys during controlled rotation.

Evidence records which key version verified the callback.

---

## 64. Certificate Handling

Certificate-based inbound channels require:

- trust-store management;
- certificate expiry monitoring;
- subject or SAN validation;
- revocation handling;
- environment separation;
- rotation runbook.

---

## 65. Restricted Data

Restricted callback or file data shall not appear in:

- general logs;
- metric labels;
- standard errors;
- unrestricted support views;
- test reports;
- event payloads.

---

# Part IX — Quarantine Architecture

## 66. Quarantine Purpose

Quarantine isolates inbound items that are:

- unauthenticated;
- ambiguous;
- malformed;
- suspicious;
- unmapped;
- unmatched;
- replay-conflicted;
- infected;
- schema-incompatible;
- tenant-unresolved.

---

## 67. Quarantine Types

```text
CALLBACK_QUARANTINE
EVENT_QUARANTINE
FILE_QUARANTINE
RECORD_QUARANTINE
SECURITY_QUARANTINE
MAPPING_QUARANTINE
MATCHING_QUARANTINE
```

---

## 68. Quarantine Record

Canonical fields:

```text
quarantineId
tenantId
sourceType
sourceReference
connectorInstanceId
reasonCode
classification
receivedAt
payloadHash
evidenceReference
status
assignedTo
resolution
resolvedAt
```

Tenant may be absent only while unresolved; access is then restricted to platform security operations.

---

## 69. Quarantine Status

```text
OPEN
UNDER_REVIEW
REPROCESS_APPROVED
REJECTED
RESOLVED
EXPIRED
```

---

## 70. Quarantine Resolution

Allowed resolutions:

- reject permanently;
- associate with correct Operation;
- apply corrected Mapping Version;
- reprocess after credential correction;
- classify as duplicate;
- route to reconciliation;
- escalate security incident.

Resolution is audited.

Raw payloads are not edited manually.

---

# Part X — Handoff to Integration Execution and Domains

## 71. Callback Handoff

After verification and mapping, the Callback Gateway submits a canonical callback to Integration Execution.

Execution validates:

- eligible Operation state;
- Connector Instance;
- provider reference;
- callback type;
- transition;
- idempotency.

---

## 72. File Record Handoff

A file record may create or update:

- Integration Operation;
- Reconciliation Item;
- provider acknowledgment;
- canonical external fact pending domain validation.

It shall not directly create or modify domain aggregates.

---

## 73. Domain Handoff Event

After Integration Operation completion, publish a minimized integration event.

The owning domain consumes or is called through an application service and then decides whether to apply a business command.

---

## 74. Domain Rejection

The domain may reject a normalized result because:

- business object no longer eligible;
- amount mismatch;
- stale version;
- unauthorized state;
- Policy changed;
- Claim closed;
- Payment already confirmed;
- result violates domain invariant.

The integration evidence remains preserved.

---

# Part XI — Persistence

## 75. Suggested PostgreSQL Tables

```text
integration_inbound.partner_application
integration_inbound.partner_api_request
integration_inbound.callback_receipt
integration_inbound.callback_replay_record
integration_inbound.external_event_receipt
integration_inbound.external_event_checkpoint
integration_inbound.inbound_quarantine
integration_file.file_batch
integration_file.file_batch_item
integration_file.file_transfer_receipt
integration_file.file_acknowledgment
integration_file.file_quarantine
integration_inbound.inbound_transition
integration_inbound.inbound_outbox
```

---

## 76. Callback Receipt Columns

Recommended columns:

```text
callback_receipt_id
tenant_id
connector_instance_id
provider_event_id
provider_reference
callback_type
received_at
provider_occurred_at
signature_status
signature_key_version
replay_status
schema_validation_status
payload_hash
mapping_version
operation_id
processing_status
quarantine_reason
evidence_reference
created_at
updated_at
```

---

## 77. File Batch Columns

Recommended columns:

```text
file_batch_id
tenant_id
connector_instance_id
batch_type
source_reference
business_date
original_file_name
storage_reference
file_hash
file_size
classification
schema_version
declared_record_count
parsed_record_count
accepted_record_count
rejected_record_count
duplicate_record_count
declared_amount
calculated_amount
currency
status
evidence_reference
aggregate_version
created_at
updated_at
```

---

## 78. Constraints

- provider event identity is unique within Connector Instance and callback type;
- callback payload hash is immutable;
- callback tenant cannot change after trusted resolution;
- file hash is immutable;
- File Batch counts cannot be negative;
- financial Batch amount requires currency;
- quarantined records cannot be marked completed without resolution;
- external-event checkpoint advances only after durable processing;
- production file source must match production Connector Instance;
- partner idempotency uniqueness is Partner Application, tenant, operation, and key scoped.

---

## 79. Indexes

Important indexes:

- callback provider event ID;
- callback provider reference;
- callback status and age;
- callback Operation ID;
- file hash and source;
- batch status and business date;
- quarantine status and age;
- external event source and checkpoint;
- Partner Application and idempotency key;
- outbox status and age.

---

# Part XII — Transaction Boundaries

## 80. Callback Receipt Transaction

Initial transaction may include:

- Callback Receipt;
- replay reservation;
- evidence reference;
- Transition;
- Outbox event.

Verification may occur before or during this boundary according to security implementation, but unverified payloads must not be applied to Operations.

---

## 81. Callback Apply Transaction

One local transaction may include:

- Callback Receipt status;
- Integration Operation transition through owned service;
- evidence reference;
- Outbox event.

No domain table is changed.

---

## 82. File Registration Transaction

One local transaction may include:

- File Batch;
- transfer receipt;
- duplicate reservation;
- evidence reference;
- Outbox event.

---

## 83. Batch Item Transaction

Large batches should process records in bounded transactions.

A failed record shall not roll back all successfully processed records unless the batch policy is `ALL_OR_NOTHING`.

---

# Part XIII — Temporal Workflows

## 84. Callback Waiting Workflow

Temporal may coordinate:

- waiting for callback;
- callback deadline;
- fallback polling;
- Operation expiry;
- reconciliation trigger.

The Integration Operation remains authoritative.

---

## 85. File Processing Workflow

Temporal may coordinate:

- scan;
- schema validation;
- parsing;
- chunk processing;
- reconciliation;
- acknowledgment;
- archive.

File Batch remains authoritative.

---

## 86. Polling Workflow

Temporal may coordinate durable timers and query attempts.

It shall call connector and execution services through Activities.

---

## 87. Workflow Replay

Inbound workflows require:

- deterministic identifiers;
- replay tests;
- versioned Activities;
- idempotent Activity behavior;
- no direct repository mutation from workflow code.

---

# Part XIV — APIs

## 88. Partner API Management

Representative endpoints:

```text
POST /api/integration-hub/v1/partner-applications
GET  /api/integration-hub/v1/partner-applications/{partnerApplicationId}
POST /api/integration-hub/v1/partner-applications/{partnerApplicationId}/commands/activate
POST /api/integration-hub/v1/partner-applications/{partnerApplicationId}/commands/suspend
```

Business partner APIs may live under product-specific paths and remain documented through OpenAPI.

---

## 89. Callback Management APIs

Provider callback endpoints are not general management endpoints.

Operational APIs may include:

```text
GET  /api/integration-hub/v1/callback-receipts/{callbackReceiptId}
GET  /api/integration-hub/v1/callback-receipts
POST /api/integration-hub/v1/callback-receipts/{callbackReceiptId}/commands/reprocess
POST /api/integration-hub/v1/callback-receipts/{callbackReceiptId}/commands/quarantine
```

---

## 90. File Batch APIs

```text
POST /api/integration-hub/v1/file-batches
GET  /api/integration-hub/v1/file-batches/{fileBatchId}
GET  /api/integration-hub/v1/file-batches/{fileBatchId}/items
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/validate
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/process
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/reconcile
POST /api/integration-hub/v1/file-batches/{fileBatchId}/commands/archive
```

---

## 91. Quarantine APIs

```text
GET  /api/integration-hub/v1/quarantine
GET  /api/integration-hub/v1/quarantine/{quarantineId}
POST /api/integration-hub/v1/quarantine/{quarantineId}/commands/approve-reprocessing
POST /api/integration-hub/v1/quarantine/{quarantineId}/commands/reject
POST /api/integration-hub/v1/quarantine/{quarantineId}/commands/resolve
```

---

## 92. API Requirements

All management APIs require:

- authentication;
- authorization;
- tenant or platform scope;
- support-session controls where relevant;
- standard errors;
- OpenAPI;
- audit;
- optimistic concurrency;
- idempotency for commands;
- safe payload previews;
- no raw secret values.

---

# Part XV — Events

## 93. Partner API Events

```text
PartnerApplicationCreated
PartnerApplicationActivated
PartnerApplicationSuspended
PartnerRequestAccepted
PartnerRequestRejected
```

---

## 94. Callback Events

```text
IntegrationCallbackReceived
IntegrationCallbackVerified
IntegrationCallbackRejected
IntegrationCallbackDuplicateDetected
IntegrationCallbackQuarantined
IntegrationCallbackApplied
```

---

## 95. External Event Events

```text
ExternalEventReceived
ExternalEventRejected
ExternalEventDuplicateDetected
ExternalEventMapped
ExternalEventCheckpointAdvanced
```

---

## 96. File Events

```text
IntegrationFileBatchReceived
IntegrationFileBatchSecurityRejected
IntegrationFileBatchValidated
IntegrationFileBatchProcessingStarted
IntegrationFileBatchCompleted
IntegrationFileBatchCompletedWithErrors
IntegrationFileBatchReconciliationRequired
IntegrationFileBatchArchived
```

---

## 97. Quarantine Events

```text
InboundItemQuarantined
InboundQuarantineReviewStarted
InboundQuarantineReprocessingApproved
InboundQuarantineRejected
InboundQuarantineResolved
```

---

## 98. Event Restrictions

Events shall not contain:

- raw callback payload;
- full file content;
- credentials;
- certificates;
- payment details;
- government identifiers;
- unrestricted personal or medical data;
- internal download paths.

---

# Part XVI — Observability

## 99. Inbound Metrics

Recommended metrics:

```text
integration_inbound_requests_total
integration_inbound_authentication_failures_total
integration_inbound_signature_failures_total
integration_inbound_replay_rejections_total
integration_inbound_schema_failures_total
integration_inbound_quarantined_total
integration_inbound_processing_duration_seconds
integration_inbound_unmatched_callbacks_total
integration_inbound_duplicate_callbacks_total
```

---

## 100. File Metrics

```text
integration_files_received_total
integration_files_security_rejected_total
integration_file_records_total
integration_file_records_rejected_total
integration_file_records_duplicate_total
integration_file_processing_duration_seconds
integration_file_batches_reconciliation_required_total
integration_file_queue_age_seconds
```

---

## 101. Polling Metrics

```text
integration_polling_queries_total
integration_polling_failures_total
integration_polling_duration_seconds
integration_polling_expired_total
integration_polling_reconciliation_required_total
```

---

## 102. Logs

Logs may include:

- receipt ID;
- Connector Instance;
- source type;
- provider event reference;
- File Batch ID;
- status;
- duration;
- reason code;
- correlation;
- tenant-safe reference.

Logs shall not include raw restricted payloads.

---

## 103. Tracing

Trace spans should connect:

- external receipt;
- authentication;
- replay check;
- schema validation;
- mapping;
- Operation matching;
- evidence;
- domain handoff;
- reconciliation.

---

## 104. Alerts

Alert on:

- callback signature failure spike;
- replay attempt spike;
- unmatched callback;
- callback queue age;
- file malware detection;
- file schema failure spike;
- financial batch mismatch;
- event checkpoint stalled;
- tenant resolution failure;
- quarantine growth;
- callback from wrong environment;
- polling deadline expiry.

---

# Part XVII — Operations

## 105. Operational Views

Operations shall be able to view:

- callbacks by status;
- unmatched callbacks;
- duplicate callbacks;
- quarantined items;
- File Batch progress;
- file errors;
- external-event lag;
- polling status;
- source health;
- acknowledgment status;
- reconciliation state.

---

## 106. Allowed Operational Actions

Authorized operators may:

- reprocess eligible callback;
- associate unmatched callback through controlled resolution;
- quarantine or reject callback;
- retry failed file record;
- approve batch continuation;
- trigger polling;
- trigger reconciliation;
- suspend inbound source;
- download masked error report.

---

## 107. Prohibited Operational Actions

Operators shall not:

- edit raw callback payload;
- change callback signature result;
- alter tenant arbitrarily;
- mark domain business state complete;
- modify financial amount;
- bypass idempotency;
- bypass audit;
- upload production files into another tenant;
- expose unrestricted file content.

---

## 108. Required Runbooks

- callback signature failure;
- unmatched callback;
- duplicate callback with changed payload;
- callback backlog;
- wrong-environment callback;
- secure-transfer outage;
- malware-detected file;
- schema-invalid file;
- partial batch failure;
- financial batch mismatch;
- event checkpoint stall;
- polling expiry;
- quarantine review;
- provider-account mismatch.

---

# Part XVIII — Testing

## 109. Partner API Tests

Test:

- valid authentication;
- invalid credential;
- wrong tenant;
- inactive Partner Application;
- missing scope;
- broker authority failure;
- idempotent repeat;
- idempotency conflict;
- rate limit;
- malformed payload;
- oversized payload;
- safe error.

---

## 110. Callback Security Tests

Test:

- valid signature;
- invalid signature;
- expired timestamp;
- future timestamp;
- wrong key version;
- revoked key;
- replay;
- duplicate exact callback;
- duplicate changed callback;
- wrong environment;
- wrong provider account;
- ambiguous reference;
- unknown Operation.

---

## 111. File Tests

Test:

- valid file;
- duplicate file;
- malware;
- archive bomb;
- wrong encoding;
- invalid header;
- invalid trailer;
- count mismatch;
- amount mismatch;
- currency missing;
- partial invalid records;
- retry;
- acknowledgment;
- archive;
- Legal Hold.

---

## 112. External Event Tests

Test:

- duplicate event;
- out-of-order event;
- invalid source;
- checkpoint restart;
- replay;
- unknown version;
- schema incompatibility;
- tenant mismatch;
- lag monitoring.

---

## 113. Polling Tests

Test:

- immediate completion;
- delayed completion;
- repeated pending;
- rate limit;
- timeout;
- deadline expiry;
- cancellation;
- Connector suspension;
- reconciliation fallback.

---

## 114. Security Tests

Attempt:

- path traversal;
- content-type spoofing;
- duplicate JSON keys;
- decompression bomb;
- injection;
- tenant spoofing;
- callback endpoint enumeration;
- replay-cache exhaustion;
- oversized arrays;
- unauthorized quarantine access;
- restricted-data logging.

---

## 115. Performance Tests

Measure:

- callback burst;
- partner API concurrency;
- external-event throughput;
- large file ingestion;
- record-processing throughput;
- quarantine load;
- polling volume;
- evidence persistence;
- queue age under provider burst.

---

## 116. Architecture Fitness Functions

Automated checks shall verify:

1. callbacks cannot call domain repositories.
2. partner APIs do not bypass owning-domain authorization.
3. every callback uses source verification.
4. material callbacks use replay protection.
5. tenant resolution uses trusted context.
6. callback duplicates are idempotent.
7. unmatched callbacks enter quarantine.
8. external events are not published as domain events directly.
9. files are scanned before parsing.
10. file names do not control storage paths.
11. File Batch preserves hash and counts.
12. financial files preserve amount and currency.
13. file records are idempotent.
14. polling has bounded attempts and deadline.
15. quarantined payloads are access-controlled.
16. sensitive payloads are absent from logs and events.
17. state and outbox commit atomically.
18. callback and file evidence is immutable.
19. operations actions use controlled commands.
20. OpenAPI exists for partner and management APIs.

---

# Part XIX — First Inbound Scenarios

## 117. Motor Registry Acknowledgment

Scenario:

```text
Policy Context submits RegisterMotorPolicy
→ provider accepts asynchronously
→ callback reports registration accepted
→ Callback Gateway verifies and normalizes
→ Integration Operation completes
→ Policy Context records registration acknowledgment
```

Policy state remains owned by Policy Administration.

---

## 118. Payment Confirmation Callback

Scenario:

```text
Payment Context requests provider payment
→ provider callback reports success
→ Callback Gateway verifies signature and duplicate
→ Integration Hub normalizes Payment provider result
→ Payment Context validates amount, currency, and Payment Attempt
→ Payment Context confirms Payment
```

A duplicate callback shall not duplicate Payment confirmation or Allocation.

---

## 119. Digital Signature Callback

Scenario:

```text
Document capability requests signature
→ provider callback reports signed
→ callback is verified and matched
→ signed artifact reference is retrieved or linked
→ Document capability validates signers and evidence
→ document status is updated by Document capability
```

---

## 120. Bank Settlement File

Scenario:

```text
Bank provides settlement file
→ secure file pickup
→ file scan and validation
→ record mapping
→ provider transactions matched to Payments
→ reconciliation exceptions created
→ Payment Context applies owned corrections where approved
```

---

## 121. First Inbound Acceptance Criteria

- callback gateway validates source and signature;
- replay and duplicate controls work;
- unmatched callbacks quarantine;
- trusted tenant resolution works;
- callback cannot write domain state;
- File Batch registration and scan work;
- duplicate file is detected;
- financial count, amount, and currency reconcile;
- external-event checkpoint resumes safely;
- polling respects deadline and rate limit;
- evidence, metrics, traces, and audit exist;
- all architecture fitness functions pass.

---

# Part XX — Migration and Coexistence

## 122. Existing Inbound Inventory

Inventory:

- endpoint or file source;
- provider;
- authentication;
- tenant mapping;
- message type;
- callback event IDs;
- file format;
- volume;
- frequency;
- retention;
- current business consumer;
- failure handling;
- duplicate handling;
- known security gaps.

---

## 123. Migration Pattern

1. define trusted source;
2. define Connector Instance;
3. define callback or file contract;
4. implement verification;
5. implement mapping;
6. create duplicate and replay controls;
7. run shadow receipt;
8. compare old and new processing;
9. activate one tenant or provider account;
10. monitor;
11. retire old endpoint or file path.

---

## 124. Dual Callback Risk

Providers may send callbacks to old and new endpoints during migration.

Controls:

- shared provider event identity;
- duplicate detection;
- one authoritative processing path;
- explicit routing window;
- reconciliation;
- retirement confirmation.

---

## 125. Historical Unmatched Items

Legacy callbacks or files without target Operations shall be:

- matched to legacy references;
- routed to migration reconciliation;
- preserved as evidence;
- prevented from creating new domain state automatically.

---

# Part XXI — Risks and Trade-Offs

## 126. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-ICF-001 | callback source not verified | fraudulent state change | signatures and source identity |
| INTHUB-ICF-002 | tenant trusted from payload | cross-tenant breach | trusted resolution |
| INTHUB-ICF-003 | duplicate callback repeats side effect | financial or legal error | idempotency |
| INTHUB-ICF-004 | ambiguous callback matched automatically | wrong operation update | quarantine |
| INTHUB-ICF-005 | file processed before scan | security incident | scan gate |
| INTHUB-ICF-006 | file count accepted without reconciliation | missing records | count and amount controls |
| INTHUB-ICF-007 | partner API bypasses domain authorization | unauthorized action | owned-domain validation |
| INTHUB-ICF-008 | polling overloads provider | service degradation | rate-aware schedule |
| INTHUB-ICF-009 | external event treated as domain event | ownership corruption | normalization boundary |
| INTHUB-ICF-010 | quarantine becomes permanent backlog | operational risk | ownership and SLA |
| INTHUB-ICF-011 | sensitive payload appears in logs | privacy breach | masking and restrictions |
| INTHUB-ICF-012 | inbound scope overbuilt before real callback | delivery delay | phased callback and file slices |

---

## 127. Trade-Offs

### 127.1 Shared Callback Gateway versus Dedicated Endpoints

A shared gateway improves consistency.

Dedicated endpoints may simplify provider configuration and security isolation.

### 127.2 Strict File Rejection versus Partial Processing

Strict rejection protects consistency.

Partial processing improves throughput but requires stronger reconciliation and error management.

### 127.3 Active Polling versus Delayed Completion

Polling improves visibility where callbacks are absent.

It consumes provider quota and platform resources.

### 127.4 Payload Retention versus Privacy

Full payloads improve dispute analysis.

Hashes, metadata, and restricted evidence references reduce exposure.

### 127.5 Generic Partner Gateway versus Domain APIs

A generic gateway improves common controls.

Business-facing APIs should remain domain-meaningful rather than generic operation submissions where partners interact with domain capabilities.

---

# Part XXII — Confirmed Decisions

## 128. Architecture Decisions

This document confirms:

1. all inbound input is untrusted until verified.
2. partner APIs and provider callbacks are separate patterns.
3. partner authentication does not replace domain business authorization.
4. callback source verification and replay protection are mandatory for material operations.
5. trusted tenant resolution never relies solely on payload values.
6. Callback Receipt is separate from Integration Operation and domain state.
7. duplicate callbacks do not duplicate side effects.
8. ambiguous and unmatched callbacks enter quarantine.
9. external events are normalized before domain handling.
10. files are registered, scanned, validated, mapped, reconciled, and archived.
11. file receipt does not equal business success.
12. financial files preserve count, amount, and currency.
13. polling uses durable schedules, checkpoints, limits, and deadlines.
14. quarantine is governed and auditable.
15. Inbound Gateway cannot write domain business tables.
16. PostgreSQL owns inbound and file lifecycle metadata.
17. Temporal may coordinate callback waiting, polling, and file processing.
18. events publish through transactional outbox.
19. the first inbound scenarios include motor registration, Payment callback, digital signature, and bank settlement.
20. the next document is `integration-hub/07-outbound-integration-orchestration.md`.

---

# Part XXIII — Review and Approval

## 129. Review Questions

1. Are partner APIs and callbacks separated correctly?
2. Are source verification and tenant resolution sufficient?
3. Are replay and duplicate controls complete?
4. Is callback matching safe?
5. Is quarantine architecture practical?
6. Are external events treated correctly?
7. Is file intake sufficiently secure?
8. Are record and batch reconciliation complete?
9. Is polling bounded and observable?
10. Are domain handoff rules clear?
11. Are persistence and transactions correct?
12. Are APIs and events sufficient?
13. Are operational controls safe?
14. Are first inbound scenarios representative?
15. Can outbound orchestration proceed from this architecture?

---

## 130. Approval Criteria

This document may move from `Draft` to `Review` when:

- inbound channels;
- partner APIs;
- callback gateway;
- authentication;
- replay;
- matching;
- external events;
- files;
- polling;
- tenant resolution;
- security;
- quarantine;
- domain handoff;
- persistence;
- workflows;
- APIs;
- events;
- observability;
- operations;
- testing;
- first scenarios;
- migration;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Inbound Gateway Lead approves;
- Connector Platform Lead approves;
- Security Architect approves;
- API and Event Architects approve;
- Workflow Architect approves;
- Data Architect approves;
- Operations Architect approves;
- Quality Architect approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 131. References

### 131.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 131.2 Technology References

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

### 131.3 Architecture Reference Areas

- callback gateways;
- webhook security;
- partner API architecture;
- secure file ingestion;
- replay protection;
- idempotent consumers;
- quarantine patterns;
- polling workflows;
- external event normalization;
- financial reconciliation.
