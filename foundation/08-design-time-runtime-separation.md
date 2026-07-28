# Design-Time and Runtime Separation
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the mandatory separation between design-time capabilities and runtime capabilities in the Metadata-Driven Enterprise Digital Platform.

The platform supports configurable products, forms, fields, rules, workflows, decisions, expressions, APIs, mappings, notifications, documents, reports, dashboards, lookups, and domain-specific metadata.

These capabilities require two distinct operating planes:

1. **Design-Time Plane** — where authorized users create, validate, test, review, approve, publish, promote, activate, supersede, and retire artifacts.
2. **Runtime Plane** — where applications and services resolve immutable published artifacts and execute them under production security, performance, reliability, tenancy, and observability controls.

The separation is mandatory because design-time and runtime have different:

- users;
- security profiles;
- availability requirements;
- latency expectations;
- data-access patterns;
- change frequency;
- failure consequences;
- scaling behavior;
- deployment cadence;
- operational ownership;
- audit requirements.

This document establishes the architecture needed to prevent Product Studio from becoming a production execution engine and to prevent runtime services from becoming metadata editors.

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

The platform vision establishes Product Studio as design-time only.

The architecture principles require immutable publication, deterministic runtime resolution, and independent runtime services.

The domain/platform boundary document requires runtime engines to execute generic capabilities while domain services own business meaning and state.

This document defines how those responsibilities interact without crossing boundaries.

---

## 3. Core Separation Principle

### 3.1 Normative Statement

Product Studio and all design-time capabilities SHALL create and govern metadata.

Runtime services SHALL execute published metadata.

Design-time applications SHALL NOT execute authoritative production business logic.

Runtime services SHALL NOT provide unrestricted editing of artifact definitions.

### 3.2 Concise Model

| Design-Time | Runtime |
|---|---|
| Authors behavior | Executes behavior |
| Works with drafts | Works with published immutable versions |
| Supports experimentation | Supports deterministic production execution |
| Supports comments and review | Supports low-latency evaluation |
| May use synthetic or masked data | Uses authorized business context |
| May tolerate temporary unavailability | May be transaction-critical |
| Performs semantic validation | Enforces runtime compatibility and limits |
| Produces artifact packages | Resolves artifact packages |
| Owns collaboration state | Owns execution state |
| Does not own domain state | Does not own domain state unless it is a domain service |

---

## 4. Why Separation Is Required

### 4.1 Security

Design-time users may have permission to create or modify metadata but must not automatically have permission to execute business transactions.

Runtime users may execute approved business behavior but must not modify artifact definitions.

Combining the two planes creates risks such as:

- unauthorized production behavior changes;
- direct execution of drafts;
- accidental use of test data in production;
- privilege escalation;
- inability to separate duties;
- weak auditability.

### 4.2 Reliability

Runtime services may be required continuously even when Product Studio is unavailable.

A Product Studio outage shall not prevent:

- rule evaluation;
- policy issuance;
- endorsement processing;
- workflow continuation;
- document generation from already published templates;
- notification delivery;
- runtime metadata resolution from cached or published artifacts.

### 4.3 Performance

Design-time operations are often complex and infrequent.

Examples include:

- dependency analysis;
- schema validation;
- version comparison;
- simulation;
- visual editing;
- publication packaging.

Runtime operations are often high-volume and latency-sensitive.

Examples include:

- form rule evaluation;
- eligibility checks;
- decision evaluation;
- workflow transitions;
- mapping execution;
- template rendering.

The planes require different scaling models.

### 4.4 Governance

Production execution must identify the exact artifact version used.

Draft behavior is mutable and therefore unsuitable for authoritative execution.

### 4.5 Maintainability

Independent planes allow:

- separate deployments;
- separate security policies;
- separate storage models;
- separate scaling;
- clearer ownership;
- controlled evolution.

---

# Part I — Plane Architecture

---

## 5. Logical Plane Model

```mermaid
flowchart TB
    subgraph DesignTime["Design-Time Plane"]
        StudioShell["Product Studio Shell"]
        Designers["Designer Plugins"]
        Drafts["Draft Management"]
        Validator["Design-Time Validation"]
        Simulation["Preview and Simulation"]
        Review["Review and Approval"]
        Promotion["Promotion Management"]
    end

    subgraph ControlPlane["Metadata Control Plane"]
        Registry["Artifact Registry"]
        Lifecycle["Lifecycle Management"]
        Dependency["Dependency Graph"]
        Publisher["Publication Service"]
        Activation["Activation Registry"]
        PackageStore["Immutable Package Store"]
        Audit["Metadata Audit"]
    end

    subgraph RuntimePlane["Runtime Plane"]
        Resolver["Runtime Artifact Resolver"]
        Cache["Versioned Artifact Cache"]
        Rule["Rule Engine"]
        Decision["Decision Engine"]
        Expression["Expression Engine"]
        Workflow["Temporal-backed Workflow Engine"]
        Mapping["Mapping Runtime"]
        Notification["Notification Runtime"]
        Document["Document Runtime"]
        Reporting["Reporting Runtime"]
    end

    subgraph DomainPlane["Domain Plane"]
        Insurance["Insurance Core"]
        FutureDomain["Future Domain Services"]
    end

    StudioShell --> Designers
    Designers --> Drafts
    Drafts --> Validator
    Validator --> Simulation
    Simulation --> Review
    Review --> Publisher

    Publisher --> Registry
    Publisher --> Dependency
    Publisher --> PackageStore
    Registry --> Lifecycle
    Lifecycle --> Activation
    Publisher --> Audit
    Promotion --> Activation

    Resolver --> Activation
    Resolver --> PackageStore
    Resolver --> Cache

    Rule --> Resolver
    Decision --> Resolver
    Expression --> Resolver
    Workflow --> Resolver
    Mapping --> Resolver
    Notification --> Resolver
    Document --> Resolver
    Reporting --> Resolver

    Insurance --> Rule
    Insurance --> Decision
    Insurance --> Workflow
    Insurance --> Mapping
    Insurance --> Notification
    Insurance --> Document

    FutureDomain --> RuntimePlane
```

---

## 6. Physical Separation

Logical separation shall be reflected in deployable and operational boundaries.

### 6.1 Design-Time Deployments

May include:

- Product Studio frontend;
- Product Studio backend;
- designer plugin services;
- draft workspace service;
- collaboration service;
- validation coordinator;
- preview coordinator;
- publication management interface.

### 6.2 Control-Plane Deployments

May include:

- Metadata Service;
- artifact registry;
- publication service;
- activation service;
- dependency service;
- schema registry;
- package store interface.

### 6.3 Runtime Deployments

May include:

- Runtime Artifact Resolver;
- Rule Engine;
- Decision Engine;
- Expression Engine;
- Temporal workers;
- Integration Runtime;
- Notification Service;
- Document Service;
- Reporting Service;
- runtime caches.

### 6.4 Separation Does Not Require One Service Per Capability

A logical capability may initially be implemented as a module when:

- ownership is clear;
- data boundaries are preserved;
- independent extraction remains possible;
- operational requirements do not justify a separate deployment.

The separation principle concerns responsibility and authority first, deployment second.

---

# Part II — Design-Time Responsibilities

---

## 7. Product Studio Shell

The Product Studio shell provides the common design-time environment.

### 7.1 Responsibilities

- authentication;
- authorization;
- tenant and workspace context;
- navigation;
- artifact explorer;
- plugin registration;
- version history;
- collaboration;
- comments;
- review workflow;
- notifications;
- audit access;
- dependency visualization;
- environment promotion views.

### 7.2 Non-Responsibilities

- production artifact execution;
- direct domain-state mutation;
- direct external integration;
- production document delivery;
- production notification delivery;
- direct database access to runtime services.

---

## 8. Designer Plugin Boundary

Each designer shall be modular.

### 8.1 Required Designer Contract

A designer plugin shall define:

- artifact type;
- artifact schema;
- editor component;
- default artifact structure;
- design-time validator;
- semantic validator adapter;
- dependency extractor;
- preview adapter;
- version comparison strategy;
- publication serializer;
- security permissions;
- migration strategy;
- help and documentation links.

### 8.2 Designer Examples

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
- Localization Designer;
- AI Prompt and Policy Designer.

---

## 9. Draft Management

### 9.1 Draft Characteristics

A draft is:

- mutable;
- not production-authoritative;
- associated with an owner or workspace;
- versioned for collaboration;
- subject to validation;
- not runtime-resolvable in production.

### 9.2 Draft Data

Draft storage may contain:

- artifact content;
- editor state;
- comments;
- validation results;
- unresolved references;
- preview settings;
- change history;
- collaboration metadata.

### 9.3 Draft Isolation

Drafts shall be isolated by:

- tenant;
- workspace;
- artifact ownership;
- user permission;
- environment;
- project or product context.

### 9.4 Draft Versioning

Draft revision history may use:

- optimistic concurrency;
- explicit revision numbers;
- branch-like workspace copies;
- merge requests;
- check-in and check-out.

The selected approach shall preserve conflict visibility and auditability.

---

## 10. Design-Time Validation

Validation shall occur before review and publication.

### 10.1 Validation Layers

1. Syntax validation;
2. Schema validation;
3. Type validation;
4. Semantic validation;
5. Dependency validation;
6. Compatibility validation;
7. Security validation;
8. Tenant-policy validation;
9. Runtime-engine compatibility;
10. Performance and resource-limit validation;
11. Domain validation where required.

### 10.2 Validation Result Model

A validation result shall include:

- severity;
- code;
- message;
- artifact path;
- related artifact;
- suggested correction;
- validator version;
- timestamp;
- tenant;
- correlation ID.

### 10.3 Validation Severity

| Severity | Meaning |
|---|---|
| Information | Advisory guidance |
| Warning | Publication may be permitted with policy approval |
| Error | Publication blocked |
| Critical | Artifact or behavior is unsafe and must be corrected |

---

## 11. Preview and Simulation

Preview allows users to evaluate behavior before publication.

### 11.1 Preview Principle

Preview SHALL use the same runtime semantics as production while remaining isolated from production side effects.

### 11.2 Preview Modes

- local designer preview;
- shared sandbox preview;
- synthetic-data preview;
- masked-data preview;
- domain-scenario simulation;
- workflow simulation;
- integration mock simulation;
- document preview;
- notification preview;
- report preview.

### 11.3 Preview Controls

Preview shall:

- use explicit draft or candidate version;
- identify runtime-engine version;
- use isolated execution context;
- suppress or redirect external effects;
- avoid production event publication;
- avoid domain-state mutation;
- use mock or sandbox integrations;
- produce execution traces;
- identify warnings about differences from production.

### 11.4 Preview Interaction

```mermaid
sequenceDiagram
    autonumber
    actor Designer
    participant Studio as Product Studio
    participant Preview as Preview Coordinator
    participant Runtime as Runtime Engine
    participant Mock as Sandbox Adapters
    participant Trace as Preview Trace Store

    Designer->>Studio: Request preview of draft
    Studio->>Preview: Submit draft, scenario, tenant context
    Preview->>Preview: Validate preview permission
    Preview->>Runtime: Execute candidate artifact in sandbox mode
    Runtime->>Mock: Invoke sandbox dependency
    Mock-->>Runtime: Controlled response
    Runtime->>Trace: Store preview execution trace
    Runtime-->>Preview: Result and trace reference
    Preview-->>Studio: Preview result
    Studio-->>Designer: Display output, warnings, trace
```

### 11.5 Prohibited Preview Behavior

- sending real customer email;
- charging a payment method;
- issuing a policy;
- completing an endorsement;
- updating a production database;
- publishing production Kafka events;
- calling an uncontrolled external endpoint.

---

## 12. Review and Approval

### 12.1 Review Workflow

A review may include:

- business review;
- domain review;
- security review;
- architecture review;
- compliance review;
- tenant review;
- operational review.

### 12.2 Separation of Duties

The platform shall support policies such as:

- author cannot approve own artifact;
- publisher must differ from approver;
- tenant administrator cannot publish platform-global artifacts;
- high-risk workflows require security approval;
- AI artifacts require AI-governance approval.

### 12.3 Approval Evidence

Approval shall record:

- approver;
- role;
- timestamp;
- decision;
- comments;
- artifact version;
- content hash;
- validation evidence;
- test evidence;
- tenant and environment scope.

---

# Part III — Publication and Promotion

---

## 13. Publication

Publication converts an approved candidate into an immutable artifact version.

### 13.1 Publication Steps

```mermaid
flowchart LR
    Candidate["Approved Candidate"]
    Validate["Final Validation"]
    Resolve["Resolve Dependencies"]
    Compile["Compile or Optimize"]
    Package["Create Immutable Package"]
    Hash["Generate Integrity Hash"]
    Store["Store Package"]
    Register["Register Version"]
    Event["Publish MetadataArtifactPublished"]
    Eligible["Mark Promotion Eligible"]

    Candidate --> Validate --> Resolve --> Compile --> Package --> Hash --> Store --> Register --> Event --> Eligible
```

### 13.2 Publication Package

A publication package shall contain:

- artifact identity;
- artifact type;
- semantic version;
- schema version;
- artifact content;
- normalized or compiled representation;
- dependency lock;
- content hash;
- owner;
- tenant scope;
- security classification;
- effective-date constraints;
- engine compatibility;
- provenance;
- publication timestamp;
- approval references;
- test references.

### 13.3 Publication Immutability

After publication:

- content cannot change;
- dependencies cannot change;
- content hash cannot change;
- approval evidence cannot change;
- compatibility declaration cannot change.

Corrections create a new version.

---

## 14. Promotion

Promotion moves an already published immutable version between environments or release stages.

### 14.1 Promotion Is Not Republish

Promotion SHALL preserve:

- artifact ID;
- version;
- content hash;
- dependencies;
- approval evidence;
- package content.

### 14.2 Promotion Checks

- target environment compatibility;
- runtime-engine availability;
- dependency availability;
- required extension availability;
- security policy;
- tenant entitlement;
- migration readiness;
- rollback readiness.

### 14.3 Promotion Flow

```mermaid
sequenceDiagram
    autonumber
    participant Source as Source Environment
    participant Promotion as Promotion Service
    participant Target as Target Metadata Control Plane
    participant Runtime as Target Runtime Registry
    participant Audit as Audit Service

    Source->>Promotion: Request promotion of published version
    Promotion->>Promotion: Verify package hash and approvals
    Promotion->>Target: Transfer immutable package
    Target->>Target: Validate compatibility and dependencies
    Target->>Runtime: Register version as inactive
    Runtime-->>Target: Registration confirmed
    Target->>Audit: Record promotion
    Target-->>Promotion: Promotion completed
```

---

## 15. Activation

Activation makes a published artifact eligible for runtime resolution.

### 15.1 Activation Dimensions

Activation may depend on:

- tenant;
- environment;
- artifact type;
- product version;
- channel;
- locale;
- effective date;
- feature entitlement;
- rollout group;
- overlay precedence.

### 15.2 Activation Record

An activation record shall include:

- activation ID;
- artifact ID;
- artifact version;
- tenant scope;
- environment;
- effective-from;
- effective-to;
- channel;
- locale;
- priority;
- activation status;
- approval reference;
- audit reference.

### 15.3 Activation Safety

Activation shall verify:

- artifact is published;
- package hash is valid;
- dependencies are active or resolvable;
- runtime engine supports the artifact;
- tenant is entitled;
- no conflicting activation exists;
- rollback version is known.

---

## 16. Supersession and Retirement

### 16.1 Supersession

A version is superseded when a newer version becomes preferred for new executions.

Existing business records and workflows may continue referencing the prior version.

### 16.2 Retirement

Retirement prevents new resolution while preserving historical access.

### 16.3 Deletion

Published versions shall normally not be deleted while referenced by:

- business records;
- workflow histories;
- audit records;
- documents;
- reports;
- legal retention rules.

---

# Part IV — Runtime Responsibilities

---

## 17. Runtime Artifact Resolution

### 17.1 Resolution Objective

Runtime resolution shall select exactly one valid artifact version.

### 17.2 Resolution Input

A resolution request may contain:

- tenant ID;
- namespace;
- artifact type;
- artifact key;
- exact version;
- product version;
- effective date;
- channel;
- locale;
- environment;
- execution context;
- overlay context.

### 17.3 Resolution Output

- artifact ID;
- artifact version;
- package reference;
- content hash;
- dependencies;
- engine compatibility;
- activation reference;
- cache policy;
- trace metadata.

### 17.4 Deterministic Resolution

Production execution shall not depend on an undefined “latest” version.

If an exact version is not provided, the activation policy shall resolve one deterministic version.

### 17.5 Resolution Flow

```mermaid
sequenceDiagram
    autonumber
    participant Consumer as Domain or Platform Consumer
    participant Resolver as Runtime Artifact Resolver
    participant Cache as Versioned Cache
    participant Activation as Activation Registry
    participant Store as Immutable Package Store

    Consumer->>Resolver: Resolve artifact with execution context
    Resolver->>Cache: Check tenant and version-aware key

    alt Cache hit
        Cache-->>Resolver: Immutable package
    else Cache miss
        Resolver->>Activation: Resolve active version
        Activation-->>Resolver: Exact version and activation
        Resolver->>Store: Load immutable package
        Store-->>Resolver: Package and hash
        Resolver->>Resolver: Verify integrity and compatibility
        Resolver->>Cache: Cache immutable package
    end

    Resolver-->>Consumer: Exact artifact and trace metadata
```

---

## 18. Runtime Cache Boundary

### 18.1 Cache Purpose

Runtime caches improve:

- latency;
- availability;
- scalability;
- dependency isolation.

### 18.2 Cache Key Requirements

Keys shall include all relevant dimensions, including:

- tenant;
- artifact type;
- artifact key;
- exact version;
- locale;
- channel;
- overlay version;
- schema or engine compatibility where required.

### 18.3 Cache Safety

- only immutable published artifacts may be cached for production execution;
- tenant context shall never be omitted;
- content hash shall be validated;
- cache entries shall not be mutated;
- invalidation shall be event-driven or version-based;
- runtime may continue with cached artifacts only under defined degraded-mode policy.

---

## 19. Rule Runtime

The Rule Engine shall:

- resolve exact rule version;
- validate input context;
- execute deterministically;
- enforce resource limits;
- return reason codes;
- return execution trace;
- avoid direct domain persistence;
- avoid unrestricted external calls.

---

## 20. Decision Runtime

The Decision Engine shall:

- resolve exact decision version;
- evaluate decision input;
- return outcome;
- return reason codes;
- return trace;
- enforce deterministic behavior;
- avoid authoritative domain state mutation.

---

## 21. Expression Runtime

The Expression Engine shall:

- provide a restricted language;
- enforce type rules;
- enforce execution limits;
- expose allowlisted functions;
- reject unsafe operations;
- return deterministic result and trace.

---

## 22. Workflow Runtime

Temporal provides the durable runtime substrate for workflows.

### 22.1 Workflow Design-Time Boundary

The Workflow Designer may author:

- workflow metadata;
- activity references;
- timers;
- signals;
- transitions;
- human tasks;
- decision references;
- compensation definitions.

### 22.2 Workflow Runtime Boundary

Temporal runtime owns:

- workflow history;
- timer persistence;
- task dispatch;
- retry;
- signal handling;
- replay;
- cancellation;
- workflow visibility.

### 22.3 Domain Boundary

Domain services own:

- business state;
- domain validation;
- aggregate transitions;
- business outcome;
- domain event publication.

### 22.4 Endorsement Runtime Example

```mermaid
sequenceDiagram
    autonumber
    participant Endorsement as Endorsement Service
    participant Temporal as Temporal
    participant Worker as Endorsement Worker
    participant Resolver as Artifact Resolver
    participant Rule as Rule Engine
    participant Policy as Policy Service
    participant Billing as Billing Service

    Endorsement->>Temporal: Start workflow with tenant and artifact references
    Temporal->>Worker: Dispatch workflow task
    Worker->>Resolver: Resolve exact workflow metadata
    Resolver-->>Worker: Published workflow artifact
    Worker->>Rule: Evaluate eligibility with exact rule version
    Rule-->>Worker: Rule outcome
    Worker->>Policy: Request valid policy transition
    Policy-->>Worker: Policy result
    Worker->>Billing: Apply idempotent adjustment
    Billing-->>Worker: Adjustment result
    Worker-->>Temporal: Record workflow progress
```

### 22.5 Temporal Determinism

Workflow code shall not directly perform:

- REST calls;
- database access;
- file access;
- random generation;
- uncontrolled current-time access;
- non-deterministic library behavior.

These operations shall occur through Activities or approved Temporal mechanisms.

---

## 23. Mapping Runtime

The Mapping Runtime shall:

- resolve exact mapping version;
- validate source and target schema;
- execute transformation;
- apply reference data;
- produce trace;
- enforce limits;
- return errors with paths;
- avoid domain-state mutation.

---

## 24. Notification Runtime

The Notification Service shall:

- resolve template and channel policy;
- validate recipient;
- enforce consent;
- render content;
- call provider;
- retry according to policy;
- record delivery status;
- preserve tenant isolation;
- produce audit evidence.

Design-time preview shall route to test sinks or suppressed delivery.

---

## 25. Document Runtime

The Document Service shall:

- resolve exact template version;
- validate data contract;
- render output;
- store document;
- record template version;
- apply retention and access policy;
- produce trace and audit.

Design-time preview shall produce non-authoritative output clearly marked as preview when required.

---

# Part V — API Contracts

---

## 26. Design-Time API Classes

### 26.1 Draft APIs

Examples:

```http
POST /api/v1/design/artifacts
GET /api/v1/design/artifacts/{artifactId}
PUT /api/v1/design/artifacts/{artifactId}/draft
POST /api/v1/design/artifacts/{artifactId}/validate
POST /api/v1/design/artifacts/{artifactId}/preview
POST /api/v1/design/artifacts/{artifactId}/submit-review
```

### 26.2 Publication APIs

```http
POST /api/v1/design/artifacts/{artifactId}/versions/{version}/approve
POST /api/v1/design/artifacts/{artifactId}/versions/{version}/publish
POST /api/v1/design/artifacts/{artifactId}/versions/{version}/promote
POST /api/v1/design/artifacts/{artifactId}/versions/{version}/activate
```

### 26.3 Design-Time API Rules

- REST and OpenAPI;
- explicit authorization;
- tenant and workspace scope;
- optimistic concurrency;
- audit;
- no production business effects.

---

## 27. Runtime API Classes

### 27.1 Resolution API

```http
POST /api/v1/runtime/artifacts/resolve
GET /api/v1/runtime/artifacts/{namespace}/{type}/{artifactId}/versions/{version}
```

### 27.2 Execution APIs

```http
POST /api/v1/rules/evaluations
POST /api/v1/decisions/evaluations
POST /api/v1/expressions/evaluations
POST /api/v1/workflows
POST /api/v1/mappings/executions
POST /api/v1/documents/render-jobs
POST /api/v1/notifications
```

### 27.3 Runtime API Rules

- exact version or deterministic resolution;
- tenant context;
- idempotency where effects exist;
- bounded execution;
- trace identifiers;
- production authorization;
- no draft access.

---

# Part VI — Event Contracts

---

## 28. Design-Time Events

Examples:

| Event | Meaning |
|---|---|
| `ArtifactDraftCreated.v1` | A draft was created |
| `ArtifactValidationCompleted.v1` | Validation completed |
| `ArtifactReviewRequested.v1` | Review was requested |
| `ArtifactApproved.v1` | Candidate was approved |
| `ArtifactPublicationRequested.v1` | Publication was requested |

Design-time events shall not be interpreted as production activation.

---

## 29. Control-Plane Events

| Event | Meaning |
|---|---|
| `MetadataArtifactPublished.v1` | Immutable version was published |
| `MetadataArtifactPromoted.v1` | Published package was promoted |
| `MetadataArtifactActivated.v1` | Version became eligible for runtime resolution |
| `MetadataArtifactSuperseded.v1` | Version was superseded |
| `MetadataArtifactRetired.v1` | Version was retired |

---

## 30. Runtime Events

Runtime engines may emit:

| Event | Meaning |
|---|---|
| `RuleEvaluationCompleted.v1` | Rule execution completed |
| `DecisionEvaluationCompleted.v1` | Decision execution completed |
| `WorkflowStarted.v1` | Workflow started |
| `WorkflowCompleted.v1` | Workflow completed |
| `DocumentRendered.v1` | Document was rendered |
| `NotificationDeliveryRequested.v1` | Notification delivery was requested |
| `NotificationDelivered.v1` | Provider confirmed delivery |

Runtime events shall contain the artifact version used.

---

# Part VII — Data Model

---

## 31. Conceptual Design-Time Data Model

```mermaid
erDiagram
    WORKSPACE ||--o{ DRAFT_ARTIFACT : contains
    DRAFT_ARTIFACT ||--o{ DRAFT_REVISION : has
    DRAFT_REVISION ||--o{ VALIDATION_RESULT : produces
    DRAFT_REVISION ||--o{ REVIEW_REQUEST : submitted_as
    REVIEW_REQUEST ||--o{ REVIEW_DECISION : receives
    DRAFT_REVISION ||--o{ PREVIEW_EXECUTION : previews

    WORKSPACE {
        uuid workspace_id PK
        uuid tenant_id
        string name
        string status
    }

    DRAFT_ARTIFACT {
        uuid artifact_id PK
        uuid workspace_id FK
        string artifact_type
        string namespace
        string name
        string status
    }

    DRAFT_REVISION {
        uuid revision_id PK
        uuid artifact_id FK
        integer revision_number
        string content_hash
        json content
        timestamp created_at
    }

    VALIDATION_RESULT {
        uuid validation_id PK
        uuid revision_id FK
        string validator_version
        string severity
        json messages
    }

    REVIEW_REQUEST {
        uuid review_id PK
        uuid revision_id FK
        string status
        timestamp submitted_at
    }

    REVIEW_DECISION {
        uuid decision_id PK
        uuid review_id FK
        uuid reviewer_id
        string decision
        timestamp decided_at
    }

    PREVIEW_EXECUTION {
        uuid preview_id PK
        uuid revision_id FK
        string runtime_version
        string status
        json trace_reference
    }
```

---

## 32. Conceptual Published Artifact Model

```mermaid
erDiagram
    ARTIFACT ||--o{ ARTIFACT_VERSION : contains
    ARTIFACT_VERSION ||--o{ ARTIFACT_DEPENDENCY : declares
    ARTIFACT_VERSION ||--o{ ARTIFACT_PUBLICATION : published_as
    ARTIFACT_VERSION ||--o{ ARTIFACT_ACTIVATION : activated_by
    ARTIFACT_VERSION ||--o{ EXECUTION_REFERENCE : used_by

    ARTIFACT {
        uuid artifact_id PK
        string namespace
        string artifact_type
        string owner_context
        string name
    }

    ARTIFACT_VERSION {
        uuid version_id PK
        uuid artifact_id FK
        string semantic_version
        string schema_version
        string content_hash
        string package_uri
        string engine_compatibility
        string status
    }

    ARTIFACT_DEPENDENCY {
        uuid dependency_id PK
        uuid source_version_id FK
        uuid target_version_id FK
        string dependency_type
    }

    ARTIFACT_PUBLICATION {
        uuid publication_id PK
        uuid version_id FK
        string environment
        timestamp published_at
        uuid published_by
    }

    ARTIFACT_ACTIVATION {
        uuid activation_id PK
        uuid version_id FK
        uuid tenant_id
        string environment
        timestamp effective_from
        timestamp effective_to
        string status
    }

    EXECUTION_REFERENCE {
        uuid execution_id PK
        uuid version_id FK
        uuid tenant_id
        string execution_type
        timestamp executed_at
        string trace_id
    }
```

---

## 33. Data Ownership

| Data | Owner |
|---|---|
| Draft content | Design-Time Workspace Service |
| Comments | Collaboration capability |
| Validation results | Validation capability |
| Review decisions | Review and Approval capability |
| Published artifact identity | Metadata Service |
| Immutable package | Package Store |
| Activation records | Activation Service |
| Runtime cache | Runtime Resolver |
| Rule execution trace | Rule Engine or trace store |
| Workflow history | Temporal |
| Domain state | Domain service |
| Audit evidence | Audit Service |

No database shall be shared as an integration mechanism between these owners.

---

# Part VIII — Security Model

---

## 34. Design-Time Roles

Potential roles include:

- Artifact Viewer;
- Designer;
- Domain Designer;
- Integration Designer;
- Reviewer;
- Approver;
- Publisher;
- Environment Promoter;
- Tenant Configurator;
- Platform Administrator;
- Auditor.

### 34.1 Separation of Duties Matrix

| Action | Designer | Reviewer | Approver | Publisher | Runtime User |
|---|---:|---:|---:|---:|---:|
| Edit draft | Yes | Optional | No | No | No |
| Validate | Yes | Yes | Yes | Yes | No |
| Preview | Yes | Yes | Yes | Optional | No |
| Submit review | Yes | No | No | No | No |
| Approve | No by default | Optional | Yes | No | No |
| Publish | No | No | Optional | Yes | No |
| Execute production transaction | Not by design role alone | No | No | No | Yes |

---

## 35. Runtime Authorization

Runtime authorization shall evaluate:

- authenticated principal;
- service identity;
- tenant;
- resource;
- action;
- domain policy;
- artifact entitlement;
- channel;
- environment.

Runtime execution authorization is independent of design-time authoring permission.

---

## 36. Artifact Security

Artifacts may contain sensitive information such as:

- business rules;
- pricing logic;
- partner endpoints;
- document wording;
- report definitions;
- AI prompts;
- data mappings.

Controls shall include:

- classification;
- access control;
- encryption;
- audit;
- tenant isolation;
- export restrictions;
- redaction;
- retention.

Secrets shall not be embedded in artifact content.

Artifacts shall reference secrets by approved identifiers.

---

# Part IX — Deployment and Operations

---

## 37. Docker Compose Separation

Design-time, control-plane, and runtime services shall be separable through Docker Compose profiles.

### 37.1 Example Compose Profiles

```text
profiles:
  design:
    - product-studio-ui
    - product-studio-api
    - draft-service
    - collaboration-service
    - validation-service
    - preview-coordinator

  control:
    - metadata-service
    - publication-service
    - activation-service
    - artifact-package-store

  runtime:
    - runtime-resolver
    - rule-engine
    - decision-engine
    - expression-engine
    - temporal-worker
    - notification-service
    - document-service

  infrastructure:
    - postgres
    - mongodb
    - redis
    - kafka
    - temporal
    - object-storage
```

### 37.2 Operational Independence

The runtime profile shall be able to operate when the design profile is unavailable.

The design profile may require runtime preview services, but production runtime shall not require Product Studio.

---

## 38. Availability Classes

| Plane | Typical Criticality |
|---|---|
| Product Studio | Design-time business-hours or agreed availability |
| Metadata Control Plane | High for publication, lower for cached runtime |
| Runtime Resolver | Transaction-critical |
| Rule and Decision Engines | Transaction-critical or process-critical |
| Temporal and Workers | Process-critical |
| Document and Notification | Supporting but durable |
| Draft Collaboration | Design-time |
| Review and Approval | Design-time governance |

---

## 39. Scaling

### 39.1 Design-Time Scaling

Driven by:

- concurrent designers;
- artifact size;
- validation complexity;
- preview load;
- collaboration sessions.

### 39.2 Runtime Scaling

Driven by:

- transactions;
- rule evaluations;
- workflow instances;
- events;
- document jobs;
- notifications;
- tenants.

### 39.3 Control-Plane Scaling

Driven by:

- artifact count;
- version count;
- dependency graph size;
- publication frequency;
- runtime resolution misses.

---

## 40. Observability

### 40.1 Design-Time Metrics

- active designers;
- draft count;
- validation latency;
- validation failure rate;
- preview latency;
- approval duration;
- publication duration;
- promotion failure;
- activation failure.

### 40.2 Runtime Metrics

- artifact resolution latency;
- cache hit rate;
- rule latency;
- decision latency;
- workflow task-queue latency;
- workflow failure;
- document render time;
- notification delivery time.

### 40.3 Correlation

A published artifact shall be traceable from:

- draft revision;
- validation;
- review;
- approval;
- publication;
- promotion;
- activation;
- runtime execution;
- domain outcome.

---

# Part X — Failure and Recovery

---

## 41. Failure Scenarios

### 41.1 Product Studio Unavailable

Expected behavior:

- runtime continues;
- published artifacts remain resolvable;
- workflows continue;
- no new authoring occurs.

### 41.2 Metadata Service Unavailable

Expected behavior:

- cached immutable artifacts continue under policy;
- exact-version runtime requests may use package store if available;
- publication and activation pause;
- cache misses may fail safely.

### 41.3 Invalid Publication Package

Expected behavior:

- integrity validation fails;
- artifact is not activated;
- alert and audit are produced.

### 41.4 Activation Error

Expected behavior:

- previous activation remains;
- failed activation is recorded;
- rollback is not required if switch was atomic.

### 41.5 Runtime Engine Incompatible

Expected behavior:

- activation validation blocks incompatible artifact;
- runtime rejects unsupported version;
- operator receives clear compatibility error.

### 41.6 Temporal Worker Deployment Breaks Replay

Expected behavior:

- replay tests detect issue before deployment;
- worker-versioning policy routes existing workflows;
- incompatible deployment is blocked or rolled back.

---

## 42. Recovery Strategies

- reactivate previous artifact version;
- restore activation registry;
- rebuild runtime cache;
- reload package from immutable store;
- replay publication events;
- resume Temporal workflows;
- redeploy prior runtime engine;
- restore design-time workspace backup;
- reconstruct audit chain.

---

# Part XI — Testing Strategy

---

## 43. Design-Time Tests

- editor component tests;
- schema tests;
- validation tests;
- dependency tests;
- preview tests;
- permission tests;
- review workflow tests;
- publication tests;
- promotion tests;
- activation tests.

---

## 44. Runtime Tests

- exact version resolution;
- tenant-aware resolution;
- cache isolation;
- rule determinism;
- decision explainability;
- expression limits;
- Temporal replay;
- Activity idempotency;
- mapping compatibility;
- document template traceability;
- notification suppression in preview.

---

## 45. End-to-End Lifecycle Test

```mermaid
sequenceDiagram
    autonumber
    actor Designer
    participant Studio
    participant Metadata
    participant Runtime
    participant Domain
    participant Temporal
    participant Audit

    Designer->>Studio: Create draft
    Studio->>Studio: Validate and preview
    Designer->>Studio: Submit and approve
    Studio->>Metadata: Publish immutable version
    Metadata->>Metadata: Activate for tenant
    Domain->>Runtime: Resolve and execute version
    Domain->>Temporal: Start process with artifact references
    Temporal->>Domain: Coordinate domain activity
    Domain->>Audit: Record business outcome
    Runtime->>Audit: Record artifact execution
```

The test shall verify exact version traceability across the entire lifecycle.

---

# Part XII — Boundary Anti-Patterns

---

## 46. Prohibited Anti-Patterns

### 46.1 Draft Execution in Production

A production runtime shall never resolve a draft artifact.

### 46.2 Studio-Owned Runtime Logic

Product Studio shall not contain the only implementation of a rule, decision, workflow, or mapping.

### 46.3 Runtime Editing

Runtime Engine APIs shall not allow direct mutation of published artifact content.

### 46.4 Shared Design and Runtime Database

Design-time mutable data and runtime authoritative package resolution shall not depend on one shared mutable table model.

### 46.5 Preview with Production Side Effects

Preview shall not invoke real irreversible actions.

### 46.6 Mutable Publication

Published content shall not be edited in place.

### 46.7 Undefined Latest Version

Runtime shall not resolve an undefined latest artifact.

### 46.8 Studio Availability Dependency

Production runtime shall not fail merely because Product Studio is offline.

### 46.9 Runtime Reads Editor State

Runtime shall not depend on UI layout state or editor-specific structures unless included in the published artifact contract.

### 46.10 Domain State in Workflow Metadata

Workflow artifacts may define coordination, but domain state belongs in domain services.

---

# Part XIII — Governance

---

## 47. Architecture Review Questions

Every designer and runtime proposal shall answer:

1. Which artifact type is authored?
2. Which service owns the draft?
3. Which service validates it?
4. Which runtime executes it?
5. How is preview isolated?
6. How is the artifact published?
7. How is the version resolved?
8. How is compatibility checked?
9. How is tenant scope enforced?
10. How are dependencies locked?
11. How is execution traced?
12. How does runtime operate if Studio is unavailable?
13. How is rollback performed?
14. How are historical executions reproduced?
15. Which side effects are prohibited in preview?

---

## 48. Fitness Functions

Automated controls should verify:

- no production access to draft endpoints;
- published artifact immutability;
- exact version in runtime trace;
- tenant in cache keys;
- preview side-effect suppression;
- OpenAPI separation between design and runtime APIs;
- runtime independence from Studio health;
- Temporal replay compatibility;
- artifact package hash verification;
- activation conflict detection;
- required approval before publication.

---

# Part XIV — Advantages

---

## 49. Advantages

### 49.1 Runtime Stability

Production behavior is isolated from draft editing.

### 49.2 Independent Scaling

Design and runtime workloads scale separately.

### 49.3 Stronger Security

Authoring permissions and execution permissions remain distinct.

### 49.4 Better Auditability

Every execution references an immutable published version.

### 49.5 Better Availability

Runtime can continue when Product Studio is unavailable.

### 49.6 Safer Preview

Designers can simulate behavior without production effects.

### 49.7 Better Maintainability

Each designer has a clear runtime counterpart and contract.

---

# Part XV — Limitations and Trade-Offs

---

## 50. Limitations

### 50.1 More Services and Contracts

Separation introduces additional APIs, events, storage models, and operational responsibilities.

### 50.2 Publication Latency

Changes require validation, approval, publication, promotion, and activation.

### 50.3 Preview Complexity

High-fidelity preview requires sandbox adapters and controlled data.

### 50.4 Compatibility Management

Runtime engines and artifact schemas must evolve together safely.

### 50.5 Storage Duplication

Drafts, published packages, caches, and execution traces may duplicate representations intentionally.

---

## 51. Trade-Offs

| Decision | Benefit | Cost |
|---|---|---|
| Separate design and runtime services | Security and availability | Operational complexity |
| Immutable publication | Auditability | New version for every correction |
| Runtime cache | Performance and resilience | Cache governance |
| Sandbox preview | Safety | Additional infrastructure |
| Dependency locking | Reproducibility | More publication validation |
| Separate permissions | Least privilege | Administrative complexity |

---

# Part XVI — Risks

---

## 52. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| DTR-001 | Studio duplicates runtime logic | Preview divergence | Runtime-backed preview |
| DTR-002 | Draft leaks into production | Unapproved behavior | Strict endpoint and storage isolation |
| DTR-003 | Runtime depends on Studio | Production outage | Independent deployment and cache |
| DTR-004 | Published artifact mutates | Audit failure | Immutable package store |
| DTR-005 | Preview causes side effects | Data corruption | Sandbox adapters |
| DTR-006 | Engine and schema become incompatible | Runtime failure | Compatibility validation |
| DTR-007 | Tenant omitted from resolution | Cross-tenant behavior | Trusted tenant context and tests |
| DTR-008 | Workflow version breaks replay | Stuck workflows | Temporal replay tests and worker versioning |
| DTR-009 | Activation conflict | Non-deterministic behavior | Atomic activation validation |
| DTR-010 | Excessive approval process | Slow change | Risk-based governance |

---

# Part XVII — Future Extensions

---

## 53. Future Extensions

Future versions may add:

- collaborative real-time editing;
- branch and merge semantics;
- artifact package signing;
- formal artifact certification;
- marketplace publication;
- tenant self-service publication;
- staged rollout;
- canary metadata activation;
- simulation at portfolio scale;
- automated impact analysis;
- AI-assisted authoring;
- AI-assisted validation;
- formal workflow verification;
- cross-region artifact distribution;
- cluster-based runtime scaling.

---

## 54. Open Questions

1. Which service owns draft workspaces?
2. Which artifact types require mandatory human approval?
3. Which artifact types may use automated publication?
4. What preview data model will be used?
5. Which integrations require sandbox adapters?
6. How will artifact packages be signed?
7. Which storage holds immutable packages?
8. How will runtime-engine compatibility be declared?
9. Which activation dimensions are required in the first release?
10. How will tenant overlays be resolved?
11. What is the cache degraded-mode duration?
12. Which Temporal worker-versioning strategy will be used?
13. Which artifacts require compilation before publication?
14. How will environment promotion integrate with source control?
15. Which operations require separation of duties?

---

## 55. References

### 55.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- `09-metadata-driven-platform-principles.md`
- `10-multi-tenancy-principles.md`
- `11-security-principles.md`
- `17-governance-model.md`

### 55.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Clean Architecture by Robert C. Martin
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- ISO/IEC/IEEE 42010 architecture-description principles
- OpenAPI Specification
- AsyncAPI Specification
- Docker Compose Specification
- Temporal durable-execution principles
- OpenTelemetry

---

## 56. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- design-time and runtime responsibilities are accepted;
- Product Studio is confirmed as design-time only;
- runtime independence from Studio is accepted;
- publication and activation models are accepted;
- preview isolation is accepted;
- exact-version runtime resolution is accepted;
- Temporal design-time and runtime responsibilities are accepted;
- security-role separation is accepted;
- Docker Compose profile separation is accepted.

This document may move from `Review` to `Approved` when:

- design-time service ownership is assigned;
- runtime service ownership is assigned;
- publication APIs are defined;
- activation rules are approved;
- preview side-effect controls are designed;
- compatibility policies are documented;
- runtime cache policy is approved;
- required fitness functions are implemented or scheduled.
