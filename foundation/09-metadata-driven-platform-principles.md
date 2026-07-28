# Metadata-Driven Platform Principles
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the principles, structures, lifecycle rules, ownership model, execution boundaries, and governance requirements for metadata-driven behavior in the Metadata-Driven Enterprise Digital Platform.

The platform shall support configurable business and technical behavior without sacrificing:

- domain integrity;
- type safety;
- security;
- tenant isolation;
- auditability;
- deterministic execution;
- compatibility;
- operational reliability;
- long-term maintainability.

Metadata shall be treated as governed software.

It shall not be treated as unstructured configuration, editable production data, or a shortcut around domain modeling.

This document establishes:

- what qualifies as metadata;
- which behaviors are suitable for metadata;
- which behaviors must remain in domain code;
- the canonical artifact model;
- artifact taxonomy;
- metadata ownership;
- schema governance;
- versioning;
- publication;
- activation;
- effective dating;
- dependency management;
- tenant overlays;
- runtime resolution;
- execution traceability;
- compatibility;
- migration;
- security;
- testing;
- deployment;
- observability;
- anti-patterns;
- future extension mechanisms.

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
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)

The platform vision defines metadata-driven behavior as a core strategic capability.

The architecture principles require published metadata to be immutable, deterministic, governed, and separated between design-time and runtime.

The domain and platform boundary document requires domains to retain ownership of business meaning and invariants.

The design-time/runtime document defines the artifact lifecycle and execution separation.

This document provides the detailed metadata doctrine that all metadata services, designers, runtime engines, domain extensions, and tenant overlays shall follow.

---

## 3. Metadata-Driven, Not Metadata-Only

### 3.1 Principle

The platform SHALL be metadata-driven where variability is expected and valuable.

The platform SHALL NOT attempt to express every behavior as metadata.

### 3.2 Rationale

Metadata is valuable when it allows authorized change without rebuilding unrelated software.

Metadata becomes harmful when it replaces:

- clear domain models;
- strongly typed invariants;
- complex algorithms;
- infrastructure code;
- security boundaries;
- transactional consistency;
- specialized user experiences.

### 3.3 Architecture Position

The target architecture combines:

- typed domain code;
- application services;
- generic runtime engines;
- metadata artifacts;
- REST contracts;
- Kafka events;
- Temporal workflows;
- explicit extension points.

Metadata is one architectural mechanism among several.

---

## 4. Metadata Suitability Decision Model

A candidate behavior shall be evaluated before being implemented as metadata.

```mermaid
flowchart TD
    Start["Candidate Behavior"]
    Varies{"Expected to vary by product, tenant, jurisdiction, channel, or time?"}
    Author{"Requires authorized non-developer authoring?"}
    Deterministic{"Can execution be deterministic and bounded?"}
    Invariant{"Is it a core aggregate invariant?"}
    Schema{"Can it be represented by a governed schema?"}
    Testable{"Can it be tested before publication?"}
    Metadata["Implement as Metadata"]
    Code["Implement as Typed Code"]
    Hybrid["Use Hybrid Code + Metadata"]
    Review["Architecture Review"]

    Start --> Varies
    Varies -- No --> Code
    Varies -- Yes --> Author
    Author -- Yes --> Deterministic
    Author -- No --> Invariant
    Invariant -- Yes --> Code
    Invariant -- No --> Deterministic
    Deterministic -- No --> Code
    Deterministic -- Yes --> Schema
    Schema -- No --> Hybrid
    Schema -- Yes --> Testable
    Testable -- Yes --> Metadata
    Testable -- No --> Review
    Review --> Hybrid
```

### 4.1 Suitable Metadata Characteristics

A behavior is a strong metadata candidate when:

- it changes more often than the runtime engine;
- it varies by tenant, product, jurisdiction, channel, locale, or effective date;
- business or domain specialists need to author it;
- it can be represented through a constrained schema;
- it can be validated before publication;
- it can be executed deterministically;
- it can be versioned independently;
- it does not require direct database access;
- it does not own a domain aggregate;
- it can produce an explainable result.

### 4.2 Unsuitable Metadata Characteristics

A behavior should remain in code when:

- it enforces a fundamental aggregate invariant;
- it requires unrestricted algorithms or libraries;
- it depends on complex transactional state;
- it requires direct infrastructure access;
- it cannot be bounded safely;
- it cannot be versioned independently;
- it cannot be tested before activation;
- it has no meaningful business-authoring requirement;
- expressing it as metadata would create a hidden programming language.

### 4.3 Hybrid Pattern

A hybrid design may use:

- metadata to select a strategy;
- typed code to execute the strategy;
- metadata to provide parameters;
- domain code to enforce final validity;
- metadata to define workflow shape;
- Activities to perform typed operations;
- metadata to define rules;
- domain services to apply business effects.

---

# Part I — Metadata Definition and Taxonomy

---

## 5. Metadata Definition

Metadata is a versioned, governed, machine-readable artifact that describes configurable structure, behavior, presentation, policy, integration, or execution.

Metadata is not ordinary business data.

### 5.1 Metadata Examples

- product definition;
- form definition;
- field definition;
- rule set;
- decision table;
- workflow definition;
- expression;
- mapping;
- notification template;
- document template;
- report definition;
- dashboard definition;
- reference data;
- localization bundle;
- API definition;
- connector configuration schema;
- AI prompt template;
- AI policy.

### 5.2 Business Data Examples

- policy;
- endorsement;
- claim;
- customer;
- invoice;
- payment;
- user session;
- workflow instance;
- notification delivery attempt.

### 5.3 Configuration Examples

- service timeout;
- database connection;
- feature entitlement;
- environment endpoint;
- log level;
- tenant quota.

### 5.4 Secret Examples

- password;
- private key;
- API credential;
- signing secret;
- access token.

Metadata, business data, configuration, and secrets shall remain distinct.

---

## 6. Metadata Artifact Categories

### 6.1 Structural Metadata

Defines structure.

Examples:

- forms;
- fields;
- groups;
- layouts;
- schemas;
- data types;
- relationships.

### 6.2 Behavioral Metadata

Defines executable behavior.

Examples:

- rules;
- decisions;
- expressions;
- workflows;
- routing;
- calculations;
- mappings.

### 6.3 Presentation Metadata

Defines user-facing representation.

Examples:

- labels;
- layouts;
- help text;
- display rules;
- localization;
- formatting;
- accessibility attributes.

### 6.4 Integration Metadata

Defines technical adaptation.

Examples:

- mapping;
- transformation;
- connector configuration;
- REST schema;
- event schema;
- routing policy;
- retry policy.

### 6.5 Communication Metadata

Defines outbound content and delivery behavior.

Examples:

- notification templates;
- recipient rules;
- document templates;
- content fragments;
- delivery channel policy.

### 6.6 Analytical Metadata

Defines information presentation and aggregation.

Examples:

- report definition;
- dashboard definition;
- dataset binding;
- dimensions;
- measures;
- filters.

### 6.7 Governance Metadata

Defines policy and control.

Examples:

- approval policy;
- retention policy;
- feature entitlement;
- publication policy;
- AI policy;
- data classification policy.

### 6.8 Domain Metadata

Defines domain-specific configurable meaning.

Insurance examples:

- insurance product version;
- coverage definition;
- commitment definition;
- underwriting question set;
- endorsement type configuration.

Domain metadata is governed by the Metadata Platform but interpreted by the owning domain.

---

## 7. Canonical Artifact Envelope

Every metadata artifact SHALL use a canonical envelope.

```mermaid
classDiagram
    class MetadataArtifactEnvelope {
        +UUID artifactId
        +String namespace
        +String artifactType
        +String name
        +String description
        +String ownerContext
        +String semanticVersion
        +String schemaVersion
        +ArtifactStatus status
        +TenantScope tenantScope
        +Instant effectiveFrom
        +Instant effectiveTo
        +String locale
        +String channel
        +String contentHash
        +String engineCompatibility
        +String securityClassification
        +Map labels
        +List dependencies
        +Object content
        +Provenance provenance
    }

    class ArtifactDependency {
        +UUID targetArtifactId
        +String targetVersion
        +String dependencyType
        +Boolean optional
    }

    class Provenance {
        +UUID createdBy
        +Instant createdAt
        +UUID approvedBy
        +Instant approvedAt
        +UUID publishedBy
        +Instant publishedAt
        +String sourceEnvironment
    }

    MetadataArtifactEnvelope "1" --> "0..*" ArtifactDependency
    MetadataArtifactEnvelope "1" --> "1" Provenance
```

### 7.1 Required Envelope Fields

| Field | Purpose |
|---|---|
| `artifactId` | Stable artifact identity |
| `namespace` | Ownership and naming boundary |
| `artifactType` | Runtime and schema classification |
| `name` | Human-readable identity |
| `ownerContext` | Accountable bounded context |
| `semanticVersion` | Artifact version |
| `schemaVersion` | Artifact schema version |
| `status` | Lifecycle state |
| `tenantScope` | Global, tenant, or overlay scope |
| `contentHash` | Integrity verification |
| `engineCompatibility` | Runtime compatibility |
| `securityClassification` | Protection policy |
| `dependencies` | Explicit artifact references |
| `content` | Type-specific payload |
| `provenance` | Authoring and publication evidence |

### 7.2 Optional Envelope Fields

May include:

- effective dates;
- locale;
- channel;
- product version;
- jurisdiction;
- tags;
- feature entitlement;
- deprecation information;
- replacement artifact;
- rollout group.

---

# Part II — Naming and Identity

---

## 8. Artifact Identity

Artifact identity shall remain stable across versions.

### 8.1 Artifact Identifier

`artifactId` is an immutable technical identifier.

### 8.2 Artifact Key

A human-readable key may include:

```text
{namespace}:{artifactType}:{artifactKey}
```

Example:

```text
insurance.motor:rule:driver-eligibility
```

### 8.3 Namespace Rules

Namespaces shall represent ownership and avoid collisions.

Examples:

- `platform.identity`;
- `platform.workflow`;
- `platform.notification`;
- `insurance.motor`;
- `insurance.claims`;
- `tenant.acme.insurance.motor`.

### 8.4 Naming Constraints

Names shall:

- be stable;
- avoid environment names;
- avoid tenant names unless tenant-owned;
- avoid ambiguous abbreviations;
- identify business meaning;
- not encode mutable status.

---

## 9. Artifact Type Registration

Every artifact type shall be registered.

### 9.1 Registration Requires

- artifact-type key;
- owner;
- schema;
- schema version;
- lifecycle rules;
- dependency rules;
- runtime provider;
- validation provider;
- preview provider;
- compatibility policy;
- security classification defaults;
- tenant behavior;
- migration strategy;
- documentation.

### 9.2 Registration Boundary

Registration does not automatically make a domain artifact type a platform concept.

For example, `insurance-coverage-definition` may be registered in the platform registry while remaining owned and interpreted by Insurance Core.

---

# Part III — Schema Governance

---

## 10. Schema-First Metadata

Every metadata artifact type SHALL have a formal schema.

### 10.1 Schema Responsibilities

The schema shall define:

- required fields;
- allowed fields;
- data types;
- enumerations;
- nested structures;
- references;
- constraints;
- extension points;
- default values;
- deprecation;
- compatibility behavior.

### 10.2 Schema Technology

The initial standard should use JSON Schema for JSON-based metadata.

Other representations may be introduced through an ADR when necessary.

### 10.3 Schema Validation

Schema validation shall occur:

- during editing;
- before preview;
- before review;
- before publication;
- during promotion;
- before runtime activation;
- during package loading.

---

## 11. Semantic Validation

Schema validity does not guarantee semantic correctness.

Semantic validation shall detect:

- invalid references;
- circular dependencies;
- unreachable workflow steps;
- conflicting rules;
- duplicate decision rows;
- unsupported functions;
- invalid effective dates;
- incompatible runtime versions;
- forbidden side effects;
- tenant-policy violations;
- inaccessible document variables;
- invalid mapping paths;
- unsafe AI tools.

---

## 12. Schema Evolution

### 12.1 Schema Versioning

Artifact schema versions shall be independent of artifact content versions.

Example:

- artifact version: `3.2.0`;
- schema version: `2.1`.

### 12.2 Compatibility Categories

- backward compatible;
- forward compatible;
- fully compatible;
- breaking;
- migration required.

### 12.3 Schema Evolution Rules

A schema change shall:

- identify compatibility;
- provide migration when required;
- preserve old published artifacts;
- define runtime support window;
- update validation;
- update designers;
- update documentation;
- include tests.

### 12.4 Old Artifact Support

Published artifacts shall remain executable for the approved support period.

A schema upgrade shall not silently rewrite historical packages.

---

# Part IV — Versioning

---

## 13. Artifact Versioning

Artifact versions shall follow semantic versioning unless an artifact type defines a stricter domain policy.

### 13.1 Version Meaning

| Change | Version Type |
|---|---|
| Breaking content contract | Major |
| Backward-compatible behavior addition | Minor |
| Correction without contract change | Patch |

### 13.2 Version Immutability

Once published, a version cannot change.

### 13.3 Version References

Dependencies shall reference:

- exact version;
- approved version range where explicitly supported;
- compatibility rule.

Production packages should lock dependencies to exact versions.

### 13.4 Version Lineage

Each version shall reference:

- previous version;
- source draft revision;
- migration source where relevant;
- superseding version;
- replacement artifact if retired.

---

## 14. Effective Dating

Version and effective date are different concepts.

A version identifies artifact content.

Effective dating identifies when that version is eligible for use.

### 14.1 Effective Date Fields

- effective from;
- effective to;
- publication date;
- activation date;
- retirement date.

### 14.2 Temporal Rules

- future-dated activation is allowed;
- overlapping activation requires explicit priority rules;
- retroactive activation requires elevated approval;
- historical execution retains original version reference;
- effective-date changes create new activation records, not content mutation.

---

# Part V — Lifecycle

---

## 15. Artifact Lifecycle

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
    Active --> Suspended
    Suspended --> Active
    Active --> Superseded
    Published --> Withdrawn
    Superseded --> Retired
    Withdrawn --> Retired
    Retired --> [*]
```

### 15.1 Draft

Mutable and not production-resolvable.

### 15.2 Validating

Under automated and semantic validation.

### 15.3 Review

Under human or policy review.

### 15.4 Approved

Approved for publication but not yet immutable.

### 15.5 Published

Immutable and available for promotion.

### 15.6 Active

Eligible for runtime resolution.

### 15.7 Suspended

Temporarily not resolvable for new execution.

### 15.8 Superseded

Replaced for new execution but still historically valid.

### 15.9 Withdrawn

Published but removed before normal activation or due to identified defect.

### 15.10 Retired

Not available for new execution and retained only according to history and retention policy.

---

## 16. Publication

Publication shall perform:

1. final schema validation;
2. semantic validation;
3. dependency resolution;
4. compatibility validation;
5. security validation;
6. tenant-policy validation;
7. compilation or optimization where applicable;
8. dependency locking;
9. immutable package creation;
10. integrity hash generation;
11. provenance recording;
12. package storage;
13. version registration;
14. publication event;
15. audit recording.

---

## 17. Promotion and Activation

Promotion transfers an immutable package.

Activation selects where and when it can execute.

### 17.1 Promotion Shall Preserve

- artifact ID;
- version;
- schema version;
- package content;
- content hash;
- dependencies;
- provenance;
- approval evidence.

### 17.2 Activation May Add

- tenant scope;
- environment;
- effective date;
- channel;
- locale;
- rollout group;
- feature entitlement;
- overlay priority.

---

# Part VI — Dependencies

---

## 18. Dependency Types

Metadata dependencies may include:

- required artifact;
- optional artifact;
- runtime engine;
- extension function;
- schema;
- lookup;
- template fragment;
- rule;
- decision;
- expression;
- workflow;
- mapping;
- connector;
- report dataset;
- feature entitlement.

### 18.1 Dependency Graph

```mermaid
flowchart LR
    Product["Product Version"]
    Form["Form"]
    Field["Field Definitions"]
    Rule["Rule Set"]
    Decision["Decision Table"]
    Workflow["Workflow"]
    Document["Document Template"]
    Notification["Notification Template"]
    Mapping["Integration Mapping"]
    Lookup["Reference Data"]

    Product --> Form
    Form --> Field
    Form --> Rule
    Product --> Decision
    Product --> Workflow
    Workflow --> Rule
    Workflow --> Decision
    Workflow --> Document
    Workflow --> Notification
    Mapping --> Lookup
    Rule --> Lookup
```

### 18.2 Dependency Rules

- dependencies shall be explicit;
- circular dependencies shall be rejected unless an artifact type explicitly supports them;
- production packages shall lock dependencies;
- deletion shall be blocked while referenced;
- promotion shall verify dependency availability;
- runtime shall not silently substitute incompatible versions.

---

## 19. Impact Analysis

Before publication or retirement, the platform shall identify:

- dependent artifacts;
- active tenants;
- active workflows;
- domain products;
- reports;
- documents;
- integrations;
- extension providers;
- runtime-engine requirements.

Impact analysis shall support:

- direct dependencies;
- transitive dependencies;
- tenant overlays;
- historical references;
- future-dated activations.

---

# Part VII — Tenant Metadata and Overlays

---

## 20. Tenant Metadata Model

Metadata may be:

- global;
- domain-global;
- tenant-specific;
- tenant-overlay;
- environment-specific where permitted;
- jurisdiction-specific;
- locale-specific;
- channel-specific.

### 20.1 Tenant Overlay Principle

Tenant overlays shall modify only explicitly allowed parts of a base artifact.

### 20.2 Overlay Requirements

Every overlay shall define:

- tenant;
- base artifact ID;
- base artifact version;
- overlay version;
- allowed override scope;
- effective dates;
- priority;
- compatibility;
- approval;
- content hash;
- provenance.

### 20.3 Overlay Resolution

```mermaid
sequenceDiagram
    autonumber
    participant Consumer
    participant Resolver
    participant Activation
    participant Base as Base Package
    participant Overlay as Tenant Overlay
    participant Cache

    Consumer->>Resolver: Resolve artifact for tenant
    Resolver->>Activation: Resolve base and overlay activations
    Activation-->>Resolver: Exact versions
    Resolver->>Base: Load base package
    Resolver->>Overlay: Load tenant overlay
    Resolver->>Resolver: Validate allowed override scope
    Resolver->>Resolver: Compose deterministic effective artifact
    Resolver->>Cache: Cache by tenant and exact versions
    Resolver-->>Consumer: Effective artifact and lineage
```

### 20.4 Overlay Prohibitions

- arbitrary JSON patching;
- hidden code branches;
- override of protected security fields;
- override of domain invariants;
- use against incompatible base version;
- omission of tenant in cache key;
- mutation of base artifact.

---

## 21. Overlay Precedence

Precedence shall be explicit.

A possible order is:

1. platform default;
2. domain default;
3. jurisdiction overlay;
4. tenant overlay;
5. channel overlay;
6. locale overlay.

This order is illustrative and shall be formalized by artifact type.

Runtime resolution shall return the full lineage of applied layers.

---

# Part VIII — Runtime Execution

---

## 22. Runtime Resolution

Runtime resolution shall be deterministic.

### 22.1 Resolution Context

May include:

- tenant;
- domain;
- namespace;
- artifact type;
- artifact ID;
- exact version;
- product version;
- effective date;
- jurisdiction;
- locale;
- channel;
- environment;
- feature entitlement.

### 22.2 Resolution Result

Shall include:

- final artifact version;
- base version;
- overlay versions;
- content hash;
- dependencies;
- engine compatibility;
- activation references;
- trace metadata.

### 22.3 Runtime Prohibitions

Runtime shall not:

- load drafts;
- select undefined latest versions;
- edit artifact content;
- bypass compatibility checks;
- ignore tenant context;
- silently skip missing dependencies;
- execute unsupported schema versions.

---

## 23. Runtime Caching

Published immutable artifacts are suitable for caching.

### 23.1 Cache Key

A key shall include all resolution dimensions.

Example:

```text
tenant:{tenantId}:artifact:{artifactId}:version:{version}:overlay:{overlayVersion}:locale:{locale}:channel:{channel}
```

### 23.2 Cache Policy

- immutable entries;
- content-hash verification;
- bounded retention;
- tenant-aware namespace;
- version-aware invalidation;
- metrics;
- cache warming for critical artifacts;
- degraded-mode policy.

### 23.3 Cache Invalidation

New publication does not invalidate an old immutable version.

Activation changes may invalidate resolution aliases, not versioned package entries.

---

## 24. Rule Metadata

Rule metadata shall define:

- inputs;
- outputs;
- variable types;
- conditions;
- actions;
- reason codes;
- priority;
- effective dates;
- execution limits;
- test cases;
- dependencies.

Rule metadata shall not contain:

- direct database queries;
- arbitrary network calls;
- unrestricted scripts;
- domain persistence operations.

---

## 25. Decision Metadata

Decision metadata shall define:

- input contract;
- output contract;
- rows or nodes;
- hit policy;
- priority;
- reason codes;
- test cases;
- explainability requirements;
- effective dates.

---

## 26. Workflow Metadata

Workflow metadata may define:

- workflow type;
- steps;
- transitions;
- timers;
- human tasks;
- activity references;
- rule references;
- decision references;
- signals;
- cancellation;
- compensation;
- escalation;
- version.

Temporal provides durable runtime execution.

Workflow metadata shall not contain authoritative domain state.

---

## 27. Expression Metadata

Expression metadata shall define:

- typed inputs;
- typed result;
- expression body;
- allowed functions;
- execution limits;
- null policy;
- date/time policy;
- tests.

---

## 28. Mapping Metadata

Mapping metadata shall define:

- source schema;
- target schema;
- mappings;
- transformations;
- defaults;
- reference-data lookups;
- validation;
- error handling;
- test cases.

Mapping metadata shall not decide domain validity.

---

## 29. Document and Notification Metadata

Document and notification metadata shall define:

- template;
- variables;
- fragments;
- localization;
- conditions;
- channel;
- branding;
- classification;
- recipient rules;
- preview behavior;
- delivery policy.

Secrets and real provider credentials shall not be included.

---

# Part IX — Domain Metadata

---

## 30. Domain Metadata Ownership

Domain metadata is governed by the platform but owned semantically by the domain.

### 30.1 Domain Responsibilities

The domain shall define:

- schema semantics;
- validation;
- runtime interpretation;
- business ownership;
- domain compatibility;
- effective-date policy;
- migration;
- domain tests.

### 30.2 Platform Responsibilities

The platform shall provide:

- identity;
- versioning;
- lifecycle;
- publication;
- activation;
- dependency management;
- tenant scope;
- audit;
- package storage;
- runtime resolution.

---

## 31. Insurance Product Metadata

Insurance product metadata may include:

- product identifier;
- product edition;
- coverage definitions;
- commitment definitions;
- questions;
- forms;
- underwriting rules;
- decisions;
- workflows;
- mappings;
- documents;
- notifications;
- effective dates.

Insurance Core shall interpret this metadata.

The Metadata Service shall not decide:

- whether a coverage is legally valid;
- whether a policy may be issued;
- how premium must be calculated;
- whether an endorsement is allowed.

---

# Part X — APIs and Events

---

## 32. Metadata APIs

### 32.1 Design APIs

```http
POST /api/v1/metadata/artifacts
GET /api/v1/metadata/artifacts/{artifactId}
PUT /api/v1/metadata/artifacts/{artifactId}/draft
POST /api/v1/metadata/artifacts/{artifactId}/validate
POST /api/v1/metadata/artifacts/{artifactId}/submit-review
POST /api/v1/metadata/artifacts/{artifactId}/approve
POST /api/v1/metadata/artifacts/{artifactId}/publish
```

### 32.2 Runtime APIs

```http
POST /api/v1/runtime/artifacts/resolve
GET /api/v1/runtime/artifacts/{artifactId}/versions/{version}
GET /api/v1/runtime/artifacts/{artifactId}/versions/{version}/dependencies
```

### 32.3 Administrative APIs

```http
POST /api/v1/metadata/activations
POST /api/v1/metadata/activations/{activationId}/suspend
POST /api/v1/metadata/activations/{activationId}/resume
POST /api/v1/metadata/promotions
GET /api/v1/metadata/impact-analysis
```

All APIs shall use REST and OpenAPI.

---

## 33. Metadata Events

| Event | Meaning |
|---|---|
| `MetadataArtifactCreated.v1` | Artifact identity created |
| `MetadataArtifactValidated.v1` | Validation completed |
| `MetadataArtifactApproved.v1` | Candidate approved |
| `MetadataArtifactPublished.v1` | Immutable version published |
| `MetadataArtifactPromoted.v1` | Package promoted |
| `MetadataArtifactActivated.v1` | Version activated |
| `MetadataArtifactSuspended.v1` | Activation suspended |
| `MetadataArtifactSuperseded.v1` | Version superseded |
| `MetadataArtifactRetired.v1` | Version retired |
| `MetadataSchemaPublished.v1` | Artifact schema version published |

### 33.1 Event Requirements

Every event shall include:

- artifact ID;
- artifact type;
- version;
- tenant scope;
- owner;
- timestamp;
- correlation ID;
- content hash where relevant;
- event schema version.

---

# Part XI — Security

---

## 34. Metadata Security Model

Metadata may contain commercially sensitive or security-relevant information.

### 34.1 Security Controls

- role-based access;
- attribute-based access;
- tenant scope;
- artifact-type permissions;
- environment permissions;
- separation of duties;
- classification;
- encryption;
- audit;
- export control;
- publication approval.

### 34.2 High-Risk Artifact Types

May include:

- authorization policy;
- pricing rule;
- underwriting decision;
- integration mapping;
- AI prompt;
- retention policy;
- notification containing regulated text;
- document template;
- workflow with financial effects.

### 34.3 Secret References

Artifacts may reference secret identifiers.

They shall not contain secret values.

### 34.4 Malicious Metadata Protection

Validation and runtime shall prevent:

- code injection;
- expression escape;
- path traversal;
- unbounded recursion;
- unbounded loops;
- resource exhaustion;
- unauthorized function calls;
- unsafe template evaluation;
- external endpoint injection.

---

# Part XII — Testing

---

## 35. Metadata Test Model

Every executable artifact type shall support tests.

### 35.1 Test Case Structure

```mermaid
classDiagram
    class MetadataTestCase {
        +UUID testId
        +String name
        +Object input
        +Object expectedOutput
        +List expectedReasons
        +List expectedErrors
        +String tenantContext
        +Instant effectiveDate
        +String runtimeVersion
    }
```

### 35.2 Test Categories

- positive;
- negative;
- boundary;
- tenant;
- effective-date;
- localization;
- security;
- compatibility;
- performance;
- regression;
- dependency failure.

### 35.3 Publication Gate

Required tests shall pass before publication.

The required test level may vary by artifact risk classification.

---

## 36. Runtime Contract Tests

Runtime providers shall test:

- schema compatibility;
- deterministic execution;
- exact version resolution;
- resource limits;
- trace generation;
- tenant isolation;
- unsupported version rejection;
- dependency failure behavior.

---

# Part XIII — Deployment and Operations

---

## 37. Metadata Deployment Model

Metadata moves independently from application binaries but remains compatible with them.

### 37.1 Deployment Units

- artifact schema;
- designer plugin;
- runtime provider;
- artifact package;
- activation record;
- migration tool.

### 37.2 Docker Compose Services

The metadata capability may include:

- metadata-service;
- schema-registry;
- publication-service;
- activation-service;
- artifact-package-store;
- runtime-resolver;
- validation-service;
- preview-coordinator;
- Redis cache;
- PostgreSQL;
- MongoDB where justified;
- object storage;
- Kafka.

### 37.3 Operational Independence

Production runtime shall continue using cached or stored published packages when Product Studio is unavailable.

---

## 38. Observability

### 38.1 Design-Time Metrics

- drafts created;
- validation duration;
- validation failure;
- review duration;
- publication rate;
- publication failure;
- promotion failure;
- activation failure.

### 38.2 Runtime Metrics

- resolution latency;
- cache hit rate;
- package load latency;
- compatibility failure;
- dependency failure;
- execution count by artifact version;
- execution error by artifact version;
- tenant usage.

### 38.3 Audit Correlation

An execution should be traceable to:

- artifact;
- version;
- schema;
- publication;
- activation;
- tenant;
- caller;
- runtime engine;
- execution ID;
- domain outcome.

---

# Part XIV — Migration and Compatibility

---

## 39. Artifact Migration

Migration may be required when:

- schema changes;
- runtime engine changes;
- extension function changes;
- domain semantics change;
- dependency model changes;
- security requirements change.

### 39.1 Migration Principles

- migration shall be explicit;
- original package shall remain immutable;
- migrated artifact receives a new version;
- migration tool version shall be recorded;
- validation shall run after migration;
- approval may be required;
- historical execution shall retain original version.

---

## 40. Runtime Compatibility Matrix

A compatibility matrix shall map:

- artifact type;
- schema version;
- runtime provider version;
- designer version;
- migration availability;
- support status.

Example:

| Artifact Type | Schema | Runtime Provider | Status |
|---|---|---|---|
| Rule | 1.x | Rule Engine 1.x–2.x | Supported |
| Rule | 2.x | Rule Engine 2.x | Supported |
| Workflow | 1.x | Workflow Provider 1.x | Maintenance |
| Workflow | 2.x | Workflow Provider 2.x | Current |

---

# Part XV — Anti-Patterns

---

## 41. Prohibited Metadata Anti-Patterns

### 41.1 Universal JSON Blob

One untyped document containing every metadata type is prohibited.

### 41.2 Hidden Programming Language

Metadata shall not evolve into unrestricted scripting.

### 41.3 Mutable Production Artifact

Published versions shall not be edited.

### 41.4 Draft Runtime Execution

Production runtime shall not execute drafts.

### 41.5 Tenant Branches in Code

Tenant-specific behavior shall not be hidden in source-code conditions.

### 41.6 Missing Ownership

Every artifact shall have an accountable owner.

### 41.7 Undefined Latest

Runtime shall not resolve undefined latest versions.

### 41.8 Direct Infrastructure Access

Rules, expressions, and decisions shall not access databases, files, or networks directly.

### 41.9 Metadata as Domain Database

Metadata storage shall not become the authoritative store for policy, claim, billing, or other domain aggregates.

### 41.10 Overlay Without Contract

Tenant overlays shall not patch arbitrary fields.

### 41.11 Environment-Specific Artifact Forks

Environment differences should be configuration or activation, not copied metadata unless formally justified.

### 41.12 Embedded Secrets

Secrets shall not be stored in metadata.

---

# Part XVI — Governance

---

## 42. Metadata Ownership Roles

Each artifact shall identify:

- Business Owner;
- Domain Owner;
- Technical Owner;
- Designer;
- Reviewer;
- Approver;
- Publisher;
- Runtime Provider Owner;
- Security Reviewer where required.

---

## 43. Metadata Governance Board

A Metadata Governance Board or equivalent authority should govern:

- artifact-type registration;
- schema evolution;
- naming;
- compatibility;
- lifecycle policy;
- tenant overlays;
- high-risk artifact approval;
- deprecation;
- migration;
- metrics.

---

## 44. Architecture Review Questions

Every metadata design shall answer:

1. Why is this metadata rather than code?
2. Who owns its meaning?
3. Which schema governs it?
4. Which runtime executes it?
5. How is it tested?
6. How is it versioned?
7. How are dependencies expressed?
8. How is tenant scope enforced?
9. How is it activated?
10. How is runtime resolution deterministic?
11. How is it audited?
12. How is it migrated?
13. What is the rollback model?
14. What resource limits apply?
15. What parts may tenants override?
16. Can it bypass domain invariants?
17. Does it contain sensitive information?
18. How does runtime behave if the Metadata Service is unavailable?

---

## 45. Fitness Functions

Automated checks should verify:

- schema presence;
- schema validity;
- owner presence;
- immutable publication;
- exact dependency references;
- no forbidden functions;
- no embedded secrets;
- tenant scope;
- content hash;
- runtime compatibility;
- required tests;
- approval before publication;
- no draft production resolution;
- overlay scope compliance;
- event schema compatibility.

---

# Part XVII — Advantages

---

## 46. Advantages

### 46.1 Faster Controlled Change

Approved behavior can change without rebuilding unrelated services.

### 46.2 Reuse

Artifacts and runtime engines can support multiple products and domains.

### 46.3 Auditability

Every execution references an immutable version.

### 46.4 Tenant Variation

Tenant differences can be governed through overlays.

### 46.5 Explainability

Rules and decisions can expose reason codes and traces.

### 46.6 Independent Evolution

Artifacts and runtime engines can evolve through compatibility contracts.

### 46.7 Low-Code Readiness

Product Studio can provide controlled authoring over the metadata model.

---

# Part XVIII — Limitations and Trade-Offs

---

## 47. Limitations

### 47.1 Governance Complexity

Metadata requires lifecycle, schemas, validation, testing, publication, activation, and migration.

### 47.2 Runtime Complexity

Runtime engines must resolve, cache, validate, and trace artifact versions.

### 47.3 Authoring Complexity

Designers require usable interfaces and understandable validation.

### 47.4 Compatibility Burden

Old artifacts may require long-term runtime support.

### 47.5 Debugging Complexity

Execution may span multiple artifacts and dependencies.

### 47.6 Risk of Overuse

Teams may attempt to move unsuitable domain logic into metadata.

---

## 48. Trade-Off Matrix

| Decision | Benefit | Cost |
|---|---|---|
| Immutable versions | Reproducibility | New version for every correction |
| Explicit dependencies | Impact analysis | More publication work |
| Tenant overlays | Flexible tenancy | Resolution complexity |
| Typed schemas | Safety | Schema evolution burden |
| Runtime caches | Performance | Cache governance |
| Separate artifact and schema versions | Independent evolution | Compatibility matrix |
| Restricted expressions | Security | Less flexibility |
| Domain metadata extensions | Domain adaptability | Plugin governance |

---

# Part XIX — Risks

---

## 49. Metadata Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| META-001 | Metadata replaces domain modeling | Weak invariants | Suitability review |
| META-002 | Schema sprawl | Maintenance burden | Artifact-type governance |
| META-003 | Mutable production content | Audit failure | Immutable packages |
| META-004 | Overlay conflicts | Non-deterministic behavior | Precedence rules |
| META-005 | Runtime incompatibility | Production failure | Compatibility validation |
| META-006 | Embedded secrets | Security breach | Secret references |
| META-007 | Unbounded execution | Resource exhaustion | Runtime limits |
| META-008 | Missing ownership | Incorrect business behavior | Mandatory owners |
| META-009 | Dependency cycles | Publication failure | Graph validation |
| META-010 | Draft leakage | Unapproved execution | Plane isolation |
| META-011 | Cache key omission | Tenant leakage | Tenant-aware keys |
| META-012 | Excessive version retention | Storage growth | Retention policy |

---

# Part XX — Future Extensions

---

## 50. Future Extensions

Future versions may add:

- artifact package signing;
- marketplace distribution;
- tenant self-service publication;
- collaborative branch and merge;
- formal verification;
- automated impact analysis;
- canary activation;
- staged rollout;
- metadata diff semantics;
- AI-assisted artifact generation;
- AI-assisted validation;
- portfolio-scale simulation;
- cross-region package replication;
- certified extension functions;
- metadata lineage visualization;
- policy-as-code integration.

---

## 51. Open Questions

1. Which artifact types are required in the first release?
2. Which schema registry implementation will be selected?
3. Which artifacts use PostgreSQL versus MongoDB versus object storage?
4. How will immutable packages be signed?
5. Which artifacts require compiled representations?
6. What is the tenant overlay precedence model?
7. Which artifact types allow tenant overlays?
8. What is the publication approval matrix?
9. What runtime compatibility window is required?
10. Which metadata types require mandatory automated tests?
11. How will artifact promotion integrate with source control?
12. What is the retention policy for retired versions?
13. Which metrics define metadata platform health?
14. Which artifact types require domain-specific runtime providers?
15. How will large artifact dependency graphs be visualized?
16. How will schema migrations be authored and tested?
17. Which metadata changes require security review?
18. How will metadata packages be exported and imported between tenants?
19. Which parts of an insurance product are platform-generic?
20. Which second domain will validate the metadata model?

---

## 52. References

### 52.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- `10-multi-tenancy-principles.md`
- `11-security-principles.md`
- `12-integration-principles.md`
- `13-data-principles.md`
- `15-ai-readiness-principles.md`
- `16-low-code-principles.md`
- `17-governance-model.md`

### 52.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Clean Architecture by Robert C. Martin
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- Designing Data-Intensive Applications by Martin Kleppmann
- JSON Schema
- OpenAPI Specification
- AsyncAPI Specification
- Docker Compose Specification
- Temporal durable-execution principles
- OpenTelemetry

---

## 53. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- metadata suitability rules are accepted;
- artifact taxonomy is accepted;
- canonical envelope is accepted;
- schema-first governance is accepted;
- versioning and effective dating are accepted;
- lifecycle and publication model are accepted;
- dependency management is accepted;
- tenant overlay model is accepted;
- runtime resolution rules are accepted;
- security and testing controls are accepted;
- metadata anti-patterns are accepted.

This document may move from `Review` to `Approved` when:

- initial artifact types are registered;
- schema ownership is assigned;
- runtime provider ownership is assigned;
- overlay precedence is approved;
- publication APIs are defined;
- compatibility policy is approved;
- retention and migration policies are approved;
- required fitness functions are scheduled or implemented.
