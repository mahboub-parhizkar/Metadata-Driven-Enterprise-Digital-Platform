# Logical Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-002  
Owner: Enterprise Platform Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the logical architecture of the Metadata-Driven Enterprise Digital Platform.

It decomposes the system context into logical responsibility areas, bounded contexts, platform services, domain services, runtime engines, design-time capabilities, integration capabilities, data responsibilities, and cross-cutting concerns.

This view establishes:

- the logical layers of the platform;
- the major logical subsystems;
- ownership boundaries;
- dependencies allowed between logical areas;
- logical responsibilities of Product Studio;
- logical responsibilities of runtime platform services;
- logical responsibilities of Insurance Core;
- logical responsibilities of Integration Hub;
- logical responsibilities of AI and low-code capabilities;
- logical relationships between channels, platform, domains, data, and operations;
- prohibited coupling;
- shared contracts;
- logical extension points for future domains;
- follow-on service specifications.

This view is implementation-oriented but remains independent of detailed physical deployment.

It does not prescribe:

- exact process placement;
- exact Docker Compose topology;
- exact database host layout;
- exact network topology;
- exact repository count;
- exact package structure;
- exact scaling configuration.

Those concerns are addressed in runtime and deployment architecture.

---

## 2. Relationship to Other Architecture Documents

This document refines:

- [`01-system-context.md`](./01-system-context.md)

It is governed by:

- [`../foundation/01-master-prompt.md`](../foundation/01-master-prompt.md)
- [`../foundation/02-platform-vision.md`](../foundation/02-platform-vision.md)
- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/06-platform-capability-map.md`](../foundation/06-platform-capability-map.md)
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
- [`../foundation/18-documentation-roadmap.md`](../foundation/18-documentation-roadmap.md)

This document shall be read before:

- runtime architecture;
- deployment architecture;
- platform service specifications;
- Product Studio architecture;
- Integration Hub architecture;
- Insurance bounded-context specifications.

---

## 3. Audience

Primary readers include:

- enterprise architects;
- platform architects;
- domain architects;
- engineering leads;
- Product Studio engineers;
- Integration Hub engineers;
- backend engineers;
- frontend engineers;
- security architects;
- data architects;
- operations architects;
- QA and test leads;
- governance bodies.

---

## 4. Scope

### 4.1 In Scope

- logical layers;
- logical services and capability groups;
- bounded-context relationships;
- platform and domain boundaries;
- permitted dependencies;
- synchronous and asynchronous relationships;
- data ownership at logical level;
- tenant and security context propagation;
- logical extension mechanisms;
- shared libraries and contracts;
- system-of-record boundaries.

### 4.2 Out of Scope

- exact deployment nodes;
- exact host sizing;
- exact Compose files;
- physical database topology;
- detailed endpoint schemas;
- detailed event payloads;
- full class diagrams;
- implementation code;
- detailed UI wireframes;
- detailed operational runbooks.

---

## 5. Logical Architecture Objectives

The logical architecture shall:

1. Keep the platform kernel domain-neutral.
2. Keep domain state and invariants inside domain services.
3. Separate design-time authoring from runtime execution.
4. Separate integration mediation from business ownership.
5. Separate user identity from business-person concepts.
6. Preserve tenant context end to end.
7. Use REST for synchronous interactions.
8. Use Kafka for durable event integration.
9. Use Temporal for durable process coordination.
10. Keep databases private to owning services.
11. Support low-code through governed metadata.
12. Support AI through a governed AI Gateway.
13. Support independent deployment and evolution.
14. Enable Product Studio and Integration Hub to progress in parallel.
15. Provide explicit extension points for future domains.
16. Prevent circular service ownership.
17. Support traceability, audit, and operations.

---

# Part I — Logical Layer Model

---

## 6. Logical Layers

The logical architecture contains the following layers:

1. Experience and Channel Layer;
2. Design-Time Layer;
3. Runtime Platform Layer;
4. Domain Layer;
5. Integration Layer;
6. Information and Data Layer;
7. Operations, Security, and Governance Layer.

```mermaid
flowchart TB
    Experience["Experience and Channel Layer"]
    Design["Design-Time Layer"]
    Runtime["Runtime Platform Layer"]
    Domain["Domain Layer"]
    Integration["Integration Layer"]
    Data["Information and Data Layer"]
    Cross["Operations, Security, and Governance"]

    Experience --> Design
    Experience --> Runtime
    Experience --> Domain
    Design --> Runtime
    Runtime --> Domain
    Domain --> Integration
    Runtime --> Integration
    Domain --> Data
    Runtime --> Data
    Cross --> Experience
    Cross --> Design
    Cross --> Runtime
    Cross --> Domain
    Cross --> Integration
    Cross --> Data
```

---

## 7. Experience and Channel Layer

This layer provides user-facing and partner-facing experiences.

### 7.1 Logical Capabilities

- Customer Web;
- Staff Portal;
- Partner Portal;
- Tenant Administration Portal;
- Platform Administration Portal;
- Product Studio;
- Support Portal;
- future mobile applications.

### 7.2 Responsibilities

- user interaction;
- metadata-driven rendering;
- client-side state;
- navigation;
- accessibility;
- localization;
- secure authentication flow;
- REST API consumption;
- file upload initiation;
- presentation of workflow state;
- user feedback.

### 7.3 Non-Responsibilities

Channels shall not own:

- domain invariants;
- authoritative validation;
- policy state;
- claim state;
- tenant authorization;
- workflow durability;
- payment state;
- integration credentials;
- business audit truth.

---

## 8. Design-Time Layer

The Design-Time Layer contains Product Studio and supporting authoring services.

### 8.1 Logical Capabilities

- Studio Shell;
- Draft Workspace;
- Artifact Designers;
- Designer Plugin Registry;
- Component Registry;
- Schema Registry;
- Validation Framework;
- Preview and Simulation;
- Review and Approval;
- Publication;
- Promotion;
- Activation Management;
- Dependency Graph;
- Version Comparison;
- Documentation Generation.

### 8.2 Responsibilities

- create and edit drafts;
- enforce authoring permissions;
- validate artifacts;
- show dependencies;
- simulate behavior;
- coordinate review;
- publish immutable packages;
- request activation;
- preserve provenance;
- support collaboration.

### 8.3 Non-Responsibilities

- production execution;
- production aggregate mutation;
- direct provider effects;
- active workflow state;
- direct policy issuance;
- direct billing mutation;
- direct claims decisions.

---

## 9. Runtime Platform Layer

The Runtime Platform Layer provides reusable domain-neutral services.

### 9.1 Core Runtime Services

- Identity Platform;
- Tenant Management;
- Metadata Runtime Resolver;
- Rule Engine;
- Decision Engine;
- Expression Engine;
- Workflow Platform;
- Notification Service;
- Document Service;
- File Storage Service;
- Search Service;
- Audit Service;
- Configuration Service;
- Reporting Service;
- Scheduler;
- Event Bus Abstractions;
- Integration Runtime;
- AI Gateway;
- Reference Data Service.

### 9.2 Responsibilities

- execute generic behavior;
- resolve published metadata;
- enforce tenant scope;
- expose reusable contracts;
- provide cross-domain technical capabilities;
- emit logs, metrics, traces, and audit evidence;
- remain neutral to domain semantics.

### 9.3 Non-Responsibilities

- policy invariants;
- claim adjudication;
- premium ownership;
- endorsement ownership;
- billing obligation ownership;
- domain-specific lifecycle ownership.

---

## 10. Domain Layer

The Domain Layer contains bounded contexts that own business meaning and state.

### 10.1 Insurance Domain Contexts

- Proposal;
- Product Interpretation;
- Underwriting;
- Policy;
- Endorsement;
- Claims;
- Billing;
- Collections;
- Renewal;
- Cancellation;
- Business Person and Party;
- Insurance Documents where domain-owned;
- Insurance Reporting where domain-specific.

### 10.2 Responsibilities

- business aggregates;
- invariants;
- domain commands;
- domain events;
- business authorization;
- lifecycle;
- effective dating;
- financial meaning;
- legal and regulatory semantics;
- domain-specific metadata interpretation;
- system-of-record data.

### 10.3 Future Domains

Future domains add their own bounded contexts without changing the platform kernel.

Examples:

- Banking Accounts;
- Banking Payments;
- Healthcare Encounters;
- Government Cases;
- Logistics Shipments;
- Telecom Subscriptions;
- ERP Orders.

---

## 11. Integration Layer

The Integration Layer contains Integration Hub and external-system adapters.

### 11.1 Logical Capabilities

- API Gateway;
- API Registry;
- Event Catalogue;
- Connector Registry;
- Connector Runtime;
- Mapping Runtime;
- Transformation Runtime;
- Partner Onboarding;
- Routing;
- Retry Policy;
- Circuit Breaker Policy;
- Dead-Letter Handling;
- Replay;
- External Credential References;
- Integration Monitoring;
- Anti-Corruption Layers.

### 11.2 Responsibilities

- adapt protocols;
- translate external models;
- route requests;
- apply mappings;
- normalize errors;
- protect external credentials;
- monitor provider interactions;
- isolate provider changes.

### 11.3 Non-Responsibilities

- business approval;
- aggregate ownership;
- policy status;
- payment obligation;
- claims decision;
- underwriting authority.

---

## 12. Information and Data Layer

The Information and Data Layer represents logical data ownership and derived data capabilities.

### 12.1 Logical Data Categories

- service-owned transactional data;
- immutable metadata packages;
- draft metadata;
- workflow history;
- outbox data;
- audit data;
- search read models;
- reporting read models;
- object storage;
- tenant-scoped caches;
- analytical data products;
- AI retrieval indexes.

### 12.2 Responsibilities

- persistence;
- integrity;
- retention;
- deletion;
- lineage;
- backup;
- restore;
- data quality;
- tenant isolation;
- access control.

### 12.3 Boundary

Data ownership belongs to the service or domain context that creates and governs the data.

The data layer is not one shared enterprise database.

---

## 13. Operations, Security, and Governance Layer

This cross-cutting layer applies across all logical areas.

### 13.1 Logical Capabilities

- authentication;
- authorization;
- tenant context;
- secrets;
- encryption;
- audit;
- observability;
- vulnerability management;
- deployment governance;
- architecture governance;
- data governance;
- AI governance;
- low-code governance;
- incident management;
- service catalogue;
- documentation governance.

---

# Part II — Top-Level Logical Architecture

---

## 14. Logical Component Diagram

```mermaid
flowchart TB
    subgraph Experience["Experience Layer"]
        Customer["Customer Channels"]
        Staff["Staff Channels"]
        Partner["Partner Channels"]
        Admin["Administration Channels"]
        StudioUI["Product Studio UI"]
    end

    subgraph Design["Design-Time Platform"]
        StudioAPI["Studio API"]
        Draft["Draft Workspace"]
        Designers["Designer Plugins"]
        Validate["Validation Framework"]
        Preview["Preview and Simulation"]
        Publish["Publication Service"]
        Activate["Activation Management"]
    end

    subgraph Platform["Runtime Platform Services"]
        Identity["Identity Platform"]
        Tenant["Tenant Management"]
        Metadata["Metadata Resolver"]
        Rule["Rule Engine"]
        Decision["Decision Engine"]
        Expression["Expression Engine"]
        Workflow["Workflow Platform"]
        Notify["Notification Service"]
        Document["Document Service"]
        File["File Storage"]
        Search["Search Service"]
        Audit["Audit Service"]
        Config["Configuration Service"]
        Report["Reporting Service"]
        Scheduler["Scheduler"]
        AI["AI Gateway"]
    end

    subgraph Domain["Insurance Domain Services"]
        Party["Business Person / Party"]
        Proposal["Proposal"]
        Product["Product Interpretation"]
        Underwriting["Underwriting"]
        Policy["Policy"]
        Endorsement["Endorsement"]
        Claims["Claims"]
        Billing["Billing"]
        Collections["Collections"]
        Renewal["Renewal"]
        Cancellation["Cancellation"]
    end

    subgraph Integration["Integration Hub"]
        Gateway["API Gateway"]
        Registry["API and Event Registry"]
        Connector["Connector Runtime"]
        Mapping["Mapping Runtime"]
        PartnerOps["Partner Operations"]
    end

    subgraph Data["Logical Data Capabilities"]
        ServiceDB["Service-Owned Databases"]
        Kafka["Kafka"]
        Temporal["Temporal"]
        Redis["Redis"]
        Object["Object Storage"]
        Derived["Search and Reporting Read Models"]
    end

    Experience --> Gateway
    StudioUI --> StudioAPI
    StudioAPI --> Draft
    StudioAPI --> Designers
    StudioAPI --> Validate
    StudioAPI --> Preview
    StudioAPI --> Publish
    Publish --> Activate

    Gateway --> Identity
    Gateway --> Tenant
    Gateway --> Platform
    Gateway --> Domain

    Design --> Metadata
    Platform --> Domain
    Domain --> Platform
    Platform --> Integration
    Domain --> Integration

    Platform --> ServiceDB
    Domain --> ServiceDB
    Platform --> Kafka
    Domain --> Kafka
    Workflow --> Temporal
    Platform --> Redis
    Domain --> Object
    Document --> Object
    Kafka --> Derived
```

---

## 15. Interpretation

The logical architecture is intentionally asymmetric:

- Design-Time creates immutable runtime inputs.
- Runtime Platform provides generic execution.
- Domain Services own business state.
- Integration Hub isolates external dependencies.
- Channels consume governed REST APIs.
- Data remains private to owners.
- Kafka distributes facts.
- Temporal coordinates durable processes.
- Operations and governance cut across all logical areas.

---

# Part III — Design-Time Logical Architecture

---

## 16. Studio Shell

The Studio Shell provides the common design-time experience.

### 16.1 Responsibilities

- authentication;
- tenant selection;
- workspace selection;
- navigation;
- plugin loading;
- permissions;
- collaboration;
- comments;
- version history;
- review;
- publication;
- audit visibility.

### 16.2 Boundary

The Studio Shell coordinates designers but does not define artifact semantics.

---

## 17. Draft Workspace

The Draft Workspace owns mutable authoring state.

### 17.1 Responsibilities

- draft creation;
- revision history;
- branches where supported;
- author locks or collaboration;
- autosave;
- comments;
- merge support;
- draft retention;
- draft export.

### 17.2 Data Boundary

Draft data is separate from published packages.

Runtime services never read draft storage.

---

## 18. Designer Plugins

Each artifact type has a designer plugin.

### 18.1 Initial Plugins

- Product Designer;
- Form Designer;
- Field Designer;
- Rule Designer;
- Decision Table Designer;
- Expression Designer;
- Workflow Designer;
- Mapping Designer;
- Document Template Designer;
- Notification Designer;
- Report Designer;
- API Designer where approved.

### 18.2 Plugin Contract

Each plugin provides:

- schema;
- editor;
- validation adapter;
- dependency extraction;
- preview adapter;
- comparison;
- serialization;
- migration support;
- documentation.

---

## 19. Validation Framework

The Validation Framework coordinates:

- schema validation;
- semantic validation;
- dependency validation;
- compatibility validation;
- security validation;
- tenant validation;
- domain validation;
- test execution.

Validation providers are registered by artifact type.

---

## 20. Preview and Simulation

Preview executes candidate behavior in isolation.

### 20.1 Responsibilities

- use production-compatible semantics;
- suppress real side effects;
- use synthetic or masked data;
- mock external providers;
- produce execution trace;
- show expected domain calls;
- report warnings.

---

## 21. Publication Service

Publication converts an approved draft into an immutable package.

### 21.1 Responsibilities

- final validation;
- dependency locking;
- compilation where applicable;
- content hashing;
- package creation;
- provenance;
- publication event;
- immutable storage.

---

## 22. Activation Management

Activation determines where and when a package is eligible for use.

### 22.1 Activation Dimensions

- environment;
- tenant;
- product version;
- effective date;
- locale;
- channel;
- rollout group;
- overlay set.

---

# Part IV — Runtime Platform Services

---

## 23. Identity Platform

### 23.1 Responsibilities

- Identity User;
- authentication integration;
- memberships;
- roles;
- permissions;
- service accounts;
- acting-on-behalf-of context;
- access review;
- session policy.

### 23.2 Non-Responsibilities

- customer or policyholder business record;
- domain party relationships;
- customer lifecycle.

---

## 24. Tenant Management

### 24.1 Responsibilities

- tenant identity;
- tenant lifecycle;
- isolation tier;
- feature entitlements;
- tenant configuration;
- provisioning;
- suspension;
- migration;
- exit;
- tenant administrator delegation.

---

## 25. Metadata Runtime Resolver

### 25.1 Responsibilities

- resolve exact artifact version;
- resolve tenant overlays;
- validate activation;
- validate runtime compatibility;
- load immutable package;
- cache effective artifact;
- expose lineage.

### 25.2 Non-Responsibilities

- draft editing;
- artifact approval;
- business execution;
- domain state mutation.

---

## 26. Rule Engine

### 26.1 Responsibilities

- execute published rule metadata;
- validate typed input;
- return typed output;
- return reason codes;
- return trace;
- enforce limits.

### 26.2 Non-Responsibilities

- direct database access;
- direct external calls;
- domain state mutation;
- final domain authorization.

---

## 27. Decision Engine

### 27.1 Responsibilities

- execute decision tables and decision graphs;
- apply hit policy;
- return structured outcomes;
- expose reason codes;
- enforce deterministic behavior.

---

## 28. Expression Engine

### 28.1 Responsibilities

- execute restricted typed expressions;
- expose approved function catalogue;
- enforce resource limits;
- produce trace;
- reject unsafe functions.

---

## 29. Workflow Platform

The Workflow Platform includes:

- workflow metadata interpreter where approved;
- code-defined Temporal workflows;
- worker registration;
- Activity registry;
- human-task coordination;
- workflow support APIs;
- workflow observability.

### 29.1 Boundary

Temporal provides durable coordination.

Owning domain services validate and persist business effects.

---

## 30. Notification Service

### 30.1 Responsibilities

- resolve template;
- resolve branding;
- resolve localization;
- apply consent policy;
- dispatch to provider;
- track delivery status;
- audit;
- retry.

### 30.2 Non-Responsibilities

- domain decision about whether a notification is legally required;
- customer master data ownership;
- provider credential exposure.

---

## 31. Document Service

### 31.1 Responsibilities

- resolve template;
- render document;
- combine fragments;
- apply branding;
- store document metadata;
- return document reference;
- audit generation.

### 31.2 Boundary

Domain service determines when and why the document is generated.

---

## 32. File Storage Service

### 32.1 Responsibilities

- upload;
- download;
- tenant isolation;
- content-type validation;
- size limits;
- scanning;
- retention;
- object reference;
- signed access;
- audit.

---

## 33. Search Service

### 33.1 Responsibilities

- index derived content;
- tenant filtering;
- authorization filtering;
- full-text search;
- rebuild;
- delete propagation;
- search API.

### 33.2 Boundary

Search is not authoritative.

---

## 34. Audit Service

### 34.1 Responsibilities

- receive audit records;
- preserve integrity;
- tenant scope;
- secure access;
- search;
- export;
- retention;
- correlation.

---

## 35. Configuration Service

### 35.1 Responsibilities

- configuration schemas;
- environment configuration;
- tenant configuration;
- versioning;
- validation;
- effective dates;
- configuration resolution.

### 35.2 Boundary

Configuration does not store secrets or business aggregates.

---

## 36. Reporting Service

### 36.1 Responsibilities

- governed datasets;
- report definitions;
- dashboard definitions;
- tenant-aware execution;
- export;
- scheduling;
- access control.

### 36.2 Boundary

Reporting uses derived or governed data sources.

---

## 37. Scheduler

### 37.1 Responsibilities

- recurring job definitions;
- tenant scope;
- calendars;
- triggering;
- monitoring;
- duplicate prevention.

### 37.2 Boundary

Scheduled jobs call service APIs or publish governed work.

They do not write service databases directly.

---

## 38. AI Gateway

### 38.1 Responsibilities

- model-provider abstraction;
- prompt resolution;
- retrieval;
- model routing;
- tool governance;
- output validation;
- cost control;
- tenant isolation;
- audit;
- fallback.

### 38.2 Boundary

AI output is advisory or draft until validated by deterministic services and humans where required.

---

# Part V — Insurance Domain Logical Architecture

---

## 39. Insurance Context Overview

```mermaid
flowchart LR
    Party["Business Person / Party"]
    Proposal["Proposal"]
    Product["Product Interpretation"]
    Underwriting["Underwriting"]
    Policy["Policy"]
    Endorsement["Endorsement"]
    Billing["Billing"]
    Claims["Claims"]
    Collections["Collections"]
    Renewal["Renewal"]
    Cancellation["Cancellation"]

    Party --> Proposal
    Product --> Proposal
    Proposal --> Underwriting
    Underwriting --> Policy
    Policy --> Endorsement
    Policy --> Billing
    Policy --> Claims
    Billing --> Collections
    Policy --> Renewal
    Policy --> Cancellation
    Endorsement --> Billing
    Endorsement --> Policy
```

This is a preliminary logical context map.

Detailed ownership and contracts will be defined in domain documents.

---

## 40. Business Person and Party Context

### 40.1 Responsibilities

- people;
- organizations;
- party roles;
- addresses;
- contact methods;
- relationships;
- business identity;
- consent references.

### 40.2 Boundary

This context is not the Identity Platform.

It owns business-person meaning.

---

## 41. Proposal Context

### 41.1 Responsibilities

- application or proposal draft;
- captured risk information;
- selected product;
- requested coverages;
- proposal status;
- submission;
- proposal documents;
- proposal references.

---

## 42. Product Interpretation Context

### 42.1 Responsibilities

- interpret published insurance product metadata;
- expose product runtime view;
- resolve coverages;
- resolve commitments;
- resolve questions;
- expose product-version contract;
- validate product compatibility.

### 42.2 Boundary

Metadata Runtime owns package lifecycle (registry, activation, resolution).

Product Interpretation owns insurance semantics.

---

## 43. Underwriting Context

### 43.1 Responsibilities

- underwriting case;
- risk evaluation;
- referrals;
- evidence;
- approval;
- decline;
- conditions;
- underwriting decisions;
- domain audit.

### 43.2 Platform Use

May call:

- Rule Engine;
- Decision Engine;
- AI Gateway;
- Document Service;
- Workflow Platform.

---

## 44. Policy Context

### 44.1 Responsibilities

- policy aggregate;
- policy number;
- policy version;
- issued state;
- effective periods;
- coverages;
- commitments;
- insured risks;
- domain events;
- current and historical policy view.

### 44.2 Boundary

Policy owns authoritative policy state.

---

## 45. Endorsement Context

### 45.1 Responsibilities

- endorsement request;
- requested changes;
- validation;
- effective date;
- approval;
- financial impact reference;
- status;
- completion;
- cancellation;
- rejection;
- domain audit.

### 45.2 Coordination

Temporal coordinates the long-running endorsement process.

Endorsement Context remains the system of record.

---

## 46. Billing Context

### 46.1 Responsibilities

- premium obligation;
- invoice;
- billing schedule;
- adjustment;
- refund obligation (not payment execution);
- reconciliation references;
- financial billing events.

---

## 46A. Payment Context

### 46A.1 Responsibilities

- payment attempt;
- payment execution;
- payment status;
- payment allocation;
- refund execution;
- reversal execution.

Payment owns allocation and execution of money movement. Billing owns the receivable/obligation side. See ADR-029.

### 46A.2 Boundary with Claims

Claims owns payment authorization for claim payouts. Payment executes authorized payouts; Claims does not execute payment.

---

## 47. Claims Context

### 47.1 Responsibilities

- claim;
- loss event;
- coverage validation;
- claimant;
- reserve;
- assessment;
- decision;
- payment authorization;
- claim documents;
- claim lifecycle.

### 47.2 Boundary with Payment

Claims owns payment authorization. Payment Context executes authorized payouts (ADR-029).

---

## 48. Collections Context

### 48.1 Responsibilities

- overdue obligation;
- collection case;
- reminders;
- payment plan;
- escalation;
- status;
- collection events.

---

## 49. Renewal Context

### 49.1 Responsibilities

- renewal eligibility;
- renewal offer;
- re-underwriting;
- renewal product version;
- renewal decision;
- conversion into new policy term.

---

## 50. Cancellation Context

### 50.1 Responsibilities

- cancellation request;
- cancellation reason;
- effective date;
- financial impact;
- approval;
- policy termination coordination;
- cancellation documents.

---

# Part VI — Integration Hub Logical Architecture

---

## 51. API Gateway

### 51.1 Responsibilities

- external request boundary;
- authentication enforcement;
- tenant selection validation;
- coarse authorization;
- routing;
- rate limiting;
- request size control;
- correlation;
- policy enforcement.

### 51.2 Boundary

Final resource authorization remains with owning service.

---

## 52. API Registry

### 52.1 Responsibilities

- OpenAPI catalogue;
- ownership;
- environment endpoints;
- authentication;
- support status;
- consumer inventory;
- deprecation.

---

## 53. Event Catalogue

### 53.1 Responsibilities

- event definitions;
- schemas;
- producer ownership;
- topic mapping;
- partition key;
- tenant model;
- consumers;
- compatibility;
- replay guidance.

---

## 54. Connector Registry

### 54.1 Responsibilities

- connector identity;
- provider;
- operations;
- configuration schema;
- credential references;
- health;
- version;
- tenant support;
- deprecation.

---

## 55. Connector Runtime

### 55.1 Responsibilities

- provider authentication;
- provider request;
- provider response;
- timeout;
- retry;
- circuit breaker;
- rate limit;
- provider telemetry;
- error normalization.

---

## 56. Mapping Runtime

### 56.1 Responsibilities

- source-to-target transformation;
- schema validation;
- reference-data lookup;
- type conversion;
- error reporting;
- mapping trace;
- mapping version.

### 56.2 Boundary

Mapping does not approve business state.

---

## 57. Partner Operations

### 57.1 Responsibilities

- onboarding;
- sandbox;
- endpoint validation;
- credentials;
- partner health;
- dead-letter operations;
- replay;
- incident coordination;
- contract migration.

---

# Part VII — Logical Communication Rules

---

## 58. Synchronous Communication

All synchronous interactions use REST and OpenAPI.

### 58.1 Allowed Uses

- query authoritative state;
- submit command;
- evaluate generic engine;
- request metadata resolution;
- start workflow;
- request document job;
- call external provider through connector.

### 58.2 Constraints

- explicit timeout;
- authentication;
- tenant context;
- authorization;
- idempotency where needed;
- standard error model;
- bounded dependency depth.

---

## 59. Event Communication

Kafka distributes completed facts.

### 59.1 Uses

- read-model updates;
- search indexing;
- reporting;
- integration reactions;
- audit feeds;
- domain-event publication;
- platform lifecycle events.

### 59.2 Constraints

- versioned schema;
- tenant context;
- idempotent consumer;
- no hidden command semantics;
- explicit producer ownership.

---

## 60. Workflow Coordination

Temporal coordinates long-running processes.

### 60.1 Uses

- endorsement;
- claim investigation;
- tenant provisioning;
- external approvals;
- delayed billing;
- document-signature flow.

### 60.2 Constraints

- deterministic workflow code;
- I/O in Activities;
- domain mutations through REST;
- tenant context;
- idempotent Activities;
- version-safe deployment.

---

# Part VIII — Dependency Rules

---

## 61. Dependency Direction

The following dependency rules apply:

1. Channels depend on APIs, not databases.
2. Product Studio depends on design-time contracts.
3. Runtime engines depend on published artifact contracts.
4. Domain services may depend on generic platform services.
5. Platform services shall not depend on domain implementations.
6. Integration Hub depends on domain and platform API contracts.
7. Domain services shall not depend on provider-specific connector internals.
8. Derived read models depend on events or governed data products.
9. Shared libraries shall not contain domain ownership.
10. AI Gateway remains independent of domain persistence.

---

## 62. Allowed Dependency Matrix

| From | To | Allowed | Notes |
|---|---|---:|---|
| Channel | API Gateway | Yes | External entry |
| Channel | Service database | No | Prohibited |
| Product Studio | Draft Workspace | Yes | Design-time |
| Product Studio | Production domain database | No | Prohibited |
| Domain Service | Platform Engine | Yes | Generic capability |
| Platform Service | Domain database | No | Prohibited |
| Domain Service | Domain Service REST API | Yes | Bounded |
| Domain Service | Another domain database | No | Prohibited |
| Integration Hub | Domain REST API | Yes | Governed |
| Integration Hub | Domain database | No | Prohibited |
| Reporting | Operational database | No by default | Use governed data product |
| AI Gateway | Domain REST API through tool | Yes | Scoped |
| AI Provider | Domain Service directly | No | Must use AI Gateway |

---

## 63. Circular Dependency Prevention

Circular logical dependencies shall be prevented through:

- context map review;
- dependency graph;
- shared contract extraction only when truly neutral;
- events;
- workflow coordination;
- anti-corruption layers;
- ownership clarification.

A cycle between services usually indicates:

- unclear ownership;
- over-splitting;
- shared aggregate;
- misplaced platform capability;
- hidden process coupling.

---

# Part IX — Shared Libraries and Contracts

---

## 64. Shared Library Principle

Shared libraries may contain:

- technical error types;
- tracing helpers;
- tenant context types;
- OpenAPI support;
- event envelope;
- testing utilities;
- security adapters;
- resilience configuration.

Shared libraries shall not contain:

- policy entities;
- claim entities;
- domain rules;
- domain repositories;
- domain service logic;
- mutable shared configuration.

---

## 65. Contract Packages

Generated contract packages may exist for:

- OpenAPI clients;
- event schemas;
- metadata schemas;
- configuration schemas;
- component schemas;
- AI tool schemas.

Contract packages shall remain versioned and owned.

---

## 66. Shared Kernel Caution

A DDD Shared Kernel is permitted only when:

- ownership is explicit;
- both contexts coordinate change;
- semantics are truly shared;
- versioning is controlled;
- the shared scope is minimal.

The default is not to create a shared domain model.

---

# Part X — Data Ownership in Logical Architecture

---

## 67. Service-Owned Persistence

Each logical service owns its persistence.

Examples:

- Identity Platform owns identity records.
- Tenant Management owns tenant records.
- Metadata Runtime owns Package Registry, promotion eligibility, activation, and resolution; Product Studio owns drafts and publication requests (ADR-020).
- Policy owns policy data.
- Endorsement owns endorsement data.
- Billing owns billing obligations.
- Payment owns payment attempts, execution, status, allocation, refund execution, and reversal execution.
- Claims owns claims.
- Audit Service owns audit records.

---

## 68. Derived Data

Derived stores include:

- search indexes;
- reporting read models;
- dashboards;
- caches;
- AI retrieval indexes.

Derived data shall be:

- rebuildable;
- tenant-aware;
- source-linked;
- non-authoritative;
- deletion-aware.

---

## 69. Object Ownership

Files and documents require two forms of ownership:

- technical object ownership by File or Document Service;
- business association ownership by domain service.

The domain stores the business reference.

The file service stores object metadata and access policy.

---

# Part XI — Security and Tenant Boundaries

---

## 70. Identity Context

Identity Platform establishes principals and memberships.

Every service performs resource authorization.

---

## 71. Tenant Context

Tenant context is propagated through:

- REST;
- Kafka;
- Temporal;
- caches;
- search;
- object references;
- audit;
- AI requests.

Missing tenant context causes rejection for tenant-scoped operations.

---

## 72. Privileged Operations

Privileged operations include:

- tenant provisioning;
- role assignment;
- metadata publication;
- production activation;
- replay;
- workflow cancellation;
- data export;
- secret rotation;
- AI tool approval.

These require dedicated permissions and audit.

---

# Part XII — Extension Model

---

## 73. Platform Extension Points

The platform may be extended through:

- new domain services;
- new metadata artifact types;
- new designer plugins;
- new runtime providers;
- new low-code components;
- new connectors;
- new AI tools;
- new data products;
- new channel applications.

---

## 74. New Domain Onboarding

A new domain shall define:

1. domain mission;
2. ubiquitous language;
3. bounded contexts;
4. aggregates;
5. domain events;
6. platform capabilities reused;
7. domain-specific metadata;
8. integration requirements;
9. tenant behavior;
10. data ownership.

The platform kernel should not change.

---

## 75. New Platform Capability Admission

A new capability becomes shared only when:

- multiple domains need it;
- semantics remain neutral;
- stable contracts exist;
- ownership exists;
- support and funding exist;
- domain state remains outside.

---

# Part XIII — Logical Failure Boundaries

---

## 76. Failure Isolation

Logical services should fail independently where possible.

Examples:

- Product Studio outage does not stop runtime.
- Search outage does not stop policy updates.
- Notification provider outage queues notifications.
- AI provider outage falls back or routes to manual review.
- Reporting outage does not block transactions.
- One connector failure does not block unrelated providers.

---

## 77. Degraded Operation

Degraded modes shall be explicit.

Examples:

- cached metadata resolution;
- delayed event consumers;
- manual workflow review;
- deferred notification;
- search unavailable;
- AI feature disabled;
- provider fallback.

---

# Part XIV — Logical Observability

---

## 78. Observability Boundaries

Every logical service shall expose:

- structured logs;
- metrics;
- traces;
- health;
- business signals;
- audit events where applicable.

### 78.1 Correlation

Correlation shall link:

- channel request;
- service calls;
- events;
- workflows;
- connector calls;
- AI execution;
- domain state transition.

---

## 79. Service Catalogue

Every logical service shall have a service-catalogue entry with:

- name;
- mission;
- owner;
- APIs;
- events;
- data;
- dependencies;
- deployment;
- health;
- runbook;
- SLOs;
- status.

---

# Part XV — Logical Architecture Quality Scenarios

---

## 80. Modifiability Scenario

A new form field is added to a product.

Expected behavior:

- Product Studio draft changes;
- validation runs;
- new artifact version is published;
- activation occurs;
- runtime renders new field;
- no unrelated service rebuild is required.

---

## 81. Domain Extension Scenario

A healthcare domain is added.

Expected behavior:

- new healthcare contexts are created;
- existing platform services are reused;
- new domain metadata types may be registered;
- platform kernel remains unchanged;
- shared services do not acquire healthcare-specific invariants.

---

## 82. External Provider Change Scenario

A payment provider changes its API.

Expected behavior:

- connector and mapping are updated;
- Billing contract remains stable;
- provider model does not leak into Billing;
- no Policy change is required.

---

## 83. Tenant Customization Scenario

A tenant changes notification wording and branding.

Expected behavior:

- tenant overlay changes;
- publication and activation occur;
- Notification Service resolves tenant-specific artifact;
- other tenants are unaffected;
- no source-code branch is created.

---

## 84. AI Failure Scenario

An AI model provider is unavailable.

Expected behavior:

- AI Gateway detects failure;
- approved fallback or manual path is used;
- no domain state is corrupted;
- incident and metrics are recorded.

---

# Part XVI — Logical Architecture Risks

---

## 85. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| LOG-001 | Platform service accumulates domain logic | Platform coupling | Capability admission governance |
| LOG-002 | Too many microservices too early | Operational burden | Bounded-context and team-alignment review |
| LOG-003 | Shared library becomes shared domain model | Tight coupling | Minimal technical libraries |
| LOG-004 | Product Studio and runtime share mutable state | Production risk | Plane separation |
| LOG-005 | Integration Hub becomes central workflow engine | Ownership confusion | Temporal and domain boundaries |
| LOG-006 | Reporting queries operational databases | Performance risk | Read models and data products |
| LOG-007 | AI tools bypass resource ownership | Unauthorized effects | Scoped REST tools and authorization |
| LOG-008 | Tenant context omitted in derived stores | Data leakage | Tenant-aware design and tests |
| LOG-009 | Domain cycles emerge | Deployment and ownership coupling | Context-map governance |
| LOG-010 | Future domain requires kernel changes | Platform redesign | Domain-neutral extension model |
| LOG-011 | Metadata runtime owns business invariants | Incorrect ownership | Domain interpretation layer |
| LOG-012 | Logical services have no operational owner | Production instability | Service catalogue gate |

---

# Part XVII — Architecture Decisions and Constraints

---

## 86. Decisions Confirmed

This logical view confirms:

1. Seven logical layers define the platform.
2. Product Studio is a separate design-time logical subsystem.
3. Runtime Platform Services are domain-neutral.
4. Insurance Core is a set of domain bounded contexts.
5. Integration Hub adapts but does not own business state.
6. All synchronous communication uses REST.
7. Kafka carries durable events.
8. Temporal coordinates durable workflows.
9. Databases are private to services.
10. Search, reporting, caches, and AI indexes are derived.
11. Identity User is distinct from Business Person.
12. Tenant context is universal.
13. AI access passes through AI Gateway.
14. Low-code output is governed metadata.
15. Future domains extend through new domain contexts and registered extensions.

---

## 87. Logical Constraints

- no direct cross-service database access;
- no runtime draft access;
- no tenant-specific code fork;
- no provider SDK in domain services;
- no arbitrary low-code scripts;
- no AI-owned domain state;
- no current dependency on a future cluster orchestrator;
- no business invariants in channels or Integration Hub.

---

# Part XVIII — Follow-On Specifications

---

## 88. Required Platform Specifications

The following service documents should follow:

- `platform/identity/01-identity-platform-overview.md`
- `platform/tenant-management/01-tenant-management-overview.md`
- `platform/metadata/01-metadata-service-overview.md`
- `platform/rule-engine/01-rule-engine-overview.md`
- `platform/decision-engine/01-decision-engine-overview.md`
- `platform/expression-engine/01-expression-engine-overview.md`
- `platform/workflow/01-workflow-platform-overview.md`
- `platform/audit/01-audit-service-overview.md`
- `platform/configuration/01-configuration-service-overview.md`

---

## 89. Required Product Studio Specifications

- `product-studio/01-studio-vision.md`
- `product-studio/02-studio-logical-architecture.md`
- `product-studio/03-artifact-model.md`
- `product-studio/04-designer-plugin-contract.md`
- `product-studio/05-component-registry.md`
- `product-studio/06-preview-and-simulation.md`
- `product-studio/07-publication-and-promotion.md`

---

## 90. Required Integration Hub Specifications

- `integration-hub/01-hub-vision.md`
- `integration-hub/02-hub-logical-architecture.md`
- `integration-hub/03-connector-model.md`
- `integration-hub/04-mapping-runtime.md`
- `integration-hub/05-api-registry.md`
- `integration-hub/06-event-catalogue.md`
- `integration-hub/07-partner-onboarding.md`
- `integration-hub/08-integration-monitoring.md`

---

## 91. Required Insurance Specifications

- `domains/insurance/01-domain-overview.md`
- `domains/insurance/02-ubiquitous-language.md`
- `domains/insurance/03-bounded-context-map.md`
- `domains/insurance/policy/01-policy-context.md`
- `domains/insurance/endorsement/01-endorsement-context.md`
- `domains/insurance/billing/01-billing-context.md`
- `domains/insurance/claims/01-claims-context.md`

---

# Part XIX — Review and Approval

---

## 92. Review Questions

Reviewers shall verify:

1. Are all logical layers necessary?
2. Are Product Studio and runtime clearly separated?
3. Are platform services domain-neutral?
4. Are domain services authoritative?
5. Are Integration Hub responsibilities constrained?
6. Are communication rules clear?
7. Are data ownership boundaries clear?
8. Is tenant context universal?
9. Is Identity separated from Business Person?
10. Are AI and low-code boundaries safe?
11. Are shared-library rules sufficient?
12. Are future-domain extension points clear?
13. Are logical dependencies acyclic?
14. Are failure boundaries realistic?
15. Does this architecture support Product Studio and Integration Hub parallel work?
16. Are service specifications correctly prioritized?
17. Are risks complete?
18. Does the architecture align with quality attributes?
19. Does the architecture remain practical for Docker Compose?
20. Are unresolved issues suitable for ADRs?

---

## 93. Approval Criteria

This document may move from `Draft` to `Review` when:

- logical layers are accepted;
- top-level component diagram is accepted;
- Product Studio decomposition is accepted;
- runtime platform services are accepted;
- Insurance contexts are accepted provisionally;
- Integration Hub decomposition is accepted;
- communication and dependency rules are accepted;
- data, tenant, security, AI, and low-code boundaries are accepted;
- follow-on specifications are confirmed.

This document may move from `Review` to `Approved` when:

- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Integration Architect approves;
- Insurance Domain Architect approves;
- Security Architect approves;
- Data Architect approves;
- Operations Architect approves;
- disputed service boundaries are resolved or recorded as ADRs;
- service ownership is assigned.

---

## 94. References

### 94.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- all foundation documents listed in Section 2;
- `03-runtime-architecture.md`;
- `04-deployment-architecture.md`;
- `05-security-architecture.md`;
- `06-data-architecture.md`;
- `07-integration-architecture.md`;
- `08-observability-architecture.md`;
- `09-tenancy-architecture.md`;
- `10-disaster-recovery-architecture.md`.

### 94.2 External References

- ISO/IEC/IEEE 42010 architecture-description principles
- C4 model logical and container concepts
- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Clean Architecture by Robert C. Martin
- Team Topologies by Matthew Skelton and Manuel Pais
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- OpenAPI Specification
- AsyncAPI Specification
- Temporal durable-execution principles
- OpenTelemetry
- Docker Compose Specification
