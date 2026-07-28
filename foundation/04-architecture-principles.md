# Architecture Principles
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the mandatory architecture principles for the Metadata-Driven Enterprise Digital Platform.

The principles establish the decision rules that govern:

- platform design;
- domain design;
- service decomposition;
- metadata architecture;
- integration architecture;
- security;
- data ownership;
- multi-tenancy;
- deployment;
- observability;
- extensibility;
- low-code capabilities;
- artificial intelligence integration;
- workflow orchestration;
- long-term technology evolution.

These principles are not aspirations. They are architecture constraints.

Every significant design decision, service architecture, API contract, event contract, metadata schema, deployment model, and extension mechanism shall be evaluated against them.

A deviation from a mandatory principle requires:

1. an explicit Architecture Decision Record;
2. a documented business or technical reason;
3. a risk assessment;
4. a mitigation plan;
5. an approval from architecture governance;
6. a defined review or expiration condition.

---

## 2. Relationship to Other Foundation Documents

This document is governed by:

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)

The master prompt defines the documentation and architecture contract.

The platform vision defines the target state.

The business context defines the enterprise forces and outcomes that justify the architecture.

This document translates those sources into enforceable principles.

Later foundation and architecture documents shall refine these principles without weakening them.

---

## 3. Normative Interpretation

The terms **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **MAY**, and **OPTIONAL** are normative.

| Term | Meaning |
|---|---|
| MUST / SHALL | Mandatory requirement |
| MUST NOT / SHALL NOT | Prohibited practice |
| SHOULD | Expected default; deviation requires documented justification |
| SHOULD NOT | Discouraged practice |
| MAY | Permitted option |
| OPTIONAL | Non-mandatory capability |

---

## 4. Principle Model

Each principle is documented with:

- identifier;
- statement;
- rationale;
- implications;
- required practices;
- prohibited practices;
- verification criteria;
- exceptions.

Principles are grouped into the following categories:

1. enterprise and platform principles;
2. domain-driven design principles;
3. metadata principles;
4. design-time and runtime principles;
5. integration and communication principles;
6. data principles;
7. security and tenancy principles;
8. workflow and automation principles;
9. deployment and operations principles;
10. extensibility, low-code, and AI principles;
11. governance and evolution principles.

---

## 5. Principle Hierarchy

```mermaid
flowchart TB
    Vision["Platform Vision"]
    Business["Business Context"]
    Principles["Architecture Principles"]
    ADR["Architecture Decision Records"]
    Designs["Service and Solution Designs"]
    Implementation["Implementation and Deployment"]
    Evidence["Tests, Metrics and Operational Evidence"]

    Vision --> Principles
    Business --> Principles
    Principles --> ADR
    ADR --> Designs
    Principles --> Designs
    Designs --> Implementation
    Implementation --> Evidence
    Evidence --> Principles
```

The hierarchy establishes that:

- principles guide decisions;
- ADRs explain important applications or exceptions;
- designs implement decisions;
- tests and operational evidence validate the architecture;
- evidence may trigger principle review.

---

# Part I — Enterprise and Platform Principles

---

## 6. PRINCIPLE-PLATFORM-001 — The Platform Shall Remain Domain-Neutral

### Statement

The platform kernel MUST remain independent of insurance and every other business domain.

New domains SHALL be introduced through domain services, domain metadata, domain user experiences, domain integrations, and governed extension points.

### Rationale

The strategic value of the platform depends on reuse across multiple domains.

If insurance terminology, data structures, rules, or lifecycle assumptions are embedded in generic platform services, future domains will require modification of the platform kernel.

That would convert the platform into an insurance framework rather than an enterprise platform.

### Implications

- Platform APIs use domain-neutral terminology.
- Platform databases do not store domain aggregates as native platform concepts.
- Platform events describe platform facts.
- Platform services execute generic capabilities.
- Domains interpret platform capabilities within domain meaning.
- Domain-specific metadata types may be registered through governed extensions.
- Domain teams remain accountable for business outcomes.

### Required Practices

- Every new capability shall be classified as platform or domain.
- Cross-domain evidence shall be required before extracting a domain capability into the platform.
- Platform service contracts shall avoid domain-specific fields unless carried as opaque context.
- Domain adapters shall translate between platform contracts and domain models.

### Prohibited Practices

- Naming a generic platform entity `Policy`, `Claim`, `Coverage`, or `Premium`.
- Adding insurance logic to the Rule Engine.
- Adding endorsement state to the Workflow Engine database as authoritative domain data.
- Using insurance product metadata as the universal platform product model.

### Verification

An architecture review shall be able to answer:

- Can a banking or healthcare domain consume this capability without adopting insurance terminology?
- Does the service own business meaning or only execution capability?
- Would adding a new domain require code changes to the platform kernel?

### Exceptions

No exception is allowed without an approved ADR and explicit evidence that the concept is truly cross-domain.

---

## 7. PRINCIPLE-PLATFORM-002 — Generic Capabilities Shall Be Implemented Once

### Statement

Reusable capabilities that are demonstrably cross-domain SHALL be implemented as platform services or platform modules and SHALL NOT be reimplemented independently inside domain services.

### Rationale

Repeated implementation increases:

- maintenance cost;
- security risk;
- operational diversity;
- inconsistent behavior;
- duplicated testing;
- vendor dependence.

### Implications

Capabilities such as identity, workflow execution, rule execution, notifications, documents, files, audit, search, configuration, and integration are platform candidates.

### Required Practices

- Platform capabilities shall expose stable contracts.
- Platform teams shall provide onboarding documentation.
- Domain teams shall use platform capabilities unless an approved exception exists.
- Platform service quality must be sufficient to justify adoption.

### Prohibited Practices

- A domain-specific notification subsystem when the platform Notification Service meets the requirement.
- A private file repository embedded in a domain service.
- A hidden workflow scheduler inside a domain service for long-running processes.

### Verification

Architecture governance shall review duplicated capability proposals before implementation.

---

## 8. PRINCIPLE-PLATFORM-003 — Platform Services Shall Be Managed as Products

### Statement

Every platform service SHALL have explicit ownership, lifecycle, roadmap, service objectives, documentation, compatibility policy, and support responsibility.

### Rationale

A shared service without product ownership becomes an unmanaged dependency.

### Implications

Each platform service shall have:

- product owner;
- engineering owner;
- operational owner;
- support model;
- API and event catalogue;
- release notes;
- deprecation policy;
- usage metrics.

### Prohibited Practices

- Creating a shared service with no accountable team.
- Treating shared code as a platform capability without operational ownership.
- Publishing an internal API with no compatibility commitment.

---

## 9. PRINCIPLE-PLATFORM-004 — Long-Term Maintainability Shall Override Local Convenience

### Statement

Architectural decisions SHALL prioritize ten-year maintainability over short-term implementation convenience.

### Rationale

Local shortcuts often create long-lived coupling and expensive migration.

### Implications

Teams shall prefer:

- explicit contracts;
- clear ownership;
- versioning;
- deterministic behavior;
- independent data ownership;
- observable execution;
- controlled extensions.

### Prohibited Practices

- Direct database access across services.
- Unversioned metadata.
- Business logic in controllers.
- Hardcoded tenant branches.
- Undocumented event contracts.
- Shared mutable models across bounded contexts.

---

## 10. PRINCIPLE-PLATFORM-005 — The Platform Shall Evolve Incrementally

### Statement

The architecture SHALL support incremental delivery and SHALL NOT require the entire target platform to be implemented before business value is delivered.

### Rationale

Large platform programs fail when they attempt to build every abstraction before validating real use cases.

### Implications

- Insurance is the first validating domain.
- Endorsement is the first durable workflow.
- Product Studio and Integration Hub may progress in parallel.
- Service decomposition may begin modularly where operational independence is not yet justified.
- Future extraction shall remain possible through clean boundaries.

### Required Practices

- Each phase shall deliver usable capability.
- Platform abstractions shall be validated against real domain requirements.
- Premature service extraction shall be avoided.

---

# Part II — Domain-Driven Design Principles

---

## 11. PRINCIPLE-DDD-001 — Bounded Contexts Shall Define Ownership

### Statement

Every domain service and platform service SHALL belong to a clearly defined bounded context.

### Rationale

Bounded contexts prevent ambiguous ownership and semantic coupling.

### Required Definition

Each bounded context shall define:

- purpose;
- language;
- responsibilities;
- non-responsibilities;
- aggregates;
- commands;
- queries;
- events;
- invariants;
- data ownership;
- external relationships;
- tenant behavior;
- operational ownership.

### Prohibited Practices

- Creating services around technical layers alone.
- Sharing domain entities across contexts.
- Using one universal model for all domains.
- Allowing multiple services to be authoritative for the same aggregate.

---

## 12. PRINCIPLE-DDD-002 — Domain Invariants Shall Be Enforced by Domain Services

### Statement

Business invariants SHALL be enforced by the service that owns the relevant aggregate.

### Rationale

Rules, workflows, user interfaces, and integrations may coordinate or propose actions, but they must not become the final authority over domain correctness.

### Implications

- The Policy Service validates policy changes.
- The Endorsement Service validates endorsement state.
- The Billing Service validates billing changes.
- The Workflow Engine coordinates but does not bypass domain commands.
- The Rule Engine evaluates configurable logic but does not directly persist domain state.

### Prohibited Practices

- A workflow writing directly to a policy table.
- A frontend marking an endorsement complete.
- Integration Hub applying insurance state changes without calling the domain owner.

---

## 13. PRINCIPLE-DDD-003 — Aggregates Shall Be Transactional Consistency Boundaries

### Statement

Aggregates SHALL define the scope of immediate consistency.

Cross-aggregate coordination SHOULD use application services, events, or durable workflows.

### Rationale

Large transactions across multiple services create coupling and reduce resilience.

### Implications

- Transactions remain local to service-owned stores.
- Cross-service changes use durable coordination.
- Compensating actions may be required.
- Eventual consistency shall be explicit.

---

## 14. PRINCIPLE-DDD-004 — Context Relationships Shall Be Explicit

### Statement

Relationships between bounded contexts SHALL be documented through context maps.

### Supported Relationship Types

- customer-supplier;
- conformist;
- anti-corruption layer;
- published language;
- open host service;
- shared kernel only by approved exception;
- separate ways.

### Prohibited Practices

- Implicit model sharing.
- Vendor payloads leaking directly into domain models.
- Unowned translation logic.

---

## 15. PRINCIPLE-DDD-005 — Domain Events and Integration Events Shall Be Distinct

### Statement

Domain events describe facts inside a bounded context.

Integration events are stable external contracts intended for other contexts.

### Rationale

Internal domain evolution should not automatically break external consumers.

### Implications

- Domain events may be translated to integration events.
- Integration events require compatibility governance.
- Not every domain event shall be published externally.
- Event ownership remains with the producing context.

---

# Part III — Metadata Principles

---

## 16. PRINCIPLE-METADATA-001 — Configurable Behavior Shall Be Represented as Governed Metadata

### Statement

Behavior that is expected to vary by product, tenant, jurisdiction, channel, or effective date SHOULD be represented as metadata when metadata provides a safer and more maintainable mechanism than code.

### Suitable Metadata Examples

- forms;
- fields;
- validation;
- decisions;
- workflows;
- mappings;
- documents;
- notifications;
- reports;
- dashboards;
- reference data.

### Unsuitable Metadata Examples

- core aggregate invariants;
- unrestricted scripts;
- low-level persistence logic;
- complex algorithms with no business-authoring need;
- arbitrary infrastructure behavior.

### Verification

Each metadata proposal shall answer:

- Who owns the artifact?
- Why must it vary?
- Who authors it?
- How is it tested?
- How is it versioned?
- How is it executed?
- How is it rolled back?

---

## 17. PRINCIPLE-METADATA-002 — Published Metadata Shall Be Immutable

### Statement

Published metadata versions MUST be immutable.

Corrections SHALL create a new version.

### Rationale

Historical execution must be reproducible.

### Implications

- Runtime instances retain exact version references.
- Content hashes verify integrity.
- Audit evidence references immutable versions.
- Rollback means activating a prior version, not editing history.

### Prohibited Practices

- Editing a production rule in place.
- Changing a published workflow definition.
- Replacing a document template without version change.

---

## 18. PRINCIPLE-METADATA-003 — Metadata Resolution Shall Be Deterministic

### Statement

Runtime metadata resolution SHALL produce one deterministic artifact version.

### Resolution Dimensions

May include:

- tenant;
- domain;
- namespace;
- artifact identifier;
- product version;
- effective date;
- locale;
- channel;
- environment;
- overlay;
- activation policy.

### Prohibited Practices

- Undefined use of “latest”.
- Non-deterministic tenant override precedence.
- Runtime fallback to draft metadata.

---

## 19. PRINCIPLE-METADATA-004 — Metadata Dependencies Shall Be Explicit

### Statement

Artifact dependencies SHALL be declared and governed.

### Rationale

Implicit references make impact analysis, publication, and migration unsafe.

### Required Capabilities

- dependency graph;
- compatibility checking;
- publication ordering;
- deletion protection;
- impact analysis;
- environment promotion validation.

---

## 20. PRINCIPLE-METADATA-005 — Metadata Is Governed Software

### Statement

Executable metadata SHALL follow controls equivalent to software delivery.

### Required Controls

- version control;
- validation;
- testing;
- review;
- approval;
- publication;
- promotion;
- observability;
- rollback;
- retirement;
- audit.

### Prohibited Practices

- Direct production edits.
- Unreviewed tenant changes.
- Metadata execution without traceability.

---

# Part IV — Design-Time and Runtime Principles

---

## 21. PRINCIPLE-RUNTIME-001 — Design-Time and Runtime Shall Be Separated

### Statement

Design-time applications author metadata.

Runtime services execute metadata.

The two responsibilities SHALL remain separate.

### Rationale

Separation prevents preview and production divergence and allows independent scaling, security, deployment, and lifecycle control.

### Implications

- Product Studio does not execute production business logic.
- Runtime services do not expose editing capabilities.
- Preview calls sandboxed runtime services.
- Design-time databases do not become runtime databases.
- Runtime caches contain immutable published artifacts.

---

## 22. PRINCIPLE-RUNTIME-002 — Every Designer Shall Have a Runtime Counterpart

### Statement

Every executable designer capability in Product Studio SHALL map to an independently governed runtime capability.

### Examples

| Design-Time Capability | Runtime Counterpart |
|---|---|
| Rule Designer | Rule Engine |
| Workflow Designer | Temporal-backed Workflow Engine |
| Decision Table Designer | Decision Engine |
| Expression Designer | Expression Engine |
| Mapping Designer | Integration Runtime |
| Notification Designer | Notification Service |
| Document Template Designer | Document Service |
| Report Designer | Reporting Service |

### Prohibited Practices

- Implementing preview logic only in the browser.
- Creating a designer whose artifact has no governed runtime.
- Duplicating runtime behavior inside Studio.

---

## 23. PRINCIPLE-RUNTIME-003 — Runtime Execution Shall Be Traceable

### Statement

Every metadata execution SHALL be traceable to:

- artifact identifier;
- artifact version;
- tenant;
- caller;
- correlation identifier;
- execution identifier;
- duration;
- outcome;
- error or warning;
- protected input and output references.

### Rationale

Traceability supports audit, diagnosis, performance analysis, and explainability.

---

## 24. PRINCIPLE-RUNTIME-004 — Runtime Engines Shall Be Deterministic Where Required

### Statement

Rules, decisions, expressions, and workflow logic SHALL be deterministic according to their execution contract.

### Implications

- Time and randomness shall be supplied explicitly where relevant.
- External access shall occur through controlled activities or adapters.
- Published versions shall not change during execution.
- Replays shall produce consistent workflow behavior.

---

# Part V — Integration and Communication Principles

---

## 25. PRINCIPLE-INTEGRATION-001 — REST Shall Be the Standard Synchronous Protocol

### Statement

All internal and external synchronous service communication SHALL use REST.

OpenAPI SHALL define every REST contract.

### Rationale

One synchronous protocol reduces:

- tooling diversity;
- client complexity;
- observability complexity;
- developer learning cost;
- contract-governance complexity.

### Required Practices

- Contract-first design.
- OpenAPI validation.
- Consistent error model.
- Idempotency analysis.
- Timeout definition.
- Authentication and authorization.
- Tenant propagation.
- Deprecation policy.

### Prohibited Practices

- Undocumented HTTP endpoints.
- Direct Java client coupling between services.
- Internal APIs without versioning because they are “private”.
- Long synchronous chains without failure analysis.

---

## 26. PRINCIPLE-INTEGRATION-002 — Asynchronous Facts Shall Use Governed Events

### Statement

Kafka SHALL be the primary event backbone for durable asynchronous facts.

### Rationale

Events enable independent reaction, replay, and temporal decoupling.

### Required Practices

Every event shall define:

- owner;
- semantic meaning;
- schema;
- version;
- partition key;
- ordering scope;
- retention;
- idempotency guidance;
- privacy classification;
- tenant context.

### Prohibited Practices

- Publishing events without owners.
- Using events as hidden commands.
- Depending on undocumented ordering.
- Breaking event schemas without migration.

---

## 27. PRINCIPLE-INTEGRATION-003 — Integration Hub Shall Not Own Business Logic

### Statement

Integration Hub SHALL handle protocol adaptation, routing, mapping, transformation, retries, and external-system concerns.

It SHALL NOT own domain invariants or authoritative business decisions.

### Rationale

Business logic in Integration Hub creates ambiguous ownership and a central bottleneck.

### Verification

Every integration flow shall identify:

- source owner;
- target owner;
- mapping owner;
- business decision owner;
- error owner.

---

## 28. PRINCIPLE-INTEGRATION-004 — External Models Shall Be Isolated

### Statement

Vendor and partner payloads SHALL be isolated through connectors, mappings, or anti-corruption layers.

### Prohibited Practices

- Persisting vendor payloads as domain entities without translation.
- Using partner field names in domain aggregates.
- Coupling domain logic to external protocol details.

---

## 29. PRINCIPLE-INTEGRATION-005 — Reliability Policies Shall Be Explicit

### Statement

Every synchronous and asynchronous integration SHALL define failure behavior.

### Required Definition

- timeout;
- retry;
- backoff;
- circuit breaker;
- idempotency;
- dead-letter handling;
- replay;
- fallback;
- degraded mode;
- ownership.

---

# Part VI — Data Principles

---

## 30. PRINCIPLE-DATA-001 — Each Service Shall Own Its Data

### Statement

Each service SHALL own its operational data.

No service may directly read or write another service’s database.

### Rationale

Independent data ownership enables autonomous evolution and preserves bounded contexts.

### Allowed Integration

- REST APIs;
- events;
- read-model replication;
- governed data products;
- approved analytical pipelines.

### Prohibited Practices

- Shared tables.
- Cross-schema joins across service ownership.
- Shared database credentials.
- Database triggers spanning service boundaries.

---

## 31. PRINCIPLE-DATA-002 — The Database Is Not an Integration Contract

### Statement

Database schemas SHALL remain private implementation details of the owning service.

### Implications

- API contracts are independent of persistence entities.
- Schema migration does not automatically break consumers.
- Analytical access uses governed pipelines.

---

## 32. PRINCIPLE-DATA-003 — PostgreSQL Is the Default Transactional Store

### Statement

PostgreSQL SHALL be the default operational database unless workload characteristics justify another store.

### Rationale

A default reduces unnecessary technology diversity.

### MongoDB Use

MongoDB MAY be used when:

- document-shaped access dominates;
- metadata payload flexibility is required;
- relational constraints are not primary;
- the usage is justified in an ADR or service design.

### Redis Use

Redis MAY be used for:

- caching;
- short-lived state;
- rate state;
- temporary coordination.

Redis SHALL NOT silently become the authoritative store.

---

## 33. PRINCIPLE-DATA-004 — Temporal Data Shall Be Modeled Explicitly

### Statement

Effective dates, validity periods, transaction history, and correction semantics SHALL be explicit where business meaning depends on time.

### Relevant Areas

- product versions;
- policy versions;
- endorsements;
- reference data;
- metadata activation;
- tenant overlays;
- authorization assignments.

---

## 34. PRINCIPLE-DATA-005 — Operational and Analytical Workloads Shall Be Separated

### Statement

Operational service databases SHALL NOT be used as unrestricted enterprise reporting stores.

### Allowed Patterns

- reporting read models;
- event-fed data products;
- controlled replication;
- approved analytical pipelines.

---

## 35. PRINCIPLE-DATA-006 — Data Classification Shall Drive Protection

### Statement

Every data element SHALL be classified according to sensitivity and regulatory impact.

### Protection Controls

May include:

- encryption;
- masking;
- tokenization;
- access logging;
- retention;
- deletion;
- legal hold;
- residency;
- restricted export.

---

# Part VII — Security and Multi-Tenancy Principles

---

## 36. PRINCIPLE-SECURITY-001 — Security Shall Be Enforced at Every Ownership Boundary

### Statement

Authentication and authorization SHALL be enforced by the service that owns the resource.

The API Gateway is not the final authorization authority.

### Rationale

Network routing cannot replace resource-level enforcement.

### Implications

- Every service validates trusted identity context.
- Every service validates tenant scope.
- Every sensitive action produces audit evidence.
- Internal calls require service identity.

---

## 37. PRINCIPLE-SECURITY-002 — Least Privilege Shall Be the Default

### Statement

Users, services, administrators, and automation SHALL receive only the permissions required for their responsibility.

### Required Practices

- role separation;
- scoped permissions;
- service-specific credentials;
- access review;
- permission expiration where appropriate;
- delegated administration with boundaries.

---

## 38. PRINCIPLE-SECURITY-003 — Identity User and Business Person Shall Remain Separate

### Statement

An Identity User represents a security principal.

A Business Person represents a domain entity.

These concepts SHALL NOT be merged.

### Rationale

Not every business person authenticates, and not every identity corresponds to a business person.

### Implications

- Explicit linking model.
- Independent lifecycle.
- Independent ownership.
- Auditable association.

---

## 39. PRINCIPLE-TENANT-001 — Tenant Context Is a Security Boundary

### Statement

Tenant context SHALL be established at a trusted boundary, propagated, validated, and enforced throughout the request or event lifecycle.

### Propagation Scope

- REST calls;
- Kafka events;
- Temporal workflow inputs;
- activities;
- scheduled jobs;
- caches;
- search;
- files;
- documents;
- audit;
- logs and traces.

### Prohibited Practices

- Trusting an arbitrary tenant header from an external client.
- Omitting tenant identity from cache keys.
- Sharing tenant data in one unscoped search index.
- Starting workflows without tenant context.

---

## 40. PRINCIPLE-TENANT-002 — Tenant Variation Shall Be Metadata or Configuration

### Statement

Tenant differences SHALL be represented through approved:

- configuration;
- metadata overlays;
- feature entitlements;
- policies;
- extension packages.

### Prohibited Practices

- Hardcoded tenant IDs.
- Source-code forks.
- Tenant-specific database logic embedded in shared code without an isolation strategy.

---

## 41. PRINCIPLE-TENANT-003 — Isolation Level Shall Be Explicit

### Statement

Every service SHALL document its tenant isolation model.

### Supported Models

- shared database with tenant discriminator;
- isolated schema;
- isolated database;
- isolated deployment;
- hybrid model.

### Required Decision Factors

- sensitivity;
- regulation;
- scale;
- cost;
- support model;
- data residency;
- recovery requirements.

---

## 42. PRINCIPLE-SECURITY-004 — Secrets Shall Be Externalized

### Statement

Secrets SHALL NOT be stored in:

- source control;
- Docker images;
- frontend bundles;
- metadata;
- application logs;
- plain Compose files.

### Required Practices

- external secret management;
- controlled injection;
- rotation;
- revocation;
- audit;
- least privilege.

---

# Part VIII — Workflow and Automation Principles

---

## 43. PRINCIPLE-WORKFLOW-001 — Temporal Shall Provide Durable Workflow Execution

### Statement

Temporal SHALL be the durable workflow execution substrate for long-running, failure-prone, or human-involved business processes.

Endorsement is the first mandatory implementation.

### Rationale

Temporal provides:

- durable state;
- retries;
- timers;
- signals;
- recovery;
- workflow history;
- worker decoupling.

### Implications

- Workflow code must remain deterministic.
- External calls occur in Activities.
- Activities require idempotency.
- Worker versioning must be governed.
- Workflow histories require retention policies.

---

## 44. PRINCIPLE-WORKFLOW-002 — Workflow Shall Coordinate, Not Own Domain State

### Statement

Temporal workflows SHALL coordinate domain services but SHALL NOT become the system of record for domain aggregates.

### Example

An endorsement workflow may coordinate:

- Policy Service;
- Endorsement Service;
- Rule Engine;
- Decision Engine;
- Billing Service;
- Document Service;
- Notification Service.

Each service remains authoritative for its own state.

### Prohibited Practices

- Persisting policy state only in workflow variables.
- Marking billing complete without Billing Service confirmation.
- Writing directly to domain databases from workflow workers.

---

## 45. PRINCIPLE-WORKFLOW-003 — Activities Shall Be Idempotent

### Statement

Temporal Activities that create business effects SHALL be idempotent or protected through idempotency controls.

### Required Mechanisms

May include:

- idempotency keys;
- unique constraints;
- state-transition validation;
- deduplication records;
- request identifiers.

### Rationale

Activities may be retried.

---

## 46. PRINCIPLE-RULE-001 — The Rule Engine Is a Generic Platform Capability

### Statement

The Business Rule Engine SHALL support multiple consumers and SHALL NOT be limited to user-interface validation.

### Consumers

- Product Studio Preview;
- domain services;
- REST APIs;
- batch jobs;
- Temporal Activities;
- channel applications through APIs;
- event consumers.

### Prohibited Practices

- Embedding domain persistence in rule execution.
- Treating browser code as the authoritative rule implementation.
- Allowing unrestricted external calls from rules.

---

## 47. PRINCIPLE-DECISION-001 — Decisions Shall Be Explainable

### Statement

Decision execution SHALL return reason codes, evaluated inputs, artifact version, and trace references where permitted.

### Rationale

Regulated decisions require explanation and audit.

---

## 48. PRINCIPLE-EXPRESSION-001 — Expressions Shall Be Safe and Bounded

### Statement

The Expression Engine SHALL provide a restricted language.

### Prohibited Capabilities

- process execution;
- file access;
- network access;
- direct database access;
- reflection;
- arbitrary class loading;
- unbounded loops;
- unbounded recursion.

---

# Part IX — Deployment and Operations Principles

---

## 49. PRINCIPLE-DEPLOYMENT-001 — Docker Compose Is the Current Deployment Baseline

### Statement

Docker Compose SHALL be the current standard for:

- local development;
- integration testing;
- shared development;
- demonstrations;
- controlled test environments;
- initial production-like deployments where requirements are satisfied.

### Rationale

The current platform stage requires reproducible composition without introducing unnecessary orchestration complexity.

### Implications

The architecture must explicitly define:

- host provisioning;
- restart behavior;
- health checks;
- storage;
- backups;
- network segmentation;
- secrets;
- deployment order;
- rollback;
- scaling;
- recovery.

### Prohibited Practices

- Assuming automatic failover.
- Assuming automatic multi-host scheduling.
- Assuming automatic rolling updates.
- Ignoring host-level failure.

---

## 50. PRINCIPLE-DEPLOYMENT-002 — Future Orchestration Shall Be Evidence-Driven

### Statement

A future cluster orchestrator MAY be introduced only when measurable operational needs justify the transition.

### Possible Triggers

- increased service count;
- increased host count;
- independent deployment frequency;
- automated placement requirements;
- self-healing requirements;
- multi-region requirements;
- operational burden beyond Compose capability.

### Required Governance

- ADR;
- cost analysis;
- migration plan;
- operating-model change;
- security review;
- portability validation.

---

## 51. PRINCIPLE-OPERATIONS-001 — Observability Shall Be Built In

### Statement

Every runtime service SHALL emit:

- structured logs;
- metrics;
- traces;
- health information;
- dependency information;
- security signals;
- business execution measurements where appropriate.

### Required Correlation

- trace ID;
- correlation ID;
- tenant ID;
- identity or service principal;
- workflow ID where relevant;
- artifact version where relevant;
- aggregate identifier where permitted.

---

## 52. PRINCIPLE-OPERATIONS-002 — Reliability Policies Shall Be Designed, Not Assumed

### Statement

Every critical dependency SHALL define:

- availability expectation;
- timeout;
- retry;
- circuit breaker;
- fallback;
- idempotency;
- recovery;
- support ownership.

---

## 53. PRINCIPLE-OPERATIONS-003 — Recovery Shall Be Tested

### Statement

Backup, restore, workflow recovery, event replay, and host recovery SHALL be tested regularly.

### Prohibited Practices

- Treating backup success as proof of restore capability.
- Maintaining undocumented recovery procedures.
- Depending on one operator’s knowledge.

---

## 54. PRINCIPLE-OPERATIONS-004 — Services Shall Define Measurable Objectives

### Statement

Every production runtime service SHALL define:

- availability objective;
- latency objective;
- throughput target;
- error-rate target;
- recovery-time objective;
- recovery-point objective.

---

# Part X — Extensibility, Low-Code, and AI Principles

---

## 55. PRINCIPLE-EXTENSION-001 — Extension Points Shall Be Explicit

### Statement

Extensions SHALL use explicit, versioned, secure, testable, and observable contracts.

### Approved Extension Forms

- metadata packages;
- provider interfaces;
- event subscribers;
- connector SDKs;
- runtime functions;
- UI extension points;
- domain plugins;
- report providers.

### Prohibited Practices

- classpath injection;
- unrestricted reflection;
- direct database hooks;
- arbitrary scripts;
- undocumented internal APIs.

---

## 56. PRINCIPLE-LOWCODE-001 — Low-Code Shall Use the Same Governance as Code

### Statement

Low-code artifacts SHALL follow:

- versioning;
- testing;
- review;
- approval;
- publication;
- promotion;
- security;
- observability;
- rollback;
- audit.

### Rationale

Low-code changes can create the same production risk as source-code changes.

---

## 57. PRINCIPLE-AI-001 — AI Shall Be Governed Through a Platform Capability

### Statement

AI model access SHOULD occur through a governed AI Gateway or equivalent platform capability.

### Required Controls

- model selection;
- provider abstraction;
- prompt versioning;
- data classification;
- redaction;
- access control;
- cost control;
- evaluation;
- logging;
- fallback;
- human review where required.

---

## 58. PRINCIPLE-AI-002 — AI Shall Not Own Authoritative Business State

### Statement

AI output SHALL NOT directly create authoritative domain state unless the owning domain service validates the action.

### Rationale

AI output may be probabilistic, incomplete, or unsafe.

### Implications

- AI proposes.
- Domain services validate.
- Human approval may be required.
- All actions are auditable.

---

## 59. PRINCIPLE-AI-003 — Agents Shall Use Approved Tools

### Statement

AI agents SHALL interact through approved REST APIs, events, and governed tools.

### Prohibited Practices

- direct database credentials;
- unrestricted network access;
- unrestricted file access;
- bypass of authorization;
- unapproved metadata publication.

---

# Part XI — Governance and Evolution Principles

---

## 60. PRINCIPLE-GOVERNANCE-001 — Significant Decisions Shall Be Recorded

### Statement

Material architecture decisions SHALL be documented as Architecture Decision Records.

### ADR Triggers

- service boundary;
- data ownership;
- technology selection;
- deployment model;
- event strategy;
- tenant isolation;
- workflow strategy;
- compatibility strategy;
- extension mechanism;
- security model.

---

## 61. PRINCIPLE-GOVERNANCE-002 — Compatibility Shall Be Managed Explicitly

### Statement

APIs, events, metadata schemas, workflow definitions, and data migrations SHALL follow explicit compatibility policies.

### Required Practices

- semantic versioning;
- deprecation;
- migration guidance;
- compatibility testing;
- support windows;
- consumer communication.

---

## 62. PRINCIPLE-GOVERNANCE-003 — Architecture Shall Be Enforced Through Fitness Functions

### Statement

Important principles SHOULD be verified automatically.

### Candidate Fitness Functions

- forbidden dependency checks;
- direct database access detection;
- OpenAPI validation;
- event schema compatibility;
- metadata schema validation;
- tenant context enforcement;
- architecture-layer dependency checks;
- secret scanning;
- container scanning;
- service ownership checks.

---

## 63. PRINCIPLE-GOVERNANCE-004 — Documentation Shall Be Part of the Deliverable

### Statement

Architecture documentation, API contracts, event contracts, runbooks, and ADRs SHALL be maintained with the implementation.

### Prohibited Practices

- Treating documentation as a separate optional phase.
- Releasing an API without contract documentation.
- Operating a service without a runbook.
- Changing architecture without updating the repository.

---

## 64. PRINCIPLE-GOVERNANCE-005 — Exceptions Shall Expire or Be Reviewed

### Statement

Every approved principle exception SHALL define:

- scope;
- owner;
- risk;
- mitigation;
- expiration or review date;
- removal plan where temporary.

---

## 65. Cross-Principle Interaction

The principles are mutually reinforcing.

```mermaid
flowchart TB
    DomainNeutral["Domain-Neutral Platform"]
    Boundaries["Bounded Context Ownership"]
    Metadata["Governed Metadata"]
    Runtime["Design-Time / Runtime Separation"]
    REST["REST Contract Governance"]
    Events["Governed Kafka Events"]
    Data["Independent Data Ownership"]
    Tenant["Tenant Security Boundary"]
    Temporal["Durable Temporal Workflow"]
    Compose["Explicit Docker Compose Operations"]
    Observability["Built-In Observability"]
    Governance["ADRs and Fitness Functions"]

    DomainNeutral --> Boundaries
    Boundaries --> Data
    Metadata --> Runtime
    Runtime --> Observability
    REST --> Boundaries
    Events --> Boundaries
    Tenant --> Data
    Temporal --> Boundaries
    Compose --> Observability
    Governance --> DomainNeutral
    Governance --> Metadata
    Governance --> REST
    Governance --> Events
    Governance --> Tenant
    Governance --> Temporal
```

No principle should be applied in isolation.

For example:

- metadata without versioning reduces auditability;
- events without ownership reduce domain clarity;
- Temporal without idempotency creates duplicate effects;
- Docker Compose without explicit recovery creates operational risk;
- REST without timeout policy creates cascading failure;
- multi-tenancy without cache isolation creates data leakage;
- low-code without governance creates uncontrolled production change.

---

## 66. Architecture Review Questions

Every architecture review SHALL ask the following questions.

### 66.1 Platform and Domain

- Is this capability truly generic?
- Which bounded context owns the behavior?
- Which service owns the data?
- Is domain meaning leaking into the platform?

### 66.2 Metadata

- Is the behavior appropriately configurable?
- Who owns the artifact?
- Is the version immutable?
- How is it tested?
- How is it resolved?
- How is it rolled back?

### 66.3 Runtime

- Is execution deterministic?
- Is the artifact version traceable?
- Is preview using the runtime implementation?
- Are side effects controlled?

### 66.4 Integration

- Is REST appropriate for this synchronous interaction?
- Is an event more appropriate?
- Are timeouts and retries defined?
- Is the external model isolated?
- Is the API or event versioned?

### 66.5 Data

- Which service owns the data?
- Is another service accessing the database directly?
- Is temporal behavior explicit?
- Is analytical access separated?

### 66.6 Security and Tenancy

- Who authenticates the caller?
- Who authorizes the action?
- How is tenant context established?
- Is tenant context in caches, events, workflows, and logs?
- Are secrets externalized?

### 66.7 Workflow

- Does the process require Temporal?
- Are Activities idempotent?
- Does workflow code remain deterministic?
- Does each domain service retain authority?

### 66.8 Deployment and Operations

- Can the service run under Docker Compose?
- Are health checks present?
- Are backups and restore documented?
- What happens when the host fails?
- Are service objectives defined?
- Is observability sufficient?

### 66.9 Extensibility and AI

- Is the extension point explicit?
- Can the extension bypass security?
- Does AI output require domain validation?
- Are tool permissions bounded?

---

## 67. Principle Enforcement Matrix

| Principle Area | Primary Enforcement |
|---|---|
| Domain neutrality | Architecture review and ADR |
| Bounded contexts | Context maps and code ownership |
| Data ownership | Credentials, schema isolation, tests |
| REST governance | OpenAPI validation and contract tests |
| Event governance | Schema compatibility and registry |
| Metadata immutability | Publication service and storage policy |
| Tenant isolation | Security tests and data-access controls |
| Temporal correctness | Workflow tests and idempotency controls |
| Docker Compose operations | Deployment review and runbooks |
| Security | Threat model and automated scanning |
| Observability | Service template and telemetry checks |
| Low-code governance | Publication workflow |
| AI governance | AI Gateway policies |
| Compatibility | CI validation |
| Documentation | Definition of Done |

---

## 68. Exceptions Process

A principle exception request SHALL include:

| Field | Description |
|---|---|
| Principle ID | The affected principle |
| Scope | Services, tenants, domains, environments |
| Reason | Why compliance is not currently possible |
| Alternatives | Options considered |
| Risk | Consequence of deviation |
| Mitigation | Controls reducing risk |
| Owner | Accountable role |
| Start Date | Exception start |
| Review Date | Mandatory review |
| Removal Plan | How compliance will be restored |
| Approval | Required governance approvals |

Temporary exceptions shall not become permanent through neglect.

---

## 69. Advantages

Applying these principles provides:

- clear ownership;
- domain independence;
- reusable capabilities;
- consistent contracts;
- controlled metadata;
- durable workflows;
- strong tenant isolation;
- reproducible deployment;
- improved auditability;
- safer low-code;
- safer AI adoption;
- explicit operational responsibility;
- measurable architecture compliance.

---

## 70. Limitations

Principles create constraints.

They may:

- increase initial design effort;
- require more formal governance;
- reject locally convenient shortcuts;
- delay a change until ownership is clarified;
- require additional testing;
- require explicit migration work;
- expose organizational ownership gaps.

These costs are intentional.

They reduce long-term platform risk.

---

## 71. Future Extensions

Future versions may add principles for:

- regional deployment;
- data residency;
- cryptographic tenant isolation;
- marketplace certification;
- data products;
- process mining;
- advanced AI-agent governance;
- cluster orchestration;
- formal policy verification;
- software supply-chain maturity;
- sustainability and resource efficiency.

---

## 72. Open Questions

1. Which principles require automated fitness functions in the first implementation phase?
2. Which principles require immediate ADRs?
3. Which team owns architecture exception governance?
4. What review cadence applies to exceptions?
5. Which service template controls are mandatory at repository creation?
6. Which metadata artifact types require separation of duties?
7. Which tenant isolation models are approved initially?
8. What service-objective baseline applies before production?
9. Which Temporal worker-versioning strategy will be adopted?
10. Which contract compatibility tool will be used for OpenAPI and event schemas?
11. Which platform services begin as independent deployments?
12. Which capabilities begin as modular components?
13. What evidence is required before a capability becomes a platform service?
14. What conditions trigger review of the Docker Compose deployment baseline?
15. Which principles are mandatory for the first insurance release?

---

## 73. References

### 73.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- `05-quality-attributes.md`
- `06-platform-capability-map.md`
- `07-domain-platform-boundaries.md`
- `08-design-time-runtime-separation.md`
- `09-metadata-driven-platform-principles.md`
- `10-multi-tenancy-principles.md`
- `11-security-principles.md`
- `12-integration-principles.md`
- `13-data-principles.md`
- `14-cloud-native-principles.md`
- `15-ai-readiness-principles.md`
- `16-low-code-principles.md`
- `17-governance-model.md`

### 73.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Clean Architecture by Robert C. Martin
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Designing Data-Intensive Applications by Martin Kleppmann
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- Software Architecture: The Hard Parts by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani
- Team Topologies by Matthew Skelton and Manuel Pais
- ISO/IEC/IEEE 42010 architecture-description principles
- OpenAPI Specification
- AsyncAPI Specification
- Docker Compose Specification
- Temporal durable-execution principles
- OpenTelemetry

---

## 74. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- all principle categories are accepted;
- principle identifiers are stable;
- no principle conflicts with the platform vision;
- REST is confirmed as the only synchronous service protocol;
- Docker Compose is confirmed as the current deployment baseline;
- Temporal principles are accepted;
- platform and domain separation is accepted;
- metadata immutability and deterministic resolution are accepted;
- tenant context is accepted as a security boundary;
- exception governance is accepted.

This document may move from `Review` to `Approved` when:

- accountable owners are assigned for enforcement;
- initial fitness functions are selected;
- required ADRs are identified;
- service templates reflect the principles;
- architecture review checklists are adopted;
- unresolved conflicts are recorded as formal actions.
