# Integration Hub Routing, Resilience, and Idempotency
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-RRI-008  
Owner: Integration Hub Reliability Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the routing, resilience, traffic-control, and idempotency architecture for the Integration Hub.

These capabilities determine:

- which Connector Instance is eligible for an Integration Operation;
- how candidates are filtered and ranked;
- how tenant, jurisdiction, environment, and data-residency constraints are enforced;
- how provider health affects routing;
- when fallback is permitted;
- how timeout budgets are assigned;
- which failures are retryable;
- how retry attempts are bounded;
- how circuit breakers protect the platform;
- how bulkheads isolate failing providers;
- how rate limits protect tenants and providers;
- how queues apply backpressure;
- how duplicate requests, callbacks, events, and files are prevented;
- how uncertain provider outcomes are handled;
- how operational overrides are governed;
- how historical routing and reliability evidence is preserved.

The architecture shall protect the platform against common distributed-system failures while preserving domain ownership.

It shall support:

- explicit Routing Policies;
- immutable Routing Policy Versions;
- deterministic candidate evaluation;
- tenant-aware and effective-dated routing;
- health-aware selection;
- certified provider fallback;
- retry classification;
- business deadlines;
- connector-specific timeouts;
- circuit breakers;
- bulkheads;
- rate limiting;
- concurrency limiting;
- queue backpressure;
- local and provider idempotency;
- callback deduplication;
- external-event deduplication;
- file and record deduplication;
- reconciliation for uncertain outcomes;
- safe operational controls;
- observable routing decisions.

This document prevents common failures such as:

- selecting a provider by hidden application configuration;
- routing without tenant or jurisdiction validation;
- using an unhealthy or uncertified Connector Instance;
- using a fallback provider after an uncertain Payment outcome;
- retrying permanent validation errors;
- retrying non-idempotent operations blindly;
- allowing an open circuit to be bypassed by every caller;
- using one global rate limit for all tenants and providers;
- exhausting worker capacity on one failing provider;
- accepting the same callback multiple times;
- reprocessing the same file after restart;
- using idempotency keys without request fingerprints;
- allowing one tenant’s duplicate key to affect another tenant;
- expiring idempotency records before business risk has passed;
- changing Routing Policies without evidence;
- using cost-based routing without semantic equivalence;
- treating provider transport success as canonical success;
- using Redis as the sole authoritative store for material idempotency;
- using retries instead of reconciliation for unknown outcomes;
- operating without queue-age and deadline monitoring;
- allowing operations staff to force a Connector Instance that violates data residency;
- applying a new Routing Policy Version to an in-flight Attempt silently;
- embedding provider selection inside connector adapters.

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

It precedes:

1. `integration-hub/09-security-secrets-and-tenant-isolation.md`
2. `integration-hub/10-integration-api-and-event-catalogue.md`
3. `integration-hub/11-observability-reconciliation-and-operations.md`
4. `integration-hub/12-integration-test-strategy.md`
5. `integration-hub/13-integration-hub-delivery-roadmap.md`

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
- Reliability Engineers;
- Connector Engineers;
- Backend Engineers;
- Workflow Engineers;
- Security Architects;
- API and Event Architects;
- Operations Engineers;
- Data Architects;
- Quality Engineers;
- Domain Architects;
- Delivery Managers;
- Architecture Review Boards.

---

## 4. Objectives

The architecture shall:

1. make routing explicit, versioned, and auditable;
2. filter candidates before ranking;
3. enforce tenant, environment, jurisdiction, operation, and residency constraints;
4. preserve Connector and Mapping compatibility;
5. incorporate provider and connector health safely;
6. distinguish retry, fallback, reconciliation, and failure;
7. define timeout budgets;
8. isolate failing providers;
9. prevent resource exhaustion;
10. make every material side effect idempotent;
11. deduplicate inbound and batch interactions;
12. preserve routing and reliability evidence;
13. support operational override without bypassing mandatory controls;
14. support PostgreSQL, Redis, Kafka, Temporal, and Resilience4j appropriately;
15. prove policies for `VerifyVehicle`, Payment, callback, and file scenarios.

---

# Part I — Routing Principles

## 5. Routing Is a Governed Decision

Routing shall produce a persisted Routing Decision.

The decision shall identify:

- Routing Policy;
- Routing Policy Version;
- candidates considered;
- candidates excluded;
- exclusion reasons;
- selected Connector Instance;
- fallback status;
- health input;
- decision timestamp;
- effective context.

Connector adapters shall not select providers.

---

## 6. Mandatory Filters Before Ranking

Candidate filtering shall occur before preference ranking.

Mandatory filters include:

- tenant;
- environment;
- active Connector Instance;
- effective interval;
- canonical operation support;
- Canonical Operation Version compatibility;
- execution-mode compatibility;
- Connector Version certification;
- Mapping Binding compatibility;
- jurisdiction;
- data residency;
- classification;
- product or channel scope where configured;
- currency where relevant;
- provider-account status;
- security posture;
- Connector Instance suspension;
- hard circuit-open policy.

A ranking rule cannot override a mandatory filter.

---

## 7. Semantic Equivalence

Fallback candidates must provide equivalent canonical semantics for the requested operation.

Equivalent transport behavior alone is insufficient.

Equivalence includes:

- required canonical output;
- error semantics;
- evidence quality;
- reconciliation support;
- data freshness;
- jurisdictional validity;
- domain-approved limitations.

---

## 8. Routing Is Effective-Dated

Routing Policy Versions and Connector Instances use effective intervals.

The routing time is normally the Operation’s execution decision time.

Historical Routing Decisions remain linked to the exact versions used.

---

## 9. Routing Is Tenant-Aware

A Connector Instance must be eligible for the requesting tenant.

A platform-wide provider configuration is not automatically reusable across tenants.

Shared commercial or technical accounts require explicit approval and safe tenant discrimination.

---

## 10. Routing Does Not Determine Business Eligibility

The Routing module chooses an external execution path.

It does not decide whether:

- a Proposal is eligible;
- a Claim should be approved;
- a Payment should be executed;
- a Policy should be registered;
- a Refund is authorized.

Those decisions remain with owning domains.

---

# Part II — Routing Policy Model

## 11. Routing Policy

A Routing Policy defines provider-selection behavior for one canonical capability scope.

Canonical fields:

```text
routingPolicyId
name
tenantScope
operationName
operationVersionRange
executionMode
jurisdictionScope
productScope
channelScope
currencyScope
classificationScope
dataResidencyRequirements
candidateRules
rankingRules
fallbackRules
effectiveInterval
status
owner
```

---

## 12. Routing Policy Version

A Routing Policy Version is immutable.

Canonical fields:

```text
routingPolicyVersionId
routingPolicyId
semanticVersion
policyDefinition
candidateConnectorInstanceReferences
healthPolicyReference
fallbackPolicyReference
simulationTestReference
validationStatus
releasedAt
effectiveInterval
status
```

---

## 13. Routing Policy Status

```text
DRAFT
VALIDATION_PENDING
VALIDATED
REVIEW
APPROVED
ACTIVE
SUSPENDED
DEPRECATED
RETIRED
```

Only active versions resolve new Operations.

---

## 14. Routing Context

Representative fields:

```text
tenantId
environment
operationName
operationVersion
executionMode
jurisdiction
productId
lineOfBusiness
channel
currency
classification
dataResidencyPolicy
requestedAt
effectiveAt
businessDeadline
businessContext
```

Only routing-relevant minimized data is supplied.

---

## 15. Candidate Evaluation

Each candidate receives:

```text
connectorInstanceId
eligible
exclusionReasons
priority
healthState
capacityState
rateLimitState
costCategory
estimatedLatency
fallbackEligibility
```

Cost and latency are ranking inputs only when mandatory controls already pass.

---

## 16. Ranking Strategies

Approved ranking strategies may include:

```text
FIXED_PRIORITY
WEIGHTED_PRIORITY
PRIMARY_THEN_ALTERNATE
LOWEST_APPROVED_COST
LOWEST_OBSERVED_LATENCY
REGIONAL_PREFERENCE
TENANT_PREFERENCE
```

The initial implementation should prioritize deterministic fixed and primary-alternate strategies.

---

## 17. Routing Decision

Canonical fields:

```text
routingDecisionId
tenantId
operationId
routingPolicyVersionId
evaluatedAt
routingContextHash
candidateResults
selectedConnectorInstanceId
selectedConnectorVersionId
selectedMappingBindingId
fallbackUsed
overrideReference
decisionReasonCodes
```

---

## 18. No Eligible Route

When no eligible route exists:

- provider call does not occur;
- Operation fails safely or queues according to policy;
- normalized error category is routing or dependency unavailable;
- evidence records exclusion reasons;
- operations alert may be generated;
- domain receives a stable failure or pending result.

---

# Part III — Routing Evaluation Flow

## 19. Evaluation Sequence

```mermaid
flowchart TD
    Request["Routing Context"]
    Tenant["Tenant and Environment Filter"]
    Operation["Operation and Version Filter"]
    Compliance["Jurisdiction, Classification, Residency Filter"]
    Certification["Certification and Mapping Compatibility"]
    Lifecycle["Status and Effective Interval"]
    Health["Health, Circuit, Capacity, Rate Limit"]
    Rank["Rank Eligible Candidates"]
    Select["Select Connector Instance"]
    None["No Eligible Route"]
    Evidence["Persist Routing Decision"]

    Request --> Tenant
    Tenant --> Operation
    Operation --> Compliance
    Compliance --> Certification
    Certification --> Lifecycle
    Lifecycle --> Health
    Health --> Rank
    Rank --> Select
    Rank --> None
    Select --> Evidence
    None --> Evidence
```

---

## 20. Deterministic Selection

Given the same:

- Routing Policy Version;
- routing context;
- Connector Instance versions;
- health snapshot;
- capacity snapshot;

the selected candidate should be deterministic unless the policy explicitly uses governed weighted distribution.

---

## 21. Health Snapshot

The Routing Decision records the health input used.

It shall not depend on an untraceable mutable value.

A health snapshot may include:

- state;
- observed time;
- source;
- age;
- error rate;
- latency band;
- circuit state;
- rate-limit state.

---

## 22. Stale Health

If health data is stale:

- use policy-defined conservative behavior;
- possibly exclude the candidate;
- possibly allow with reduced preference;
- record `HEALTH_DATA_STALE`;
- avoid treating stale data as healthy.

---

## 23. Routing Simulation

Routing simulation shall allow approved users to test:

- tenant;
- operation;
- jurisdiction;
- product;
- channel;
- currency;
- health states;
- candidate availability;
- future effective date.

Simulation does not execute providers.

---

# Part IV — Fallback and Failover

## 24. Fallback Definition

Fallback means selecting an alternate eligible Connector Instance after the preferred path cannot safely execute.

Fallback is not the same as retry.

- **Retry** repeats an Attempt through the same logical provider path.
- **Fallback** changes the provider or Connector Instance.
- **Reconciliation** resolves uncertain external state.
- **Compensation** attempts to reverse a known external side effect.

---

## 25. Fallback Eligibility

Fallback requires:

- operation allows fallback;
- alternate candidate is certified;
- canonical semantics are equivalent;
- request mapping exists;
- result and error mappings exist;
- data residency permits;
- provider outcome is known not to have succeeded;
- idempotency risk is controlled;
- business deadline permits;
- domain policy permits.

---

## 26. Safe Fallback Failures

Examples that may permit fallback:

- provider unavailable before request transmission;
- connection refused with no submission;
- certificate validation failure before request transmission;
- hard circuit open before Attempt;
- known provider rejection indicating unsupported account;
- provider rate limit where alternate provider is approved and no side effect occurred.

---

## 27. Unsafe Automatic Fallback

Automatic fallback is unsafe when:

- request may have reached provider;
- client timed out after submission;
- provider returned ambiguous status;
- callback may still arrive;
- Payment or Refund outcome is unknown;
- regulatory submission may have been accepted;
- external service assignment may already exist.

These cases require polling, reconciliation, or controlled decision.

---

## 28. Fallback Chain

Fallback chains shall be bounded.

Example:

```text
Primary Provider
→ Approved Alternate Provider
→ Manual Review or Queue
```

Unbounded provider hopping is prohibited.

---

## 29. Fallback Evidence

Preserve:

- original selected candidate;
- original Attempt;
- failure category;
- certainty of non-submission;
- fallback policy;
- alternate candidate;
- approval;
- resulting provider reference.

---

# Part V — Timeout Architecture

## 30. Timeout Types

```text
CONNECT_TIMEOUT
WRITE_TIMEOUT
READ_TIMEOUT
ATTEMPT_TIMEOUT
OPERATION_TIMEOUT
CALLBACK_TIMEOUT
POLLING_TIMEOUT
BUSINESS_DEADLINE
QUEUE_WAIT_LIMIT
```

---

## 31. Timeout Budget

The Operation timeout budget is allocated across:

```text
routing
mapping
queueing
connector setup
provider connection
provider response
normalization
evidence
response delivery
```

---

## 32. Timeout Policy

Canonical fields:

```text
timeoutPolicyId
name
connectTimeout
writeTimeout
readTimeout
attemptTimeout
operationTimeout
callbackTimeout
queueWaitLimit
businessDeadlineBehavior
status
effectiveInterval
```

---

## 33. Deadline Awareness

A new Attempt shall not start when the remaining business deadline is insufficient for:

- expected Attempt duration;
- evidence persistence;
- required callback or polling window;
- mandatory reconciliation.

---

## 34. Timeout Result Classification

A timeout may mean:

```text
KNOWN_NOT_SUBMITTED
SUBMISSION_UNKNOWN
PROVIDER_PROCESSING_UNKNOWN
CALLBACK_OVERDUE
POLLING_DEADLINE_EXPIRED
```

Only `KNOWN_NOT_SUBMITTED` normally permits immediate safe fallback.

---

## 35. Timeout Evidence

Preserve:

- timeout type;
- elapsed duration;
- request transmission state;
- provider reference if known;
- retryability;
- reconciliation need;
- Connector health update.

---

# Part VI — Retry Architecture

## 36. Retry Principle

Retry is allowed only when:

- failure is classified as retryable;
- operation is idempotent or safely repeatable;
- business deadline permits;
- Attempt limit is not exceeded;
- provider quota permits;
- circuit permits;
- Connector Instance remains eligible.

---

## 37. Retry Policy

Canonical fields:

```text
retryPolicyId
name
maximumAttempts
initialDelay
maximumDelay
backoffMultiplier
jitter
retryableErrorCategories
nonRetryableProviderCodes
respectRetryAfter
deadlineBehavior
versionPolicy
status
effectiveInterval
```

---

## 38. Retryable Examples

Potentially retryable:

- transient network failure before known submission;
- provider unavailable;
- temporary rate limit;
- provider temporary internal error;
- temporary dependency failure;
- callback delivery gap where status query exists.

---

## 39. Non-Retryable Examples

Normally non-retryable:

- canonical validation error;
- authentication configuration error;
- authorization failure;
- unsupported operation;
- malformed provider request;
- permanent provider rejection;
- data-residency violation;
- mapping incompatibility;
- duplicate conflict;
- expired business deadline.

---

## 40. Backoff

Recommended backoff:

```text
delay = min(maximumDelay, initialDelay × multiplier^(attemptNumber - 1))
```

Jitter is added to avoid synchronized retry storms.

---

## 41. Retry-After

Provider retry guidance may be honored when:

- value is valid;
- deadline permits;
- policy permits;
- rate-limit state is trusted.

---

## 42. Retry Version Policy

Retry must follow one of:

```text
PIN_ORIGINAL_VERSION
ALLOW_COMPATIBLE_PATCH
ALLOW_APPROVED_MIGRATION
```

The selected policy is preserved in evidence.

---

## 43. Retry Storm Protection

Controls include:

- circuit breaker;
- retry budget;
- tenant quotas;
- connector quotas;
- global queue limits;
- randomized jitter;
- provider-health suppression;
- operational pause.

---

# Part VII — Circuit Breaker Architecture

## 44. Circuit Breaker Purpose

Circuit breakers stop repeated calls to a failing dependency.

They protect:

- worker capacity;
- connection pools;
- provider quota;
- request latency;
- queue age;
- tenant experience.

---

## 45. Circuit Scope

Circuit breakers may be scoped by:

- Connector Instance;
- operation;
- endpoint;
- provider region;
- tenant where justified.

A single global provider circuit may be too broad.

---

## 46. Circuit States

```text
CLOSED
OPEN
HALF_OPEN
FORCED_OPEN
DISABLED
```

---

## 47. Circuit Transition

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: failure threshold
    OPEN --> HALF_OPEN: wait duration elapsed
    HALF_OPEN --> CLOSED: probe success threshold
    HALF_OPEN --> OPEN: probe failure
    CLOSED --> FORCED_OPEN: operator or security action
    FORCED_OPEN --> HALF_OPEN: authorized release
```

---

## 48. Failure Classification

Only relevant failures count toward the circuit.

Examples that may count:

- provider unavailable;
- provider internal error;
- timeout;
- connection failure.

Examples that should not count:

- caller validation error;
- tenant authorization failure;
- duplicate idempotency conflict;
- unsupported business request.

---

## 49. Half-Open Probes

Half-open probes shall be:

- limited;
- representative;
- safe;
- observable;
- tenant-aware where necessary.

Material financial operations should not be used solely as health probes.

---

## 50. Circuit Evidence

Record:

- scope;
- state;
- transition time;
- trigger metrics;
- failure categories;
- operator override;
- recovery evidence.

Runtime state may use Redis or in-memory storage, while important transitions and operational evidence persist in PostgreSQL or telemetry.

---

# Part VIII — Bulkhead and Concurrency Control

## 51. Bulkhead Purpose

Bulkheads isolate resource consumption.

A failing or slow provider must not consume all:

- request threads;
- worker slots;
- connections;
- queues;
- memory;
- callback processors.

---

## 52. Bulkhead Scope

Possible scopes:

```text
PROVIDER
CONNECTOR_INSTANCE
OPERATION
TENANT
EXECUTION_MODE
BATCH
```

---

## 53. Concurrency Policy

Canonical fields:

```text
bulkheadPolicyId
scope
maximumConcurrentExecutions
maximumQueueDepth
queueWaitLimit
rejectionBehavior
priorityRules
status
```

---

## 54. Rejection Behavior

When a bulkhead is full:

- synchronous low-risk request may fail fast;
- asynchronous work may queue;
- critical work may use reserved capacity;
- expired work is rejected;
- evidence and metrics are recorded.

---

## 55. Reserved Capacity

Reserved capacity may exist for:

- regulatory deadlines;
- critical Payment status queries;
- cancellation;
- callback processing;
- reconciliation.

Reserved capacity requires governance to prevent starvation.

---

# Part IX — Rate Limiting

## 56. Rate-Limit Layers

Rate limits may apply to:

- partner ingress;
- callback source;
- tenant;
- Connector Instance;
- provider account;
- operation;
- endpoint;
- file source;
- support API.

---

## 57. Rate-Limit Policy

Canonical fields:

```text
rateLimitPolicyId
scope
capacity
refillRate
burstCapacity
priorityRules
retryAfterBehavior
status
effectiveInterval
```

---

## 58. Provider Limits

Provider quotas may include:

- requests per second;
- requests per minute;
- daily quota;
- concurrent requests;
- file size;
- batch count;
- callback rate.

Connector Management exposes quota metadata.

Routing and Execution enforce it.

---

## 59. Tenant Fairness

One tenant shall not exhaust a shared provider account unfairly.

Fairness controls may include:

- tenant sub-quotas;
- weighted allocation;
- reserved critical capacity;
- per-tenant queues;
- deadline prioritization.

---

## 60. Rate-Limit Response

When limited:

- queue if asynchronous and deadline permits;
- fail with normalized `RATE_LIMIT`;
- use approved fallback when safe;
- honor provider retry guidance;
- record evidence.

---

# Part X — Backpressure and Queue Control

## 61. Backpressure Principle

The platform shall slow or reject new work when downstream capacity is insufficient.

Unbounded queue growth is prohibited.

---

## 62. Queue Limits

Each queue or logical work class defines:

- maximum depth;
- maximum age;
- tenant share;
- connector share;
- priority;
- rejection behavior;
- alert threshold.

---

## 63. Priority

Priority may consider:

- operation criticality;
- business deadline;
- regulatory deadline;
- cancellation;
- callback completion;
- reconciliation;
- tenant service tier.

Priority shall not bypass mandatory security or idempotency controls.

---

## 64. Queue Expiry

Expired queued work:

- does not start a provider Attempt;
- transitions to expired or reconciliation-required state;
- notifies the owning domain;
- preserves evidence.

---

## 65. Consumer Scaling

Worker scaling may use:

- queue depth;
- queue age;
- provider quota;
- database capacity;
- connector bulkhead;
- Temporal task-queue metrics.

Scaling cannot replace rate-limit enforcement.

---

# Part XI — Idempotency Model

## 66. Idempotency Scope

Idempotency is required for:

- material outbound operations;
- partner commands;
- callback application;
- external-event consumption;
- file-batch intake;
- file records;
- batch export;
- operator retry commands;
- compensation commands;
- reconciliation resolution commands.

---

## 67. Idempotency Record

Canonical fields:

```text
idempotencyRecordId
tenantId
scopeType
scopeReference
operationName
idempotencyKey
requestFingerprint
status
operationId
providerIdempotencyReference
resultReference
createdAt
completedAt
expiresAt
aggregateVersion
```

---

## 68. Idempotency Status

```text
RESERVED
IN_PROGRESS
COMPLETED
FAILED_REPLAYABLE
CONFLICT
EXPIRED
```

---

## 69. Request Fingerprint

The fingerprint shall include canonical normalized inputs relevant to side effects.

It should exclude:

- volatile receipt time;
- tracing identifiers;
- non-semantic ordering where schema defines order-insensitive collections.

It shall include:

- tenant;
- operation;
- operation version;
- material canonical request;
- relevant business context;
- currency and amount where applicable.

---

## 70. Same Key, Same Fingerprint

Behavior:

- return existing Operation or result;
- do not call provider again;
- preserve original Connector and Mapping Versions;
- expose current status if still in progress.

---

## 71. Same Key, Different Fingerprint

Behavior:

- return conflict;
- preserve both hashes as evidence;
- alert if material or suspicious;
- do not overwrite the original record.

---

## 72. Idempotency Reservation

Reservation must occur before provider execution.

A unique database constraint is the authoritative guard.

---

## 73. Provider Idempotency

Where providers support an idempotency reference:

- derive or allocate it consistently;
- preserve it across safe retries;
- scope it according to provider contract;
- store it with the local Idempotency Record;
- never rely on provider support alone.

---

## 74. Idempotency Retention

Retention depends on:

- operation risk;
- provider retention;
- dispute window;
- callback delay;
- financial reconciliation;
- regulatory requirements;
- possible delayed duplicate.

Material financial and regulatory operations require longer retention.

---

# Part XII — Callback Deduplication

## 75. Callback Duplicate Key

A callback duplicate key may include:

```text
connectorInstanceId
providerEventId
callbackType
providerReference
```

Payload hash supports changed-payload detection.

---

## 76. Exact Duplicate

An exact duplicate:

- records a duplicate receipt;
- returns safe acknowledgment;
- does not reapply Operation transition;
- does not republish domain-triggering result.

---

## 77. Changed Duplicate

Same provider event ID with a different payload:

- enters quarantine;
- triggers security or provider-integrity alert;
- does not overwrite original evidence.

---

## 78. Callback Replay Window

Replay-window policy defines:

- acceptable timestamp skew;
- nonce retention;
- event retention;
- behavior for late but legitimate callbacks.

Late legitimate callbacks may pass authenticity but still require Operation-state validation.

---

# Part XIII — External Event Deduplication

## 79. External Event Identity

Use:

- source system;
- source account;
- external Event ID;
- event type;
- event version.

Offsets alone may not provide durable semantic deduplication after source replay.

---

## 80. Event Consumer Idempotency

Consumer processing sequence:

1. reserve external Event ID;
2. validate current state;
3. create or link Integration Operation;
4. persist result;
5. advance checkpoint;
6. publish local event through outbox.

---

## 81. Out-of-Order Events

Out-of-order events shall:

- preserve source time and receive time;
- validate current Operation state;
- avoid state regression;
- quarantine when sequence is invalid;
- support replay after missing event resolution.

---

# Part XIV — File and Batch Deduplication

## 82. File Duplicate Identity

File duplicate detection may use:

```text
tenantId
connectorInstanceId
source
batchType
fileHash
providerBatchReference
businessDate
```

---

## 83. Record Duplicate Identity

Material record deduplication may use:

```text
tenantId
batchType
providerBusinessKey
businessDate
recordHash
```

---

## 84. Duplicate File Behavior

- exact duplicate completed file → return prior Batch reference;
- duplicate in progress → return current status;
- same provider Batch reference with changed file hash → quarantine;
- same file hash from wrong tenant or source → security review.

---

## 85. Outbound Batch Idempotency

Outbound Batch identity includes:

- tenant;
- batch type;
- business period;
- source snapshot;
- schema version.

Regenerating changed content requires a new Batch or correction version.

---

# Part XV — Uncertain Outcomes

## 86. Uncertainty Principle

The platform must represent uncertainty explicitly.

It shall not guess whether an external side effect succeeded.

---

## 87. Uncertain Outcome Causes

- timeout after request transmission;
- connection loss after provider acceptance;
- malformed success response with provider reference;
- missing callback;
- conflicting callback;
- provider status query unavailable;
- batch transfer acknowledgment missing;
- settlement mismatch.

---

## 88. Uncertain Outcome State

Use:

```text
RECONCILIATION_REQUIRED
```

or an Attempt status such as:

```text
UNKNOWN
```

---

## 89. Uncertainty Resolution

Resolution may use:

- provider status query;
- callback wait;
- provider report;
- settlement file;
- operational contact;
- manual evidence;
- reconciliation workflow.

---

## 90. No Automatic Duplicate Side Effect

While outcome is uncertain:

- do not automatically retry material side effect through another provider;
- do not issue a new provider reference;
- do not mark domain success;
- preserve all evidence;
- notify owning domain.

---

# Part XVI — Operational Overrides

## 91. Override Types

Approved overrides may include:

```text
FORCE_CONNECTOR_SUSPENSION
TEMPORARY_ROUTE_OVERRIDE
RATE_LIMIT_ADJUSTMENT
CIRCUIT_FORCE_OPEN
CIRCUIT_RELEASE
RETRY_APPROVAL
DEADLINE_EXTENSION
```

---

## 92. Mandatory Controls Cannot Be Overridden

Operational overrides cannot bypass:

- tenant isolation;
- environment isolation;
- data residency;
- Connector Version certification;
- secret validity;
- operation compatibility;
- idempotency;
- domain authorization.

---

## 93. Override Record

Canonical fields:

```text
overrideId
tenantId
overrideType
scope
reason
approvedBy
requestedBy
effectiveFrom
effectiveTo
relatedIncident
status
createdAt
```

---

## 94. Override Expiry

Temporary overrides require expiration.

Permanent configuration changes must be implemented as a new governed policy version.

---

# Part XVII — Persistence

## 95. Suggested PostgreSQL Tables

```text
integration_routing.routing_policy
integration_routing.routing_policy_version
integration_routing.routing_rule
integration_routing.routing_decision
integration_routing.routing_candidate_result
integration_resilience.timeout_policy
integration_resilience.retry_policy
integration_resilience.circuit_transition
integration_resilience.bulkhead_policy
integration_resilience.rate_limit_policy
integration_resilience.operational_override
integration_idempotency.idempotency_record
integration_idempotency.callback_deduplication
integration_idempotency.external_event_deduplication
integration_idempotency.file_deduplication
integration_routing.routing_outbox
```

---

## 96. Routing Decision Columns

Recommended columns:

```text
routing_decision_id
tenant_id
operation_id
routing_policy_version_id
routing_context_hash
selected_connector_instance_id
selected_connector_version_id
selected_mapping_binding_id
fallback_used
override_id
decision_reason_codes_json
health_snapshot_json
evaluated_at
created_at
```

---

## 97. Idempotency Columns

Recommended columns:

```text
idempotency_record_id
tenant_id
scope_type
scope_reference
operation_name
idempotency_key
request_fingerprint
status
operation_id
provider_idempotency_reference
result_reference
created_at
completed_at
expires_at
aggregate_version
```

---

## 98. Constraints

- active Routing Policy intervals shall not overlap for the same tenant, operation, execution mode, and scope unless precedence is explicit;
- Routing Policy Version is immutable after activation;
- Routing Decision is immutable;
- selected Connector Instance must appear in candidate evaluation;
- idempotency uniqueness is tenant, scope, operation, and key scoped;
- same key cannot change request fingerprint;
- completed idempotency record cannot return to in-progress;
- operational override must have owner and expiry when temporary;
- financial failover cannot be selected when original outcome is unknown;
- state transitions and outbox records commit atomically.

---

## 99. Redis Usage

Redis may support:

- rate-limit counters;
- concurrency counters;
- circuit state;
- short-lived replay cache;
- safe immutable routing cache.

PostgreSQL remains authoritative for:

- material idempotency;
- Routing Policy;
- Routing Decision;
- important circuit transitions;
- operational overrides;
- evidence.

Loss of Redis shall degrade safely without losing material duplicate protection.

---

# Part XVIII — Transaction Boundaries

## 100. Policy Activation Transaction

One local transaction may include:

- prior policy deactivation;
- new Routing Policy Version activation;
- Transition;
- Outbox event.

---

## 101. Routing Decision Transaction

A local transaction records:

- Routing Decision;
- candidate results;
- selected Connector references;
- Operation routing reference;
- Outbox event where required.

---

## 102. Idempotency Reservation Transaction

One transaction includes:

- unique key reservation;
- request fingerprint;
- Operation creation reference;
- status;
- Outbox event where required.

---

## 103. Attempt and Reliability State

Attempt start and result transitions update:

- Attempt;
- Operation;
- timeout or retry state;
- evidence reference;
- Outbox event;

inside a local transaction owned by Execution.

---

# Part XIX — APIs

## 104. Routing Policy APIs

```text
POST /api/integration-hub/v1/routing-policies
GET  /api/integration-hub/v1/routing-policies/{routingPolicyId}
POST /api/integration-hub/v1/routing-policies/{routingPolicyId}/versions
GET  /api/integration-hub/v1/routing-policy-versions/{routingPolicyVersionId}
POST /api/integration-hub/v1/routing-policy-versions/{routingPolicyVersionId}/commands/validate
POST /api/integration-hub/v1/routing-policy-versions/{routingPolicyVersionId}/commands/activate
POST /api/integration-hub/v1/routing-policy-versions/{routingPolicyVersionId}/commands/suspend
```

---

## 105. Routing Simulation API

```text
POST /api/integration-hub/v1/routing-policy-versions/{routingPolicyVersionId}/commands/simulate
```

Response includes:

- eligible candidates;
- exclusion reasons;
- selected candidate;
- health inputs;
- fallback eligibility;
- warnings.

No provider call occurs.

---

## 106. Resilience Policy APIs

```text
POST /api/integration-hub/v1/timeout-policies
POST /api/integration-hub/v1/retry-policies
POST /api/integration-hub/v1/bulkhead-policies
POST /api/integration-hub/v1/rate-limit-policies
GET  /api/integration-hub/v1/resilience-policies/{policyId}
```

---

## 107. Operational Control APIs

```text
POST /api/integration-hub/v1/connectors/{connectorInstanceId}/commands/force-open-circuit
POST /api/integration-hub/v1/connectors/{connectorInstanceId}/commands/release-circuit
POST /api/integration-hub/v1/operations/{operationId}/commands/approve-retry
POST /api/integration-hub/v1/routing-overrides
POST /api/integration-hub/v1/routing-overrides/{overrideId}/commands/revoke
```

---

## 108. Idempotency Query APIs

Material idempotency records are normally internal.

Operations may expose:

```text
GET /api/integration-hub/v1/operations/{operationId}/idempotency
```

The response excludes sensitive fingerprints or exposes only safe hashes.

---

## 109. API Requirements

All management APIs require:

- OpenAPI;
- authentication;
- authorization;
- tenant or platform scope;
- optimistic concurrency;
- idempotency for commands;
- audit;
- standard errors;
- correlation;
- safe masking.

---

# Part XX — Events

## 110. Routing Events

```text
RoutingPolicyVersionCreated
RoutingPolicyVersionValidated
RoutingPolicyVersionActivated
RoutingPolicyVersionSuspended
RoutingDecisionRecorded
RoutingFallbackSelected
RoutingNoEligibleConnectorDetected
```

---

## 111. Resilience Events

```text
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

## 112. Idempotency Events

```text
IntegrationIdempotencyReserved
IntegrationDuplicateRequestDetected
IntegrationIdempotencyConflictDetected
IntegrationCallbackDuplicateDetected
IntegrationFileDuplicateDetected
IntegrationExternalEventDuplicateDetected
```

---

## 113. Override Events

```text
RoutingOverrideCreated
RoutingOverrideActivated
RoutingOverrideExpired
RoutingOverrideRevoked
```

---

## 114. Event Restrictions

Events shall not include:

- raw canonical request;
- provider payload;
- secret;
- full request fingerprint inputs;
- unrestricted health details;
- restricted tenant data.

---

# Part XXI — Observability

## 115. Routing Metrics

```text
integration_routing_decisions_total
integration_routing_no_candidate_total
integration_routing_fallback_total
integration_routing_candidate_exclusions_total
integration_routing_duration_seconds
integration_routing_override_total
```

---

## 116. Resilience Metrics

```text
integration_retry_attempts_total
integration_retry_exhausted_total
integration_timeouts_total
integration_circuit_state
integration_circuit_transitions_total
integration_bulkhead_active
integration_bulkhead_rejections_total
integration_rate_limit_rejections_total
integration_queue_age_seconds
integration_queue_depth
```

---

## 117. Idempotency Metrics

```text
integration_idempotency_reservations_total
integration_duplicate_requests_total
integration_idempotency_conflicts_total
integration_callback_duplicates_total
integration_file_duplicates_total
integration_external_event_duplicates_total
```

---

## 118. Metric Dimensions

Useful dimensions:

- operation;
- Connector Instance;
- provider;
- status;
- error category;
- exclusion reason;
- execution mode;
- environment.

Tenant use requires cardinality governance.

---

## 119. Logs

Logs may include:

- Routing Decision ID;
- Routing Policy Version;
- selected Connector Instance;
- exclusion reason codes;
- circuit state;
- retry decision;
- idempotency status;
- Operation ID;
- correlation.

Logs shall exclude raw request content and secrets.

---

## 120. Tracing

Trace spans should include:

- idempotency reservation;
- routing evaluation;
- candidate filtering;
- candidate ranking;
- rate-limit check;
- bulkhead acquisition;
- circuit check;
- Attempt;
- retry scheduling;
- fallback evaluation;
- reconciliation trigger.

---

## 121. Alerts

Alert on:

- no eligible route;
- fallback spike;
- routing override active beyond expected duration;
- circuit open for critical operation;
- retry storm;
- idempotency conflict spike;
- Redis failure affecting runtime controls;
- queue age near deadline;
- provider quota exhaustion;
- tenant unfairness;
- Routing Policy compatibility failure.

---

# Part XXII — Operational Procedures

## 122. Routing Investigation

Operations should inspect:

- routing context;
- policy version;
- excluded candidates;
- health snapshot;
- capacity;
- rate limits;
- selected Connector Instance;
- fallback decision;
- override.

---

## 123. Circuit Incident

Runbook:

1. identify scope;
2. verify failure category;
3. inspect provider health;
4. confirm queue and deadline impact;
5. decide whether to keep open;
6. validate alternate route;
7. communicate to domains;
8. release through authorized control;
9. monitor half-open probes;
10. preserve incident evidence.

---

## 124. Retry Investigation

Inspect:

- original error;
- request certainty;
- idempotency;
- provider reference;
- attempts;
- remaining deadline;
- circuit;
- rate limit;
- retry policy;
- reconciliation need.

---

## 125. Idempotency Conflict

Investigate:

- client or partner identity;
- same key usage;
- request fingerprints;
- business resource;
- possible malicious behavior;
- duplicate user action;
- integration defect.

The original record is never overwritten.

---

## 126. Operational Safety

Operators shall not:

- force a filtered connector;
- bypass tenant scope;
- bypass data residency;
- clear material idempotency to repeat a Payment;
- close an uncertain outcome as success;
- edit Routing Decision;
- alter historical health evidence;
- extend retries beyond deadline without approved command.

---

# Part XXIII — Testing

## 127. Routing Tests

Test:

- tenant filter;
- environment filter;
- operation compatibility;
- jurisdiction;
- data residency;
- classification;
- certification;
- Mapping Binding;
- health;
- circuit;
- rate limit;
- priority;
- no candidate;
- deterministic selection;
- future effective date;
- operational override.

---

## 128. Fallback Tests

Test:

- safe pre-submission failure;
- known provider rejection;
- uncertain timeout;
- financial unknown outcome;
- alternate mapping compatibility;
- alternate data residency;
- bounded chain;
- domain policy denial;
- evidence.

---

## 129. Retry Tests

Test:

- retryable network failure;
- permanent validation error;
- provider rate limit;
- retry guidance;
- exponential backoff;
- jitter;
- deadline exhaustion;
- attempt limit;
- version pinning;
- retry storm suppression.

---

## 130. Circuit Tests

Test:

- failure threshold;
- irrelevant error exclusion;
- open behavior;
- half-open probes;
- recovery;
- force open;
- release;
- distributed-node consistency;
- Redis loss;
- telemetry.

---

## 131. Bulkhead and Rate-Limit Tests

Test:

- concurrency limit;
- queue limit;
- wait timeout;
- tenant fairness;
- reserved capacity;
- provider quota;
- burst;
- rejection behavior;
- asynchronous queueing;
- critical-operation protection.

---

## 132. Idempotency Tests

Test:

- same key and same request;
- same key and changed request;
- concurrent duplicates;
- client timeout and retry;
- provider idempotency;
- callback duplicates;
- changed callback duplicate;
- external-event replay;
- duplicate file;
- duplicate record;
- retention;
- database restart;
- Redis loss.

---

## 133. Uncertainty Tests

Test:

- timeout after transmission;
- lost provider response;
- missing callback;
- conflicting callback;
- unknown status;
- settlement mismatch;
- no automatic fallback;
- reconciliation resolution.

---

## 134. Performance Tests

Measure:

- routing throughput;
- candidate-set size;
- policy cache;
- idempotency contention;
- rate-limit counter throughput;
- circuit-state distribution;
- bulkhead saturation;
- queue age;
- retry surge;
- database unique-constraint contention.

---

## 135. Architecture Fitness Functions

Automated checks shall verify:

1. connectors do not select providers.
2. every Routing Decision references an immutable policy version.
3. mandatory filters execute before ranking.
4. tenant and environment checks cannot be overridden.
5. active selected Connector Version is certified.
6. Mapping Binding compatibility is verified.
7. fallback is bounded.
8. financial fallback is prohibited for unknown outcomes.
9. every material retry has idempotency.
10. retryable errors are explicitly classified.
11. provider calls respect timeout policy.
12. every asynchronous operation has business deadline.
13. material idempotency is authoritative in PostgreSQL.
14. Redis loss does not permit duplicate material side effects.
15. callback and file deduplication are scoped correctly.
16. same key with different fingerprint conflicts.
17. queue messages do not carry restricted payloads.
18. operational override has authorization, reason, and expiry.
19. routing and resilience events publish through outbox.
20. all management APIs have OpenAPI definitions.

---

# Part XXIV — First Policy Set

## 136. VerifyVehicle Routing Policy

Initial policy:

```text
Operation: VerifyVehicle v1
Tenant Scope: Test tenant
Environment: Local and Test
Primary Connector: Vehicle Verification Simulator
Execution Mode: SYNCHRONOUS
Fallback: None in first slice
Health Requirement: HEALTHY or approved DEGRADED
Data Residency: Local test policy
```

---

## 137. VerifyVehicle Timeout and Retry

Suggested initial policy:

```text
Connect Timeout: 1 second
Read Timeout: 3 seconds
Attempt Timeout: 4 seconds
Operation Timeout: 5 seconds
Maximum Attempts: 2
Retryable: transient connection failure, simulator temporary failure
Non-Retryable: invalid vehicle input, mapping error, permanent simulator rejection
```

These values are development baselines and shall be tuned through testing.

---

## 138. VerifyVehicle Idempotency

Key suggestion:

```text
proposal:{proposalId}:vehicle:{riskItemId}:verification:{declaredVersion}
```

Fingerprint includes:

- Tenant ID;
- Operation Version;
- vehicle identifier;
- registration reference;
- declared vehicle attributes;
- jurisdiction;
- Proposal Version.

---

## 139. Payment Policy

Initial principles:

- primary provider is tenant-scoped;
- amount and currency are mandatory;
- provider idempotency reference is preserved;
- timeout after possible submission becomes uncertain;
- uncertain outcome enters reconciliation;
- no automatic alternate provider;
- callback duplicate has no duplicate effect;
- retry uses original Connector and Mapping Versions unless approved migration exists.

---

## 140. Callback Deduplication Policy

Initial key:

```text
connectorInstanceId + providerEventId + callbackType
```

Changed payload under the same key enters quarantine.

---

## 141. File Deduplication Policy

Initial key:

```text
tenantId + connectorInstanceId + batchType + fileHash
```

Provider Batch Reference is also preserved and checked for changed-content conflicts.

---

## 142. First Policy Acceptance Criteria

- VerifyVehicle route resolves deterministically;
- no ineligible Connector Instance can be selected;
- timeout and retry policies are versioned;
- duplicate request executes provider once;
- client retry returns existing status or result;
- circuit opens under simulator failure threshold;
- rate and concurrency limits are observable;
- Payment unknown outcome does not fail over;
- callback changed duplicate quarantines;
- duplicate file does not reprocess records;
- routing and idempotency evidence is queryable;
- architecture fitness functions pass.

---

# Part XXV — Migration and Coexistence

## 143. Existing Routing Inventory

Inventory:

- direct provider client;
- caller;
- provider-selection logic;
- environment logic;
- tenant configuration;
- timeout;
- retry;
- rate limit;
- circuit behavior;
- duplicate handling;
- fallback behavior;
- operational overrides;
- known incidents.

---

## 144. Migration Pattern

1. define Routing Policy;
2. create Connector Instances;
3. define mandatory filters;
4. define Mapping Bindings;
5. define timeout and retry;
6. define idempotency;
7. simulate routing;
8. shadow current provider selection;
9. activate one tenant;
10. monitor;
11. disable hidden direct selection;
12. enforce architecture rule.

---

## 145. Idempotency Migration

When legacy operations lack stable idempotency:

- define business-resource-derived keys;
- import open provider references;
- preserve legacy request identifiers;
- avoid replay during cutover;
- reconcile active operations;
- retain legacy duplicate evidence.

---

## 146. Coexistence

During coexistence:

- one path is authoritative for new Operations;
- routing evidence identifies legacy or Hub path;
- provider idempotency is shared where possible;
- callbacks deduplicate across paths;
- uncertain legacy operations reconcile before new provider attempts.

---

# Part XXVI — Risks and Trade-Offs

## 147. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-RRI-001 | hidden provider selection remains | inconsistent routing | explicit policies and tests |
| INTHUB-RRI-002 | ranking overrides compliance filters | security or residency breach | mandatory filter phase |
| INTHUB-RRI-003 | stale health treated as healthy | failed routing | stale-health policy |
| INTHUB-RRI-004 | retry duplicates side effects | financial or legal loss | idempotency |
| INTHUB-RRI-005 | automatic fallback after uncertain outcome | duplicate action | reconciliation first |
| INTHUB-RRI-006 | one provider consumes all resources | platform degradation | bulkheads |
| INTHUB-RRI-007 | rate limits are not tenant-fair | noisy-neighbor impact | sub-quotas |
| INTHUB-RRI-008 | Redis becomes sole duplicate guard | duplicate material operations | PostgreSQL authority |
| INTHUB-RRI-009 | idempotency key reused with changed request | incorrect replay | fingerprint conflict |
| INTHUB-RRI-010 | override bypasses mandatory controls | security breach | non-overridable filters |
| INTHUB-RRI-011 | retries outlive business deadline | stale external action | deadline checks |
| INTHUB-RRI-012 | policy system overbuilt before first slice | delivery delay | fixed-priority initial model |

---

## 148. Trade-Offs

### 148.1 Deterministic Priority versus Adaptive Routing

Deterministic priority is easier to audit and test.

Adaptive cost or latency routing may be added later under governance.

### 148.2 Strict Filtering versus Availability

Strict residency, certification, and security filters may reduce available providers.

They are mandatory safety controls.

### 148.3 PostgreSQL Idempotency versus Throughput

PostgreSQL provides strong material guarantees.

Redis may accelerate non-authoritative checks but cannot replace durable uniqueness.

### 148.4 Conservative Retry versus Fast Recovery

Conservative retry reduces duplicate risk.

It may increase manual reconciliation for ambiguous providers.

### 148.5 Tenant Fairness versus Maximum Provider Utilization

Fairness protects tenants.

It may leave temporary capacity unused when allocation is reserved.

---

# Part XXVII — Confirmed Decisions

## 149. Architecture Decisions

This document confirms:

1. Routing Policies and Versions are explicit and immutable after activation.
2. mandatory filtering precedes candidate ranking.
3. routing is tenant-, environment-, jurisdiction-, classification-, and residency-aware.
4. selected connectors must be certified and mapping-compatible.
5. Routing Decisions preserve candidates, exclusions, health, and selected versions.
6. fallback is distinct from retry and reconciliation.
7. automatic fallback is prohibited when prior provider outcome is uncertain.
8. timeout policies distinguish connection, Attempt, callback, polling, Operation, and business deadlines.
9. retries are bounded, classified, idempotent, and deadline-aware.
10. circuit breakers, bulkheads, rate limits, and backpressure are first-class.
11. material idempotency is authoritative in PostgreSQL.
12. Redis may support runtime counters and caches but not sole material duplicate protection.
13. callback, event, file, record, command, and outbound Batch deduplication are explicitly modeled.
14. same key with a different fingerprint returns conflict.
15. uncertain outcomes enter reconciliation rather than guessed success or duplicate execution.
16. operational overrides cannot bypass mandatory safety controls.
17. Kafka and transactional outbox publish routing and reliability events.
18. OpenAPI governs routing and operations APIs.
19. the first policies cover VerifyVehicle, Payment, callbacks, and files.
20. the next document is `integration-hub/09-security-secrets-and-tenant-isolation.md`.

---

# Part XXVIII — Review and Approval

## 150. Review Questions

1. Are Routing Policy and Decision models complete?
2. Are mandatory filters sufficiently strict?
3. Is health-aware routing safe and auditable?
4. Are fallback and failover controls strong enough?
5. Are timeout types and budgets clear?
6. Are retry classifications complete?
7. Are circuit, bulkhead, rate-limit, and backpressure scopes practical?
8. Is material idempotency sufficiently durable?
9. Are callback, event, and file duplicates handled correctly?
10. Are uncertain outcomes represented safely?
11. Are operational overrides constrained?
12. Are persistence and Redis responsibilities clear?
13. Are APIs, events, and observability sufficient?
14. Are first motor and Payment policies appropriate?
15. Can security and tenant architecture proceed from this design?

---

## 151. Approval Criteria

This document may move from `Draft` to `Review` when:

- routing principles;
- policy model;
- candidate evaluation;
- fallback;
- timeout;
- retry;
- circuit breakers;
- bulkheads;
- rate limits;
- backpressure;
- idempotency;
- callback deduplication;
- event deduplication;
- file deduplication;
- uncertainty;
- overrides;
- persistence;
- APIs;
- events;
- observability;
- operations;
- testing;
- first policies;
- migration;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Reliability Architecture Lead approves;
- Connector Platform Lead approves;
- Security Architect approves;
- Workflow Architect approves;
- API and Event Architects approve;
- Operations Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 152. References

### 152.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`
- `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
- `integration-hub/07-outbound-integration-orchestration.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 152.2 Technology References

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

### 152.3 Architecture Reference Areas

- policy-based routing;
- resilience patterns;
- circuit breakers;
- bulkheads;
- rate limiting;
- backpressure;
- idempotency;
- duplicate detection;
- uncertain outcomes;
- multi-tenant provider routing.
