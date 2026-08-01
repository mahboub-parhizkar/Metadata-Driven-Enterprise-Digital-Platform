# Integration Hub Outbound Integration Orchestration
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-OIO-007  
Owner: Integration Hub Outbound Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the outbound integration orchestration architecture for the Integration Hub.

Outbound integration begins when an internal domain or platform capability requests an external action through a canonical integration operation.

Examples include:

- verifying a vehicle;
- validating an address;
- authorizing a Payment;
- executing a Refund;
- sending an email or SMS;
- creating a digital-signature request;
- assigning a repair assessment;
- registering a motor Policy;
- submitting a regulatory report;
- exporting accounting facts;
- requesting an external investigation;
- uploading a file to a provider;
- polling a delayed provider operation;
- reconciling an uncertain provider outcome.

The Integration Hub must support multiple execution models because external systems vary in latency, reliability, callback behavior, file support, and completion semantics.

The architecture shall support:

- synchronous request and response;
- asynchronous submission with callback;
- asynchronous submission with polling;
- event-triggered submission;
- scheduled execution;
- file and batch export;
- durable queueing;
- retry;
- timeout;
- cancellation;
- compensation where connector-level compensation exists;
- business deadlines;
- connector suspension;
- provider failover where approved;
- evidence;
- observability;
- reconciliation.

This document establishes the boundary between:

- domain business orchestration;
- Integration Hub execution orchestration;
- connector-level transport;
- provider-specific behavior;
- Temporal workflow coordination;
- business-state ownership.

The Integration Hub may coordinate how an external operation is executed.

It shall not decide whether a business action is allowed.

It shall not own the resulting business state.

This document prevents common failures such as:

- making provider calls directly from domain services;
- holding database transactions open during network calls;
- using synchronous request threads for long-running provider work;
- retrying non-idempotent operations blindly;
- mixing business workflow state with connector execution state;
- compensating domain state inside the Integration Hub;
- starting duplicate provider work after client timeout;
- failing to preserve the original Connector and Mapping Versions;
- losing operations during application restart;
- queueing work without business deadlines;
- using one generic retry policy for every provider;
- allowing provider failover to duplicate financial side effects;
- accepting provider acknowledgment as business completion;
- cancelling local state while provider work continues unnoticed;
- using batch export without counts, amounts, hashes, or acknowledgment;
- allowing operations staff to bypass lifecycle constraints;
- publishing domain events from integration orchestration;
- scaling workers without idempotency and ordering controls;
- applying new Connector Versions silently to historical retries.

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

It precedes:

1. `integration-hub/08-routing-resilience-and-idempotency.md`
2. `integration-hub/09-security-secrets-and-tenant-isolation.md`
3. `integration-hub/10-integration-api-and-event-catalogue.md`
4. `integration-hub/11-observability-reconciliation-and-operations.md`
5. `integration-hub/12-integration-test-strategy.md`
6. `integration-hub/13-integration-hub-delivery-roadmap.md`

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
- Backend Engineers;
- Integration Engineers;
- Workflow Engineers;
- Connector Engineers;
- Domain Architects;
- API and Event Architects;
- Security Architects;
- Operations Engineers;
- Quality Engineers;
- Delivery Managers;
- Architecture Review Boards.

---

## 4. Objectives

The outbound architecture shall:

1. provide one governed execution model for external operations;
2. separate business authorization from external execution;
3. select execution style deliberately;
4. preserve operation and attempt history;
5. support durable asynchronous work;
6. avoid long-held database transactions;
7. support callbacks and polling;
8. enforce deadlines and cancellation behavior;
9. support safe retry and approved failover;
10. support connector-level compensation without owning domain rollback;
11. preserve version and evidence references;
12. publish integration events through outbox;
13. support horizontal worker scaling;
14. support operational inspection and intervention;
15. prove the architecture through motor, Payment, signature, and regulatory flows.

---

# Part I — Orchestration Boundary

## 5. Domain Responsibility

The owning domain decides:

- whether an external call is needed;
- whether the caller is authorized;
- whether the business object is eligible;
- which canonical operation is required;
- what business purpose applies;
- what data may be transmitted;
- what happens after the normalized result;
- whether manual review is required;
- whether a failed operation blocks or degrades the business flow.

---

## 6. Integration Hub Responsibility

The Integration Hub decides or executes:

- Canonical Operation validation;
- idempotency reservation;
- Mapping Version resolution;
- Connector Instance routing;
- Connector Version selection;
- provider request construction;
- transport execution;
- timeout;
- retry;
- queueing;
- callback waiting;
- polling;
- connector-level cancellation;
- evidence;
- normalized result;
- integration events;
- reconciliation requirement.

---

## 7. Workflow Responsibility

Temporal may coordinate:

- durable timers;
- waiting for callbacks;
- polling;
- retry timing;
- queue delay;
- operation deadlines;
- connector-level compensation;
- batch-export progress;
- reconciliation initiation.

Temporal does not own:

- domain business state;
- Integration Operation as system of record;
- Connector Instance state;
- Payment, Policy, Claim, or Document state.

---

## 8. Connector Responsibility

The connector:

- applies provider authentication;
- invokes the provider;
- parses the transport response;
- extracts provider references;
- classifies provider transport errors;
- exposes callback and health capabilities.

The connector does not:

- choose the provider;
- choose the tenant;
- authorize business action;
- mutate domain state;
- schedule business retry independently.

---

# Part II — Execution Modes

## 9. Supported Execution Modes

```text
SYNCHRONOUS
ASYNCHRONOUS_CALLBACK
ASYNCHRONOUS_POLLING
EVENT_TRIGGERED
SCHEDULED
FILE_OUTBOUND
BATCH_EXPORT
```

Each Canonical Operation Version declares supported modes.

---

## 10. Synchronous Execution

Use synchronous execution when:

- the provider response is normally fast;
- the user or domain request requires immediate feedback;
- failure can be returned safely;
- the external operation is idempotent or read-only;
- provider timeout is shorter than the internal request budget.

Examples:

- VerifyVehicle;
- ValidateAddress;
- VerifyOrganization;
- retrieve non-material reference data.

---

## 11. Asynchronous Callback Execution

Use callback completion when:

- provider accepts work and completes later;
- provider supports authenticated callback;
- completion may take minutes or hours;
- the caller should not hold an open request;
- provider reference can match callback safely.

Examples:

- digital signature;
- Payment confirmation;
- repair assessment;
- regulatory submission;
- external investigation.

---

## 12. Asynchronous Polling Execution

Use polling when:

- callback is unavailable;
- callback reliability is insufficient;
- provider exposes a status-query operation;
- status-query cost and rate limits are acceptable.

Examples:

- delayed report generation;
- provider batch completion;
- regulatory acknowledgment query;
- legacy processing status.

---

## 13. Event-Triggered Execution

Use event-triggered execution when an internal domain event indicates external work is required.

Examples:

- PolicyIssued triggers registration;
- InvoiceIssued triggers accounting export;
- ClaimServiceAssignmentApproved triggers provider assignment;
- CommissionSettlementApproved triggers Payment request.

An event consumer must still:

- validate current eligibility;
- apply idempotency;
- create an Integration Operation;
- preserve correlation and causation.

---

## 14. Scheduled Execution

Use scheduled execution for:

- daily accounting export;
- settlement report retrieval;
- periodic provider synchronization;
- renewal file export;
- regulatory submission windows;
- scheduled reconciliation.

Schedules must remain explicit, tenant-aware, and observable.

---

## 15. File and Batch Export

Use file or batch export when:

- provider requires bulk transmission;
- regulatory body requires a file;
- accounting platform uses a batch;
- transaction volume makes one-at-a-time calls inefficient;
- provider contract defines acknowledgment and reconciliation.

---

# Part III — Orchestration Entry

## 16. Operation Submission

A domain submits:

```text
operationName
operationVersion
tenantId
businessContext
canonicalRequest
executionMode
idempotencyKey
requestedAt
effectiveAt
businessDeadline
classification
correlationId
causationId
```

Trusted tenant and actor context come from Foundation security.

---

## 17. Submission Validation

Before orchestration begins, validate:

- active Canonical Operation Version;
- supported execution mode;
- tenant;
- actor;
- business purpose;
- request schema;
- classification;
- idempotency key;
- size limits;
- requested and effective time;
- deadline;
- operation policy;
- provider eligibility prerequisites.

---

## 18. Operation Creation Transaction

A local transaction creates:

- Integration Operation;
- Idempotency Record;
- initial Transition;
- Outbox event.

Only after commit may provider execution begin.

---

## 19. Accepted Submission Response

For asynchronous operations, the Hub returns:

```text
operationId
status
submittedAt
statusUrl
correlationId
```

The response does not imply provider success.

---

# Part IV — Synchronous Orchestration

## 20. Synchronous Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Domain Service
    participant Hub as Integration Execution
    participant Route as Routing
    participant Map as Mapping
    participant Conn as Connector
    participant Provider as Provider
    participant Evidence as Evidence

    Domain->>Hub: Submit canonical operation
    Hub->>Hub: Validate and reserve idempotency
    Hub->>Route: Resolve Connector Instance
    Route-->>Hub: Routing decision
    Hub->>Map: Create provider request
    Map-->>Hub: Provider request
    Hub->>Conn: Execute within timeout budget
    Conn->>Provider: External request
    Provider-->>Conn: External response
    Conn-->>Hub: Connector result
    Hub->>Map: Normalize response
    Map-->>Hub: Canonical result
    Hub->>Evidence: Persist evidence
    Hub-->>Domain: Canonical result
```

---

## 21. Request Budget

The synchronous request budget shall account for:

```text
gateway processing
validation
routing
mapping
connector execution
provider latency
normalization
evidence persistence
response serialization
```

Provider timeout must be less than the total request budget.

---

## 22. Client Timeout after Provider Success

If the provider succeeds but the client times out:

- the Operation and Attempt remain persisted;
- provider reference is preserved;
- a repeated request with the same idempotency key returns the existing result;
- the provider is not called again unless policy explicitly permits;
- reconciliation may be required if provider outcome is uncertain.

---

## 23. Synchronous Fallback

Synchronous fallback to another provider is allowed only when:

- the operation is safe to repeat;
- provider outcome is known to be unsuccessful;
- routing policy allows fallback;
- idempotency is preserved;
- equivalent canonical semantics are certified.

Financial operations require especially strict controls.

---

# Part V — Asynchronous Callback Orchestration

## 24. Submission Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Domain Service
    participant Hub as Integration Execution
    participant Workflow as Temporal Workflow
    participant Conn as Connector
    participant Provider as Provider
    participant Callback as Callback Gateway

    Domain->>Hub: Submit asynchronous operation
    Hub->>Workflow: Start operation workflow
    Workflow->>Conn: Submit provider request
    Conn->>Provider: External submission
    Provider-->>Conn: Accepted with reference
    Conn-->>Workflow: Provider reference
    Workflow->>Hub: Mark awaiting callback
    Provider->>Callback: Verified callback
    Callback->>Hub: Apply canonical callback
    Hub->>Workflow: Signal completion
    Workflow->>Hub: Finalize orchestration
    Hub-->>Domain: Publish integration result event
```

---

## 25. Callback Wait State

The Operation enters `AWAITING_CALLBACK` only when:

- provider submission is accepted;
- provider reference exists where required;
- callback capability is configured;
- callback deadline exists;
- evidence is persisted.

---

## 26. Callback Deadline

When the callback deadline expires, policy may:

- start polling;
- mark `RECONCILIATION_REQUIRED`;
- fail retryably;
- fail permanently;
- alert operations;
- continue waiting under manual extension.

The choice is operation-specific.

---

## 27. Late Callback

A callback received after deadline shall be:

- verified;
- deduplicated;
- matched;
- evaluated against current Operation state;
- applied if policy permits;
- otherwise quarantined or linked to reconciliation.

It shall not silently reverse a terminal state.

---

## 28. Callback and Workflow Coordination

The Callback Gateway updates the Integration Operation through its application service.

The Temporal workflow receives a signal or queries the Operation.

The workflow does not become the only record of completion.

---

# Part VI — Polling Orchestration

## 29. Polling Flow

```mermaid
sequenceDiagram
    autonumber
    participant Workflow as Temporal Workflow
    participant Hub as Integration Execution
    participant Conn as Connector
    participant Provider as Provider

    Workflow->>Workflow: Wait polling interval
    Workflow->>Conn: Query provider status
    Conn->>Provider: Status request
    Provider-->>Conn: Provider status
    Conn-->>Workflow: Connector result
    Workflow->>Hub: Record attempt and normalized status
    alt Terminal
        Workflow->>Hub: Complete operation
    else Pending
        Workflow->>Workflow: Schedule next interval
    else Unknown
        Workflow->>Hub: Require reconciliation
    end
```

---

## 30. Polling Policy

A Polling Policy defines:

```text
initialDelay
minimumInterval
maximumInterval
backoff
jitter
maximumAttempts
businessDeadline
terminalStatuses
unknownStatusBehavior
reconciliationTrigger
```

---

## 31. Polling Attempt Identity

Every provider query creates an Integration Attempt or a linked polling-attempt record according to the canonical model.

Attempts remain immutable.

---

## 32. Provider Rate Awareness

Polling must respect:

- rate-limit headers;
- provider quotas;
- tenant quotas;
- operation priority;
- connector health;
- circuit state;
- queue age;
- business deadline.

---

# Part VII — Event-Triggered Orchestration

## 33. Event Consumer Flow

```mermaid
flowchart LR
    DomainEvent["Domain Event"]
    Consumer["Integration Trigger Consumer"]
    Validate["Current-State Validation"]
    Idem["Idempotency"]
    Operation["Create Integration Operation"]
    Execute["Execute or Queue"]
    Result["Integration Result Event"]

    DomainEvent --> Consumer
    Consumer --> Validate
    Validate --> Idem
    Idem --> Operation
    Operation --> Execute
    Execute --> Result
```

---

## 34. Current-State Revalidation

An event may be delayed or replayed.

Before creating external work, the consumer verifies:

- resource still exists;
- version is eligible;
- operation has not already been created;
- cancellation or reversal has not occurred;
- tenant remains active;
- deadline remains valid.

---

## 35. Event Idempotency

The idempotency key may derive from:

```text
tenantId
sourceEventId
operationName
businessResourceId
businessResourceVersion
```

---

## 36. Event Failure

If operation creation fails:

- consumer does not acknowledge permanently until retry policy is exhausted;
- poison events enter quarantine or dead-letter handling;
- no provider call occurs before durable Operation creation;
- operational alert includes event and correlation references.

---

# Part VIII — Scheduled Orchestration

## 37. Schedule Ownership

Schedules may be owned by:

- Integration Hub for connector-level recurring work;
- domain services for business schedules;
- Data or Regulatory capability for report deadlines.

The Integration Hub should not own business schedules such as Renewal eligibility.

---

## 38. Scheduled Job Context

A scheduled integration task records:

```text
scheduleId
tenantId
operationName
scheduleVersion
nextRunAt
lastRunAt
timezone
businessCalendarReference
status
```

---

## 39. Duplicate Schedule Prevention

Multiple application nodes shall not create duplicate scheduled work.

Use:

- Temporal schedule;
- database lease;
- single logical schedule identity;
- idempotent Operation creation.

---

## 40. Missed Schedule

When a schedule is missed because of outage:

- calculate missed window;
- apply catch-up policy;
- avoid duplicate batches;
- preserve evidence;
- alert when deadline is material.

---

# Part IX — File and Batch Export Orchestration

## 41. Batch Export Flow

```mermaid
sequenceDiagram
    autonumber
    participant Owner as Owning Domain or Data Product
    participant Hub as Integration Hub
    participant Batch as File and Batch
    participant Map as Mapping
    participant Conn as File Connector
    participant Provider as External System
    participant Recon as Reconciliation

    Owner->>Hub: Request batch export
    Hub->>Batch: Create outbound File Batch
    Batch->>Map: Transform records
    Map-->>Batch: Provider file records
    Batch->>Batch: Build file and calculate totals
    Batch->>Conn: Transfer file
    Conn->>Provider: Secure upload
    Provider-->>Conn: Transfer acknowledgment
    Conn-->>Batch: Provider batch reference
    Batch->>Recon: Schedule acknowledgment reconciliation
```

---

## 42. Batch Membership

Batch membership shall be deterministic and preserved.

A Batch records:

- source selection criteria;
- source snapshot or references;
- record count;
- amount;
- currency;
- business date;
- schema version;
- file hash.

---

## 43. Batch Retry

A failed file transfer may reuse the same file and provider batch identity according to policy.

A changed file requires a new File Batch Version or new Batch.

---

## 44. Acknowledgment

Acknowledgment may be:

- immediate transport acknowledgment;
- delayed file acknowledgment;
- record-level result file;
- regulatory acceptance;
- accounting import response.

Transport acknowledgment is not the same as business acceptance.

---

## 45. Batch Cancellation

Cancellation is allowed before provider acceptance when supported.

After transfer, cancellation may require:

- provider cancellation operation;
- correction file;
- reversal batch;
- manual reconciliation.

---

# Part X — Queueing and Worker Architecture

## 46. Queue Categories

Recommended categories:

```text
CRITICAL_SYNCHRONOUS_OVERFLOW
CRITICAL_ASYNCHRONOUS
STANDARD_ASYNCHRONOUS
BATCH
RECONCILIATION
LOW_PRIORITY
```

---

## 47. Queue Message

A queue message contains references, not full sensitive payloads:

```text
operationId
tenantId
attemptNumber
connectorInstanceId
priority
deadline
correlationId
```

The worker retrieves authoritative data from PostgreSQL.

---

## 48. Queue Idempotency

A redelivered queue message shall not create a duplicate Attempt or provider call.

The worker must acquire an operation-specific execution right through:

- optimistic concurrency;
- lease;
- state transition;
- idempotency record.

---

## 49. Queue Ordering

Ordering is required only where provider or business semantics demand it.

Possible keys:

- Operation ID;
- provider account;
- File Batch ID;
- external resource reference.

Global ordering is avoided.

---

## 50. Backpressure

Backpressure controls include:

- bounded queue capacity;
- pause and resume;
- tenant quotas;
- connector quotas;
- deadline-based prioritization;
- worker scaling;
- rejection policy;
- operational alerts.

---

## 51. Queue Age

Queue age is measured against:

- operation criticality;
- provider service objective;
- business deadline;
- tenant priority.

---

# Part XI — Deadlines and Expiry

## 52. Deadline Types

```text
REQUEST_DEADLINE
PROVIDER_RESPONSE_DEADLINE
CALLBACK_DEADLINE
POLLING_DEADLINE
BUSINESS_DEADLINE
RECONCILIATION_DEADLINE
```

---

## 53. Deadline Precedence

The effective execution deadline is the earliest relevant deadline after accounting for:

- current time;
- provider policy;
- tenant policy;
- business request;
- regulatory deadline.

---

## 54. Expired Operation

When an Operation expires:

- no new provider Attempt starts;
- in-flight provider work is assessed;
- callback may still be accepted under late-result policy;
- Operation becomes `EXPIRED` or `RECONCILIATION_REQUIRED`;
- domain is notified through integration result event;
- evidence remains immutable.

---

# Part XII — Cancellation

## 55. Cancellation Categories

```text
LOCAL_BEFORE_SUBMISSION
PROVIDER_SUPPORTED_CANCELLATION
LOCAL_STOP_WAITING
NOT_CANCELLABLE
```

---

## 56. Local Cancellation

Before provider submission, local cancellation:

- prevents execution;
- releases queue work;
- records evidence;
- publishes `IntegrationOperationCancelled`.

---

## 57. Provider Cancellation

When provider cancellation exists:

1. validate current Operation state;
2. create cancellation Attempt;
3. call provider;
4. record provider acknowledgment;
5. complete or reconcile;
6. notify owning domain.

---

## 58. Stop Waiting

For some external operations, the platform may stop waiting while provider work continues.

This must result in:

- explicit status;
- preserved provider reference;
- reconciliation or late-callback policy;
- no false provider cancellation claim.

---

## 59. Domain Cancellation

Domain business cancellation and Integration Operation cancellation are separate.

A Policy cancellation does not automatically cancel unrelated external operations unless the owning domain requests it.

---

# Part XIII — Compensation

## 60. Connector-Level Compensation

Connector-level compensation may include:

- void authorization;
- reverse provider reservation;
- cancel signature envelope;
- cancel service assignment;
- delete unaccepted external draft;
- submit correction file.

---

## 61. Compensation Is Not Domain Rollback

The Integration Hub may reverse an external side effect.

The domain remains responsible for:

- business reversal;
- financial adjustment;
- Policy correction;
- Claim correction;
- audit;
- customer communication.

---

## 62. Compensation Conditions

Compensation requires:

- supported canonical operation;
- supported Connector Version;
- provider reference;
- authority;
- idempotency;
- deadline;
- evidence;
- result normalization.

---

## 63. Compensation Failure

If compensation fails:

- preserve both original and compensation Attempts;
- mark reconciliation required;
- alert operations;
- notify owning domain;
- do not claim reversal succeeded.

---

# Part XIV — Provider Failover

## 64. Failover Preconditions

Failover is allowed only when:

- alternate connector supports equivalent canonical semantics;
- data-residency policy permits it;
- provider outcome is known not to have succeeded;
- idempotency risk is controlled;
- routing policy permits fallback;
- mapping compatibility is certified;
- domain policy permits alternate provider.

---

## 65. Financial Failover

Payment and Refund failover require special controls because provider outcome may be uncertain.

When outcome is unknown:

- do not submit to alternate provider automatically;
- enter reconciliation;
- query original provider;
- require operator or domain decision where necessary.

---

## 66. Failover Evidence

Preserve:

- original routing decision;
- original Attempt;
- failure reason;
- alternate routing decision;
- alternate Connector Version;
- domain or policy approval;
- resulting provider reference.

---

# Part XV — Version Pinning

## 67. Version References

Each Operation or Attempt preserves:

- Canonical Operation Version;
- Routing Policy Version;
- Connector Version;
- Connector Instance configuration version;
- Request Mapping Version;
- Response Mapping Version;
- Error Mapping Version;
- Resilience Policy Version;
- Metadata Package Version where applicable.

---

## 68. Retry Version Policy

Recommended policies:

```text
PIN_ORIGINAL_VERSION
ALLOW_COMPATIBLE_PATCH
ALLOW_APPROVED_MIGRATION
```

Financial and regulatory operations should default to `PIN_ORIGINAL_VERSION`.

---

## 69. Active Workflow Upgrade

Long-running workflows require:

- version markers;
- compatible Activities;
- Connector Version policy;
- callback compatibility;
- replay tests.

---

# Part XVI — Persistence

## 70. Suggested PostgreSQL Tables

```text
integration_execution.integration_operation
integration_execution.integration_attempt
integration_execution.integration_transition
integration_execution.execution_queue_lease
integration_execution.operation_deadline
integration_execution.operation_cancellation
integration_execution.compensation_attempt
integration_execution.scheduled_integration
integration_execution.batch_export_request
integration_execution.integration_outbox
```

---

## 71. Operation Deadline Table

Recommended columns:

```text
operation_deadline_id
operation_id
deadline_type
deadline_at
policy_reference
status
triggered_at
created_at
```

---

## 72. Cancellation Table

Recommended columns:

```text
cancellation_id
operation_id
cancellation_type
requested_by
requested_at
reason_code
provider_cancellation_operation_id
status
completed_at
```

---

## 73. Queue Lease Table

Where database leasing is used:

```text
lease_id
operation_id
attempt_number
worker_id
acquired_at
expires_at
status
```

Kafka or Temporal may reduce the need for this table, but concurrency protection remains required.

---

## 74. Constraints

- only eligible Operation state may start a new Attempt;
- Attempt Number is unique per Operation;
- terminal Operation cannot start new Attempt without approved recovery path;
- cancellation cannot erase provider reference;
- expired deadline cannot be moved silently;
- compensation references original Operation;
- scheduled integration identity is unique per tenant and schedule;
- batch-export membership is immutable after file generation;
- state and Outbox commit atomically.

---

# Part XVII — Transaction Boundaries

## 75. Submit Transaction

One local transaction may include:

- Operation creation;
- Idempotency reservation;
- deadline records;
- initial Transition;
- Outbox event.

---

## 76. Attempt Start Transaction

One local transaction may include:

- concurrency check;
- Attempt creation;
- Operation transition;
- queue lease or workflow reference;
- Outbox event.

---

## 77. Provider Boundary

Provider execution occurs outside the database transaction.

---

## 78. Attempt Completion Transaction

One local transaction may include:

- Attempt completion;
- normalized result or error;
- Operation transition;
- evidence references;
- next deadline or retry record;
- Outbox event.

---

## 79. Workflow Transaction Independence

Temporal history is not part of the PostgreSQL transaction.

Consistency relies on:

- idempotent Activities;
- Operation state validation;
- deterministic workflow IDs;
- reconciliation.

---

# Part XVIII — Temporal Workflow Design

## 80. Operation Workflow

Recommended workflow responsibilities:

- submit provider request;
- wait for callback;
- schedule polling;
- enforce deadlines;
- request retry;
- request compensation;
- trigger reconciliation;
- finish when Operation reaches terminal state.

---

## 81. Activity Boundaries

Activities may include:

```text
loadOperation
resolveRouting
resolveMappings
startAttempt
executeConnector
recordAttemptResult
waitForCallbackSignal
queryProviderStatus
requestCompensation
triggerReconciliation
```

---

## 82. Workflow ID

Recommended:

```text
integration-operation:{tenantId}:{operationId}
```

---

## 83. Signal Types

```text
CALLBACK_RECEIVED
CANCEL_REQUESTED
CONNECTOR_SUSPENDED
MANUAL_RETRY_APPROVED
RECONCILIATION_RESOLVED
```

---

## 84. Workflow Query Types

```text
currentOperationStatus
currentAttempt
nextDeadline
providerReference
waitingReason
```

Workflow queries are operational views, not authoritative business queries.

---

## 85. Workflow Failure

A workflow failure shall not corrupt the Operation.

A replacement worker can replay history and continue.

If replay is impossible:

- pause affected workflows;
- preserve Operation state;
- apply approved version migration;
- record incident and evidence.

---

# Part XIX — APIs

## 86. Operation Submission API

```text
POST /api/integration-hub/v1/operations
```

Required headers or context include:

- authentication;
- tenant context;
- idempotency key;
- correlation.

---

## 87. Operation Query APIs

```text
GET /api/integration-hub/v1/operations/{operationId}
GET /api/integration-hub/v1/operations/{operationId}/attempts
GET /api/integration-hub/v1/operations/{operationId}/timeline
GET /api/integration-hub/v1/operations/{operationId}/evidence
```

---

## 88. Command APIs

```text
POST /api/integration-hub/v1/operations/{operationId}/commands/retry
POST /api/integration-hub/v1/operations/{operationId}/commands/cancel
POST /api/integration-hub/v1/operations/{operationId}/commands/compensate
POST /api/integration-hub/v1/operations/{operationId}/commands/reconcile
POST /api/integration-hub/v1/operations/{operationId}/commands/extend-deadline
```

Deadline extension requires explicit authorization and audit.

---

## 89. Batch Export APIs

```text
POST /api/integration-hub/v1/batch-exports
GET  /api/integration-hub/v1/batch-exports/{batchExportId}
POST /api/integration-hub/v1/batch-exports/{batchExportId}/commands/generate
POST /api/integration-hub/v1/batch-exports/{batchExportId}/commands/transfer
POST /api/integration-hub/v1/batch-exports/{batchExportId}/commands/cancel
```

---

## 90. Schedule APIs

```text
POST /api/integration-hub/v1/schedules
GET  /api/integration-hub/v1/schedules/{scheduleId}
POST /api/integration-hub/v1/schedules/{scheduleId}/commands/activate
POST /api/integration-hub/v1/schedules/{scheduleId}/commands/pause
POST /api/integration-hub/v1/schedules/{scheduleId}/commands/trigger
```

---

## 91. API Requirements

All APIs require:

- OpenAPI;
- standard errors;
- authentication;
- tenant validation;
- authorization;
- idempotency for commands;
- optimistic concurrency where required;
- safe result payloads;
- audit;
- correlation;
- pagination for lists.

---

# Part XX — Events

## 92. Orchestration Events

```text
IntegrationOperationAccepted
IntegrationOperationQueued
IntegrationOperationSubmissionStarted
IntegrationOperationSubmitted
IntegrationOperationAwaitingCallback
IntegrationOperationPollingStarted
IntegrationOperationCompleted
IntegrationOperationFailed
IntegrationOperationExpired
IntegrationOperationCancellationRequested
IntegrationOperationCancelled
IntegrationOperationCompensationRequested
IntegrationOperationCompensated
IntegrationOperationReconciliationRequired
```

---

## 93. Attempt Events

```text
IntegrationAttemptStarted
IntegrationAttemptSubmitted
IntegrationAttemptTimedOut
IntegrationAttemptFailed
IntegrationAttemptSucceeded
```

---

## 94. Batch Events

```text
OutboundBatchCreated
OutboundBatchGenerated
OutboundBatchTransferStarted
OutboundBatchTransferred
OutboundBatchAcknowledged
OutboundBatchFailed
OutboundBatchReconciliationRequired
```

---

## 95. Schedule Events

```text
IntegrationScheduleCreated
IntegrationScheduleActivated
IntegrationScheduleTriggered
IntegrationScheduleMissed
IntegrationSchedulePaused
```

---

## 96. Event Restrictions

Events shall not contain:

- raw provider payloads;
- credentials;
- full canonical restricted payloads;
- unrestricted files;
- provider secrets;
- payment data beyond minimized safe references.

---

# Part XXI — Observability

## 97. Metrics

Recommended metrics:

```text
integration_outbound_operations_total
integration_outbound_operations_completed_total
integration_outbound_operations_failed_total
integration_outbound_operation_duration_seconds
integration_outbound_attempts_total
integration_outbound_retries_total
integration_outbound_timeouts_total
integration_outbound_queue_age_seconds
integration_outbound_callback_wait_seconds
integration_outbound_polling_queries_total
integration_outbound_cancellations_total
integration_outbound_compensations_total
integration_outbound_batch_exports_total
integration_outbound_deadline_misses_total
```

---

## 98. Dimensions

Useful dimensions:

- operation;
- execution mode;
- connector;
- provider;
- status;
- error category;
- priority;
- environment;
- jurisdiction.

Tenant dimension requires approved cardinality controls.

---

## 99. Tracing

Trace spans should include:

- submission;
- validation;
- idempotency;
- routing;
- mapping;
- queue;
- workflow;
- Attempt;
- connector;
- provider;
- callback or polling;
- evidence;
- domain result delivery.

---

## 100. Logs

Logs may include:

- Operation ID;
- Attempt ID;
- Connector Instance;
- provider;
- state transition;
- duration;
- deadline;
- retry reason;
- correlation.

Logs shall exclude restricted payloads and secrets.

---

## 101. Alerts

Alert on:

- queue age above business deadline;
- callback deadline expiry;
- polling deadline expiry;
- repeated retry failure;
- compensation failure;
- uncertain financial outcome;
- batch transfer failure;
- schedule missed;
- connector suspended with queued work;
- workflow replay failure;
- operations stuck in transitional state.

---

# Part XXII — Operational Control

## 102. Operational Views

Operations shall see:

- Operation timeline;
- Attempts;
- queue status;
- workflow state;
- deadlines;
- provider reference;
- connector and mapping versions;
- retry eligibility;
- cancellation eligibility;
- reconciliation state;
- evidence.

---

## 103. Allowed Actions

Authorized operators may:

- retry eligible Operation;
- cancel eligible Operation;
- trigger polling;
- request reconciliation;
- approve connector-level compensation;
- extend a deadline under policy;
- requeue stuck work;
- suspend new execution for a Connector Instance.

---

## 104. Prohibited Actions

Operators shall not:

- edit canonical request after validation;
- change provider response;
- change tenant;
- mark domain state successful;
- bypass idempotency;
- create duplicate financial submission;
- alter evidence;
- force invalid lifecycle transition;
- change historical Connector Version.

---

## 105. Runbooks

Required runbooks:

- stuck queued Operation;
- provider timeout;
- callback not received;
- unknown provider outcome;
- duplicate submission concern;
- Connector suspension;
- workflow replay failure;
- compensation failure;
- batch-transfer failure;
- missed schedule;
- financial failover decision;
- regulatory deadline risk.

---

# Part XXIII — Testing

## 106. Synchronous Tests

Test:

- success;
- validation failure;
- routing failure;
- Mapping failure;
- provider timeout;
- provider rejection;
- client timeout after provider success;
- idempotent repeat;
- concurrent duplicate;
- fallback eligibility;
- evidence.

---

## 107. Callback Workflow Tests

Test:

- accepted submission;
- callback success;
- duplicate callback;
- late callback;
- callback deadline;
- fallback polling;
- unmatched callback;
- cancellation while waiting;
- worker restart;
- workflow replay.

---

## 108. Polling Tests

Test:

- immediate terminal status;
- repeated pending;
- provider rate limit;
- timeout;
- deadline expiry;
- unknown status;
- reconciliation;
- cancellation;
- connector suspension.

---

## 109. Event-Triggered Tests

Test:

- duplicate source event;
- stale resource;
- reversed business action;
- idempotent Operation creation;
- poison event;
- consumer restart;
- out-of-order event;
- correlation preservation.

---

## 110. Batch Export Tests

Test:

- deterministic membership;
- record mapping;
- count and amount totals;
- currency;
- file hash;
- duplicate transfer;
- transfer timeout;
- acknowledgment;
- correction batch;
- cancellation;
- reconciliation.

---

## 111. Cancellation and Compensation Tests

Test:

- cancellation before submission;
- provider-supported cancellation;
- stop waiting;
- compensation success;
- compensation timeout;
- compensation failure;
- duplicate compensation request;
- domain and integration state separation.

---

## 112. Resilience Tests

Test:

- Kafka unavailable;
- PostgreSQL unavailable;
- Temporal worker restart;
- Redis unavailable where used;
- provider outage;
- connector crash;
- application restart;
- queue backlog;
- circuit open;
- rate-limit exhaustion.

---

## 113. Performance Tests

Measure:

- synchronous latency;
- asynchronous throughput;
- callback wait scale;
- polling scale;
- queue age;
- batch export volume;
- workflow count;
- worker concurrency;
- database contention;
- evidence-write cost.

---

## 114. Architecture Fitness Functions

Automated checks shall verify:

1. provider execution begins only after durable Operation creation.
2. provider calls do not occur inside long database transactions.
3. every material Operation has idempotency.
4. every asynchronous Operation has deadline policy.
5. Temporal workflows do not write repositories directly.
6. connector adapters do not schedule business workflows.
7. retries create immutable Attempts.
8. terminal Operations do not restart without approved recovery.
9. financial failover is prohibited for unknown outcomes.
10. callback completion updates Integration Operation before domain handoff.
11. event-triggered execution revalidates current state.
12. queue messages contain references rather than restricted payloads.
13. batch exports preserve counts, amounts, currency, and hash.
14. compensation remains separate from domain rollback.
15. every state transition emits outbox event where required.
16. Connector and Mapping Versions are preserved.
17. operations APIs use explicit commands.
18. logs and events exclude sensitive payloads.
19. workflow replay tests exist.
20. all public APIs have OpenAPI definitions.

---

# Part XXIV — First Outbound Insurance Flows

## 115. VerifyVehicle Synchronous Flow

```text
Proposal Context
→ VerifyVehicle canonical request
→ synchronous routing and connector execution
→ normalized vehicle result
→ Proposal-owned verification command
```

Acceptance criteria:

- provider simulator called once;
- timeout bounded;
- duplicate request returns prior result;
- provider DTO remains isolated;
- evidence preserves Mapping and Connector Versions.

---

## 116. Payment Asynchronous Flow

```text
Payment Context
→ AuthorizePayment or CapturePayment
→ provider accepts request
→ callback or polling confirms outcome
→ Payment Context validates amount and currency
→ PaymentConfirmed or PaymentFailed domain event
```

Acceptance criteria:

- provider idempotency used where available;
- unknown outcome triggers reconciliation;
- alternate provider is not used automatically when outcome is unknown;
- duplicate callback has no duplicate financial effect.

---

## 117. Digital Signature Flow

```text
Document Capability
→ CreateSignatureRequest
→ provider returns envelope reference
→ workflow waits for callback
→ signed artifact reference retrieved
→ Document Capability validates signers and marks completion
```

Acceptance criteria:

- callback deadline exists;
- cancellation is supported where provider permits;
- signed evidence is preserved;
- Integration Hub does not own document status.

---

## 118. Repair Assessment Flow

```text
Claims Context
→ AssignRepairAssessment
→ provider accepts case
→ asynchronous callback or polling
→ normalized assessment result
→ Claims Context validates Claim and Exposure state
→ assessment recorded
```

Acceptance criteria:

- Claim or Exposure ID is business context only;
- provider case reference is preserved;
- late result does not overwrite closed Claim without domain validation;
- cancellation and reassignment are explicit.

---

## 119. Motor Registration Flow

```text
Policy Context
→ RegisterMotorPolicy
→ provider accepts submission
→ callback or acknowledgment file
→ Integration Operation completes
→ Policy Context records registration acknowledgment
```

Acceptance criteria:

- regulatory deadline monitored;
- submission version and file hash preserved;
- rejection results in domain-owned correction workflow;
- retry does not duplicate registration.

---

## 120. Accounting Batch Export

```text
Billing or Data Product
→ request accounting batch
→ deterministic record selection
→ file generation
→ secure transfer
→ acknowledgment
→ reconciliation
```

Acceptance criteria:

- record count, amount, and currency reconcile;
- duplicate transfer does not duplicate import;
- correction uses new batch or reversal process;
- accounting status remains outside Integration Hub.

---

# Part XXV — Migration and Coexistence

## 121. Existing Outbound Inventory

Inventory:

- caller;
- provider;
- operation;
- execution style;
- timeout;
- retry;
- callback or polling;
- provider reference;
- idempotency;
- cancellation;
- compensation;
- batch totals;
- operational owner;
- known defects.

---

## 122. Migration Pattern

1. define Canonical Operation;
2. create Integration Operation model;
3. implement routing and Mapping;
4. implement connector;
5. preserve provider idempotency;
6. run shadow execution where safe;
7. activate one tenant or channel;
8. monitor and reconcile;
9. disable direct provider client;
10. enforce architecture rule.

---

## 123. Coexistence

During coexistence:

- one outbound route is authoritative;
- provider reference identifies originating path;
- duplicate provider submissions are prevented;
- callbacks can match both paths safely;
- reconciliation covers both;
- rollback remains explicit.

---

# Part XXVI — Risks and Trade-Offs

## 124. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-OIO-001 | provider call starts before durable state | lost or duplicate work | create Operation first |
| INTHUB-OIO-002 | long provider call inside transaction | contention and failure | external boundary |
| INTHUB-OIO-003 | retry duplicates side effect | financial or legal loss | idempotency and Attempts |
| INTHUB-OIO-004 | workflow becomes system of record | state inconsistency | Execution ownership |
| INTHUB-OIO-005 | callback deadline missing | stuck operations | explicit deadlines |
| INTHUB-OIO-006 | polling overloads provider | throttling | rate-aware policy |
| INTHUB-OIO-007 | failover occurs after uncertain success | duplicate external action | reconciliation first |
| INTHUB-OIO-008 | cancellation claims provider stopped when it did not | false state | explicit cancellation type |
| INTHUB-OIO-009 | compensation treated as domain rollback | business corruption | separate ownership |
| INTHUB-OIO-010 | queue backlog ignores business deadline | customer and regulatory impact | age and deadline monitoring |
| INTHUB-OIO-011 | new Connector Version used silently on retry | inconsistent evidence | version pinning |
| INTHUB-OIO-012 | batch acknowledgment treated as business acceptance | incorrect status | staged acknowledgment model |

---

## 125. Trade-Offs

### 125.1 Synchronous Simplicity versus Resilience

Synchronous execution is simple for fast operations.

Long-running work requires durable asynchronous orchestration.

### 125.2 Temporal versus Application-Level Scheduling

Temporal improves durable coordination.

The Integration Operation remains authoritative and Activities must be idempotent.

### 125.3 Queue Throughput versus Ordering

High throughput favors partitioned unordered work.

Ordering is applied only where provider semantics require it.

### 125.4 Automatic Failover versus Duplicate Risk

Automatic failover improves availability.

It is unsafe when the original provider outcome is uncertain.

### 125.5 Version Pinning versus Rapid Fixes

Pinning preserves historical consistency.

Approved compatible patches may be necessary for urgent security or provider changes.

---

# Part XXVII — Confirmed Decisions

## 126. Architecture Decisions

This document confirms:

1. outbound work begins with a durable Integration Operation.
2. domain authorization precedes Integration Hub execution.
3. synchronous, callback, polling, event-triggered, scheduled, and batch modes are supported.
4. provider calls occur outside long database transactions.
5. Temporal coordinates durable execution but is not system of record.
6. queue messages carry references, not restricted payloads.
7. retries create immutable Attempts.
8. all material operations define deadlines.
9. callback completion and polling results update Integration Operation before domain handoff.
10. event-triggered work revalidates current business state.
11. cancellation distinguishes local, provider-supported, stop-waiting, and non-cancellable behavior.
12. connector-level compensation is separate from domain rollback.
13. provider failover is prohibited when prior outcome is uncertain unless reconciliation resolves it.
14. Connector and Mapping Versions are preserved and governed on retry.
15. batch export preserves deterministic membership, counts, amounts, currency, hash, and acknowledgment.
16. PostgreSQL is the source of truth for execution lifecycle.
17. Kafka and transactional outbox publish integration events.
18. OpenAPI governs execution and operational APIs.
19. first proving flows are vehicle verification, Payment, signature, repair assessment, motor registration, and accounting export.
20. the next document is `integration-hub/08-routing-resilience-and-idempotency.md`.

---

# Part XXVIII — Review and Approval

## 127. Review Questions

1. Is the orchestration boundary clear?
2. Are execution modes complete?
3. Is durable Operation creation correctly placed?
4. Are synchronous and asynchronous flows safe?
5. Are callback and polling coordination correct?
6. Is event-triggered revalidation sufficient?
7. Are scheduled and batch flows complete?
8. Are queue, deadline, and backpressure rules practical?
9. Are cancellation and compensation sufficiently separated?
10. Are failover controls strong enough?
11. Is version pinning appropriate?
12. Are persistence and transaction boundaries clear?
13. Are Temporal responsibilities correct?
14. Are first insurance flows representative?
15. Can resilience and idempotency architecture proceed from this design?

---

## 128. Approval Criteria

This document may move from `Draft` to `Review` when:

- boundaries;
- execution modes;
- submission;
- synchronous flow;
- callback flow;
- polling;
- event-triggered flow;
- schedules;
- batch export;
- queueing;
- deadlines;
- cancellation;
- compensation;
- failover;
- versioning;
- persistence;
- transactions;
- Temporal;
- APIs;
- events;
- observability;
- operations;
- testing;
- first flows;
- migration;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Outbound Integration Lead approves;
- Connector Platform Lead approves;
- Workflow Architect approves;
- Security Architect approves;
- API and Event Architects approve;
- Operations Architect approves;
- Quality Architect approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 129. References

### 129.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`
- `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 129.2 Technology References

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

### 129.3 Architecture Reference Areas

- durable integration orchestration;
- asynchronous callbacks;
- polling;
- transactional outbox;
- idempotent execution;
- workflow replay;
- provider failover;
- compensation;
- queue backpressure;
- batch export and acknowledgment.
