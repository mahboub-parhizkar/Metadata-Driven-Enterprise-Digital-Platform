# Master Architecture Authoring Prompt
Version: 1.1.2  
Status: Approved  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Document Purpose

This document is the authoritative master prompt, architecture-authoring contract, and documentation governance specification for the `enterprise-platform-architecture` repository.

It defines:

- the architectural mission of the platform;
- the boundaries between platform capabilities and business-domain capabilities;
- the mandatory architectural principles to be applied across all services and applications;
- the required technology constraints;
- the standards for metadata-driven design;
- the separation of design-time and runtime responsibilities;
- the documentation structure and chapter format;
- the rules for diagrams, APIs, events, data models, deployment models, and security documentation;
- the repository generation order;
- the quality gates that every architecture document must satisfy;
- the continuation protocol used when authoring the repository incrementally;
- the conditions under which architectural patterns may or may not be applied;
- the required level of rigor for decisions intended to remain valid over a ten-year platform lifecycle.

This file is not a high-level summary. It is the governing specification for all subsequent architecture documents. Where a later document conflicts with this file, the conflict must be resolved explicitly through an Architecture Decision Record rather than by silently deviating from this specification.

---

## 2. Normative Language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** are to be interpreted as normative architectural requirements.

| Term | Meaning |
|---|---|
| MUST / REQUIRED / SHALL | A mandatory requirement. Deviations require an approved Architecture Decision Record. |
| MUST NOT / SHALL NOT | A prohibited design choice unless an approved Architecture Decision Record explicitly authorizes an exception. |
| SHOULD / RECOMMENDED | The expected default. A deviation must be justified in the relevant document. |
| SHOULD NOT | A discouraged approach. Its use requires a documented trade-off analysis. |
| MAY / OPTIONAL | A permitted approach that is not mandatory. |

---

## 3. Architecture Mission

The platform SHALL be designed as a long-lived, metadata-driven, cloud-native, multi-tenant Enterprise Digital Platform capable of supporting multiple business domains without requiring modification to the platform kernel.

Insurance is the first supported domain. The architecture MUST allow future domains to be introduced through independent domain services and domain-specific metadata packages, including but not limited to:

- banking;
- healthcare;
- government;
- logistics;
- enterprise resource planning;
- customer relationship management;
- telecommunications;
- utilities;
- retail;
- manufacturing;
- education;
- public-sector case management.

The platform itself MUST remain domain-neutral. Business-specific logic MUST be implemented in domain services, domain modules, domain metadata packages, or domain extension points. Generic capabilities MUST be implemented once as platform services and reused by all domains.

The platform SHALL be architected for a minimum ten-year lifecycle. Architectural decisions MUST therefore prioritize:

1. long-term maintainability;
2. explicit boundaries;
3. evolvability;
4. operational resilience;
5. data ownership clarity;
6. technology replaceability;
7. compatibility management;
8. security by design;
9. observability by default;
10. controlled extensibility;
11. avoidance of hidden coupling;
12. avoidance of domain leakage into the platform kernel.

---

## 4. Platform Vision Statement

The platform is a configurable enterprise application foundation in which business solutions are assembled from:

- reusable platform services;
- domain services;
- metadata definitions;
- workflows;
- rules;
- decisions;
- expressions;
- APIs;
- mappings;
- events;
- user interfaces;
- integrations;
- reports;
- document templates;
- security policies;
- tenant-specific configuration.

The platform SHALL support both professional development and low-code composition. Low-code capability MUST NOT bypass architectural boundaries, security controls, release governance, testing requirements, or runtime isolation.

The platform SHALL provide a stable runtime kernel while allowing controlled evolution of:

- product definitions;
- forms;
- business processes;
- business rules;
- decision tables;
- integrations;
- document templates;
- dashboards;
- reports;
- notification templates;
- tenant overrides;
- domain-specific extensions.

---

## 5. Primary Architecture Outcomes

The architecture repository SHALL enable engineering, product, security, operations, data, integration, and governance teams to answer the following questions unambiguously:

1. What constitutes the platform kernel?
2. Which capabilities are generic platform services?
3. Which capabilities belong to a business domain?
4. Which services own which data?
5. How is metadata authored, versioned, validated, published, activated, and executed?
6. How are design-time components separated from runtime components?
7. How do services communicate synchronously and asynchronously?
8. Which APIs are public, partner-facing, internal, administrative, or runtime-only?
9. Which events are domain events, integration events, audit events, telemetry events, or platform lifecycle events?
10. How are tenants isolated?
11. How are authorization decisions enforced?
12. How are platform extensions introduced without modifying core services?
13. How are backward compatibility and metadata compatibility maintained?
14. How are workflows, rules, decisions, and expressions executed deterministically?
15. How are failures detected, contained, retried, compensated, and audited?
16. How is the platform packaged, composed, deployed, and operated through Docker Compose, and what future conditions would justify adopting a cluster orchestrator?
17. How are releases promoted between environments?
18. How are configuration, secrets, and feature flags managed?
19. How are data residency, privacy, retention, and deletion requirements implemented?
20. How can a new business domain be added without changing the platform kernel?

---

## 6. Scope

### 6.1 In Scope

The architecture book SHALL cover:

- enterprise architecture;
- platform architecture;
- solution architecture;
- domain-driven design;
- service decomposition;
- metadata architecture;
- runtime architecture;
- design-time architecture;
- integration architecture;
- identity and access architecture;
- security architecture;
- data architecture;
- event architecture;
- API architecture;
- deployment architecture;
- observability architecture;
- reliability architecture;
- testing architecture;
- release architecture;
- tenant architecture;
- extensibility architecture;
- low-code architecture;
- artificial intelligence enablement;
- governance;
- architecture decision records;
- reference implementations;
- domain onboarding;
- insurance-domain architecture;
- development standards;
- operational standards;
- documentation standards.

### 6.2 Out of Scope for the Platform Kernel

The following MUST NOT be embedded in generic platform services:

- insurance policy semantics;
- insurance proposal semantics;
- claim adjudication logic;
- premium calculation logic specific to insurance;
- banking account semantics;
- healthcare patient-care semantics;
- government case-specific semantics;
- logistics shipment semantics;
- domain-specific party classifications;
- domain-specific accounting rules;
- domain-specific regulatory rules;
- domain-specific terminology presented as generic platform terminology.

A platform service MAY provide a generic capability used by a domain. For example:

- the Rule Engine MAY execute insurance underwriting rules;
- the Workflow Engine MAY orchestrate a claims process;
- the Document Service MAY generate a policy schedule;
- the Notification Service MAY send renewal reminders;
- the Decision Engine MAY evaluate an underwriting decision table.

However, the generic service MUST NOT own the insurance meaning of those artifacts.

---

## 7. Architectural Context

The initial platform consists of three major applications and a set of independent platform services.

### 7.1 Product Studio

Product Studio is a design-time application. It creates and manages metadata. It MUST NOT execute production business logic.

Product Studio SHALL include designers for:

- products;
- forms;
- fields;
- rules;
- workflows;
- decisions;
- decision tables;
- expressions;
- APIs;
- mappings;
- notifications;
- document templates;
- reports;
- dashboards;
- lookups;
- integration contracts;
- schemas;
- data models;
- tenant overlays;
- localization;
- feature definitions;
- security policies where delegated administration is allowed.

Product Studio MAY provide preview and simulation functions. Preview and simulation MUST invoke isolated runtime services or dedicated sandbox runtimes. Product Studio MUST NOT contain a second, inconsistent implementation of runtime behavior.

### 7.2 Integration Hub

Integration Hub is the platform’s integration management and execution environment.

It SHALL be responsible for:

- API gateway capabilities;
- REST exposure and consumption;
- Kafka integration;
- RabbitMQ integration where required;
- connector management;
- mapping;
- transformation;
- mediation;
- routing;
- protocol adaptation;
- external-system integration;
- API registry;
- connector registry;
- integration monitoring;
- integration runtime;
- integration policy enforcement;
- message validation;
- schema compatibility;
- partner onboarding;
- throttling;
- integration replay;
- dead-letter handling;
- idempotency;
- secure credential use.

Integration Hub MUST NOT become a centralized business-logic layer. Business decisions belong in domain services, the Rule Engine, the Decision Engine, or workflows, depending on ownership and semantics.

### 7.3 Insurance Core

Insurance Core is the first domain implementation. It is not the platform.

Insurance Core SHALL contain insurance-specific domain services, initially including:

- proposal;
- policy;
- endorsement;
- claims;
- billing;
- renewals;
- cancellation;
- collections.

Insurance Core MUST NOT own generic capabilities such as:

- identity;
- notifications;
- files;
- document generation;
- search infrastructure;
- workflow execution;
- generic rules;
- generic decisions;
- metadata storage;
- audit infrastructure;
- scheduling infrastructure;
- integration runtime;
- generic reporting infrastructure.

Insurance Core MAY own insurance-specific templates, metadata, policies, adapters, read models, and rules that are executed by platform services.

---

## 8. High-Level Platform Model

```mermaid
flowchart TB
    subgraph Channels["Experience and Channel Layer"]
        Web["React Web Applications"]
        Mobile["Mobile Applications"]
        Partner["Partner Portals"]
        Admin["Administration Consoles"]
        APIConsumers["External API Consumers"]
    end

    subgraph DesignTime["Design-Time Plane"]
        Studio["Product Studio"]
        Designers["Metadata Designers"]
        Validation["Design-Time Validation"]
        Registry["Artifact Registry"]
        Publisher["Metadata Publisher"]
    end

    subgraph ControlPlane["Platform Control Plane"]
        Identity["Identity Platform"]
        Config["Configuration Service"]
        Metadata["Metadata Service"]
        Tenant["Tenant Management"]
        Feature["Feature Management"]
        Governance["Governance Services"]
    end

    subgraph RuntimePlane["Platform Runtime Plane"]
        Rules["Business Rule Engine"]
        Workflow["Workflow Engine"]
        Decision["Decision Engine"]
        Expression["Expression Engine"]
        Notification["Notification Service"]
        Document["Document Service"]
        Search["Search Service"]
        Reporting["Reporting Service"]
        Scheduler["Scheduler"]
        Audit["Audit Service"]
        IntegrationRuntime["Integration Runtime"]
        FileStorage["File Storage"]
    end

    subgraph DomainPlane["Business Domain Plane"]
        Insurance["Insurance Core"]
        Banking["Future Banking Services"]
        Healthcare["Future Healthcare Services"]
        Government["Future Government Services"]
        OtherDomains["Other Domain Services"]
    end

    subgraph IntegrationPlane["Integration Plane"]
        Gateway["API Gateway"]
        EventBus["Kafka Event Bus"]
        Connectors["External Connectors"]
        External["External Systems"]
    end

    Channels --> Gateway
    Studio --> Designers
    Designers --> Validation
    Validation --> Registry
    Registry --> Publisher
    Publisher --> Metadata
    Publisher --> EventBus

    Gateway --> ControlPlane
    Gateway --> RuntimePlane
    Gateway --> DomainPlane

    RuntimePlane --> Metadata
    DomainPlane --> RuntimePlane
    DomainPlane --> EventBus
    RuntimePlane --> EventBus
    EventBus --> IntegrationRuntime
    IntegrationRuntime --> Connectors
    Connectors --> External

    Identity --> Channels
    Identity --> RuntimePlane
    Identity --> DomainPlane
```

---

## 9. Mandatory Architecture Principles

### 9.1 Platform and Domain Separation

The platform SHALL provide generic execution capabilities. Domain services SHALL provide business meaning.

A capability is a platform capability when all of the following are true:

- it is useful across multiple domains;
- its business semantics can remain domain-neutral;
- it can be consumed through a stable contract;
- its lifecycle can be governed independently;
- it does not require ownership of domain aggregates;
- its runtime behavior can be configured through metadata or policy.

A capability belongs to a domain when one or more of the following are true:

- it enforces a domain invariant;
- it changes a domain aggregate;
- it uses domain-specific terminology that carries business meaning;
- it owns a business lifecycle;
- it requires domain-specific consistency;
- it publishes domain events;
- it is accountable for a domain outcome.

### 9.2 Explicit Bounded Contexts

Every domain service and platform service MUST belong to a clearly named bounded context.

Each bounded-context document MUST define:

- purpose;
- business or platform capability;
- ubiquitous language;
- aggregate boundaries;
- commands;
- queries;
- events;
- invariants;
- data ownership;
- external dependencies;
- context map relationships;
- anti-corruption requirements;
- extension points;
- tenant behavior.

No service may be introduced solely because a technical noun exists. Service boundaries MUST be justified through ownership, lifecycle, scaling, security, release cadence, or consistency requirements.

### 9.3 Independent Data Ownership

Each service MUST own its operational data.

Services MUST NOT read or write another service’s database tables directly.

Cross-service data access SHALL occur through:

- service APIs;
- events;
- replicated read models;
- governed data products;
- approved analytical pipelines.

Shared databases MUST NOT be used as an integration mechanism.

A physical PostgreSQL cluster MAY host multiple logical databases or schemas for operational efficiency, but ownership, credentials, migrations, and access policies MUST remain isolated per service.

### 9.4 Design-Time and Runtime Separation

Every configurable capability MUST distinguish between:

- authoring;
- validation;
- review;
- approval;
- publication;
- activation;
- execution;
- monitoring;
- retirement.

Design-time applications MUST create artifacts. Runtime services MUST execute artifacts.

Design-time and runtime MAY share canonical schemas and SDKs. They MUST NOT share mutable operational state or rely on direct database access to each other.

### 9.5 API-First and Event-First Contracts

Every service MUST define contracts before implementation.

Synchronous APIs SHALL use REST for both internal and external communication and SHALL be described with OpenAPI.

The platform SHALL maintain one synchronous API style unless a future Architecture Decision Record demonstrates that another protocol is operationally necessary. Internal APIs MUST receive the same contract governance, compatibility controls, security review, and documentation discipline as external APIs.

Asynchronous contracts SHALL be described with:

- AsyncAPI or an equivalent governed event specification;
- explicit schema definitions;
- compatibility rules;
- ownership metadata;
- retention and replay expectations.

Contract definitions MUST be version controlled and validated automatically.

### 9.6 Metadata-Driven, Not Metadata-Only

Metadata SHALL be used for capabilities that require configuration, composition, tenant variation, or controlled runtime interpretation.

Metadata MUST NOT replace code where code provides safer, clearer, or more maintainable behavior.

The architecture SHALL distinguish:

- stable platform code;
- domain code;
- executable metadata;
- descriptive metadata;
- tenant configuration;
- deployment configuration;
- operational state.

A metadata-driven design MUST include:

- schema governance;
- versioning;
- publication;
- validation;
- dependency management;
- compatibility checking;
- deterministic execution;
- observability;
- rollback;
- auditability.

### 9.7 Long-Term Maintainability Over Local Convenience

The architecture MUST reject shortcuts that create hidden coupling, including:

- shared domain models across bounded contexts;
- direct database integration;
- generic “utility” services with undefined ownership;
- central orchestration of all business behavior;
- hardcoded tenant conditions;
- runtime evaluation of ungoverned scripts;
- unversioned metadata;
- unversioned APIs;
- unowned events;
- duplicated rule implementations;
- business logic in controllers;
- business logic in UI components;
- workflow definitions that bypass domain invariants.

### 9.8 Security by Design

Security SHALL be part of every architecture chapter.

All services MUST apply:

- authentication;
- authorization;
- tenant isolation;
- least privilege;
- secure service identity;
- encryption in transit;
- encryption at rest where required;
- audit logging;
- secret management;
- input validation;
- output protection;
- data classification;
- privacy controls;
- rate limiting where applicable.

Authorization MUST be enforced by the resource-owning service even when requests have passed through a gateway.

### 9.9 Observability by Default

Every runtime component MUST emit sufficient telemetry for:

- request tracing;
- event tracing;
- metadata execution tracing;
- rule evaluation tracing;
- workflow instance tracing;
- integration tracing;
- security monitoring;
- performance analysis;
- business process monitoring;
- capacity management;
- incident response.

Telemetry MUST include correlation identifiers and tenant context where permitted.

### 9.10 Controlled Extensibility

Extension points MUST be explicit, versioned, secure, testable, and observable.

Permitted extension mechanisms MAY include:

- metadata packages;
- domain plugins;
- provider interfaces;
- strategy implementations;
- event subscribers;
- connector SDKs;
- rule functions;
- workflow activities;
- UI extension points;
- report providers;
- document renderers;
- tenant overlays.

Extensions MUST NOT use reflection, database access, classpath injection, or unrestricted scripting as an uncontrolled bypass around service contracts.

---

## 10. Technology Baseline

### 10.1 Backend

The default backend technology stack SHALL be:

| Technology | Purpose |
|---|---|
| Java 21 | Primary implementation language |
| Spring Boot | Application framework |
| Spring Security | Authentication and authorization integration |
| Spring Data | Data-access abstraction where appropriate |
| Spring Kafka | Kafka integration |
| REST | Standard synchronous protocol for internal and external APIs |
| PostgreSQL | Transactional relational persistence |
| MongoDB | Document-oriented metadata or content storage where justified |
| Redis | Caching, ephemeral coordination, distributed rate state, or short-lived data |
| Kafka | Durable event streaming and integration events |
| RabbitMQ | Optional queue-based messaging where routing or work-queue semantics justify its use |
| Docker | Container packaging |
| Docker Compose | Current container composition and deployment baseline |
| Temporal Server and Temporal Java SDK | Durable workflow orchestration, initially for insurance endorsement processes |
| OpenTelemetry | Distributed tracing and telemetry instrumentation |
| Flyway or Liquibase | Database migration management |
| Testcontainers | Integration testing |
| Resilience4j | Application-level resilience where appropriate |

Technology use MUST be justified by workload characteristics. The presence of a technology in the baseline does not require every service to use it.

### 10.2 Frontend

The default frontend technology stack SHALL be:

| Technology | Purpose |
|---|---|
| React | Web application framework |
| TypeScript | Statically typed frontend language |
| Mantine UI | Primary component library |
| OpenAPI-generated clients | REST client generation |
| React Query or equivalent | Server-state synchronization |
| Form and schema libraries | Metadata-driven form rendering |
| Frontend observability SDK | User-experience and error telemetry |

Frontend architecture MUST separate:

- application shell;
- design-time editors;
- runtime renderers;
- domain user interfaces;
- shared platform UI capabilities;
- generated clients;
- authorization-aware navigation;
- tenant branding;
- localization.

### 10.3 Technology Replacement Principle

Business semantics MUST NOT be tightly coupled to a vendor or framework.

Adapters SHALL isolate:

- databases;
- message brokers;
- identity providers;
- object storage;
- search engines;
- document renderers;
- notification providers;
- workflow products;
- cloud-provider services.

Replacement cost MUST be evaluated in relevant Architecture Decision Records.

---

## 11. Architecture Styles and Pattern Policy

### 11.1 Domain-Driven Design

Domain-Driven Design SHALL be used to identify:

- subdomains;
- bounded contexts;
- aggregates;
- entities;
- value objects;
- domain services;
- domain events;
- repositories;
- policies;
- specifications;
- context relationships;
- anti-corruption layers.

DDD MUST NOT be reduced to naming packages `domain`, `application`, and `infrastructure`. The architecture documents MUST explain actual business boundaries and invariants.

### 11.2 Clean Architecture

Business and platform policies MUST be independent of delivery mechanisms and infrastructure.

The default dependency direction SHALL be:

```mermaid
flowchart LR
    Adapters["Inbound and Outbound Adapters"] --> Application["Application Layer"]
    Application --> Domain["Domain or Platform Policy Layer"]
    Infrastructure["Infrastructure Implementations"] --> Application
    Infrastructure --> Domain
```

The domain or policy layer MUST NOT depend on:

- Spring;
- HTTP;
- Kafka;
- database drivers;
- container runtime and deployment topology;
- user-interface frameworks;
- vendor SDKs.

Pragmatic exceptions MAY be approved for data-transfer annotations or serialization support, but such exceptions MUST be documented.

### 11.3 Hexagonal Architecture

Each independently deployable service SHALL expose ports and use adapters.

Typical inbound adapters include:

- REST controllers;
- Kafka consumers;
- scheduled-job triggers;
- command-line administration;
- workflow activity handlers.

Typical outbound adapters include:

- repositories;
- event publishers;
- identity clients;
- metadata clients;
- file-storage clients;
- external connectors;
- notification providers.

### 11.4 Event-Driven Architecture

Events SHALL be used where temporal decoupling, independent reaction, integration, auditability, or scalable distribution is required.

Events MUST NOT be used merely to avoid designing a clear synchronous contract.

Every event MUST have:

- an owner;
- a semantic name;
- a version;
- a schema;
- a publication condition;
- delivery guarantees;
- ordering expectations;
- retention expectations;
- idempotency guidance;
- privacy classification;
- tenant context;
- correlation metadata;
- compatibility policy.

### 11.5 CQRS

CQRS SHOULD be applied when command and query models have materially different:

- consistency needs;
- performance profiles;
- authorization rules;
- scaling characteristics;
- data shapes;
- lifecycle requirements.

CQRS MUST NOT be introduced merely to create more classes or services.

### 11.6 Event Sourcing

Event sourcing MAY be used only when the business or platform capability requires:

- complete historical reconstruction;
- temporal queries;
- audit-grade state evolution;
- complex retroactive recalculation;
- reliable replay;
- alternate projections;
- strong domain-event semantics.

Event sourcing MUST NOT be selected solely because Kafka is available.

Any event-sourced bounded context MUST document:

- aggregate stream boundaries;
- snapshot policy;
- event-version strategy;
- upcasting;
- projection rebuild;
- personal-data handling;
- deletion and redaction implications;
- concurrency control;
- expected stream size;
- disaster recovery.

### 11.7 Orchestration and Choreography

Business processes MAY use:

- orchestration through the Workflow Engine;
- choreography through events;
- a hybrid approach.

The choice MUST be based on:

- process visibility;
- consistency;
- participant autonomy;
- compensation requirements;
- timeout handling;
- audit requirements;
- change frequency;
- ownership.

The Workflow Engine MUST NOT become the owner of domain invariants. A workflow coordinates domain services; each domain service remains responsible for validating and applying its own state transition.

---

## 12. Design-Time and Runtime Architecture Contract

### 12.1 Lifecycle

Every executable metadata artifact SHALL follow the lifecycle below.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validating
    Validating --> Draft: Validation failed
    Validating --> Review: Validation passed
    Review --> Draft: Changes requested
    Review --> Approved
    Approved --> Published
    Published --> Active
    Active --> Superseded: New version activated
    Active --> Suspended
    Suspended --> Active
    Published --> Withdrawn
    Superseded --> Retired
    Withdrawn --> Retired
    Retired --> [*]
```

### 12.2 Artifact Immutability

Published artifact versions MUST be immutable.

Corrections MUST create a new version.

Runtime instances MUST retain a reference to the exact artifact version used during execution.

### 12.3 Publication

Publication SHALL:

1. validate schemas;
2. validate references;
3. validate dependency compatibility;
4. validate tenant constraints;
5. validate security policies;
6. compile or optimize executable artifacts where supported;
7. create an immutable package;
8. record provenance;
9. produce a content hash;
10. store the published package;
11. emit publication events;
12. optionally promote the artifact through environments.

### 12.4 Runtime Resolution

Runtime services SHALL resolve artifacts using a deterministic key, such as:

- tenant;
- artifact type;
- artifact identifier;
- semantic version;
- effective date;
- channel;
- locale;
- domain;
- product version;
- environment;
- activation policy.

Resolution rules MUST be documented and testable. “Latest” MUST NOT be used as an ambiguous production resolution policy.

### 12.5 Runtime Caching

Published metadata MAY be cached.

Caching MUST account for:

- immutable versions;
- activation changes;
- tenant overlays;
- locale;
- security classification;
- invalidation events;
- startup behavior;
- cache warm-up;
- degraded mode;
- consistency expectations.

### 12.6 Preview and Simulation

Studio preview SHALL call sandboxed runtime services.

Preview MUST:

- identify itself as non-production execution;
- prevent production side effects unless explicitly mocked;
- use controlled test data;
- retain execution traces;
- show artifact version and dependencies;
- surface validation and compatibility errors;
- support deterministic replay where feasible.

---

## 13. Metadata Platform Contract

### 13.1 Metadata Categories

The Metadata Platform SHALL support at least the following categories:

| Category | Examples |
|---|---|
| Product metadata | Products, editions, versions, features, coverages, packages |
| User-interface metadata | Forms, fields, sections, layouts, validation messages |
| Rule metadata | Validation, formula, visibility, required, default, lookup, event rules |
| Process metadata | Workflows, states, transitions, tasks, timers |
| Decision metadata | Decision tables, decision graphs, scoring models |
| Expression metadata | Expressions, functions, variables, contexts |
| Integration metadata | APIs, connectors, mappings, transformations, routes |
| Document metadata | Templates, fragments, variables, rendering policies |
| Notification metadata | Templates, channels, recipients, schedules |
| Reporting metadata | Reports, datasets, measures, dimensions |
| Dashboard metadata | Widgets, layouts, filters, drill-down definitions |
| Lookup metadata | Code lists, reference data, effective-dated values |
| Security metadata | Delegated policies, access mappings, data classifications |
| Localization metadata | Labels, messages, formats, translations |
| Tenant metadata | Tenant overlays, limits, branding, feature activation |
| AI metadata | Prompt templates, model policies, evaluation criteria, guardrails |

### 13.2 Canonical Artifact Envelope

Every metadata artifact MUST include a standard envelope similar to the following conceptual model:

```yaml
artifact:
  id: string
  type: string
  namespace: string
  name: string
  version: semantic-version
  status: draft|review|approved|published|active|superseded|retired
  tenantScope: global|tenant|organization
  tenantId: optional-string
  domain: platform|insurance|banking|healthcare|government|other
  effectiveFrom: timestamp
  effectiveTo: optional-timestamp
  schemaVersion: semantic-version
  dependencies:
    - artifactRef
  labels:
    key: value
  provenance:
    createdBy: identity-reference
    createdAt: timestamp
    approvedBy: optional-identity-reference
    approvedAt: optional-timestamp
    publishedBy: optional-identity-reference
    publishedAt: optional-timestamp
  integrity:
    contentHash: string
    signature: optional-string
  payload:
    type-specific-content
```

The exact schema SHALL be defined in the Metadata Architecture chapter.

### 13.3 Metadata Versioning

Metadata versioning MUST distinguish:

- artifact version;
- schema version;
- package version;
- product version;
- runtime compatibility version;
- tenant-overlay version.

Version changes MUST follow an explicit compatibility policy.

### 13.4 Metadata Dependencies

Artifact references MUST be explicit.

The Metadata Service SHALL maintain a dependency graph to support:

- validation;
- impact analysis;
- publication ordering;
- deletion protection;
- upgrade planning;
- dependency visualization;
- compatibility checking;
- environment promotion.

### 13.5 Metadata Storage

PostgreSQL SHOULD store strongly relational governance data, including:

- artifact identity;
- lifecycle;
- ownership;
- permissions;
- versions;
- dependencies;
- approvals;
- environment promotion;
- activation policies.

MongoDB MAY store artifact payloads where document-oriented access is advantageous.

Object storage MAY store large packages, templates, compiled assets, and binary resources.

The architecture MUST avoid using a single unbounded JSON column as a substitute for a governed metadata model.

---

## 14. Business Rule Engine Contract

### 14.1 Service Positioning

The Business Rule Engine is a generic platform runtime service.

It MUST NOT be implemented as:

- a form validation utility;
- a frontend-only rules library;
- an insurance-specific rules service;
- an embedded library with no independent governance;
- an unrestricted scripting environment.

### 14.2 Rule Categories

The engine SHALL support:

- validation;
- formula;
- visibility;
- enable or disable;
- required;
- default value;
- auto-fill;
- lookup;
- mapping;
- integration;
- workflow trigger;
- event rules;
- decision rules;
- eligibility;
- consistency;
- derived values;
- classification;
- enrichment;
- routing;
- policy enforcement where delegated.

### 14.3 Consumers

Rules MUST be executable from:

- Studio Preview;
- channel applications;
- Insurance Core;
- future domain services;
- REST APIs;
- batch jobs;
- mobile applications through APIs;
- Workflow Engine;
- Integration Runtime;
- event consumers;
- scheduled jobs.

The UI is only one consumer.

### 14.4 Execution Contract

Each rule execution SHALL include:

- tenant context;
- rule set identifier;
- exact rule-set version;
- execution context;
- input facts;
- caller identity;
- correlation identifier;
- requested trace level;
- effective date;
- locale where relevant;
- timeout;
- idempotency context where side effects are permitted.

The result SHALL include:

- outcome;
- output facts;
- validation messages;
- triggered actions;
- execution trace reference;
- rule version;
- warnings;
- duration;
- deterministic execution identifier.

### 14.5 Purity and Side Effects

Rules SHOULD be pure and deterministic.

Side-effecting rules MUST be modeled explicitly. A rule MUST NOT directly perform uncontrolled network or database operations.

Integration-related rule outcomes SHOULD produce intents, commands, or workflow transitions that are executed by responsible services.

### 14.6 Rule Governance

The architecture SHALL define:

- rule authoring;
- testing;
- simulation;
- approval;
- versioning;
- effective dating;
- conflict detection;
- priority;
- dependency resolution;
- rollback;
- tracing;
- explainability;
- performance limits;
- function allowlists;
- security.

---

## 15. Workflow Engine and Temporal Contract

The Workflow Engine SHALL provide generic orchestration capabilities and SHALL use Temporal as its durable workflow execution substrate.

Temporal provides durable execution, timers, retries, signals, workflow-state recovery, and coordination for long-running processes. Temporal is an infrastructure and runtime implementation choice. It is not a business-domain owner and MUST NOT become the system of record for policy, endorsement, billing, claim, customer, or other domain state.

### 15.1 Supported Workflow Capabilities

The Workflow Engine SHALL support:

- long-running workflows;
- short-running workflows;
- human approval tasks;
- service activities;
- durable timers;
- signals;
- message and event correlation;
- bounded retries;
- compensation;
- escalation;
- suspension and resumption;
- versioning;
- audit;
- process monitoring;
- tenant isolation;
- deterministic recovery after worker or host failure.

### 15.2 Workflow Definition Models

Platform-configurable workflow definitions authored through Product Studio MUST be versioned metadata artifacts. The Workflow Engine MAY execute these artifacts through a governed generic Temporal workflow interpreter or through compiled runtime plans.

Domain-critical workflows MAY be implemented as code-defined Temporal Workflow types when compile-time safety, complex compensation, domain-specific sequencing, or stronger testability is required. Code-defined workflows MUST still be versioned, governed, observable, and compatible with the platform workflow lifecycle.

Every workflow instance MUST retain:

- the workflow definition identifier;
- the workflow definition version;
- the Temporal workflow type;
- the workflow identifier;
- tenant context;
- correlation and causation identifiers;
- the initiating principal;
- business-reference identifiers;
- execution and retry history references.

### 15.3 Temporal Determinism and Activity Boundaries

Temporal Workflow code MUST remain deterministic. The following operations MUST be performed through Activities rather than directly inside Workflow code:

- REST calls;
- database access;
- Kafka publication or consumption side effects;
- file-system access;
- email, SMS, push, or document delivery;
- external-system calls;
- non-deterministic library calls;
- current-time access outside Temporal-provided workflow time;
- random-value generation outside Temporal-provided deterministic facilities.

Activities MUST define:

- timeouts;
- retry policy;
- idempotency behavior;
- authorization context;
- tenant context;
- correlation identifiers;
- error classification;
- compensation behavior where applicable;
- observability requirements.

### 15.4 Domain Ownership

A workflow SHALL coordinate domain operations but MUST NOT mutate domain databases directly.

Domain state changes MUST occur through authenticated REST commands to the resource-owning domain service. Each domain service remains responsible for:

- aggregate invariants;
- authorization;
- idempotency;
- concurrency control;
- persistence;
- domain-event publication;
- audit obligations.

Temporal workflow state records process progress. Domain services record authoritative business state.

### 15.5 Endorsement Orchestration

Temporal SHALL be used for insurance endorsement orchestration because endorsement processes may be long-running, effective-dated, approval-dependent, failure-prone, and distributed across multiple bounded contexts.

The endorsement workflow MAY coordinate:

- endorsement request registration;
- policy-version retrieval;
- effective-date validation;
- product and coverage validation;
- rule evaluation;
- premium or financial impact calculation;
- underwriting approval;
- customer confirmation;
- billing adjustment;
- collection or refund initiation;
- endorsed policy-version activation;
- document generation;
- notification;
- integration with external systems;
- completion, rejection, cancellation, and compensation.

The Endorsement bounded context owns the endorsement request, lifecycle, and endorsement-specific invariants. The Policy bounded context owns policy versioning and activation invariants. Billing owns receivables, invoices, and billed obligations. Payment owns payment execution and payment allocation (ADR-029). Temporal coordinates these participants without taking ownership of their data.

```mermaid
sequenceDiagram
    autonumber
    actor Operator
    participant Endorsement as Endorsement Service
    participant Temporal as Temporal Workflow Engine
    participant Policy as Policy Service
    participant Rule as Business Rule Engine
    participant Billing as Billing Service
    participant Document as Document Service
    participant Kafka as Event Bus

    Operator->>Endorsement: Submit endorsement request
    Endorsement->>Endorsement: Validate request and persist aggregate
    Endorsement->>Temporal: Start EndorsementLifecycleWorkflow
    Temporal->>Policy: REST: obtain policy version and effective context
    Policy-->>Temporal: Policy snapshot reference
    Temporal->>Rule: REST: evaluate endorsement rules
    Rule-->>Temporal: Eligibility and required actions
    Temporal->>Endorsement: REST: calculate and record endorsement impact
    Endorsement-->>Temporal: Impact result
    alt Approval required
        Temporal->>Temporal: Wait for approval signal
    end
    Temporal->>Billing: REST: apply financial adjustment
    Billing-->>Temporal: Adjustment reference
    Temporal->>Policy: REST: activate endorsed policy version
    Policy-->>Temporal: Activated policy version
    Temporal->>Document: REST: generate endorsement documents
    Document-->>Temporal: Document references
    Temporal->>Endorsement: REST: mark endorsement completed
    Endorsement->>Kafka: Publish EndorsementCompleted
```

### 15.6 Temporal Operational Requirements

Temporal deployment and operation MUST define:

- namespace strategy;
- tenant-isolation strategy;
- task queues;
- worker ownership;
- worker concurrency;
- workflow and activity timeouts;
- retry policies;
- workflow identifier conventions;
- retention;
- visibility and search attributes;
- archival where required;
- encryption;
- authentication and authorization;
- backup and recovery;
- worker-versioning strategy;
- deployment compatibility;
- incident response;
- metrics, logs, and traces.

Workflow implementations MUST use version-safe evolution techniques. Running workflows MUST remain executable after code deployment. Breaking workflow changes require a migration, patching, worker-versioning, or continue-as-new strategy.

---

## 16. Decision Engine Contract

The Decision Engine SHALL execute explicit decision models, including:

- decision tables;
- decision trees;
- scoring tables;
- rule-based decisions;
- compound decision graphs;
- confidence-aware decisions;
- approval matrices;
- routing decisions.

The Decision Engine MUST distinguish decision logic from general-purpose rules when this improves:

- explainability;
- tabular authoring;
- regulatory review;
- testing;
- audit;
- business ownership.

Decision outputs MUST include reason codes and evaluated inputs where security and privacy policies permit.

---

## 17. Expression Engine Contract

The Expression Engine SHALL provide a safe, deterministic expression language for metadata artifacts.

It MUST support:

- primitive operations;
- comparison;
- boolean logic;
- date and time operations;
- string operations;
- collections;
- null handling;
- references to context values;
- allowlisted functions;
- localization-aware formatting where explicitly requested.

It MUST NOT support:

- arbitrary class loading;
- file-system access;
- network access;
- process execution;
- reflection;
- unrestricted loops;
- unbounded recursion;
- dynamic dependency download;
- direct database access.

Expression execution MUST be resource constrained and observable.

---

## 18. Identity Platform Contract

### 18.1 Positioning

Identity is a platform service, not a business module.

The Identity Platform SHALL support:

- authentication;
- authorization;
- user lifecycle;
- roles;
- permissions;
- organizations;
- organization units;
- groups;
- teams;
- OAuth 2.0;
- OpenID Connect;
- LDAP integration;
- multi-factor authentication;
- API keys;
- service accounts;
- workload identity;
- delegated administration;
- federation;
- session management;
- credential policy;
- access review;
- entitlement audit.

### 18.2 Identity User and Business Person Separation

An Identity User represents a security principal that can authenticate or receive entitlements.

A Business Person represents a domain entity.

These concepts MUST remain separate.

Examples:

- an insurance customer may be a Business Person without being an Identity User;
- an employee may have both representations;
- a service account is an Identity User or workload principal but not a Business Person;
- one Business Person MAY be associated with multiple identity accounts under controlled conditions;
- one identity account MUST NOT automatically become the canonical business-party record.

### 18.3 Authorization Model

The platform SHALL support:

- role-based access control;
- attribute-based access control;
- resource-based policies;
- tenant-scoped permissions;
- organization-scoped permissions;
- delegated administration;
- service-to-service authorization;
- policy decision and policy enforcement separation where justified.

Authorization decisions MUST consider:

- identity;
- tenant;
- organization;
- role;
- permission;
- resource;
- action;
- attributes;
- data classification;
- ownership;
- delegation;
- effective time;
- channel;
- risk context where supported.

---

## 19. Platform Service Catalogue

At minimum, the architecture repository SHALL define the following independent services or bounded contexts.

| Platform Service | Primary Responsibility |
|---|---|
| Identity Platform | Authentication, authorization, principals, roles, organizations, service identities |
| Metadata Service | Artifact storage, versioning, dependencies, publication, activation, resolution |
| Business Rule Engine | Generic governed rule execution |
| Workflow Engine | Temporal-backed durable process orchestration, including long-running and human-in-the-loop workflows |
| Decision Engine | Decision table and decision model execution |
| Expression Engine | Safe deterministic expression evaluation |
| Notification Service | Multichannel notification orchestration and delivery |
| Search Service | Indexing and search APIs across authorized data |
| Audit Service | Immutable or tamper-evident audit records and retrieval |
| Configuration Service | Runtime configuration, environment configuration, tenant configuration |
| Reporting Service | Governed operational and analytical reporting |
| Scheduler | Distributed scheduling and job triggering |
| Document Service | Template composition, rendering, document lifecycle |
| File Storage | Binary-object storage and file lifecycle |
| Event Bus | Kafka-based event backbone and governance |
| Integration Runtime | Connector execution, mapping, transformation, routing, mediation |
| API Registry | API discovery, lifecycle, ownership, compatibility, documentation |
| Tenant Management | Tenant provisioning, isolation policy, quotas, lifecycle |
| Feature Management | Feature flags, staged activation, tenant feature entitlement |
| Localization Service | Translations, formats, locale bundles |
| Reference Data Service | Governed lookups and effective-dated code lists |
| Secrets Integration | Controlled access to external secret-management systems |
| Observability Platform | Logs, metrics, traces, dashboards, alerting |
| Policy Service | Generic policy evaluation when separated from identity-provider capabilities |
| Schema Registry | Event and message schema governance |
| Job Runtime | Batch and bulk execution when separated from Scheduler |
| AI Gateway | Governed access to AI models and AI runtime policies |

The final service boundaries MAY differ after detailed analysis. Any consolidation or separation MUST be justified through an Architecture Decision Record.

---

## 20. Multi-Tenancy Principles

### 20.1 Tenant Definition

A tenant is an independently governed customer, enterprise, government body, business unit, or hosted solution boundary that requires isolated:

- data;
- configuration;
- metadata;
- identity scope;
- quotas;
- operational controls;
- encryption policy;
- retention policy;
- branding;
- feature entitlement;
- audit visibility.

Tenant and organization MUST NOT be treated as synonymous.

### 20.2 Isolation Models

The platform SHALL support multiple isolation models where commercially and operationally justified:

- shared application and shared database with tenant discriminator;
- shared application with isolated schema;
- shared application with isolated database;
- isolated deployment;
- hybrid isolation.

Every service MUST document its supported tenant-isolation model.

### 20.3 Tenant Context

Tenant context MUST be:

- established at trust boundaries;
- cryptographically or securely associated with the principal;
- propagated through REST, events, Temporal workflow context, logs, traces, and job execution;
- validated by the resource-owning service;
- prevented from being overridden by untrusted client input;
- included in cache keys;
- included in idempotency keys where relevant;
- included in data-access enforcement.

### 20.4 Tenant Overrides

Tenant-specific behavior SHOULD be implemented through:

- configuration;
- metadata overlays;
- feature entitlements;
- extension packages;
- policy definitions.

Hardcoded tenant branches such as `if tenantId == ...` MUST NOT be used in platform or domain code.

---

## 21. API Architecture Rules

### 21.1 API Categories

Every API SHALL be classified as one of:

- public;
- partner;
- channel;
- internal;
- administrative;
- runtime;
- design-time;
- management;
- health and observability.

### 21.2 REST

REST SHALL be the standard synchronous communication protocol for both internal and external APIs.

REST SHALL be used for:

- external APIs;
- partner APIs;
- channel APIs;
- internal service-to-service APIs;
- metadata runtime APIs;
- CRUD-oriented management APIs;
- browser-facing APIs;
- resource-oriented operations;
- asynchronous operation initiation;
- Temporal Activities that invoke platform or domain services.

Internal REST APIs MUST receive the same contract discipline as public APIs. An API being internal does not permit undocumented payloads, direct persistence coupling, or ungoverned breaking changes.

REST APIs MUST include:

- OpenAPI definitions;
- consistent error format;
- pagination;
- filtering;
- sorting where appropriate;
- idempotency for retriable commands;
- correlation identifiers;
- tenant handling;
- versioning;
- authorization requirements;
- rate-limit behavior;
- deprecation information;
- timeout expectations;
- retry-safety classification.

High-throughput or latency-sensitive internal interactions SHALL first be optimized through efficient REST payloads, connection reuse, compression where justified, caching, asynchronous Kafka communication, and service-boundary review rather than by introducing a second synchronous protocol.

### 21.3 API Versioning

Breaking changes MUST create a new major version or a new operation according to the platform API governance policy.

Backward-compatible additions MAY remain in the same version.

Deprecated APIs MUST include:

- deprecation date;
- replacement;
- migration guidance;
- support window;
- removal criteria.

### 21.4 Errors

The platform SHALL define a canonical error model including:

- machine-readable code;
- human-readable message;
- correlation identifier;
- trace identifier;
- validation details;
- retryability;
- tenant-safe diagnostic data;
- documentation reference;
- localization key where appropriate.

---

## 22. Event Architecture Rules

### 22.1 Event Categories

Events MUST be classified as:

| Event Type | Description |
|---|---|
| Domain Event | A fact meaningful inside a bounded context |
| Integration Event | A stable fact intended for external bounded contexts |
| Platform Lifecycle Event | Metadata, tenant, configuration, deployment, or runtime lifecycle change |
| Audit Event | A security or accountability record |
| Telemetry Event | Operational measurement, not a business integration contract |
| Command Message | A request to perform an action; not named as an event |
| Notification Message | A delivery instruction or channel payload |

### 22.2 Event Naming

Events MUST be named in past tense when representing facts, for example:

- `PolicyIssued`;
- `MetadataArtifactPublished`;
- `WorkflowInstanceSuspended`;
- `TenantProvisioned`.

Commands MUST use imperative names, for example:

- `IssuePolicy`;
- `PublishMetadataArtifact`;
- `ProvisionTenant`.

### 22.3 Event Envelope

A standard event envelope SHALL include:

- event identifier;
- event type;
- event version;
- occurred-at timestamp;
- published-at timestamp;
- producer;
- bounded context;
- tenant;
- correlation identifier;
- causation identifier;
- trace context;
- partition key;
- subject identifier;
- schema reference;
- data classification;
- payload.

### 22.4 Delivery Semantics

The default architecture SHALL assume at-least-once delivery.

Consumers MUST be idempotent.

Exactly-once business effects SHALL be achieved through:

- idempotency;
- transactional outbox;
- deduplication;
- state transition validation;
- unique constraints;
- inbox pattern where justified.

### 22.5 Transactional Outbox

Services that update state and publish events MUST use a reliable publication mechanism such as the transactional outbox pattern unless an equivalent guarantee is provided.

### 22.6 Event Compatibility

Event schema evolution MUST follow explicit compatibility rules.

Consumers MUST NOT depend on undocumented payload fields or event ordering beyond the documented partition scope.

---

## 23. Data Architecture Rules

### 23.1 Data Ownership

Every data entity MUST have an owning service or governed data product.

Ownership includes accountability for:

- definition;
- quality;
- lifecycle;
- access;
- privacy;
- retention;
- schema;
- change communication;
- authoritative state.

### 23.2 Operational and Analytical Separation

Operational databases MUST NOT be used as unrestricted enterprise reporting databases.

Analytical workloads SHOULD use:

- event-fed data products;
- change-data capture where governed;
- replicated reporting stores;
- lakehouse or warehouse platforms;
- service-owned reporting read models.

### 23.3 Effective-Dated Data

Metadata, products, policies, reference data, and other temporal concepts MUST explicitly define:

- valid time;
- transaction time where required;
- effective-from;
- effective-to;
- version identity;
- correction semantics;
- retroactive-change policy.

### 23.4 Personal and Sensitive Data

Every data model SHALL classify fields according to:

- public;
- internal;
- confidential;
- personal;
- sensitive personal;
- regulated;
- secret.

The architecture MUST document:

- minimization;
- purpose limitation;
- retention;
- deletion;
- masking;
- tokenization;
- encryption;
- access logging;
- export;
- residency;
- legal hold.

### 23.5 Caching

Caches MUST NOT become the system of record.

Every cache design MUST specify:

- source of truth;
- key structure;
- tenant isolation;
- TTL;
- invalidation;
- consistency;
- failure behavior;
- warm-up;
- stampede protection;
- memory limits;
- observability.

---

## 24. Integration Architecture Rules

### 24.1 Integration Boundaries

External systems SHALL be isolated through:

- connectors;
- anti-corruption layers;
- canonical integration contracts where appropriate;
- mapping;
- transformation;
- protocol adapters;
- policy enforcement.

Domain services MUST NOT embed vendor-specific external-system models in their domain model.

### 24.2 Integration Runtime

The Integration Runtime SHALL execute integration metadata, including:

- endpoints;
- credentials references;
- mappings;
- transformations;
- routing;
- retries;
- timeouts;
- circuit breakers;
- rate limits;
- idempotency;
- dead-letter handling;
- replay policy;
- observability policy.

### 24.3 Canonical Models

Canonical enterprise models MAY be used for stable cross-domain concepts. They MUST NOT become an oversized universal model.

Canonical models SHOULD be:

- minimal;
- versioned;
- purpose-specific;
- governed;
- mapped at boundaries;
- independent of vendor payloads.

### 24.4 Synchronous Integration

Synchronous integration MUST define:

- deadline;
- timeout;
- retry policy;
- circuit breaker;
- fallback behavior;
- idempotency;
- error mapping;
- dependency criticality;
- degraded-mode behavior.

### 24.5 Asynchronous Integration

Asynchronous integration MUST define:

- topic or queue;
- partition key;
- ordering;
- retention;
- retry;
- dead-letter policy;
- replay;
- consumer ownership;
- schema compatibility;
- idempotency;
- data privacy.

---

## 25. Security Architecture Rules

### 25.1 Zero-Trust Orientation

Network location MUST NOT imply trust.

Every service request MUST be authenticated and authorized according to its risk and resource ownership.

### 25.2 Service Identity

Services SHALL use workload identities, mutual TLS, signed tokens, or an equivalent secure mechanism.

Shared static credentials MUST NOT be the default.

### 25.3 Secrets

Secrets MUST NOT be stored in:

- source control;
- container images;
- metadata payloads;
- application logs;
- frontend bundles;
- unencrypted Docker Compose environment files or mounted configuration files;
- hardcoded environment files.

### 25.4 Data Protection

The architecture SHALL define:

- transport encryption;
- storage encryption;
- key management;
- tenant-specific key options;
- field-level encryption where required;
- backup encryption;
- rotation;
- revocation;
- certificate lifecycle.

### 25.5 Audit

Security-sensitive operations MUST produce audit records, including:

- authentication;
- authorization denial;
- privilege changes;
- metadata publication;
- tenant provisioning;
- configuration changes;
- secret access;
- document access;
- personal-data export;
- workflow override;
- rule override;
- administrative action.

### 25.6 Supply Chain

The platform SHALL include:

- dependency scanning;
- container scanning;
- software bill of materials;
- artifact signing;
- provenance;
- policy gates;
- vulnerability response;
- base-image governance;
- secret scanning;
- infrastructure-as-code scanning.

---

## 26. Deployment Architecture Rules

### 26.1 Docker Compose Baseline

Services SHALL be packaged as OCI-compatible Docker images and SHALL use version-controlled Docker Compose manifests as the current deployment baseline.

Docker Compose SHALL be used for:

- local development;
- integration environments;
- automated test environments;
- demonstration environments;
- controlled production deployments whose scale, availability, and operational model are compatible with a host-based composition approach.

Each service deployment document MUST define:

- image name and immutable image version;
- Compose service name;
- command and entry point;
- exposed and internal ports;
- dependency health conditions;
- CPU and memory expectations;
- restart policy;
- health check;
- environment-variable contract;
- mounted configuration;
- secret references;
- persistent volumes;
- internal networks;
- externally exposed networks;
- logging driver or collection mechanism;
- startup and shutdown ordering;
- backup and restore requirements;
- rollout procedure;
- rollback procedure;
- horizontal-scaling limitations;
- host-failure recovery procedure.

Stateful dependencies such as PostgreSQL, MongoDB, Redis, Kafka, RabbitMQ, and Temporal MAY be included in Compose for development and controlled deployments. Production architecture documents MUST determine whether each stateful dependency is self-hosted through Compose or consumed as an externally managed service.

Docker Compose files MUST be separated by purpose and environment. A recommended structure is:

```text
deployment/
├── compose.yaml
├── compose.dependencies.yaml
├── compose.observability.yaml
├── compose.dev.yaml
├── compose.test.yaml
├── compose.staging.yaml
├── compose.production.yaml
└── environments/
```

The base Compose model SHOULD define shared service topology. Environment-specific files SHOULD contain controlled overrides rather than duplicated complete definitions.

The architecture MUST acknowledge that Docker Compose does not provide all cluster-orchestration capabilities natively. Availability, placement, scaling, failover, rollout, secret distribution, and host recovery MUST therefore be designed explicitly rather than assumed.

A future cluster orchestrator MAY be introduced only through an approved Architecture Decision Record when measurable requirements justify the additional complexity. Revisit triggers include:

- multi-host scheduling requirements;
- automated self-healing across hosts;
- large-scale horizontal autoscaling;
- strict workload-placement policies;
- advanced progressive-delivery requirements;
- platform scale that can no longer be operated safely through Docker Compose;
- regulatory or availability objectives that require stronger orchestration controls.

Application architecture MUST remain portable by avoiding business logic that depends on Docker Compose-specific behavior.

### 26.2 Environments

The platform SHALL define at least:

- local development;
- shared development;
- integration;
- test;
- performance;
- security;
- user acceptance;
- staging;
- production;
- disaster recovery.

Metadata promotion and software promotion MUST be governed independently but compatibly.

### 26.3 Configuration

Configuration SHALL be externalized.

The architecture MUST distinguish:

- immutable application configuration;
- environment configuration;
- tenant configuration;
- feature flags;
- secrets;
- metadata;
- runtime state.

### 26.4 Release Strategy

The Docker Compose deployment model SHOULD support:

- controlled service replacement;
- blue-green deployment where environment capacity permits;
- feature-flagged activation;
- metadata staged activation;
- backward-compatible database migration;
- event-schema compatibility;
- health-verified rollout;
- scripted rollback;
- documented maintenance windows where zero-downtime replacement is not justified.

### 26.5 Database Migration

Database migrations MUST support zero-downtime deployment where required.

The expand-migrate-contract pattern SHOULD be used for breaking schema evolution.

---

## 27. Reliability and Scalability Rules

### 27.1 Service-Level Objectives

Every runtime service MUST define:

- availability objective;
- latency objective;
- throughput target;
- error-rate target;
- recovery time objective;
- recovery point objective;
- dependency budget;
- capacity assumptions.

### 27.2 Failure Containment

The architecture SHALL avoid cascading failure through:

- timeouts;
- bulkheads;
- circuit breakers;
- bounded retries;
- backpressure;
- queue limits;
- load shedding;
- graceful degradation;
- dependency isolation.

### 27.3 Retry Policy

Retries MUST be:

- bounded;
- jittered;
- exponential where appropriate;
- limited to retryable operations;
- safe through idempotency;
- observable.

### 27.4 Scalability

Services SHOULD be stateless where practical.

Stateful components MUST define partitioning, replication, failover, and recovery.

Metadata runtime services MUST support high read throughput through immutable versioned caches.

### 27.5 Capacity

Architecture documents MUST include capacity assumptions, including:

- tenants;
- users;
- requests per second;
- event throughput;
- metadata artifacts;
- workflow instances;
- rule evaluations;
- documents;
- file volume;
- reporting workload;
- retention.

---

## 28. Observability Rules

### 28.1 Telemetry

Every service SHALL emit:

- structured logs;
- metrics;
- distributed traces;
- health status;
- dependency telemetry;
- security signals;
- business or platform runtime measurements where appropriate.

### 28.2 Correlation

The following identifiers SHOULD be propagated:

- trace ID;
- span ID;
- correlation ID;
- causation ID;
- request ID;
- tenant ID;
- user or service principal reference;
- workflow instance ID;
- metadata artifact version;
- domain aggregate ID where permitted.

### 28.3 Metadata Execution Observability

Rule, decision, expression, workflow, mapping, document, and notification execution MUST be traceable to:

- artifact ID;
- artifact version;
- execution ID;
- tenant;
- input reference;
- output reference;
- duration;
- outcome;
- error;
- caller;
- correlation context.

Sensitive inputs and outputs MUST be protected or redacted.

### 28.4 Alerting

Alerts SHOULD be based on user impact, service objectives, security risk, or business-process failure rather than raw infrastructure noise alone.

---

## 29. Testing Architecture Rules

### 29.1 Test Layers

The platform SHALL define:

- unit tests;
- domain tests;
- application-service tests;
- contract tests;
- component tests;
- integration tests;
- metadata validation tests;
- rule tests;
- decision tests;
- workflow tests;
- event compatibility tests;
- API compatibility tests;
- end-to-end tests;
- performance tests;
- resilience tests;
- security tests;
- disaster-recovery tests;
- tenant-isolation tests.

### 29.2 Contract Testing

Consumer-driven or provider contract testing SHOULD be used for service dependencies.

### 29.3 Metadata Testing

Every executable metadata artifact MUST support:

- example-based tests;
- negative tests;
- boundary tests;
- version compatibility tests;
- simulation;
- expected-output assertions;
- trace inspection.

### 29.4 Test Data

Test data MUST be:

- tenant-aware;
- privacy-safe;
- reproducible;
- versioned where needed;
- representative;
- isolated from production.

### 29.5 Architecture Fitness Functions

Automated fitness functions SHOULD verify:

- dependency direction;
- package boundaries;
- forbidden database access;
- API compatibility;
- event compatibility;
- tenant filters;
- security annotations or policy hooks;
- metadata schema validity;
- service ownership rules;
- documentation completeness.

---

## 30. AI-Ready Architecture Rules

### 30.1 AI as a Governed Capability

AI integration SHALL be implemented through governed platform capabilities rather than direct, untracked model calls from arbitrary services.

The platform SHOULD introduce an AI Gateway or equivalent capability for:

- model routing;
- provider abstraction;
- prompt templates;
- safety policies;
- data classification;
- redaction;
- rate limiting;
- cost control;
- logging;
- evaluation;
- model-version tracking;
- fallback;
- human approval;
- explainability records.

### 30.2 AI and Business Authority

AI output MUST NOT automatically become authoritative business state unless:

- the use case is explicitly approved;
- confidence and validation requirements are defined;
- authorization is enforced;
- audit is retained;
- failure and override paths exist;
- the owning domain service validates the state transition.

### 30.3 AI Metadata

AI-related configurable artifacts MAY include:

- prompt templates;
- retrieval policies;
- model policies;
- evaluation criteria;
- confidence thresholds;
- escalation rules;
- tool permissions;
- grounding sources;
- output schemas;
- human-review requirements.

### 30.4 Agent Architecture

AI agents MUST operate through explicit tools and service APIs.

Agents MUST NOT receive direct database credentials or unrestricted network access.

Agent actions MUST be:

- authorized;
- scoped;
- observable;
- auditable;
- bounded;
- reversible where possible;
- subject to domain validation.

---

## 31. Low-Code Architecture Rules

### 31.1 Low-Code Positioning

Low-code is an authoring experience over governed platform capabilities.

It is not a bypass around software engineering.

### 31.2 Low-Code Artifacts

Low-code designers MAY create:

- forms;
- workflows;
- rules;
- decisions;
- integrations;
- mappings;
- notifications;
- document templates;
- dashboards;
- reports;
- application compositions.

### 31.3 Governance

Low-code artifacts MUST follow:

- version control;
- validation;
- review;
- approval;
- publication;
- testing;
- environment promotion;
- audit;
- rollback;
- tenant isolation;
- security policy.

### 31.4 Escape Hatches

Where metadata is insufficient, the platform MAY provide code extension points.

Code extensions MUST be:

- packaged;
- signed;
- versioned;
- reviewed;
- tested;
- sandboxed where practical;
- invoked through stable interfaces;
- independently observable.

---

## 32. Domain Onboarding Rules

A new business domain SHALL be added without modifying the platform kernel.

Domain onboarding MUST define:

1. domain vision;
2. subdomain map;
3. bounded contexts;
4. ubiquitous language;
5. domain services;
6. domain aggregates;
7. domain events;
8. platform-service usage;
9. domain metadata types;
10. domain extension points;
11. domain security requirements;
12. domain data classification;
13. domain reports;
14. domain integrations;
15. domain-specific user experiences;
16. deployment needs;
17. regulatory requirements;
18. migration strategy;
19. operational ownership.

The following architecture shall remain unchanged when a domain is added:

- identity concepts;
- metadata publication model;
- rule runtime contract;
- workflow runtime contract;
- decision runtime contract;
- event envelope;
- API governance;
- tenant-context propagation;
- audit model;
- deployment baseline.

Extensions MAY introduce new artifact types through governed schemas and runtime providers.

---

## 33. Insurance Domain Positioning

Insurance Core SHALL be treated as a domain implementation that consumes the platform.

Its initial bounded contexts SHALL be evaluated around:

- product definition;
- proposal;
- underwriting;
- policy administration;
- endorsement;
- claims;
- billing;
- collections;
- renewal;
- cancellation;
- party relationships;
- coverage and commitment semantics;
- insurance accounting integration;
- reinsurance integration where introduced.

Product metadata MAY be authored in Product Studio, but insurance domain services retain authority over insurance invariants.

Insurance endorsement processing SHALL use Temporal for durable orchestration of the endorsement lifecycle. Temporal SHALL coordinate long-running steps, approvals, retries, timers, compensation, policy-version activation, billing adjustments, document generation, and notifications. The Endorsement, Policy, Billing, and other participating bounded contexts retain ownership of their business data and invariants and SHALL expose idempotent REST operations for Temporal Activities.

A published insurance product definition does not itself issue a policy. Policy issuance occurs through the Policy bounded context after validation, decisioning, workflow coordination, and persistence of the policy aggregate.

---

## 34. Documentation Repository Structure

The repository root SHALL be:

```text
enterprise-platform-architecture/
├── README.md
├── foundation/
├── architecture/
├── adr/
├── diagrams/
├── templates/
└── glossary/
```

### 34.1 Foundation

The `foundation/` directory SHALL define architectural intent, principles, scope, governance, and platform vocabulary.

Planned documents include:

```text
foundation/
├── 01-master-prompt.md
├── 02-platform-vision.md
├── 03-business-context.md
├── 04-architecture-principles.md
├── 05-quality-attributes.md
├── 06-platform-capability-map.md
├── 07-domain-platform-boundaries.md
├── 08-design-time-runtime-separation.md
├── 09-metadata-driven-platform-principles.md
├── 10-multi-tenancy-principles.md
├── 11-security-principles.md
├── 12-integration-principles.md
├── 13-data-principles.md
├── 14-cloud-native-principles.md
├── 15-ai-readiness-principles.md
├── 16-low-code-principles.md
├── 17-governance-model.md
└── 18-documentation-roadmap.md
```

### 34.2 Architecture

The `architecture/` directory SHALL contain complete architecture chapters.

A target structure is:

```text
architecture/
├── 01-enterprise-context/
├── 02-platform-logical-architecture/
├── 03-domain-driven-design/
├── 04-metadata-platform/
├── 05-product-studio/
├── 06-runtime-engines/
├── 07-identity-platform/
├── 08-integration-hub/
├── 09-event-architecture/
├── 10-api-architecture/
├── 11-data-architecture/
├── 12-security-architecture/
├── 13-multi-tenancy/
├── 14-observability/
├── 15-deployment/
├── 16-reliability/
├── 17-testing/
├── 18-devsecops/
├── 19-low-code/
├── 20-ai-platform/
├── 21-insurance-core/
├── 22-domain-onboarding/
├── 23-reference-implementations/
└── 24-operations/
```

Each directory SHALL contain numbered Markdown files.

### 34.3 Architecture Decision Records

The `adr/` directory SHALL contain immutable decision records.

```text
adr/
├── README.md
├── 0001-use-domain-driven-design.md
├── 0002-separate-design-time-and-runtime.md
├── 0003-use-independent-service-data-ownership.md
├── 0004-use-kafka-as-primary-event-backbone.md
├── 0005-use-rest-for-internal-and-external-apis.md
├── 0006-use-postgresql-as-default-transactional-store.md
├── 0007-use-metadata-publication-lifecycle.md
├── 0008-separate-business-person-and-identity-user.md
├── 0009-adopt-multi-tenant-context-propagation.md
└── ...
```

### 34.4 Diagrams

The `diagrams/` directory SHALL contain reusable Mermaid sources and exported images where required.

```text
diagrams/
├── context/
├── containers/
├── components/
├── sequences/
├── classes/
├── data/
├── deployment/
├── security/
├── events/
└── workflows/
```

Markdown documents SHOULD embed Mermaid directly. Reusable diagram source files MAY be maintained separately when shared by multiple documents.

### 34.5 Templates

The `templates/` directory SHALL include:

```text
templates/
├── architecture-chapter-template.md
├── service-architecture-template.md
├── bounded-context-template.md
├── adr-template.md
├── api-specification-template.md
├── event-specification-template.md
├── metadata-artifact-template.md
├── threat-model-template.md
├── runbook-template.md
├── deployment-template.md
└── quality-attribute-scenario-template.md
```

### 34.6 Glossary

The `glossary/` directory SHALL include:

```text
glossary/
├── README.md
├── platform-terms.md
├── ddd-terms.md
├── metadata-terms.md
├── integration-terms.md
├── security-terms.md
├── insurance-terms.md
└── abbreviations.md
```

---

## 35. Mandatory Markdown File Header

Every generated Markdown document MUST begin with:

```markdown
# Title
Version: x.y.z  
Status: Draft | Review | Approved | Superseded  
Last Updated: YYYY-MM-DD  
Author: Enterprise Platform Architecture Team  
```

Additional metadata MAY include:

```markdown
Owners: Platform Architecture  
Reviewers: Security Architecture, Data Architecture  
Applies To: Platform Version 1.x  
Supersedes: path/to/older-document.md  
Related ADRs: ADR-0001, ADR-0002  
```

---

## 36. Mandatory Chapter Structure

Every architecture chapter MUST include the following sections unless a section is explicitly marked not applicable with justification.

1. Purpose
2. Scope
3. Context
4. Responsibilities
5. Non-Responsibilities
6. Design Principles
7. Quality Attributes
8. High-Level Architecture
9. Component Diagram
10. Sequence Diagrams
11. Class or Domain Model Diagrams where appropriate
12. Data Model
13. APIs
14. Events
15. Metadata
16. Security
17. Multi-Tenancy
18. Deployment
19. Scalability
20. Reliability
21. Observability
22. Testing
23. Operational Considerations
24. Migration and Compatibility
25. Advantages
26. Limitations
27. Alternatives Considered
28. Future Extensions
29. Open Questions
30. References

Documents MAY add sections but MUST NOT silently omit relevant mandatory content.

---

## 37. Diagram Standards

### 37.1 Mermaid Requirement

Mermaid SHALL be used for architecture diagrams embedded in Markdown.

Supported diagram types include:

- flowchart;
- sequence diagram;
- class diagram;
- state diagram;
- entity-relationship diagram;
- C4 diagrams where supported;
- journey diagram;
- timeline;
- mind map where appropriate.

### 37.2 Diagram Quality

Every diagram MUST:

- have a clear title or introductory sentence;
- use consistent service names;
- show boundaries;
- avoid unexplained abbreviations;
- use directional arrows;
- distinguish synchronous and asynchronous interactions where possible;
- align with textual descriptions;
- avoid excessive detail in one diagram;
- include a legend when notation is non-obvious.

### 37.3 Diagram Levels

The repository SHALL distinguish:

- enterprise context;
- system context;
- application or container;
- service component;
- runtime interaction;
- deployment;
- data;
- security trust boundaries.

### 37.4 Example Interaction Notation

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Channel Application
    participant Gateway as API Gateway
    participant Domain as Domain Service
    participant Rule as Rule Engine
    participant EventBus as Kafka
    participant Audit as Audit Service

    User->>UI: Submit business request
    UI->>Gateway: POST command
    Gateway->>Domain: Forward authenticated request
    Domain->>Rule: Evaluate governed rule set
    Rule-->>Domain: Rule outcome and trace reference
    Domain->>Domain: Validate aggregate invariant
    Domain-->>Gateway: Command accepted
    Domain->>EventBus: Publish integration event
    EventBus-->>Audit: Consume auditable event
    Gateway-->>UI: Return result
```

---

## 38. Table Standards

Tables SHOULD be used for:

- responsibilities;
- service ownership;
- API lists;
- event lists;
- data entities;
- configuration;
- quality attributes;
- trade-offs;
- deployment parameters;
- security controls;
- scaling dimensions;
- failure modes;
- architectural decisions.

Tables MUST have meaningful column names and MUST NOT replace necessary explanatory prose.

---

## 39. API Documentation Standard

Every service chapter SHALL include an API inventory.

Example:

| API | Protocol | Classification | Purpose | Authentication | Idempotent |
|---|---|---|---|---|---|
| `POST /v1/artifacts/{id}/publish` | REST | Administrative | Publish an approved artifact | OAuth2 + permission | Yes |
| `GET /v1/runtime/artifacts/{namespace}/{type}/{id}/versions/{version}` | REST | Runtime internal | Resolve an exact published artifact version | Workload identity | Yes |

For each important API, document:

- purpose;
- request;
- response;
- errors;
- authorization;
- tenant behavior;
- idempotency;
- concurrency;
- consistency;
- timeout;
- versioning;
- observability;
- examples.

---

## 40. Event Documentation Standard

Every event MUST be documented using a table and a detailed contract.

Example:

| Event | Owner | Category | Partition Key | Retention | Consumers |
|---|---|---|---|---|---|
| `MetadataArtifactPublished.v1` | Metadata Service | Platform lifecycle event | `tenantId:artifactId` | 30 days | Runtime engines, cache managers, audit |

Each event section MUST include:

- semantic meaning;
- publication condition;
- schema;
- compatibility;
- ordering;
- idempotency;
- replay;
- privacy;
- failure handling;
- example payload.

---

## 41. Data Model Documentation Standard

Each service SHALL document:

- authoritative entities;
- aggregates;
- value objects;
- database model;
- indexes;
- constraints;
- retention;
- tenant isolation;
- encryption;
- migration;
- consistency;
- ownership;
- read models;
- analytical exports.

Data models MUST include Mermaid ER diagrams where relational structures are significant.

Example:

```mermaid
erDiagram
    METADATA_ARTIFACT ||--o{ METADATA_VERSION : contains
    METADATA_VERSION ||--o{ ARTIFACT_DEPENDENCY : declares
    METADATA_VERSION ||--o{ ARTIFACT_APPROVAL : receives
    METADATA_VERSION ||--o{ ARTIFACT_ACTIVATION : activates

    METADATA_ARTIFACT {
        uuid id PK
        string namespace
        string artifact_type
        string name
        string owner_context
    }

    METADATA_VERSION {
        uuid id PK
        uuid artifact_id FK
        string semantic_version
        string status
        string schema_version
        string content_hash
        timestamp created_at
    }
```

---

## 42. Architecture Decision Record Policy

### 42.1 ADR Requirement

An ADR MUST be created for decisions that materially affect:

- service boundaries;
- data ownership;
- core technology;
- communication style;
- metadata model;
- tenant isolation;
- security model;
- consistency;
- deployment;
- compatibility;
- extension mechanisms;
- operational risk.

### 42.2 ADR Structure

Every ADR SHALL include:

1. Title
2. Status
3. Date
4. Decision Owners
5. Context
6. Decision Drivers
7. Considered Options
8. Decision
9. Detailed Rationale
10. Positive Consequences
11. Negative Consequences
12. Risks
13. Mitigations
14. Implementation Guidance
15. Validation
16. Revisit Triggers
17. References

### 42.3 ADR Immutability

Accepted ADRs MUST NOT be rewritten to represent a later decision.

A superseding ADR SHALL reference the previous ADR.

---

## 43. Quality Attribute Documentation

Every major architecture chapter MUST include measurable quality-attribute scenarios.

The format SHALL be:

| Attribute | Source | Stimulus | Environment | Artifact | Response | Measure |
|---|---|---|---|---|---|---|
| Availability | Runtime consumer | Rule Engine instance fails | Production peak | Rule execution service | Traffic shifts to healthy replica | 99.95% monthly availability |
| Performance | Channel application | Submit rule evaluation | Normal load | Rule Engine | Return decision | P95 below defined target |
| Recoverability | Operator | Region unavailable | Disaster | Platform runtime | Restore service in alternate region | RTO and RPO targets met |

Quality attributes SHALL include, where relevant:

- availability;
- performance;
- scalability;
- security;
- modifiability;
- interoperability;
- observability;
- recoverability;
- testability;
- usability;
- portability;
- auditability;
- explainability;
- tenant isolation;
- compatibility.

---

## 44. Trade-Off Documentation

Every significant design choice MUST explain:

- why it was selected;
- what alternatives were considered;
- what benefits it provides;
- what limitations it introduces;
- what operational cost it creates;
- what future conditions may invalidate it.

Patterns MUST NOT be presented as universally beneficial.

Examples of required trade-off discussions include:

- REST synchronous communication versus asynchronous Kafka communication;
- orchestration versus choreography;
- PostgreSQL versus MongoDB;
- shared runtime versus dedicated runtime;
- synchronous versus asynchronous execution;
- rule engine versus domain code;
- workflow engine versus domain process manager;
- tenant discriminator versus database isolation;
- event sourcing versus state persistence;
- centralized identity versus domain party models;
- generic metadata versus typed domain models.

---

## 45. Naming Standards

### 45.1 Services

Service names MUST describe owned capabilities.

Good examples:

- Metadata Service;
- Rule Execution Service;
- Tenant Management Service;
- Policy Service.

Discouraged examples:

- Common Service;
- Utility Service;
- Manager Service;
- Core Service;
- Backend Service;
- Data Service without qualified ownership.

### 45.2 APIs

REST resource names SHOULD be nouns.

Commands MAY use action resources when a state transition is not naturally represented through resource replacement.

### 45.3 Events

Events MUST use past tense.

### 45.4 Packages

Java package names SHOULD follow:

```text
com.<organization>.platform.<boundedcontext>.<layer>
com.<organization>.domain.<domain>.<boundedcontext>.<layer>
```

Layer names MAY include:

- domain;
- application;
- ports;
- adapters;
- configuration.

### 45.5 Metadata

Artifact identifiers MUST be stable and independent of display names.

Namespaces SHOULD align with ownership and domain.

---

## 46. Prohibited Architecture Shortcuts

The following are prohibited unless an approved ADR authorizes an exception:

1. A shared database used for cross-service integration.
2. Direct table access across service boundaries.
3. Business logic in API controllers.
4. Business logic in React components.
5. A single “platform core” monolith containing all generic and domain capabilities.
6. A generic workflow that directly updates domain tables.
7. Unversioned metadata.
8. Mutable published metadata.
9. Runtime use of an ambiguous “latest” artifact.
10. Hardcoded tenant-specific branches.
11. Unbounded arbitrary scripts.
12. Service-to-service calls without authentication.
13. Authorization only at the API Gateway.
14. Events without ownership and schemas.
15. Kafka topics used as undocumented internal implementation details when they are integration contracts.
16. Synchronous call chains with no timeout or failure policy.
17. Retry without idempotency analysis.
18. Shared domain entity libraries across bounded contexts.
19. Exposing persistence entities as API contracts.
20. Using MongoDB solely to avoid data modeling.
21. Using Redis as authoritative storage without a dedicated justification.
22. Storing secrets in metadata.
23. Coupling domain services directly to vendor payloads.
24. Product Studio executing production logic.
25. Runtime engines containing duplicate design-time implementations.
26. Treating a Business Person as an Identity User.
27. Introducing event sourcing without a reconstruction requirement.
28. Introducing CQRS without distinct command and query needs.
29. Creating microservices solely by splitting technical layers.
30. Centralizing all business behavior in Integration Hub.

---

## 47. Authoring Rules for the Architecture Book

### 47.1 Completeness

Documents MUST be complete enough for implementation planning, architecture review, and onboarding.

They MUST NOT be reduced to marketing language or bullet-only summaries.

### 47.2 Precision

Documents MUST define terms before using them ambiguously.

Statements such as “the system is scalable,” “the service is secure,” or “Kafka provides reliability” are insufficient without mechanisms and measurable expectations.

### 47.3 Consistency

Service names, artifact names, event names, and domain terms MUST remain consistent across files.

The glossary MUST be updated when new authoritative terms are introduced.

### 47.4 No Silent Assumptions

Important assumptions MUST be stated explicitly.

Unknowns MUST be recorded under Open Questions.

### 47.5 No Repetition Across Files

A document MAY reference an authoritative definition in another file instead of duplicating it.

However, each file MUST remain understandable in its own context.

### 47.6 Cross-References

Documents SHOULD use relative GitHub links.

Example:

```markdown
See [Design-Time and Runtime Separation](../foundation/08-design-time-runtime-separation.md).
```

### 47.7 Status

New documents begin as `Draft`.

Documents become `Review` when structurally complete.

Documents become `Approved` only after architecture governance acceptance.

---

## 48. Repository Authoring Sequence

The repository SHALL be generated in a controlled order so that later documents depend on approved concepts from earlier documents.

### Phase 1: Foundation

1. `foundation/01-master-prompt.md`
2. `foundation/02-platform-vision.md`
3. `foundation/03-business-context.md`
4. `foundation/04-architecture-principles.md`
5. `foundation/05-quality-attributes.md`
6. `foundation/06-platform-capability-map.md`
7. `foundation/07-domain-platform-boundaries.md`
8. `foundation/08-design-time-runtime-separation.md`
9. `foundation/09-metadata-driven-platform-principles.md`
10. `foundation/10-multi-tenancy-principles.md`
11. `foundation/11-security-principles.md`
12. `foundation/12-integration-principles.md`
13. `foundation/13-data-principles.md`
14. `foundation/14-cloud-native-principles.md`
15. `foundation/15-ai-readiness-principles.md`
16. `foundation/16-low-code-principles.md`
17. `foundation/17-governance-model.md`
18. `foundation/18-documentation-roadmap.md`

### Phase 2: Enterprise and Logical Architecture

The next phase SHALL define:

- enterprise context;
- stakeholder model;
- capability map;
- value streams;
- system context;
- platform layers;
- control plane;
- design-time plane;
- runtime plane;
- domain plane;
- integration plane;
- data plane;
- management plane.

### Phase 3: Domain-Driven Design

This phase SHALL define:

- subdomain classification;
- bounded contexts;
- context maps;
- team ownership;
- aggregate standards;
- domain-event standards;
- anti-corruption layers;
- domain onboarding.

### Phase 4: Metadata Platform and Studio

This phase SHALL define:

- metadata metamodel;
- artifact lifecycle;
- versioning;
- dependency graph;
- publication;
- activation;
- resolution;
- Product Studio architecture;
- designer plugin architecture;
- preview and simulation;
- collaboration;
- approval;
- environment promotion.

### Phase 5: Runtime Engines

This phase SHALL define independent runtime architectures for:

- rules;
- workflow;
- decisions;
- expressions;
- notifications;
- documents;
- reporting;
- search;
- scheduling;
- integration.

### Phase 6: Cross-Cutting Architecture

This phase SHALL define:

- identity;
- security;
- multi-tenancy;
- APIs;
- events;
- data;
- observability;
- deployment;
- reliability;
- testing;
- DevSecOps;
- operations.

### Phase 7: Insurance Core

This phase SHALL define insurance bounded contexts and their consumption of platform services.

### Phase 8: Reference Implementations

This phase SHALL provide implementation blueprints, examples, templates, and end-to-end scenarios.

---

## 49. Incremental Continuation Protocol

The architecture book is generated one complete file at a time.

The following continuation protocol SHALL be followed:

1. Generate only the requested file.
2. Complete the file before starting the next file.
3. Do not summarize the completed file.
4. Do not regenerate prior files.
5. Do not restart numbering.
6. Do not repeat previous content when continuing.
7. When the current file is complete, stop.
8. Wait for the instruction `Continue`.
9. On `Continue`, generate the next file in the repository sequence.
10. Preserve terminology, decisions, and cross-references from all prior files.
11. When a response limit is reached before a file is complete, stop exactly at the current point.
12. Resume naturally from that point after `Continue`.
13. Do not insert a new introduction when resuming.
14. Do not state that content was omitted for brevity.
15. Do not reduce depth because the repository is large.

---

## 50. Review Checklist for Every Document

Before a document is considered complete, verify the following.

### 50.1 Structural Review

- [ ] Correct file path and title are used.
- [ ] Mandatory header is present.
- [ ] Version, status, date, and author are present.
- [ ] Mandatory sections are included or explicitly marked not applicable.
- [ ] Mermaid diagrams are syntactically coherent.
- [ ] Tables are readable.
- [ ] Cross-references use repository-relative paths.
- [ ] Terms align with the glossary.

### 50.2 Architecture Review

- [ ] Platform and domain responsibilities are separated.
- [ ] Data ownership is explicit.
- [ ] Design-time and runtime are separated.
- [ ] APIs and events are versioned.
- [ ] Multi-tenancy is addressed.
- [ ] Security is addressed.
- [ ] Deployment is addressed.
- [ ] Scalability is addressed.
- [ ] Reliability is addressed.
- [ ] Observability is addressed.
- [ ] Testing is addressed.
- [ ] Trade-offs are explained.
- [ ] Alternatives are considered.
- [ ] Limitations are stated.
- [ ] Future extensions are bounded.
- [ ] Open questions are explicit.

### 50.3 Metadata Review

- [ ] Artifact ownership is explicit.
- [ ] Artifact lifecycle is defined.
- [ ] Version resolution is deterministic.
- [ ] Published versions are immutable.
- [ ] Dependencies are explicit.
- [ ] Validation and publication are separated.
- [ ] Runtime execution is traceable.
- [ ] Tenant overlays are governed.

### 50.4 Security Review

- [ ] Authentication is defined.
- [ ] Authorization is enforced by resource owners.
- [ ] Tenant context is trusted and validated.
- [ ] Sensitive data is classified.
- [ ] Secrets are externalized.
- [ ] Audit events are defined.
- [ ] Threats and mitigations are considered.
- [ ] Service identity is defined.

### 50.5 Operational Review

- [ ] Service-level objectives are identified.
- [ ] Failure modes are documented.
- [ ] Retries and idempotency are analyzed.
- [ ] Health checks are defined.
- [ ] Capacity assumptions are stated.
- [ ] Rollout and rollback are addressed.
- [ ] Backup and recovery are addressed.
- [ ] Runbook needs are identified.

---

## 51. Definition of Done for the Repository

The architecture repository SHALL be considered complete when it provides:

- an approved platform vision;
- a complete capability map;
- explicit platform and domain boundaries;
- a complete logical architecture;
- bounded-context definitions;
- service architecture documents;
- data ownership;
- metadata metamodel;
- design-time and runtime architectures;
- API governance;
- event governance;
- identity and authorization architecture;
- tenant architecture;
- security architecture;
- deployment architecture;
- observability architecture;
- reliability architecture;
- testing architecture;
- DevSecOps architecture;
- AI and low-code architecture;
- insurance-domain architecture;
- domain onboarding guidance;
- ADRs for major decisions;
- templates;
- glossary;
- reference diagrams;
- reference implementation guidance;
- implementation sequencing;
- migration strategy;
- operational model.

The repository target length is approximately 300–500 pages. Page count is a secondary indicator. Architectural completeness, consistency, implementability, and maintainability are the primary acceptance criteria.

---

## 52. Governance and Change Control

### 52.1 Change Categories

Changes SHALL be classified as:

- editorial;
- clarification;
- non-breaking architecture extension;
- breaking architecture change;
- superseding decision;
- emergency exception.

### 52.2 Approval

The following roles SHOULD participate in governance:

- Principal Enterprise Architect;
- Platform Architect;
- Domain Architect;
- Security Architect;
- Data Architect;
- Integration Architect;
- Site Reliability Engineering representative;
- Engineering lead;
- Product architecture representative;
- Compliance or privacy representative where required.

### 52.3 Breaking Architecture Changes

A breaking architecture change MUST include:

- new ADR;
- impact analysis;
- migration plan;
- compatibility plan;
- affected-service inventory;
- affected-metadata inventory;
- affected-tenant inventory;
- release strategy;
- rollback strategy;
- documentation update plan.

---

## 53. Architectural Traceability

Major requirements SHALL be traceable to:

- architecture principles;
- quality attributes;
- design decisions;
- services;
- APIs;
- events;
- data entities;
- security controls;
- deployment controls;
- tests.

The repository SHOULD use identifiers for:

- requirements;
- quality scenarios;
- ADRs;
- services;
- events;
- APIs;
- metadata types;
- risks.

Example:

```text
PRINCIPLE-PLATFORM-001
QA-AVAILABILITY-004
ADR-0007
SERVICE-METADATA-001
EVENT-METADATA-PUBLISHED-V1
API-METADATA-PUBLISH-V1
RISK-TENANT-ISOLATION-003
```

---

## 54. Architecture Risk Management

Each major chapter SHALL identify architecture risks.

Risk documentation SHOULD include:

| Field | Description |
|---|---|
| Risk ID | Stable identifier |
| Description | What may occur |
| Cause | Why it may occur |
| Impact | Business or technical consequence |
| Likelihood | Low, Medium, High |
| Severity | Low, Medium, High, Critical |
| Mitigation | Preventive control |
| Contingency | Response if realized |
| Owner | Accountable role |
| Trigger | Condition requiring action |

Typical platform risks include:

- metadata incompatibility;
- tenant data leakage;
- rule divergence;
- workflow lock-in;
- event schema breakage;
- integration backlog;
- service sprawl;
- operational complexity;
- over-generalization;
- hidden domain coupling;
- unbounded low-code customization;
- AI data leakage;
- incomplete observability;
- synchronous dependency chains;
- database hot spots;
- cache inconsistency;
- identity-provider dependency;
- migration complexity.

---

## 55. Reference End-to-End Scenario Standard

The architecture repository SHALL include end-to-end scenarios that demonstrate interactions across planes.

A reference scenario SHOULD include:

1. design-time authoring;
2. validation;
3. approval;
4. publication;
5. activation;
6. channel request;
7. identity validation;
8. runtime metadata resolution;
9. rule evaluation;
10. workflow coordination;
11. domain command;
12. persistence;
13. event publication;
14. integration;
15. notification;
16. document generation;
17. audit;
18. reporting;
19. observability;
20. failure and recovery.

Example high-level lifecycle:

```mermaid
sequenceDiagram
    autonumber
    actor Designer
    participant Studio as Product Studio
    participant Metadata as Metadata Service
    participant Runtime as Runtime Engine
    actor User
    participant Channel as Channel Application
    participant Gateway as API Gateway
    participant Domain as Domain Service
    participant Kafka as Event Bus
    participant Integration as Integration Runtime
    participant External as External System

    Designer->>Studio: Author artifact version
    Studio->>Metadata: Validate draft
    Metadata-->>Studio: Validation result
    Designer->>Studio: Approve and publish
    Studio->>Metadata: Publish immutable version
    Metadata->>Kafka: MetadataArtifactPublished
    Kafka-->>Runtime: Invalidate or warm cache

    User->>Channel: Start business transaction
    Channel->>Gateway: Submit request
    Gateway->>Domain: Authorized command
    Domain->>Runtime: Execute exact artifact version
    Runtime-->>Domain: Governed result
    Domain->>Domain: Apply invariant and persist state
    Domain->>Kafka: Publish integration event
    Kafka-->>Integration: Consume event
    Integration->>External: Invoke mapped integration
    External-->>Integration: Return external response
```

---

## 56. References and Standards Baseline

Subsequent documents SHOULD reference authoritative standards and established architecture literature where applicable.

The baseline includes:

### Architecture and Design

- Domain-Driven Design by Eric Evans;
- Implementing Domain-Driven Design by Vaughn Vernon;
- Clean Architecture by Robert C. Martin;
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua;
- Software Architecture: The Hard Parts by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani;
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf;
- Designing Data-Intensive Applications by Martin Kleppmann;
- Release It! by Michael Nygard.

### Architecture Description

- ISO/IEC/IEEE 42010, Systems and software engineering — Architecture description;
- C4 Model for visualizing software architecture;
- Architecture Decision Records;
- Quality Attribute Workshop practices;
- Attribute-Driven Design practices.

### APIs and Messaging

- OpenAPI Specification;
- AsyncAPI Specification;
- CloudEvents specification where appropriate;
- Kafka protocol and schema-governance practices.

### Security

- OAuth 2.0;
- OpenID Connect;
- Zero Trust Architecture principles;
- OWASP Application Security Verification Standard;
- OWASP API Security Top 10;
- NIST cybersecurity and identity guidance;
- software supply-chain security practices.

### Cloud Native

- Docker Compose Specification and Docker container operational guidance;
- cluster-orchestration guidance only for future migration analysis;
- Twelve-Factor App principles where applicable;
- OpenTelemetry;
- Site Reliability Engineering practices;
- cloud-native resilience and deployment patterns.

### Data and Metadata

- schema evolution practices;
- semantic versioning;
- effective-dated data modeling;
- data product ownership;
- privacy-by-design principles;
- records retention and auditability practices.

References in later chapters MUST be relevant to the actual decisions made. A reference list MUST NOT be used as a substitute for architectural reasoning.

---

## 57. Final Authoring Directive

All subsequent repository content SHALL be written as official enterprise architecture documentation.

The authoring process MUST:

- preserve architectural continuity;
- avoid informal conversation;
- avoid unsupported generalities;
- avoid summarization in place of design;
- avoid reducing depth due to document length;
- explain why each significant decision exists;
- distinguish requirements from recommendations;
- distinguish platform capabilities from domain capabilities;
- distinguish design-time from runtime;
- distinguish metadata from code;
- distinguish domain events from integration events;
- distinguish identity principals from business persons;
- distinguish tenant boundaries from organization structures;
- distinguish operational data from analytical data;
- document trade-offs;
- document limitations;
- document future extension points;
- document security and operational implications;
- produce complete Markdown files suitable for publication in GitHub.

This master prompt remains authoritative until superseded by an approved Architecture Decision Record and a new version of this document.
