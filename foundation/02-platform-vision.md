# Platform Vision
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the authoritative vision for the Metadata-Driven Enterprise Digital Platform.

It establishes the intended business and technical identity of the platform, the outcomes it is expected to enable, the boundaries that protect its long-term maintainability, and the target architecture toward which all implementation work shall converge.

The vision is deliberately broader than the first insurance implementation. Insurance is the first domain proving the platform, but it is not the definition of the platform. The platform shall support future business domains by adding domain services, domain metadata, domain user experiences, and domain integrations without redesigning or modifying the platform kernel.

This document provides the strategic foundation for:

- platform investment decisions;
- product and engineering planning;
- domain onboarding;
- platform capability prioritization;
- service decomposition;
- metadata governance;
- security and tenancy design;
- integration strategy;
- deployment strategy;
- architecture review;
- technical-roadmap management;
- stakeholder alignment;
- long-term product positioning.

The document is normative for the intended direction of the platform. Detailed service contracts, data models, operational specifications, and implementation decisions shall be defined in later architecture documents and Architecture Decision Records.

---

## 2. Relationship to the Master Architecture Specification

This document is governed by [`foundation/01-master-prompt.md`](./01-master-prompt.md).

The master architecture specification defines mandatory authoring rules, architecture principles, technology constraints, documentation standards, and prohibited shortcuts. This platform vision applies those rules to the strategic definition of the platform.

Where this vision introduces a capability, architectural expectation, or boundary, later documents shall refine it without weakening the following core commitments:

1. The platform kernel remains domain-neutral.
2. Business domains own their business meaning and invariants.
3. Configurable behavior is governed as metadata.
4. Design-time authoring is separated from runtime execution.
5. Internal and external synchronous communication uses REST.
6. Asynchronous communication uses governed events, primarily through Kafka.
7. Docker Compose is the current deployment and composition baseline.
8. Temporal provides durable workflow execution, initially for insurance endorsement orchestration.
9. Multi-tenancy, security, auditability, and observability are foundational rather than optional.
10. Long-term maintainability takes priority over local implementation convenience.

---

## 3. Vision Context

### 3.1 Enterprise Application Problem

Large enterprise systems frequently become difficult to evolve because business capabilities are implemented as tightly coupled combinations of:

- user-interface code;
- database structures;
- business logic;
- process logic;
- integration logic;
- product configuration;
- reporting logic;
- security checks;
- tenant-specific branches;
- operational scripts.

In such systems, a business change that appears small may require coordinated changes across several applications, teams, repositories, databases, and release schedules.

Common consequences include:

- long change lead times;
- duplicated logic;
- inconsistent decisions across channels;
- fragile integrations;
- expensive regression testing;
- inability to explain historical behavior;
- tenant customizations embedded in source code;
- dependency on specialist developers for routine configuration;
- business rules hidden in user-interface components;
- workflow behavior scattered across services;
- limited reuse across products and business units;
- difficulty introducing new domains;
- high operational risk during upgrades;
- increasing cost of ownership over time.

Enterprise platforms such as Guidewire, Salesforce Platform, Microsoft Dynamics 365, ServiceNow, SAP, Mendix, Appian, and OutSystems demonstrate that configurable platforms can provide significant reuse and acceleration. However, configurable enterprise platforms also create risks when metadata becomes ungoverned, when platform and domain responsibilities are blurred, or when low-code functionality becomes a parallel architecture outside normal engineering controls.

The target platform shall preserve the advantages of a configurable enterprise platform while enforcing strong software-architecture boundaries.

### 3.2 Strategic Opportunity

The organization has an opportunity to create a reusable digital foundation in which:

- domain teams focus on business capabilities and invariants;
- platform teams provide reusable technical and execution capabilities;
- product teams configure products and experiences through governed metadata;
- integration teams expose and consume stable contracts;
- operations teams observe a consistent runtime model;
- security teams apply controls across all domains;
- tenants receive controlled configuration and isolation;
- new domains reuse platform capabilities instead of rebuilding them;
- artificial intelligence capabilities are introduced through governed services;
- long-running processes are durable, observable, and recoverable;
- platform evolution is driven by explicit compatibility rules.

The platform is therefore not only a software system. It is an operating model for building and evolving enterprise digital solutions.

---

## 4. Vision Statement

The Metadata-Driven Enterprise Digital Platform shall be a secure, modular, multi-tenant, cloud-ready application foundation that enables enterprise business solutions to be designed, configured, integrated, operated, and evolved through a combination of reusable platform services, independent domain services, governed metadata, stable REST APIs, durable workflows, and event-driven communication.

The platform shall remain unchanged when a new business domain is introduced. New domains shall be added through independently owned domain services and domain-specific solution packages that consume standard platform capabilities.

The platform shall allow business variability to be expressed through controlled metadata while preserving typed domain models, explicit service ownership, enforceable business invariants, and professional software-delivery practices.

---

## 5. Mission

The mission of the platform is to reduce the cost and risk of building enterprise applications without sacrificing architectural integrity.

The platform shall accomplish this mission by:

- implementing generic capabilities once;
- separating platform capabilities from domain capabilities;
- making configurable behavior explicit and versioned;
- providing controlled design-time authoring;
- providing independent runtime execution services;
- enforcing API and event contracts;
- enabling durable business-process orchestration;
- standardizing identity, security, audit, search, reporting, notifications, documents, files, integration, and observability;
- supporting multiple tenants without hardcoded tenant behavior;
- supporting multiple domains without changing the platform kernel;
- enabling low-code composition under engineering governance;
- enabling artificial intelligence through secure, observable, policy-controlled access;
- preserving implementation portability through clean and hexagonal architecture.

---

## 6. Strategic Objectives

### 6.1 Domain Independence

The platform shall support insurance first and future domains including:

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

The introduction of a new domain shall not require changes to the platform’s fundamental:

- identity model;
- metadata lifecycle;
- rule execution contract;
- workflow execution contract;
- API standards;
- event envelope;
- tenant propagation model;
- audit model;
- file model;
- document-generation model;
- notification model;
- deployment model;
- observability model.

### 6.2 Configurability Without Architectural Erosion

The platform shall make variable behavior configurable where variability is expected and valuable.

Examples include:

- product definitions;
- forms;
- fields;
- layouts;
- validation;
- visibility;
- defaulting;
- formulas;
- workflows;
- decisions;
- expressions;
- integrations;
- mappings;
- notifications;
- document templates;
- reports;
- dashboards;
- reference data;
- localization;
- tenant overlays.

Configurability shall not be used to conceal unclear ownership or to replace domain code that is better expressed through typed aggregates and application services.

### 6.3 Faster Change with Controlled Risk

The platform shall allow approved metadata changes to move through validation, review, publication, activation, monitoring, rollback, supersession, and retirement without requiring an application rebuild for every business change.

This capability shall reduce lead time while maintaining:

- version traceability;
- environment promotion;
- compatibility validation;
- approval records;
- execution traceability;
- rollback capability;
- tenant isolation;
- test evidence.

### 6.4 Reusable Platform Capabilities

Generic capabilities shall be reusable across all domains through stable APIs and events.

A future banking service, healthcare service, or government service shall consume the same generic:

- identity;
- metadata;
- rules;
- workflow;
- decision;
- expression;
- notifications;
- documents;
- files;
- scheduling;
- search;
- audit;
- reporting;
- configuration;
- integration;
- event;
- tenancy;
- observability capabilities.

### 6.5 Independent Domain Evolution

Each domain shall evolve through its own bounded contexts, teams, data stores, APIs, events, and release plans.

The platform shall not force all domains into a single shared enterprise object model.

### 6.6 Operational Consistency

All platform and domain services shall follow consistent standards for:

- health checks;
- structured logging;
- metrics;
- tracing;
- security;
- tenant propagation;
- error responses;
- API documentation;
- event documentation;
- container packaging;
- Docker Compose integration;
- configuration;
- secret access;
- audit;
- resilience;
- testing.

### 6.7 Long-Term Technology Adaptability

The architecture shall isolate business policy from infrastructure technology.

The platform shall be able to evolve its:

- database products;
- message brokers;
- object-storage providers;
- identity providers;
- document renderers;
- search technologies;
- cloud environments;
- deployment orchestrators;
- notification providers;
- artificial intelligence providers;

without rewriting domain logic.

---

## 7. Business Outcomes

The platform vision shall be evaluated by business outcomes rather than by the number of technical services created.

### 7.1 Reduced Time to Launch

A new product variation, form, decision table, workflow, notification, document template, report, or integration mapping should be introduced through governed metadata when the change does not require a new domain invariant.

### 7.2 Reduced Duplicate Implementation

Capabilities such as identity, workflow, rules, notifications, files, documents, search, audit, and reporting shall not be reimplemented independently inside each business domain.

### 7.3 Consistent Business Behavior

A rule or decision shall produce consistent results across:

- web channels;
- mobile channels;
- partner portals;
- internal operations;
- batch processing;
- workflow execution;
- external API usage.

### 7.4 Improved Auditability

The platform shall make it possible to determine:

- which artifact version was executed;
- which identity initiated the action;
- which tenant owned the action;
- which workflow instance coordinated the process;
- which rule or decision produced the outcome;
- which domain service accepted the state transition;
- which events were published;
- which integrations were invoked;
- which documents and notifications were generated.

### 7.5 Controlled Tenant Variation

Tenant-specific requirements shall be handled through governed configuration, metadata overlays, feature entitlements, or isolated extensions rather than source-code branches.

### 7.6 Faster Domain Expansion

A new domain shall reuse platform capabilities and focus implementation effort on domain models, domain workflows, integrations, and user experiences.

### 7.7 Improved Operational Resilience

Long-running processes shall survive service restarts and temporary dependency failures.

Insurance endorsement processing is the first required example. Temporal shall coordinate endorsement steps, retries, timers, approvals, and compensation while the Endorsement, Policy, Billing, Document, and Notification services retain ownership of their authoritative state.

---

## 8. Stakeholders

### 8.1 Stakeholder Map

| Stakeholder | Primary Interest | Platform Expectation |
|---|---|---|
| Executive Sponsors | Investment return and strategic differentiation | Reusable foundation, predictable delivery, reduced duplication |
| Product Leadership | Product and market responsiveness | Configurable products and experiences |
| Domain Owners | Correct business outcomes | Domain ownership and enforceable invariants |
| Enterprise Architects | Coherent long-term architecture | Explicit principles, boundaries, traceability |
| Platform Architects | Reusable technical capabilities | Stable platform contracts and extension mechanisms |
| Solution Architects | Implementable solutions | Clear service interactions and deployment patterns |
| Engineering Teams | Development productivity | Consistent templates, APIs, local runtime, test infrastructure |
| Product Studio Users | Safe design-time authoring | Usable designers, validation, preview, approval |
| Operations Teams | Stable operations | Observability, runbooks, deployment consistency |
| Security Teams | Risk reduction | Identity, authorization, isolation, audit, secure defaults |
| Data Teams | Governed data access | Ownership, data products, schemas, lineage |
| Integration Teams | Reliable interoperability | API registry, connectors, mappings, replay |
| Tenant Administrators | Delegated configuration | Scoped administration and tenant visibility |
| Compliance and Audit | Evidence and accountability | Immutable histories and controlled access |
| Business Users | Reliable business applications | Correct, responsive, explainable experiences |
| External Partners | Stable integration contracts | Documented REST APIs and event contracts |
| AI Governance Teams | Safe model use | Controlled access, evaluation, audit, data protection |

### 8.2 Architecture Responsibilities by Stakeholder

The platform vision requires distributed accountability.

The platform team owns generic capabilities and their contracts.

Domain teams own:

- domain language;
- aggregates;
- invariants;
- domain services;
- domain data;
- domain events;
- domain-specific metadata;
- domain-specific integrations;
- domain operational outcomes.

Product Studio teams own:

- authoring experiences;
- validation experiences;
- collaboration;
- artifact lifecycle;
- preview integration;
- design-time usability.

Operations teams own:

- environment reliability;
- monitoring;
- incident response;
- backup;
- recovery;
- capacity;
- deployment execution.

Security teams define and review:

- authentication policy;
- authorization policy;
- service identity;
- tenant isolation;
- secret management;
- audit requirements;
- data protection;
- threat models.

---

## 9. Scope

### 9.1 Platform Scope

The platform shall provide a reusable foundation for:

- enterprise user experiences;
- metadata design;
- metadata publication;
- metadata runtime execution;
- business rule execution;
- decision execution;
- expression execution;
- workflow orchestration;
- identity and access;
- multi-tenancy;
- configuration;
- notifications;
- document generation;
- file management;
- search;
- audit;
- scheduling;
- reporting;
- event distribution;
- integration execution;
- API management;
- schema governance;
- feature management;
- localization;
- reference data;
- operational observability;
- artificial intelligence governance;
- low-code composition.

### 9.2 Initial Domain Scope

The first business domain is insurance.

The initial Insurance Core scope includes:

- proposal;
- policy;
- endorsement;
- claims;
- billing;
- collections;
- renewal;
- cancellation.

The detailed bounded-context decomposition may refine these names and responsibilities.

### 9.3 Initial Application Scope

The initial platform contains:

1. Product Studio;
2. Integration Hub;
3. Insurance Core;
4. reusable Platform Services;
5. shared operational infrastructure;
6. domain and platform user experiences.

### 9.4 Delivery Scope

The first delivery baseline shall use:

- Java 21;
- Spring Boot;
- Spring Security;
- REST;
- OpenAPI;
- PostgreSQL;
- MongoDB where document storage is justified;
- Redis;
- Kafka;
- RabbitMQ where queue semantics are required;
- Temporal;
- Docker;
- Docker Compose;
- React;
- TypeScript;
- Mantine UI.

### 9.5 Future Scope

Future capability may include:

- additional business domains;
- advanced marketplace packaging;
- tenant self-service;
- domain extension SDKs;
- richer low-code application composition;
- model-driven UI generation;
- artificial intelligence agents;
- advanced data products;
- geographic deployment;
- alternative container orchestration when operational requirements justify it.

---

## 10. Non-Goals

The platform is not intended to become:

- a universal data model containing every domain concept;
- a single monolithic application;
- a collection of technical services without business ownership;
- an unrestricted scripting platform;
- a replacement for all domain code;
- a generic workflow layer that owns business state;
- an integration layer that contains domain logic;
- a metadata database directly queried by all services;
- a low-code environment outside professional release governance;
- an artificial intelligence system allowed to bypass domain validation;
- a shared database used as the primary service-integration mechanism;
- a tenant-customization framework based on source-code branches;
- a centralized reporting query over every operational database;
- a deployment architecture that assumes capabilities not provided by Docker Compose;
- a reason to split every component into a separate service before its ownership and operational needs are understood.

---

## 11. Platform Identity

### 11.1 Definition

The platform is the set of domain-neutral capabilities, contracts, governance mechanisms, runtimes, and operational conventions used by one or more business domains.

A component belongs to the platform when it can provide value across domains without assuming domain-specific meaning.

Examples include:

- a Rule Engine that evaluates a rule set;
- a Workflow Engine that coordinates durable steps;
- a Document Service that renders a versioned template;
- an Audit Service that records accountable actions;
- a Notification Service that delivers a message;
- a Metadata Service that publishes immutable artifacts.

A component belongs to a domain when it owns business meaning.

Examples include:

- a Policy Service that issues and versions insurance policies;
- an Endorsement Service that owns endorsement requests and invariants;
- a Claims Service that owns claim lifecycle and adjudication;
- a future Banking Account Service that owns account state;
- a future Healthcare Encounter Service that owns clinical encounter state.

### 11.2 Platform Kernel

The platform kernel is the stable set of concepts and contracts that shall remain unchanged as domains are added.

The kernel includes:

- artifact identity;
- artifact versioning;
- metadata publication;
- runtime resolution;
- tenant context;
- identity context;
- REST API conventions;
- event envelope;
- audit conventions;
- configuration conventions;
- observability conventions;
- extension conventions;
- deployment conventions.

The kernel does not include:

- insurance coverage semantics;
- premium calculation;
- policy issuance;
- claim adjudication;
- banking balance rules;
- healthcare treatment rules;
- government eligibility semantics;
- logistics shipment lifecycle.

### 11.3 Platform Product Model

The platform itself shall be treated as an internal and potentially commercial product.

It shall have:

- a roadmap;
- product owners;
- service-level objectives;
- compatibility policies;
- release notes;
- deprecation policies;
- support models;
- developer documentation;
- design standards;
- operational documentation;
- onboarding processes;
- adoption metrics.

---

## 12. Vision Principles

### 12.1 Domain Meaning Remains in the Domain

Generic services execute capabilities. Domain services decide whether a business state transition is valid.

### 12.2 Metadata Is Governed Software

Executable metadata shall be versioned, tested, approved, published, traceable, and promoted between environments.

### 12.3 Design-Time Does Not Become Runtime

Designers author artifacts. Runtime services execute artifacts. Preview uses runtime behavior in an isolated context.

### 12.4 Published Versions Are Immutable

Production execution shall reference exact versions. Corrections create new versions.

### 12.5 One Synchronous Communication Standard

REST is the standard synchronous protocol for both internal and external communication.

This choice reduces:

- contract diversity;
- tooling diversity;
- operational complexity;
- debugging complexity;
- client-generation complexity;
- developer learning cost.

OpenAPI shall define and govern REST contracts.

### 12.6 Events Represent Facts

Kafka shall carry governed events where temporal decoupling and independent reaction are required.

Events shall not be used as undocumented remote commands.

### 12.7 Durable Workflows Coordinate; Services Own State

Temporal shall provide durable execution for workflow coordination.

Temporal workflow state records process progress. Domain services remain the systems of record for business data.

### 12.8 Current Operations Must Be Explicit

Docker Compose is the current runtime-composition and deployment baseline.

Availability, host placement, failover, scaling, rollout, and recovery shall be designed explicitly rather than assumed.

### 12.9 Security Is Enforced at Ownership Boundaries

The API Gateway provides an external control point, but each resource-owning service enforces authorization.

### 12.10 Tenant Context Is a Security Boundary

Tenant context shall be trusted, propagated, validated, included in data access, and included in caches and execution contexts.

### 12.11 Reuse Does Not Mean Shared Ownership

Services may reuse contracts, libraries, and platform capabilities without sharing domain entities or databases.

### 12.12 Architecture Evolves Through Evidence

Patterns and technologies shall be introduced when their benefits address measured requirements.

A future cluster orchestrator may be adopted when service count, host count, availability requirements, rollout needs, or operational scale can no longer be handled safely through Docker Compose. Such adoption shall require an Architecture Decision Record and a migration plan.

---

## 13. High-Level Architecture

### 13.1 Architecture Planes

The platform is organized into seven logical planes:

1. Experience Plane;
2. Design-Time Plane;
3. Control Plane;
4. Runtime Capability Plane;
5. Domain Plane;
6. Integration Plane;
7. Operations and Data Plane.

These planes are logical boundaries. They do not require a separate network or deployment boundary for every component.

### 13.2 Platform Context Diagram

```mermaid
flowchart TB
    subgraph Users["Users and External Actors"]
        BusinessUser["Business Users"]
        Designer["Product and Solution Designers"]
        TenantAdmin["Tenant Administrators"]
        Operator["Platform Operators"]
        Partner["Partners and External Systems"]
        Developer["Domain and Platform Developers"]
    end

    subgraph Experience["Experience Plane"]
        RuntimeUI["Runtime Web Applications"]
        StudioUI["Product Studio"]
        AdminUI["Administration Applications"]
        PartnerPortal["Partner Portals"]
    end

    subgraph Entry["Access and API Plane"]
        Gateway["API Gateway"]
        BFF["Channel and Experience APIs"]
        Registry["API Registry"]
    end

    subgraph Control["Platform Control Plane"]
        Identity["Identity Platform"]
        Tenant["Tenant Management"]
        Metadata["Metadata Service"]
        Config["Configuration Service"]
        Feature["Feature Management"]
        Reference["Reference Data Service"]
    end

    subgraph Runtime["Platform Runtime Capability Plane"]
        Rule["Business Rule Engine"]
        Workflow["Temporal-backed Workflow Engine"]
        Decision["Decision Engine"]
        Expression["Expression Engine"]
        Notification["Notification Service"]
        Document["Document Service"]
        File["File Storage Service"]
        Search["Search Service"]
        Reporting["Reporting Service"]
        Scheduler["Scheduler and Job Runtime"]
        Audit["Audit Service"]
    end

    subgraph Domains["Business Domain Plane"]
        Insurance["Insurance Core Services"]
        Banking["Future Banking Services"]
        Healthcare["Future Healthcare Services"]
        Government["Future Government Services"]
        Other["Other Future Domains"]
    end

    subgraph Integration["Integration Plane"]
        IntegrationHub["Integration Hub"]
        Connector["Connector Runtime"]
        Mapping["Mapping and Transformation"]
        Kafka["Kafka Event Backbone"]
        Rabbit["Optional Queue Broker"]
    end

    subgraph Operations["Operations and Data Plane"]
        PostgreSQL["PostgreSQL"]
        MongoDB["MongoDB"]
        Redis["Redis"]
        ObjectStorage["Object Storage"]
        Temporal["Temporal Server"]
        Observability["Logs, Metrics, Traces and Alerts"]
        Compose["Docker Compose Environments"]
    end

    BusinessUser --> RuntimeUI
    Designer --> StudioUI
    TenantAdmin --> AdminUI
    Operator --> AdminUI
    Partner --> PartnerPortal
    Developer --> Registry

    RuntimeUI --> Gateway
    StudioUI --> Gateway
    AdminUI --> Gateway
    PartnerPortal --> Gateway
    Gateway --> BFF

    BFF --> Control
    BFF --> Runtime
    BFF --> Domains

    StudioUI --> Metadata
    Metadata --> Kafka
    Runtime --> Metadata

    Domains --> Runtime
    Domains --> Kafka
    Runtime --> Kafka
    Kafka --> IntegrationHub
    IntegrationHub --> Connector
    Connector --> Partner
    Mapping --> Connector

    Identity --> Gateway
    Identity --> Runtime
    Identity --> Domains

    Control --> Operations
    Runtime --> Operations
    Domains --> Operations
    Integration --> Operations
```

### 13.3 Architectural Interpretation

The diagram establishes several important boundaries.

The Experience Plane shall not own authoritative business logic.

The Control Plane governs identities, tenants, metadata, configuration, features, and reference data.

The Runtime Capability Plane executes generic platform behavior.

The Domain Plane owns business meaning, aggregates, invariants, and authoritative domain data.

The Integration Plane adapts platform and domain contracts to external systems.

The Operations and Data Plane provides runtime infrastructure, persistence technologies, durable workflow infrastructure, telemetry, and Docker Compose-based composition.

---

## 14. Experience Plane Vision

### 14.1 Responsibilities

The Experience Plane shall provide:

- runtime business applications;
- Product Studio;
- administration applications;
- tenant administration;
- operator consoles;
- partner portals;
- design-time previews;
- dashboards;
- responsive web experiences.

### 14.2 Frontend Architecture

React and TypeScript shall provide the frontend foundation.

Mantine UI shall provide the baseline component system.

Frontend applications shall be organized around:

- application shells;
- feature modules;
- route-level authorization;
- tenant-aware branding;
- localization;
- generated REST clients;
- metadata-driven renderers;
- domain-specific components;
- design-time editors;
- telemetry;
- error handling.

### 14.3 Metadata-Driven User Interfaces

Forms and field behavior may be rendered from metadata.

Metadata-driven rendering shall support:

- fields;
- groups;
- sections;
- tabs;
- layouts;
- labels;
- help text;
- validation messages;
- visibility;
- enablement;
- required state;
- default values;
- lookups;
- localization;
- accessibility attributes.

Metadata-driven rendering shall not prevent domain-specific components where a generic renderer would harm usability, performance, accessibility, or maintainability.

### 14.4 Channel Consistency

Channels shall consume the same runtime rule and decision services.

A field required in a web application shall not be implemented through browser-only logic if the requirement is a business rule that also applies to APIs, mobile applications, batch processing, or workflows.

---

## 15. Product Studio Vision

### 15.1 Product Studio Role

Product Studio is the platform’s design-time application.

It shall enable authorized users to create, validate, test, review, publish, and manage metadata artifacts.

Product Studio shall never become a production business-processing application.

### 15.2 Designer Catalogue

Product Studio shall eventually support:

- Product Designer;
- Form Designer;
- Field Designer;
- Rule Designer;
- Workflow Designer;
- Decision Table Designer;
- Expression Designer;
- API Designer;
- Mapping Designer;
- Notification Designer;
- Document Template Designer;
- Report Designer;
- Dashboard Designer;
- Lookup Designer;
- Schema Designer;
- Localization Designer;
- Tenant Overlay Designer;
- AI Policy and Prompt Designer where approved.

### 15.3 Designer Plugin Model

Designers shall use a shared studio shell but remain modular.

Each designer shall define:

- artifact type;
- editor;
- schema;
- validation adapter;
- preview adapter;
- dependency resolver;
- publication packaging;
- authorization requirements;
- version comparison;
- migration support.

### 15.4 Collaboration and Governance

Product Studio shall support:

- drafts;
- check-in and check-out or collaborative editing;
- comments;
- change comparison;
- review requests;
- approval;
- rejection;
- publication;
- environment promotion;
- tenant targeting;
- effective dating;
- rollback through version reactivation;
- audit history.

### 15.5 Studio Preview

Preview shall call the same runtime capabilities used by production, but in a sandbox execution context.

Preview shall not:

- update production domain state;
- publish production events;
- send real external notifications unless explicitly routed to a test sink;
- invoke uncontrolled external integrations;
- access unauthorized production data.

---

## 16. Integration Hub Vision

### 16.1 Role

Integration Hub provides a governed environment for external and cross-platform integration.

It shall combine:

- API exposure;
- API consumption;
- connectors;
- transformation;
- mapping;
- routing;
- message validation;
- event consumption;
- event publication;
- monitoring;
- retry;
- replay;
- dead-letter handling;
- partner onboarding.

### 16.2 Integration Hub Boundaries

Integration Hub shall not own:

- policy issuance;
- endorsement approval;
- claim adjudication;
- billing calculations;
- domain invariants;
- business aggregate state.

It may execute an integration mapping or route a message, but the meaning and validity of a business action remain with the responsible domain service.

### 16.3 REST Integration

REST shall be used for:

- external APIs;
- internal service APIs;
- partner APIs;
- administrative APIs;
- connector interactions when the target supports REST;
- Temporal Activities invoking platform and domain services.

### 16.4 Event Integration

Kafka shall be used for stable event-driven integration where:

- consumers should react independently;
- temporary consumer failure should not block the producer;
- replay is useful;
- event history is operationally valuable;
- throughput benefits from streaming.

RabbitMQ may be used when queue routing, work distribution, or acknowledgement semantics are a better fit than event streaming.

### 16.5 Mapping and Transformation

Mappings and transformations shall be versioned metadata artifacts.

The Integration Runtime shall execute exact published mapping versions and retain execution trace references.

---

## 17. Insurance Core Vision

### 17.1 Positioning

Insurance Core is the first domain solution built on the platform.

It is a consumer of platform capabilities and a provider of insurance-domain APIs and events.

### 17.2 Initial Capabilities

Insurance Core shall support:

- proposal;
- policy;
- endorsement;
- claims;
- billing;
- collections;
- renewal;
- cancellation.

Detailed strategic design shall determine whether these capabilities form separate bounded contexts, grouped services, or modular components.

### 17.3 Domain Authority

Insurance Core owns insurance concepts such as:

- policy;
- policy version;
- proposal;
- endorsement request;
- endorsement effect;
- coverage;
- commitment;
- premium;
- billing obligation;
- claim;
- loss;
- settlement;
- cancellation;
- renewal.

Platform services shall not define the insurance meaning of these concepts.

### 17.4 Metadata Consumption

Insurance products may be described by metadata, including:

- product versions;
- coverage options;
- forms;
- questions;
- rules;
- documents;
- workflows;
- decisions;
- lookups;
- mappings.

The Insurance Core shall validate metadata-driven outcomes against insurance domain invariants.

### 17.5 Endorsement as the First Durable Workflow

Endorsement processing is the first mandatory Temporal workflow use case.

The process may require:

- loading the correct policy version;
- evaluating effective-date rules;
- checking endorsement eligibility;
- calculating impact;
- obtaining human approval;
- applying billing adjustments;
- creating an endorsed policy version;
- generating documents;
- sending notifications;
- coordinating external integrations;
- retrying temporary failures;
- compensating failed downstream operations;
- waiting for future effective dates;
- resuming after service restart.

Temporal shall coordinate this process without becoming the authoritative store for endorsement or policy data.

---

## 18. Platform Service Vision

### 18.1 Identity Platform

The Identity Platform shall provide:

- authentication;
- authorization integration;
- users;
- roles;
- permissions;
- organizations;
- organization units;
- groups;
- teams;
- federation;
- OpenID Connect;
- OAuth 2.0;
- LDAP integration;
- multi-factor authentication;
- API keys;
- service accounts;
- workload identities;
- delegated administration.

Identity User and Business Person shall remain separate concepts.

### 18.2 Metadata Service

The Metadata Service shall own:

- artifact identity;
- artifact versions;
- artifact schemas;
- dependencies;
- lifecycle state;
- approvals;
- publication;
- immutable packages;
- activation;
- effective dating;
- tenant overlays;
- runtime resolution;
- compatibility validation;
- provenance;
- integrity hashes.

### 18.3 Business Rule Engine

The Rule Engine shall execute generic rule categories including:

- validation;
- formula;
- visibility;
- enablement;
- required state;
- defaulting;
- auto-fill;
- lookup;
- mapping;
- integration intent;
- workflow trigger;
- event rule;
- decision rule;
- eligibility;
- classification.

### 18.4 Workflow Engine

The Workflow Engine shall use Temporal as its durable execution substrate.

It shall support:

- long-running processes;
- short-running processes;
- service activities;
- human tasks;
- timers;
- signals;
- retries;
- compensation;
- escalation;
- suspension;
- resumption;
- process visibility;
- workflow versioning.

### 18.5 Decision Engine

The Decision Engine shall execute:

- decision tables;
- scoring models;
- decision trees;
- compound decisions;
- approval matrices;
- routing decisions.

### 18.6 Expression Engine

The Expression Engine shall provide a safe and deterministic expression language.

It shall not allow unrestricted code execution, network access, file access, process execution, direct database access, or reflection.

### 18.7 Notification Service

The Notification Service shall coordinate:

- email;
- SMS;
- push notification;
- in-application messages;
- webhook notification where governed;
- delivery templates;
- recipient resolution;
- localization;
- retry;
- provider routing;
- delivery status;
- opt-out and consent where applicable.

### 18.8 Search Service

The Search Service shall provide authorized indexing and query capabilities.

Search indexes shall be derived read models, not authoritative systems of record.

### 18.9 Audit Service

The Audit Service shall record security, administrative, metadata, workflow, and business accountability events.

Audit data shall be protected from unauthorized modification.

### 18.10 Configuration Service

The Configuration Service shall govern runtime configuration while distinguishing configuration from metadata, secrets, and operational state.

### 18.11 Reporting Service

The Reporting Service shall provide governed operational reporting through dedicated read models and data products.

It shall not create unrestricted cross-service database access.

### 18.12 Scheduler and Job Runtime

The Scheduler shall initiate time-based work.

Long-running durable business workflows shall use Temporal rather than relying on fragile in-memory scheduled execution.

### 18.13 Document Service

The Document Service shall manage:

- templates;
- fragments;
- variable binding;
- rendering;
- versioning;
- output formats;
- document metadata;
- retention;
- security;
- signatures or approvals where introduced.

### 18.14 File Storage Service

The File Storage Service shall manage binary content and its metadata.

The service shall abstract object-storage implementation details from consumers.

### 18.15 Event Backbone

Kafka shall provide the primary event-streaming backbone.

The platform shall govern topics, event schemas, ownership, compatibility, retention, partitioning, replay, and consumer responsibility.

### 18.16 Integration Runtime

The Integration Runtime shall execute:

- connectors;
- mappings;
- transformations;
- routes;
- retries;
- timeouts;
- circuit breakers;
- external credential references;
- dead-letter behavior;
- replay;
- monitoring.

---

## 19. Design-Time and Runtime Separation

### 19.1 Design-Time Responsibilities

Design-time services and applications shall:

- create metadata;
- validate metadata;
- compare versions;
- manage dependencies;
- simulate behavior;
- obtain review;
- obtain approval;
- publish artifacts;
- promote artifacts;
- manage activation.

### 19.2 Runtime Responsibilities

Runtime services shall:

- resolve exact versions;
- execute artifacts;
- enforce execution limits;
- cache immutable artifacts;
- produce execution traces;
- return deterministic results;
- emit runtime events;
- handle tenant context;
- enforce authorization;
- expose operational metrics.

### 19.3 Separation Diagram

```mermaid
flowchart LR
    subgraph DesignTime["Design-Time Plane"]
        Designer["Designer"]
        Studio["Product Studio"]
        Validator["Design-Time Validator"]
        Approval["Review and Approval"]
        Publisher["Artifact Publisher"]
    end

    subgraph Registry["Metadata Control Plane"]
        Metadata["Metadata Service"]
        Package["Immutable Artifact Package"]
        Activation["Activation Registry"]
    end

    subgraph Runtime["Runtime Plane"]
        Resolver["Artifact Resolver"]
        Cache["Versioned Runtime Cache"]
        Engine["Runtime Engine"]
        Trace["Execution Trace"]
    end

    Designer --> Studio
    Studio --> Validator
    Validator --> Approval
    Approval --> Publisher
    Publisher --> Metadata
    Metadata --> Package
    Metadata --> Activation
    Activation --> Resolver
    Package --> Resolver
    Resolver --> Cache
    Cache --> Engine
    Engine --> Trace
```

### 19.4 Separation Rules

Product Studio shall not contain a hidden production rule engine.

The runtime Rule Engine shall not expose design-time editing behavior.

Design-time validation may use runtime-compatible libraries and schemas, but production behavior shall remain owned by runtime services.

Published artifacts shall be immutable.

Runtime instances shall retain the exact artifact version used.

---

## 20. Metadata Lifecycle Vision

### 20.1 Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validating
    Validating --> Draft: Invalid
    Validating --> Review: Valid
    Review --> Draft: Changes requested
    Review --> Approved
    Approved --> Published
    Published --> Active
    Active --> Suspended
    Suspended --> Active
    Active --> Superseded
    Published --> Withdrawn
    Superseded --> Retired
    Withdrawn --> Retired
    Retired --> [*]
```

### 20.2 Publication

Publication shall include:

1. schema validation;
2. semantic validation;
3. reference validation;
4. dependency validation;
5. compatibility validation;
6. security validation;
7. compilation or optimization where applicable;
8. immutable package creation;
9. integrity hash generation;
10. provenance recording;
11. publication event emission;
12. environment-promotion eligibility.

### 20.3 Runtime Resolution

Runtime artifact resolution shall be deterministic.

Resolution may consider:

- tenant;
- domain;
- artifact namespace;
- artifact type;
- artifact identifier;
- exact version;
- product version;
- effective date;
- channel;
- locale;
- activation policy;
- environment.

Production execution shall not depend on an undefined “latest” version.

### 20.4 Tenant Overlays

Tenant overlays shall be explicit artifacts with:

- ownership;
- base artifact reference;
- allowed override scope;
- compatibility validation;
- version;
- effective date;
- approval;
- publication;
- audit history.

---

## 21. Multi-Domain Architecture

### 21.1 Domain Addition Model

A new domain shall be introduced by adding:

- domain bounded contexts;
- domain services;
- domain data stores;
- domain metadata schemas where required;
- domain metadata packages;
- domain events;
- domain APIs;
- domain user experiences;
- domain integrations;
- domain reports;
- domain operational ownership.

### 21.2 Domain Context Map

```mermaid
flowchart TB
    Platform["Domain-Neutral Platform Services"]

    subgraph InsuranceDomain["Insurance Domain"]
        Proposal["Proposal Context"]
        Policy["Policy Context"]
        Endorsement["Endorsement Context"]
        Claims["Claims Context"]
        Billing["Billing Context"]
    end

    subgraph BankingDomain["Future Banking Domain"]
        Account["Account Context"]
        Payment["Payment Context"]
        Lending["Lending Context"]
    end

    subgraph HealthcareDomain["Future Healthcare Domain"]
        Patient["Patient Administration Context"]
        Encounter["Encounter Context"]
        Clinical["Clinical Workflow Context"]
    end

    InsuranceDomain --> Platform
    BankingDomain --> Platform
    HealthcareDomain --> Platform

    Proposal --> Policy
    Endorsement --> Policy
    Endorsement --> Billing
    Claims --> Policy
    Payment --> Account
    Lending --> Account
    Encounter --> Patient
    Clinical --> Encounter
```

### 21.3 Domain Isolation

Domains shall not share authoritative databases.

Cross-domain interaction shall use:

- REST APIs;
- integration events;
- governed data products;
- anti-corruption layers.

### 21.4 Domain Extension of Metadata

A domain may register new metadata artifact types.

A domain-specific artifact type shall include:

- schema;
- owner;
- designer integration;
- validation;
- publication behavior;
- runtime provider;
- compatibility rules;
- tenant rules;
- security rules.

---

## 22. Multi-Tenancy Vision

### 22.1 Tenant Model

A tenant represents an independently governed platform-customer boundary.

A tenant may contain organizations, organization units, teams, users, products, configurations, and data.

Tenant and organization are not interchangeable.

### 22.2 Isolation Options

The platform shall support a spectrum of isolation models:

- shared service and shared database with tenant discriminator;
- shared service with tenant-specific schema;
- shared service with tenant-specific database;
- isolated service deployment;
- hybrid isolation.

The selected model may differ by service and tenant tier.

### 22.3 Tenant Context Propagation

Tenant context shall be propagated through:

- access tokens;
- trusted gateway context;
- REST headers where generated by trusted infrastructure;
- events;
- Temporal workflow inputs and search attributes;
- scheduled jobs;
- audit records;
- logs;
- traces;
- cache keys.

Untrusted clients shall not be allowed to arbitrarily select another tenant.

### 22.4 Tenant Configuration

Tenant variation shall use:

- feature entitlements;
- configuration;
- metadata overlays;
- branding;
- localization;
- quotas;
- policies;
- approved extension packages.

### 22.5 Tenant Provisioning

Tenant Management shall coordinate:

- tenant identity;
- initial administrator;
- service provisioning;
- data-isolation selection;
- default metadata;
- default configuration;
- feature entitlement;
- quotas;
- encryption options;
- audit initialization;
- lifecycle status.

---

## 23. Identity and Business Person Separation

### 23.1 Identity User

An Identity User is a principal that may authenticate and receive authorization.

Examples include:

- employee;
- tenant administrator;
- partner user;
- service account;
- workload identity.

### 23.2 Business Person

A Business Person is a domain representation of a human or organization-related party.

Examples include:

- policyholder;
- claimant;
- beneficiary;
- patient;
- citizen;
- customer;
- supplier contact.

### 23.3 Relationship

```mermaid
classDiagram
    class IdentityUser {
        +UUID identityId
        +String username
        +IdentityStatus status
        +authenticate()
    }

    class BusinessPerson {
        +UUID personId
        +String domainReference
        +PersonStatus status
    }

    class IdentityPersonLink {
        +UUID linkId
        +UUID identityId
        +UUID personId
        +String relationshipType
        +Instant effectiveFrom
        +Instant effectiveTo
    }

    class Role {
        +String roleCode
        +String tenantScope
    }

    class Permission {
        +String permissionCode
        +String resourceType
        +String action
    }

    IdentityUser "1" --> "0..*" IdentityPersonLink
    BusinessPerson "1" --> "0..*" IdentityPersonLink
    IdentityUser "0..*" --> "0..*" Role
    Role "0..*" --> "0..*" Permission
```

The link between identity and person shall be explicit, authorized, and auditable.

---

## 24. Communication Vision

### 24.1 Synchronous Communication

REST is the standard synchronous protocol for:

- public APIs;
- partner APIs;
- channel APIs;
- administrative APIs;
- internal service APIs;
- runtime engine APIs;
- Temporal Activities.

Every REST API shall use OpenAPI.

### 24.2 Asynchronous Communication

Kafka is the primary event backbone.

Events shall be used for:

- independent reactions;
- integration;
- read-model updates;
- cache invalidation;
- metadata publication notification;
- audit ingestion;
- reporting feeds;
- long-running process signals where appropriate.

### 24.3 Command and Event Distinction

A command requests an action.

An event states that something has happened.

The platform shall not name commands as events to hide coupling.

### 24.4 Interaction Selection

| Requirement | Preferred Interaction |
|---|---|
| Immediate result required | REST |
| Domain validation required before response | REST to domain owner |
| Independent consumers | Kafka event |
| Consumer outage must not block producer | Kafka event |
| Durable long-running coordination | Temporal workflow |
| Human approval or timer | Temporal workflow |
| Work queue with specialized routing | RabbitMQ where justified |
| Large binary transfer | File service with signed or authorized access |
| Analytical replication | Event or governed data pipeline |

---

## 25. Conceptual API Vision

### 25.1 API Classes

| API Class | Intended Consumers | Example |
|---|---|---|
| Public | External developers | Product enquiry API |
| Partner | Contracted partners | Policy submission API |
| Channel | Platform web and mobile applications | Proposal application API |
| Internal | Platform and domain services | Rule evaluation API |
| Runtime | Runtime engines and orchestrators | Metadata resolution API |
| Design-Time | Product Studio | Draft validation API |
| Administrative | Authorized administrators | Tenant provisioning API |
| Management | Operators and support tools | Workflow support API |

### 25.2 Example Platform APIs

| API | Purpose |
|---|---|
| `POST /api/v1/metadata/artifacts` | Create a draft artifact |
| `POST /api/v1/metadata/artifacts/{artifactId}/versions/{version}/validate` | Validate a version |
| `POST /api/v1/metadata/artifacts/{artifactId}/versions/{version}/publish` | Publish an approved version |
| `GET /api/v1/runtime/artifacts/{namespace}/{type}/{artifactId}/versions/{version}` | Resolve an exact artifact |
| `POST /api/v1/rules/evaluations` | Evaluate a rule set |
| `POST /api/v1/decisions/evaluations` | Evaluate a decision |
| `POST /api/v1/expressions/evaluations` | Evaluate an expression |
| `POST /api/v1/workflows` | Start a governed workflow |
| `POST /api/v1/workflows/{workflowId}/signals` | Signal a workflow |
| `POST /api/v1/documents/render-jobs` | Request document rendering |
| `POST /api/v1/notifications` | Request notification delivery |
| `POST /api/v1/tenants` | Provision a tenant |

### 25.3 Internal API Discipline

Internal APIs shall receive the same contract discipline as external APIs.

They shall include:

- ownership;
- OpenAPI;
- versioning;
- authorization;
- tenant rules;
- error models;
- idempotency;
- timeout expectations;
- compatibility tests;
- deprecation policy.

---

## 26. Conceptual Event Vision

### 26.1 Event Envelope

```mermaid
classDiagram
    class EventEnvelope {
        +UUID eventId
        +String eventType
        +String eventVersion
        +Instant occurredAt
        +Instant publishedAt
        +String producer
        +String boundedContext
        +String tenantId
        +String correlationId
        +String causationId
        +String traceContext
        +String partitionKey
        +String subjectId
        +String schemaReference
        +String dataClassification
        +Object payload
    }
```

### 26.2 Initial Platform Events

| Event | Owner | Meaning |
|---|---|---|
| `MetadataArtifactPublished.v1` | Metadata Service | An immutable artifact version was published |
| `MetadataArtifactActivated.v1` | Metadata Service | A published artifact became active |
| `TenantProvisioned.v1` | Tenant Management | Tenant provisioning completed |
| `WorkflowStarted.v1` | Workflow Engine | A governed workflow started |
| `WorkflowCompleted.v1` | Workflow Engine | A governed workflow completed |
| `DocumentRendered.v1` | Document Service | A document was rendered |
| `NotificationDelivered.v1` | Notification Service | A notification provider confirmed delivery |
| `AuditRecordAccepted.v1` | Audit Service | An audit record was accepted |

### 26.3 Initial Insurance Events

| Event | Owner | Meaning |
|---|---|---|
| `ProposalSubmitted.v1` | Proposal Context | A proposal was submitted |
| `PolicyIssued.v1` | Policy Context | A policy became issued |
| `EndorsementRequested.v1` | Endorsement Context | An endorsement request was accepted |
| `EndorsementCompleted.v1` | Endorsement Context | An endorsement completed |
| `ClaimRegistered.v1` | Claims Context | A claim was registered |
| `BillingAdjustmentApplied.v1` | Billing Context | A billing adjustment was applied |
| `PolicyRenewed.v1` | Policy Context | A policy renewal completed |
| `PolicyCancelled.v1` | Policy Context | A policy was cancelled |

---

## 27. Endorsement Workflow Vision

### 27.1 Purpose

The endorsement workflow demonstrates how the platform coordinates a long-running business process while maintaining domain ownership.

### 27.2 Ownership

The Endorsement Service owns:

- endorsement request;
- endorsement lifecycle;
- endorsement reason;
- endorsement-effective date;
- endorsement-specific validation;
- endorsement impact record;
- completion or rejection.

The Policy Service owns:

- policy aggregate;
- policy versions;
- policy effective state;
- policy activation invariants.

The Billing Service owns:

- receivable adjustments;
- refunds;
- financial allocation;
- billing-state invariants.

The Document Service owns document rendering and document metadata.

The Notification Service owns delivery attempts and provider status.

Temporal owns durable workflow execution state, not business state.

### 27.3 Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Channel as Insurance Channel
    participant Gateway as API Gateway
    participant Endorsement as Endorsement Service
    participant Temporal as Temporal Workflow Engine
    participant Policy as Policy Service
    participant Rule as Business Rule Engine
    participant Decision as Decision Engine
    participant Billing as Billing Service
    participant Document as Document Service
    participant Notification as Notification Service
    participant Kafka as Kafka Event Backbone

    User->>Channel: Submit endorsement request
    Channel->>Gateway: POST endorsement request
    Gateway->>Endorsement: Authorized REST command
    Endorsement->>Endorsement: Validate request and create endorsement
    Endorsement->>Temporal: Start EndorsementLifecycleWorkflow
    Endorsement-->>Gateway: Return accepted endorsement
    Gateway-->>Channel: Endorsement accepted

    Temporal->>Policy: Load policy version and effective context
    Policy-->>Temporal: Policy snapshot reference
    Temporal->>Rule: Evaluate endorsement eligibility rules
    Rule-->>Temporal: Rule outcome and trace
    Temporal->>Decision: Determine approval path
    Decision-->>Temporal: Approval requirement and reason codes

    alt Human approval required
        Temporal->>Temporal: Wait for approval signal
    end

    Temporal->>Endorsement: Calculate and persist endorsement impact
    Endorsement-->>Temporal: Persisted impact reference
    Temporal->>Billing: Apply idempotent financial adjustment
    Billing-->>Temporal: Billing adjustment reference
    Temporal->>Policy: Activate endorsed policy version
    Policy-->>Temporal: Activated policy version
    Temporal->>Document: Render endorsement documents
    Document-->>Temporal: Document references
    Temporal->>Notification: Send completion notification
    Notification-->>Temporal: Delivery request reference
    Temporal->>Endorsement: Mark endorsement completed
    Endorsement->>Kafka: Publish EndorsementCompleted
```

### 27.4 Workflow Guarantees

The workflow shall provide:

- durable progress;
- retries for temporary failures;
- idempotent activity calls;
- timeout handling;
- human approval signals;
- cancellation;
- compensation where business-safe;
- observability;
- version compatibility;
- recovery after process restart;
- traceability to domain state.

### 27.5 Workflow Constraints

Temporal workflow code shall remain deterministic.

External REST calls, database operations, file operations, and non-deterministic computation shall occur in Activities.

Activities shall be idempotent or protected through idempotency keys.

Workflow retries shall not create duplicate domain effects.

---

## 28. Conceptual Data Model

### 28.1 Platform Concepts

```mermaid
erDiagram
    TENANT ||--o{ TENANT_CONFIGURATION : owns
    TENANT ||--o{ TENANT_FEATURE : entitled
    TENANT ||--o{ ARTIFACT_ACTIVATION : activates

    METADATA_ARTIFACT ||--o{ METADATA_VERSION : contains
    METADATA_VERSION ||--o{ ARTIFACT_DEPENDENCY : declares
    METADATA_VERSION ||--o{ ARTIFACT_APPROVAL : receives
    METADATA_VERSION ||--o{ ARTIFACT_PUBLICATION : publishes
    METADATA_VERSION ||--o{ ARTIFACT_ACTIVATION : activates

    IDENTITY_USER ||--o{ ROLE_ASSIGNMENT : receives
    ROLE ||--o{ ROLE_ASSIGNMENT : assigned
    ROLE ||--o{ ROLE_PERMISSION : grants
    PERMISSION ||--o{ ROLE_PERMISSION : included

    TENANT {
        uuid tenant_id PK
        string tenant_key
        string name
        string status
        string isolation_model
    }

    METADATA_ARTIFACT {
        uuid artifact_id PK
        string namespace
        string artifact_type
        string name
        string owner_context
    }

    METADATA_VERSION {
        uuid version_id PK
        uuid artifact_id FK
        string semantic_version
        string status
        string schema_version
        string content_hash
        timestamp effective_from
        timestamp effective_to
    }

    ARTIFACT_DEPENDENCY {
        uuid source_version_id FK
        uuid target_version_id FK
        string dependency_type
    }

    ARTIFACT_ACTIVATION {
        uuid activation_id PK
        uuid version_id FK
        uuid tenant_id FK
        string environment
        timestamp active_from
        timestamp active_to
    }

    IDENTITY_USER {
        uuid identity_id PK
        string identity_provider
        string external_subject
        string status
    }

    ROLE {
        uuid role_id PK
        string role_code
        string scope_type
    }

    PERMISSION {
        uuid permission_id PK
        string permission_code
        string resource_type
        string action
    }
```

### 28.2 Data Ownership

The conceptual model does not authorize a shared database.

Each bounded context shall own its data.

Relationships across services are logical references expressed through identifiers, APIs, events, and read models.

### 28.3 Storage Vision

PostgreSQL shall be the default transactional database.

MongoDB may be used for metadata payloads or document-shaped content when justified by access patterns and schema evolution.

Redis may be used for:

- caches;
- short-lived state;
- rate state;
- distributed coordination with clear safety constraints.

Object storage shall hold:

- files;
- generated documents;
- metadata packages;
- templates;
- large binary content.

Kafka shall hold retained event streams according to topic policy.

Temporal shall hold workflow execution history according to Temporal operational policy.

---

## 29. Security Vision

### 29.1 Security Objectives

The platform shall protect:

- identities;
- tenants;
- metadata;
- business data;
- documents;
- files;
- APIs;
- events;
- workflow operations;
- administrative operations;
- secrets;
- audit records;
- artificial intelligence interactions.

### 29.2 Authentication

Authentication shall support:

- OpenID Connect;
- OAuth 2.0;
- federation;
- multi-factor authentication;
- LDAP integration;
- API keys for approved machine scenarios;
- service accounts;
- workload identities.

### 29.3 Authorization

The platform shall support:

- role-based access control;
- attribute-based access control;
- resource-based authorization;
- tenant scope;
- organization scope;
- delegated administration;
- service authorization.

Authorization shall be enforced by the service that owns the resource.

### 29.4 Trust Boundaries

```mermaid
flowchart LR
    Internet["Untrusted Network"]
    Gateway["API Gateway Trust Boundary"]
    Service["Resource-Owning Service"]
    Data["Service-Owned Data Store"]
    Event["Kafka"]
    Temporal["Temporal"]
    External["External Provider"]

    Internet -->|Authenticated REST| Gateway
    Gateway -->|Authenticated REST + trusted context| Service
    Service -->|Service-owned credentials| Data
    Service -->|Authenticated producer| Event
    Service -->|Workflow client identity| Temporal
    Service -->|Connector-mediated call| External
```

### 29.5 Data Protection

The platform shall define:

- encryption in transit;
- encryption at rest where required;
- key management;
- certificate management;
- data classification;
- field masking;
- tokenization where required;
- retention;
- deletion;
- legal hold;
- data export;
- data residency;
- backup protection.

### 29.6 Secrets

Secrets shall not be stored in:

- source code;
- Git repositories;
- metadata payloads;
- frontend code;
- container images;
- unencrypted Compose files;
- application logs.

### 29.7 Audit

Sensitive operations shall produce audit records, including:

- authentication;
- authorization denial;
- role changes;
- metadata approval;
- metadata publication;
- tenant provisioning;
- configuration changes;
- workflow override;
- endorsement approval;
- domain state override;
- document access;
- personal-data export;
- secret access.

---

## 30. Deployment Vision

### 30.1 Current Baseline

The platform shall be packaged as Docker images and composed with Docker Compose.

Docker Compose shall be used for:

- local development;
- automated integration testing;
- shared development environments;
- demonstration environments;
- controlled test environments;
- initial controlled deployments where operational requirements can be met.

### 30.2 Compose Structure

A target repository structure is:

```text
deployment/
├── compose/
│   ├── compose.base.yml
│   ├── compose.infrastructure.yml
│   ├── compose.platform.yml
│   ├── compose.insurance.yml
│   ├── compose.observability.yml
│   ├── compose.local.yml
│   ├── compose.test.yml
│   ├── compose.staging.yml
│   └── compose.production.yml
├── env/
├── scripts/
├── health/
├── backup/
└── runbooks/
```

### 30.3 Deployment Diagram

```mermaid
flowchart TB
    subgraph HostA["Docker Host A"]
        Gateway["API Gateway Container"]
        Studio["Product Studio Backend"]
        Metadata["Metadata Service"]
        Rule["Rule Engine"]
        Insurance["Insurance Services"]
        Worker["Temporal Workers"]
    end

    subgraph HostB["Docker Host B or Managed Infrastructure"]
        Postgres["PostgreSQL"]
        Mongo["MongoDB"]
        Redis["Redis"]
        Kafka["Kafka"]
        Temporal["Temporal Server"]
        Storage["Object Storage"]
    end

    subgraph Operations["Operations Services"]
        Logs["Log Platform"]
        Metrics["Metrics Platform"]
        Traces["Trace Platform"]
        Alerts["Alerting"]
    end

    Gateway --> Studio
    Gateway --> Metadata
    Gateway --> Insurance
    Insurance --> Rule
    Insurance --> Temporal
    Worker --> Temporal
    Worker --> Insurance
    Metadata --> Postgres
    Metadata --> Mongo
    Rule --> Redis
    Insurance --> Postgres
    Insurance --> Kafka
    Metadata --> Kafka
    Studio --> Storage

    Gateway --> Logs
    Metadata --> Metrics
    Rule --> Traces
    Insurance --> Alerts
```

### 30.4 Explicit Operational Responsibilities

Docker Compose does not automatically provide every capability associated with a distributed cluster.

The architecture shall explicitly define:

- host provisioning;
- container restart;
- service discovery;
- network segmentation;
- secret injection;
- certificate distribution;
- resource limits;
- storage placement;
- database failover;
- broker failover;
- workflow-server recovery;
- host recovery;
- backup;
- restore;
- rolling replacement;
- health checks;
- capacity limits;
- manual or automated scaling;
- disaster recovery.

### 30.5 Future Orchestration

A future move to Kubernetes or another cluster orchestrator may be considered when measurable requirements justify the transition.

Triggers may include:

- increased service count;
- increased host count;
- frequent independent deployments;
- multi-node scheduling requirements;
- automated self-healing requirements;
- stronger placement controls;
- standardized autoscaling requirements;
- multi-region requirements;
- operational burden that exceeds Compose capabilities.

The transition shall require:

- an Architecture Decision Record;
- cost and benefit analysis;
- migration plan;
- operating-model changes;
- security review;
- reliability review;
- application portability validation.

---

## 31. Scalability Vision

### 31.1 Scaling Dimensions

The platform shall plan for growth in:

- tenants;
- users;
- products;
- metadata artifacts;
- artifact versions;
- rule evaluations;
- decision evaluations;
- workflow instances;
- events;
- documents;
- files;
- search indexes;
- integrations;
- reports;
- domain aggregates.

### 31.2 Stateless Services

REST services should remain stateless where practical.

State shall be stored in authoritative databases, Kafka, object storage, Redis for approved ephemeral purposes, or Temporal for workflow execution history.

### 31.3 Metadata Runtime Scaling

Published metadata is immutable and therefore suitable for aggressive version-aware caching.

Runtime caches shall use keys that include:

- tenant;
- artifact identifier;
- version;
- locale;
- channel where relevant;
- overlay version.

### 31.4 Event Scaling

Kafka topic design shall define:

- partition keys;
- expected throughput;
- ordering scope;
- retention;
- replay;
- consumer groups;
- hot-partition risk.

### 31.5 Workflow Scaling

Temporal worker capacity shall be separated by task queue and workload type.

The architecture may define task queues for:

- endorsement orchestration;
- document activities;
- notification activities;
- integration activities;
- generic metadata workflows;
- administrative workflows.

### 31.6 Data Scaling

Services shall select partitioning, indexing, archival, and retention strategies based on owned workload.

A shared database cluster may be used operationally, but logical ownership, credentials, migrations, and access shall remain isolated.

---

## 32. Reliability Vision

### 32.1 Failure Assumption

The platform shall assume that:

- services may restart;
- external systems may be unavailable;
- events may be delivered more than once;
- networks may time out;
- databases may fail over;
- messages may be delayed;
- workflows may run for long periods;
- metadata may be superseded while instances are active;
- human approvals may take days;
- document or notification providers may fail;
- Docker hosts may become unavailable.

### 32.2 Reliability Mechanisms

The platform shall use:

- deadlines;
- timeouts;
- bounded retries;
- exponential backoff;
- jitter;
- circuit breakers;
- bulkheads;
- idempotency;
- transactional outbox;
- consumer deduplication;
- dead-letter handling;
- replay;
- durable workflows;
- health checks;
- backup;
- restore testing;
- graceful degradation.

### 32.3 At-Least-Once Delivery

Kafka consumers shall assume at-least-once delivery.

Business effects shall be protected through:

- idempotency keys;
- unique constraints;
- state-transition checks;
- inbox records where justified;
- transactional boundaries.

### 32.4 Workflow Recovery

Temporal shall allow endorsement workflows to resume after:

- worker restart;
- service restart;
- temporary dependency failure;
- deployment;
- waiting period;
- human approval delay.

### 32.5 Service Objectives

Each runtime service shall eventually define:

- availability objective;
- latency objective;
- throughput objective;
- error-rate objective;
- recovery-time objective;
- recovery-point objective.

---

## 33. Observability Vision

### 33.1 Telemetry Model

All services shall emit:

- structured logs;
- metrics;
- distributed traces;
- health status;
- dependency status;
- security signals;
- business or platform runtime measures.

### 33.2 Correlation Model

Telemetry should include:

- trace ID;
- correlation ID;
- causation ID;
- request ID;
- tenant ID;
- identity reference;
- service identity;
- workflow ID;
- workflow run ID;
- metadata artifact ID;
- metadata artifact version;
- aggregate reference where permitted.

### 33.3 Metadata Execution Trace

Rule, decision, expression, mapping, document, notification, and workflow execution shall identify:

- artifact version;
- tenant;
- caller;
- inputs or protected references;
- outputs or protected references;
- duration;
- outcome;
- warnings;
- errors;
- trace reference.

### 33.4 Operational Views

The platform shall provide dashboards for:

- service health;
- API latency;
- API errors;
- Kafka lag;
- event failure;
- Temporal task queues;
- workflow failures;
- metadata publication;
- rule performance;
- integration failure;
- document rendering;
- notification delivery;
- tenant usage;
- security events;
- endorsement process state.

---

## 34. Quality Attributes

### 34.1 Priority Attributes

The platform’s primary quality attributes are:

1. modifiability;
2. maintainability;
3. security;
4. tenant isolation;
5. reliability;
6. auditability;
7. interoperability;
8. scalability;
9. observability;
10. testability;
11. performance;
12. portability;
13. explainability;
14. usability.

### 34.2 Quality Attribute Scenarios

| ID | Attribute | Source | Stimulus | Environment | Response | Measure |
|---|---|---|---|---|---|---|
| QA-MOD-001 | Modifiability | Product designer | Changes a validation rule | Normal design-time | New artifact version is validated and published without application rebuild | Change follows governed lifecycle |
| QA-DOM-001 | Domain independence | Architecture team | Adds a banking domain | Planned expansion | Banking services consume existing platform contracts | No platform-kernel modification |
| QA-SEC-001 | Tenant isolation | Malicious user | Attempts cross-tenant resource access | Production | Request is rejected and audited | Zero unauthorized disclosure |
| QA-REL-001 | Reliability | External billing service | Becomes unavailable during endorsement | Production | Temporal retries safely and workflow remains durable | No duplicate billing effect |
| QA-AUD-001 | Auditability | Auditor | Requests explanation of endorsement outcome | Production history | Exact rules, decisions, approvals, policy version, and workflow are traceable | Complete evidence available |
| QA-PERF-001 | Performance | Channel user | Evaluates interactive rules | Normal peak | Cached immutable rule version is evaluated | Target percentile defined by Rule Engine SLO |
| QA-SCALE-001 | Scalability | Tenant growth | Rule volume increases | Production | Additional Rule Engine instances are started through Compose operations | Capacity target met |
| QA-PORT-001 | Portability | Operations | Moves deployment to new host environment | Migration | Docker images and externalized configuration are reused | No domain-code change |
| QA-OBS-001 | Observability | Support engineer | Investigates failed workflow | Incident | Correlated traces, workflow history, activity errors, and domain state are available | Root cause identifiable |
| QA-COMP-001 | Compatibility | Platform team | Publishes new event schema | Normal release | Compatibility checks protect consumers | No unplanned consumer break |
| QA-TEST-001 | Testability | Domain engineer | Changes endorsement workflow | Development | Workflow tests use Temporal test facilities and mocked REST activities | Deterministic repeatable tests |
| QA-LOW-001 | Governance | Studio user | Publishes low-code workflow | Review environment | Validation, approval, compatibility, and audit controls execute | No direct production bypass |

---

## 35. Development Experience Vision

### 35.1 Local Platform

A developer shall be able to start an appropriate platform subset through Docker Compose.

Profiles shall allow developers to run:

- infrastructure only;
- platform services;
- Product Studio;
- Insurance Core;
- observability;
- Temporal and workers;
- integration dependencies.

### 35.2 Service Template

A standard Spring Boot service template shall include:

- clean and hexagonal package structure;
- REST controller conventions;
- OpenAPI;
- security integration;
- tenant context;
- error model;
- structured logging;
- tracing;
- health checks;
- database migration;
- Kafka integration where required;
- transactional outbox where required;
- test infrastructure;
- Dockerfile;
- Compose fragment;
- architecture tests.

### 35.3 Frontend Template

A React application template shall include:

- TypeScript;
- Mantine UI;
- route structure;
- authentication;
- authorization-aware navigation;
- generated REST client;
- error boundary;
- tenant context;
- localization;
- telemetry;
- testing.

### 35.4 Contract-First Delivery

REST and event contracts shall be reviewed before implementation.

Generated clients may reduce manual contract drift.

### 35.5 Architecture Fitness Functions

Automated checks should detect:

- forbidden dependency direction;
- direct cross-service database access;
- missing tenant enforcement;
- missing OpenAPI;
- incompatible API changes;
- incompatible event changes;
- unversioned metadata;
- forbidden domain dependencies;
- missing observability hooks.

---

## 36. Testing Vision

### 36.1 Test Strategy

The platform shall use:

- unit tests;
- domain tests;
- application tests;
- REST contract tests;
- component tests;
- integration tests;
- event contract tests;
- metadata tests;
- rule tests;
- decision tests;
- workflow tests;
- security tests;
- tenant-isolation tests;
- performance tests;
- resilience tests;
- backup and restore tests;
- end-to-end tests.

### 36.2 Metadata Tests

Executable metadata shall include test cases.

A rule set may define:

- input facts;
- expected output;
- expected validation messages;
- expected reason codes;
- expected trace elements.

### 36.3 Temporal Tests

Endorsement workflow testing shall include:

- successful completion;
- approval required;
- approval rejected;
- billing timeout;
- billing retry;
- duplicate activity execution;
- policy activation failure;
- compensation;
- workflow cancellation;
- workflow-version change;
- long timer;
- worker restart.

### 36.4 Tenant Isolation Tests

Automated tests shall verify:

- tenant-filter enforcement;
- authorization;
- cache-key separation;
- event tenant propagation;
- workflow tenant propagation;
- document and file isolation;
- search-index isolation;
- reporting isolation.

---

## 37. Low-Code Vision

### 37.1 Positioning

Low-code is a governed authoring capability over platform services.

Low-code users shall create artifacts through Product Studio.

Low-code artifacts shall not bypass:

- review;
- approval;
- versioning;
- testing;
- security;
- compatibility;
- environment promotion;
- observability;
- audit.

### 37.2 Suitable Low-Code Capabilities

Suitable capabilities include:

- forms;
- fields;
- validation;
- simple formulas;
- workflow composition;
- decisions;
- notification templates;
- document templates;
- mappings;
- dashboards;
- reports;
- lookups;
- tenant overlays.

### 37.3 Code Extensions

When metadata is insufficient, code extensions may be introduced through controlled extension points.

Extensions shall be:

- versioned;
- reviewed;
- tested;
- packaged;
- authorized;
- observable;
- compatible with stable interfaces.

---

## 38. Artificial Intelligence Vision

### 38.1 Role

Artificial intelligence shall augment platform and domain capabilities without bypassing governance.

Potential use cases include:

- design assistance in Product Studio;
- metadata generation;
- mapping suggestions;
- rule explanation;
- document classification;
- intelligent search;
- claims assistance;
- anomaly detection;
- workflow recommendations;
- developer assistance;
- operational diagnosis.

### 38.2 AI Gateway

AI model access should be mediated through a governed AI Gateway that supports:

- provider abstraction;
- model selection;
- prompt templates;
- output schemas;
- redaction;
- classification checks;
- rate limits;
- cost limits;
- evaluation;
- logging;
- approval;
- fallback;
- model-version tracking.

### 38.3 Authority

AI output shall not become authoritative domain state until the owning domain service validates the requested transition.

### 38.4 Agent Controls

AI agents shall use approved REST tools and event interactions.

Agents shall not receive:

- unrestricted database credentials;
- unrestricted network access;
- unrestricted file-system access;
- permission to bypass authorization;
- authority to publish metadata without required approval.

---

## 39. Operating Model

### 39.1 Platform Team

The platform team shall own:

- platform roadmap;
- generic services;
- shared contracts;
- platform SDKs;
- service templates;
- metadata lifecycle;
- runtime engines;
- deployment baseline;
- observability baseline;
- platform documentation.

### 39.2 Domain Teams

Domain teams shall own:

- bounded contexts;
- domain models;
- domain services;
- domain metadata;
- domain APIs;
- domain events;
- domain data;
- domain operational outcomes.

### 39.3 Studio Team

The Studio team shall own:

- designer framework;
- authoring experience;
- validation experience;
- preview experience;
- collaboration;
- version comparison;
- publication workflows.

### 39.4 Integration Team

The Integration team shall own:

- Integration Hub;
- connector framework;
- mapping runtime;
- partner onboarding;
- integration monitoring;
- API registry;
- event contract registry.

### 39.5 Architecture Governance

Architecture governance shall review:

- service boundaries;
- platform/domain ownership;
- data ownership;
- metadata types;
- APIs;
- events;
- security;
- tenancy;
- deployment;
- major technology decisions;
- breaking changes.

---

## 40. Delivery Roadmap

### 40.1 Phase 1: Foundation and Architecture Baseline

Deliver:

- architecture repository;
- platform vision;
- principles;
- capability map;
- domain-platform boundaries;
- design-time/runtime model;
- metadata principles;
- tenancy principles;
- security principles;
- integration principles;
- data principles;
- deployment principles;
- initial ADRs.

### 40.2 Phase 2: Platform Skeleton

Deliver:

- service template;
- React application shell;
- API Gateway baseline;
- Identity integration;
- tenant context;
- configuration baseline;
- observability baseline;
- Docker Compose environment;
- PostgreSQL, MongoDB, Redis, Kafka, Temporal baseline.

### 40.3 Phase 3: Metadata Core

Deliver:

- Metadata Service;
- artifact schemas;
- versioning;
- lifecycle;
- dependency graph;
- publication;
- activation;
- runtime resolution;
- Product Studio shell;
- first designer framework.

### 40.4 Phase 4: Product Design Studio

Deliver:

- Product Designer;
- Form Designer;
- Field Designer;
- validation;
- preview;
- approval;
- publication;
- environment promotion.

### 40.5 Phase 5: Integration Hub in Parallel

Deliver:

- REST integration;
- connector SDK;
- API registry;
- mapping metadata;
- transformation runtime;
- Kafka integration;
- monitoring;
- retry;
- replay.

### 40.6 Phase 6: Runtime Engines

Deliver:

- Expression Engine;
- Rule Engine;
- Decision Engine;
- Temporal-backed Workflow Engine;
- Notification Service;
- Document Service;
- File Service;
- Scheduler.

### 40.7 Phase 7: Insurance Core Foundation

Deliver:

- proposal;
- policy;
- product consumption;
- policy versioning;
- domain events;
- platform service integration.

### 40.8 Phase 8: Endorsement Workflow

Deliver:

- Endorsement Service;
- endorsement domain model;
- Temporal workflow;
- rule and decision integration;
- billing integration;
- policy-version activation;
- documents;
- notifications;
- audit;
- operations dashboard.

### 40.9 Phase 9: Extended Insurance Capabilities

Deliver:

- claims;
- billing;
- collections;
- renewal;
- cancellation;
- expanded reporting;
- external integrations.

### 40.10 Phase 10: Domain Onboarding Validation

Deliver a second-domain proof of architecture.

The second domain shall validate that the platform kernel does not require modification.

---

## 41. Success Criteria

### 41.1 Architecture Success

The architecture is successful when:

- platform and domain ownership are unambiguous;
- each service owns its data;
- published metadata is immutable;
- runtime execution is version traceable;
- internal and external APIs use consistent REST governance;
- events have owners and schemas;
- tenant context is enforced;
- endorsement workflows are durable;
- Docker Compose environments are reproducible;
- new domains can consume platform services without changing the kernel.

### 41.2 Delivery Success

Delivery is successful when:

- a developer can start the required environment through documented Compose commands;
- a designer can author and publish a metadata artifact;
- a runtime service can resolve and execute an exact artifact version;
- an insurance channel can submit a transaction through REST;
- a domain service can publish an event reliably;
- an endorsement workflow can survive worker restart;
- operations can trace a request across services;
- security can audit administrative and business actions.

### 41.3 Business Success

Business success shall be measured through:

- product-change lead time;
- percentage of change delivered through metadata;
- reuse of platform services across domains;
- reduction in duplicated capabilities;
- defect rate caused by inconsistent rules;
- workflow recovery rate;
- tenant onboarding time;
- domain onboarding time;
- release frequency;
- platform availability;
- operational incident rate;
- audit response time.

---

## 42. Advantages

### 42.1 Reuse

Generic capabilities are built once and consumed by multiple domains.

### 42.2 Evolvability

Metadata and domain services evolve independently under compatibility rules.

### 42.3 Domain Clarity

Domain services retain business meaning and invariants.

### 42.4 Consistency

REST, OpenAPI, Kafka, security, tenancy, audit, and observability use consistent standards.

### 42.5 Durable Business Processes

Temporal provides recovery, timers, retries, and long-running coordination.

### 42.6 Controlled Low-Code

Business configuration can evolve without bypassing governance.

### 42.7 Operational Reproducibility

Docker images and Docker Compose provide a reproducible current deployment baseline.

### 42.8 Future Domain Expansion

New domains reuse the platform rather than rebuilding generic capabilities.

### 42.9 Technology Isolation

Clean and hexagonal architecture reduce coupling to infrastructure technologies.

### 42.10 Auditability

Exact artifact versions, workflow instances, decisions, events, and domain transitions can be traced.

---

## 43. Limitations

### 43.1 Platform Complexity

A reusable platform introduces more governance, contracts, and lifecycle management than a single-purpose application.

### 43.2 Metadata Complexity

Metadata requires schemas, validators, migration, dependency analysis, publication, caching, and runtime observability.

### 43.3 Service Operations

Independent services create operational responsibilities for deployment, monitoring, network reliability, and compatibility.

### 43.4 Docker Compose Constraints

Docker Compose does not inherently provide all capabilities of a mature cluster orchestrator.

High availability, multi-host scheduling, automated failover, and sophisticated rollout behavior require explicit solutions.

### 43.5 Temporal Learning and Operations

Temporal introduces:

- workflow determinism constraints;
- activity design;
- worker versioning;
- operational infrastructure;
- history retention;
- workflow migration concerns.

### 43.6 Eventual Consistency

Event-driven read models and integrations may be temporarily inconsistent.

### 43.7 Governance Cost

Review, approval, compatibility, and audit controls add process overhead.

### 43.8 Risk of Over-Generalization

Platform teams may attempt to generalize domain-specific behavior prematurely.

The architecture shall use proven cross-domain needs rather than hypothetical reuse as the primary basis for platform extraction.

---

## 44. Principal Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| RISK-VISION-001 | Platform becomes insurance-specific | Future domains require kernel changes | Enforce platform/domain boundary reviews |
| RISK-VISION-002 | Metadata becomes untyped and ungoverned | Runtime defects and incompatibility | Schemas, lifecycle, validation, immutable publication |
| RISK-VISION-003 | Workflow Engine owns domain logic | Hidden coupling and weak invariants | Domain commands and service-owned state |
| RISK-VISION-004 | Integration Hub becomes business layer | Central bottleneck and unclear ownership | Restrict to adaptation, routing, transformation |
| RISK-VISION-005 | Tenant data leakage | Critical security breach | Trusted context, service enforcement, automated isolation tests |
| RISK-VISION-006 | Service sprawl | Operational and development complexity | Bounded-context and ownership justification |
| RISK-VISION-007 | Compose environment exceeds safe operating scale | Reliability and deployment risk | Defined migration triggers and future ADR |
| RISK-VISION-008 | REST call chains become too deep | Latency and cascading failure | Boundary review, events, caching, workflow coordination |
| RISK-VISION-009 | Temporal Activities create duplicate effects | Financial or policy inconsistency | Idempotency keys and state-transition validation |
| RISK-VISION-010 | Product Studio duplicates runtime behavior | Preview and production divergence | Preview through runtime services |
| RISK-VISION-011 | Low-code bypasses release governance | Production instability | Same lifecycle and controls as code |
| RISK-VISION-012 | Shared database coupling emerges | Blocked independent evolution | Service-owned credentials, APIs, events |
| RISK-VISION-013 | AI bypasses business authority | Incorrect or unsafe business state | AI Gateway and domain validation |
| RISK-VISION-014 | Platform roadmap is driven by abstractions rather than use cases | Delayed delivery | Insurance-first incremental validation |
| RISK-VISION-015 | Breaking event or API changes disrupt consumers | Runtime incidents | Contract tests, compatibility checks, deprecation |

---

## 45. Future Extensions

Future extensions may include:

- additional domain packages;
- tenant marketplace;
- domain extension SDK;
- workflow marketplace;
- connector marketplace;
- metadata package signing;
- advanced policy evaluation;
- tenant-specific encryption keys;
- geographic data residency;
- active-active regional deployment;
- advanced data platform;
- business process analytics;
- process mining;
- AI-assisted studio design;
- AI-assisted operational diagnosis;
- agent-based workflow assistance;
- advanced simulation;
- digital twin capabilities;
- mobile application framework;
- offline-capable channels;
- richer collaborative design;
- automated metadata migration;
- formal policy verification;
- advanced entitlement governance;
- future cluster orchestration.

Each extension shall preserve platform boundaries and require explicit architecture evaluation.

---

## 46. Open Questions

The following questions shall be resolved through later architecture documents or ADRs:

1. Which platform services shall initially be independent deployments and which shall begin as modules within a modular service boundary?
2. Which Identity Provider shall be selected?
3. Which API Gateway implementation shall be selected?
4. Which Kafka distribution and schema registry shall be used?
5. Which object-storage implementation shall be selected?
6. Which search engine shall be selected?
7. Which reporting technology shall be selected?
8. How shall metadata payloads be divided between PostgreSQL, MongoDB, and object storage?
9. Which Temporal persistence and deployment topology shall be used?
10. Which Temporal workflows shall be metadata-interpreted and which shall be code-defined?
11. What tenant-isolation tiers shall be commercially supported?
12. Which services require dedicated tenant databases?
13. What are the initial service-level objectives?
14. What are the expected transaction and event volumes?
15. Which insurance bounded contexts shall be independently deployed in the first release?
16. How shall policy and endorsement effective dating be modeled?
17. How shall metadata promotion integrate with source control and continuous delivery?
18. Which environments shall be long-lived?
19. Which production capabilities shall be self-hosted and which shall be externally managed?
20. What measurable triggers shall require migration beyond Docker Compose?

---

## 47. References

### 47.1 Repository References

- [`foundation/01-master-prompt.md`](./01-master-prompt.md)
- `foundation/03-business-context.md`
- `foundation/04-architecture-principles.md`
- `foundation/05-quality-attributes.md`
- `foundation/06-platform-capability-map.md`
- `foundation/07-domain-platform-boundaries.md`
- `foundation/08-design-time-runtime-separation.md`
- `foundation/09-metadata-driven-platform-principles.md`
- `foundation/10-multi-tenancy-principles.md`
- `foundation/15-ai-readiness-principles.md`
- `foundation/16-low-code-principles.md`

### 47.2 Architecture References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Clean Architecture by Robert C. Martin
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Designing Data-Intensive Applications by Martin Kleppmann
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- Software Architecture: The Hard Parts by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani
- Release It! by Michael Nygard
- ISO/IEC/IEEE 42010 architecture-description principles
- OpenAPI Specification
- AsyncAPI Specification
- OAuth 2.0
- OpenID Connect
- OpenTelemetry
- Docker Compose Specification
- Temporal documentation and durable-execution principles

---

## 48. Vision Approval Criteria

This document may move from `Draft` to `Review` when:

- executive and architecture stakeholders agree that the platform is multi-domain rather than insurance-only;
- platform and domain boundaries are accepted;
- REST is accepted as the single synchronous communication standard;
- Kafka is accepted as the primary event backbone;
- Docker Compose is accepted as the current deployment baseline;
- Temporal is accepted for durable workflow execution and endorsement orchestration;
- the distinction between Identity User and Business Person is accepted;
- metadata governance and immutability are accepted;
- tenant isolation is accepted as a foundational requirement;
- Product Studio is accepted as design-time only;
- Insurance Core is accepted as a domain consumer of platform services.

This document may move from `Review` to `Approved` when:

- related foundational documents have been reviewed for consistency;
- major unresolved conflicts are recorded as ADRs;
- the initial delivery roadmap is accepted;
- accountable owners are assigned to platform capabilities;
- quality attributes and success criteria have measurable targets or an approved plan for establishing them.
