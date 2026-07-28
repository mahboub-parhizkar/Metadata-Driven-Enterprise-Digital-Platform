# Metadata Runtime Package Model
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-PKG-003  
Owner: Metadata Package Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the package model for Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

A Metadata Package is the immutable production release unit that carries one root artifact and its exact runtime dependency closure from Product Studio publication into runtime activation and execution.

The package model is the contract between:

- Product Studio publication;
- Metadata Runtime package registration;
- release and promotion tooling;
- activation administration;
- runtime resolution;
- runtime providers;
- operations;
- audit;
- disaster recovery.

The package model shall ensure that production runtime behavior is:

- immutable;
- reproducible;
- integrity-verified;
- versioned;
- tenant-aware;
- environment-promotable;
- runtime-provider compatible;
- traceable;
- recoverable;
- historically interpretable.

This document defines:

- package identity;
- package boundaries;
- package content;
- package manifests;
- dependency locking;
- package hashes;
- integrity;
- lifecycle;
- promotion;
- runtime-provider declarations;
- tenant scope;
- overlays;
- storage;
- registration;
- verification;
- delivery;
- retention;
- revocation;
- archival;
- APIs;
- events;
- observability;
- security;
- testing;
- governance.

The package model is domain-neutral.

It shall support insurance-first artifacts while remaining extensible to banking, healthcare, government, logistics, ERP, CRM, telecom, utilities, retail, manufacturing, education, and public-sector case management.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)

It depends on:

- [`../product-studio/03-artifact-model.md`](../product-studio/03-artifact-model.md)
- [`../product-studio/05-component-registry.md`](../product-studio/05-component-registry.md)
- [`../product-studio/07-publication-and-promotion.md`](../product-studio/07-publication-and-promotion.md)
- [`../product-studio/09-studio-data-model.md`](../product-studio/09-studio-data-model.md)
- [`../product-studio/10-studio-api-contracts.md`](../product-studio/10-studio-api-contracts.md)

It is governed by:

- metadata-driven platform principles;
- design-time and runtime separation;
- security;
- tenancy;
- data;
- integration;
- cloud-native operation;
- disaster recovery;
- governance;
- quality attributes.

---

## 3. Audience

Primary readers include:

- Metadata Package Architects;
- Product Studio architects;
- Metadata Runtime architects;
- backend engineers;
- runtime-provider owners;
- release engineers;
- data architects;
- security architects;
- QA engineers;
- operations engineers;
- audit and compliance stakeholders;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- package identity;
- package versioning;
- root artifact;
- dependency closure;
- package manifest;
- content hashes;
- package hash;
- package layout;
- package lifecycle;
- registration;
- verification;
- promotion;
- provider compatibility;
- tenant scope;
- overlay packaging;
- storage;
- retrieval;
- revocation;
- retention;
- archival;
- APIs;
- events;
- observability;
- testing;
- governance.

### 4.2 Out of Scope

- final JSON Schema for every manifest version;
- exact archive format;
- final signing technology;
- complete activation model;
- complete resolution policy;
- exact object-storage vendor;
- exact database DDL;
- detailed runtime-provider implementation;
- final content-distribution topology.

---

## 5. Package Model Objectives

The package model shall:

1. Define one immutable runtime release unit.
2. Preserve root artifact identity.
3. Lock exact dependency versions.
4. Preserve package reproducibility.
5. Verify package integrity.
6. Support runtime-provider compatibility checks.
7. Support promotion without rebuild.
8. Support tenant-scoped and platform-scoped packages.
9. Support approved overlays.
10. Support historical interpretation.
11. Support rollback.
12. Support revocation.
13. Support independent object storage.
14. Support low-latency runtime retrieval.
15. Avoid secret values.
16. Remain extensible to new artifact types.
17. Preserve compatibility across platform releases.

---

# Part I — Package Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| Package Is Immutable | Package bytes and manifest never change after registration |
| One Package, One Identity | Every package has a globally unique immutable identity |
| Root Artifact Is Explicit | Package purpose is anchored to one root artifact |
| Dependencies Are Exact | Runtime packages never contain unresolved version ranges |
| Content Is Verifiable | Every included content object has an integrity hash |
| Promotion Does Not Rebuild | The same package bytes move across environments |
| Runtime Providers Are Declared | Required providers and compatibility ranges are explicit |
| Tenant Scope Is Explicit | Platform, domain, tenant-group, and tenant scope are represented |
| No Secret Values | Packages may contain references, not actual secrets |
| Historical Retention Is Deliberate | Packages required for audit and rollback are retained |
| Revocation Is Explicit | Unsafe packages are blocked through lifecycle state |
| Storage Is Externalized | Large immutable package objects use object storage |
| Manifest Is Authoritative | Runtime interpretation begins from the manifest |
| Unknown Content Fails Safely | Unsupported manifest sections do not silently execute |
| Reproducibility Is Measurable | Same inputs and tooling should produce same package hash |

---

# Part II — Package Definition

---

## 7. Metadata Package

A Metadata Package is an immutable, self-describing production artifact containing:

- one root artifact;
- the root artifact’s exact runtime dependency closure;
- exact component versions;
- exact runtime-provider requirements;
- package metadata;
- integrity information;
- compatibility information;
- tenant scope;
- optional generated runtime plans;
- optional approved overlays;
- publication evidence references.

---

## 8. Package Boundary

A package boundary defines what must travel together to guarantee deterministic runtime behavior.

The boundary shall include every item whose absence or version drift could change execution.

Examples:

- form and field schemas;
- rules referenced by form fields;
- decision tables referenced by rules;
- workflow definitions referenced by product version;
- document fragments referenced by templates;
- notification templates referenced by workflow;
- mappings referenced by integration operations;
- component definitions required for rendering or execution;
- runtime-provider bindings.

---

## 9. Root Artifact

The root artifact establishes package meaning.

Examples:

- Product Version;
- Form;
- Workflow;
- Document Template;
- Notification Template;
- Mapping;
- Rule Set;
- Decision Model;
- Reporting Definition.

The same artifact may appear:

- as a root in one package;
- as a dependency in another package.

---

## 10. Package Granularity

Package granularity shall balance:

- independent activation;
- reuse;
- runtime load time;
- dependency duplication;
- rollback scope;
- operational simplicity;
- change frequency.

### 10.1 Fine-Grained Package

One package per small artifact.

Advantages:

- independent activation;
- reduced package size.

Limitations:

- more resolution calls;
- more dependency coordination;
- greater activation complexity.

### 10.2 Coarse-Grained Package

One package containing a large product ecosystem.

Advantages:

- simpler runtime retrieval;
- one consistent release boundary.

Limitations:

- larger package;
- broader rollback;
- more duplicated content;
- slower publication.

### 10.3 Recommended Direction

Use a package around one meaningful activation boundary, typically:

- Product Version package;
- standalone Workflow package;
- standalone Document package;
- standalone Mapping package;
- standalone shared Rule package where independently governed.

---

# Part III — Package Identity

---

## 11. Package Identity Fields

A package should contain:

```text
packageId
packageVersion
packageType
rootArtifactId
rootArtifactVersion
rootArtifactType
tenantScope
tenantId
manifestVersion
packageHash
manifestHash
createdAt
publishedAt
registeredAt
```

---

## 12. Package ID

`packageId` is an opaque globally unique identifier.

It identifies one immutable package instance.

It shall not be reused.

---

## 13. Package Version

`packageVersion` is a human-readable version.

It may follow semantic versioning where appropriate.

Package version semantics should reflect:

- breaking runtime change;
- backward-compatible behavior addition;
- metadata-only correction.

The authoritative identity remains `packageId`.

---

## 14. Root Artifact Version

The root artifact version is distinct from package version.

A package version may differ because:

- dependency lock changes;
- provider binding changes;
- packaging-tool changes;
- security correction;
- package-layout migration.

---

## 15. Package Type

Representative package types:

- PRODUCT_VERSION;
- FORM;
- WORKFLOW;
- RULE_SET;
- DECISION_MODEL;
- DOCUMENT_TEMPLATE;
- NOTIFICATION_TEMPLATE;
- MAPPING;
- REFERENCE_DATA;
- REPORTING_DEFINITION;
- TENANT_OVERLAY;
- COMPOSED_TENANT_PACKAGE.

---

## 16. Package Namespace

A package may use a logical namespace such as:

```text
insurance.motor.private-passenger
```

Namespace supports discovery.

It does not replace stable IDs.

---

# Part IV — Package Manifest

---

## 17. Manifest Purpose

The Package Manifest is the authoritative structured description of package content and runtime requirements.

It allows Metadata Runtime and providers to:

- verify identity;
- verify integrity;
- understand dependencies;
- validate compatibility;
- determine tenant scope;
- locate package content;
- determine execution providers;
- inspect lifecycle metadata;
- support audit.

---

## 18. Manifest Sections

A manifest should include:

1. Manifest Metadata;
2. Package Identity;
3. Root Artifact;
4. Included Artifacts;
5. Dependency Lock;
6. Component Lock;
7. Runtime Provider Requirements;
8. Tenant Scope;
9. Environment Compatibility;
10. Generated Runtime Plans;
11. Security Classification;
12. Integrity;
13. Publication Evidence;
14. Extension Metadata.

---

## 19. Manifest Metadata

Suggested fields:

```text
manifestVersion
manifestSchemaId
generatedBy
generatorVersion
generatedAt
canonicalizationVersion
hashAlgorithm
```

---

## 20. Included Artifact Entry

Each included artifact should declare:

```text
artifactId
artifactVersion
artifactType
schemaId
schemaVersion
contentPath
contentHash
classification
root
```

---

## 21. Dependency Lock Entry

Each dependency lock entry should declare:

```text
dependencyType
sourceArtifactId
targetArtifactId
targetArtifactVersion
targetContentHash
required
resolutionReason
```

---

## 22. Component Lock Entry

Each component lock entry should declare:

```text
componentId
componentVersion
manifestHash
runtimeProviderId
runtimeProviderVersion
sideEffectClass
```

---

## 23. Provider Requirement Entry

Each provider requirement should declare:

```text
providerId
providerVersion
contractVersion
artifactTypes
capabilities
required
fallbackAllowed
```

---

## 24. Tenant Scope Section

The manifest should declare:

```text
scopeType
tenantId
tenantGroupId
baselineId
overlaySetId
allowedEnvironments
```

---

## 25. Security Section

The manifest may declare:

```text
classification
containsPersonalData
containsSecretReferences
exportPolicy
supportPolicy
retentionClass
```

Actual secret values are prohibited.

---

## 26. Integrity Section

Integrity should include:

```text
packageHash
manifestHash
entryHashes
hashAlgorithm
signatureRef
verificationPolicyVersion
```

Signing may be introduced through ADR.

---

## 27. Manifest Extensions

Extensions shall be:

- namespaced;
- versioned;
- optional unless declared required;
- documented;
- safely ignored only when explicitly marked non-executable;
- rejected when required semantics are unsupported.

---

# Part V — Package Layout

---

## 28. Logical Package Layout

A package may use a logical structure such as:

```text
/
  manifest.json
  artifacts/
    root/
    dependencies/
  components/
  plans/
  schemas/
  documentation/
  evidence/
  signatures/
```

The final physical archive format shall be defined separately.

---

## 29. Manifest Location

The manifest shall be at a predictable package location.

Runtime tools shall not discover the manifest through directory scanning.

---

## 30. Artifact Content

Artifact content may use:

- JSON;
- text;
- approved binary resources;
- generated plans;
- template assets.

Executable arbitrary code shall not be embedded unless explicitly governed as a trusted provider artifact.

---

## 31. Schema Content

Schemas may be:

- included in package;
- referenced from a trusted immutable schema registry;
- both included and registered.

Packages shall not depend on mutable schema locations.

---

## 32. Generated Plans

Generated runtime plans may include:

- compiled form rendering plan;
- normalized rule graph;
- decision index;
- workflow execution plan;
- mapping execution plan;
- document rendering plan.

Generated plans shall declare:

- source artifact hash;
- generator version;
- provider compatibility;
- plan hash.

---

## 33. Documentation

Package documentation may include:

- business summary;
- field catalogue;
- rule catalogue;
- decision explanation;
- workflow diagram;
- change summary;
- provider requirements.

Documentation is useful but not authoritative for execution.

---

# Part VI — Dependency Closure

---

## 34. Dependency Closure Definition

Dependency closure is the complete set of exact runtime dependencies required by the root artifact.

---

## 35. Dependency Types

Representative dependency types:

- ARTIFACT_REFERENCE;
- COMPONENT_REFERENCE;
- SCHEMA_REFERENCE;
- PROVIDER_REFERENCE;
- REFERENCE_DATA_REFERENCE;
- TEMPLATE_FRAGMENT_REFERENCE;
- MAPPING_REFERENCE;
- WORKFLOW_REFERENCE;
- RULE_REFERENCE;
- DECISION_REFERENCE;
- DOCUMENT_REFERENCE;
- NOTIFICATION_REFERENCE.

---

## 36. Transitive Closure

Publication shall resolve transitive dependencies until:

- all required dependencies are exact;
- all versions are locked;
- all hashes are known;
- no cycle violates policy;
- all providers are compatible.

---

## 37. Optional Dependencies

Optional dependencies shall declare:

- condition;
- fallback;
- provider behavior;
- absence semantics.

Optionality shall not create hidden runtime network lookup.

---

## 38. Cycles

Cycles may be:

- prohibited;
- allowed for specific non-executable reference types;
- transformed during package generation.

Executable dependency cycles should fail publication unless explicitly supported.

---

## 39. Shared Dependencies

Shared artifacts may be:

- embedded in each package;
- referenced by immutable package ID;
- delivered through a shared baseline package.

The chosen strategy shall preserve exact versioning.

---

## 40. Dependency Conflict

Conflicts include:

- two required versions of same artifact;
- incompatible component versions;
- incompatible provider versions;
- inconsistent schema versions;
- incompatible tenant scope.

Conflict shall fail publication or package registration.

---

# Part VII — Versioning

---

## 41. Version Dimensions

The package model distinguishes:

- package version;
- root artifact version;
- dependency artifact version;
- component version;
- provider version;
- schema version;
- manifest version;
- packaging-tool version;
- canonicalization version.

---

## 42. Semantic Versioning Guidance

Semantic versioning may apply to:

- package;
- schemas;
- components;
- providers;
- manifest.

A major change indicates incompatibility.

A minor change adds backward-compatible capability.

A patch change corrects compatible behavior or metadata.

---

## 43. Package Version Rules

Package version shall increase when:

- content changes;
- dependency lock changes;
- provider binding changes;
- generated plan changes;
- integrity-relevant metadata changes.

---

## 44. Rebuild Without Semantic Change

A rebuild caused only by packaging tooling may still produce:

- a new package ID;
- a new package version or build metadata;
- a new package hash.

The manifest should explain semantic equivalence where applicable.

---

## 45. Supersession

A package may declare:

```text
supersedesPackageId
supersessionReason
migrationRequired
```

Supersession does not automatically activate the new package.

---

# Part VIII — Integrity and Authenticity

---

## 46. Integrity Objectives

Integrity controls shall detect:

- package-object corruption;
- manifest tampering;
- artifact-content tampering;
- missing files;
- unauthorized replacement;
- storage inconsistency;
- delivery corruption.

---

## 47. Canonicalization

Manifest and JSON content hashing requires canonicalization.

Canonicalization shall define:

- object property ordering;
- number representation;
- Unicode normalization;
- line endings;
- whitespace handling;
- null handling;
- list-order semantics.

---

## 48. Hashing

A cryptographically strong approved hash algorithm shall be used.

The algorithm shall be declared in the manifest.

---

## 49. Package Hash

The package hash should cover:

- manifest content excluding self-referential field;
- all included artifact content;
- generated plans;
- embedded schemas;
- required metadata files.

---

## 50. Manifest Hash

The manifest hash verifies the manifest independently.

---

## 51. Entry Hashes

Each content entry should have its own hash to support:

- partial verification;
- diagnostics;
- streaming;
- provider-local cache checks;
- reconciliation.

---

## 52. Signing

Digital signing may be introduced to verify publisher authenticity.

Signing design shall define:

- signer identity;
- trust chain;
- key rotation;
- signature format;
- revocation;
- offline verification;
- archival verification.

---

## 53. Verification Timing

Integrity verification occurs:

- during publication;
- during registration;
- during promotion;
- before first provider use;
- during periodic reconciliation;
- after restore;
- after package transfer.

---

# Part IX — Tenant Scope and Overlays

---

## 54. Package Scope Types

Supported scope types may include:

- PLATFORM;
- DOMAIN_BASELINE;
- TENANT_GROUP;
- TENANT;
- DEDICATED_DEPLOYMENT.

---

## 55. Platform Package

A platform package may be available to all eligible tenants.

Activation still controls runtime use.

---

## 56. Tenant Package

A tenant package is restricted to one tenant.

Metadata Runtime shall block cross-tenant registration, activation, resolution, and delivery.

---

## 57. Overlay Package

An overlay package contains:

- baseline package reference;
- baseline version constraint resolved to exact version before activation;
- structured patch;
- allowed-path policy;
- protected-path evidence;
- compatibility evidence;
- overlay hash.

---

## 58. Composed Tenant Package

A composed tenant package is a prebuilt immutable package containing final effective content.

It should include lineage to:

- baseline package;
- tenant overlay;
- channel overlay;
- locale overlay;
- composition-tool version.

---

## 59. Overlay Lineage

Lineage should include:

```text
baselinePackageId
overlayPackageIds
compositionOrder
compositionPolicyVersion
composedContentHash
```

---

# Part X — Runtime Provider Requirements

---

## 60. Provider Requirement Purpose

The package shall declare which runtime providers can interpret its content.

---

## 61. Required Provider

A required provider must be available and compatible before activation.

Examples:

- Form Runtime;
- Rule Engine;
- Decision Engine;
- Workflow Engine;
- Mapping Runtime;
- Document Service;
- Notification Service.

---

## 62. Provider Version

The package should lock an exact provider version or a governed compatible range resolved at activation.

For high-risk behavior, exact binding is preferred.

---

## 63. Capability Requirements

A package may require provider capabilities such as:

```text
supportsConditionalFields
supportsReasonCodes
supportsTemporalWorkflowPlanV2
supportsLocalizedTemplates
supportsMappingFunctionSetV3
```

---

## 64. Provider Fallback

Fallback is allowed only when:

- explicitly declared;
- compatibility is certified;
- behavior is equivalent or safely degraded;
- audit captures fallback use.

---

## 65. Provider Upgrade

A provider upgrade shall trigger:

- compatibility evaluation;
- affected-package inventory;
- contract tests;
- cache-generation change where needed;
- activation review for incompatible packages.

---

# Part XI — Package Lifecycle

---

## 66. Lifecycle States

Recommended package states:

- REGISTERED;
- VERIFIED;
- PROMOTED;
- AVAILABLE;
- DEPRECATED;
- SUSPENDED;
- REVOKED;
- ARCHIVED.

---

## 67. Registered

Package metadata exists.

Package is not yet eligible for activation.

---

## 68. Verified

Integrity, manifest, dependency, provider, tenant, and publication evidence checks passed.

---

## 69. Promoted

Package is approved for one or more environments.

---

## 70. Available

Package may be referenced by eligible activations.

---

## 71. Deprecated

Package remains usable for existing activations but should not be selected for new activation unless policy allows.

---

## 72. Suspended

Package is temporarily blocked for new resolution or activation according to incident policy.

---

## 73. Revoked

Package is unsafe or legally prohibited.

New activation and new resolution are blocked.

---

## 74. Archived

Package remains retained for history or legal need but is not ordinarily available.

---

## 75. Lifecycle Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> REGISTERED
    REGISTERED --> VERIFIED
    VERIFIED --> PROMOTED
    PROMOTED --> AVAILABLE
    AVAILABLE --> DEPRECATED
    AVAILABLE --> SUSPENDED
    AVAILABLE --> REVOKED
    DEPRECATED --> SUSPENDED
    DEPRECATED --> ARCHIVED
    SUSPENDED --> AVAILABLE
    SUSPENDED --> REVOKED
    REVOKED --> ARCHIVED
    ARCHIVED --> [*]
```

---

# Part XII — Registration

---

## 76. Registration Request

A package registration request should include:

```text
packageObjectRef
manifestObjectRef
packageHash
manifestHash
publicationEvidenceRef
idempotencyKey
```

---

## 77. Registration Preconditions

Registration requires:

- authenticated publisher service;
- valid tenant scope;
- approved publication evidence;
- object availability;
- supported manifest version;
- unique package identity;
- supported package type;
- size within policy;
- no prohibited content.

---

## 78. Registration Transaction

A successful registration should:

1. validate request;
2. verify object references;
3. persist package record;
4. persist verification request;
5. persist outbox event;
6. commit;
7. return package registration ID.

---

## 79. Idempotency

The same idempotency key and request shall return the original registration result.

The same key with different content shall fail.

---

## 80. Duplicate Package Content

A package with identical hash but different package ID may be:

- allowed and deduplicated physically;
- rejected;
- recorded as equivalent.

The policy shall be explicit.

---

# Part XIII — Verification

---

## 81. Verification Pipeline

```mermaid
flowchart LR
    Intake["Registration Intake"]
    Object["Object Availability"]
    Manifest["Manifest Schema"]
    Hashes["Hash Verification"]
    Dependencies["Dependency Lock"]
    Providers["Provider Compatibility"]
    Tenant["Tenant Scope"]
    Security["Security Scan"]
    Evidence["Publication Evidence"]
    Result["Verification Result"]

    Intake --> Object --> Manifest --> Hashes --> Dependencies --> Providers --> Tenant --> Security --> Evidence --> Result
```

---

## 82. Verification Severity

Checks may produce:

- PASS;
- WARNING;
- BLOCKING_FAILURE;
- SYSTEM_FAILURE.

Warnings require policy-defined handling.

---

## 83. Verification Evidence

Evidence should record:

- package ID;
- policy version;
- verifier versions;
- check results;
- timestamps;
- object hashes;
- provider results;
- security results;
- publication evidence reference.

---

## 84. Verification Failure

A failed package remains registered but unavailable.

Correction requires a new package.

---

# Part XIV — Promotion

---

## 85. Promotion Definition

Promotion authorizes the same immutable package for a target environment.

---

## 86. Promotion Evidence

Promotion may require:

- integration tests;
- security tests;
- performance tests;
- provider compatibility;
- tenant policy;
- release approval;
- rollback package.

---

## 87. Promotion Record

A promotion record should include:

```text
promotionId
packageId
sourceEnvironment
targetEnvironment
status
requestedBy
approvedBy
evidenceRefs
requestedAt
completedAt
```

---

## 88. Environment Eligibility

Package environment eligibility shall be explicit.

A production activation cannot reference a package not promoted to production.

---

# Part XV — Storage Model

---

## 89. Storage Responsibilities

Use:

- PostgreSQL for package registry metadata;
- object storage for package bytes and manifests;
- Redis for derived package metadata cache;
- Kafka for lifecycle events;
- Audit Service for audit records.

---

## 90. Object Naming

Object naming should be stable and non-secret.

A logical path may include:

```text
packages/{packageId}/{packageHash}/package.bin
packages/{packageId}/{packageHash}/manifest.json
```

---

## 91. Object Immutability

Object storage shall use:

- immutable object naming;
- write-once policy where practical;
- versioning;
- retention lock where required;
- checksums;
- encryption.

---

## 92. Physical Deduplication

Content-addressed storage may deduplicate identical content while preserving distinct registry identities.

---

## 93. Storage Classification

Storage policy may depend on:

- package classification;
- tenant isolation tier;
- legal hold;
- active state;
- archival state;
- disaster-recovery tier.

---

# Part XVI — Package Delivery

---

## 94. Delivery Modes

Metadata Runtime may provide:

- metadata response with package reference;
- signed object retrieval;
- streamed package response;
- provider preload notification;
- local package cache synchronization.

---

## 95. Delivery Authorization

The delivery layer shall verify:

- runtime service identity;
- tenant;
- package scope;
- environment;
- artifact type;
- provider registration;
- classification;
- activation relationship where required.

---

## 96. Delivery Response

A delivery response may include:

```text
packageId
packageVersion
packageHash
manifestHash
contentLocation
expiresAt
verificationTimestamp
```

---

## 97. Signed Access

Signed retrieval URLs shall be:

- short-lived;
- audience-bound where possible;
- tenant-scoped;
- non-reusable according to policy;
- audited for restricted packages.

---

## 98. Streaming

Streaming through Metadata Runtime may be used when:

- object-store access cannot be delegated;
- authorization must be centralized;
- network topology requires mediation.

---

# Part XVII — Revocation and Suspension

---

## 99. Suspension

Suspension is temporary.

It may:

- block new activation;
- block new package delivery;
- allow existing provider-local package use under incident policy;
- trigger cache invalidation;
- trigger operator alert.

---

## 100. Revocation

Revocation is stronger.

It may be caused by:

- security vulnerability;
- legal prohibition;
- corrupted content;
- unsafe business rule;
- data leakage;
- invalid approval;
- severe provider incompatibility.

---

## 101. Revocation Impact Analysis

Revocation shall identify:

- active activations;
- scheduled activations;
- affected tenants;
- affected providers;
- rollback packages;
- historical records;
- cached copies;
- preloaded provider copies.

---

## 102. Revocation Event

Revocation shall publish a high-priority lifecycle event.

Consumers should:

- invalidate caches;
- stop new loads;
- switch to approved fallback where policy permits;
- preserve incident evidence.

---

# Part XVIII — Retention and Archival

---

## 103. Retention Drivers

Retention depends on:

- active use;
- rollback need;
- historical interpretation;
- legal hold;
- regulatory retention;
- audit;
- tenant offboarding;
- disaster recovery.

---

## 104. Active Package Retention

Active and rollback packages shall remain in primary accessible storage.

---

## 105. Historical Package Retention

Packages referenced by:

- policies;
- endorsements;
- claims;
- billing;
- documents;
- decisions;
- workflows;

shall remain retrievable for required retention periods.

---

## 106. Archival

Archived packages may move to lower-cost storage.

The registry shall preserve:

- package identity;
- manifest;
- hashes;
- archive location;
- restore procedure;
- retention expiry.

---

## 107. Deletion

Deletion requires:

- no active activation;
- no rollback dependency;
- no historical reference;
- no legal hold;
- approved retention expiry;
- audit.

---

# Part XIX — Security

---

## 108. Package Security Objectives

Protect:

- package confidentiality;
- package integrity;
- tenant scope;
- provider compatibility;
- export;
- package administration;
- lifecycle changes.

---

## 109. Permissions

Representative permissions:

```text
metadata.package.register
metadata.package.verify
metadata.package.read
metadata.package.download
metadata.package.promote
metadata.package.deprecate
metadata.package.suspend
metadata.package.revoke
metadata.package.archive
metadata.package.export
metadata.package.support.inspect
```

---

## 110. Secret Detection

Publication and registration shall scan for:

- passwords;
- private keys;
- access tokens;
- connection strings;
- embedded credentials;
- sensitive test data.

Secret references are allowed.

---

## 111. Package Export

Export requires:

- explicit permission;
- tenant scope;
- classification check;
- reason;
- approval where required;
- temporary access;
- audit.

---

## 112. Supply Chain

Package generation shall preserve:

- source artifact references;
- packaging-tool version;
- build provenance;
- generator identity;
- package hash;
- publication evidence.

---

# Part XX — APIs

---

## 113. API Families

REST API families include:

- package registration;
- package query;
- verification;
- promotion;
- lifecycle commands;
- package retrieval;
- integrity inspection;
- lineage;
- support inspection;
- reconciliation.

---

## 114. Representative Operations

```text
POST /api/metadata-runtime/v1/packages
GET /api/metadata-runtime/v1/packages/{packageId}
GET /api/metadata-runtime/v1/packages/{packageId}/manifest
GET /api/metadata-runtime/v1/packages/{packageId}/integrity
GET /api/metadata-runtime/v1/packages/{packageId}/lineage
POST /api/metadata-runtime/v1/packages/{packageId}/commands/verify
POST /api/metadata-runtime/v1/packages/{packageId}/promotion-requests
POST /api/metadata-runtime/v1/packages/{packageId}/commands/deprecate
POST /api/metadata-runtime/v1/packages/{packageId}/commands/suspend
POST /api/metadata-runtime/v1/packages/{packageId}/commands/revoke
POST /api/metadata-runtime/v1/packages/{packageId}/export-requests
```

---

## 115. API Concurrency

Lifecycle updates shall use:

- ETag;
- aggregate version;
- idempotency key;
- explicit command endpoints.

---

## 116. Long Operations

Verification and export may return operation resources.

---

# Part XXI — Events

---

## 117. Package Events

Representative events:

- PackageRegistered;
- PackageVerificationStarted;
- PackageVerified;
- PackageVerificationFailed;
- PackagePromoted;
- PackageAvailable;
- PackageDeprecated;
- PackageSuspended;
- PackageRevoked;
- PackageArchived;
- PackageIntegrityFailed;
- PackageExported.

---

## 118. Event Envelope

```text
eventId
eventType
eventVersion
occurredAt
tenantId
packageId
packageVersion
rootArtifactId
environment
correlationId
causationId
reasonCode
```

---

## 119. Event Consumers

Consumers include:

- Activation Registry;
- Resolution Cache;
- Runtime Providers;
- Product Studio;
- Operations;
- Audit;
- Tenant Management;
- Release Tooling;
- Package Preloader.

---

# Part XXII — Observability

---

## 120. Metrics

Monitor:

- package registration rate;
- registration failures;
- verification duration;
- verification failures;
- package size;
- package count;
- object-store latency;
- package-download latency;
- hash failures;
- promotion duration;
- revoked package count;
- archive backlog;
- export count;
- storage growth.

---

## 121. Tracing

Trace package flows across:

- Product Studio;
- Metadata Runtime API;
- database;
- object storage;
- verification providers;
- Audit Service;
- Kafka;
- activation administration.

---

## 122. Logging

Structured logs may include:

- package ID;
- root artifact ID;
- tenant;
- environment;
- lifecycle state;
- package hash;
- correlation;
- error code.

Package content shall not be logged.

---

## 123. Dashboards

Dashboards should show:

- package inventory;
- lifecycle distribution;
- environment promotion;
- integrity status;
- provider compatibility;
- storage utilization;
- active package usage;
- revoked package impact.

---

# Part XXIII — Testing

---

## 124. Test Categories

- package-builder unit tests;
- manifest schema tests;
- canonicalization tests;
- hash tests;
- dependency-lock tests;
- component-lock tests;
- provider-compatibility tests;
- tenant-scope tests;
- registration tests;
- idempotency tests;
- promotion tests;
- delivery authorization tests;
- revocation tests;
- archival tests;
- restore tests;
- performance tests;
- security tests.

---

## 125. Golden Package Set

Maintain packages for:

- minimal valid package;
- complex Product Version package;
- Form package;
- Workflow package;
- tenant package;
- overlay package;
- composed package;
- legacy manifest;
- unsupported manifest;
- corrupted package;
- revoked package;
- large package.

---

## 126. Reproducibility Tests

Given identical inputs and tooling:

- package hash shall match;
- manifest hash shall match;
- entry hashes shall match;
- dependency order shall be stable;
- package layout shall be stable.

---

## 127. Negative Tests

Tests shall attempt:

- missing manifest;
- wrong package hash;
- wrong entry hash;
- unresolved dependency;
- unknown provider;
- tenant mismatch;
- unsupported schema;
- secret value;
- duplicate package version with different content;
- activation of unpromoted package;
- delivery to unauthorized provider;
- download after revocation.

---

## 128. Restore Tests

After restore:

- package objects exist;
- registry rows match;
- hashes pass;
- promotion state is preserved;
- lifecycle state is preserved;
- historical references resolve;
- archived objects can be restored.

---

## 129. Architecture Fitness Functions

Automated controls should verify:

- every package has one root artifact;
- every included artifact has exact version and hash;
- every dependency is locked;
- every required provider is declared;
- every package has tenant scope;
- no package contains secret values;
- package bytes are immutable;
- promotion does not change package hash;
- revoked packages are not delivered;
- archived packages retain manifest and hash;
- every lifecycle mutation emits audit and event;
- every package required by active activation remains available.

---

# Part XXIV — Governance

---

## 130. Ownership

Named owners are required for:

- package model;
- manifest schema;
- package builder;
- package registry;
- verification policy;
- promotion policy;
- retention;
- signing;
- runtime-provider requirements;
- incident response.

---

## 131. Manifest Governance

A manifest breaking change requires:

- new manifest version;
- migration plan;
- compatibility policy;
- reader support;
- provider impact analysis;
- package-builder update;
- test fixtures;
- approval.

---

## 132. New Package Type

A new package type requires:

- business purpose;
- root artifact definition;
- dependency rules;
- provider contract;
- activation model;
- security policy;
- retention policy;
- test pack;
- owner.

---

## 133. Exception Governance

Exceptions require:

- reason;
- risk assessment;
- compensating control;
- owner;
- expiry;
- approval;
- audit.

---

# Part XXV — Risks and Trade-Offs

---

## 134. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| PKG-001 | Package excludes hidden dependency | Runtime failure | Complete dependency closure |
| PKG-002 | Manifest is too flexible | Inconsistent interpretation | Versioned schema and validation |
| PKG-003 | Promotion rebuilds package | Environment drift | Promote immutable bytes |
| PKG-004 | Package contains secret values | Security breach | Secret scanning and references |
| PKG-005 | Provider binding is vague | Runtime incompatibility | Explicit provider requirements |
| PKG-006 | Tenant scope is missing | Cross-tenant exposure | Mandatory scope |
| PKG-007 | Package hash does not cover all content | Tampering risk | Defined hash boundary |
| PKG-008 | Old packages are deleted early | Historical audit failure | Retention policy |
| PKG-009 | Revoked package remains in provider cache | Continued unsafe execution | Revocation events and generation invalidation |
| PKG-010 | Package granularity is too coarse | Large rollback blast radius | Activation-boundary design |
| PKG-011 | Package granularity is too fine | Resolution complexity | Governed package boundaries |
| PKG-012 | Manifest version evolves without reader compatibility | Runtime outage | Compatibility matrix |

---

## 135. Trade-Offs

### 135.1 Embedded Dependencies versus Referenced Packages

Embedding improves self-containment.

Referencing immutable packages improves reuse.

Both are valid if exact IDs and hashes are preserved.

### 135.2 Archive Simplicity versus Random Access

A single archive simplifies transfer.

Individual object storage improves partial retrieval.

The physical format shall be selected based on measured needs.

### 135.3 Exact Provider Version versus Compatible Range

Exact versions improve predictability.

Compatible ranges improve operational flexibility.

High-risk providers should prefer exact binding.

### 135.4 Runtime Composition versus Composed Package

Runtime composition reduces package duplication.

Composed packages improve performance and reproducibility.

### 135.5 Signing versus Hashing Only

Hashing proves integrity against known values.

Signing additionally proves publisher authenticity.

Signing may be introduced as governance maturity increases.

---

# Part XXVI — Decisions Confirmed

---

## 136. Package Model Decisions

This document confirms:

1. A package is an immutable production release unit.
2. Every package has one explicit root artifact.
3. Every runtime dependency is exact and hash-bound.
4. The manifest is authoritative.
5. Package promotion does not rebuild content.
6. Package identity is separate from root artifact identity.
7. Runtime-provider requirements are explicit.
8. Tenant scope is mandatory.
9. Packages contain secret references, not secret values.
10. Package lifecycle includes verification, promotion, suspension, revocation, and archival.
11. Object storage holds package bytes.
12. PostgreSQL holds authoritative package metadata.
13. Redis may cache derived package metadata.
14. Historical and rollback packages are retained.
15. New package types require governed admission.

---

# Part XXVII — Follow-On Documents

---

## 137. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/04-activation-model.md`
2. `metadata-runtime/05-resolution-engine.md`
3. `metadata-runtime/06-runtime-provider-contract.md`
4. `metadata-runtime/07-cache-architecture.md`
5. `metadata-runtime/08-security-model.md`
6. `metadata-runtime/09-data-model.md`
7. `metadata-runtime/10-api-contracts.md`
8. `metadata-runtime/11-observability-and-operations.md`
9. `metadata-runtime/12-test-strategy.md`
10. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXVIII — Review and Approval

---

## 138. Review Questions

1. Is the package boundary clear?
2. Is the root artifact model sufficient?
3. Are package identity and version dimensions distinct?
4. Is the manifest complete?
5. Is package layout practical?
6. Is dependency closure exact?
7. Are component locks sufficient?
8. Are integrity controls complete?
9. Is tenant scope mandatory?
10. Are overlay and composed package models safe?
11. Are provider requirements explicit?
12. Is lifecycle complete?
13. Are registration and verification reliable?
14. Is promotion immutable?
15. Are storage and delivery secure?
16. Are revocation and retention sufficient?
17. Are APIs and events complete?
18. Are observability and tests enforceable?
19. Are governance controls sufficient?
20. Is the next document sequence correct?

---

## 139. Approval Criteria

This document may move from `Draft` to `Review` when:

- package definition;
- identity;
- manifest;
- layout;
- dependency closure;
- versioning;
- integrity;
- tenancy;
- overlays;
- provider requirements;
- lifecycle;
- registration;
- verification;
- promotion;
- storage;
- delivery;
- revocation;
- retention;
- APIs;
- events;
- observability;
- testing;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Package Architect approves;
- Metadata Runtime Platform Architect approves;
- Product Studio Architect approves;
- Security Architect approves;
- Data Architect approves;
- Runtime Provider Owners approve;
- Operations Architect approves;
- Quality Architect approves;
- manifest schema ownership is assigned;
- package-builder ownership is assigned;
- retention policy is approved;
- required package-model ADRs are accepted.

---

## 140. References

### 140.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- Product Studio documents listed in Section 2;
- platform foundation and architecture documents;
- future Metadata Runtime documents listed in Section 137.

### 140.2 External References

- OpenAPI Specification
- JSON Schema
- PostgreSQL
- Object storage patterns
- Apache Kafka
- OpenTelemetry
- Docker
- Testcontainers
- Semantic Versioning
- Content-addressed storage patterns
