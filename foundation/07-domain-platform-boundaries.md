# Domain and Platform Boundaries
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the authoritative boundaries between the domain-neutral platform and business-domain services.

Its purpose is to prevent the platform from becoming insurance-specific while also preventing domain teams from duplicating generic capabilities.

The document establishes:

- how platform and domain responsibilities are classified;
- how bounded contexts are identified;
- which capabilities belong to the platform;
- which capabilities belong to domains;
- how domain services consume platform services;
- how domain-specific metadata extends the platform safely;
- how anti-corruption layers protect domain models;
- how business invariants remain with domain owners;
- how shared concepts are governed;
- how new domains are onboarded without changing the platform kernel;
- how architecture reviews detect boundary violations.

The first domain is insurance. The same boundary model shall support future domains such as banking, healthcare, government, logistics, ERP, and CRM.

---

## 2. Relationship to Other Foundation Documents

This document is governed by:

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)

The platform vision defines the target multi-domain platform.

The business context explains why reusable platform capabilities are required.

The architecture principles require domain neutrality, bounded contexts, domain-owned invariants, and independent data ownership.

The capability map identifies the broad capability classes.

This document turns those sources into concrete boundary rules.

---

## 3. Boundary Objective

The platform shall provide generic capabilities.

Domains shall provide business meaning.

The boundary can be summarized as follows:

| Platform | Domain |
|---|---|
| Executes generic capability | Owns business meaning |
| Owns platform artifacts | Owns domain aggregates |
| Provides stable contracts | Enforces business invariants |
| Supports multiple domains | Uses ubiquitous domain language |
| Manages generic lifecycle | Owns business lifecycle |
| Publishes platform events | Publishes domain and integration events |
| Provides generic metadata governance | Owns domain-specific metadata semantics |
| Coordinates generic workflow execution | Defines domain process meaning |
| Does not own domain state | Owns authoritative domain state |

---

## 4. Boundary Decision Model

A capability shall be classified using the following decision model.

```mermaid
flowchart TD
    Start["Candidate Capability"]
    CrossDomain{"Useful across multiple domains?"}
    Neutral{"Can semantics remain domain-neutral?"}
    Invariant{"Does it enforce a domain invariant?"}
    Aggregate{"Does it own a business aggregate?"}
    Independent{"Can it expose a stable independent contract?"}
    Platform["Platform Capability"]
    Domain["Domain Capability"]
    SharedConcern["Cross-Cutting Domain Concern"]
    Review["Architecture Review Required"]

    Start --> CrossDomain
    CrossDomain -- No --> Domain
    CrossDomain -- Yes --> Neutral
    Neutral -- No --> Domain
    Neutral -- Yes --> Invariant
    Invariant -- Yes --> Domain
    Invariant -- No --> Aggregate
    Aggregate -- Yes --> Domain
    Aggregate -- No --> Independent
    Independent -- Yes --> Platform
    Independent -- No --> Review
    Review --> SharedConcern
```

### 4.1 Mandatory Classification Questions

Every capability proposal shall answer:

1. What business or platform outcome does the capability own?
2. Which vocabulary does it use?
3. Does it enforce a business invariant?
4. Does it own a business aggregate?
5. Can another domain use it without adopting foreign terminology?
6. Can it expose a stable contract?
7. Does it require domain-specific data ownership?
8. Which team owns the lifecycle?
9. Does it vary by domain?
10. Does it vary by tenant?
11. Is the capability generic execution or domain interpretation?
12. What happens when a second domain consumes it?

---

# Part I — Platform Boundary Definition

---

## 5. Platform Kernel

The platform kernel is the stable set of domain-neutral concepts and contracts that shall remain unchanged when a new domain is added.

### 5.1 Platform Kernel Includes

- identity principal;
- tenant context;
- organization and team scope;
- metadata artifact identity;
- artifact lifecycle;
- artifact version;
- publication;
- activation;
- runtime resolution;
- rule execution contract;
- decision execution contract;
- expression execution contract;
- workflow execution contract;
- notification request;
- document render request;
- file reference;
- audit record;
- configuration;
- feature entitlement;
- REST API conventions;
- event envelope;
- correlation context;
- service identity;
- observability conventions;
- extension registration;
- Docker Compose deployment conventions.

### 5.2 Platform Kernel Excludes

- policy;
- proposal;
- endorsement;
- claim;
- premium;
- coverage;
- commitment;
- account;
- loan;
- patient;
- encounter;
- permit;
- shipment;
- invoice semantics specific to a domain;
- domain-specific approval meaning;
- domain-specific regulatory rules.

### 5.3 Platform Kernel Stability

The platform kernel shall be versioned conservatively.

A new domain shall not require modification of core kernel concepts.

If a new domain exposes a gap, architecture governance shall first determine whether:

- the requirement is truly cross-domain;
- a domain extension is sufficient;
- an adapter can isolate the difference;
- a new generic capability is justified;
- the kernel requires a new version.

---

## 6. Platform Service Boundary

A platform service is an independently governed capability that can support multiple domains.

### 6.1 Platform Service Characteristics

A platform service shall:

- use domain-neutral terminology;
- expose a stable REST contract;
- own platform-specific data only;
- define tenant behavior;
- define security behavior;
- define versioning;
- define service objectives;
- define support ownership;
- avoid domain-specific branches;
- publish platform events when needed.

### 6.2 Platform Service Examples

- Identity Platform;
- Metadata Service;
- Business Rule Engine;
- Decision Engine;
- Expression Engine;
- Workflow Engine;
- Notification Service;
- Document Service;
- File Storage Service;
- Search Service;
- Audit Service;
- Configuration Service;
- Reporting Service;
- Scheduler;
- Integration Runtime;
- Tenant Management;
- Feature Management;
- Reference Data Service;
- AI Gateway.

### 6.3 Platform Service Non-Responsibilities

A platform service shall not:

- interpret domain semantics;
- mutate domain aggregates directly;
- own business process outcomes;
- perform domain calculations unless configured and validated by the domain;
- persist domain state as authoritative data;
- embed tenant-specific source-code branches;
- become a shared database façade.

---

# Part II — Domain Boundary Definition

---

## 7. Domain Service

A domain service belongs to a bounded context and owns business meaning.

### 7.1 Domain Service Characteristics

A domain service shall:

- use ubiquitous domain language;
- own one or more aggregates;
- enforce business invariants;
- own domain data;
- expose domain REST APIs;
- publish domain or integration events;
- define business lifecycle;
- consume platform capabilities;
- own domain-specific metadata interpretation;
- define domain-specific regulatory behavior;
- remain independently testable.

### 7.2 Insurance Domain Examples

- Proposal Service;
- Policy Service;
- Endorsement Service;
- Claims Service;
- Billing Service;
- Collections Service;
- Renewal Service;
- Cancellation Service.

### 7.3 Future Banking Examples

- Account Service;
- Payment Service;
- Lending Service;
- Deposit Service;
- Card Service.

### 7.4 Future Healthcare Examples

- Patient Administration Service;
- Encounter Service;
- Appointment Service;
- Care Plan Service;
- Clinical Documentation Service.

---

## 8. Domain Aggregate Ownership

An aggregate is the primary transactional consistency boundary.

### 8.1 Aggregate Ownership Rules

- One bounded context owns the aggregate.
- One service is authoritative for current state.
- Other services use REST, events, or replicated read models.
- Aggregate invariants execute inside the owning context.
- Cross-aggregate workflows do not bypass aggregate commands.
- External systems do not write aggregate tables directly.

### 8.2 Insurance Aggregate Examples

| Aggregate | Owning Context |
|---|---|
| Proposal | Proposal Context |
| Policy | Policy Context |
| Endorsement | Endorsement Context |
| Claim | Claims Context |
| Billing Account or Billing Obligation | Billing Context |
| Collection Case | Collections Context |
| Renewal Case | Renewal Context |
| Cancellation Request | Cancellation Context |

### 8.3 Aggregate Boundary Example

```mermaid
classDiagram
    class Policy {
        +PolicyId id
        +PolicyStatus status
        +PolicyVersion currentVersion
        +issue()
        +activateVersion()
        +cancel()
    }

    class PolicyVersion {
        +PolicyVersionId id
        +Instant effectiveFrom
        +Instant effectiveTo
        +CoverageSnapshot coverages
        +PremiumSnapshot premium
    }

    class Endorsement {
        +EndorsementId id
        +EndorsementStatus status
        +Instant requestedEffectiveDate
        +request()
        +approve()
        +complete()
        +reject()
    }

    class BillingAdjustment {
        +AdjustmentId id
        +Money amount
        +AdjustmentStatus status
        +apply()
        +reverse()
    }

    Policy "1" --> "1..*" PolicyVersion
    Endorsement ..> Policy : references
    Endorsement ..> BillingAdjustment : coordinates
```

The diagram shows references and coordination, not shared aggregate ownership.

---

# Part III — Design-Time and Runtime Boundaries

---

## 9. Product Studio Boundary

Product Studio is a design-time application.

### 9.1 Product Studio Owns

- authoring experience;
- draft editing;
- validation display;
- version comparison;
- comments;
- review;
- approval interaction;
- publication requests;
- promotion requests;
- preview configuration;
- dependency visualization.

### 9.2 Product Studio Does Not Own

- production rule execution;
- production workflow execution;
- production decision execution;
- domain transactions;
- policy issuance;
- endorsement completion;
- integration-side effects;
- authoritative metadata runtime resolution.

### 9.3 Studio Interaction Model

```mermaid
sequenceDiagram
    autonumber
    actor Designer
    participant Studio as Product Studio
    participant DraftStore as Studio Draft Workspace / Draft Store
    participant Metadata as Metadata Runtime
    participant Validator as Validation Runtime
    participant Preview as Sandbox Runtime
    participant Publisher as Publication Capability

    Designer->>Studio: Edit artifact draft
    Studio->>DraftStore: Save draft
    Studio->>Validator: Validate artifact
    Validator-->>Studio: Validation result
    Designer->>Studio: Request preview
    Studio->>Preview: Execute sandbox preview
    Preview-->>Studio: Preview result and trace
    Designer->>Studio: Submit for publication
    Studio->>Publisher: Publish approved version
    Publisher->>Metadata: Store immutable package
```

Drafts are owned by Product Studio; Metadata Runtime never stores drafts. See ADR-020, ADR-006.

---

## 10. Runtime Engine Boundary

Runtime engines execute generic artifact types.

### 10.1 Runtime Engine Owns

- artifact loading;
- artifact compatibility validation;
- execution;
- resource limits;
- execution trace;
- runtime cache;
- deterministic result;
- engine-specific telemetry.

### 10.2 Runtime Engine Does Not Own

- business aggregate;
- domain state transition;
- domain persistence;
- domain outcome;
- tenant-specific code branches;
- design-time editing.

### 10.3 Example: Rule Engine Boundary

The Rule Engine may return:

- validation failures;
- calculated values;
- reason codes;
- routing intents;
- workflow trigger intents.

The Rule Engine shall not:

- issue a policy;
- approve a claim;
- apply a payment;
- complete an endorsement;
- write to a domain database.

---

# Part IV — Metadata Boundary

---

## 11. Generic Metadata and Domain Metadata

The Metadata Platform governs artifacts.

Domains own the meaning of domain-specific artifacts.

### 11.1 Generic Metadata

Examples:

- form;
- field;
- rule;
- workflow;
- decision;
- expression;
- mapping;
- notification;
- document template;
- report;
- dashboard;
- lookup.

### 11.2 Domain Metadata

Examples for insurance:

- insurance product;
- coverage definition;
- commitment definition;
- underwriting question set;
- insurance document package;
- endorsement type configuration.

### 11.3 Ownership Split

| Responsibility | Metadata Platform | Domain |
|---|---|---|
| Artifact ID | Owns |
| Versioning | Owns |
| Lifecycle | Owns |
| Publication | Owns |
| Activation | Owns |
| Dependency graph | Owns |
| Schema registration | Governs |
| Domain schema semantics | Domain owns |
| Domain validation | Domain owns |
| Runtime interpretation | Domain or domain runtime provider |
| Business invariant | Domain owns |

### 11.4 Domain Metadata Registration

A domain may register a new metadata artifact type only when it provides:

- schema;
- artifact owner;
- validation rules;
- runtime provider;
- compatibility policy;
- tenant rules;
- security classification;
- migration strategy;
- design-time plugin;
- test model.

---

## 12. Product Definition Boundary

The term “product” requires careful separation.

### 12.1 Platform Product Metadata

The platform may provide generic product-version governance:

- identity;
- version;
- lifecycle;
- dependency;
- effective date;
- publication;
- activation.

### 12.2 Insurance Product Meaning

Insurance Core owns:

- coverage meaning;
- commitment meaning;
- insurance eligibility;
- policy mapping;
- premium behavior;
- underwriting interpretation;
- endorsement compatibility.

### 12.3 Future Domain Product Meaning

A banking “product” may mean:

- account package;
- deposit product;
- lending product;
- card product.

A healthcare “product” may not use the same concept.

Therefore, the platform shall not force all domains into an insurance-shaped product model.

---

# Part V — Workflow and Domain Process Boundaries

---

## 13. Workflow Engine Boundary

Temporal provides durable workflow execution.

### 13.1 Workflow Engine Owns

- workflow history;
- task scheduling;
- timers;
- retries;
- signals;
- worker dispatch;
- workflow visibility;
- workflow execution state;
- cancellation;
- compensation coordination.

### 13.2 Workflow Engine Does Not Own

- policy state;
- endorsement state;
- billing state;
- claim state;
- domain approval authority;
- domain data.

### 13.3 Endorsement Boundary Example

```mermaid
sequenceDiagram
    autonumber
    participant Channel
    participant Endorsement as Endorsement Service
    participant Temporal
    participant Policy as Policy Service
    participant Rule as Rule Engine
    participant Decision as Decision Engine
    participant Billing as Billing Service
    participant Document as Document Service
    participant Notification as Notification Service

    Channel->>Endorsement: Submit endorsement
    Endorsement->>Endorsement: Validate and persist request
    Endorsement->>Temporal: Start workflow

    Temporal->>Policy: Load policy context
    Policy-->>Temporal: Policy snapshot reference

    Temporal->>Rule: Evaluate eligibility
    Rule-->>Temporal: Rule result

    Temporal->>Decision: Determine approval path
    Decision-->>Temporal: Approval requirement

    Temporal->>Endorsement: Persist approved impact
    Endorsement-->>Temporal: Impact reference

    Temporal->>Billing: Apply adjustment
    Billing-->>Temporal: Adjustment reference

    Temporal->>Policy: Activate new policy version
    Policy-->>Temporal: Policy version reference

    Temporal->>Document: Render documents
    Document-->>Temporal: Document references

    Temporal->>Notification: Notify parties
    Notification-->>Temporal: Delivery reference

    Temporal->>Endorsement: Complete endorsement
```

Every business effect occurs through the authoritative service.

---

## 14. Human Task Boundary

The Workflow Engine may coordinate human tasks.

The domain determines:

- who is eligible to approve;
- what approval means;
- which evidence is required;
- whether rejection is final;
- which invariant applies after approval.

The Workflow Engine provides:

- assignment;
- due date;
- escalation;
- signal;
- task status;
- audit linkage.

---

# Part VI — Integration Boundary

---

## 15. Integration Hub Boundary

Integration Hub owns technical integration concerns.

### 15.1 Integration Hub Owns

- connector lifecycle;
- protocol adaptation;
- routing;
- mapping;
- transformation;
- retry;
- timeout;
- circuit breaker;
- dead-letter handling;
- external credential references;
- partner monitoring;
- replay;
- integration telemetry.

### 15.2 Integration Hub Does Not Own

- underwriting decisions;
- policy validation;
- claim approval;
- billing rules;
- endorsement completion;
- domain lifecycle.

### 15.3 Integration Boundary Diagram

```mermaid
flowchart LR
    External["External System"]
    Connector["Connector Adapter"]
    Mapping["Mapping Runtime"]
    Hub["Integration Hub"]
    DomainAPI["Domain REST API"]
    Domain["Domain Service"]
    Kafka["Kafka Event Backbone"]

    External --> Connector
    Connector --> Mapping
    Mapping --> Hub
    Hub --> DomainAPI
    DomainAPI --> Domain
    Domain --> Kafka
    Kafka --> Hub
```

### 15.4 Mapping Ownership

Mapping ownership shall be explicit.

- Integration team owns technical mapping execution.
- Domain team owns meaning of domain fields.
- External partner owns source contract.
- Architecture governance owns canonical-model policy.

---

## 16. External System Boundary

External systems shall be isolated through anti-corruption layers.

### 16.1 Anti-Corruption Responsibilities

- translate external terminology;
- normalize external errors;
- map external identifiers;
- validate external payloads;
- prevent vendor models from leaking into domain models;
- isolate protocol differences;
- protect domain services from vendor changes.

### 16.2 Prohibited Practices

- Persisting external payloads as domain entities.
- Using external status codes as domain states without translation.
- Embedding vendor SDK objects in domain code.
- Allowing external systems to write service databases directly.

---

# Part VII — Identity and Business Party Boundaries

---

## 17. Identity Platform Boundary

The Identity Platform owns security principals.

### 17.1 Identity Platform Owns

- authentication;
- credentials;
- sessions;
- service accounts;
- workload identities;
- roles;
- permissions;
- organizations;
- groups;
- teams;
- federation;
- multi-factor authentication.

### 17.2 Domain Party Boundary

Domains own business persons and organizations as domain entities.

Examples:

- policyholder;
- claimant;
- beneficiary;
- patient;
- citizen;
- supplier;
- account holder.

### 17.3 Linking Model

```mermaid
classDiagram
    class IdentityUser {
        +IdentityId id
        +String subject
        +IdentityStatus status
    }

    class BusinessPerson {
        +PersonId id
        +PersonStatus status
        +String domainType
    }

    class IdentityPersonLink {
        +LinkId id
        +IdentityId identityId
        +PersonId personId
        +String relationship
        +Instant effectiveFrom
        +Instant effectiveTo
    }

    IdentityUser "1" --> "0..*" IdentityPersonLink
    BusinessPerson "1" --> "0..*" IdentityPersonLink
```

### 17.4 Prohibited Practices

- Using Identity User as policyholder record.
- Storing authentication credentials in domain services.
- Assuming every business person has a login.
- Assuming every service account represents a business person.

---

# Part VIII — Tenant and Organization Boundaries

---

## 18. Tenant Boundary

A tenant is a platform isolation boundary.

An organization is a business or administrative structure inside or associated with a tenant.

### 18.1 Tenant Owns

- isolation scope;
- configuration scope;
- metadata overlay scope;
- feature entitlement;
- quotas;
- branding;
- tenant lifecycle;
- tenant administration boundary.

### 18.2 Organization Owns

- business hierarchy;
- departments;
- branches;
- teams;
- membership;
- delegation.

### 18.3 Tenant Is Not Organization

One tenant may contain many organizations.

One organization does not automatically define a separate tenant.

### 18.4 Tenant Context Boundary

Tenant context shall propagate through:

- REST calls;
- Kafka events;
- Temporal workflows;
- activities;
- caches;
- search;
- files;
- documents;
- reports;
- audit;
- telemetry.

---

# Part IX — Data Boundary

---

## 19. Service-Owned Data

Every service owns its operational data.

### 19.1 Ownership Includes

- schema;
- migrations;
- credentials;
- data quality;
- access control;
- retention;
- backup;
- recovery;
- API exposure;
- event publication;
- analytical export.

### 19.2 Shared Infrastructure Is Not Shared Ownership

Multiple services may use the same PostgreSQL cluster.

They shall still have:

- separate logical ownership;
- separate credentials;
- separate migrations;
- access restrictions;
- independent schemas or databases where appropriate.

### 19.3 Prohibited Practices

- Cross-service table joins.
- Shared write access.
- Cross-service triggers.
- Shared ORM entities.
- Reporting directly from all operational schemas.

---

## 20. Read Model Boundary

A service may maintain a read model derived from another service’s events.

The read model:

- is not authoritative;
- may be eventually consistent;
- must record source version or event position;
- must support rebuild;
- must enforce tenant scope;
- must not be used to bypass the owner for commands.

---

## 21. Reporting Boundary

The Reporting Service may consume:

- events;
- approved data products;
- replicated datasets;
- service-provided reporting APIs.

The Reporting Service shall not:

- update domain data;
- become the hidden integration layer;
- define domain invariants;
- query all service databases with unrestricted credentials.

---

# Part X — Shared Concepts and Shared Libraries

---

## 22. Shared Concept Policy

Some concepts appear across domains.

Examples:

- money;
- date range;
- address;
- identifier;
- document reference;
- person reference;
- tenant reference.

The existence of similar names does not mean the concepts have identical semantics.

### 22.1 Shared Value Object Criteria

A value object may be shared only when:

- semantics are identical;
- validation is identical;
- lifecycle is identical;
- change ownership is clear;
- compatibility is governed.

### 22.2 Shared Kernel Restriction

A shared kernel between bounded contexts is strongly discouraged.

If used, it requires:

- joint ownership;
- synchronized release;
- explicit compatibility;
- small scope;
- ADR approval.

### 22.3 Preferred Alternatives

- published language;
- REST contract;
- event contract;
- mapping;
- local value objects with translation.

---

## 23. Shared Library Boundary

Shared libraries may provide:

- logging integration;
- tracing integration;
- security context parsing;
- tenant context;
- error model;
- test utilities;
- OpenAPI conventions;
- outbox support;
- idempotency support.

Shared libraries shall not provide:

- domain entities;
- domain repositories;
- domain business logic;
- mutable shared state;
- hidden service calls.

---

# Part XI — Platform Extraction and Domain Promotion

---

## 24. Promoting a Domain Capability to the Platform

A domain capability may become a platform capability only after evidence of reuse.

### 24.1 Promotion Criteria

1. At least two domains need the capability.
2. Semantics can be generalized safely.
3. Domain invariants remain outside the platform.
4. Stable contracts can be defined.
5. Independent ownership is available.
6. Migration is feasible.
7. Operational support is funded.
8. Compatibility is defined.
9. Tenant behavior is understood.
10. Security implications are reviewed.

### 24.2 Promotion Process

```mermaid
flowchart LR
    DomainNeed["Domain Capability"]
    Evidence["Cross-Domain Evidence"]
    Analysis["Semantic Analysis"]
    Boundary["Define Generic Boundary"]
    ADR["Architecture Decision Record"]
    Extract["Extract Platform Capability"]
    Migrate["Migrate Domain Consumers"]
    Govern["Platform Governance"]

    DomainNeed --> Evidence --> Analysis --> Boundary --> ADR --> Extract --> Migrate --> Govern
```

### 24.3 Anti-Pattern

Prematurely generalizing a capability based on hypothetical reuse is prohibited.

---

## 25. Keeping a Capability in the Domain

A capability shall remain domain-owned when:

- business meaning dominates;
- invariants are domain-specific;
- regulatory interpretation is domain-specific;
- aggregate ownership is required;
- reuse evidence is weak;
- generalization would create an abstract universal model;
- domain release cadence differs materially.

---

# Part XII — New Domain Onboarding Boundary

---

## 26. Domain Onboarding Model

A new domain shall add capabilities without changing the platform kernel.

### 26.1 New Domain Provides

- domain vision;
- ubiquitous language;
- subdomain map;
- bounded contexts;
- aggregates;
- domain services;
- domain data stores;
- domain REST APIs;
- domain events;
- domain metadata schemas;
- runtime providers where required;
- domain user experiences;
- domain integrations;
- regulatory controls;
- operational ownership.

### 26.2 New Domain Reuses

- Identity Platform;
- Tenant Management;
- Metadata Platform;
- Rule Engine;
- Decision Engine;
- Expression Engine;
- Workflow Engine;
- Notification Service;
- Document Service;
- File Service;
- Audit Service;
- Search Service;
- Reporting Service;
- Integration Hub;
- Kafka;
- Docker Compose conventions;
- observability conventions.

### 26.3 Domain Onboarding Test

A domain is successfully onboarded when:

- no platform kernel change is required;
- no domain data is stored in generic platform tables;
- platform APIs are sufficient or extended generically;
- domain metadata is registered through approved extension points;
- tenant and security models are preserved;
- domain services remain authoritative.

---

## 27. Second-Domain Validation

The architecture shall eventually be validated through a second domain.

The second domain shall be chosen to test:

- different aggregate types;
- different workflow patterns;
- different metadata needs;
- different regulatory constraints;
- different integration patterns;
- different tenant models.

The second-domain implementation is a major architecture fitness test.

---

# Part XIII — Boundary Matrices

---

## 28. Platform and Insurance Responsibility Matrix

| Capability | Platform | Insurance Domain |
|---|---|---|
| Artifact lifecycle | Owns | Uses |
| Rule execution | Owns | Owns rule content and meaning |
| Decision execution | Owns | Owns decision content and meaning |
| Workflow durability | Owns | Owns process meaning and state transitions |
| Notification delivery | Owns | Owns business trigger and content requirements |
| Document rendering | Owns | Owns insurance document content |
| File storage | Owns | Owns business association |
| Identity principal | Owns | Links to business party |
| Policy state | Does not own | Owns |
| Endorsement state | Does not own | Owns |
| Premium semantics | Does not own | Owns |
| Billing adjustment | Does not own | Owns |
| Connector execution | Owns | Owns business use and mapping semantics |
| Audit infrastructure | Owns | Emits domain audit evidence |
| Search engine | Owns | Defines authorized domain indexing |
| Reporting engine | Owns | Defines insurance report meaning |

---

## 29. Endorsement Responsibility Matrix

| Responsibility | Endorsement Service | Policy Service | Billing Service | Temporal Workflow | Platform Engines |
|---|---|---|---|---|---|
| Endorsement request | Owns | No | No | References | No |
| Policy state | References | Owns | No | References | No |
| Eligibility rule execution | Requests | Provides context | No | Coordinates | Rule Engine executes |
| Approval decision | Owns outcome | May provide context | No | Coordinates | Decision Engine executes |
| Billing adjustment | References | No | Owns | Coordinates | No |
| New policy version | Requests | Owns | No | Coordinates | No |
| Document rendering | Requests | Provides data | Provides data | Coordinates | Document Service executes |
| Notification | Defines trigger | Provides context | Provides context | Coordinates | Notification Service executes |
| Workflow history | References | References | References | Owns | No |
| Audit | Emits | Emits | Emits | Emits orchestration evidence | Audit Service stores |

---

## 30. Boundary Violation Examples

| Violation | Why It Is Wrong | Correct Approach |
|---|---|---|
| Rule Engine writes policy table | Generic engine owns domain effect | Return result to Policy Service |
| Workflow stores policy as authoritative state | Workflow owns domain aggregate | Store policy in Policy Service |
| Product Studio calls billing provider | Design-time causes production side effect | Use sandbox or Integration Runtime |
| Integration Hub approves endorsement | Integration owns business decision | Call Endorsement Service |
| Identity User used as claimant record | Security principal merged with domain party | Explicit identity-person link |
| Reporting joins all operational databases | Breaks ownership and operability | Use data products or read models |
| Tenant logic hardcoded in Policy Service | Creates source-code customization | Use metadata, configuration, or extension |
| External payload persisted directly | Vendor model leaks into domain | Translate through anti-corruption layer |

---

# Part XIV — Boundary Enforcement

---

## 31. Architecture Review Controls

Every design review shall verify:

- bounded context;
- capability classification;
- data ownership;
- API ownership;
- event ownership;
- metadata ownership;
- runtime ownership;
- tenant boundary;
- security boundary;
- workflow boundary;
- integration boundary;
- reporting boundary.

---

## 32. Code-Level Enforcement

Automated controls should include:

- package dependency tests;
- no domain dependency from platform modules;
- no platform persistence dependency from domain modules;
- no cross-service database credentials;
- no direct database access from workflow code;
- no external SDK dependency in domain layer;
- no frontend domain state mutation;
- no shared domain entity library.

---

## 33. Contract-Level Enforcement

Contracts shall include:

- owner;
- version;
- tenant behavior;
- authorization;
- error model;
- idempotency;
- compatibility;
- deprecation.

---

## 34. Data-Level Enforcement

Controls shall include:

- separate credentials;
- schema isolation;
- migration ownership;
- row-level tenant controls where applicable;
- access logging;
- analytical access restrictions.

---

## 35. Runtime Enforcement

Controls shall include:

- service identity;
- authorization;
- tenant context;
- correlation;
- exact artifact version;
- workflow idempotency;
- event schema validation;
- retry limits;
- audit.

---

# Part XV — Advantages

---

## 36. Advantages

### 36.1 Domain Independence

Future domains can be added without changing the platform kernel.

### 36.2 Clear Ownership

Teams know who owns business meaning, execution, data, and operations.

### 36.3 Reduced Duplication

Generic capabilities are reused.

### 36.4 Safer Change

Boundary contracts isolate change.

### 36.5 Better Auditability

Business and platform evidence remain linked but owned correctly.

### 36.6 Better Extensibility

Domain-specific behavior is added through explicit extensions.

### 36.7 Better Operational Support

Incidents can be routed to the correct owner.

---

# Part XVI — Limitations and Trade-Offs

---

## 37. Limitations

### 37.1 More Explicit Translation

Strong boundaries require mapping between contexts.

### 37.2 Eventual Consistency

Independent ownership may create temporary inconsistency across services.

### 37.3 Governance Overhead

Capability classification and ownership reviews require time.

### 37.4 Duplicate Local Concepts

Different contexts may intentionally maintain similar local models.

### 37.5 Platform Extraction Delay

A capability may remain domain-owned until reuse evidence exists.

---

## 38. Trade-Offs

| Trade-Off | Benefit | Cost |
|---|---|---|
| Independent data ownership | Autonomy | Integration complexity |
| Anti-corruption layers | Domain protection | Mapping effort |
| Domain-local models | Semantic clarity | Duplication |
| Generic platform services | Reuse | Governance |
| Durable workflow coordination | Reliability | Operational complexity |
| Metadata extension | Configurability | Schema governance |

---

# Part XVII — Risks

---

## 39. Boundary Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| BND-001 | Insurance semantics leak into platform | Future domain redesign | Boundary review |
| BND-002 | Domain teams duplicate platform services | Cost and inconsistency | Adoption governance |
| BND-003 | Platform team owns domain decisions | Business bottleneck | Domain authority model |
| BND-004 | Workflow owns domain state | Hidden coupling | Domain commands |
| BND-005 | Integration Hub owns business logic | Centralized domain leakage | Anti-corruption boundaries |
| BND-006 | Shared database emerges | Tight coupling | Credentials and schema isolation |
| BND-007 | Shared libraries contain domain models | Release coupling | Library policy |
| BND-008 | Metadata becomes universal domain model | Semantic erosion | Domain schemas |
| BND-009 | Tenant treated as organization | Isolation failure | Explicit models |
| BND-010 | External models leak into domain | Vendor lock-in | Adapters and mapping |

---

# Part XVIII — Future Extensions

---

## 40. Future Extensions

Future revisions may add:

- detailed context maps;
- service-to-capability mappings;
- team topology mappings;
- second-domain examples;
- canonical-model governance;
- shared-value-object catalogue;
- domain-extension SDK;
- marketplace boundary rules;
- regional-domain boundaries;
- data-product boundaries;
- AI-agent boundary patterns.

---

## 41. Open Questions

1. Which insurance capabilities are separate bounded contexts in the first release?
2. Which platform capabilities begin as modules rather than services?
3. Which product metadata concepts are generic versus insurance-specific?
4. Which party concepts are shared references versus domain-owned entities?
5. Which common value objects are safe to share?
6. Which domain metadata types require runtime providers?
7. Which context owns product-to-policy interpretation?
8. Which context owns premium calculation?
9. Which context owns underwriting decisions?
10. Which integration mappings are owned by domain teams versus integration teams?
11. Which reporting data products are required first?
12. Which domain will validate the second-domain onboarding model?
13. What evidence is required before promoting a capability to the platform?
14. Which boundary rules shall be automated first?
15. Which team approves shared-kernel exceptions?

---

## 42. References

### 42.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- `08-design-time-runtime-separation.md`
- `09-metadata-driven-platform-principles.md`
- `10-multi-tenancy-principles.md`
- `17-governance-model.md`

### 42.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Team Topologies by Matthew Skelton and Manuel Pais
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Software Architecture: The Hard Parts by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani
- Clean Architecture by Robert C. Martin
- ISO/IEC/IEEE 42010 architecture-description principles
- OpenAPI Specification
- AsyncAPI Specification
- Temporal durable-execution principles

---

## 43. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- platform kernel boundaries are accepted;
- domain-service criteria are accepted;
- metadata ownership split is accepted;
- workflow and domain-state separation is accepted;
- Integration Hub boundaries are accepted;
- Identity User and Business Person separation is accepted;
- tenant and organization separation is accepted;
- service-owned data is accepted;
- shared-library rules are accepted;
- domain onboarding criteria are accepted.

This document may move from `Review` to `Approved` when:

- initial insurance bounded contexts are identified;
- ownership is assigned;
- context maps are produced;
- shared-value-object policy is approved;
- boundary fitness functions are selected;
- second-domain validation criteria are approved;
- unresolved boundary decisions are recorded as ADRs.
