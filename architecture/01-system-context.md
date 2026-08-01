# System Context Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-001  
Owner: Enterprise Platform Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the system context for the Metadata-Driven Enterprise Digital Platform.

It establishes the platform as the system of interest and identifies:

- primary users;
- internal actors;
- external actors;
- external systems;
- trust boundaries;
- business domains;
- communication channels;
- high-level information flows;
- platform responsibilities;
- explicit non-responsibilities;
- major dependencies;
- assumptions;
- constraints;
- risks;
- review criteria.

This is the first formal architecture viewpoint after the foundation set.

The system context is intentionally implementation-independent.

It does not define detailed service topology, deployment topology, database schemas, workflow code, or internal module structure.

Those concerns are addressed in later architecture views.

This document provides the common context required before detailed Product Studio, Integration Hub, platform-service, and Insurance Core specifications proceed.

---

## 2. Relationship to Foundation Documents

This document is governed by:

- [`../foundation/01-master-prompt.md`](../foundation/01-master-prompt.md)
- [`../foundation/02-platform-vision.md`](../foundation/02-platform-vision.md)
- [`../foundation/03-business-context.md`](../foundation/03-business-context.md)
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

The platform vision defines the strategic target.

The capability map defines the broad platform capabilities.

The domain and platform boundary document defines ownership separation.

The design-time/runtime document defines the two operating planes.

The metadata, tenancy, security, integration, data, cloud-native, AI, low-code, and governance documents define the principles that all contextual relationships in this view shall preserve.

---

## 3. Audience

The primary audience includes:

- executive sponsors;
- enterprise architects;
- platform architects;
- domain architects;
- Product Studio architects;
- Integration Hub architects;
- engineering leads;
- security architects;
- data architects;
- operations architects;
- product leaders;
- implementation teams;
- quality-assurance teams;
- governance bodies.

This document should be understood before reviewing detailed logical or runtime architecture.

---

## 4. Scope

### 4.1 In Scope

This context includes:

- the Metadata-Driven Enterprise Digital Platform;
- Product Studio;
- runtime platform capabilities;
- Insurance Core;
- future domains;
- Integration Hub;
- user channels;
- identity providers;
- external partners;
- regulatory and payment systems;
- notification providers;
- document and storage providers;
- AI model providers;
- analytical and reporting consumers;
- operational and governance actors.

### 4.2 Out of Scope

This document does not define:

- internal service decomposition;
- database physical design;
- detailed Java packages;
- frontend component architecture;
- specific connector implementations;
- detailed Temporal workflows;
- specific cloud-provider topology;
- detailed firewall rules;
- detailed network addresses;
- detailed OpenAPI schemas;
- detailed event payloads;
- implementation code.

---

## 5. System of Interest

The system of interest is the Metadata-Driven Enterprise Digital Platform.

The platform is an enterprise application platform that supports:

- design-time creation of digital products and configurable behavior;
- runtime execution of published metadata;
- reusable platform services;
- domain-specific business services;
- multi-tenant operation;
- integration with external systems;
- governed low-code;
- AI-assisted capabilities;
- cloud-native packaging and operation.

Insurance is the first domain implementation.

The platform must remain capable of supporting future domains such as:

- banking;
- healthcare;
- government;
- logistics;
- ERP;
- CRM;
- telecommunications;
- utilities;
- retail;
- manufacturing;
- education;
- public-sector case management.

---

## 6. Context-Level Architecture Statement

The platform sits between human users, enterprise channels, domain services, external partners, infrastructure providers, and operational governance.

It receives authenticated requests, resolves tenant and authorization context, executes domain and platform capabilities, coordinates long-running processes, publishes events, integrates with external systems, stores service-owned data, and produces auditable outcomes.

The platform does not replace external authorities, regulators, payment networks, identity providers, or specialized external systems.

It integrates with them through explicit contracts and anti-corruption boundaries.

---

# Part I — Primary Context View

---

## 7. C4-Level System Context Diagram

```mermaid
flowchart TB
    subgraph People["Human Actors"]
        Customer["Customer / Policyholder / Claimant"]
        Staff["Business Staff"]
        Designer["Product / Domain / Integration Designer"]
        Admin["Tenant and Platform Administrator"]
        Support["Support and Operations Staff"]
        Auditor["Auditor / Compliance Reviewer"]
        Developer["Engineering and Delivery Team"]
    end

    subgraph PlatformBoundary["Metadata-Driven Enterprise Digital Platform"]
        Platform["Enterprise Digital Platform"]
    end

    subgraph EnterpriseSystems["Enterprise and External Systems"]
        IdP["Identity Provider"]
        Partner["External Partners and Legacy Systems"]
        Payment["Payment and Financial Providers"]
        Regulator["Regulatory and Government Services"]
        NotificationProvider["Email, SMS, and Communication Providers"]
        ObjectProvider["External Document or Storage Providers"]
        AIProvider["Approved AI Model Providers"]
        Analytics["Enterprise Analytics and Data Consumers"]
        Observability["Operational Monitoring and Security Platforms"]
    end

    Customer -->|"Uses digital channels"| Platform
    Staff -->|"Performs domain work"| Platform
    Designer -->|"Authors governed metadata"| Platform
    Admin -->|"Administers tenants and platform"| Platform
    Support -->|"Monitors and supports"| Platform
    Auditor -->|"Reviews evidence and controls"| Platform
    Developer -->|"Builds and operates services"| Platform

    Platform -->|"Authenticates and federates"| IdP
    Platform -->|"Exchanges governed data and commands"| Partner
    Platform -->|"Requests payment and financial operations"| Payment
    Platform -->|"Submits and receives regulated information"| Regulator
    Platform -->|"Sends governed communications"| NotificationProvider
    Platform -->|"Stores or retrieves approved content"| ObjectProvider
    Platform -->|"Requests governed AI capabilities"| AIProvider
    Platform -->|"Publishes governed data products and events"| Analytics
    Platform -->|"Emits logs, metrics, traces, and alerts"| Observability
```

---

## 8. Context Interpretation

The diagram shows the platform as one system boundary.

Internally, the platform contains design-time, runtime, domain, integration, data, security, and operational capabilities.

Those internal details are intentionally hidden in this view.

The most important contextual facts are:

1. Human users do not access service databases directly.
2. External systems do not mutate platform-owned business state directly.
3. Identity is federated through trusted identity providers.
4. Every external interaction passes through governed REST APIs, Kafka events, connectors, or approved batch interfaces.
5. Product Studio is a design-time interface, not a production execution engine.
6. Domain services own business state.
7. The platform emits operational evidence to monitoring and security platforms.
8. AI providers are external dependencies accessed only through the governed AI Gateway.
9. Analytical consumers receive governed data products rather than direct unrestricted operational access.

---

# Part II — Human Actors

---

## 9. Customer and External User

A Customer or External User may represent:

- policyholder;
- claimant;
- beneficiary;
- broker;
- agent;
- partner user;
- citizen;
- patient;
- supplier;
- customer-service user in another domain.

### 9.1 Goals

- submit information;
- request a quote or proposal;
- review coverage;
- request an endorsement;
- submit a claim;
- upload documents;
- receive documents;
- track status;
- receive notifications;
- manage preferences;
- interact with support.

### 9.2 Access Characteristics

- authenticated or anonymous depending on journey;
- tenant-scoped;
- channel-specific;
- least-privilege access;
- restricted to owned or authorized resources;
- may use web, mobile, partner portal, or assisted channel.

### 9.3 Security Constraints

The platform shall not assume that a Customer identity is the same as the Business Person record.

Identity and business-person linkage remain explicit.

---

## 10. Business Staff

Business Staff may include:

- underwriter;
- policy administrator;
- claims handler;
- billing operator;
- collections officer;
- customer-service agent;
- compliance officer;
- supervisor;
- approver.

### 10.1 Goals

- process business work;
- review tasks;
- make authorized decisions;
- manage exceptions;
- inspect domain history;
- generate documents;
- communicate with customers;
- reconcile integrations;
- escalate cases.

### 10.2 Access Characteristics

- authenticated;
- tenant-scoped;
- organization-scoped where applicable;
- role-based and attribute-based;
- auditable;
- subject to separation of duties.

---

## 11. Product and Domain Designer

A Product or Domain Designer uses Product Studio.

### 11.1 Goals

- define products;
- create forms;
- create fields;
- author rules;
- define decisions;
- define workflows;
- configure documents;
- configure notifications;
- manage effective dates;
- validate;
- preview;
- submit for review.

### 11.2 Boundary

The designer authors metadata.

The designer does not directly execute production transactions.

The designer does not bypass publication, approval, activation, or runtime validation.

---

## 12. Integration Designer

An Integration Designer configures approved integration artifacts.

### 12.1 Goals

- define mappings;
- configure connector operations;
- register partner contracts;
- define retry and routing policies;
- test partner payloads;
- monitor integration compatibility.

### 12.2 Boundary

The Integration Designer does not:

- define domain invariants;
- approve business transactions;
- embed secrets;
- call service databases directly;
- create arbitrary production endpoints without review.

---

## 13. Tenant Administrator

A Tenant Administrator manages tenant-scoped administration.

### 13.1 Goals

- manage memberships;
- assign approved roles;
- configure organizations;
- manage tenant settings;
- manage branding;
- manage approved tenant overlays;
- review tenant usage;
- manage approved integrations.

### 13.2 Boundary

A Tenant Administrator cannot:

- access another tenant;
- change platform-global security policy;
- grant permissions outside delegated authority;
- modify the platform kernel;
- publish unrestricted global artifacts.

---

## 14. Platform Administrator

A Platform Administrator manages platform-level operations.

### 14.1 Goals

- provision tenants;
- manage platform configuration;
- manage feature entitlements;
- manage infrastructure;
- manage global metadata;
- perform controlled support;
- monitor service health.

### 14.2 Risk

Platform administration is highly privileged.

Access shall be:

- individually attributable;
- time-limited where possible;
- multi-factor protected;
- audited;
- separated from ordinary business roles.

---

## 15. Support and Operations Staff

Support and Operations Staff maintain availability and service quality.

### 15.1 Goals

- monitor services;
- diagnose incidents;
- inspect workflow state;
- inspect integration state;
- replay approved messages;
- restore service;
- rotate secrets;
- deploy releases;
- review capacity;
- support tenants.

### 15.2 Boundary

Support operations shall use governed interfaces.

Direct production database editing is prohibited except under exceptional approved emergency procedure with full evidence and remediation.

---

## 16. Auditor and Compliance Reviewer

Auditors and compliance reviewers inspect evidence.

### 16.1 Goals

- review access;
- review metadata changes;
- review domain decisions;
- review tenant isolation;
- review data retention;
- review incidents;
- review separation of duties;
- review AI use;
- review integration and replay actions.

### 16.2 Boundary

Auditors normally have read-only, purpose-limited access.

Audit access does not grant authority to change business state.

---

## 17. Engineering and Delivery Team

Engineering teams build and evolve the platform.

### 17.1 Goals

- implement platform services;
- implement domain services;
- build Product Studio;
- build Integration Hub;
- create contracts;
- implement tests;
- package Docker images;
- operate CI/CD;
- maintain architecture compliance.

### 17.2 Boundary

Engineering teams shall follow:

- architecture principles;
- approved ADRs;
- service ownership;
- data ownership;
- REST-only synchronous communication;
- event governance;
- tenant and security controls.

---

# Part III — External Systems

---

## 18. Identity Provider

The Identity Provider may be:

- enterprise identity system;
- tenant identity provider;
- social or partner identity provider;
- workforce identity provider.

### 18.1 Responsibilities

- authenticate users;
- issue identity tokens;
- support federation;
- support multi-factor authentication;
- provide subject identifiers;
- expose approved identity claims.

### 18.2 Platform Responsibilities

The platform:

- validates tokens;
- maps identity to tenant memberships;
- performs authorization;
- manages platform roles and permissions;
- links Identity User to Business Person when needed.

### 18.3 Trust Boundary

Authentication by the Identity Provider does not automatically authorize access to platform resources.

---

## 19. External Partners and Legacy Systems

This category may include:

- broker platforms;
- legacy policy systems;
- legacy claims systems;
- CRM;
- ERP;
- document systems;
- accounting systems;
- third-party administrators;
- repair networks;
- healthcare providers;
- government systems;
- partner portals.

### 19.1 Interaction Patterns

- REST API;
- Kafka-adapted event flow;
- scheduled batch;
- file exchange through controlled connector;
- provider-specific protocol adapted in Integration Hub.

### 19.2 Boundary

External system models shall not become domain models.

Connectors and anti-corruption layers translate them.

---

## 20. Payment and Financial Providers

Payment and Financial Providers may support:

- premium collection;
- refund;
- installment;
- payment status;
- reconciliation;
- bank transfer;
- card authorization;
- financial posting.

### 20.1 Platform Boundary

The provider processes or reports financial operations.

The Billing or Payments domain capability owns:

- business obligation;
- payment instruction;
- financial state;
- reconciliation;
- business outcome.

### 20.2 Security

Payment credentials and sensitive provider information shall remain outside ordinary metadata and logs.

---

## 21. Regulatory and Government Services

Regulatory services may provide:

- identity verification;
- vehicle or property registry;
- sanctions or compliance checks;
- mandated reporting;
- tax or fee data;
- regulatory filing;
- policy verification.

### 21.1 Boundary

The platform integrates through governed connectors.

Regulatory responses are validated and translated before domain use.

---

## 22. Communication Providers

Communication providers may include:

- email;
- SMS;
- push notification;
- postal delivery;
- collaboration platforms.

### 22.1 Platform Responsibility

The Notification Service owns:

- template resolution;
- recipient policy;
- consent;
- branding;
- delivery request;
- delivery status;
- audit.

The provider owns:

- channel delivery;
- provider-specific status;
- channel infrastructure.

---

## 23. Document and Storage Providers

External content providers may include:

- object storage;
- electronic-signature provider;
- archive provider;
- document-generation provider;
- scanning provider.

### 23.1 Platform Responsibility

Document ownership follows a three-layer model (ADR-032):

- **Document Service** owns rendering, templates, technical document metadata, and secure object references.
- **Owning domain / Insurance Document context** owns business association and business evidence meaning.
- **Integration Hub** owns external document-provider transport only.

Across those layers the platform also governs tenant scope, classification, retention, access, template versioning, and audit as applicable to each owner. The external provider owns its specialized technical service.

---

## 24. Approved AI Model Providers

AI model providers supply approved model capabilities.

### 24.1 Platform Boundary

All model access passes through the AI Gateway.

The platform owns:

- provider policy;
- model approval;
- tenant scope;
- prompt version;
- retrieval authorization;
- output validation;
- cost;
- audit;
- fallback.

The provider does not own domain decisions or business state.

---

## 25. Enterprise Analytics and Data Consumers

Analytical consumers may include:

- enterprise data platform;
- regulatory reporting;
- business intelligence;
- portfolio analytics;
- approved machine-learning pipelines;
- finance reporting.

### 25.1 Data Boundary

Consumers receive:

- governed data products;
- approved event streams;
- approved extracts;
- authorized reporting APIs.

They do not receive unrestricted database access.

---

## 26. Monitoring and Security Platforms

Operational platforms may include:

- log platform;
- metrics platform;
- trace platform;
- security monitoring;
- vulnerability management;
- incident management;
- alerting.

### 26.1 Platform Output

The platform emits:

- logs;
- metrics;
- traces;
- alerts;
- audit references;
- health data.

### 26.2 Security Boundary

Telemetry shall not expose secrets or unnecessary personal data.

---

# Part IV — Internal Contextual Subsystems

---

## 27. Internal Context Overview

Although this is a system context view, the platform is conceptually composed of the following contextual areas:

```mermaid
flowchart TB
    Channels["Channels and User Experiences"]
    Design["Product Studio — Design-Time"]
    Runtime["Runtime Platform Services"]
    Domain["Domain Services"]
    Hub["Integration Hub"]
    Data["Service-Owned Data and Derived Data"]
    Ops["Operations, Security, and Governance"]

    Channels --> Design
    Channels --> Runtime
    Channels --> Domain
    Design --> Runtime
    Runtime --> Domain
    Domain --> Hub
    Runtime --> Hub
    Domain --> Data
    Runtime --> Data
    Ops --> Design
    Ops --> Runtime
    Ops --> Domain
    Ops --> Hub
```

These are not necessarily single deployable systems.

They are contextual responsibility groups.

---

## 28. Channels and User Experiences

Channels include:

- customer web;
- staff portal;
- partner portal;
- Product Studio;
- administration portal;
- support portal;
- future mobile applications.

Channels shall:

- authenticate users;
- establish authorized tenant context;
- render metadata-driven experiences;
- call REST APIs;
- avoid direct database access;
- avoid authoritative business logic.

---

## 29. Product Studio

Product Studio is the design-time environment.

It supports:

- artifact authoring;
- validation;
- preview;
- review;
- publication;
- promotion;
- activation requests;
- version comparison;
- dependency analysis.

Product Studio remains operationally separable from runtime.

---

## 30. Runtime Platform Services

Runtime platform services include:

- Identity Platform;
- Tenant Management;
- Metadata Service;
- Rule Engine;
- Decision Engine;
- Expression Engine;
- Workflow Engine;
- Notification Service;
- Document Service;
- File Storage;
- Search;
- Audit;
- Configuration;
- Reporting;
- Scheduler;
- Event Bus;
- Integration Runtime;
- AI Gateway.

These capabilities are domain-neutral.

---

## 31. Domain Services

Insurance Core initially includes:

- Proposal;
- Product Interpretation;
- Underwriting;
- Policy;
- Endorsement;
- Claims;
- Billing;
- Collections;
- Renewal;
- Cancellation.

Future domains shall add domain services without changing the platform kernel.

---

## 32. Integration Hub

Integration Hub provides:

- connectors;
- mappings;
- transformations;
- API registration;
- event registration;
- partner onboarding;
- retries;
- dead-letter handling;
- integration monitoring;
- external credential references.

It does not own business outcomes.

---

# Part V — Core Context Relationships

---

## 33. Product Studio to Metadata Control Plane

### 33.1 Relationship

Product Studio submits drafts, validations, reviews, publication requests, and activation requests.

### 33.2 Contract Style

REST and OpenAPI.

### 33.3 Key Constraints

- draft and runtime stores remain separate;
- published versions are immutable;
- publication requires validation and approval;
- tenant scope is explicit;
- production runtime never resolves drafts.

---

## 34. Runtime Consumer to Artifact Resolver

### 34.1 Relationship

Runtime services resolve exact published artifact versions.

### 34.2 Inputs

- tenant;
- artifact identity;
- product version;
- effective date;
- locale;
- channel;
- overlay context.

### 34.3 Outputs

- exact artifact;
- version;
- dependencies;
- content hash;
- activation lineage.

---

## 35. Domain Service to Platform Engine

### 35.1 Relationship

Domain services call generic runtime engines.

Examples:

- Policy Service calls Rule Engine;
- Endorsement Service calls Decision Engine;
- Workflow Activity calls Document Service;
- Claims Service calls AI Gateway for a recommendation.

### 35.2 Boundary

The engine returns a result.

The domain service validates and applies the business effect.

---

## 36. Domain Service to Domain Service

### 36.1 Synchronous

Use REST when an immediate authoritative response is required.

### 36.2 Asynchronous

Use Kafka when publishing a completed fact.

### 36.3 Long-Running

Use Temporal for durable coordination.

### 36.4 Constraint

No direct database access.

---

## 37. Platform to External Provider

### 37.1 Relationship

Integration Hub or an approved platform capability calls the provider.

### 37.2 Boundary

- provider protocol isolated;
- tenant context preserved;
- secrets referenced;
- retries bounded;
- errors normalized;
- audit produced.

---

## 38. Platform to Analytics

### 38.1 Relationship

The platform publishes governed data products or event feeds.

### 38.2 Boundary

Analytics does not become the authoritative source for domain transactions.

---

# Part VI — Major Business Journeys

---

## 39. Product Design Journey

```mermaid
sequenceDiagram
    autonumber
    actor Designer
    participant Studio as Product Studio
    participant DraftStore as Studio Draft Workspace
    participant Metadata as Metadata Runtime
    participant Preview as Sandbox Runtime
    participant Reviewer
    participant Runtime as Runtime Resolver

    Designer->>Studio: Create or modify artifact draft
    Studio->>DraftStore: Save draft revision
    Studio->>Studio: Validate draft
    Studio-->>Designer: Validation results
    Designer->>Studio: Preview candidate behavior
    Studio->>Preview: Execute isolated preview
    Preview-->>Studio: Result and trace
    Designer->>Studio: Submit for review
    Reviewer->>Studio: Approve
    Studio->>Metadata: Publish immutable package
    Studio->>Metadata: Request activation
    Runtime->>Metadata: Resolve active version
```

Drafts are owned by Product Studio Draft Workspace. Metadata Runtime never stores drafts (ADR-020, ADR-006).

### 39.1 Context Meaning

Product Studio creates governed runtime inputs.

It does not directly operate production domain transactions.

---

## 40. Customer Transaction Journey

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant Channel
    participant Gateway
    participant Domain as Domain Service
    participant Engine as Platform Engine
    participant Workflow as Temporal
    participant Hub as Integration Hub
    participant Provider as External Provider

    Customer->>Channel: Submit request
    Channel->>Gateway: Authenticated REST request
    Gateway->>Domain: Tenant-scoped command
    Domain->>Engine: Evaluate rule or decision
    Engine-->>Domain: Deterministic result
    Domain->>Workflow: Start durable process if required
    Workflow->>Hub: Execute external integration Activity
    Hub->>Provider: Provider-specific request
    Provider-->>Hub: Provider response
    Hub-->>Workflow: Normalized response
    Workflow->>Domain: Request domain state transition
    Domain-->>Channel: Updated status
```

---

## 41. Event Distribution Journey

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Domain Service
    participant DB as Service Database
    participant Outbox
    participant Kafka
    participant Search
    participant Reporting
    participant Hub as Integration Hub

    Domain->>DB: Commit business state
    Domain->>Outbox: Commit event atomically
    Outbox->>Kafka: Publish governed event
    Kafka->>Search: Update search read model
    Kafka->>Reporting: Update analytical read model
    Kafka->>Hub: Notify external partner adapter
```

---

## 42. AI-Assisted Journey

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Domain Service
    participant Gateway as AI Gateway
    participant Retrieval
    participant Provider as AI Model Provider
    participant Human as Human Reviewer

    Domain->>Gateway: Request recommendation
    Gateway->>Retrieval: Retrieve authorized tenant context
    Retrieval-->>Gateway: Grounding evidence
    Gateway->>Provider: Governed prompt and context
    Provider-->>Gateway: Structured output
    Gateway->>Gateway: Validate schema and policy
    Gateway-->>Domain: Recommendation and evidence
    Domain->>Domain: Validate business invariants
    Domain->>Human: Request review when required
    Human-->>Domain: Approve, reject, or correct
```

---

# Part VII — Trust Boundaries

---

## 43. Trust Boundary Model

```mermaid
flowchart TB
    Public["Public and Partner Networks"]
    Edge["Trusted Edge Boundary"]
    App["Application Trust Zone"]
    Data["Data Trust Zone"]
    Admin["Administrative Trust Zone"]
    External["External Provider Trust Zones"]
    Observe["Observability and Security Trust Zone"]

    Public --> Edge
    Edge --> App
    App --> Data
    Admin --> App
    Admin --> Data
    App --> External
    App --> Observe
    Data --> Observe
```

---

## 44. Public Boundary

The public boundary includes:

- browser users;
- mobile clients;
- partner clients;
- anonymous journeys;
- external uploads.

Controls include:

- transport security;
- authentication;
- request validation;
- rate limiting;
- upload scanning;
- tenant-context establishment;
- abuse protection.

---

## 45. Service Boundary

Every service is a trust boundary.

The receiving service shall validate:

- caller identity;
- tenant;
- authorization;
- input schema;
- resource ownership;
- idempotency;
- business state.

Internal network location does not create automatic trust.

---

## 46. Data Boundary

Data stores are private to owning services.

Controls include:

- service-specific credentials;
- least privilege;
- encrypted transport;
- backup protection;
- tenant isolation;
- restricted administration.

---

## 47. Administrative Boundary

Administrative access is separate from ordinary user access.

Controls include:

- privileged identity;
- multi-factor authentication;
- time-limited access;
- approval where required;
- full audit;
- controlled management interfaces.

---

## 48. External Provider Boundary

External providers are untrusted dependencies.

The platform validates:

- response format;
- identity;
- tenant association;
- data integrity;
- provider status;
- error semantics.

External responses do not bypass domain validation.

---

# Part VIII — Multi-Tenancy Context

---

## 49. Tenant as a Contextual Boundary

Every user and service interaction shall establish tenant context.

Tenant context applies to:

- REST;
- Kafka;
- Temporal;
- databases;
- Redis;
- search;
- files;
- documents;
- metadata;
- reports;
- AI;
- audit.

---

## 50. Tenant and Organization

A tenant is an isolation boundary.

An organization is a business structure within or associated with a tenant.

A tenant may contain multiple organizations.

Organization membership does not replace tenant membership.

---

## 51. Shared and Dedicated Context

The platform may support:

- shared service deployment;
- shared database with tenant discriminator;
- isolated schema;
- isolated database;
- dedicated deployment.

Isolation level may vary by service and tenant.

---

# Part IX — Domain and Platform Boundary

---

## 52. Platform Responsibilities

The platform owns generic capabilities such as:

- identity;
- tenant management;
- metadata lifecycle;
- rules;
- decisions;
- expressions;
- workflow substrate;
- notifications;
- documents;
- files;
- search;
- audit;
- configuration;
- reporting;
- scheduling;
- events;
- integration runtime;
- AI Gateway;
- low-code component model.

---

## 53. Domain Responsibilities

Domains own:

- business language;
- aggregates;
- invariants;
- business state;
- domain commands;
- domain events;
- business lifecycle;
- domain data;
- regulatory meaning;
- business authorization;
- domain metadata semantics.

---

## 54. Context Boundary Test

A capability belongs in the platform only when:

- multiple domains need it;
- semantics can remain neutral;
- no domain aggregate is owned;
- stable contracts exist;
- operational ownership exists.

Otherwise it remains domain-owned.

---

# Part X — Information Flows

---

## 55. Major Information Classes

The platform handles:

- identity data;
- tenant data;
- metadata artifacts;
- business data;
- workflow state;
- integration payloads;
- documents;
- files;
- notifications;
- audit evidence;
- operational telemetry;
- analytical data;
- AI prompts and outputs.

---

## 56. Information Ownership Matrix

| Information | Authoritative Owner |
|---|---|
| Identity principal | Identity Platform |
| Tenant | Tenant Management |
| Metadata artifact | Metadata Service |
| Policy | Policy Context |
| Endorsement | Endorsement Context |
| Claim | Claims Context |
| Billing obligation | Billing Context |
| Workflow history | Temporal |
| Business workflow status | Owning domain |
| Connector configuration | Integration Hub |
| Document metadata | Document Service and owning domain association |
| Audit evidence | Audit Service |
| Search index | Derived read model |
| Reporting model | Reporting or data product owner |
| AI execution record | AI Gateway audit capability |

---

## 57. Data Flow Constraints

- authoritative data is mutated only through owning services;
- events carry governed facts;
- analytical data is derived;
- search is derived;
- workflow state does not replace domain state;
- external payloads are translated;
- AI output is untrusted until validated;
- tenant context follows all data.

---

# Part XI — Context-Level APIs and Events

---

## 58. Synchronous Contract Policy

All synchronous platform and domain APIs use REST and OpenAPI.

This applies to:

- channels;
- internal service calls;
- partner APIs;
- Temporal Activities;
- AI tools;
- administrative APIs.

---

## 59. Event Contract Policy

Kafka is the primary event backbone.

Every event shall have:

- owner;
- schema;
- version;
- tenant context;
- correlation;
- classification;
- compatibility policy.

---

## 60. Long-Running Process Policy

Temporal coordinates long-running processes.

Examples:

- endorsement;
- claims investigation;
- partner onboarding;
- tenant provisioning;
- document-signature processes;
- delayed billing actions.

Temporal remains orchestration infrastructure.

Domain services remain systems of record.

---

# Part XII — External Dependency Catalogue

---

## 61. Dependency Categories

| Category | Examples | Criticality |
|---|---|---|
| Identity | Enterprise or tenant IdP | Critical |
| Payment | Card, bank, billing provider | Domain-dependent critical |
| Regulation | Registries and filing systems | Domain-dependent |
| Communication | Email and SMS | Supporting but operationally important |
| AI | Model providers | Use-case dependent |
| Storage | Object or archive provider | Critical where authoritative |
| Analytics | Enterprise data platform | Non-transactional |
| Monitoring | Logs, metrics, traces | Operationally critical |
| Security | Vulnerability and incident systems | Operationally critical |

---

## 62. Dependency Governance

Every external dependency shall define:

- owner;
- provider;
- purpose;
- tenant model;
- security;
- data classification;
- timeout;
- retry;
- circuit breaker;
- availability;
- fallback;
- cost;
- contract;
- deprecation;
- incident contact.

---

# Part XIII — Context Assumptions and Constraints

---

## 63. Assumptions

1. Java 21 is the backend language baseline.
2. Spring Boot is the service framework baseline.
3. React, TypeScript, and Mantine UI are the frontend baseline.
4. PostgreSQL is the default transactional store.
5. Kafka is the primary event backbone.
6. Temporal supports durable workflows.
7. Docker Compose is the current deployment baseline.
8. Product Studio is design-time only.
9. Insurance is the first domain.
10. Future domains shall not require platform-kernel modification.
11. Identity User remains separate from Business Person.
12. All synchronous service communication uses REST.
13. Published metadata is immutable.
14. Runtime resolves exact artifact versions.
15. Tenant context is a security boundary.
16. Domain services own business state.
17. AI is governed and non-authoritative.
18. Low-code output is governed metadata.

---

## 64. Constraints

### 64.1 Technology Constraints

- Java 21;
- Spring Boot;
- Spring Security;
- Spring Data;
- Spring Kafka;
- REST;
- OpenAPI;
- PostgreSQL;
- MongoDB where justified;
- Redis;
- Kafka;
- optional RabbitMQ by ADR;
- Docker;
- Docker Compose;
- Temporal;
- OpenTelemetry;
- Flyway or Liquibase;
- Testcontainers;
- Resilience4j.

### 64.2 Architecture Constraints

- no direct cross-service database access;
- no tenant-specific source-code forks;
- no production draft execution;
- no external-system model leakage;
- no AI-owned domain state;
- no unrestricted low-code scripts;
- no current dependency on a future cluster orchestrator.

---

# Part XIV — Quality Attribute Context

---

## 65. Availability Context

Critical runtime capabilities shall continue when Product Studio is unavailable.

External-provider failures shall not corrupt domain state.

Durable work shall survive process restart.

---

## 66. Security Context

Every interaction shall preserve:

- identity;
- service identity;
- tenant;
- authorization;
- classification;
- audit.

---

## 67. Performance Context

Interactive channels require predictable latency.

Long-running work shall move to asynchronous or Temporal coordination.

Runtime metadata resolution shall use immutable caching.

---

## 68. Scalability Context

The platform must scale across:

- tenants;
- users;
- requests;
- events;
- workflows;
- artifacts;
- documents;
- integrations;
- data volume.

Scaling models vary by workload.

---

## 69. Modifiability Context

Domains, platform services, metadata, and connectors shall evolve independently through stable contracts and versioning.

---

## 70. Recoverability Context

Stateful services require:

- backup;
- restore;
- service reconstruction;
- tenant integrity validation;
- event and workflow reconciliation.

---

# Part XV — Context Risks

---

## 71. System Context Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| CTX-001 | Platform boundary becomes insurance-specific | Future-domain failure | Domain/platform governance |
| CTX-002 | Product Studio gains production authority | Security and reliability risk | Design-time/runtime separation |
| CTX-003 | Integration Hub owns business logic | Centralized coupling | Domain ownership review |
| CTX-004 | External provider model leaks into domain | Vendor lock-in | Anti-corruption layers |
| CTX-005 | Tenant context is lost between systems | Cross-tenant breach | End-to-end tenant validation |
| CTX-006 | Analytics accesses operational stores directly | Performance and ownership failure | Governed data products |
| CTX-007 | AI provider receives excessive data | Privacy breach | AI Gateway and minimization |
| CTX-008 | Identity User and Business Person are merged | Domain and security confusion | Explicit link model |
| CTX-009 | Long synchronous chains create cascading failure | Availability degradation | Interaction selection governance |
| CTX-010 | External dependency becomes single point of failure | Process outage | Fallback and durable coordination |
| CTX-011 | Support bypasses governed interfaces | Data corruption and audit failure | Privileged support controls |
| CTX-012 | Future domains require kernel changes | Platform redesign | Second-domain validation |

---

# Part XVI — Context Decisions

---

## 72. Decisions Established by This View

This document confirms:

1. The Metadata-Driven Enterprise Digital Platform is the system of interest.
2. Product Studio, runtime platform services, domain services, and Integration Hub are internal contextual areas.
3. Insurance is the first domain, not the definition of the platform.
4. Human and system actors access the platform only through governed interfaces.
5. External systems remain outside the platform trust boundary.
6. Identity is federated, but authorization remains platform-owned.
7. All synchronous service interactions use REST.
8. Kafka is the primary event backbone.
9. Temporal coordinates long-running processes.
10. Service-owned data remains private.
11. AI providers are accessed only through the AI Gateway.
12. Analytics uses governed data products.
13. Tenant context applies end to end.
14. Product Studio is not required for runtime continuity.
15. Domain services remain authoritative for business state.

---

# Part XVII — Follow-On Architecture Views

---

## 73. Required Next Views

The following documents shall refine this context:

1. `architecture/02-logical-architecture.md`
2. `architecture/03-runtime-architecture.md`
3. `architecture/04-deployment-architecture.md`
4. `architecture/05-security-architecture.md`
5. `architecture/06-data-architecture.md`
6. `architecture/07-integration-architecture.md`
7. `architecture/08-observability-architecture.md`
8. `architecture/09-tenancy-architecture.md`
9. `architecture/10-disaster-recovery-architecture.md`

---

## 74. Context Questions for Detailed Views

The next views shall answer:

- which logical services exist;
- how responsibilities are grouped;
- how requests and events flow;
- how Temporal workers are organized;
- how data stores are assigned;
- how Docker Compose topology is structured;
- how security zones are implemented;
- how tenant isolation is implemented;
- how observability is collected;
- how disaster recovery works.

---

# Part XVIII — Architecture Review Checklist

---

## 75. Review Questions

Reviewers shall verify:

1. Is the system of interest clear?
2. Are all major human actors represented?
3. Are all major external systems represented?
4. Are trust boundaries explicit?
5. Is Product Studio correctly shown as design-time?
6. Are domain and platform responsibilities separated?
7. Is Insurance correctly treated as the first domain rather than the platform kernel?
8. Is Identity User separated from Business Person?
9. Are external providers isolated?
10. Is Integration Hub prevented from owning business logic?
11. Is AI access governed?
12. Is analytics separated from operational ownership?
13. Is tenant context represented as a security boundary?
14. Are REST, Kafka, and Temporal roles clear?
15. Are assumptions and constraints accurate?
16. Are critical dependencies identified?
17. Are risks complete?
18. Does the context support Product Studio and Integration Hub parallel implementation?
19. Does the view align with the foundation documents?
20. Are follow-on views clearly identified?

---

## 76. Approval Criteria

This document may move from `Draft` to `Review` when:

- actors are complete;
- external systems are complete;
- context diagrams are accepted;
- system responsibilities and non-responsibilities are explicit;
- trust boundaries are explicit;
- domain and platform separation is accepted;
- major interactions are accepted;
- assumptions and constraints are accepted;
- risks are reviewed;
- follow-on views are confirmed.

This document may move from `Review` to `Approved` when:

- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Integration Architect approves;
- Insurance Domain Architect approves;
- Security Architect approves;
- Data Architect approves;
- Operations Architect approves;
- unresolved issues are recorded as ADRs or risks.

---

## 77. References

### 77.1 Repository References

- All foundation documents listed in Section 2.
- `02-logical-architecture.md`
- `03-runtime-architecture.md`
- `04-deployment-architecture.md`
- `05-security-architecture.md`
- `06-data-architecture.md`
- `07-integration-architecture.md`
- `08-observability-architecture.md`
- `09-tenancy-architecture.md`
- `10-disaster-recovery-architecture.md`

### 77.2 External References

- ISO/IEC/IEEE 42010 architecture-description principles
- C4 model system-context concepts
- Domain-Driven Design by Eric Evans
- Team Topologies by Matthew Skelton and Manuel Pais
- OpenAPI Specification
- AsyncAPI Specification
- Temporal durable-execution principles
- OpenTelemetry
- Docker Compose Specification
