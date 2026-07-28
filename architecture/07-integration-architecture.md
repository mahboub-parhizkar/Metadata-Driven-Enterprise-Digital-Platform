# Integration Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-007  
Owner: Integration Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the integration architecture of the Metadata-Driven Enterprise Digital Platform.

It establishes how platform services, domain services, channels, external partners, legacy systems, payment providers, regulatory services, communication providers, document providers, analytics platforms, and artificial-intelligence providers exchange information and invoke capabilities.

The integration architecture defines:

- synchronous integration through REST and OpenAPI;
- asynchronous integration through Kafka;
- durable coordination through Temporal;
- Integration Hub responsibilities;
- connector architecture;
- mapping and transformation;
- API registration;
- event cataloguing;
- partner onboarding;
- external authentication;
- retries;
- circuit breakers;
- dead-letter handling;
- replay;
- idempotency;
- security;
- tenant context;
- schema governance;
- versioning;
- observability;
- support;
- testing;
- operational ownership;
- anti-corruption boundaries.

The Integration Hub is an enabling platform capability.

It does not own domain aggregates, business invariants, or final business decisions.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- [`05-security-architecture.md`](./05-security-architecture.md)
- [`06-data-architecture.md`](./06-data-architecture.md)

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

- integration architects;
- enterprise and platform architects;
- domain architects;
- backend engineers;
- Integration Hub engineers;
- API designers;
- event designers;
- data architects;
- security architects;
- operations engineers;
- partner-onboarding teams;
- QA engineers;
- support teams;
- governance reviewers.

---

## 4. Scope

### 4.1 In Scope

- internal REST integration;
- external REST integration;
- Kafka event integration;
- Temporal-based coordination;
- API Gateway;
- API Registry;
- Event Catalogue;
- Connector Registry;
- Connector Runtime;
- Mapping Runtime;
- transformation;
- external authentication;
- provider isolation;
- partner onboarding;
- retry and resilience;
- dead-letter handling;
- replay;
- observability;
- integration governance;
- integration testing.

### 4.2 Out of Scope

- detailed OpenAPI files;
- detailed event payload schemas;
- exact connector code;
- exact partner credentials;
- exact network routes;
- full provider-specific specifications;
- final external commercial agreements;
- detailed disaster-recovery procedures.

---

## 5. Integration Objectives

The integration architecture shall:

1. Use REST and OpenAPI for synchronous APIs.
2. Use Kafka for durable asynchronous facts.
3. Use Temporal for durable multi-step coordination.
4. Keep domain ownership inside domain services.
5. Keep provider-specific models outside domain models.
6. preserve tenant context.
7. authenticate every protected integration.
8. authorize every operation.
9. use versioned contracts.
10. support idempotency.
11. support bounded retries.
12. provide dead-letter and replay operations.
13. protect credentials.
14. expose complete observability.
15. support partner sandbox and onboarding.
16. remain practical for Docker Compose deployment.
17. support future domains without changing the platform kernel.

---

# Part I — Integration Principles

---

## 6. Core Integration Principles

| Principle | Statement |
|---|---|
| REST for Synchronous Calls | Immediate service and partner interactions use REST |
| Kafka for Facts | Completed facts are distributed asynchronously |
| Temporal for Coordination | Durable long-running processes use Temporal |
| Contracts Are Explicit | OpenAPI and event schemas are mandatory |
| Domain Owns Meaning | Integration logic does not decide business outcomes |
| Providers Are Isolated | Provider models remain behind connectors and mappings |
| Tenant Context Is Preserved | Every tenant-scoped interaction carries trusted tenant identity |
| Integration Is Observable | Every request, event, retry, mapping, and replay is traceable |
| Retries Are Bounded | Retry behavior is explicit and error-aware |
| Replay Is Governed | Replay requires authorization, scope, and evidence |
| Secrets Are Referenced | Credentials are never embedded in metadata |
| Breaking Changes Are Managed | Versioning and migration are explicit |
| Idempotency Is Required | Repeat delivery does not create duplicate effects |
| External Input Is Untrusted | Every inbound payload is validated |
| Integration Hub Is Not a Domain | It adapts and routes but does not own aggregates |

---

# Part II — Integration Landscape

---

## 7. High-Level Integration View

```mermaid
flowchart TB
    subgraph Channels["Channels and Consumers"]
        Web["Customer and Staff Channels"]
        PartnerPortal["Partner Portal"]
        Studio["Product Studio"]
        Analytics["Analytics Consumers"]
    end

    subgraph Platform["Platform and Domain Services"]
        PlatformServices["Platform Services"]
        DomainServices["Domain Services"]
        Workflow["Temporal Workflows"]
    end

    subgraph Hub["Integration Hub"]
        Gateway["API Gateway"]
        APIRegistry["API Registry"]
        EventCatalogue["Event Catalogue"]
        ConnectorRegistry["Connector Registry"]
        ConnectorRuntime["Connector Runtime"]
        MappingRuntime["Mapping Runtime"]
        PartnerOps["Partner Operations"]
    end

    subgraph Messaging["Messaging"]
        Kafka["Kafka"]
    end

    subgraph External["External Systems"]
        Legacy["Legacy Systems"]
        Payment["Payment Providers"]
        Regulator["Regulatory Services"]
        Communication["Communication Providers"]
        Document["Document and Signature Providers"]
        AI["AI Model Providers"]
        Other["Other Partners"]
    end

    Web --> Gateway
    PartnerPortal --> Gateway
    Studio --> Gateway
    Gateway --> PlatformServices
    Gateway --> DomainServices

    DomainServices --> Workflow
    PlatformServices --> Kafka
    DomainServices --> Kafka
    Kafka --> ConnectorRuntime
    Kafka --> Analytics

    Workflow --> ConnectorRuntime
    DomainServices --> ConnectorRuntime
    PlatformServices --> ConnectorRuntime

    ConnectorRuntime --> MappingRuntime
    MappingRuntime --> External

    APIRegistry --> Gateway
    EventCatalogue --> Kafka
    ConnectorRegistry --> ConnectorRuntime
    PartnerOps --> ConnectorRegistry
```

---

## 8. Integration Mechanism Selection

### 8.1 REST

Use REST when:

- caller requires immediate response;
- operation is a command;
- authoritative query is required;
- external provider expects request-response;
- Temporal Activity needs service interaction;
- AI tool invokes a governed capability.

### 8.2 Kafka

Use Kafka when:

- a completed fact must be distributed;
- multiple consumers react independently;
- producer must not wait for consumers;
- read models need updating;
- analytics or external notifications need events;
- eventual consistency is acceptable.

### 8.3 Temporal

Use Temporal when:

- process spans multiple services;
- process lasts beyond one request;
- retries must survive restart;
- timers or waiting are required;
- compensation is required;
- external systems are unreliable;
- human approval is required.

---

## 9. Mechanism Decision Matrix

| Requirement | REST | Kafka | Temporal |
|---|---:|---:|---:|
| Immediate authoritative response | Yes | No | Sometimes |
| Durable fact distribution | No | Yes | No |
| Multi-step durable process | No | No | Yes |
| Human approval | No | No | Yes |
| Multiple independent consumers | No | Yes | No |
| External provider call | Yes | Sometimes | Through Activity |
| Long waiting period | No | No | Yes |
| Read-model update | No | Yes | No |
| Command submission | Yes | Not by default | Start or signal |
| Replay required | Limited | Yes | Workflow replay |

---

# Part III — API Architecture

---

## 10. REST API Standards

Every REST API shall define:

- owner;
- purpose;
- base path;
- authentication;
- tenant behavior;
- permission;
- request schema;
- response schema;
- error model;
- idempotency;
- pagination;
- filtering;
- versioning;
- deprecation;
- examples;
- service objective.

---

## 11. OpenAPI

OpenAPI is the authoritative synchronous contract.

It shall be:

- stored in source control;
- validated in CI;
- reviewed;
- rendered through Swagger UI or equivalent;
- linked from service documentation;
- versioned;
- published to API Registry.

---

## 12. Internal API Boundary

Internal APIs are still contracts.

They shall not expose:

- persistence entities;
- internal table names;
- implementation-specific exceptions;
- provider-specific models without an anti-corruption boundary.

---

## 13. API Gateway

The API Gateway provides:

- controlled public entry;
- routing;
- token validation;
- tenant-context establishment;
- rate limiting;
- request-size limits;
- correlation;
- coarse route policy;
- API-version routing;
- edge telemetry.

The API Gateway does not replace final service authorization.

---

## 14. API Request Flow

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Gateway
    participant Identity
    participant Service
    participant Audit

    Client->>Gateway: REST request
    Gateway->>Identity: Validate principal and tenant
    Identity-->>Gateway: Trusted security context
    Gateway->>Service: Routed request
    Service->>Service: Validate permission and resource
    Service->>Audit: Record significant operation
    Service-->>Gateway: Standard response
    Gateway-->>Client: Response
```

---

## 15. API Versioning

Preferred strategies include:

- stable resource paths with compatible evolution;
- explicit major version in path when required;
- media-type versioning only by approved standard.

Breaking changes require:

- new major contract;
- consumer inventory;
- migration window;
- deprecation notice;
- monitoring;
- retirement approval.

---

## 16. API Idempotency

Commands that may be retried shall support idempotency.

An idempotency record shall be scoped by:

- tenant;
- caller;
- operation;
- key;
- request hash;
- expiry.

Reusing the same key with different payload shall be rejected.

---

## 17. API Pagination

Collection APIs shall use bounded pagination.

They shall define:

- maximum page size;
- default page size;
- stable sort;
- cursor or offset strategy;
- filter allowlist;
- tenant filtering;
- authorization filtering.

---

## 18. API Error Model

A common error model should include:

```text
errorCode
message
status
correlationId
details
fieldErrors
retryable
```

Internal stack traces and secrets shall never be returned.

---

# Part IV — Event Architecture

---

## 19. Event Types

### 19.1 Domain Event

Represents an internal domain fact.

### 19.2 Integration Event

Represents a fact published for external contexts or services.

### 19.3 Platform Event

Represents a platform lifecycle fact.

Examples:

- metadata published;
- tenant provisioned;
- document generated;
- AI execution completed.

---

## 20. Event Envelope

A standard envelope should include:

```text
eventId
eventType
eventVersion
occurredAt
producer
tenantId
correlationId
causationId
aggregateId
aggregateVersion
classification
payload
```

---

## 21. Event Naming

Event names shall use completed-fact language.

Examples:

- `PolicyIssued`;
- `EndorsementCompleted`;
- `ClaimRegistered`;
- `InvoiceCreated`;
- `MetadataArtifactPublished`;
- `TenantProvisioned`.

Command-like event names should be avoided unless the architecture explicitly defines a command channel.

---

## 22. Topic Design

Topic design shall consider:

- ownership;
- event family;
- partitioning;
- retention;
- security;
- consumer isolation;
- volume;
- replay.

Topic naming should include:

- environment;
- domain or platform area;
- event family;
- major version where required.

---

## 23. Partition Key

Partition keys shall preserve required ordering.

Examples:

- policy ID;
- claim ID;
- endorsement ID;
- tenant ID where tenant-level ordering is required.

A low-cardinality partition key shall be avoided when it creates hotspots.

---

## 24. Event Publication

Transactional outbox is preferred when event publication must remain consistent with database state.

```mermaid
sequenceDiagram
    autonumber
    participant Service
    participant DB
    participant Outbox
    participant Publisher
    participant Kafka

    Service->>DB: Begin transaction
    Service->>DB: Update aggregate
    Service->>Outbox: Insert event
    Service->>DB: Commit
    Publisher->>Outbox: Read unpublished event
    Publisher->>Kafka: Publish event
    Kafka-->>Publisher: Acknowledge
    Publisher->>Outbox: Mark published
```

---

## 25. Consumer Processing

Consumers shall:

- validate schema;
- validate tenant;
- validate supported version;
- deduplicate;
- process idempotently;
- classify failures;
- emit metrics;
- use dead-letter handling when required.

---

## 26. Event Compatibility

Preferred event changes are:

- additive;
- optional;
- backward-compatible.

Breaking event changes require:

- new version;
- parallel publication where needed;
- consumer migration;
- retirement plan.

---

# Part V — Temporal Integration

---

## 27. Temporal Role

Temporal coordinates long-running interactions.

It is not:

- an API Gateway;
- an event broker;
- a domain database;
- a replacement for domain services.

---

## 28. Workflow Integration Pattern

```mermaid
sequenceDiagram
    autonumber
    participant Domain
    participant Temporal
    participant Worker
    participant Service
    participant Hub
    participant Provider

    Domain->>Temporal: Start workflow
    Temporal->>Worker: Workflow task
    Worker->>Temporal: Schedule Activity
    Temporal->>Worker: Activity task
    Worker->>Service: REST command
    Service-->>Worker: Result

    alt Provider interaction
        Worker->>Hub: Registered connector operation
        Hub->>Provider: External request
        Provider-->>Hub: Response
        Hub-->>Worker: Normalized response
    end

    Worker->>Temporal: Activity result
```

---

## 29. Temporal Activity Contract

Every integration Activity shall define:

- input schema;
- output schema;
- tenant;
- service identity;
- timeout;
- retry;
- idempotency;
- error classification;
- telemetry;
- payload size;
- versioning.

---

## 30. Workflow Signals

Signals may represent:

- external approval;
- human decision;
- provider callback;
- cancellation request;
- correction;
- additional information.

Signal operations shall be authenticated, authorized, tenant-scoped, and audited.

---

# Part VI — Integration Hub Architecture

---

## 31. Integration Hub Responsibilities

Integration Hub owns:

- connector registration;
- connector runtime;
- mapping runtime;
- provider authentication;
- endpoint registration;
- partner onboarding;
- retries;
- rate limits;
- error normalization;
- external telemetry;
- dead-letter operations;
- replay support;
- partner-health views.

---

## 32. Integration Hub Non-Responsibilities

Integration Hub does not own:

- policy state;
- claim state;
- billing obligations;
- underwriting decisions;
- endorsement approval;
- domain authorization;
- domain workflow status;
- business outcome.

---

## 33. Integration Hub Logical View

```mermaid
flowchart TB
    Gateway["API Gateway"]
    APIRegistry["API Registry"]
    EventCatalogue["Event Catalogue"]
    ConnectorRegistry["Connector Registry"]
    MappingRegistry["Mapping Registry"]
    ConnectorRuntime["Connector Runtime"]
    MappingRuntime["Mapping Runtime"]
    CredentialRefs["Credential References"]
    PartnerOps["Partner Operations"]
    Monitor["Integration Monitoring"]
    Kafka["Kafka"]
    External["External Providers"]

    APIRegistry --> Gateway
    ConnectorRegistry --> ConnectorRuntime
    MappingRegistry --> MappingRuntime
    CredentialRefs --> ConnectorRuntime
    PartnerOps --> ConnectorRegistry
    PartnerOps --> MappingRegistry
    EventCatalogue --> Kafka
    Kafka --> ConnectorRuntime
    ConnectorRuntime --> MappingRuntime
    MappingRuntime --> External
    ConnectorRuntime --> Monitor
    MappingRuntime --> Monitor
    Gateway --> Monitor
```

---

# Part VII — Connector Architecture

---

## 34. Connector Definition

A connector represents a governed adapter to an external system or provider.

A connector definition shall include:

- connector ID;
- provider;
- owner;
- version;
- supported operations;
- endpoint references;
- authentication type;
- configuration schema;
- credential reference schema;
- tenant model;
- request and response schemas;
- timeout;
- retry;
- rate limit;
- health check;
- error mapping;
- deprecation.

---

## 35. Connector Operation

A connector operation may represent:

- create payment;
- query payment status;
- send email;
- verify identity;
- retrieve registry data;
- upload document;
- request signature;
- submit regulatory report;
- invoke approved AI provider.

---

## 36. Connector Runtime Flow

```mermaid
sequenceDiagram
    autonumber
    participant Caller
    participant Runtime as Connector Runtime
    participant Registry as Connector Registry
    participant SecretStore
    participant Mapping
    participant Provider

    Caller->>Runtime: Execute connector operation
    Runtime->>Registry: Resolve exact connector version
    Registry-->>Runtime: Connector policy
    Runtime->>SecretStore: Resolve scoped credential
    SecretStore-->>Runtime: Temporary credential material
    Runtime->>Mapping: Transform canonical request
    Mapping-->>Runtime: Provider request
    Runtime->>Provider: Call provider

    alt Success
        Provider-->>Runtime: Provider response
        Runtime->>Mapping: Normalize response
        Mapping-->>Runtime: Canonical result
        Runtime-->>Caller: Result
    else Failure
        Provider-->>Runtime: Error or timeout
        Runtime->>Runtime: Apply error and resilience policy
        Runtime-->>Caller: Normalized failure
    end
```

---

## 37. Connector Isolation

Provider SDKs and models shall remain inside connector implementation.

Domain services call canonical contracts.

Provider replacement should not require domain-model changes.

---

## 38. Connector Credentials

Credentials shall be:

- referenced;
- tenant-scoped where required;
- provider-scoped;
- least privilege;
- rotatable;
- audited;
- excluded from metadata and logs.

---

## 39. Connector Health

Connector health may include:

- endpoint reachability;
- authentication validity;
- provider quota;
- certificate expiry;
- last successful operation;
- latency;
- circuit state.

Health checks shall avoid performing unsafe provider actions.

---

# Part VIII — Mapping and Transformation

---

## 40. Mapping Definition

A mapping definition shall include:

- mapping ID;
- owner;
- source schema;
- target schema;
- version;
- transformation rules;
- default rules;
- required reference data;
- error behavior;
- test cases;
- classification;
- tenant scope.

---

## 41. Mapping Runtime

The Mapping Runtime performs:

- schema validation;
- field mapping;
- type conversion;
- value translation;
- structural transformation;
- reference-data lookup;
- error reporting;
- trace generation.

---

## 42. Mapping Restrictions

Mapping shall not:

- approve a claim;
- issue a policy;
- calculate authoritative premium;
- alter domain state;
- access databases directly;
- embed credentials;
- call arbitrary endpoints.

---

## 43. Mapping Versioning

Every connector execution shall record mapping version.

A mapping change may be deployed independently only when compatible with connector and canonical schemas.

---

## 44. Mapping Test

Mapping tests should include:

- valid payload;
- missing required field;
- extra field;
- invalid type;
- null handling;
- code translation;
- date and timezone;
- tenant-specific reference data;
- provider error payload;
- backward compatibility.

---

# Part IX — Partner Onboarding

---

## 45. Partner Onboarding Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> DueDiligence
    DueDiligence --> Contracting
    Contracting --> Sandbox
    Sandbox --> Certification
    Certification --> ProductionReady
    ProductionReady --> Active
    Active --> Suspended
    Suspended --> Active
    Active --> Deprecated
    Deprecated --> Retired
    Retired --> [*]
```

---

## 46. Onboarding Requirements

Partner onboarding shall define:

- business owner;
- technical owner;
- purpose;
- data exchanged;
- tenant model;
- security;
- authentication;
- endpoint;
- OpenAPI or schema;
- rate limits;
- retry;
- support contact;
- sandbox;
- certification tests;
- production approval;
- deprecation.

---

## 47. Sandbox

A partner sandbox shall use:

- synthetic data;
- non-production credentials;
- rate limits;
- isolated endpoints;
- test callbacks;
- test event topics;
- observable transactions.

---

## 48. Certification

Certification shall verify:

- authentication;
- schema compliance;
- tenant behavior;
- idempotency;
- error handling;
- retry behavior;
- callback security;
- performance;
- support process;
- data protection.

---

# Part X — External Authentication

---

## 49. Supported Authentication Patterns

External integration may use:

- OAuth-based client credentials;
- signed tokens;
- mutual TLS;
- API key where justified;
- signed payload;
- provider-specific approved mechanism.

---

## 50. Authentication Selection

Selection shall consider:

- provider capability;
- security risk;
- rotation;
- tenant scope;
- non-repudiation;
- operational support.

---

## 51. Inbound Authentication

Inbound partner requests shall validate:

- credential;
- issuer;
- audience;
- certificate;
- timestamp;
- signature;
- replay window;
- tenant association;
- endpoint permission.

---

# Part XI — Reliability and Resilience

---

## 52. Timeout Policy

Every external and internal REST call shall define:

- connection timeout;
- request timeout;
- total deadline;
- caller timeout budget.

---

## 53. Retry Policy

Retries shall be:

- bounded;
- delayed;
- randomized;
- error-aware;
- idempotency-aware;
- observable.

Business rejections are not retryable technical failures.

---

## 54. Circuit Breaker

Circuit breakers shall isolate failing providers or services.

Circuit states include:

- closed;
- open;
- half-open.

State changes shall emit metrics and alerts.

---

## 55. Rate Limiting

Rate limits may apply by:

- tenant;
- connector;
- provider;
- operation;
- service identity;
- consumer;
- cost class.

---

## 56. Bulkhead

Bulkheads may isolate:

- provider thread pools;
- connector queues;
- tenant tiers;
- high-cost operations;
- document jobs;
- AI model calls.

---

## 57. Fallback

Fallback may include:

- alternative provider;
- cached reference data;
- manual review;
- delayed execution;
- queueing;
- controlled failure.

Fallback shall not weaken domain validation or security.

---

# Part XII — Dead-Letter Handling

---

## 58. Dead-Letter Categories

Dead-letter handling may apply to:

- Kafka consumer failures;
- provider callback failures;
- mapping failures;
- document delivery failures;
- notification failures;
- integration workflow failures.

---

## 59. Dead-Letter Record

A dead-letter record shall include:

- record ID;
- tenant;
- source;
- event or operation reference;
- connector version;
- mapping version;
- failure classification;
- sanitized error;
- first failure;
- last failure;
- retry count;
- owner;
- status;
- replay eligibility.

---

## 60. Dead-Letter Workflow

```mermaid
flowchart LR
    Failure["Permanent Processing Failure"]
    Record["Create Dead-Letter Record"]
    Alert["Notify Owner"]
    Diagnose["Diagnose"]
    Correct["Correct Data, Mapping, or Service"]
    Approve["Approve Replay"]
    Replay["Replay"]
    Verify["Verify Outcome"]
    Close["Close Record"]

    Failure --> Record --> Alert --> Diagnose --> Correct --> Approve --> Replay --> Verify --> Close
```

---

## 61. Dead-Letter Ownership

Each dead-letter stream shall have:

- technical owner;
- business owner where business correction is needed;
- response target;
- runbook;
- dashboard;
- escalation.

---

# Part XIII — Replay

---

## 62. Replay Principle

Replay is a privileged operational action.

It shall not be treated as an ordinary retry button.

---

## 63. Replay Request

A replay request shall specify:

- requester;
- reason;
- tenant;
- topic or connector;
- event IDs or range;
- mapping and connector version;
- expected effect;
- idempotency confirmation;
- rate limit;
- approval.

---

## 64. Replay Execution

Replay shall:

- preserve original event reference;
- create new replay correlation;
- record operator;
- use approved version;
- apply throttling;
- validate tenant;
- monitor outcome;
- produce evidence.

---

## 65. Replay Restrictions

Replay shall be blocked when:

- effect is not idempotent;
- tenant scope is unclear;
- target version is incompatible;
- business state has changed incompatibly;
- required approval is absent;
- legal or retention restriction applies.

---

# Part XIV — Tenant Integration

---

## 66. Tenant-Specific Integration

A tenant may have:

- provider selection;
- endpoint configuration;
- credentials;
- rate limits;
- mapping overlays;
- notification provider;
- regulatory routing.

Tenant-specific integration shall use governed configuration and artifacts.

---

## 67. Shared Connector, Tenant Configuration

A shared connector may serve many tenants.

The runtime shall resolve:

- tenant;
- connector version;
- configuration;
- credential reference;
- mapping;
- provider route;
- rate policy.

---

## 68. Dedicated Connector

A dedicated connector deployment may be used when:

- tenant contract requires isolation;
- provider network access is unique;
- credentials require dedicated runtime;
- volume or risk justifies it.

---

## 69. Cross-Tenant Protection

Integration logs, queues, dead letters, replay, and dashboards shall remain tenant-scoped.

Cross-tenant operations require privileged authorization.

---

# Part XV — Security and Privacy

---

## 70. External Input Validation

External input is untrusted.

Validation includes:

- schema;
- size;
- type;
- signature;
- timestamp;
- tenant;
- business reference;
- supported version;
- classification.

---

## 71. Data Minimization

Integration payloads shall contain only required data.

Large files should use object references.

Secrets and full payment credentials shall not be included in events.

---

## 72. Logging and Redaction

Integration logs shall redact:

- access tokens;
- API keys;
- personal data where unnecessary;
- payment details;
- private keys;
- sensitive documents.

---

## 73. Egress Control

External egress should be restricted to:

- registered endpoints;
- approved DNS names;
- approved ports;
- approved providers.

---

# Part XVI — Integration Observability

---

## 74. Correlation

Integration correlation should link:

- incoming request;
- domain command;
- workflow;
- connector call;
- provider request;
- callback;
- Kafka event;
- dead-letter record;
- replay.

---

## 75. Metrics

### 75.1 API Metrics

- request count;
- latency;
- errors;
- authentication failures;
- rate-limit events;
- version usage.

### 75.2 Event Metrics

- publication count;
- publication failure;
- consumer lag;
- processing latency;
- duplicate count;
- dead-letter count.

### 75.3 Connector Metrics

- request count;
- provider latency;
- timeout;
- retry;
- circuit state;
- mapping failure;
- quota usage;
- authentication failure.

### 75.4 Replay Metrics

- replay requests;
- replay success;
- replay failure;
- replay volume;
- replay age.

---

## 76. Integration Dashboard

An integration dashboard should show:

- partner health;
- connector health;
- provider latency;
- failure rate;
- event lag;
- dead letters;
- replay status;
- certificate expiry;
- credential expiry;
- tenant impact.

---

## 77. Integration Audit

Audit-worthy actions include:

- connector registration;
- mapping publication;
- credential rotation;
- partner activation;
- replay approval;
- replay execution;
- endpoint change;
- rate-limit override;
- connector suspension.

---

# Part XVII — Integration Testing

---

## 78. Contract Tests

Contract tests shall verify:

- OpenAPI compatibility;
- authentication;
- tenant behavior;
- error model;
- idempotency;
- pagination;
- event schema;
- connector schema;
- mapping schema.

---

## 79. Connector Tests

Connector tests should include:

- successful operation;
- timeout;
- authentication failure;
- rate limit;
- malformed response;
- provider business rejection;
- retryable failure;
- circuit-breaker opening;
- mapping failure;
- credential rotation.

---

## 80. Event Tests

Event tests should include:

- publication after transaction;
- duplicate delivery;
- ordering;
- unsupported version;
- tenant mismatch;
- malformed payload;
- consumer restart;
- lag recovery;
- dead-letter;
- replay.

---

## 81. Temporal Integration Tests

Tests shall verify:

- Activity timeout;
- retry;
- idempotency;
- provider outage;
- signal authorization;
- cancellation;
- compensation;
- replay compatibility;
- tenant propagation.

---

## 82. Partner Certification Tests

Partner certification shall verify:

- endpoint reachability;
- authentication;
- schema;
- idempotency;
- callback;
- rate limit;
- support contact;
- production readiness.

---

# Part XVIII — Governance

---

## 83. Integration Governance

Integration Governance owns:

- API standards;
- Event Catalogue;
- connector admission;
- mapping standards;
- partner onboarding;
- replay policy;
- integration exceptions;
- deprecation.

---

## 84. Integration Review Triggers

Review is required for:

- new public API;
- new partner;
- new connector;
- new event family;
- new external authentication method;
- new replay capability;
- new sensitive-data exchange;
- new provider-specific protocol;
- new cross-tenant integration.

---

## 85. API Registry

The API Registry shall contain:

- API ID;
- owner;
- OpenAPI;
- environment;
- authentication;
- tenant model;
- consumers;
- support status;
- deprecation.

---

## 86. Event Catalogue

The Event Catalogue shall contain:

- event ID;
- owner;
- producer;
- schema;
- topic;
- partition key;
- tenant model;
- consumers;
- retention;
- replay guidance;
- compatibility.

---

## 87. Connector Registry

The Connector Registry shall contain:

- connector ID;
- provider;
- owner;
- version;
- operations;
- authentication;
- tenant model;
- configuration schema;
- health;
- deprecation;
- runbook.

---

## 88. Integration Fitness Functions

Automated controls should verify:

- every REST API has OpenAPI;
- every event has schema and owner;
- every connector has registered endpoint;
- no credentials appear in metadata;
- every tenant-scoped event has tenant ID;
- every replay operation is audited;
- every consumer is idempotent;
- every external call has timeout;
- every retry policy is bounded;
- every connector has health and runbook;
- no integration component writes domain databases directly;
- no provider model appears in domain API contracts without approval.

---

# Part XIX — Integration Risks

---

## 89. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INT-001 | Integration Hub owns business logic | Centralized coupling | Domain ownership review |
| INT-002 | Provider model leaks into domain | Vendor lock-in | Anti-corruption layer |
| INT-003 | Unbounded retry | Provider overload | Bounded retry policy |
| INT-004 | Replay duplicates business effect | Data corruption | Idempotency and approval |
| INT-005 | Tenant context lost | Cross-tenant breach | End-to-end validation |
| INT-006 | Credentials embedded in metadata | Security breach | Secret references |
| INT-007 | Mapping becomes hidden rule engine | Incorrect ownership | Mapping restrictions |
| INT-008 | Breaking API change | Consumer outage | Versioning and migration |
| INT-009 | Event schema drift | Consumer failure | Registry and CI validation |
| INT-010 | Dead letters have no owner | Permanent data loss | Ownership and runbooks |
| INT-011 | Provider outage causes cascading failure | Availability degradation | Timeout, circuit breaker, Temporal |
| INT-012 | External input is trusted | Injection or fraud | Validation and anti-corruption |

---

# Part XX — Decisions Confirmed

---

## 90. Integration Decisions

This document confirms:

1. REST and OpenAPI are mandatory for synchronous APIs.
2. Kafka is the primary durable event backbone.
3. Temporal coordinates long-running integration processes.
4. Integration Hub does not own domain state.
5. Provider-specific models remain behind connectors and mappings.
6. Transactional outbox is preferred for reliable event publication.
7. Event delivery is treated as at least once.
8. Consumers are idempotent.
9. Connectors use registered endpoints and secret references.
10. Mapping performs transformation, not business approval.
11. Replay is privileged and governed.
12. Dead-letter handling has explicit ownership.
13. Partner onboarding includes sandbox and certification.
14. Tenant context is preserved end to end.
15. Integration observability is mandatory.

---

# Part XXI — Follow-On Documents

---

## 91. Follow-On Architecture Views

- `08-observability-architecture.md`
- `09-tenancy-architecture.md`
- `10-disaster-recovery-architecture.md`

---

## 92. Follow-On Integration Specifications

- `integration-hub/01-hub-vision.md`
- `integration-hub/02-hub-logical-architecture.md`
- `integration-hub/03-connector-model.md`
- `integration-hub/04-mapping-runtime.md`
- `integration-hub/05-api-registry.md`
- `integration-hub/06-event-catalogue.md`
- `integration-hub/07-partner-onboarding.md`
- `integration-hub/08-integration-monitoring.md`
- API design standard;
- event design standard;
- replay runbook;
- dead-letter runbook;
- connector SDK;
- partner certification checklist.

---

# Part XXII — Review and Approval

---

## 93. Review Questions

1. Are REST, Kafka, and Temporal roles distinct?
2. Are API standards complete?
3. Is the event model governed?
4. Are connector responsibilities clear?
5. Are provider models isolated?
6. Is mapping prevented from becoming business logic?
7. Is partner onboarding complete?
8. Are authentication patterns sufficient?
9. Are retries and circuit breakers bounded?
10. Are dead-letter and replay processes safe?
11. Is tenant context preserved?
12. Are credentials protected?
13. Is observability complete?
14. Are contract tests sufficient?
15. Are partner certification tests practical?
16. Is Integration Hub prevented from owning domain state?
17. Are registries and catalogues complete?
18. Are governance fitness functions enforceable?
19. Is the design practical for Docker Compose?
20. Are unresolved issues recorded as ADRs or risks?

---

## 94. Approval Criteria

This document may move from `Draft` to `Review` when:

- integration principles are accepted;
- mechanism selection is accepted;
- API and event architectures are accepted;
- Temporal integration is accepted;
- Integration Hub decomposition is accepted;
- connector and mapping models are accepted;
- partner onboarding is accepted;
- reliability, dead-letter, replay, tenancy, security, observability, and testing are accepted.

This document may move from `Review` to `Approved` when:

- Integration Architect approves;
- Enterprise Platform Architect approves;
- Domain Architects approve;
- Security Architect approves;
- Data Architect approves;
- Operations Architect approves;
- partner-onboarding ownership is assigned;
- API, event, and connector registries are established;
- required integration ADRs and standards are accepted.

---

## 95. References

### 95.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- [`05-security-architecture.md`](./05-security-architecture.md)
- [`06-data-architecture.md`](./06-data-architecture.md)
- foundation documents listed in Section 2;
- `08-observability-architecture.md`;
- `09-tenancy-architecture.md`;
- `10-disaster-recovery-architecture.md`.

### 95.2 External References

- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Domain-Driven Design by Eric Evans
- OpenAPI Specification
- AsyncAPI Specification
- Apache Kafka design concepts
- Temporal durable-execution concepts
- Resilience4j
- OpenTelemetry
- Docker Compose Specification
