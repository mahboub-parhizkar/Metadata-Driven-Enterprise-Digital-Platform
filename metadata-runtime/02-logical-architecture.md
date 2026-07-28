# Metadata Runtime Logical Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-LOG-002  
Owner: Metadata Runtime Platform Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the logical architecture of Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

Metadata Runtime is the production platform responsible for:

- registering immutable metadata packages;
- maintaining package lifecycle and promotion state;
- maintaining effective-dated activation records;
- resolving exact packages for runtime requests;
- verifying package integrity;
- applying approved tenant overlays;
- enforcing runtime-provider compatibility;
- caching deterministic resolution results;
- exposing administrative and runtime REST APIs;
- publishing lifecycle events;
- preserving rollback and historical interpretation;
- remaining operational independently from Product Studio.

The logical architecture converts the Metadata Runtime vision into concrete subsystem boundaries, responsibilities, data ownership, collaboration patterns, request flows, failure boundaries, deployment units, security controls, event contracts, and extension points.

The architecture is insurance-first but shall support additional domains without changing the shared kernel.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)

It depends on:

- [`../product-studio/03-artifact-model.md`](../product-studio/03-artifact-model.md)
- [`../product-studio/05-component-registry.md`](../product-studio/05-component-registry.md)
- [`../product-studio/07-publication-and-promotion.md`](../product-studio/07-publication-and-promotion.md)
- [`../product-studio/09-studio-data-model.md`](../product-studio/09-studio-data-model.md)
- [`../product-studio/10-studio-api-contracts.md`](../product-studio/10-studio-api-contracts.md)
- [`../product-studio/13-studio-delivery-roadmap.md`](../product-studio/13-studio-delivery-roadmap.md)

It is governed by the platform foundation and architecture documents covering:

- runtime separation;
- metadata-driven design;
- tenancy;
- security;
- integration;
- data;
- cloud-native operation;
- observability;
- disaster recovery;
- governance.

---

## 3. Audience

Primary readers include:

- Metadata Runtime architects;
- enterprise platform architects;
- backend engineers;
- runtime-provider owners;
- Product Studio architects;
- security architects;
- data architects;
- operations engineers;
- quality engineers;
- release engineers;
- insurance-core architects;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- logical subsystems;
- module boundaries;
- ownership;
- package registration;
- package verification;
- promotion;
- activation administration;
- resolution;
- caching;
- overlay composition;
- provider compatibility;
- runtime package retrieval;
- security;
- events;
- observability;
- failure isolation;
- deployment direction;
- extensibility;
- testing;
- governance.

### 4.2 Out of Scope

- full package schema;
- full activation schema;
- detailed relational data model;
- complete REST API definitions;
- detailed cache implementation;
- exact deployment topology;
- final performance targets;
- final disaster-recovery runbooks;
- detailed runtime-provider implementations.

---

## 5. Logical Architecture Objectives

The logical architecture shall:

1. separate high-volume resolution from administrative mutation;
2. preserve package immutability;
3. preserve activation consistency;
4. support deterministic selection;
5. keep runtime independent from Product Studio;
6. enforce tenant isolation;
7. isolate provider compatibility concerns;
8. make cache derived and replaceable;
9. preserve historical resolution evidence;
10. support rollback and revocation;
11. provide explicit data ownership;
12. support modular initial deployment;
13. preserve future service extraction;
14. remain observable and testable;
15. avoid domain ownership leakage.

---

# Part I — Architectural Principles

---

## 6. Core Logical Principles

| Principle | Logical Consequence |
|---|---|
| Separate Administration from Resolution | Mutation and high-volume read paths are distinct modules |
| Immutable Package Boundary | Package content is never edited after registration |
| Activation Owns Eligibility | Package existence alone never makes it usable |
| Deterministic Resolution | Selection logic is centralized and versioned |
| Registry Is Authoritative | Cache and search projections remain derived |
| Tenant Scope Is Explicit | Every package, activation, cache key, event, and query preserves tenant scope |
| Product Studio Is External | Runtime does not query Studio draft or review data |
| Providers Execute | Metadata Runtime resolves packages but does not execute domain behavior |
| Domain Services Own State | Metadata cannot bypass domain commands, invariants, persistence, or events |
| Events Follow Commit | State change and outbox event are committed atomically |
| Fail Closed | Ambiguity, missing integrity, or incompatible providers block resolution |
| Historical State Is Retained | Past package and activation evidence remains queryable |
| Modular First | Initial implementation may be one deployable with strict internal ownership |
| Extraction Requires Evidence | New deployables require measurable operational need |

---

## 7. Primary Logical Domains

Metadata Runtime contains the following logical domains:

1. Package Registry;
2. Package Verification;
3. Promotion Management;
4. Activation Registry;
5. Resolution Engine;
6. Overlay Composition;
7. Provider Compatibility;
8. Resolution Cache;
9. Package Delivery;
10. Historical Resolution;
11. Runtime Administration;
12. Reconciliation;
13. Event Publication;
14. Audit Integration;
15. Observability and Support.

---

# Part II — System Context

---

## 8. Context Diagram

```mermaid
flowchart LR
    Studio["Product Studio"]
    Release["Release and Promotion Tooling"]
    Gateway["API Gateway"]
    RuntimeClients["Runtime Applications and Domain Services"]
    Metadata["Metadata Runtime"]
    Store["Immutable Package Store"]
    Identity["Identity Platform"]
    Tenant["Tenant Management"]
    Audit["Audit Service"]
    Kafka["Kafka"]
    Providers["Runtime Providers"]
    Ops["Operations and Support"]

    Studio --> Metadata
    Release --> Metadata
    RuntimeClients --> Gateway
    Gateway --> Metadata
    Metadata --> Store
    Metadata --> Identity
    Metadata --> Tenant
    Metadata --> Audit
    Metadata --> Kafka
    Metadata --> Providers
    Ops --> Metadata
```

---

## 9. External Actors

### 9.1 Product Studio

Product Studio submits approved immutable packages and publication evidence.

Metadata Runtime does not read Product Studio draft state.

### 9.2 Release and Promotion Tooling

Release tooling requests environment promotion and verifies package readiness.

### 9.3 Runtime Applications

Runtime applications request exact package resolution and package retrieval.

Examples:

- proposal portal;
- broker portal;
- policy service;
- claims service;
- billing service;
- document service;
- notification service;
- workflow workers.

### 9.4 Runtime Providers

Runtime providers consume resolved package content and execute artifact semantics.

### 9.5 Operations and Support

Operations teams inspect:

- package state;
- activation state;
- resolution evidence;
- integrity;
- cache;
- provider compatibility;
- incidents;
- rollback readiness.

---

# Part III — Top-Level Logical Architecture

---

## 10. Component View

```mermaid
flowchart TB
    subgraph AdminPlane["Administrative Plane"]
        AdminAPI["Administrative REST API"]
        PackageRegistry["Package Registry"]
        Verification["Package Verification"]
        Promotion["Promotion Management"]
        ActivationAdmin["Activation Administration"]
        Compatibility["Provider Compatibility"]
        Reconciliation["Reconciliation"]
    end

    subgraph ResolutionPlane["Resolution Plane"]
        ResolutionAPI["Resolution REST API"]
        Resolver["Resolution Engine"]
        Overlay["Overlay Composer"]
        Cache["Resolution Cache"]
        Delivery["Package Delivery"]
        History["Historical Resolution"]
    end

    subgraph Shared["Shared Platform Modules"]
        Security["Security and Tenant Context"]
        Audit["Audit Adapter"]
        Outbox["Transactional Outbox"]
        Telemetry["Telemetry"]
        ObjectAdapter["Package Store Adapter"]
        Persistence["Registry Persistence"]
    end

    AdminAPI --> PackageRegistry
    AdminAPI --> Promotion
    AdminAPI --> ActivationAdmin
    PackageRegistry --> Verification
    Promotion --> PackageRegistry
    ActivationAdmin --> PackageRegistry
    ActivationAdmin --> Compatibility
    Reconciliation --> PackageRegistry
    Reconciliation --> ObjectAdapter

    ResolutionAPI --> Resolver
    Resolver --> Cache
    Resolver --> ActivationAdmin
    Resolver --> PackageRegistry
    Resolver --> Compatibility
    Resolver --> Overlay
    Resolver --> Delivery
    History --> PackageRegistry
    History --> ActivationAdmin

    AdminPlane --> Security
    ResolutionPlane --> Security
    PackageRegistry --> Persistence
    ActivationAdmin --> Persistence
    Cache --> Persistence
    Delivery --> ObjectAdapter
    AdminPlane --> Audit
    AdminPlane --> Outbox
    ResolutionPlane --> Telemetry
```

---

## 11. Administrative Plane

The Administrative Plane owns low-volume, high-impact mutation operations.

It includes:

- package registration;
- package verification;
- package promotion;
- activation scheduling;
- activation approval;
- activation suspension;
- rollback;
- revocation;
- provider compatibility administration;
- reconciliation;
- privileged inspection.

Administrative operations require stronger controls than ordinary resolution.

---

## 12. Resolution Plane

The Resolution Plane owns high-volume, low-latency read behavior.

It includes:

- context normalization;
- tenant validation;
- activation candidate lookup;
- deterministic selection;
- overlay composition;
- provider compatibility check;
- package metadata lookup;
- cache;
- package delivery;
- historical lookup.

The Resolution Plane shall remain available when administrative capabilities are degraded where technically feasible.

---

## 13. Shared Platform Modules

Shared modules provide:

- authentication;
- tenant context;
- authorization;
- database access;
- object storage access;
- outbox;
- audit;
- telemetry;
- standard errors;
- idempotency;
- correlation.

---

# Part IV — Package Registry

---

## 14. Responsibility

The Package Registry owns the authoritative metadata about immutable runtime packages.

It shall manage:

- package identity;
- package version;
- package manifest reference;
- package object reference;
- package hash;
- root artifact;
- dependency closure;
- tenant scope;
- environment promotion;
- lifecycle;
- supersession;
- revocation;
- retention;
- lineage.

---

## 15. Package Registry Aggregate

A package aggregate should include:

```text
packageId
packageVersion
rootArtifactId
rootArtifactVersion
tenantScope
manifestVersion
packageHash
manifestHash
packageObjectRef
status
promotionState
providerRequirements
createdAt
registeredAt
verifiedAt
revokedAt
supersedesPackageId
```

---

## 16. Package Registration Flow

```mermaid
sequenceDiagram
    autonumber
    participant Studio as Product Studio
    participant AdminAPI
    participant Registry as Package Registry
    participant Verify as Package Verification
    participant Store as Package Store
    participant DB as Registry Database
    participant Outbox

    Studio->>AdminAPI: Register approved package
    AdminAPI->>Registry: Validate request and idempotency
    Registry->>Store: Confirm package object and manifest
    Registry->>Verify: Verify hashes and compatibility evidence
    Verify-->>Registry: Verification result
    Registry->>DB: Commit package record
    Registry->>Outbox: Commit PackageRegistered event
    Registry-->>Studio: Package registration ID
```

---

## 17. Registration Rules

Registration shall fail when:

- package object is missing;
- manifest is missing;
- package hash mismatches;
- artifact hash mismatches;
- publication evidence is absent;
- tenant scope is invalid;
- required provider is unknown;
- package version already exists with different content;
- manifest version is unsupported;
- dependency closure is incomplete;
- secret-like content is detected.

---

## 18. Package Lifecycle

Recommended states:

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> Verified
    Verified --> Promoted
    Promoted --> Available
    Available --> Deprecated
    Available --> Suspended
    Available --> Revoked
    Suspended --> Available
    Suspended --> Revoked
    Deprecated --> Archived
    Revoked --> Archived
    Archived --> [*]
```

---

## 19. Package Availability

A package is available for activation only when:

- registration succeeded;
- verification passed;
- target environment promotion passed;
- package is not suspended or revoked;
- provider compatibility passed;
- tenant scope permits use.

---

# Part V — Package Verification

---

## 20. Responsibility

Package Verification confirms that a package is structurally, cryptographically, semantically, and operationally eligible for registry use.

---

## 21. Verification Layers

Verification includes:

1. object existence;
2. manifest validation;
3. package hash;
4. artifact content hashes;
5. dependency-lock validation;
6. schema support;
7. runtime-provider compatibility;
8. tenant-scope consistency;
9. classification and secret scan;
10. publication-evidence validation;
11. package-size and object-format validation.

---

## 22. Verification Result

A verification result should include:

```text
verificationId
packageId
verificationPolicy
verificationPolicyVersion
status
checks
warnings
blockingFailures
verifiedAt
verifierVersion
evidenceRef
```

---

## 23. Reverification

Reverification may occur when:

- package store is restored;
- provider compatibility changes;
- security policy changes;
- package-signing policy changes;
- integrity reconciliation detects a mismatch;
- package is promoted to a higher environment.

Package content remains immutable.

---

# Part VI — Promotion Management

---

## 24. Responsibility

Promotion Management records whether an immutable package is approved for use in a target environment.

Promotion does not rebuild the package.

---

## 25. Promotion Model

A promotion record may include:

```text
promotionId
packageId
sourceEnvironment
targetEnvironment
status
compatibilityEvidenceRef
securityEvidenceRef
testEvidenceRef
requestedBy
approvedBy
requestedAt
approvedAt
completedAt
```

---

## 26. Promotion Rules

Promotion shall verify:

- source environment eligibility;
- package integrity;
- target provider compatibility;
- target tenant policy;
- required test evidence;
- required security evidence;
- approval;
- package not revoked;
- idempotency.

---

## 27. Promotion States

- Requested;
- Validating;
- Awaiting Approval;
- Approved;
- Completed;
- Failed;
- Cancelled;
- Superseded.

---

# Part VII — Activation Administration

---

## 28. Responsibility

Activation Administration owns effective-dated runtime eligibility rules.

It manages:

- activation creation;
- validation;
- approval;
- scheduling;
- activation start;
- activation end;
- suspension;
- supersession;
- rollback;
- revocation response;
- overlap detection;
- activation events.

---

## 29. Activation Aggregate

A logical activation aggregate should include:

```text
activationId
packageId
tenantScope
tenantId
environment
artifactType
artifactKey
effectiveFrom
effectiveTo
channel
locale
jurisdiction
rolloutGroup
customerSegment
priority
overlaySetId
rollbackPackageId
status
policyVersion
aggregateVersion
```

---

## 30. Activation Validation

Activation validation shall check:

- package exists;
- package is promoted;
- package is verified;
- package is not revoked;
- tenant scope matches;
- effective range is valid;
- overlap policy;
- provider compatibility;
- overlay compatibility;
- entitlement;
- rollback reference;
- approval requirement;
- separation of duties.

---

## 31. Activation Scheduling

Future activation may be stored immediately as Scheduled.

Runtime selection becomes effective based on authoritative time and activation state.

A scheduler may transition status for operational visibility, but correctness shall not depend solely on a timer firing at an exact second.

The resolver evaluates effective dates directly.

---

## 32. Activation Conflict Detection

Conflict detection shall identify:

- same tenant and artifact;
- overlapping effective windows;
- overlapping channels;
- overlapping locales;
- overlapping rollout groups;
- equal priority;
- ambiguous wildcard scope;
- incompatible overlays.

---

## 33. Activation Approval

Production activation may require:

- privileged role;
- step-up authentication;
- independent approval;
- change reason;
- release reference;
- rollback package;
- audit.

---

# Part VIII — Resolution Engine

---

## 34. Responsibility

The Resolution Engine selects the exact effective package for one runtime request.

It owns:

- request normalization;
- request authorization;
- resolution-key construction;
- cache lookup;
- activation candidate query;
- deterministic candidate evaluation;
- package and compatibility verification;
- overlay resolution;
- result evidence;
- cache population.

---

## 35. Resolution Request

A request may include:

```text
tenantId
environment
artifactType
artifactKey
effectiveAt
channel
locale
jurisdiction
rolloutGroup
customerSegment
productContext
featureEntitlements
```

---

## 36. Resolution Stages

```mermaid
flowchart TD
    Request["Resolution Request"]
    Authenticate["Authenticate Runtime Client"]
    Normalize["Normalize Context"]
    Authorize["Authorize Tenant and Artifact"]
    Key["Build Resolution Key"]
    CacheLookup{"Cache Hit?"}
    Candidates["Load Eligible Activations"]
    Select["Apply Deterministic Selection"]
    Package["Verify Package State"]
    Providers["Verify Provider Compatibility"]
    Overlay["Resolve Overlay Set"]
    Evidence["Build Resolution Evidence"]
    CacheStore["Store Resolution"]
    Response["Return Exact Package"]

    Request --> Authenticate --> Normalize --> Authorize --> Key --> CacheLookup
    CacheLookup -->|Yes| Response
    CacheLookup -->|No| Candidates --> Select --> Package --> Providers --> Overlay --> Evidence --> CacheStore --> Response
```

---

## 37. Deterministic Policy

Resolution policy shall be versioned.

The policy shall define:

- accepted dimensions;
- wildcard semantics;
- precedence;
- tie-breaking;
- ambiguity behavior;
- fallback behavior;
- historical behavior;
- overlay composition order.

---

## 38. Ambiguity

If multiple candidates remain equally eligible, the resolver shall fail closed.

It shall not silently select one based on database order or creation time unless the policy explicitly defines that behavior.

---

## 39. No Activation

When no activation exists, policy may permit:

- platform baseline;
- domain baseline;
- explicit default package;
- controlled not-found response.

Fallback shall be explicit and tenant-safe.

---

## 40. Resolution Result

A result should include:

```text
resolutionId
resolvedPackageId
packageVersion
packageHash
activationId
artifactId
artifactVersion
overlaySetId
providerBindings
resolutionPolicyVersion
resolutionReason
effectiveAt
cacheStatus
correlationId
```

---

## 41. Resolution Evidence

Evidence may include:

- normalized context;
- candidate count;
- selected activation;
- selection dimensions;
- overlay set;
- provider compatibility;
- package verification state;
- cache status;
- policy version.

Detailed candidate rejection information may require privileged support access.

---

# Part IX — Historical Resolution

---

## 42. Responsibility

Historical Resolution reconstructs which package applied at a past business time.

It supports:

- audit;
- policy interpretation;
- claims;
- billing disputes;
- regulatory evidence;
- incident review;
- document regeneration.

---

## 43. Preferred Historical Evidence

For important domain records, the owning domain service should persist:

- package ID;
- package version;
- package hash;
- activation ID;
- resolution time;
- relevant artifact IDs.

This is stronger than recomputing historical resolution later.

---

## 44. Reconstructed Historical Lookup

When direct evidence is unavailable, Metadata Runtime may reconstruct using:

- historical activation records;
- effective time;
- tenant;
- artifact;
- channel;
- locale;
- jurisdiction;
- policy version.

Reconstruction shall return confidence and evidence.

---

## 45. Historical Immutability

Activation history shall not be overwritten.

Corrections create superseding records.

---

# Part X — Overlay Composition

---

## 46. Responsibility

Overlay Composition resolves approved baseline and tenant-specific metadata layers into an effective runtime view.

---

## 47. Composition Inputs

Inputs may include:

- baseline package;
- domain baseline;
- tenant-group overlay;
- tenant overlay;
- channel overlay;
- locale overlay.

The number of layers shall remain governed and bounded.

---

## 48. Composition Strategies

Two strategies are supported conceptually:

### 48.1 Runtime Composition

Layers are combined at resolution or package-load time.

Advantages:

- flexibility;
- smaller duplicated package set.

Limitations:

- runtime complexity;
- higher validation burden;
- more cache dimensions.

### 48.2 Precomposed Package

Approved layers are composed into one immutable tenant-specific package before activation.

Advantages:

- simpler runtime;
- predictable hash;
- faster retrieval.

Limitations:

- more package variants;
- more publication coordination.

---

## 49. Preferred Direction

For the first high-volume runtime path, precomposed packages are preferred when tenant variation is significant.

Runtime composition may be supported for limited, simple, well-validated overlays.

---

## 50. Composition Validation

Composition shall verify:

- compatible baseline;
- allowed paths;
- protected paths;
- deterministic order;
- no unresolved conflicts;
- schema validity;
- dependency closure;
- provider compatibility;
- final content hash.

---

# Part XI — Provider Compatibility

---

## 51. Responsibility

Provider Compatibility determines whether required runtime providers can execute package content in a target environment and tenant context.

---

## 52. Compatibility Registry

The registry should include:

```text
providerId
providerVersion
contractVersion
artifactTypes
schemaRanges
componentRanges
environmentSupport
tenantModes
status
owner
```

---

## 53. Compatibility Evaluation

Evaluation checks:

- package-required provider;
- available provider versions;
- artifact schema;
- component versions;
- environment;
- tenant isolation mode;
- required capabilities;
- provider status.

---

## 54. Compatibility Timing

Compatibility is checked:

- during package registration;
- during promotion;
- during activation;
- during resolution where policy requires;
- after provider-status changes.

---

## 55. Provider Status Change

When provider compatibility changes:

- affected packages are identified;
- affected activations are identified;
- new activation may be blocked;
- caches are invalidated where required;
- operations are alerted;
- existing active behavior follows incident policy.

---

# Part XII — Resolution Cache

---

## 56. Responsibility

Resolution Cache stores derived deterministic resolution outcomes.

It does not own package or activation state.

---

## 57. Cache Layers

Possible layers:

- in-process metadata cache;
- Redis resolution cache;
- local verified package cache within providers;
- package-object client cache.

---

## 58. Cache Record

A cache record may include:

```text
resolutionKey
resolvedPackageId
activationId
overlaySetId
packageHash
providerBindingHash
policyVersion
generation
createdAt
expiresAt
```

---

## 59. Invalidation Events

Cache invalidation may be triggered by:

- ActivationScheduled;
- ActivationStarted;
- ActivationEnded;
- ActivationSuspended;
- ActivationRolledBack;
- PackageRevoked;
- ProviderCompatibilityChanged;
- OverlaySetChanged;
- TenantEntitlementChanged.

---

## 60. Cache Correctness

Cache entries shall not outlive the earliest relevant boundary:

- activation effective end;
- scheduled activation start;
- policy generation change;
- package revocation;
- provider compatibility generation;
- tenant entitlement generation.

---

## 61. Redis Failure

If Redis is unavailable:

- authoritative lookup continues;
- resolution latency may increase;
- no activation or package state is lost;
- degraded-state telemetry is emitted.

---

# Part XIII — Package Delivery

---

## 62. Responsibility

Package Delivery provides verified package content to authorized runtime clients and providers.

---

## 63. Delivery Modes

Possible delivery modes include:

- return package reference and signed retrieval URL;
- stream package through Metadata Runtime;
- provider pulls from approved package store;
- provider receives preloaded package through deployment tooling.

---

## 64. Authorization

Delivery authorization checks:

- runtime client identity;
- tenant;
- artifact type;
- package scope;
- environment;
- provider registration;
- classification.

---

## 65. Integrity at Delivery

Clients should receive:

- package ID;
- package version;
- package hash;
- manifest hash;
- object reference;
- integrity algorithm;
- verification timestamp.

Providers shall verify package integrity before first use.

---

## 66. Package Preloading

High-volume providers may preload:

- currently active packages;
- scheduled next packages;
- rollback packages;
- common platform baselines.

Preloading shall be driven by authoritative activation events.

---

# Part XIV — Reconciliation

---

## 67. Responsibility

Reconciliation detects and repairs drift among:

- package registry;
- package object store;
- activation registry;
- cache;
- provider compatibility;
- event publication;
- audit evidence.

---

## 68. Reconciliation Checks

Checks should identify:

- registry row with missing object;
- object with no registry record;
- hash mismatch;
- activation to invalid package;
- active package not promoted;
- active package with incompatible provider;
- revoked package still cached;
- unpublished outbox event;
- missing audit reference;
- expired package retained incorrectly;
- archived package required by history.

---

## 69. Repair Rules

Repairs shall:

- preserve immutable package content;
- use service-owned commands;
- record reason and evidence;
- avoid direct untracked database mutation;
- require approval for high-impact corrections.

---

# Part XV — Security Architecture

---

## 70. Security Zones

Logical security zones include:

- runtime-client access;
- administrative access;
- support access;
- package-store access;
- provider access;
- internal event access.

---

## 71. Runtime Client Security

Runtime clients receive only:

- resolution access;
- package metadata required for execution;
- package content authorized for their provider and tenant.

They do not receive activation-administration privileges.

---

## 72. Administrative Security

Administrative users may require:

- production role;
- step-up authentication;
- dual approval;
- change reason;
- temporary privilege;
- support-session controls.

---

## 73. Service Identities

Separate service identities should exist for:

- resolver;
- package registration;
- activation administration;
- reconciliation;
- event publication;
- runtime providers.

---

## 74. Secret Boundaries

Metadata Runtime stores secret references only.

Runtime providers access actual secrets through approved secret stores.

---

## 75. Package Export

Package export is privileged because packages may contain:

- pricing;
- underwriting logic;
- mappings;
- regulatory rules;
- document content.

Export shall be:

- tenant-scoped;
- classified;
- time-limited;
- audited;
- reason-bound.

---

# Part XVI — Events and Messaging

---

## 76. Event Publication

State-changing modules shall use a transactional outbox.

Kafka publication occurs after local commit.

---

## 77. Event Families

### 77.1 Package Events

- PackageRegistered;
- PackageVerified;
- PackagePromoted;
- PackageAvailable;
- PackageSuspended;
- PackageRevoked;
- PackageArchived.

### 77.2 Activation Events

- ActivationRequested;
- ActivationApproved;
- ActivationScheduled;
- ActivationStarted;
- ActivationEnded;
- ActivationSuspended;
- ActivationRolledBack.

### 77.3 Compatibility Events

- ProviderRegistered;
- ProviderCompatibilityChanged;
- PackageCompatibilityChanged.

### 77.4 Operational Events

- PackageIntegrityFailed;
- ResolutionAmbiguous;
- ReconciliationFailed;
- CacheGenerationChanged.

---

## 78. Event Consumers

Consumers may include:

- runtime providers;
- package preloaders;
- cache invalidators;
- Product Studio;
- operations dashboards;
- tenant management;
- audit and compliance;
- support tools;
- deployment automation.

---

## 79. Event Payload Guidance

Events should include:

```text
eventId
eventType
eventVersion
occurredAt
tenantId
aggregateId
packageId
activationId
environment
correlationId
causationId
reasonCode
```

Large package content shall not be embedded.

---

# Part XVII — Persistence Ownership

---

## 80. Logical Data Owners

| Module | Owned Data |
|---|---|
| Package Registry | Package identity, version, manifest, lifecycle, promotion |
| Package Verification | Verification evidence and policy version |
| Activation Administration | Activation rules, state, history, rollback |
| Provider Compatibility | Provider registrations and compatibility results |
| Resolution Engine | No authoritative business state beyond optional evidence |
| Resolution Cache | Derived cache records |
| Reconciliation | Reconciliation runs and findings |
| Event Publication | Outbox records |
| Audit Adapter | Audit references only |

---

## 81. Database Access Rules

Modules shall not directly mutate tables owned by other modules.

Within an initial modular application, access occurs through module interfaces.

---

## 82. Object Store Ownership

Package Registry owns package-object references and lifecycle metadata.

The object store owns physical bytes.

---

# Part XVIII — API Boundaries

---

## 83. Administrative API

Administrative REST APIs cover:

- package registration;
- verification;
- promotion;
- activation creation;
- approval;
- suspension;
- rollback;
- revocation;
- provider administration;
- reconciliation;
- support inspection.

---

## 84. Resolution API

The Resolution API is optimized for:

- low latency;
- high availability;
- bounded request size;
- idempotent reads;
- stable response contracts;
- independent scaling.

---

## 85. Package Delivery API

Package Delivery may be a distinct logical API because:

- payloads may be large;
- authorization differs;
- caching differs;
- throughput differs;
- signed retrieval may be used.

---

## 86. Support API

Support APIs expose:

- resolution explanation;
- package integrity;
- activation history;
- cache status;
- provider compatibility;
- reconciliation findings.

Support APIs require stronger permission and masking.

---

# Part XIX — Deployment and Scaling Boundaries

---

## 87. Initial Modular Deployment

The initial implementation may deploy as one Metadata Runtime application containing:

- Administrative API;
- Resolution API;
- Package Registry;
- Activation Registry;
- Resolution Engine;
- Cache Coordination;
- Compatibility;
- Reconciliation;
- Outbox.

This minimizes early operational complexity.

---

## 88. Internal Modularity

The application shall maintain:

- package ownership boundaries;
- activation ownership boundaries;
- resolver independence;
- separate interfaces;
- separate test suites;
- separate metrics;
- separate database migration ownership where practical.

---

## 89. Future Extraction Candidates

### 89.1 Resolution Service

Extract when:

- resolution traffic is high;
- independent scaling is required;
- stricter availability is required;
- deployment cadence differs.

### 89.2 Package Registry Service

Extract when:

- package catalogue grows significantly;
- package administration has distinct ownership;
- security separation is needed.

### 89.3 Activation Administration Service

Extract when:

- activation governance becomes complex;
- scheduling volume increases;
- change-management controls differ.

---

## 90. Physical Dependencies

Initial physical dependencies:

- PostgreSQL;
- Redis;
- Kafka;
- object storage;
- Identity Platform;
- Tenant Management;
- Audit Service;
- OpenTelemetry;
- Docker Compose.

---

# Part XX — Failure Boundaries

---

## 91. Product Studio Failure

Effect:

- no new publication requests from Studio;
- existing runtime resolution remains operational.

---

## 92. Package Registry Administration Failure

Effect:

- new registration or promotion may fail;
- existing resolution continues through registry reads and cache.

---

## 93. Activation Administration Failure

Effect:

- new activation changes may fail;
- existing activations continue to resolve.

---

## 94. Resolution Engine Failure

Effect:

- new runtime resolutions fail unless provider-local caches can safely continue;
- runtime clients receive controlled errors;
- existing domain transactions already bound to package IDs continue where possible.

---

## 95. Redis Failure

Effect:

- cache misses increase;
- authoritative resolution remains available;
- performance degrades.

---

## 96. Package Store Failure

Effect:

- new package downloads may fail;
- verified provider-local packages may continue within policy;
- integrity and availability alerts fire.

---

## 97. Kafka Failure

Effect:

- lifecycle events are delayed;
- state remains authoritative;
- outbox retains pending events.

---

## 98. Provider Failure

Effect:

- package resolution may succeed;
- execution fails in provider;
- provider health and package selection remain distinct.

---

# Part XXI — Observability

---

## 99. Module Metrics

### Package Registry

- registration count;
- registration failure;
- verification duration;
- promotion failure;
- revoked package count.

### Activation Administration

- activation count;
- overlap failure;
- scheduled activation;
- rollback count;
- approval duration.

### Resolution Engine

- resolution rate;
- resolution latency;
- cache hit;
- no activation;
- ambiguity;
- provider incompatibility.

### Package Delivery

- package-download rate;
- download latency;
- integrity failure;
- bytes transferred.

### Reconciliation

- findings;
- unresolved findings;
- repair duration;
- missing objects;
- hash mismatches.

---

## 100. Tracing

Trace spans should distinguish:

- context normalization;
- cache lookup;
- activation query;
- candidate selection;
- package lookup;
- compatibility check;
- overlay composition;
- package retrieval;
- response serialization.

---

## 101. Support Correlation

Support tooling should correlate:

- runtime request ID;
- resolution ID;
- package ID;
- activation ID;
- provider ID;
- tenant;
- environment;
- cache generation;
- event ID;
- audit record.

---

# Part XXII — Security and Tenant Isolation Tests

---

## 102. Mandatory Negative Tests

Tests shall attempt:

- resolve another tenant’s package;
- deliver another tenant’s package;
- activate a package with mismatched tenant scope;
- use revoked package;
- bypass provider compatibility;
- manipulate tenant header;
- inspect privileged resolution evidence;
- reuse another tenant’s cache key;
- apply unauthorized overlay;
- export restricted package;
- rollback without approval.

---

## 103. Data-Layer Isolation

Tests shall verify:

- tenant-aware repository queries;
- tenant-aware unique constraints;
- tenant-aware cache keys;
- tenant-aware object references;
- tenant-aware events;
- support-session scope.

---

# Part XXIII — Logical Extension Model

---

## 104. New Artifact Type

A new runtime artifact type requires:

- artifact-type registration;
- package schema support;
- provider registration;
- compatibility rules;
- resolution dimensions;
- security policy;
- test fixtures;
- observability;
- documentation.

---

## 105. New Resolution Dimension

A new dimension requires:

- business need;
- normalization;
- precedence;
- cache-key impact;
- conflict rules;
- API change;
- data-model change;
- tests;
- migration;
- governance approval.

---

## 106. New Provider

A new provider requires:

- provider identity;
- contract version;
- supported schemas;
- supported components;
- environment support;
- tenant mode;
- health integration;
- security review;
- contract tests;
- owner.

---

# Part XXIV — Architecture Fitness Functions

---

## 107. Automated Controls

Automated controls should verify:

- runtime modules cannot access Product Studio draft stores;
- package records are immutable after verification except lifecycle state;
- every activation references a verified promoted package;
- every resolution request includes tenant and environment;
- resolution policy version is recorded;
- ambiguity fails closed;
- cache key includes all registered dimensions;
- revoked packages are not newly resolved;
- overlay composition respects protected paths;
- provider compatibility passes before activation;
- package delivery verifies tenant and provider scope;
- every mutation writes an outbox event;
- every privileged mutation emits audit;
- historical package references remain retrievable.

---

# Part XXV — Risks and Trade-Offs

---

## 108. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| LOG-001 | Administrative and resolution logic become tightly coupled | Poor availability | Explicit planes and module boundaries |
| LOG-002 | Package Registry owns package bytes directly | Storage coupling | Object-store adapter |
| LOG-003 | Resolver queries Product Studio | Runtime dependency | Package-only boundary |
| LOG-004 | Activation rules become too expressive | Ambiguity | Governed dimensions and policy |
| LOG-005 | Cache invalidation misses provider changes | Wrong package | Compatibility generation |
| LOG-006 | Overlay composition differs by provider | Inconsistent behavior | Central composition contract |
| LOG-007 | Historical activation is overwritten | Audit failure | Append-only state transitions |
| LOG-008 | Provider outage is treated as resolution failure | Misdiagnosis | Separate health dimensions |
| LOG-009 | Reconciliation mutates data directly | Hidden corruption | Service-owned repair commands |
| LOG-010 | Support API exposes package content | Data leak | Privileged, masked support views |
| LOG-011 | Initial modular service becomes an unstructured monolith | Extraction difficulty | Enforced module ownership |
| LOG-012 | Event consumers assume global order | Inconsistent state | Aggregate-scoped ordering |

---

## 109. Trade-Offs

### 109.1 One Deployable versus Several Services

One modular deployable reduces delivery and operations overhead.

Separate logical modules preserve future extraction.

### 109.2 Central Resolver versus Provider-Local Resolution

Central resolution guarantees policy consistency.

Providers may cache verified results locally but shall not implement independent selection rules.

### 109.3 Runtime Overlay Composition versus Precomposition

Runtime composition is flexible.

Precomposition is safer for high-volume and high-risk cases.

### 109.4 Synchronous Verification versus Registration Workflow

Small package verification may complete synchronously.

Large or complex verification may use an asynchronous durable operation.

### 109.5 Administrative Consistency versus Read Availability

Administrative mutation favors strong consistency.

Resolution favors read availability through verified cache and replicated views.

---

# Part XXVI — Decisions Confirmed

---

## 110. Logical Architecture Decisions

This document confirms:

1. Metadata Runtime has separate Administrative and Resolution planes.
2. Package Registry owns immutable package metadata.
3. Package Verification is a distinct responsibility.
4. Promotion changes environment eligibility without changing package content.
5. Activation Administration owns effective-dated eligibility.
6. Resolution Engine owns deterministic selection.
7. Historical Resolution is a first-class capability.
8. Overlay Composition is governed and bounded.
9. Provider Compatibility is explicit and versioned.
10. Resolution Cache is derived and replaceable.
11. Package Delivery has separate authorization concerns.
12. Reconciliation detects registry, object, cache, and event drift.
13. State changes use transactional outbox.
14. Initial deployment may be one modular application.
15. Future extraction requires measurable operational need.

---

# Part XXVII — Follow-On Documents

---

## 111. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/03-package-model.md`
2. `metadata-runtime/04-activation-model.md`
3. `metadata-runtime/05-resolution-engine.md`
4. `metadata-runtime/06-runtime-provider-contract.md`
5. `metadata-runtime/07-cache-architecture.md`
6. `metadata-runtime/08-security-model.md`
7. `metadata-runtime/09-data-model.md`
8. `metadata-runtime/10-api-contracts.md`
9. `metadata-runtime/11-observability-and-operations.md`
10. `metadata-runtime/12-test-strategy.md`
11. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXVIII — Review and Approval

---

## 112. Review Questions

1. Are Administrative and Resolution planes clearly separated?
2. Is Package Registry ownership complete?
3. Is package verification sufficiently independent?
4. Is promotion immutable?
5. Is activation ownership clear?
6. Is deterministic resolution centralized?
7. Is historical resolution sufficient?
8. Is overlay composition bounded?
9. Is provider compatibility explicit?
10. Is cache authority correctly limited?
11. Is package delivery securely separated?
12. Is reconciliation complete?
13. Are persistence boundaries enforceable?
14. Are API families appropriately separated?
15. Are deployment and extraction paths practical?
16. Are failure boundaries safe?
17. Is observability sufficient?
18. Are tenant and security tests complete?
19. Are fitness functions enforceable?
20. Is the next document sequence correct?

---

## 113. Approval Criteria

This document may move from `Draft` to `Review` when:

- subsystem boundaries;
- responsibilities;
- ownership;
- package registration;
- verification;
- promotion;
- activation;
- resolution;
- history;
- overlay;
- provider compatibility;
- cache;
- delivery;
- reconciliation;
- security;
- events;
- persistence;
- APIs;
- deployment;
- failure;
- observability;
- extension model;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Runtime Platform Architect approves;
- Enterprise Platform Architect approves;
- Security Architect approves;
- Data Architect approves;
- Operations Architect approves;
- Runtime Provider Owners approve;
- Quality Architect approves;
- module ownership is assigned;
- initial resolution policy ownership is assigned;
- package and activation aggregate boundaries are approved;
- required logical-architecture ADRs are accepted.

---

## 114. References

### 114.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- Product Studio documents listed in Section 2;
- platform foundation and architecture documents;
- future Metadata Runtime documents listed in Section 111.

### 114.2 External References

- Domain-Driven Design
- OpenAPI Specification
- JSON Schema
- PostgreSQL
- Redis
- Apache Kafka
- OpenTelemetry
- Temporal durable-execution principles
- Docker
- Testcontainers
