# Integration Principles
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the integration principles, interaction models, contract standards, ownership boundaries, runtime controls, and governance requirements for the Metadata-Driven Enterprise Digital Platform.

Integration is a first-class platform capability.

It connects:

- user experiences;
- Product Studio;
- platform services;
- Insurance Core;
- future domain services;
- external partners;
- legacy systems;
- regulatory services;
- payment providers;
- document providers;
- notification providers;
- analytics platforms;
- artificial-intelligence providers.

The platform shall support integration without allowing integration technology to become the owner of business meaning.

This document establishes:

- REST as the only synchronous service protocol;
- OpenAPI as the synchronous contract standard;
- Kafka as the primary durable event backbone;
- optional RabbitMQ usage where justified;
- Integration Hub boundaries;
- connector architecture;
- mapping and transformation;
- API and event ownership;
- request and event correlation;
- tenant context propagation;
- idempotency;
- timeout, retry, and circuit-breaker policies;
- event delivery semantics;
- transactional outbox;
- dead-letter handling;
- replay;
- external-system isolation;
- Temporal integration;
- security;
- observability;
- testing;
- deployment;
- compatibility;
- integration governance;
- prohibited anti-patterns.

---

## 2. Relationship to Other Foundation Documents

This document is governed by:

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- [`09-metadata-driven-platform-principles.md`](./09-metadata-driven-platform-principles.md)
- [`10-multi-tenancy-principles.md`](./10-multi-tenancy-principles.md)
- [`11-security-principles.md`](./11-security-principles.md)

The architecture principles require REST for all synchronous service communication, governed Kafka events for durable asynchronous facts, and explicit integration ownership.

The domain and platform boundary document requires Integration Hub to perform mediation and adaptation without owning domain invariants.

The multi-tenancy and security documents require tenant context, identity, authorization, and audit to remain intact across every interaction.

This document provides the complete integration doctrine for platform, domain, and external-system communication.

---

## 3. Integration Objectives

The integration architecture shall provide:

- clear ownership;
- stable contracts;
- loose coupling;
- safe evolution;
- reliable delivery;
- tenant isolation;
- security;
- observability;
- replay where appropriate;
- controlled external adaptation;
- predictable failure handling;
- independent domain evolution;
- partner onboarding;
- long-term maintainability.

The architecture shall avoid:

- direct database integration;
- deep synchronous dependency chains;
- hidden business logic in middleware;
- unowned APIs;
- unversioned events;
- uncontrolled retries;
- tenant loss;
- opaque mappings;
- external models leaking into domain models;
- shared credentials;
- manual production fixes without audit.

---

## 4. Integration Interaction Styles

The platform supports four primary interaction styles.

### 4.1 Synchronous Request and Response

Use REST when the caller requires an immediate response.

Examples:

- retrieve a policy;
- validate a request;
- submit a command;
- evaluate a rule;
- resolve metadata;
- request a document-render job.

### 4.2 Asynchronous Event Publication

Use Kafka when a service publishes a fact that has already occurred.

Examples:

- `PolicyIssued`;
- `EndorsementRequested`;
- `MetadataArtifactPublished`;
- `TenantProvisioned`;
- `DocumentRendered`.

### 4.3 Durable Process Coordination

Use Temporal when a process:

- spans multiple services;
- lasts beyond one request;
- includes retries;
- includes timers;
- includes human actions;
- includes compensation;
- requires durable state.

### 4.4 Scheduled or Batch Interaction

Use scheduling and batch capabilities for:

- recurring reports;
- reconciliation;
- data retention;
- controlled imports;
- periodic integration jobs.

A scheduled job shall still use service-owned REST APIs or governed events.

---

## 5. Interaction Selection Model

```mermaid
flowchart TD
    Start["Integration Need"]
    Immediate{"Immediate response required?"}
    Durable{"Long-running or multi-step?"}
    Fact{"Publishing a completed fact?"}
    Queue{"Point-to-point queue semantics required?"}
    REST["Use REST"]
    Temporal["Use Temporal Coordination"]
    Kafka["Use Kafka Event"]
    Rabbit["Consider RabbitMQ by ADR"]
    Batch["Use Scheduler or Batch"]

    Start --> Immediate
    Immediate -- Yes --> Durable
    Durable -- No --> REST
    Durable -- Yes --> Temporal
    Immediate -- No --> Fact
    Fact -- Yes --> Kafka
    Fact -- No --> Queue
    Queue -- Yes --> Rabbit
    Queue -- No --> Batch
```

The decision shall consider:

- consistency requirements;
- response-time expectations;
- failure behavior;
- caller coupling;
- replay;
- ordering;
- idempotency;
- ownership;
- operational support.

---

# Part I — Synchronous Integration

---

## 6. REST-Only Synchronous Communication

### 6.1 Normative Statement

All internal and external synchronous service communication SHALL use REST.

Every synchronous contract SHALL be described through OpenAPI.

### 6.2 Rationale

A single synchronous protocol reduces:

- tooling diversity;
- runtime complexity;
- developer learning cost;
- security-policy variation;
- observability differences;
- client-library fragmentation;
- contract-governance complexity.

### 6.3 REST Scope

REST applies to:

- browser-to-service communication;
- service-to-service communication;
- partner APIs;
- administration APIs;
- runtime-engine APIs;
- workflow Activity calls;
- AI tool APIs;
- integration connector calls into domain services.

### 6.4 External Non-REST Protocols

External systems may use other protocols.

Those protocols shall be adapted inside Integration Hub connectors.

Domain and platform services shall remain REST-based.

---

## 7. REST Resource Design

REST APIs shall model resources, commands, and operations clearly.

### 7.1 Resource Examples

```http
GET /api/v1/policies/{policyId}
POST /api/v1/endorsements
GET /api/v1/endorsements/{endorsementId}
POST /api/v1/endorsements/{endorsementId}/approve
POST /api/v1/rules/evaluations
POST /api/v1/documents/render-jobs
```

### 7.2 Command Endpoints

Explicit command endpoints are acceptable when a domain action does not map naturally to basic resource creation or update.

Command endpoints shall:

- use domain language;
- validate state;
- be idempotent where needed;
- return clear status;
- produce audit evidence.

### 7.3 Query Endpoints

Query endpoints shall:

- enforce authorization;
- enforce tenant scope;
- support pagination;
- limit filters;
- avoid unbounded result sets;
- define sorting;
- avoid exposing persistence entities directly.

---

## 8. OpenAPI Governance

Every REST API shall define:

- title;
- owner;
- version;
- base path;
- resources;
- operations;
- request schemas;
- response schemas;
- errors;
- authentication;
- authorization expectations;
- tenant behavior;
- idempotency;
- pagination;
- examples;
- deprecation;
- support window.

### 8.1 Contract-First Design

Contract-first design is the default.

Implementation may begin after:

- ownership is assigned;
- resource semantics are agreed;
- OpenAPI review passes;
- security requirements are defined;
- compatibility policy is understood.

### 8.2 Generated Clients

Generated clients may be used.

Generated clients shall not hide:

- timeouts;
- retries;
- authentication;
- tenant context;
- error handling;
- observability.

---

## 9. Standard REST Headers

Internal REST interactions should use governed headers for:

- correlation ID;
- trace context;
- idempotency key;
- tenant context;
- acting identity;
- request timestamp where required;
- client version.

External clients shall not be trusted to establish protected internal context.

The API Gateway shall remove, replace, or validate protected headers.

---

## 10. Standard Error Model

Every REST API shall use a consistent error structure.

```json
{
  "type": "https://errors.example.com/business-rule-failed",
  "title": "Business rule validation failed",
  "status": 422,
  "code": "ENDORSEMENT_NOT_ALLOWED",
  "detail": "The requested change is not allowed for the current policy state.",
  "correlationId": "7b85b6a3-4c90-4a0c-a708-48727ba9407a",
  "errors": [
    {
      "path": "requestedEffectiveDate",
      "code": "DATE_OUTSIDE_ALLOWED_WINDOW",
      "message": "The effective date is outside the allowed window."
    }
  ]
}
```

### 10.1 Error Categories

- validation error;
- authentication error;
- authorization error;
- tenant-context error;
- resource not found;
- conflict;
- business-rule failure;
- dependency failure;
- rate limit;
- internal error.

### 10.2 Error Security

Errors shall not expose:

- stack traces;
- database details;
- internal hostnames;
- secrets;
- another tenant’s resource existence;
- external provider credentials.

---

## 11. Idempotency for REST Commands

A command that may be retried shall support idempotency.

### 11.1 Idempotency Key

The caller may provide an idempotency key.

The owning service shall bind the key to:

- tenant;
- operation;
- caller;
- normalized request;
- result;
- expiration.

### 11.2 Duplicate Behavior

A duplicate request shall:

- return the original result where safe;
- reject conflicting payload reuse;
- avoid duplicate business effects;
- produce observability data.

### 11.3 Idempotent Command Examples

- create endorsement;
- apply billing adjustment;
- start document job;
- request notification;
- start workflow;
- register external transaction.

---

## 12. Synchronous Timeout Policy

Every outbound REST call shall define a timeout.

### 12.1 Timeout Types

- connection timeout;
- request timeout;
- read timeout;
- total operation deadline.

### 12.2 Timeout Principles

- timeouts shall be shorter than caller deadlines;
- downstream timeouts shall fit within the upstream budget;
- no call shall wait indefinitely;
- timeout errors shall be observable;
- long-running work shall return an accepted result and continue asynchronously.

### 12.3 Timeout Budget Example

```mermaid
flowchart LR
    Client["Client Deadline: 2 seconds"]
    Gateway["Gateway Budget: 1.8 seconds"]
    ServiceA["Service A Budget: 1.4 seconds"]
    ServiceB["Service B Budget: 700 ms"]
    Store["Database Budget: 300 ms"]

    Client --> Gateway --> ServiceA --> ServiceB --> Store
```

Deep synchronous chains reduce usable timeout budgets and should be avoided.

---

## 13. Retry Policy

Retries shall be explicit and bounded.

### 13.1 Retryable Conditions

Potentially retryable:

- connection reset;
- temporary unavailability;
- timeout where idempotency exists;
- rate limit with approved delay;
- transient provider failure.

### 13.2 Non-Retryable Conditions

Normally not retryable:

- validation error;
- authorization error;
- tenant-context error;
- business-rule rejection;
- unsupported version;
- malformed request.

### 13.3 Retry Controls

- maximum attempts;
- exponential backoff;
- jitter;
- deadline;
- idempotency;
- error classification;
- metrics;
- circuit breaker.

Retry shall not multiply across every layer without coordination.

---

## 14. Circuit Breakers and Bulkheads

Resilience4j shall be used where appropriate for:

- circuit breakers;
- retries;
- time limits;
- bulkheads;
- rate limits.

### 14.1 Circuit Breaker Purpose

A circuit breaker protects:

- caller resources;
- downstream services;
- external providers;
- shared thread pools;
- connection pools.

### 14.2 Bulkhead Purpose

Bulkheads prevent one dependency or tenant from exhausting all resources.

Bulkheads may be defined by:

- connector;
- provider;
- tenant tier;
- operation type;
- task queue.

---

## 15. Synchronous Chain Limits

The architecture should avoid long request chains.

A synchronous request shall not traverse multiple services merely to retrieve data that could be:

- owned locally;
- replicated through events;
- cached;
- precomputed;
- coordinated asynchronously.

### 15.1 Review Trigger

A chain of more than three runtime service calls requires explicit review.

The review shall examine:

- latency;
- availability multiplication;
- timeout budget;
- failure propagation;
- ownership;
- alternative event or workflow patterns.

---

# Part II — Event-Driven Integration

---

## 16. Kafka as Primary Event Backbone

Kafka SHALL be the primary platform mechanism for durable asynchronous events.

Kafka is appropriate for:

- domain events exposed as integration events;
- platform lifecycle events;
- read-model updates;
- search indexing;
- reporting feeds;
- audit feeds;
- external event distribution through adapters;
- integration reactions;
- process triggers where semantics are event-based.

Kafka shall not replace REST when an immediate authoritative response is required.

---

## 17. Event Definition

An event represents a fact that has occurred.

### 17.1 Event Naming

Event names shall use past-tense business or platform facts.

Examples:

- `PolicyIssued`;
- `EndorsementCompleted`;
- `BillingAdjustmentApplied`;
- `MetadataArtifactPublished`;
- `TenantSuspended`.

### 17.2 Command-Like Events

Events shall not disguise commands.

Avoid names such as:

- `IssuePolicy`;
- `ApplyBillingAdjustment`;
- `SendNotificationNow`.

A command has an intended recipient and desired action.

An event describes a completed fact.

---

## 18. Event Envelope

Every governed event shall use a standard envelope.

```json
{
  "eventId": "01J2QG2W6M7K1RVG4D9D2Q6P8S",
  "eventType": "PolicyIssued",
  "eventVersion": "1.0",
  "source": "insurance-policy-service",
  "subject": "policy/2dd7b219-8cd7-4dce-9417-f92ab39fd11e",
  "tenantId": "f2e63a09-75f4-4b0c-99bd-84888ce68061",
  "occurredAt": "2026-07-21T12:00:00Z",
  "correlationId": "78d6b844-9057-4dc3-97f0-f992640379ab",
  "causationId": "6dd23cef-86aa-4c75-8cb8-7ce4c01777bd",
  "traceId": "0af7651916cd43dd8448eb211c80319c",
  "dataClassification": "confidential",
  "schemaRef": "insurance.policy.PolicyIssued.v1",
  "data": {}
}
```

### 18.1 Required Envelope Fields

- event ID;
- event type;
- event version;
- source;
- subject;
- tenant ID where tenant-scoped;
- occurrence timestamp;
- correlation ID;
- causation ID;
- schema reference;
- data classification;
- payload.

---

## 19. Event Ownership

Every event shall have one authoritative producer.

The producer owns:

- semantic meaning;
- schema;
- versioning;
- publication;
- compatibility;
- retention recommendation;
- documentation;
- deprecation.

Consumers do not control producer internals.

Consumers may request changes through contract governance.

---

## 20. Event Schema Governance

Event schemas shall be:

- registered;
- versioned;
- documented;
- compatibility-checked;
- owned;
- testable.

### 20.1 Compatibility

Backward-compatible evolution should prefer:

- adding optional fields;
- adding new event types;
- preserving existing meaning;
- retaining default behavior.

Breaking semantic changes require a new event version.

### 20.2 Semantic Compatibility

A schema may remain structurally valid while its meaning changes.

Semantic changes shall be reviewed explicitly.

---

## 21. Event Payload Design

Event payloads shall contain enough information for intended consumers without becoming full database snapshots.

### 21.1 Payload Principles

- minimize sensitive data;
- use stable business identifiers;
- include important state needed by consumers;
- avoid internal persistence fields;
- avoid provider-specific structures;
- include exact domain version where relevant;
- avoid forcing every consumer to call back synchronously.

### 21.2 Event Notification versus Event-Carried State

Two styles may be used:

- notification event with minimal reference;
- event-carried state with required consumer data.

The choice shall balance:

- coupling;
- privacy;
- synchronous callback load;
- replay usefulness;
- payload stability.

---

## 22. Delivery Semantics

Kafka consumers shall assume at-least-once delivery.

Therefore:

- duplicates are possible;
- consumers shall be idempotent;
- order is limited to partition scope;
- processing may be delayed;
- replay is possible.

The platform shall not claim exactly-once business effects without domain-level idempotency.

---

## 23. Partitioning and Ordering

Partition keys shall be chosen according to required ordering.

Possible keys:

- aggregate ID;
- tenant and aggregate ID;
- workflow business key;
- external transaction ID.

### 23.1 Ordering Principle

Ordering is guaranteed only within one partition.

Consumers shall not assume global ordering.

### 23.2 Hot Partition Risk

A large tenant or aggregate may create a hot partition.

Partition strategies shall consider:

- volume;
- ordering;
- tenant isolation;
- consumer scale;
- replay.

---

## 24. Transactional Outbox

Domain and platform services that persist state and publish events should use a transactional outbox.

### 24.1 Purpose

The outbox prevents the inconsistent state where:

- database commit succeeds;
- event publication fails.

### 24.2 Pattern

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Service
    participant DB as Service Database
    participant Publisher as Outbox Publisher
    participant Kafka

    Client->>Service: REST command
    Service->>DB: Begin transaction
    Service->>DB: Persist domain state
    Service->>DB: Persist outbox event
    Service->>DB: Commit transaction
    Service-->>Client: Command result
    Publisher->>DB: Read unpublished outbox entries
    Publisher->>Kafka: Publish event
    Kafka-->>Publisher: Acknowledge
    Publisher->>DB: Mark outbox entry published
```

### 24.3 Outbox Requirements

- event ID generated once;
- tenant context preserved;
- retry;
- publication status;
- metrics;
- retention;
- cleanup;
- duplicate-safe publication.

---

## 25. Consumer Idempotency

Consumers shall prevent duplicate business effects.

### 25.1 Techniques

- processed-event table;
- unique event ID constraint;
- aggregate state transition validation;
- idempotency key;
- natural business key;
- deduplication cache with durable fallback.

### 25.2 Idempotency Scope

Idempotency shall include:

- tenant;
- consumer;
- event ID;
- business effect.

---

## 26. Dead-Letter Handling

Messages that cannot be processed after approved retries shall be moved or recorded for controlled handling.

### 26.1 Dead-Letter Record

Shall include:

- original event;
- tenant;
- consumer;
- failure classification;
- attempt count;
- first and last failure time;
- correlation;
- trace;
- remediation status.

### 26.2 Dead-Letter Operations

- inspect;
- classify;
- correct dependency or data;
- replay;
- discard with approval where allowed;
- audit.

Dead-letter queues shall not become permanent unowned storage.

---

## 27. Replay

Replay is a governed operation.

### 27.1 Replay Use Cases

- rebuild search index;
- rebuild reporting read model;
- recover failed consumer;
- apply corrected consumer logic;
- restore integration projection.

### 27.2 Replay Controls

- authorization;
- tenant scope;
- topic and offset range;
- consumer isolation;
- duplicate-effect protection;
- rate controls;
- correlation;
- audit;
- completion validation.

---

# Part III — Optional RabbitMQ Usage

---

## 28. RabbitMQ Boundary

RabbitMQ MAY be used when point-to-point queue semantics are materially better suited than Kafka.

Possible use cases:

- short-lived work distribution;
- command queueing;
- per-message acknowledgement;
- specialized routing;
- controlled provider integration.

### 28.1 Adoption Requirements

RabbitMQ requires an ADR that explains:

- why Kafka is insufficient;
- queue ownership;
- delivery semantics;
- retry;
- dead-letter handling;
- tenancy;
- security;
- operations;
- backup and recovery;
- monitoring.

### 28.2 Technology Proliferation

RabbitMQ shall not be introduced merely because a team is familiar with it.

The default remains Kafka for durable event integration.

---

# Part IV — Integration Hub

---

## 29. Integration Hub Responsibilities

Integration Hub provides governed integration capabilities.

### 29.1 Responsibilities

- API exposure support;
- API consumption;
- connector lifecycle;
- protocol adaptation;
- routing;
- mapping;
- transformation;
- external authentication;
- external credential references;
- retries;
- circuit breakers;
- rate limits;
- partner-specific error normalization;
- integration monitoring;
- replay;
- external event adaptation;
- API registry;
- connector registry.

### 29.2 Non-Responsibilities

Integration Hub shall not own:

- policy invariants;
- underwriting decisions;
- claims decisions;
- billing state;
- endorsement state;
- business approval;
- authoritative domain lifecycle.

---

## 30. Integration Hub Architecture

```mermaid
flowchart LR
    External["External Partner or Legacy System"]
    Gateway["External API Boundary"]
    Connector["Connector"]
    Transform["Mapping and Transformation Runtime"]
    Policy["Integration Policy"]
    DomainAPI["Domain REST API"]
    Kafka["Kafka"]
    Monitor["Integration Monitoring"]

    External --> Gateway
    Gateway --> Connector
    Connector --> Transform
    Transform --> Policy
    Policy --> DomainAPI
    DomainAPI --> Kafka
    Kafka --> Connector
    Connector --> External

    Connector --> Monitor
    Transform --> Monitor
    Policy --> Monitor
```

---

## 31. Connector Model

A connector isolates one external system or protocol family.

### 31.1 Connector Responsibilities

- external protocol;
- authentication;
- endpoint configuration;
- request construction;
- response parsing;
- error normalization;
- timeout;
- retry;
- circuit breaker;
- provider throttling;
- health;
- telemetry;
- tenant endpoint selection.

### 31.2 Connector Registration

Every connector shall define:

- connector ID;
- owner;
- provider;
- supported operations;
- configuration schema;
- secret references;
- version;
- timeout policy;
- retry policy;
- tenant behavior;
- health check;
- test harness;
- deprecation.

### 31.3 Connector Non-Responsibilities

A connector shall not:

- enforce domain invariants;
- own domain aggregates;
- persist domain truth;
- decide approval;
- expose vendor objects to domain code.

---

## 32. Anti-Corruption Layer

An anti-corruption layer protects the domain model from external semantics.

### 32.1 Responsibilities

- translate identifiers;
- translate status;
- translate units;
- translate errors;
- normalize dates;
- map reference data;
- validate external payloads;
- isolate provider versions;
- preserve domain language.

### 32.2 Example

```mermaid
flowchart LR
    Provider["Provider Model"]
    Connector["Provider Connector"]
    ACL["Anti-Corruption Layer"]
    Canonical["Integration Contract"]
    Domain["Domain Model"]

    Provider --> Connector --> ACL --> Canonical --> Domain
```

A canonical integration contract may be used only when it represents stable shared integration meaning.

It shall not become a universal enterprise domain model.

---

# Part V — Mapping and Transformation

---

## 33. Mapping Ownership

Mapping ownership shall be explicit.

| Mapping Concern | Owner |
|---|---|
| External source schema | External partner or connector owner |
| Target domain contract | Domain service owner |
| Technical transformation | Integration team |
| Business meaning | Domain owner |
| Reference-data translation | Domain and integration owners |
| Mapping runtime | Integration Platform Team |
| Mapping metadata lifecycle | Metadata Platform and Integration Team |

---

## 34. Mapping Metadata

Mapping metadata may define:

- source schema;
- target schema;
- field mappings;
- constants;
- defaults;
- transformations;
- lookups;
- conditions;
- error policy;
- test cases;
- version;
- effective date.

### 34.1 Mapping Restrictions

Mapping metadata shall not:

- approve a business transaction;
- create domain state directly;
- contain arbitrary network calls;
- query domain databases;
- embed secrets;
- bypass target API validation.

---

## 35. Transformation Safety

Transformation runtimes shall enforce:

- input size limits;
- output size limits;
- execution timeout;
- recursion limits;
- allowlisted functions;
- no unrestricted code;
- no file access;
- no direct network access;
- tenant-aware lookup;
- traceability.

---

## 36. Schema Validation

Incoming and outgoing payloads shall be validated.

Validation shall include:

- structure;
- type;
- required fields;
- length;
- format;
- reference values;
- tenant context;
- version;
- business contract constraints.

Domain services still enforce domain invariants.

---

# Part VI — Temporal and Integration

---

## 37. Temporal Coordination

Temporal coordinates long-running integrations when:

- external responses are delayed;
- provider calls require retry;
- human approval is involved;
- multiple domain services participate;
- compensation is required;
- effective dates are future-dated.

### 37.1 Activity Boundary

External calls shall occur in Temporal Activities.

Activities shall define:

- timeout;
- retry;
- error classification;
- idempotency;
- tenant context;
- correlation;
- compensation;
- observability.

### 37.2 Domain Authority

Temporal shall call authenticated REST APIs of owning services.

Temporal workers shall not write domain databases directly.

---

## 38. Endorsement Integration Example

```mermaid
sequenceDiagram
    autonumber
    participant Workflow as Temporal Workflow
    participant Policy as Policy Service
    participant Billing as Billing Service
    participant Hub as Integration Hub
    participant Provider as External Provider
    participant Document as Document Service
    participant Notification as Notification Service

    Workflow->>Policy: Validate policy change
    Policy-->>Workflow: Validated impact
    Workflow->>Billing: Apply idempotent adjustment
    Billing-->>Workflow: Adjustment reference
    Workflow->>Hub: Execute external update
    Hub->>Provider: Provider-specific request
    Provider-->>Hub: Provider response
    Hub-->>Workflow: Normalized result
    Workflow->>Policy: Activate policy version
    Policy-->>Workflow: New version reference
    Workflow->>Document: Render endorsement documents
    Document-->>Workflow: Document references
    Workflow->>Notification: Notify parties
```

---

# Part VII — Multi-Tenancy

---

## 39. Tenant Context in REST

Tenant context shall be:

- established at a trusted boundary;
- propagated to internal REST calls;
- validated by every service;
- included in idempotency scope;
- included in logs and traces where permitted.

A public client-provided tenant header shall not be trusted without authorization.

---

## 40. Tenant Context in Kafka

Every tenant-scoped event shall include tenant ID.

Consumers shall:

- validate tenant ID;
- preserve tenant scope;
- use tenant-aware idempotency;
- use tenant-aware dead-letter handling;
- prevent cross-tenant aggregation unless authorized.

---

## 41. Tenant Context in Connectors

Connector configuration may vary by tenant.

Examples:

- endpoint;
- provider account;
- certificate;
- rate limit;
- mapping version;
- sender identity;
- partner identifier.

Connector secrets shall be referenced, not embedded.

---

## 42. Tenant-Specific Integration Isolation

Isolation options include:

- shared connector with tenant configuration;
- separate connector instance;
- dedicated queue or topic;
- dedicated provider account;
- dedicated network path;
- dedicated Integration Hub deployment.

The selected model shall reflect tenant isolation tier and contractual requirements.

---

# Part VIII — Security

---

## 43. Integration Authentication

Integration endpoints shall authenticate:

- human users;
- services;
- partners;
- connectors;
- event producers;
- event consumers.

### 43.1 External Authentication

May include:

- OAuth 2.0;
- signed tokens;
- certificates;
- approved API keys;
- provider-specific authentication through connectors.

### 43.2 Internal Authentication

Internal REST calls shall use service identity and, where applicable, acting-user context.

---

## 44. Integration Authorization

Authorization shall cover:

- API operation;
- topic production;
- topic consumption;
- connector operation;
- tenant scope;
- replay;
- dead-letter access;
- mapping publication;
- partner configuration;
- secret reference.

---

## 45. Data Protection

Integration payloads shall be classified.

Controls may include:

- encryption in transit;
- field masking;
- tokenization;
- payload minimization;
- retention limits;
- secure dead-letter storage;
- export restrictions;
- tenant-specific keys.

Sensitive payloads shall not be copied into logs.

---

## 46. Credential Management

External credentials shall be:

- stored in approved secret management;
- scoped;
- rotated;
- audited;
- tenant-bound where applicable;
- inaccessible to ordinary designers;
- absent from mapping metadata;
- absent from logs.

---

# Part IX — Observability

---

## 47. Correlation

Every integration shall preserve:

- correlation ID;
- trace ID;
- tenant ID;
- caller identity;
- service identity;
- workflow ID where relevant;
- event ID where relevant;
- external transaction ID where relevant.

---

## 48. REST Metrics

- request count;
- success rate;
- error rate;
- latency;
- timeout;
- retry;
- circuit-breaker state;
- rate-limit count;
- authorization denial;
- idempotency conflict.

---

## 49. Kafka Metrics

- producer success and failure;
- consumer lag;
- processing latency;
- retry count;
- dead-letter count;
- schema failure;
- duplicate detection;
- replay activity;
- partition imbalance.

---

## 50. Connector Metrics

- provider latency;
- provider error rate;
- timeout;
- retry;
- circuit-breaker state;
- authentication failure;
- mapping failure;
- tenant usage;
- quota usage;
- external transaction status.

---

## 51. Integration Audit

Audit shall cover:

- partner registration;
- credential reference changes;
- connector configuration;
- mapping publication;
- replay;
- dead-letter action;
- external data export;
- integration support actions;
- endpoint changes;
- rate-limit changes.

---

# Part X — Testing

---

## 52. REST Contract Testing

Tests shall verify:

- OpenAPI validity;
- request and response conformance;
- backward compatibility;
- authentication;
- authorization;
- tenant scope;
- error model;
- idempotency;
- timeout behavior;
- pagination.

---

## 53. Event Contract Testing

Tests shall verify:

- schema validity;
- compatibility;
- tenant field;
- event semantics;
- producer ownership;
- consumer handling;
- duplicate delivery;
- ordering assumptions;
- replay.

---

## 54. Connector Testing

Every connector shall support:

- unit tests;
- provider contract tests;
- sandbox tests;
- authentication tests;
- timeout tests;
- retry tests;
- circuit-breaker tests;
- mapping tests;
- tenant-isolation tests;
- malformed-response tests;
- rate-limit tests.

---

## 55. Integration Test Environments

Test environments should provide:

- provider sandboxes;
- mock servers;
- Kafka test topics;
- Testcontainers;
- isolated tenant data;
- synthetic credentials;
- replay-safe datasets;
- Temporal test environment where workflows participate.

---

## 56. Failure Testing

Failure scenarios shall include:

- provider timeout;
- provider partial response;
- malformed payload;
- authentication failure;
- Kafka redelivery;
- consumer crash;
- database unavailable;
- mapping incompatible;
- tenant mismatch;
- dead-letter replay;
- Temporal Activity retry.

---

# Part XI — Deployment and Operations

---

## 57. Docker Packaging

Integration components shall be packaged as Docker images.

Examples:

- API Gateway;
- Integration Hub runtime;
- connector services;
- mapping runtime;
- Kafka producers and consumers;
- registry services;
- monitoring components.

---

## 58. Docker Compose Baseline

Docker Compose shall define:

- service dependencies;
- health checks;
- networks;
- volumes;
- configuration;
- secret injection;
- Kafka;
- optional RabbitMQ;
- connector profiles;
- integration test profiles;
- observability.

### 58.1 Compose Profiles

Possible profiles:

```text
integration-core
connectors
kafka
rabbitmq-optional
partner-sandbox
observability
```

### 58.2 Operational Constraints

Compose does not provide automatic:

- multi-host scheduling;
- failover;
- autoscaling;
- rolling replacement.

These responsibilities shall be explicit in runbooks and deployment design.

---

## 59. Integration Runbooks

Runbooks shall cover:

- provider outage;
- credential expiration;
- mapping failure;
- Kafka lag;
- dead-letter growth;
- replay;
- connector deployment;
- circuit-breaker recovery;
- tenant endpoint change;
- external schema change.

---

# Part XII — Compatibility and Lifecycle

---

## 60. API Versioning

REST APIs shall use an explicit version strategy.

### 60.1 Versioning Principles

- avoid breaking changes;
- deprecate before removal;
- publish migration guidance;
- define support windows;
- test major consumers;
- record owner.

### 60.2 Breaking Change Examples

- removing field;
- changing field meaning;
- changing required status;
- changing error semantics;
- narrowing accepted values;
- changing authorization behavior unexpectedly.

---

## 61. Event Versioning

A new event version is required when:

- meaning changes;
- required data changes incompatibly;
- consumer behavior must change;
- old consumers cannot process the event safely.

Old and new versions may coexist during migration.

---

## 62. Connector Versioning

Connector versions shall define:

- supported provider API versions;
- mapping compatibility;
- configuration schema;
- credential requirements;
- deprecation date;
- migration path.

---

## 63. Mapping Versioning

Mapping versions shall be immutable after publication.

A mapping execution shall record:

- mapping ID;
- version;
- source schema version;
- target schema version;
- tenant;
- connector version;
- execution trace.

---

# Part XIII — Governance

---

## 64. Integration Ownership

| Area | Primary Owner |
|---|---|
| REST API | Resource-owning service |
| OpenAPI Registry | Integration Platform Team |
| Kafka Topic | Producing service |
| Event Schema | Producing context |
| Connector | Integration Team |
| External Contract | Partner owner and Integration Team |
| Mapping Runtime | Integration Platform Team |
| Mapping Semantics | Domain and Integration Teams |
| Replay | Consumer owner with operations approval |
| Dead-Letter Handling | Consumer owner |
| Temporal Workflow | Domain or process owner |
| External Credentials | Integration Operations and Security |

---

## 65. API Registry

The API Registry shall record:

- API name;
- owner;
- version;
- OpenAPI location;
- environment endpoints;
- authentication;
- tenant model;
- support status;
- deprecation;
- consumers;
- service objectives.

---

## 66. Event Catalogue

The event catalogue shall record:

- event name;
- owner;
- version;
- schema;
- topic;
- partition key;
- tenant model;
- retention;
- consumers;
- compatibility;
- sensitivity;
- replay policy.

---

## 67. Integration Review Questions

Every integration shall answer:

1. Who owns the business meaning?
2. Is the interaction synchronous, event-based, workflow-based, or batch?
3. Why is that interaction style appropriate?
4. What is the REST or event contract?
5. Who owns the contract?
6. How is tenant context propagated?
7. How is the caller authenticated?
8. How is the action authorized?
9. What are the timeout and retry policies?
10. Is the operation idempotent?
11. What is the failure behavior?
12. How are external models isolated?
13. Who owns the mapping?
14. What data classification applies?
15. How is the interaction observed?
16. How is replay handled?
17. What compatibility policy applies?
18. What support runbook exists?
19. Does Integration Hub contain business logic?
20. Does the workflow preserve domain authority?

---

## 68. Integration Fitness Functions

Automated checks should verify:

- OpenAPI presence;
- OpenAPI validity;
- REST compatibility;
- standard error model;
- timeout configuration;
- idempotency declaration;
- event schema registration;
- event compatibility;
- tenant in event envelope;
- no cross-service database access;
- connector secret references;
- mapping test presence;
- producer and consumer ownership;
- outbox usage where required;
- dead-letter policy;
- trace propagation;
- no forbidden business logic in Integration Hub modules.

---

# Part XIV — Anti-Patterns

---

## 69. Prohibited Integration Anti-Patterns

### 69.1 Database as Integration

A service shall not read or write another service’s database.

### 69.2 Shared Database View

A shared view does not create a safe contract.

### 69.3 Integration Hub as Business Core

Integration Hub shall not decide business outcomes.

### 69.4 Deep Synchronous Chain

Long synchronous chains without review are prohibited.

### 69.5 Unbounded Retry

Retries without limit, backoff, or idempotency are prohibited.

### 69.6 Event as Hidden Command

A fact event shall not secretly instruct one consumer to perform a required action.

### 69.7 Unowned Event

Every event requires a producer owner.

### 69.8 Consumer-Assumed Ordering

Consumers shall not assume ordering beyond partition scope.

### 69.9 Vendor Model Leakage

External provider models shall not become domain models.

### 69.10 Mapping with Secrets

Mapping metadata shall not contain credentials.

### 69.11 Manual Dead-Letter Editing

Dead-letter payloads shall not be edited and replayed without governed tooling and audit.

### 69.12 Tenantless Integration

Tenant-scoped integrations shall not omit tenant context.

### 69.13 Connector Per Business Rule

Connectors shall not be created to hide domain logic.

### 69.14 Undefined Timeout

Every outbound call requires a timeout.

---

# Part XV — Advantages

---

## 70. Advantages

### 70.1 Consistent Synchronous Contracts

REST and OpenAPI provide one governed interaction model.

### 70.2 Loose Coupling

Kafka events reduce temporal coupling.

### 70.3 Durable Coordination

Temporal supports long-running integration processes.

### 70.4 Domain Protection

Connectors and anti-corruption layers isolate external models.

### 70.5 Better Reliability

Idempotency, outbox, retry, and circuit breakers reduce failure risk.

### 70.6 Better Tenant Safety

Tenant context remains explicit across every interaction.

### 70.7 Better Operability

Contract catalogues, metrics, traces, and runbooks improve support.

---

# Part XVI — Limitations and Trade-Offs

---

## 71. Limitations

### 71.1 Operational Complexity

Kafka, connectors, Temporal, and multiple provider integrations require mature operations.

### 71.2 Eventual Consistency

Event-based integration may delay convergence.

### 71.3 Contract Governance Cost

OpenAPI and event schemas require review and compatibility testing.

### 71.4 Mapping Maintenance

External changes require mapping and connector updates.

### 71.5 Replay Risk

Replay can duplicate effects if consumers are not idempotent.

### 71.6 REST Chain Risk

REST is simple to adopt but can produce excessive coupling when overused.

---

## 72. Trade-Off Matrix

| Decision | Benefit | Cost |
|---|---|---|
| REST-only synchronous communication | Consistency | Potential synchronous coupling |
| Kafka events | Decoupling and replay | Eventual consistency |
| Transactional outbox | Reliable publication | Additional persistence and cleanup |
| Connector isolation | Vendor protection | More components |
| Mapping metadata | Configurability | Governance and testing |
| Temporal coordination | Durable process | Worker and workflow operations |
| RabbitMQ by exception | Queue specialization | Technology diversity |
| Tenant-specific connectors | Isolation | Operational fleet growth |

---

# Part XVII — Risks

---

## 73. Integration Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INT-001 | Deep REST dependency chain | Cascading failure | Chain review and event alternatives |
| INT-002 | Unowned API | Unsafe change | API registry ownership |
| INT-003 | Breaking event change | Consumer failure | Schema compatibility |
| INT-004 | Duplicate event effect | Data corruption | Idempotent consumers |
| INT-005 | Missing outbox | Lost event | Transactional outbox |
| INT-006 | Provider model leakage | Vendor lock-in | Anti-corruption layer |
| INT-007 | Retry storm | Platform outage | Bounded retry and circuit breaker |
| INT-008 | Tenant context loss | Cross-tenant effect | End-to-end tenant validation |
| INT-009 | Dead-letter accumulation | Hidden operational failure | Ownership and alerts |
| INT-010 | Replay without control | Duplicate effects | Governed replay |
| INT-011 | Mapping owns business logic | Boundary erosion | Domain review |
| INT-012 | Credential exposure | External compromise | Secret management |

---

# Part XVIII — Future Extensions

---

## 74. Future Extensions

Future versions may add:

- partner self-service onboarding;
- API product packaging;
- monetized API plans;
- event subscription management;
- schema-driven connector generation;
- automated mapping suggestions;
- integration marketplace;
- regional integration gateways;
- tenant-specific event infrastructure;
- advanced contract testing;
- process mining;
- integration digital twins;
- automated provider failover;
- cluster-based integration scaling.

---

## 75. Open Questions

1. Which API Gateway will be selected?
2. Which Kafka distribution and schema registry will be selected?
3. Which event envelope library will be standard?
4. Which outbox implementation pattern will be standardized?
5. Which integrations require RabbitMQ?
6. What REST chain-depth threshold will be enforced?
7. What timeout budgets apply to critical APIs?
8. Which connector SDK will be developed?
9. Which mapping language and runtime will be selected?
10. How will partner sandboxes be provided?
11. Which events are required for the first insurance release?
12. Which Integration Hub capabilities are required in Phase 1?
13. How will replay authorization work?
14. What dead-letter retention applies?
15. Which connector configurations may tenants manage?
16. How will external credential rotation be automated?
17. Which Temporal Activities call external providers first?
18. Which integration metrics are tenant-visible?
19. Which APIs require partner-specific quotas?
20. Which contract fitness functions block release?

---

## 76. References

### 76.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- [`09-metadata-driven-platform-principles.md`](./09-metadata-driven-platform-principles.md)
- [`10-multi-tenancy-principles.md`](./10-multi-tenancy-principles.md)
- [`11-security-principles.md`](./11-security-principles.md)
- `13-data-principles.md`
- `14-cloud-native-principles.md`
- `17-governance-model.md`

### 76.2 External References

- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Designing Data-Intensive Applications by Martin Kleppmann
- Release It! by Michael Nygard
- Domain-Driven Design by Eric Evans
- OpenAPI Specification
- AsyncAPI Specification
- Apache Kafka design principles
- RabbitMQ documentation concepts
- Temporal durable-execution principles
- Resilience4j
- OpenTelemetry
- Docker Compose Specification

---

## 77. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- REST-only synchronous communication is accepted;
- OpenAPI governance is accepted;
- Kafka event principles are accepted;
- optional RabbitMQ adoption criteria are accepted;
- Integration Hub boundaries are accepted;
- connector and anti-corruption patterns are accepted;
- mapping ownership is accepted;
- timeout, retry, idempotency, and circuit-breaker principles are accepted;
- Temporal integration boundaries are accepted;
- tenant and security controls are accepted;
- integration anti-patterns are accepted.

This document may move from `Review` to `Approved` when:

- API Gateway and Kafka technologies are selected;
- event envelope and schema policies are finalized;
- outbox standard is approved;
- timeout and retry defaults are defined;
- connector ownership is assigned;
- replay and dead-letter procedures are approved;
- initial APIs and events are catalogued;
- required integration fitness functions are implemented or scheduled.
