# Product Studio Logical Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: PST-ARCH-002  
Owner: Product Studio Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the logical architecture of Product Studio within the Metadata-Driven Enterprise Digital Platform.

It decomposes Product Studio into logical subsystems, services, modules, registries, repositories, APIs, frontend capabilities, validation providers, preview capabilities, publication capabilities, governance capabilities, and extension points.

This document explains:

- which logical components exist;
- what each component owns;
- how components interact;
- which data each component may access;
- how design-time concerns remain separate from runtime concerns;
- how new designer plugins and artifact types are introduced;
- how validation, preview, publication, promotion, and activation are coordinated;
- how tenant context and security are enforced;
- how Product Studio integrates with Metadata Service, platform engines, domain services, Integration Hub, AI Gateway, Audit Service, and runtime artifact resolution;
- how frontend and backend responsibilities are divided;
- how Product Studio may be implemented incrementally without creating a monolithic low-code platform.

This architecture remains independent of exact deployment topology.

Deployment details are governed by the platform deployment architecture and future Product Studio deployment specifications.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-studio-vision.md`](./01-studio-vision.md)

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/07-domain-platform-boundaries.md`](../foundation/07-domain-platform-boundaries.md)
- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/15-ai-readiness-principles.md`](../foundation/15-ai-readiness-principles.md)
- [`../foundation/16-low-code-principles.md`](../foundation/16-low-code-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

It aligns with:

- [`../architecture/02-logical-architecture.md`](../architecture/02-logical-architecture.md)
- [`../architecture/03-runtime-architecture.md`](../architecture/03-runtime-architecture.md)
- [`../architecture/05-security-architecture.md`](../architecture/05-security-architecture.md)
- [`../architecture/06-data-architecture.md`](../architecture/06-data-architecture.md)
- [`../architecture/08-observability-architecture.md`](../architecture/08-observability-architecture.md)
- [`../architecture/09-tenancy-architecture.md`](../architecture/09-tenancy-architecture.md)

---

## 3. Audience

Primary readers include:

- Product Studio architects;
- frontend and backend engineers;
- metadata architects;
- domain architects;
- low-code platform engineers;
- rule and workflow engineers;
- Integration Hub engineers;
- security architects;
- data architects;
- QA engineers;
- operations teams;
- governance reviewers;
- Product Studio product owners.

---

## 4. Scope

### 4.1 In Scope

- Product Studio logical layers;
- Studio Shell;
- frontend module model;
- designer plugin framework;
- draft workspace;
- artifact registry;
- schema registry;
- component registry;
- dependency graph;
- validation framework;
- preview and simulation;
- review and approval;
- publication;
- promotion;
- activation request;
- documentation generation;
- audit;
- security;
- tenancy;
- APIs;
- data ownership;
- integration boundaries;
- observability;
- failure boundaries;
- implementation sequencing.

### 4.2 Out of Scope

- detailed artifact schemas;
- detailed plugin API signatures;
- detailed database tables;
- exact React component design;
- exact REST endpoint definitions;
- exact deployment topology;
- final UX wireframes;
- detailed Temporal workflow code;
- detailed product-specific domain models.

---

## 5. Logical Architecture Objectives

The Product Studio logical architecture shall:

1. Keep the Studio Shell generic.
2. Support domain-specific designers through plugins.
3. Keep mutable drafts isolated from runtime.
4. Make artifact ownership explicit.
5. Preserve exact version lineage.
6. provide layered validation.
7. provide side-effect-free preview and simulation.
8. separate publication from activation.
9. support tenant overlays without source-code forks.
10. expose stable REST APIs.
11. preserve domain ownership.
12. support parallel delivery with Integration Hub.
13. provide strong audit and governance.
14. support future domain artifact types.
15. remain modular enough for independent team ownership.
16. avoid both a distributed monolith and an oversized single service.
17. remain practical for Docker Compose deployment.

---

# Part I — Architectural Styles

---

## 6. Architectural Styles

Product Studio combines:

- modular frontend architecture;
- Clean Architecture;
- Hexagonal Architecture;
- Domain-Driven Design;
- metadata-driven design;
- plugin architecture;
- event-driven integration;
- API-first design;
- control-plane architecture.

These styles serve different purposes.

---

## 7. Clean Architecture

Application and domain rules shall remain independent from:

- React;
- Spring Boot;
- persistence technology;
- object storage;
- Kafka;
- UI framework.

Framework-specific concerns remain in adapters.

---

## 8. Hexagonal Architecture

Each backend capability should expose:

- inbound ports for REST commands and queries;
- outbound ports for persistence, audit, event publication, package storage, validation providers, and external platform services.

This allows testability and implementation replacement.

---

## 9. Domain-Driven Design

Product Studio has its own design-time domain language.

Important concepts include:

- Workspace;
- Artifact;
- Draft;
- Revision;
- Dependency;
- Review;
- Approval;
- Publication;
- Package;
- Promotion;
- Activation;
- Overlay;
- Validation Result;
- Designer Plugin;
- Runtime Provider;
- Component Definition.

These concepts shall not be reduced to generic configuration records without lifecycle behavior.

---

## 10. Plugin Architecture

The plugin architecture allows new artifact designers and domain extensions without modifying the Studio Shell.

Plugins are governed, versioned, and compatibility-checked.

---

# Part II — Logical Layer Model

---

## 11. Product Studio Layers

Product Studio contains the following logical layers:

1. Experience Layer;
2. Studio Application Layer;
3. Artifact and Workspace Domain Layer;
4. Extension and Registry Layer;
5. Validation and Simulation Layer;
6. Publication and Governance Layer;
7. Integration and Platform Adapter Layer;
8. Data and Storage Layer;
9. Security and Observability Layer.

```mermaid
flowchart TB
    Experience["Experience Layer"]
    Application["Studio Application Layer"]
    Domain["Artifact and Workspace Domain Layer"]
    Extension["Extension and Registry Layer"]
    Validate["Validation and Simulation Layer"]
    Governance["Publication and Governance Layer"]
    Adapters["Integration and Platform Adapter Layer"]
    Data["Data and Storage Layer"]
    Cross["Security and Observability"]

    Experience --> Application
    Application --> Domain
    Application --> Extension
    Application --> Validate
    Application --> Governance
    Domain --> Data
    Extension --> Data
    Validate --> Adapters
    Governance --> Adapters
    Adapters --> Data
    Cross --> Experience
    Cross --> Application
    Cross --> Domain
    Cross --> Extension
    Cross --> Validate
    Cross --> Governance
    Cross --> Adapters
    Cross --> Data
```

---

# Part III — Top-Level Logical Architecture

---

## 12. Component View

```mermaid
flowchart TB
    subgraph UI["Product Studio Frontend"]
        Shell["Studio Shell"]
        WorkspaceUI["Workspace UI"]
        DesignerHost["Designer Host"]
        ReviewUI["Review and Approval UI"]
        PreviewUI["Preview UI"]
        RegistryUI["Registry Administration UI"]
        DocsUI["Documentation and Diff UI"]
    end

    subgraph API["Studio Backend APIs"]
        StudioAPI["Studio Application API"]
        WorkspaceAPI["Workspace API"]
        ArtifactAPI["Artifact API"]
        ReviewAPI["Review API"]
        PublicationAPI["Publication API"]
        ActivationAPI["Activation API"]
        RegistryAPI["Registry API"]
        PreviewAPI["Preview API"]
    end

    subgraph Domain["Studio Domain Capabilities"]
        Workspace["Workspace Management"]
        Artifact["Artifact Lifecycle"]
        Revision["Revision Management"]
        Review["Review and Approval"]
        Dependency["Dependency Graph"]
        Publication["Publication Coordination"]
        Activation["Activation Coordination"]
    end

    subgraph Extensions["Extension Capabilities"]
        ArtifactTypes["Artifact Type Registry"]
        Designers["Designer Plugin Registry"]
        Components["Component Registry"]
        RuntimeProviders["Runtime Provider Registry"]
        Validators["Validator Registry"]
        Migration["Migration Provider Registry"]
    end

    subgraph Quality["Validation and Simulation"]
        SchemaValidation["Schema Validation"]
        SemanticValidation["Semantic Validation"]
        DomainValidation["Domain Validation"]
        SecurityValidation["Security Validation"]
        Compatibility["Compatibility Validation"]
        Preview["Preview Coordinator"]
        Simulation["Simulation Coordinator"]
    end

    subgraph Platform["Platform Services"]
        Identity["Identity Platform"]
        Tenant["Tenant Management"]
        Metadata["Metadata Service"]
        Audit["Audit Service"]
        Rule["Rule Engine"]
        Decision["Decision Engine"]
        Expression["Expression Engine"]
        Workflow["Workflow Platform"]
        Documents["Document Service"]
        Notifications["Notification Service"]
        Integration["Integration Hub"]
        AI["AI Gateway"]
    end

    subgraph Stores["Studio Data Stores"]
        DraftStore["Draft Workspace Store"]
        RegistryStore["Registry Store"]
        GraphStore["Dependency Store"]
        EvidenceStore["Validation and Review Evidence"]
        PackageStore["Immutable Package Store"]
        ActivationStore["Activation Registry"]
        ObjectStore["Object Storage"]
    end

    UI --> API
    API --> Domain
    Domain --> Extensions
    Domain --> Quality
    Domain --> Stores
    Quality --> Platform
    Publication --> PackageStore
    Activation --> ActivationStore
    Publication --> Metadata
    Activation --> Metadata
    API --> Identity
    API --> Tenant
    Domain --> Audit
    Preview --> Rule
    Preview --> Decision
    Preview --> Expression
    Preview --> Workflow
    Preview --> Documents
    Preview --> Notifications
    Preview --> Integration
    Preview --> AI
```

---

## 13. Architectural Interpretation

The frontend provides a common Studio Shell and hosts designer plugins.

The backend provides application APIs and authoritative design-time lifecycle behavior.

Registries describe which artifact types, designers, validators, runtime providers, components, and migration providers are permitted.

Validation and simulation coordinate specialized providers but do not own artifact lifecycle.

Publication converts an approved draft into an immutable package.

Activation makes an exact package eligible for runtime resolution.

Runtime services never read the Draft Workspace Store.

---

# Part IV — Experience Layer

---

## 14. Studio Shell

The Studio Shell is the common frontend foundation.

It owns:

- application layout;
- navigation;
- route registration;
- tenant selection;
- workspace selection;
- plugin loading;
- global notifications;
- permission-aware menus;
- shared commands;
- error handling;
- localization;
- accessibility;
- frontend telemetry.

It does not own artifact-specific editing semantics.

---

## 15. Workspace UI

The Workspace UI provides:

- workspace list;
- workspace details;
- artifact list;
- status filters;
- assignments;
- review queue;
- publication queue;
- collaboration state;
- recent activity.

---

## 16. Designer Host

The Designer Host loads registered designer plugins.

It provides shared services such as:

- artifact context;
- draft revision;
- save;
- validation;
- undo and redo;
- dirty-state tracking;
- permission checks;
- component palette;
- dependency panel;
- preview;
- documentation;
- telemetry.

The host shall not depend on the internal structure of one designer.

---

## 17. Review and Approval UI

The Review UI provides:

- version comparison;
- change summary;
- validation evidence;
- comments;
- requested changes;
- approval;
- rejection;
- review history;
- separation-of-duties warning.

---

## 18. Preview UI

The Preview UI provides:

- rendered artifact;
- scenario input;
- execution trace;
- warnings;
- resolved dependency versions;
- expected platform calls;
- expected domain commands;
- output comparison;
- simulation evidence.

---

## 19. Registry Administration UI

Registry administration is a privileged interface for managing:

- artifact types;
- designer plugins;
- component definitions;
- validator providers;
- runtime providers;
- migration providers;
- compatibility ranges;
- lifecycle status.

---

## 20. Documentation and Diff UI

This UI provides:

- human-readable documentation;
- structured metadata view;
- version diff;
- dependency impact;
- activation history;
- runtime compatibility;
- generated diagrams.

---

# Part V — Studio Application Layer

---

## 21. Studio Application API

The Studio Application API is the frontend-facing coordination boundary.

It exposes stable REST contracts for:

- current user context;
- tenant context;
- workspace navigation;
- dashboard summaries;
- artifact actions;
- review actions;
- preview actions;
- publication actions;
- activation actions.

It does not expose persistence entities.

---

## 22. Workspace API

Responsibilities:

- create workspace;
- update workspace;
- list members;
- assign roles;
- manage workspace state;
- list artifacts;
- archive workspace;
- retrieve activity.

---

## 23. Artifact API

Responsibilities:

- create artifact;
- load draft;
- save revision;
- branch where supported;
- compare revisions;
- resolve dependencies;
- request validation;
- request review;
- export draft;
- import approved artifact format.

---

## 24. Review API

Responsibilities:

- assign reviewer;
- add comment;
- request changes;
- approve;
- reject;
- obtain review history;
- validate separation of duties.

---

## 25. Publication API

Responsibilities:

- verify approval;
- run final validation;
- lock dependencies;
- create publication package;
- persist manifest;
- emit publication event;
- return immutable package reference.

---

## 26. Activation API

Responsibilities:

- validate environment and tenant scope;
- request activation;
- schedule effective date;
- apply rollout conditions;
- record activation;
- rollback to prior package;
- query activation status.

Activation may be executed by Metadata Service while Product Studio coordinates the request and governance.

---

## 27. Registry API

Responsibilities:

- query registered artifact types;
- query designer compatibility;
- register extension;
- deprecate extension;
- query runtime providers;
- query component definitions;
- query migration path.

Privileged write operations require platform administration permissions.

---

## 28. Preview API

Responsibilities:

- create preview session;
- resolve draft and dependency snapshot;
- provide synthetic input;
- execute mock-compatible providers;
- obtain trace;
- cancel preview;
- persist approved evidence.

---

# Part VI — Workspace and Artifact Domain

---

## 29. Workspace Aggregate

A Workspace may own:

- workspace ID;
- tenant ID;
- name;
- purpose;
- status;
- members;
- artifact references;
- review policy;
- target environment;
- retention;
- version.

Workspace invariants include:

- tenant consistency;
- valid membership;
- allowed artifact types;
- valid lifecycle transitions;
- no production activation directly from an unapproved workspace.

---

## 30. Artifact Aggregate

An Artifact aggregate owns:

- stable artifact ID;
- artifact type;
- tenant scope;
- workspace;
- current draft revision;
- lifecycle;
- owner;
- dependencies;
- classification;
- runtime provider requirement.

Published versions are represented separately as immutable publication records.

---

## 31. Draft Revision

A Draft Revision contains:

- revision ID;
- artifact ID;
- parent revision;
- content;
- author;
- timestamp;
- change summary;
- validation status;
- content hash;
- conflict state.

Draft revisions are immutable snapshots even though the current draft evolves.

This enables:

- undo;
- comparison;
- traceability;
- recovery;
- branch support.

---

## 32. Revision Management

Revision Management provides:

- create revision;
- compare revisions;
- restore revision;
- branch revision;
- merge where supported;
- detect conflicting updates;
- generate change summary.

---

## 33. Artifact Lifecycle Service

The lifecycle service enforces transitions such as:

- Draft to Validation;
- Validation to Review;
- Review to Approved;
- Approved to Published;
- Published to Promoted;
- Promoted to Active;
- Active to Superseded;
- Published or Active to Deprecated;
- Deprecated to Retired.

---

## 34. Dependency Graph

The Dependency Graph maintains:

- artifact-to-artifact relationships;
- version constraints;
- runtime-provider dependencies;
- component dependencies;
- domain-extension dependencies;
- tenant-overlay dependencies.

It supports:

- impact analysis;
- publication closure;
- compatibility validation;
- deprecation analysis;
- migration planning.

---

## 35. Dependency Rules

Dependencies shall be:

- explicit;
- typed;
- directional;
- versioned;
- tenant-safe;
- acyclic unless the artifact type explicitly supports a safe recursive model;
- resolved at publication.

---

# Part VII — Registry Architecture

---

## 36. Artifact Type Registry

The Artifact Type Registry is authoritative for supported artifact types.

Each record defines:

```text
artifactTypeId
name
owner
schemaRef
designerPluginRef
validatorRefs
runtimeProviderRef
migrationProviderRef
securityPolicyRef
documentationProviderRef
compatibilityRange
status
```

---

## 37. Designer Plugin Registry

The Designer Plugin Registry defines:

- plugin ID;
- plugin version;
- artifact types;
- frontend module reference;
- compatibility;
- permissions;
- owner;
- lifecycle;
- integrity reference.

---

## 38. Component Registry

The Component Registry defines reusable low-code components.

A component definition includes:

- component ID;
- category;
- input schema;
- output schema;
- design properties;
- runtime provider;
- side-effect classification;
- required permissions;
- tenant behavior;
- resource limits;
- compatibility;
- examples.

---

## 39. Runtime Provider Registry

A Runtime Provider record identifies the production component that executes a published artifact.

Examples:

- Rule Engine;
- Decision Engine;
- Expression Engine;
- Workflow Platform;
- Document Service;
- Notification Service;
- Integration Mapping Runtime;
- AI Gateway.

The registry defines compatibility between artifact schema and runtime provider version.

---

## 40. Validator Registry

The Validator Registry defines:

- validator ID;
- artifact types;
- validation layer;
- version;
- severity mapping;
- execution mode;
- owner;
- timeout;
- required dependencies.

---

## 41. Migration Provider Registry

The Migration Provider Registry defines how artifacts evolve across schema or runtime versions.

A provider may:

- detect incompatible version;
- propose migration;
- transform draft content;
- generate migration report;
- preserve original;
- require human approval.

---

## 42. Registry Ownership

Registries are platform control data.

They require:

- privileged administration;
- versioning;
- audit;
- compatibility tests;
- deployment coordination;
- rollback.

---

# Part VIII — Validation Architecture

---

## 43. Validation Coordinator

The Validation Coordinator orchestrates validators.

It does not implement all validation itself.

It:

- resolves required validators;
- executes them;
- aggregates results;
- applies policy;
- stores evidence;
- returns blocking status.

---

## 44. Validation Pipeline

```mermaid
flowchart LR
    Draft["Draft Revision"]
    Syntax["Syntax Validation"]
    Schema["Schema Validation"]
    Semantic["Semantic Validation"]
    Dependency["Dependency Validation"]
    Domain["Domain Validation"]
    Security["Security Validation"]
    Tenant["Tenant Validation"]
    Compatibility["Compatibility Validation"]
    Tests["Scenario Tests"]
    Result["Aggregated Result"]

    Draft --> Syntax --> Schema --> Semantic --> Dependency --> Domain --> Security --> Tenant --> Compatibility --> Tests --> Result
```

---

## 45. Schema Validation

Schema Validation confirms:

- required fields;
- data types;
- enumerations;
- structural rules;
- identifier formats;
- schema version.

---

## 46. Semantic Validation

Semantic Validation confirms artifact-internal meaning.

Examples:

- referenced field exists;
- decision table has valid hit policy;
- workflow state is reachable;
- form stage ordering is valid;
- expression output matches expected type.

---

## 47. Dependency Validation

Dependency Validation confirms:

- dependency exists;
- version is permitted;
- tenant scope is compatible;
- no prohibited cycle exists;
- runtime provider exists;
- dependency is not retired.

---

## 48. Domain Validation

Domain extensions validate business meaning.

For insurance, validators may check:

- coverage hierarchy;
- effective-date rules;
- commitment compatibility;
- policy-term constraints;
- endorsement eligibility;
- underwriting question completeness.

---

## 49. Security Validation

Security Validation checks:

- secret-like content;
- excessive data exposure;
- missing permission declaration;
- forbidden component;
- unsafe expression;
- prohibited external endpoint;
- tenant boundary violation;
- unsupported AI provider.

---

## 50. Compatibility Validation

Compatibility Validation checks:

- artifact schema;
- designer version;
- runtime provider version;
- dependency versions;
- environment policy;
- tenant overlay compatibility.

---

## 51. Validation Storage

Validation evidence shall record:

- artifact revision;
- validator versions;
- execution time;
- results;
- blocking policy;
- input hash;
- dependency snapshot;
- actor or automated job;
- expiry where applicable.

---

# Part IX — Preview and Simulation Architecture

---

## 52. Preview Coordinator

The Preview Coordinator creates a controlled execution context.

It resolves:

- draft revision;
- dependency snapshot;
- tenant;
- preview profile;
- mock providers;
- synthetic input;
- runtime-compatible adapters.

---

## 53. Preview Session

A Preview Session includes:

```text
previewSessionId
tenantId
workspaceId
artifactRevision
dependencySnapshot
scenarioId
startedBy
startedAt
expiresAt
status
```

---

## 54. Preview Runtime Adapters

Preview adapters may call production-compatible engine APIs in preview mode.

Examples:

- Rule Engine preview;
- Decision Engine preview;
- Expression Engine preview;
- workflow simulation;
- document rendering;
- notification rendering;
- mapping preview;
- AI prompt evaluation.

---

## 55. Side-Effect Boundary

Preview adapters shall prevent:

- production domain mutation;
- production workflow start;
- real payment;
- real notification;
- unrestricted provider call;
- production object mutation.

---

## 56. Simulation Coordinator

The Simulation Coordinator supports multi-step scenario execution.

It may:

- execute a sequence of artifact behaviors;
- mock domain states;
- simulate events;
- simulate human decisions;
- simulate provider responses;
- collect trace;
- compare expected and actual results.

---

## 57. Preview Data Isolation

Preview data shall be:

- synthetic or masked;
- tenant-scoped;
- short-lived;
- excluded from production stores;
- protected from unauthorized export;
- cleaned after expiry.

---

# Part X — Review and Approval Architecture

---

## 58. Review Management

Review Management owns:

- review request;
- reviewer assignment;
- comments;
- requested changes;
- approval;
- rejection;
- review completion;
- review evidence.

---

## 59. Review Policy

Review Policy may depend on:

- artifact type;
- tenant;
- environment;
- risk;
- classification;
- domain;
- side effects;
- AI involvement.

---

## 60. Separation of Duties

The system shall validate whether:

- author may review;
- author may approve;
- publisher may activate;
- tenant administrator may activate production;
- privileged exception exists.

---

## 61. Approval Snapshot

Approval is bound to:

- exact revision;
- exact content hash;
- exact dependency snapshot;
- validation evidence;
- reviewer identity;
- policy version.

Any subsequent content change invalidates approval.

---

# Part XI — Publication Architecture

---

## 62. Publication Coordinator

The Publication Coordinator performs:

1. authorization;
2. approval validation;
3. final validation;
4. dependency closure;
5. exact version resolution;
6. package assembly;
7. content hashing;
8. manifest generation;
9. immutable storage;
10. registry update;
11. audit;
12. publication event.

---

## 63. Publication Flow

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Publication as Publication API
    participant Lifecycle
    participant Validation
    participant Dependency
    participant Package
    participant Metadata
    participant Audit
    participant Kafka

    User->>Publication: Publish approved revision
    Publication->>Lifecycle: Verify state and permission
    Lifecycle-->>Publication: Approved
    Publication->>Validation: Run final validation
    Validation-->>Publication: Passing evidence
    Publication->>Dependency: Resolve exact closure
    Dependency-->>Publication: Locked dependency set
    Publication->>Package: Store immutable package
    Package-->>Publication: Package ID and hash
    Publication->>Metadata: Register publication
    Publication->>Audit: Record publication
    Publication->>Kafka: Publish ArtifactPublished
    Publication-->>User: Published package reference
```

---

## 64. Package Manifest

The manifest shall include:

```text
packageId
artifactId
artifactVersion
artifactType
tenantScope
schemaVersion
designerVersion
runtimeProvider
runtimeCompatibility
dependencyLock
contentHash
publishedBy
publishedAt
validationEvidence
approvalEvidence
```

---

## 65. Publication Failure

Publication failure shall not leave an ambiguous active package.

Failures shall be:

- transactional where possible;
- compensatable;
- observable;
- auditable;
- retryable only when safe.

---

# Part XII — Promotion and Activation Architecture

---

## 66. Promotion

Promotion moves the same immutable package through release stages.

It does not change package content.

Promotion may add:

- environment approval;
- deployment evidence;
- compatibility evidence;
- release note.

---

## 67. Activation Request

An Activation Request contains:

- package;
- tenant;
- environment;
- effective date;
- locale;
- channel;
- rollout group;
- overlay;
- requested by;
- approval;
- rollback package.

---

## 68. Activation Coordinator

The Activation Coordinator:

- validates scope;
- validates environment policy;
- validates tenant entitlement;
- validates compatibility;
- checks conflicts;
- submits activation to Metadata Service;
- records result;
- emits audit and event.

---

## 69. Activation Flow

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Studio as Activation API
    participant Metadata
    participant Compatibility
    participant Audit
    participant Kafka

    User->>Studio: Activate package
    Studio->>Compatibility: Validate runtime and tenant compatibility
    Compatibility-->>Studio: Compatible
    Studio->>Metadata: Create activation
    Metadata-->>Studio: Activation ID
    Studio->>Audit: Record activation
    Studio->>Kafka: Publish ArtifactActivated
    Studio-->>User: Activation result
```

---

## 70. Rollback

Rollback activates a prior immutable package.

Rollback shall:

- preserve historical records;
- validate compatibility;
- define effective time;
- record reason;
- identify affected tenants;
- emit audit;
- avoid rewriting history.

---

# Part XIII — Documentation Generation

---

## 71. Documentation Generator

Documentation Generation produces:

- artifact summary;
- version history;
- dependencies;
- runtime provider;
- field catalogue;
- rules;
- decisions;
- workflow diagrams;
- change summary;
- approval evidence;
- activation history.

---

## 72. Generated Documentation Uses

Generated documentation supports:

- business review;
- developer implementation;
- UI team integration;
- audit;
- support;
- release management;
- partner documentation;
- regulatory evidence.

---

## 73. Documentation Versioning

Documentation shall be linked to an exact artifact or package version.

It shall not silently update when a newer version is published.

---

# Part XIV — Security Architecture

---

## 74. Authentication

Product Studio requires authenticated users.

Sensitive actions may require step-up authentication.

---

## 75. Authorization Layers

Authorization applies at:

- tenant;
- workspace;
- artifact;
- lifecycle action;
- registry;
- environment;
- publication;
- activation.

---

## 76. Security Context

Every backend action shall receive trusted:

- tenant;
- principal;
- membership;
- roles;
- permissions;
- support session where applicable;
- correlation.

---

## 77. Privileged Actions

Privileged actions include:

- artifact type registration;
- plugin registration;
- runtime provider registration;
- production publication;
- production activation;
- rollback;
- cross-tenant baseline management;
- evidence export.

---

## 78. Secret Handling

Artifacts may contain secret references.

They shall never contain actual secret values.

Secret-like content scanning is mandatory for publication.

---

## 79. Frontend Security

The frontend shall enforce:

- content-security controls;
- safe plugin loading;
- dependency integrity;
- output encoding;
- file restrictions;
- permission-aware UI;
- no trust in hidden controls.

Backend authorization remains authoritative.

---

# Part XV — Multi-Tenancy Architecture

---

## 80. Tenant Scope

Every workspace and artifact shall have an explicit tenant scope:

- platform baseline;
- domain baseline;
- tenant-specific;
- shared approved catalogue;
- dedicated deployment scope.

---

## 81. Tenant Overlay Model

Tenant overlays reference a baseline artifact.

They store only permitted differences.

The overlay model shall support:

- compatibility validation;
- effective composition;
- lineage;
- rollback;
- tenant isolation.

---

## 82. Cross-Tenant Baseline Management

Cross-tenant baseline management requires platform-global permissions.

Tenant administrators may consume a baseline but cannot edit its source unless explicitly assigned ownership.

---

## 83. Tenant Data Isolation

Drafts, comments, review records, preview sessions, publications, and activation requests shall all be tenant-aware.

---

# Part XVI — Data Architecture

---

## 84. Data Ownership

Product Studio owns:

- workspaces;
- drafts;
- revisions;
- review state;
- approval evidence;
- registry records;
- validation evidence;
- preview evidence;
- publication coordination records;
- activation request records.

Metadata Service owns:

- published artifact registry;
- activation registry;
- runtime resolution data.

Object storage owns package and document objects technically.

---

## 85. Logical Stores

| Store | Purpose |
|---|---|
| Draft Workspace Store | Workspaces, drafts, revisions, comments |
| Registry Store | Artifact types, plugins, components, providers |
| Dependency Store | Artifact dependency graph |
| Evidence Store | Validation, review, simulation evidence |
| Package Store | Immutable published package objects |
| Activation Registry | Runtime activation records |
| Audit Store | Protected audit records |

---

## 86. Transaction Boundaries

Studio transactions shall remain within one owning service.

Publication across package storage, metadata registration, audit, and event publication requires a coordinated reliable process.

---

## 87. Retention

Retention policies shall cover:

- abandoned drafts;
- revisions;
- preview sessions;
- comments;
- approval evidence;
- publication records;
- activation records;
- exported packages.

---

# Part XVII — Integration Architecture

---

## 88. Platform Service Integrations

Product Studio integrates with:

- Identity Platform;
- Tenant Management;
- Metadata Service;
- Audit Service;
- File Storage;
- Document Service;
- Rule Engine;
- Decision Engine;
- Expression Engine;
- Workflow Platform;
- Integration Hub;
- AI Gateway;
- Kafka.

---

## 89. Integration Hub Boundary

Product Studio may author mappings and connector configuration metadata.

Integration Hub owns:

- connector execution;
- provider authentication;
- provider communication;
- integration monitoring.

---

## 90. Engine Preview Boundary

Product Studio may call preview-capable engine APIs.

It shall not call production mutation APIs during preview.

---

## 91. Event Publication

Product Studio may publish events such as:

- `ArtifactReviewRequested`;
- `ArtifactApproved`;
- `ArtifactPublished`;
- `ArtifactPromoted`;
- `ArtifactActivated`;
- `ArtifactDeprecated`;
- `ArtifactRetired`.

---

# Part XVIII — Observability Architecture

---

## 92. Required Telemetry

Product Studio shall emit:

- structured logs;
- metrics;
- traces;
- health;
- audit;
- business lifecycle events.

---

## 93. Key Metrics

- workspace count;
- active sessions;
- save latency;
- validation duration;
- validation failure;
- preview duration;
- review duration;
- publication success;
- publication failure;
- activation success;
- activation failure;
- plugin load failure;
- dependency conflict;
- AI assistance usage.

---

## 94. Correlation

Correlation should link:

- user action;
- draft revision;
- validation;
- review;
- publication;
- activation;
- runtime package use;
- incident;
- rollback.

---

# Part XIX — Failure Boundaries

---

## 95. Frontend Failure

A frontend failure shall not corrupt drafts.

Autosave, revision history, and conflict detection reduce loss.

---

## 96. Plugin Failure

A designer plugin failure shall not crash the entire Studio Shell.

The host shall:

- isolate plugin errors;
- display fallback;
- preserve draft;
- record telemetry;
- allow support diagnosis.

---

## 97. Validation Provider Failure

A failed mandatory validator blocks progression.

A failed optional validator produces governed degraded behavior only if policy allows.

---

## 98. Preview Provider Failure

Preview failure shall not alter draft lifecycle.

It shall return traceable error and preserve input.

---

## 99. Publication Failure

Publication failure shall not create an active partial package.

---

## 100. Metadata Service Failure

If Metadata Service is unavailable:

- drafts remain editable where safe;
- publication or activation may pause;
- runtime continues using existing packages;
- users receive accurate status.

---

# Part XX — Dependency Rules

---

## 101. Allowed Dependencies

- frontend depends on Studio REST APIs;
- Studio domain depends on registry abstractions;
- validation depends on registered providers;
- preview depends on preview-safe platform APIs;
- publication depends on immutable package storage and Metadata Service;
- activation depends on Metadata Service;
- Studio depends on Audit Service;
- Integration designers depend on Integration Hub contracts.

---

## 102. Prohibited Dependencies

- frontend directly accessing databases;
- runtime accessing Draft Workspace Store;
- Product Studio writing domain databases;
- plugins bypassing Studio APIs;
- validation providers mutating artifact content silently;
- preview calling production mutation endpoints;
- tenant overlay modifying another tenant;
- direct secret retrieval by frontend plugins;
- Studio owning connector runtime execution.

---

## 103. Dependency Matrix

| From | To | Allowed | Notes |
|---|---|---:|---|
| Studio UI | Studio APIs | Yes | Primary interface |
| Studio UI | Database | No | Prohibited |
| Designer Plugin | Designer Host Services | Yes | Governed contract |
| Designer Plugin | Arbitrary backend | No | Must use registered API |
| Draft Workspace | Runtime Service | No | Runtime separation |
| Validation Coordinator | Validator Provider | Yes | Registered only |
| Preview Coordinator | Engine Preview API | Yes | Side-effect-free |
| Publication | Package Store | Yes | Immutable package |
| Publication | Domain Database | No | Prohibited |
| Activation | Metadata Service | Yes | Runtime activation |
| Tenant Plugin | Other Tenant Draft | No | Isolation |
| AI Assistant | Draft Suggestion API | Yes | Advisory only |
| AI Assistant | Production Domain Mutation | No | Prohibited |

---

# Part XXI — Service Granularity

---

## 104. Initial Deployment Granularity

Logical capabilities need not become separate deployable services immediately.

An initial implementation may combine:

- Workspace Management;
- Artifact Lifecycle;
- Review and Approval;
- Registry APIs;
- Publication Coordination;

inside one well-modularized Studio backend.

Preview workers, document generation, and heavy validation may deploy separately.

---

## 105. Split Criteria

A logical capability may become an independent deployment when:

- scaling differs;
- security privilege differs;
- availability differs;
- change cadence differs;
- ownership differs;
- resource use differs;
- failure isolation is needed.

---

## 106. Modular Monolith Option

A modular monolith is acceptable for the first Studio backend when:

- modules have strict boundaries;
- databases are not shared with other platform services;
- internal dependencies are controlled;
- module tests exist;
- extraction path is preserved.

---

# Part XXII — Implementation Sequencing

---

## 107. Phase 1 — Studio Foundation

Deliver:

- Studio Shell;
- authentication and tenant context;
- workspace management;
- artifact lifecycle;
- revision management;
- registry foundation;
- audit;
- basic validation.

---

## 108. Phase 2 — Initial Designers

Deliver:

- Product Designer;
- Form Designer;
- Field Designer;
- Rule Designer;
- Decision Table Designer;
- component palette.

---

## 109. Phase 3 — Preview and Publication

Deliver:

- preview sessions;
- engine preview adapters;
- scenario library;
- review and approval;
- immutable package creation;
- Metadata Service integration;
- activation request.

---

## 110. Phase 4 — Integration and Workflow Design

Deliver:

- Mapping Designer;
- connector configuration editor;
- workflow designer foundation;
- Temporal-compatible workflow model;
- Integration Hub preview.

---

## 111. Phase 5 — Advanced Governance

Deliver:

- tenant overlays;
- promotion;
- environment policies;
- advanced impact analysis;
- migration providers;
- AI-assisted authoring;
- generated documentation.

---

# Part XXIII — Testing Strategy Overview

---

## 112. Test Categories

- frontend component tests;
- plugin contract tests;
- REST contract tests;
- workspace and lifecycle tests;
- revision conflict tests;
- validation tests;
- preview side-effect tests;
- publication atomicity tests;
- activation tests;
- tenant isolation tests;
- security tests;
- migration tests;
- observability tests.

---

## 113. Architecture Fitness Functions

Automated controls should verify:

- runtime cannot access draft storage;
- every artifact type has schema, owner, designer, validator, and runtime provider;
- every plugin declares compatibility;
- publication requires passing validation;
- approval is bound to an exact revision;
- activation references an immutable package;
- no artifact contains secret values;
- every preview provider is marked side-effect-safe;
- tenant-scoped data includes tenant ID;
- no frontend plugin directly calls unregistered backend endpoints;
- every privileged action emits audit;
- every package has a content hash.

---

# Part XXIV — Risks and Trade-Offs

---

## 114. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| PST-ARCH-001 | Studio backend becomes monolith without boundaries | Slow change | Strict modules and extraction criteria |
| PST-ARCH-002 | Plugin API changes frequently | Plugin instability | Versioned contracts |
| PST-ARCH-003 | Registries become inconsistent | Runtime failures | Compatibility validation |
| PST-ARCH-004 | Preview differs from runtime | False confidence | Production-compatible adapters |
| PST-ARCH-005 | Publication spans many systems | Partial state | Coordinated reliable process |
| PST-ARCH-006 | Tenant overlays become uncontrolled | Fragmentation | Overlay schema and governance |
| PST-ARCH-007 | Validation providers are slow | Poor UX | Async validation and caching |
| PST-ARCH-008 | Dependency graph is incomplete | Unsafe publication | Mandatory dependency extraction |
| PST-ARCH-009 | Frontend plugin leaks data | Security breach | Host sandbox and API restrictions |
| PST-ARCH-010 | AI suggestions bypass review | Incorrect artifacts | Advisory-only workflow |
| PST-ARCH-011 | Designer and runtime versions diverge | Incompatibility | Registry compatibility rules |
| PST-ARCH-012 | Product Studio becomes runtime dependency | Production outage | Package-store separation |

---

## 115. Trade-Offs

### 115.1 Single Backend versus Multiple Services

A single modular backend accelerates early delivery.

Separate services improve scaling and isolation later.

The architecture permits staged extraction.

### 115.2 Generic Shell versus Rich Domain Experience

A generic shell reduces duplication.

Domain plugins provide specialized UX and validation.

### 115.3 Synchronous versus Asynchronous Validation

Synchronous validation improves immediate feedback.

Asynchronous validation supports expensive checks.

Both are required.

### 115.4 Central Registry versus Plugin Autonomy

Central registries improve governance and compatibility.

Plugins retain implementation autonomy behind stable contracts.

---

# Part XXV — Decisions Confirmed

---

## 116. Logical Architecture Decisions

This document confirms:

1. Product Studio uses a generic Studio Shell and governed designer plugins.
2. Studio backend owns design-time lifecycle.
3. Mutable drafts are separate from published packages.
4. Runtime never accesses draft storage.
5. Artifact types, plugins, components, validators, runtime providers, and migrations are registered.
6. Validation is coordinated through layered providers.
7. Preview uses production-compatible but side-effect-safe adapters.
8. Approval is bound to an exact revision and dependency snapshot.
9. Publication creates an immutable package.
10. Activation is separate and delegated to Metadata Service.
11. Tenant overlays reference controlled baselines.
12. Product Studio uses REST APIs.
13. Integration Hub owns connector runtime.
14. AI assistance is advisory.
15. An initial modular Studio backend is acceptable with strict boundaries.

---

# Part XXVI — Follow-On Documents

---

## 117. Planned Documents

The next Product Studio documents are:

1. `product-studio/03-artifact-model.md`
2. `product-studio/04-designer-plugin-contract.md`
3. `product-studio/05-component-registry.md`
4. `product-studio/06-preview-and-simulation.md`
5. `product-studio/07-publication-and-promotion.md`
6. `product-studio/08-studio-security-model.md`
7. `product-studio/09-studio-data-model.md`
8. `product-studio/10-studio-api-contracts.md`
9. `product-studio/11-studio-frontend-architecture.md`
10. `product-studio/12-studio-test-strategy.md`
11. `product-studio/13-studio-delivery-roadmap.md`

---

# Part XXVII — Review and Approval

---

## 118. Review Questions

1. Are logical layers complete?
2. Is the Studio Shell sufficiently generic?
3. Is the plugin model clear?
4. Are frontend and backend responsibilities separated?
5. Are Workspace and Artifact aggregates appropriate?
6. Are revision and lifecycle rules complete?
7. Are registries sufficient?
8. Is validation layered correctly?
9. Is preview safely isolated?
10. Are review and approval models complete?
11. Is publication reliable?
12. Is activation separated from publication?
13. Are security and tenant boundaries complete?
14. Is data ownership clear?
15. Are dependencies controlled?
16. Is initial service granularity practical?
17. Is implementation sequencing realistic?
18. Are fitness functions enforceable?
19. Are risks and trade-offs explicit?
20. Are follow-on documents correctly sequenced?

---

## 119. Approval Criteria

This document may move from `Draft` to `Review` when:

- layer model is accepted;
- top-level component model is accepted;
- frontend, application, domain, registry, validation, preview, review, publication, activation, security, tenancy, data, integration, observability, failure, dependency, and delivery models are accepted.

This document may move from `Review` to `Approved` when:

- Product Studio Architect approves;
- Enterprise Platform Architect approves;
- Frontend Architect approves;
- Metadata Architect approves;
- Security Architect approves;
- Data Architect approves;
- Integration Architect approves;
- Domain Architects approve;
- initial module ownership is assigned;
- the initial Studio backend granularity is approved;
- required Product Studio ADRs are accepted.

---

## 120. References

### 120.1 Repository References

- [`01-studio-vision.md`](./01-studio-vision.md)
- foundation and architecture documents listed in Section 2;
- `03-artifact-model.md`;
- `04-designer-plugin-contract.md`;
- `05-component-registry.md`;
- `06-preview-and-simulation.md`;
- `07-publication-and-promotion.md`.

### 120.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Clean Architecture by Robert C. Martin
- JSON Schema
- OpenAPI Specification
- OpenTelemetry
- React
- TypeScript
- Mantine UI
- Temporal durable-execution principles
