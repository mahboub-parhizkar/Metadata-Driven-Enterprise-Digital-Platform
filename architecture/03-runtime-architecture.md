# Runtime Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-003  
Owner: Enterprise Platform Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the runtime architecture of the Metadata-Driven Enterprise Digital Platform.

It explains how the logical architecture behaves while the platform is running.

The runtime architecture covers:

- request processing;
- tenant-context establishment;
- authentication and authorization;
- metadata resolution;
- rule, decision, and expression execution;
- domain command handling;
- Kafka event publication and consumption;
- Temporal workflow coordination;
- external integration;
- document and notification processing;
- search and reporting updates;
- AI-assisted execution;
- caching;
- failure handling;
- retries;
- idempotency;
- observability;
- degraded modes;
- runtime versioning;
- operational support.

This view refines the logical architecture without defining the final physical deployment topology.

The detailed deployment of runtime components into Docker Compose services, networks, volumes, and hosts is defined in `04-deployment-architecture.md`.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/07-domain-platform-boundaries.md`](../foundation/07-domain-platform-boundaries.md)
- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/12-integration-principles.md`](../foundation/12-integration-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/14-cloud-native-principles.md`](../foundation/14-cloud-native-principles.md)
- [`../foundation/15-ai-readiness-principles.md`](../foundation/15-ai-readiness-principles.md)
- [`../foundation/16-low-code-principles.md`](../foundation/16-low-code-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

---

## 3. Audience

Primary readers include:

- platform architects;
- solution architects;
- domain architects;
- backend engineers;
- frontend engineers;
- Product Studio engineers;
- Integration Hub engineers;
- security engineers;
- data engineers;
- operations engineers;
- QA engineers;
- reliability engineers;
- support teams.

---

## 4. Scope

### 4.1 In Scope

- runtime request paths;
- runtime component interactions;
- runtime metadata resolution;
- runtime engines;
- workflow execution;
- event processing;
- integration execution;
- runtime caching;
- runtime state ownership;
- runtime identity and tenancy;
- failure and recovery behavior;
- runtime observability;
- runtime support.

### 4.2 Out of Scope

- exact Docker Compose files;
- host placement;
- port assignments;
- network addresses;
- physical database clusters;
- infrastructure sizing;
- detailed endpoint schemas;
- complete event payload schemas;
- detailed workflow implementation code;
- UI component implementation.

---

## 5. Runtime Objectives

The runtime architecture shall:

1. Execute published metadata deterministically.
2. Preserve domain authority.
3. Propagate tenant context end to end.
4. Enforce authentication and authorization at every protected boundary.
5. Use REST for synchronous communication.
6. Use Kafka for durable asynchronous facts.
7. Use Temporal for long-running coordination.
8. Keep service-owned data private.
9. Isolate external providers through Integration Hub.
10. Continue operating when Product Studio is unavailable.
11. Support bounded retries and safe compensation.
12. Support exact version resolution.
13. Expose complete observability.
14. Support controlled degradation.
15. Remain compatible with Docker Compose as the current deployment baseline.

---

# Part I — Runtime Topology

---

## 6. Runtime Component View

```mermaid
flowchart TB
    subgraph Channels["Channels"]
        Customer["Customer Channel"]
        Staff["Staff Portal"]
        Partner["Partner Portal"]
        Admin["Admin Portal"]
    end

    subgraph Edge["Trusted Edge"]
        Gateway["API Gateway"]
    end

    subgraph Core["Runtime Platform"]
        Identity["Identity Platform"]
        Tenant["Tenant Management"]
        Metadata["Metadata Resolver"]
        Rule["Rule Engine"]
        Decision["Decision Engine"]
        Expression["Expression Engine"]
        WorkflowAPI["Workflow API"]
        Workers["Temporal Workers"]
        Document["Document Service"]
        Notification["Notification Service"]
        File["File Service"]
        Audit["Audit Service"]
        Search["Search Service"]
        Reporting["Reporting Service"]
        AI["AI Gateway"]
    end

    subgraph Domain["Domain Runtime"]
        Policy["Policy Service"]
        Endorsement["Endorsement Service"]
        Claims["Claims Service"]
        Billing["Billing Service"]
        OtherDomain["Other Domain Services"]
    end

    subgraph Integration["Integration Runtime"]
        Connector["Connector Runtime"]
        Mapping["Mapping Runtime"]
        PartnerOps["Partner Operations"]
    end

    subgraph RuntimeInfra["Runtime Infrastructure"]
        Kafka["Kafka"]
        Temporal["Temporal Server"]
        Redis["Redis"]
        Postgres["Service Databases"]
        ObjectStore["Object Storage"]
        Derived["Search and Reporting Stores"]
    end

    Channels --> Gateway
    Gateway --> Identity
    Gateway --> Tenant
    Gateway --> Core
    Gateway --> Domain

    Domain --> Metadata
    Domain --> Rule
    Domain --> Decision
    Domain --> Expression
    Domain --> WorkflowAPI
    Domain --> Document
    Domain --> Notification
    Domain --> AI

    WorkflowAPI --> Temporal
    Workers --> Temporal
    Workers --> Domain
    Workers --> Connector

    Domain --> Kafka
    Core --> Kafka
    Kafka --> Search
    Kafka --> Reporting
    Kafka --> Connector

    Core --> Redis
    Domain --> Postgres
    Core --> Postgres
    Document --> ObjectStore
    File --> ObjectStore
    Search --> Derived
    Reporting --> Derived
```

---

## 7. Runtime Interpretation

The runtime system has five major execution zones:

1. Channel execution;
2. Edge enforcement;
3. Platform runtime;
4. Domain runtime;
5. Integration runtime.

Stateful infrastructure supports these zones but does not own business meaning except where explicitly defined.

Runtime behavior is coordinated through three primary mechanisms:

- REST for immediate request and response;
- Kafka for durable event propagation;
- Temporal for durable process execution.

---

# Part II — Request Runtime

---

## 8. External Request Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Channel
    participant Gateway as API Gateway
    participant Identity
    participant Tenant
    participant Service as Owning Service
    participant Audit
    participant Store as Service Database

    User->>Channel: Perform action
    Channel->>Gateway: HTTPS REST request
    Gateway->>Identity: Validate token
    Identity-->>Gateway: Principal and memberships
    Gateway->>Tenant: Validate selected tenant
    Tenant-->>Gateway: Trusted tenant context
    Gateway->>Service: Authenticated tenant-scoped request
    Service->>Service: Authorize resource action
    Service->>Store: Execute transaction
    Service->>Audit: Record significant action
    Service-->>Gateway: Result
    Gateway-->>Channel: Standard response
    Channel-->>User: Present outcome
```

---

## 9. Request Processing Stages

Every protected request passes through:

1. transport security;
2. request-size validation;
3. authentication;
4. trusted tenant-context establishment;
5. coarse route policy;
6. service-level authorization;
7. input validation;
8. business validation;
9. transaction;
10. event and audit creation;
11. response mapping;
12. telemetry emission.

---

## 10. Tenant Context Establishment

Trusted tenant context may be derived from:

- token membership;
- explicit authorized tenant selection;
- service-account binding;
- support session;
- scheduled-job configuration;
- event envelope;
- workflow input.

Public headers alone are not trusted.

### 10.1 Runtime Tenant Object

The runtime context should include:

```text
tenantId
principalId
servicePrincipalId
organizationId
roles
permissions
correlationId
traceId
supportSessionId
effectiveDate
locale
channel
```

Only fields required by the operation should be propagated.

---

## 11. Service-Level Authorization

The API Gateway performs coarse checks.

The receiving service performs final authorization using:

- tenant;
- principal;
- service identity;
- requested operation;
- resource ownership;
- aggregate state;
- organization;
- support context;
- data classification.

Resource authorization shall not depend solely on UI visibility or gateway route policy.

---

## 12. Standard Runtime Errors

Runtime errors shall use a consistent structure.

Error categories include:

- invalid request;
- unauthenticated;
- unauthorized;
- tenant mismatch;
- not found;
- state conflict;
- business rule rejection;
- dependency unavailable;
- timeout;
- rate limit;
- internal failure.

Errors shall include correlation references but not sensitive internal detail.

---

# Part III — Metadata Runtime

---

## 13. Metadata Resolution Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Domain Service
    participant Resolver as Metadata Resolver
    participant Cache as Redis Cache
    participant Registry as Activation Registry
    participant Package as Package Store

    Domain->>Resolver: Resolve artifact with tenant and context
    Resolver->>Cache: Lookup exact resolved key

    alt Cache hit
        Cache-->>Resolver: Immutable artifact package
    else Cache miss
        Resolver->>Registry: Resolve active package version
        Registry-->>Resolver: Exact package reference
        Resolver->>Package: Load immutable package
        Package-->>Resolver: Package and content hash
        Resolver->>Resolver: Validate compatibility and tenant scope
        Resolver->>Cache: Cache resolved immutable package
    end

    Resolver-->>Domain: Exact artifact and lineage
```

---

## 14. Resolution Key

A runtime resolution key may include:

- tenant ID;
- artifact type;
- artifact ID;
- product version;
- effective date;
- locale;
- channel;
- overlay version;
- environment;
- runtime contract version.

The key shall never resolve an undefined “latest” value.

---

## 15. Runtime Artifact Validation

Before execution, runtime verifies:

- package is published;
- activation is valid;
- tenant scope is valid;
- effective date is valid;
- runtime version is compatible;
- dependency lock is complete;
- content hash matches;
- artifact type is supported;
- overlay is compatible.

---

## 16. Metadata Cache

Redis may cache immutable packages.

### 16.1 Cache Rules

- cache only published immutable content;
- include tenant in key;
- include exact version;
- define TTL or explicit invalidation;
- support cold rebuild;
- do not treat cache as authoritative;
- protect restricted artifacts.

### 16.2 Cache Failure

If Redis is unavailable:

- runtime may load from package store;
- service latency may increase;
- operation should continue where safe;
- no draft or mutable source is used as fallback.

---

# Part IV — Rule, Decision, and Expression Runtime

---

## 17. Rule Evaluation Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain
    participant Rule as Rule Engine
    participant Resolver as Metadata Resolver
    participant Audit
    participant Store as Domain Database

    Domain->>Rule: Evaluate rule set with typed input
    Rule->>Resolver: Resolve exact published rule version
    Resolver-->>Rule: Rule package
    Rule->>Rule: Validate input and execute
    Rule-->>Domain: Outcome, reasons, trace
    Domain->>Domain: Validate aggregate and authorization
    Domain->>Store: Apply authorized state change
    Domain->>Audit: Record significant decision
```

---

## 18. Rule Runtime Constraints

Rule execution shall:

- be deterministic;
- use typed input and output;
- use allowlisted functions;
- avoid direct database access;
- avoid direct network access;
- enforce timeout;
- enforce recursion and size limits;
- return reason codes;
- return execution version.

---

## 19. Decision Runtime

Decision Engine executes:

- decision tables;
- decision trees;
- scoring;
- approval matrices;
- reason-code logic.

The domain service remains responsible for applying the outcome.

---

## 20. Expression Runtime

Expression Engine executes restricted expressions.

It may provide functions for:

- arithmetic;
- dates;
- strings;
- collections;
- safe lookups;
- domain-neutral utilities.

It shall not expose:

- arbitrary file access;
- arbitrary network access;
- direct database access;
- unrestricted code execution;
- reflection.

---

# Part V — Domain Runtime

---

## 21. Domain Command Processing

```mermaid
sequenceDiagram
    autonumber
    participant Caller
    participant Domain as Domain Service
    participant Engine as Platform Engine
    participant DB as Domain Database
    participant Outbox
    participant Kafka

    Caller->>Domain: REST command
    Domain->>Domain: Authenticate, authorize, validate
    Domain->>Engine: Optional rule or decision evaluation
    Engine-->>Domain: Result
    Domain->>DB: Begin transaction
    Domain->>DB: Persist aggregate state
    Domain->>Outbox: Persist integration event
    Domain->>DB: Commit
    Domain-->>Caller: Command result
    Outbox->>Kafka: Publish event asynchronously
```

---

## 22. Domain Runtime Responsibilities

Each domain service shall own:

- command handling;
- query handling;
- aggregate loading;
- invariant enforcement;
- authorization;
- persistence;
- outbox;
- domain event generation;
- integration event publication;
- audit references;
- idempotency;
- optimistic concurrency.

---

## 23. Aggregate Concurrency

Concurrent modification shall use:

- version fields;
- compare-and-set;
- unique constraints;
- state-transition checks;
- conflict responses.

Silent last-write-wins behavior is prohibited for critical aggregates.

---

## 24. Domain Query Runtime

Queries shall:

- enforce tenant scope;
- enforce resource authorization;
- use service-owned data or approved read models;
- paginate;
- limit filters;
- avoid exposing persistence entities directly;
- return stable API contracts.

---

# Part VI — Kafka Runtime

---

## 25. Event Publication

Events are published through transactional outbox where state and event must remain consistent.

### 25.1 Outbox Publisher

The publisher:

- reads unpublished records;
- publishes to Kafka;
- waits for acknowledgement;
- marks publication state;
- retries safely;
- emits metrics;
- cleans old records.

---

## 26. Event Consumption

```mermaid
sequenceDiagram
    autonumber
    participant Kafka
    participant Consumer
    participant Dedup as Deduplication Store
    participant Domain as Consumer Service
    participant DLQ as Dead-Letter Handling

    Kafka->>Consumer: Deliver event
    Consumer->>Consumer: Validate schema and tenant
    Consumer->>Dedup: Check event ID

    alt Already processed
        Dedup-->>Consumer: Duplicate
        Consumer-->>Kafka: Acknowledge
    else New event
        Consumer->>Domain: Apply idempotent effect

        alt Success
            Domain-->>Consumer: Completed
            Consumer->>Dedup: Record processed event
            Consumer-->>Kafka: Acknowledge
        else Retryable failure
            Consumer->>Consumer: Retry with backoff
        else Permanent failure
            Consumer->>DLQ: Record failure
            Consumer-->>Kafka: Acknowledge according to policy
        end
    end
```

---

## 27. Event Runtime Rules

- at-least-once delivery assumed;
- consumers are idempotent;
- ordering only within partition;
- tenant context mandatory for tenant-scoped events;
- schema validated;
- producer identity governed;
- event data minimized;
- replay controlled;
- dead-letter ownership explicit.

---

## 28. Consumer Lag

Consumer lag shall be monitored by:

- topic;
- consumer group;
- partition;
- tenant where practical;
- event type.

Lag thresholds shall map to runbooks and service objectives.

---

# Part VII — Temporal Runtime

---

## 29. Workflow Start

A workflow may be started by:

- REST command;
- Kafka event;
- scheduler;
- domain service;
- authorized support action.

The caller shall provide:

- tenant;
- workflow type;
- business key;
- idempotent workflow ID;
- authenticated context;
- input schema;
- correlation.

---

## 30. Temporal Runtime Flow

```mermaid
sequenceDiagram
    autonumber
    participant Caller
    participant WorkflowAPI as Workflow API
    participant Temporal
    participant Worker
    participant Domain
    participant Hub as Integration Hub

    Caller->>WorkflowAPI: Start workflow
    WorkflowAPI->>WorkflowAPI: Authorize and validate
    WorkflowAPI->>Temporal: Start with deterministic workflow ID
    Temporal->>Worker: Workflow task
    Worker->>Temporal: Schedule Activity
    Temporal->>Worker: Activity task
    Worker->>Domain: Authenticated REST command
    Domain-->>Worker: Result
    Worker->>Temporal: Activity result

    alt External integration required
        Temporal->>Worker: Integration Activity
        Worker->>Hub: Execute connector operation
        Hub-->>Worker: Normalized result
        Worker->>Temporal: Integration result
    end

    Temporal-->>WorkflowAPI: Workflow status available
```

---

## 31. Workflow Code Rules

Workflow code shall:

- remain deterministic;
- avoid direct I/O;
- avoid random behavior without deterministic source;
- avoid direct clock use outside workflow API;
- use Activities for I/O;
- remain replay-compatible;
- use approved versioning strategy;
- avoid embedding secrets.

---

## 32. Activity Rules

Activities shall:

- authenticate to services;
- propagate tenant context;
- define timeout;
- define retry;
- classify errors;
- be idempotent where effects may repeat;
- emit telemetry;
- avoid direct domain database access;
- return bounded payloads.

---

## 33. Workflow Support

Authorized support users may:

- inspect workflow state;
- inspect failure;
- retry approved Activity;
- signal workflow;
- cancel workflow;
- terminate only under exceptional policy;
- query progress.

Every support action shall be audited.

---

## 34. Workflow Failure

Failure handling may include:

- automatic retry;
- alternative provider;
- compensation;
- human review;
- paused state;
- cancellation;
- domain rejection;
- dead-letter operational case.

The workflow shall not silently skip a required business step.

---

# Part VIII — Integration Runtime

---

## 35. Connector Execution

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Domain or Worker
    participant Hub as Integration Runtime
    participant Registry as Connector Registry
    participant Secrets
    participant Mapping
    participant Provider

    Caller->>Hub: Execute registered operation
    Hub->>Registry: Resolve connector and policy
    Registry-->>Hub: Connector version and configuration
    Hub->>Secrets: Resolve credential reference
    Secrets-->>Hub: Scoped credential
    Hub->>Mapping: Transform request
    Mapping-->>Hub: Provider payload
    Hub->>Provider: External request

    alt Success
        Provider-->>Hub: Provider response
        Hub->>Mapping: Normalize response
        Mapping-->>Hub: Canonical result
        Hub-->>Caller: Normalized result
    else Failure
        Provider-->>Hub: Error or timeout
        Hub->>Hub: Retry or circuit-breaker policy
        Hub-->>Caller: Normalized failure
    end
```

---

## 36. Connector Runtime Controls

- registered endpoint only;
- scoped credentials;
- tenant-specific configuration;
- timeout;
- retry;
- circuit breaker;
- rate limit;
- input and output validation;
- mapping version;
- provider telemetry;
- audit.

---

## 37. External Event Runtime

External inbound events shall pass through:

1. authenticated entry;
2. tenant resolution;
3. schema validation;
4. signature validation where required;
5. deduplication;
6. anti-corruption mapping;
7. domain REST command or Kafka publication;
8. audit.

External messages shall not mutate databases directly.

---

# Part IX — Document, File, and Notification Runtime

---

## 38. Document Runtime

Document generation may be synchronous for small low-latency documents or asynchronous for complex documents.

### 38.1 Asynchronous Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain
    participant Document
    participant Queue as Kafka or Job Queue
    participant Worker
    participant Store as Object Storage
    participant Audit

    Domain->>Document: Create render job
    Document->>Queue: Publish render work
    Worker->>Queue: Receive job
    Worker->>Worker: Resolve template and data
    Worker->>Store: Store generated document
    Worker->>Audit: Record generation
    Worker-->>Document: Complete job
    Document-->>Domain: Document reference available
```

---

## 39. File Runtime

File operations shall support:

- upload initiation;
- content validation;
- malware scanning;
- object storage;
- metadata persistence;
- signed access;
- expiration;
- tenant isolation;
- retention.

Files shall be referenced by opaque IDs.

---

## 40. Notification Runtime

Notification processing shall support:

- template resolution;
- localization;
- consent;
- recipient validation;
- provider routing;
- retry;
- delivery status;
- dead-letter handling;
- audit.

Provider failure shall not corrupt the originating domain transaction.

---

# Part X — Search and Reporting Runtime

---

## 41. Search Update Flow

Search indexes are updated from events.

```mermaid
sequenceDiagram
    autonumber
    participant Domain
    participant Kafka
    participant Indexer
    participant SearchStore
    participant SearchAPI

    Domain->>Kafka: Publish domain event
    Kafka->>Indexer: Deliver event
    Indexer->>Indexer: Validate and transform
    Indexer->>SearchStore: Upsert tenant-scoped document
    SearchAPI->>SearchStore: Authorized query
```

---

## 42. Search Runtime Constraints

- tenant filter server-side;
- authorization filter server-side;
- derived data only;
- rebuild supported;
- deletion propagated;
- stale results identified when relevant.

---

## 43. Reporting Runtime

Reporting may use:

- event-built read models;
- scheduled data products;
- approved service APIs;
- governed extracts.

Operational services shall not be overloaded by unrestricted reporting queries.

---

# Part XI — AI Runtime

---

## 44. AI Request Flow

```mermaid
sequenceDiagram
    autonumber
    participant Consumer
    participant Gateway as AI Gateway
    participant Policy as AI Policy
    participant Retrieval
    participant Provider
    participant Validator
    participant Audit

    Consumer->>Gateway: AI request
    Gateway->>Policy: Validate use case, tenant, model, data
    Policy-->>Gateway: Approved policy
    Gateway->>Retrieval: Retrieve authorized context
    Retrieval-->>Gateway: Grounding evidence
    Gateway->>Provider: Governed prompt and context
    Provider-->>Gateway: Model output
    Gateway->>Validator: Validate structured output
    Validator-->>Gateway: Validation result
    Gateway->>Audit: Record execution metadata
    Gateway-->>Consumer: Validated recommendation or failure
```

---

## 45. AI Runtime Rules

- all access through AI Gateway;
- tenant scope mandatory;
- prompt and model versions recorded;
- output treated as untrusted;
- tools allowlisted;
- high-impact action requires deterministic validation or human approval;
- provider failure uses approved fallback;
- cost and rate limits enforced;
- AI does not write domain databases.

---

# Part XII — Runtime Caching

---

## 46. Cache Categories

### 46.1 Immutable Metadata Cache

Caches published artifact packages.

### 46.2 Reference Data Cache

Caches stable reference values.

### 46.3 Query Cache

Caches safe, authorized query results where suitable.

### 46.4 Deduplication Cache

Accelerates duplicate detection with durable fallback.

### 46.5 Session Cache

Stores approved short-lived session state.

---

## 47. Cache Rules

Every cache shall define:

- owner;
- key;
- tenant scope;
- TTL;
- invalidation;
- data classification;
- miss behavior;
- rebuild behavior;
- maximum size;
- failure behavior.

Cache shall not become an ungoverned system of record.

---

# Part XIII — Runtime Resilience

---

## 48. Timeouts

Every outbound REST call shall define:

- connection timeout;
- request timeout;
- total deadline.

Timeouts shall align with caller budgets.

---

## 49. Retries

Retries shall be:

- bounded;
- delayed;
- randomized;
- error-aware;
- idempotency-aware;
- observable.

A retryable technical error shall not include business rejection.

---

## 50. Circuit Breakers

Circuit breakers protect:

- external providers;
- overloaded services;
- failing dependencies;
- shared connection pools.

Circuit state shall be visible in metrics.

---

## 51. Bulkheads

Bulkheads may isolate by:

- connector;
- provider;
- worker queue;
- tenant tier;
- operation type;
- document job;
- AI model.

---

## 52. Backpressure

Backpressure may use:

- request rejection;
- queue depth limits;
- Kafka consumer concurrency;
- worker concurrency;
- rate limits;
- provider quotas;
- batch-size limits.

---

## 53. Degraded Modes

Examples:

- use cached metadata when Metadata Service is unavailable;
- delay notification;
- pause reporting;
- disable AI assistance;
- continue policy transaction while search is unavailable;
- route provider failure to manual review.

Degraded modes shall not weaken authorization, tenant isolation, or domain invariants.

---

# Part XIV — Runtime Versioning

---

## 54. Version Dimensions

Runtime may involve:

- service version;
- API version;
- event version;
- metadata schema version;
- artifact version;
- component version;
- connector version;
- mapping version;
- workflow version;
- model version;
- prompt version.

Every execution shall preserve enough version information for diagnosis and audit.

---

## 55. Compatibility

Runtime compatibility shall be checked before:

- activating metadata;
- consuming event changes;
- deploying workflow code;
- switching connector version;
- changing AI model;
- changing component runtime.

---

## 56. Rolling Compatibility

Even under Docker Compose, side-by-side or staged replacement may be used.

Services shall support compatibility windows when old and new versions overlap.

---

# Part XV — Runtime Observability

---

## 57. Correlation Model

Correlation shall link:

- user request;
- gateway request;
- service calls;
- database transaction;
- outbox event;
- Kafka event;
- Temporal workflow;
- connector call;
- document job;
- notification;
- AI execution.

---

## 58. Required Telemetry

Every runtime service shall emit:

- structured logs;
- metrics;
- traces;
- health;
- audit where applicable;
- version;
- environment;
- tenant where permitted;
- correlation.

---

## 59. Runtime Metrics

### 59.1 REST Metrics

- request count;
- latency;
- error rate;
- timeout;
- authorization denial;
- idempotency conflict.

### 59.2 Kafka Metrics

- publication failure;
- consumer lag;
- processing latency;
- retry;
- dead-letter count;
- replay.

### 59.3 Temporal Metrics

- workflow starts;
- workflow completion;
- workflow failure;
- Activity retry;
- task-queue latency;
- stuck workflows.

### 59.4 Metadata Metrics

- resolution latency;
- cache hit rate;
- compatibility failure;
- activation failure.

### 59.5 Integration Metrics

- provider latency;
- circuit state;
- timeout;
- retry;
- mapping failure;
- provider quota.

---

## 60. Runtime Support View

Support tooling should expose:

- service version;
- active artifact version;
- workflow status;
- event correlation;
- connector version;
- mapping version;
- recent failures;
- audit references;
- tenant scope.

Support interfaces shall not expose secrets or unrestricted cross-tenant data.

---

# Part XVI — Runtime Security

---

## 61. Service Identity

Every service-to-service call shall use an authenticated service identity.

Acting-user context may also be propagated when required.

---

## 62. Secrets

Runtime secrets shall be injected through approved mechanisms.

They shall not appear in:

- images;
- source;
- metadata;
- logs;
- workflow histories;
- event payloads.

---

## 63. Data Protection

Sensitive runtime data shall be:

- minimized;
- encrypted in transit;
- encrypted at rest where required;
- masked in logs;
- tenant-scoped;
- retained according to policy.

---

## 64. Support Security

Support actions shall require:

- privileged role;
- tenant scope;
- reason;
- time limit;
- audit;
- approval where required.

---

# Part XVII — Runtime Testing

---

## 65. Runtime Test Categories

- REST contract tests;
- tenant-context tests;
- authorization tests;
- metadata-resolution tests;
- rule and decision tests;
- domain transaction tests;
- outbox tests;
- Kafka duplicate tests;
- Temporal replay tests;
- connector failure tests;
- cache failure tests;
- AI fallback tests;
- document and notification tests;
- resilience tests;
- observability tests.

---

## 66. End-to-End Runtime Tests

Critical journeys shall test:

- customer request to domain state;
- event publication;
- workflow coordination;
- external integration;
- document generation;
- notification;
- search update;
- audit linkage.

---

## 67. Failure Injection

Tests should simulate:

- service restart;
- Redis outage;
- Kafka delay;
- Temporal restart;
- provider timeout;
- database conflict;
- duplicate event;
- invalid metadata;
- expired credential;
- AI provider failure.

---

# Part XVIII — Runtime Risks

---

## 68. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| RUN-001 | Runtime resolves mutable draft | Production inconsistency | Immutable package resolution |
| RUN-002 | Tenant context lost | Cross-tenant breach | Context validation at every boundary |
| RUN-003 | Retry duplicates effects | Data corruption | Idempotency |
| RUN-004 | Workflow writes domain database | Ownership violation | REST Activities only |
| RUN-005 | Event published without state commit | Consumer inconsistency | Transactional outbox |
| RUN-006 | Cache treated as authority | Data loss or stale behavior | Rebuildable cache policy |
| RUN-007 | External provider failure blocks transaction indefinitely | Availability failure | Timeout and durable coordination |
| RUN-008 | AI output applied directly | Incorrect domain state | Validation and human oversight |
| RUN-009 | Search or reporting couples to transaction | Performance degradation | Derived read models |
| RUN-010 | Version mismatch | Runtime failure | Compatibility checks |
| RUN-011 | Support action bypasses controls | Audit and integrity failure | Privileged support APIs |
| RUN-012 | Deep synchronous chain | Cascading failure | Dependency review |

---

# Part XIX — Runtime Decisions

---

## 69. Decisions Confirmed

This view confirms:

1. Runtime uses REST, Kafka, and Temporal for distinct interaction needs.
2. Runtime never reads drafts.
3. Metadata resolution uses exact immutable versions.
4. Domain services own business state.
5. Platform engines return outcomes but do not mutate domain state.
6. Kafka assumes at-least-once delivery.
7. Transactional outbox is the preferred publication pattern.
8. Temporal Activities perform I/O.
9. Integration Hub isolates provider behavior.
10. Search and reporting are derived.
11. AI is governed through AI Gateway.
12. Redis is non-authoritative.
13. Runtime observability is end to end.
14. Product Studio outage does not stop runtime.
15. Degraded modes remain secure and tenant-safe.

---

# Part XX — Follow-On Documents

---

## 70. Follow-On Architecture Views

- `04-deployment-architecture.md`
- `05-security-architecture.md`
- `06-data-architecture.md`
- `07-integration-architecture.md`
- `08-observability-architecture.md`
- `09-tenancy-architecture.md`
- `10-disaster-recovery-architecture.md`

---

## 71. Follow-On Runtime Specifications

- Metadata Resolver runtime;
- Rule Engine runtime;
- Decision Engine runtime;
- Expression Engine runtime;
- Workflow Platform runtime;
- Kafka event runtime;
- Integration Runtime;
- Notification runtime;
- Document runtime;
- AI Gateway runtime;
- Search runtime;
- Reporting runtime.

---

# Part XXI — Review and Approval

---

## 72. Review Questions

1. Are request paths complete?
2. Is tenant context established and propagated correctly?
3. Is service-level authorization explicit?
4. Is metadata resolution deterministic?
5. Are runtime engines properly bounded?
6. Are domain transactions authoritative?
7. Is outbox usage appropriate?
8. Are Kafka semantics correct?
9. Are Temporal workflow and Activity boundaries correct?
10. Is Integration Hub isolated from domain ownership?
11. Are document, file, and notification paths clear?
12. Are search and reporting derived?
13. Is AI governed?
14. Are caching rules safe?
15. Are degraded modes acceptable?
16. Are runtime versions traceable?
17. Is observability sufficient?
18. Are failure scenarios complete?
19. Is the design practical for Docker Compose?
20. Are unresolved issues recorded as ADRs?

---

## 73. Approval Criteria

This document may move from `Draft` to `Review` when:

- runtime topology is accepted;
- request processing is accepted;
- metadata runtime is accepted;
- domain transaction flow is accepted;
- Kafka runtime is accepted;
- Temporal runtime is accepted;
- Integration Runtime is accepted;
- document, notification, search, reporting, and AI runtime are accepted;
- resilience, observability, security, and testing are accepted.

This document may move from `Review` to `Approved` when:

- Enterprise Platform Architect approves;
- Domain Architects approve;
- Security Architect approves;
- Integration Architect approves;
- Data Architect approves;
- Operations Architect approves;
- runtime ownership is assigned;
- required ADRs are accepted.

---

## 74. References

### 74.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- foundation documents listed in Section 2;
- `04-deployment-architecture.md`;
- `05-security-architecture.md`;
- `06-data-architecture.md`;
- `07-integration-architecture.md`;
- `08-observability-architecture.md`;
- `09-tenancy-architecture.md`;
- `10-disaster-recovery-architecture.md`.

### 74.2 External References

- ISO/IEC/IEEE 42010 architecture-description principles
- C4 runtime and dynamic-view concepts
- Domain-Driven Design by Eric Evans
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Release It! by Michael Nygard
- Apache Kafka design principles
- Temporal durable-execution principles
- OpenAPI Specification
- OpenTelemetry
- Docker Compose Specification
- Resilience4j
