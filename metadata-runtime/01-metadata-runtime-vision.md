# Metadata Runtime Vision
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-VIS-001  
Owner: Metadata Runtime Platform Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the vision, mission, scope, architectural boundaries, operating principles, target capabilities, and delivery direction for Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

Metadata Runtime is the production control plane responsible for resolving immutable published metadata into exact, effective runtime configurations.

It enables runtime applications and domain services to determine which approved metadata package applies to a request based on:

- tenant;
- environment;
- effective date and time;
- product;
- product version;
- channel;
- locale;
- rollout group;
- jurisdiction;
- business line;
- customer segment;
- feature entitlement;
- approved tenant overlay;
- runtime-provider compatibility.

Metadata Runtime is not Product Studio.

Product Studio creates, validates, reviews, approves, and publishes metadata.

Metadata Runtime:

- stores or references immutable published packages;
- registers package versions;
- manages runtime activation records;
- resolves the correct package for a request;
- verifies integrity;
- caches safe resolution results;
- exposes package and activation state through REST APIs;
- emits lifecycle events;
- supports rollback;
- remains operational when Product Studio is unavailable;
- preserves historical interpretation;
- supplies exact runtime evidence.

The platform shall support insurance first while remaining extensible without kernel changes to:

- banking;
- healthcare;
- government;
- logistics;
- ERP;
- CRM;
- telecom;
- utilities;
- retail;
- manufacturing;
- education;
- public-sector case management.

This document establishes the foundational vision for the Metadata Runtime architecture stream.

---

## 2. Relationship to Other Documents

Metadata Runtime is the next architecture stream after the Product Studio set.

This document depends on:

- [`../product-studio/01-studio-vision.md`](../product-studio/01-studio-vision.md)
- [`../product-studio/02-studio-logical-architecture.md`](../product-studio/02-studio-logical-architecture.md)
- [`../product-studio/03-artifact-model.md`](../product-studio/03-artifact-model.md)
- [`../product-studio/05-component-registry.md`](../product-studio/05-component-registry.md)
- [`../product-studio/06-preview-and-simulation.md`](../product-studio/06-preview-and-simulation.md)
- [`../product-studio/07-publication-and-promotion.md`](../product-studio/07-publication-and-promotion.md)
- [`../product-studio/08-studio-security-model.md`](../product-studio/08-studio-security-model.md)
- [`../product-studio/09-studio-data-model.md`](../product-studio/09-studio-data-model.md)
- [`../product-studio/10-studio-api-contracts.md`](../product-studio/10-studio-api-contracts.md)
- [`../product-studio/13-studio-delivery-roadmap.md`](../product-studio/13-studio-delivery-roadmap.md)

It is governed by:

- [`../foundation/02-platform-vision.md`](../foundation/02-platform-vision.md)
- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/07-domain-platform-boundaries.md`](../foundation/07-domain-platform-boundaries.md)
- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/12-integration-principles.md`](../foundation/12-integration-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/14-cloud-native-principles.md`](../foundation/14-cloud-native-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

It aligns with:

- [`../architecture/02-logical-architecture.md`](../architecture/02-logical-architecture.md)
- [`../architecture/03-runtime-architecture.md`](../architecture/03-runtime-architecture.md)
- [`../architecture/04-deployment-architecture.md`](../architecture/04-deployment-architecture.md)
- [`../architecture/05-security-architecture.md`](../architecture/05-security-architecture.md)
- [`../architecture/06-data-architecture.md`](../architecture/06-data-architecture.md)
- [`../architecture/08-observability-architecture.md`](../architecture/08-observability-architecture.md)
- [`../architecture/09-tenancy-architecture.md`](../architecture/09-tenancy-architecture.md)
- [`../architecture/10-disaster-recovery-architecture.md`](../architecture/10-disaster-recovery-architecture.md)

---

## 3. Audience

Primary readers include:

- enterprise platform architects;
- Metadata Runtime architects;
- Product Studio architects;
- runtime-provider owners;
- insurance-core architects;
- frontend runtime teams;
- backend domain-service teams;
- security architects;
- data architects;
- operations engineers;
- quality engineers;
- release engineers;
- tenant-governance teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- Metadata Runtime mission and vision;
- runtime package registry;
- activation registry;
- runtime package resolution;
- tenant-aware and effective-dated selection;
- environment, channel, locale, and rollout selection;
- package integrity;
- runtime-provider compatibility;
- cache strategy;
- immutable package consumption;
- rollback;
- historical resolution;
- security;
- resilience;
- observability;
- operational independence;
- deployment direction;
- quality attributes;
- governance;
- delivery priorities;
- future extensions.

### 4.2 Out of Scope

- detailed logical data model;
- complete REST API specification;
- complete package-manifest schema;
- complete activation-rule grammar;
- complete cache implementation;
- detailed runtime-provider implementations;
- full Product Studio publication workflow;
- exact deployment topology;
- complete disaster-recovery runbook;
- exact database DDL;
- detailed performance benchmarks.

These topics shall be addressed in follow-on Metadata Runtime documents.

---

## 5. Vision Statement

> Metadata Runtime is the secure, highly available, tenant-aware production platform that resolves exact immutable metadata packages for every runtime request, preserving integrity, traceability, rollback, and historical interpretation without depending on design-time services.

---

## 6. Mission

Metadata Runtime shall enable enterprise applications to behave dynamically from approved metadata while preserving production safety.

Its mission is to:

1. accept only approved immutable packages;
2. maintain a trusted package registry;
3. maintain effective-dated activation records;
4. resolve exact runtime configurations;
5. verify package integrity;
6. cache safely;
7. preserve tenant isolation;
8. support controlled tenant variation;
9. preserve historical reproducibility;
10. support rapid rollback;
11. expose complete operational evidence;
12. remain independent from Product Studio availability;
13. support multiple runtime providers;
14. avoid domain ownership leakage;
15. scale across domains and tenants.

---

# Part I — Strategic Context

---

## 7. Why Metadata Runtime Exists

Traditional enterprise systems often embed product definitions, forms, rules, workflow choices, mappings, and document behavior directly in source code.

This creates:

- long change lead times;
- duplicated implementations;
- tenant-specific forks;
- difficult audits;
- expensive regression testing;
- weak rollback;
- inconsistent effective dating;
- hidden dependencies;
- fragile production configuration;
- inability to reproduce historical behavior.

Product Studio solves the design-time problem.

Metadata Runtime solves the production-resolution problem.

Without a dedicated Metadata Runtime, runtime services may:

- read draft metadata;
- fetch mutable files;
- resolve latest versions implicitly;
- depend on Product Studio uptime;
- use inconsistent activation logic;
- bypass package integrity;
- apply tenant overlays incorrectly;
- lose historical evidence;
- make rollback unsafe.

Metadata Runtime creates one authoritative runtime resolution boundary.

---

## 8. Business Value

Metadata Runtime enables:

- faster product launches;
- controlled effective-dated changes;
- tenant-specific activation without code forks;
- precise rollback;
- historical policy interpretation;
- consistent user-interface rendering;
- consistent decision and workflow configuration;
- safer regulatory change;
- improved auditability;
- lower operational risk;
- reusable platform behavior across domains.

For insurance, it supports:

- proposal forms;
- product versions;
- coverage definitions;
- underwriting rules;
- decision tables;
- endorsements;
- documents;
- notifications;
- mappings;
- workflow execution plans;
- reporting definitions.

---

## 9. Strategic Differentiation

The Metadata Runtime shall differentiate the platform by providing:

- exact package resolution rather than mutable configuration lookup;
- immutable package semantics;
- effective-dated activation;
- tenant-aware overlays;
- channel- and locale-aware resolution;
- rollout-group support;
- package-integrity verification;
- runtime-provider compatibility;
- independent operational scaling;
- historical interpretation;
- rapid rollback;
- shared architecture across multiple industries.

---

# Part II — Foundational Principles

---

## 10. Core Principles

| Principle | Statement |
|---|---|
| Runtime Reads Published Metadata Only | Drafts and unpublished revisions are never runtime inputs |
| Packages Are Immutable | Published package content never changes |
| Activation Is Explicit | Package use requires an activation record |
| Resolution Is Deterministic | The same context and time resolve to the same package |
| Exact Versions Are Used | Runtime never resolves unbounded latest versions |
| Product Studio Is Not a Runtime Dependency | Runtime remains available during Studio outage |
| Tenant Scope Is Mandatory | Every activation and resolution is tenant-aware |
| Effective Dating Is First-Class | Future and historical behavior are explicit |
| Integrity Is Verified | Package hashes and manifests are checked |
| Rollback Uses Prior Packages | Rollback activates another immutable version |
| Runtime Providers Own Execution | Metadata Runtime resolves; providers execute |
| Domain Services Own Invariants | Metadata never bypasses domain ownership |
| Caches Are Derived | Cache loss never destroys authoritative state |
| Security Is Least Privilege | Runtime clients receive only required package access |
| Observability Is End-to-End | Resolution, cache, package, provider, and tenant context are traceable |
| Historical Reproducibility Is Mandatory | Past decisions can identify exact metadata used |

---

## 11. Design-Time and Runtime Separation

```mermaid
flowchart LR
    Studio["Product Studio\nDesign-Time"]
    Publish["Publication and Package Build"]
    Store["Immutable Package Store"]
    Registry["Metadata Runtime\nPackage Registry"]
    Activation["Activation Registry"]
    Resolver["Runtime Resolver"]
    Providers["Runtime Providers"]
    Domain["Domain Services"]

    Studio --> Publish
    Publish --> Store
    Publish --> Registry
    Registry --> Activation
    Store --> Resolver
    Activation --> Resolver
    Resolver --> Providers
    Providers --> Domain
```

The runtime plane shall not query:

- draft tables;
- review comments;
- mutable editor state;
- local plugin state;
- transient preview sessions.

The runtime plane consumes:

- immutable package manifests;
- immutable package content;
- activation records;
- approved overlay sets;
- compatibility declarations;
- provider registrations.

---

# Part III — Runtime Context Model

---

## 12. Resolution Context

A resolution request may include:

```text
tenantId
environment
artifactType
artifactKey
productId
productVersionHint
businessLine
effectiveAt
channel
locale
jurisdiction
rolloutGroup
customerSegment
featureEntitlements
requestAttributes
```

Not every attribute applies to every artifact type.

The resolver shall use only registered dimensions.

---

## 13. Mandatory Context

The minimum context normally includes:

- tenant;
- environment;
- artifact identity or lookup key;
- effective time.

Additional dimensions are optional and policy-controlled.

---

## 14. Trusted Context

Trusted context comes from:

- authenticated runtime service identity;
- API Gateway;
- tenant context;
- domain-owned request;
- approved activation policy.

Client-supplied values shall not bypass authorization or tenant checks.

---

## 15. Context Normalization

Before resolution, Metadata Runtime shall normalize:

- locale;
- timezone;
- channel identifier;
- jurisdiction code;
- tenant ID;
- effective time;
- rollout group;
- artifact key;
- environment.

Normalization avoids inconsistent cache keys and selection behavior.

---

## 16. Context Validation

The resolver shall reject:

- missing tenant;
- unsupported environment;
- invalid effective time;
- unknown channel;
- unsupported locale;
- invalid artifact type;
- incompatible rollout group;
- unauthorized artifact access;
- inconsistent product context.

---

# Part IV — Package Model Vision

---

## 17. Package Definition

A Metadata Package is an immutable versioned release unit containing one root artifact and its exact runtime dependency closure.

A package may contain:

- root artifact;
- dependent artifacts;
- exact component versions;
- exact runtime-provider declarations;
- schemas;
- package manifest;
- integrity hashes;
- compatibility data;
- tenant-scope metadata;
- generated runtime plans;
- documentation references;
- migration references.

---

## 18. Package Characteristics

A package shall be:

- immutable;
- content-addressable where practical;
- hash-verified;
- versioned;
- tenant-scoped or platform-scoped;
- environment-promotable;
- runtime-provider compatible;
- independently retrievable;
- auditable;
- reproducible.

---

## 19. Package Identity

A package should have:

```text
packageId
packageVersion
rootArtifactId
rootArtifactVersion
tenantScope
manifestVersion
packageHash
createdAt
publishedBy
```

The package ID is stable for one immutable package object.

---

## 20. Package Manifest

The manifest should identify:

- package identity;
- root artifact;
- all included artifacts;
- exact versions;
- content hashes;
- schemas;
- runtime providers;
- compatibility;
- tenant scope;
- dependency lock;
- required entitlements;
- classification;
- minimum platform version;
- publication evidence reference.

---

## 21. Package Immutability

A package cannot be edited.

A defect or change requires:

- new artifact revision;
- new approval;
- new publication;
- new package version;
- new activation.

---

## 22. Package Promotion

The same immutable package may be promoted across:

- development;
- integration;
- staging;
- production.

Promotion shall not rebuild or mutate the package.

---

## 23. Package Reproducibility

Given the same:

- root revision;
- dependency lock;
- schema versions;
- provider versions;
- canonicalization rules;
- packaging-tool version;

the package output and hash should be reproducible.

---

# Part V — Package Registry Vision

---

## 24. Package Registry Mission

The Package Registry is the authoritative runtime catalogue of published metadata packages.

It shall answer:

- which packages exist;
- which versions exist;
- whether a package is valid;
- whether it is promoted to an environment;
- whether it is revoked;
- which providers it requires;
- which tenants may use it;
- which package supersedes another.

---

## 25. Registry Responsibilities

The registry owns:

- package identity;
- package version;
- manifest reference;
- package-object reference;
- package hash;
- lifecycle status;
- promotion status;
- tenant scope;
- provider compatibility;
- revocation status;
- retention status;
- package lineage.

---

## 26. Registry Lifecycle

Possible package states:

```text
Registered
Verified
Promoted
Available
Deprecated
Suspended
Revoked
Archived
```

A package may be registered but not available for production activation.

---

## 27. Registry Integrity

Registration shall verify:

- package manifest;
- package hash;
- artifact hashes;
- schema references;
- dependency lock;
- runtime providers;
- tenant scope;
- publication evidence;
- package-object availability.

---

## 28. Registry Queries

Runtime and operations may query by:

- package ID;
- artifact ID;
- artifact version;
- tenant scope;
- environment;
- status;
- provider;
- effective use;
- supersession relationship.

---

# Part VI — Activation Registry Vision

---

## 29. Activation Definition

An Activation is an effective-dated rule that declares where and when an immutable package is eligible for runtime resolution.

An activation may apply to:

- one tenant;
- a tenant group;
- a platform baseline;
- one environment;
- one channel;
- one locale;
- one jurisdiction;
- one rollout group;
- one product family;
- one effective-time range.

---

## 30. Activation Record

A logical activation record may include:

```text
activationId
packageId
tenantId
environment
artifactKey
effectiveFrom
effectiveTo
channel
locale
jurisdiction
rolloutGroup
priority
overlaySetId
status
createdAt
approvedBy
rollbackPackageId
```

---

## 31. Activation States

Possible states include:

- Draft Request;
- Approved;
- Scheduled;
- Active;
- Superseded;
- Suspended;
- Ended;
- Revoked;
- Rolled Back.

Runtime reads only authoritative eligible states.

---

## 32. Effective Dating

Effective dating shall support:

- immediate activation;
- scheduled future activation;
- bounded activation;
- permanent activation;
- historical lookup;
- overlapping-rule validation;
- timezone-aware business effective time.

---

## 33. Activation Conflicts

The activation system shall detect:

- overlapping activation windows;
- equal-priority ambiguity;
- incompatible overlays;
- package not promoted;
- package revoked;
- tenant mismatch;
- environment mismatch;
- unsupported provider;
- invalid rollback reference.

---

## 34. Activation Priority

Priority may be used only within governed rules.

Priority shall not become a hidden override mechanism.

A deterministic tie-breaking strategy shall be documented and testable.

---

## 35. Baseline and Tenant Activation

A tenant may inherit a platform or domain baseline and optionally apply an approved tenant overlay.

Resolution shall produce one effective package composition.

---

# Part VII — Resolution Engine Vision

---

## 36. Resolution Mission

The Resolution Engine determines the exact effective metadata package for a runtime request.

It shall be:

- deterministic;
- tenant-aware;
- effective-dated;
- highly available;
- observable;
- cacheable;
- safe under failure.

---

## 37. Resolution Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Client as Runtime Client
    participant Resolver as Metadata Resolver
    participant Cache as Resolution Cache
    participant Activation as Activation Registry
    participant Package as Package Registry
    participant Store as Package Store

    Client->>Resolver: Resolve metadata context
    Resolver->>Resolver: Authenticate and normalize context
    Resolver->>Cache: Lookup normalized resolution key

    alt Cache hit
        Cache-->>Resolver: Package resolution
    else Cache miss
        Resolver->>Activation: Find eligible activations
        Activation-->>Resolver: Candidate activation set
        Resolver->>Resolver: Apply deterministic selection
        Resolver->>Package: Verify package status and compatibility
        Package-->>Resolver: Package metadata
        Resolver->>Store: Verify package object availability
        Store-->>Resolver: Integrity metadata
        Resolver->>Cache: Store safe resolution
    end

    Resolver-->>Client: Exact package and evidence
```

---

## 38. Resolution Output

The result should include:

```text
resolvedPackageId
packageVersion
packageHash
activationId
artifactId
artifactVersion
tenantId
environment
effectiveAt
overlaySetId
providerBindings
resolutionReason
cacheStatus
correlationId
```

---

## 39. Deterministic Selection

The resolver shall apply an ordered selection model.

A representative order may consider:

1. tenant exact match;
2. environment;
3. artifact identity;
4. effective time;
5. jurisdiction;
6. channel;
7. locale;
8. rollout group;
9. customer segment;
10. priority;
11. stable activation ID tie-breaker if policy allows.

The final order shall be defined in a dedicated resolution-policy document.

---

## 40. No Implicit Latest

The resolver shall never select a package merely because it is the newest available version.

Selection is based on activation.

---

## 41. Historical Resolution

Historical lookup shall allow the platform to determine which package was effective for:

- policy issuance;
- endorsement;
- claim registration;
- billing event;
- document generation;
- decision outcome;
- workflow execution.

Historical resolution may use:

- event effective time;
- activation history;
- persisted package reference;
- persisted package hash.

For high-value domain records, the exact package ID should be persisted by the owning domain service.

---

## 42. Resolution Evidence

The resolver shall expose explainable evidence such as:

- candidate activations considered;
- selected activation;
- rejected candidates and reasons;
- overlay applied;
- compatibility decision;
- cache hit or miss;
- package-integrity status.

Sensitive policy details shall be protected.

---

# Part VIII — Runtime Provider Contracts

---

## 43. Provider Model

Metadata Runtime resolves packages.

Runtime Providers execute artifact semantics.

Examples include:

- Form Runtime;
- Rule Engine;
- Decision Engine;
- Workflow Engine;
- Document Service;
- Notification Service;
- Mapping Runtime;
- Reporting Runtime;
- AI Gateway;
- Search Runtime.

---

## 44. Provider Registration

A provider registration should declare:

```text
providerId
providerVersion
contractVersion
supportedArtifactTypes
supportedSchemaRanges
supportedComponentRanges
environmentSupport
tenantSupport
capabilities
status
owner
```

---

## 45. Provider Compatibility

A package may be activated only when required providers are compatible with:

- artifact schema;
- component versions;
- platform release;
- environment;
- tenant policy;
- package manifest.

---

## 46. Provider Binding

Provider binding may be:

- fixed in package manifest;
- resolved through an approved provider alias;
- environment-specific within a governed compatibility range.

Runtime shall not use arbitrary providers.

---

## 47. Provider Failure

Metadata Runtime shall distinguish:

- package resolution success;
- provider availability;
- provider execution failure.

A provider outage shall not corrupt activation state.

---

## 48. Domain Ownership

A runtime provider may request domain actions only through authenticated REST commands to owning services.

Metadata packages do not own domain invariants, domain persistence, or domain events.

---

# Part IX — Tenant and Overlay Vision

---

## 49. Tenant Isolation

Every package registration, activation, resolution, cache key, log, metric, event, and object reference shall preserve tenant scope.

---

## 50. Tenant Scopes

Supported scopes may include:

- Platform;
- Domain Baseline;
- Tenant Group;
- Tenant;
- Dedicated Deployment.

---

## 51. Tenant Overlay

A tenant overlay is an approved immutable package or patch set that modifies only allowed baseline paths.

Metadata Runtime shall:

- verify overlay compatibility;
- apply deterministic composition order;
- prevent protected-path modification;
- expose combined resolution evidence;
- preserve baseline and overlay identities;
- support independent rollback.

---

## 52. Overlay Composition

A conceptual composition order may be:

1. platform baseline;
2. domain baseline;
3. product baseline;
4. tenant group overlay;
5. tenant overlay;
6. channel or locale variation.

The exact model shall be governed and limited.

---

## 53. Overlay Safety

Overlay application shall fail closed when:

- baseline version is incompatible;
- protected path is modified;
- overlay is revoked;
- tenant mismatch exists;
- dependency closure is incomplete;
- provider compatibility fails.

---

# Part X — Cache Vision

---

## 54. Cache Objectives

Caching shall reduce resolution latency without weakening correctness.

Cache loss shall reduce performance but not correctness.

---

## 55. Cache Layers

Possible cache layers include:

- in-process package metadata cache;
- Redis resolution cache;
- object-store client cache;
- runtime-provider local package cache;
- frontend runtime asset cache.

---

## 56. Cache Key

A resolution-cache key should include all dimensions that influence selection:

```text
tenant
environment
artifact identity
effective-time bucket or activation generation
channel
locale
jurisdiction
rollout group
overlay generation
provider compatibility generation
```

---

## 57. Cache Invalidation

Invalidation may be triggered by:

- activation created;
- activation superseded;
- activation suspended;
- package revoked;
- overlay changed;
- provider compatibility changed;
- tenant entitlement changed.

---

## 58. Generation-Based Invalidation

A generation identifier may allow efficient invalidation.

The resolver may include:

- tenant activation generation;
- package registry generation;
- provider compatibility generation.

---

## 59. Cache Stampede Protection

The cache strategy should include:

- bounded locking;
- single-flight behavior;
- jittered expiry;
- stale-while-revalidate only where correctness permits;
- request coalescing.

---

## 60. Negative Caching

Short-lived negative caching may be used for:

- no activation;
- package temporarily unavailable;
- invalid lookup key.

Negative cache duration shall be conservative.

---

# Part XI — Security Vision

---

## 61. Security Objectives

Metadata Runtime shall protect:

- package confidentiality;
- package integrity;
- activation integrity;
- tenant isolation;
- provider authorization;
- operational administration;
- historical evidence;
- package export.

---

## 62. Authentication

Runtime clients shall authenticate using approved service identities.

Interactive administrators authenticate through Identity Platform.

---

## 63. Authorization

Representative permissions may include:

```text
metadata.package.read
metadata.package.register
metadata.package.promote
metadata.package.revoke
metadata.activation.read
metadata.activation.create
metadata.activation.approve
metadata.activation.rollback
metadata.resolution.execute
metadata.support.inspect
```

---

## 64. Package Read Access

Runtime clients shall receive only packages required for their registered artifact types and tenant scope.

---

## 65. Package Integrity

Package integrity shall use:

- content hashes;
- manifest hashes;
- object-store integrity;
- registration evidence;
- optional signing where approved;
- periodic reconciliation.

---

## 66. Secret Handling

Packages may contain secret references.

Packages shall not contain actual secret values.

Runtime providers retrieve secrets from approved secret stores under their own service identities.

---

## 67. Administrative Security

High-impact operations may require:

- step-up authentication;
- dual approval;
- reason;
- temporary privilege;
- audit;
- break-glass procedure;
- post-action review.

Examples:

- production activation;
- production rollback;
- package revocation;
- cross-tenant support inspection.

---

## 68. Data Classification

Metadata packages may contain commercially sensitive:

- pricing logic;
- underwriting rules;
- mappings;
- product definitions;
- regulatory behavior;
- document content.

Classification shall influence:

- access;
- export;
- retention;
- logging;
- support;
- backup.

---

# Part XII — Resilience and Availability

---

## 69. Availability Objective

Metadata Runtime is production-critical.

Its availability target shall be higher than Product Studio because runtime services may depend on resolution.

---

## 70. Failure Isolation

Failures shall be isolated across:

- package registration;
- activation administration;
- resolution;
- cache;
- provider compatibility;
- object storage;
- events;
- support tooling.

A registry-administration failure should not stop cached runtime resolution.

---

## 71. Product Studio Outage

During Product Studio outage:

- existing packages remain available;
- existing activations remain effective;
- runtime resolution continues;
- no new publication is accepted through Studio;
- runtime behavior remains stable.

---

## 72. Database Failure

Resilience measures may include:

- database backup;
- replica or recovery strategy;
- connection resilience;
- bounded retries;
- cache retention;
- graceful degradation.

The exact topology shall be defined in deployment and recovery documents.

---

## 73. Redis Failure

On Redis loss:

- resolver falls back to authoritative registry;
- performance may degrade;
- correctness is preserved;
- cache rebuild occurs safely.

---

## 74. Object Store Failure

If the package object is unavailable:

- new uncached loads fail safely;
- cached verified packages may continue within policy;
- activation is not changed;
- alerts are raised;
- integrity reconciliation begins.

---

## 75. Kafka Failure

Event publication delay shall not invalidate authoritative registry transactions.

A transactional outbox shall preserve events for later publication.

---

## 76. Temporal Failure

Temporal may coordinate activation administration or package registration workflows.

Temporal outage shall not stop existing runtime resolution.

---

## 77. Runtime Provider Failure

Metadata Runtime may still resolve the correct package even when a provider is unavailable.

Resolution responses should distinguish package availability from provider health where appropriate.

---

# Part XIII — Rollback and Revocation

---

## 78. Rollback Principle

Rollback activates a previously approved immutable package.

Rollback does not edit the current package.

---

## 79. Rollback Preconditions

Rollback shall verify:

- target package exists;
- target package is not revoked;
- target package is compatible;
- tenant and environment match;
- effective time is valid;
- overlay compatibility;
- required approval;
- rollback reason;
- operational readiness.

---

## 80. Rollback Execution

```mermaid
sequenceDiagram
    autonumber
    participant Operator
    participant API as Metadata Runtime API
    participant Registry as Activation Registry
    participant Resolver
    participant Cache
    participant Audit

    Operator->>API: Request rollback
    API->>API: Authorize and validate target package
    API->>Registry: Create superseding activation
    Registry-->>API: Activation committed
    API->>Cache: Invalidate affected resolution keys
    API->>Audit: Record rollback evidence
    API-->>Operator: Rollback activation ID
    Resolver->>Registry: Resolve new effective activation
```

---

## 81. Emergency Revocation

Revocation may be required for:

- security defect;
- legal prohibition;
- corrupted package;
- invalid data exposure;
- severe runtime defect.

Revocation may:

- block new activations;
- block package resolution;
- require emergency fallback;
- notify affected tenants;
- initiate incident response.

---

## 82. Safe Fallback

Fallback policy may choose:

- prior approved package;
- tenant baseline;
- controlled unavailability;
- manual intervention.

Fallback shall never silently choose an arbitrary latest version.

---

# Part XIV — Observability Vision

---

## 83. Observability Objectives

Operations shall be able to answer:

- which package was resolved;
- why it was selected;
- which activation applied;
- whether cache was used;
- whether integrity passed;
- which provider was selected;
- which tenant and context were involved;
- whether rollback or revocation affected the result;
- how long resolution took.

---

## 84. Metrics

Recommended metrics include:

- resolution request rate;
- resolution latency;
- cache hit rate;
- cache miss rate;
- no-activation rate;
- ambiguity rate;
- package-load latency;
- package-integrity failure;
- activation count;
- scheduled activation count;
- rollback count;
- revocation count;
- provider incompatibility;
- object-store failure;
- database failure;
- outbox backlog.

---

## 85. Tracing

Traces should link:

- runtime client;
- API Gateway;
- resolver;
- cache;
- activation registry;
- package registry;
- object storage;
- runtime provider;
- domain service where applicable.

---

## 86. Structured Logging

Logs may include:

- tenant ID;
- artifact key;
- package ID;
- activation ID;
- provider ID;
- environment;
- effective time;
- cache status;
- correlation ID;
- error code.

Sensitive metadata content shall not be logged by default.

---

## 87. Audit

Audit-worthy actions include:

- package registration;
- package promotion;
- activation creation;
- activation approval;
- activation suspension;
- rollback;
- revocation;
- package export;
- privileged support inspection;
- compatibility override.

---

## 88. Operational Dashboards

Dashboards should show:

- active packages;
- active tenants;
- scheduled activations;
- resolution health;
- cache performance;
- package-integrity state;
- provider compatibility;
- rollback and revocation history;
- tenant impact;
- service objectives.

---

# Part XV — Data and Storage Vision

---

## 89. Authoritative Stores

Metadata Runtime may use:

- PostgreSQL for package and activation registry state;
- object storage for immutable package content;
- Redis for derived cache;
- Kafka for lifecycle events;
- audit storage through Audit Service.

---

## 90. PostgreSQL Responsibilities

PostgreSQL should store:

- package registry records;
- package lifecycle;
- promotion state;
- activation records;
- effective dates;
- overlay associations;
- provider compatibility references;
- idempotency;
- outbox;
- operational reconciliation state.

---

## 91. Object Storage Responsibilities

Object storage should hold:

- package archives;
- package manifests;
- artifact content;
- generated runtime plans;
- compatibility evidence;
- package documentation;
- integrity metadata.

---

## 92. Redis Responsibilities

Redis may store:

- resolution cache;
- package metadata cache;
- activation generation;
- short-lived negative cache;
- distributed single-flight coordination.

Redis is never authoritative.

---

## 93. Retention

Retention shall preserve packages required for:

- active runtime;
- historical interpretation;
- rollback;
- legal hold;
- audit;
- recovery.

---

## 94. Archival

Inactive old packages may be archived to lower-cost storage while preserving:

- identity;
- hash;
- manifest;
- retrieval path;
- restore procedure;
- access control.

---

# Part XVI — API and Event Vision

---

## 95. REST API Families

Metadata Runtime should expose REST APIs for:

- package registration;
- package query;
- package verification;
- package promotion;
- activation creation;
- activation query;
- activation approval;
- activation suspension;
- rollback;
- revocation;
- runtime resolution;
- provider compatibility;
- support inspection;
- operational reconciliation.

---

## 96. Runtime Resolution API

A representative operation:

```text
POST /api/metadata-runtime/v1/resolutions
```

The request supplies trusted resolution context.

The response returns exact package and evidence.

---

## 97. Administrative APIs

Administrative APIs shall be separated logically from high-volume resolution APIs.

They may use:

- different rate limits;
- stronger permissions;
- step-up authentication;
- separate deployment scaling;
- separate network controls.

---

## 98. Event Families

Representative events include:

- `PackageRegistered`;
- `PackageVerified`;
- `PackagePromoted`;
- `PackageSuspended`;
- `PackageRevoked`;
- `ActivationScheduled`;
- `ActivationStarted`;
- `ActivationEnded`;
- `ActivationRolledBack`;
- `ResolutionPolicyChanged`;
- `ProviderCompatibilityChanged`.

---

## 99. Event Consumers

Consumers may include:

- runtime providers;
- caches;
- operations dashboards;
- tenant-management services;
- Product Studio;
- audit and compliance systems;
- deployment tooling;
- support systems.

---

# Part XVII — Deployment Vision

---

## 100. Initial Deployment

The initial deployment may use:

- Metadata Runtime REST service;
- PostgreSQL;
- Redis;
- Kafka;
- object storage;
- OpenTelemetry collector;
- Docker Compose.

---

## 101. Logical Separation

Even when initially deployed as one modular service, internal boundaries should separate:

- Package Registry;
- Activation Registry;
- Resolution Engine;
- Compatibility;
- Cache Coordination;
- Administration;
- Reconciliation;
- Event Publication.

---

## 102. Future Extraction

Potential extraction candidates include:

- high-volume Resolution Service;
- Package Registry Service;
- Activation Administration Service;
- Provider Compatibility Service.

Extraction requires measurable need.

---

## 103. Scale Direction

The Resolution Engine is likely to scale differently from administration.

The architecture should allow:

- multiple stateless resolver instances;
- shared cache;
- read-optimized registry access;
- package preloading;
- tenant-aware rate control;
- provider-specific routing.

---

## 104. Docker Compose Baseline

Docker Compose is the approved baseline for:

- development;
- integration;
- controlled initial production where suitable.

A future cluster orchestrator requires ADR and measurable operational need.

---

# Part XVIII — Quality Attributes

---

## 105. Availability

Resolution shall remain available through Product Studio outage and ordinary cache failure.

---

## 106. Performance

Resolution should normally complete with low latency.

Performance targets shall distinguish:

- cache hit;
- cache miss;
- package load;
- historical resolution;
- large overlay composition.

---

## 107. Scalability

The architecture shall support:

- many tenants;
- many products;
- many activation rules;
- high request volume;
- many locales and channels;
- large package catalogues;
- staged rollouts.

---

## 108. Security

Tenant, package, activation, provider, and administrative boundaries shall be protected.

---

## 109. Auditability

Every runtime package selection shall be explainable.

Every activation change shall be auditable.

---

## 110. Recoverability

Registry state, package objects, cache, and activation history shall have tested recovery procedures.

---

## 111. Modifiability

New artifact types and providers should be added through registrations and contracts rather than kernel changes.

---

## 112. Interoperability

REST, OpenAPI, JSON Schema, Kafka, and object-storage standards support broad integration.

---

## 113. Testability

Resolution policies, activation conflicts, cache behavior, compatibility, rollback, and historical lookup shall be independently testable.

---

# Part XIX — Governance Vision

---

## 114. Ownership

Metadata Runtime shall have named owners for:

- platform product;
- architecture;
- package registry;
- activation registry;
- resolution policy;
- security;
- operations;
- data;
- quality;
- runtime-provider compatibility.

---

## 115. Governance Decisions

Governance review is required for:

- new resolution dimension;
- new activation precedence;
- new tenant-overlay layer;
- new runtime provider;
- package-manifest breaking change;
- emergency fallback policy;
- package-signing policy;
- new dedicated tenancy mode;
- deployment topology change.

---

## 116. Policy Catalogue

Metadata Runtime should maintain governed policies for:

- resolution;
- activation conflicts;
- effective dating;
- promotion;
- rollback;
- revocation;
- retention;
- provider compatibility;
- package export;
- support access;
- cache invalidation.

---

## 117. Architecture Fitness Functions

Automated controls should verify:

- runtime does not access draft stores;
- packages are immutable;
- every activation references a registered package;
- every active package passed integrity verification;
- every resolution is tenant-scoped;
- cache keys include all selection dimensions;
- rollback targets immutable approved packages;
- revoked packages cannot be newly resolved;
- providers are compatible;
- secret values are absent from packages;
- every activation mutation emits audit;
- historical package references remain retrievable.

---

# Part XX — Initial Delivery Priorities

---

## 118. Priority 1 — Package Registry Foundation

Deliver:

- package identity;
- package manifest;
- package registration;
- hash verification;
- object-store reference;
- lifecycle;
- OpenAPI;
- audit;
- events.

---

## 119. Priority 2 — Activation Registry

Deliver:

- activation entity;
- effective dates;
- tenant and environment scope;
- conflict detection;
- scheduling;
- approval;
- rollback reference;
- activation events.

---

## 120. Priority 3 — Resolution Engine

Deliver:

- normalized context;
- deterministic selection;
- package verification;
- resolution evidence;
- REST API;
- tenant isolation;
- historical lookup.

---

## 121. Priority 4 — Cache

Deliver:

- Redis resolution cache;
- generation invalidation;
- package metadata cache;
- cache metrics;
- cache-failure fallback.

---

## 122. Priority 5 — Runtime Form Integration

Deliver:

- Form Runtime provider registration;
- active package resolution;
- form-schema retrieval;
- tenant-aware rendering;
- exact version evidence.

This completes the first Product Studio-to-runtime vertical slice.

---

## 123. Priority 6 — Operational Readiness

Deliver:

- dashboards;
- alerts;
- reconciliation;
- restore;
- rollback test;
- package integrity scan;
- performance baseline;
- support runbook.

---

# Part XXI — Risks and Trade-Offs

---

## 124. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| MDR-001 | Runtime reads mutable metadata | Non-reproducible behavior | Immutable package boundary |
| MDR-002 | Resolver uses implicit latest | Unsafe activation | Explicit activation registry |
| MDR-003 | Product Studio becomes runtime dependency | Production outage | Independent stores and APIs |
| MDR-004 | Cache key omits a selection dimension | Wrong package | Governed normalized key |
| MDR-005 | Activation precedence is ambiguous | Non-deterministic behavior | Explicit policy and conflict checks |
| MDR-006 | Overlay modifies protected behavior | Tenant risk | Protected-path validation |
| MDR-007 | Package is corrupted in storage | Runtime defect | Hash verification and reconciliation |
| MDR-008 | Revoked package remains cached | Security risk | Generation invalidation |
| MDR-009 | Provider compatibility is not checked | Execution failure | Activation gate |
| MDR-010 | Historical package is deleted | Audit failure | Retention policy |
| MDR-011 | Rollback chooses an arbitrary version | Further incident | Approved rollback reference |
| MDR-012 | Administration and resolution share failure domain | Availability risk | Modular boundaries and future extraction |

---

## 125. Trade-Offs

### 125.1 Dynamic Resolution versus Persisted Package Reference

Dynamic resolution is useful before a domain transaction begins.

The owning domain service should persist the exact package ID for important records.

### 125.2 Rich Activation Dimensions versus Complexity

More dimensions increase flexibility.

They also increase ambiguity, cache complexity, and testing cost.

Only governed dimensions should be allowed.

### 125.3 Overlay Composition versus Prebuilt Tenant Packages

Runtime overlay composition improves flexibility.

Prebuilt composed packages improve predictability and performance.

The architecture should support a controlled strategy and may prefer precomposition for high-volume cases.

### 125.4 Shared Resolver versus Provider-Specific Resolution

A shared resolver ensures consistency.

Providers may still maintain local verified package caches for performance.

### 125.5 Strong Consistency versus Availability

Activation administration requires strong consistency.

Runtime reads may use carefully controlled caches and replicated views.

---

# Part XXII — Advantages and Limitations

---

## 126. Advantages

Metadata Runtime provides:

- safe metadata-driven production behavior;
- runtime independence from Product Studio;
- exact effective-dated package selection;
- tenant-aware activation;
- rollback;
- historical reproducibility;
- provider compatibility;
- controlled caching;
- strong audit;
- multi-domain extensibility.

---

## 127. Limitations

The architecture requires:

- disciplined package publication;
- activation governance;
- careful cache-key design;
- provider registration;
- retention investment;
- operational monitoring;
- conflict-policy clarity;
- explicit domain persistence of package evidence where required.

Metadata Runtime does not remove the need for:

- domain invariants;
- domain authorization;
- domain-service ownership;
- runtime-provider testing;
- controlled release management.

---

# Part XXIII — Decisions Confirmed

---

## 128. Metadata Runtime Vision Decisions

This document confirms:

1. Metadata Runtime is a production platform separate from Product Studio.
2. Runtime reads immutable published packages only.
3. Package use requires explicit activation.
4. Resolution is deterministic and tenant-aware.
5. Effective dating is first-class.
6. Runtime never selects unbounded latest versions.
7. Packages and manifests are integrity-verified.
8. Product Studio outage does not stop runtime resolution.
9. Runtime providers execute artifact semantics.
10. Domain services retain invariants and persistence ownership.
11. Redis is a derived cache, not an authoritative store.
12. Rollback activates a prior immutable package.
13. Historical package interpretation is mandatory.
14. The initial deployment may be a modular service on Docker Compose.
15. New artifact types and providers enter through governed contracts.

---

# Part XXIV — Planned Metadata Runtime Documents

---

## 129. Follow-On Documents

The recommended Metadata Runtime architecture set is:

1. `metadata-runtime/02-logical-architecture.md`
2. `metadata-runtime/03-package-model.md`
3. `metadata-runtime/04-activation-model.md`
4. `metadata-runtime/05-resolution-engine.md`
5. `metadata-runtime/06-runtime-provider-contract.md`
6. `metadata-runtime/07-cache-architecture.md`
7. `metadata-runtime/08-security-model.md`
8. `metadata-runtime/09-data-model.md`
9. `metadata-runtime/10-api-contracts.md`
10. `metadata-runtime/11-observability-and-operations.md`
11. `metadata-runtime/12-test-strategy.md`
12. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXV — Review and Approval

---

## 130. Review Questions

1. Is Metadata Runtime clearly separated from Product Studio?
2. Is the package model sufficiently immutable?
3. Is activation explicit and effective-dated?
4. Is resolution deterministic?
5. Are all required context dimensions identified?
6. Is implicit latest-version selection prohibited?
7. Is tenant isolation complete?
8. Are overlays governed safely?
9. Are runtime-provider boundaries clear?
10. Is Product Studio operational independence explicit?
11. Is cache authority correctly limited?
12. Are rollback and revocation safe?
13. Is historical interpretation sufficient?
14. Are security and secret boundaries complete?
15. Are resilience and availability priorities appropriate?
16. Is observability adequate?
17. Are data stores appropriately assigned?
18. Are governance and fitness functions enforceable?
19. Are delivery priorities realistic?
20. Is the follow-on document sequence correct?

---

## 131. Approval Criteria

This document may move from `Draft` to `Review` when:

- vision;
- mission;
- scope;
- principles;
- package model;
- registry;
- activation;
- resolution;
- provider;
- tenancy;
- overlay;
- cache;
- security;
- resilience;
- rollback;
- observability;
- data;
- API;
- deployment;
- quality;
- governance;
- delivery priorities;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Runtime Platform Architect approves;
- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Security Architect approves;
- Data Architect approves;
- Runtime Provider Owners approve;
- Operations Architect approves;
- Quality Architect approves;
- package-manifest ownership is assigned;
- activation-policy ownership is assigned;
- initial resolution dimensions are approved;
- required Metadata Runtime ADRs are accepted.

---

## 132. References

### 132.1 Repository References

- Product Studio documents listed in Section 2;
- platform foundation documents;
- platform architecture documents;
- future Metadata Runtime documents listed in Section 129.

### 132.2 External References

- Domain-Driven Design
- OpenAPI Specification
- JSON Schema
- PostgreSQL
- Redis
- Apache Kafka
- Temporal durable-execution principles
- OpenTelemetry
- Docker
- Testcontainers
- Effective-dating and configuration-management patterns
