# Product Studio Artifact Model
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: PST-MDL-003  
Owner: Metadata and Product Studio Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the canonical artifact model used by Product Studio within the Metadata-Driven Enterprise Digital Platform.

It establishes how design-time artifacts are identified, typed, structured, versioned, validated, related, reviewed, published, packaged, activated, migrated, superseded, deprecated, retired, and resolved at runtime.

The artifact model is the central contract between:

- Product Studio;
- Metadata Service;
- runtime platform engines;
- domain services;
- Integration Hub;
- AI Gateway;
- tenant overlays;
- documentation generation;
- validation providers;
- migration providers;
- audit and observability.

The model must support both current insurance-first requirements and future domains without changing the platform kernel.

This document defines:

- artifact identity;
- artifact type;
- draft and revision models;
- published version;
- package model;
- dependency model;
- overlay model;
- schema model;
- lifecycle;
- compatibility;
- lineage;
- validation evidence;
- approval evidence;
- runtime-provider binding;
- migration;
- deprecation;
- retirement;
- tenant behavior;
- security classification;
- persistence boundaries;
- REST and event contracts;
- implementation guidance;
- review and approval criteria.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)

It is governed by:

- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/16-low-code-principles.md`](../foundation/16-low-code-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

It aligns with:

- [`../architecture/03-runtime-architecture.md`](../architecture/03-runtime-architecture.md)
- [`../architecture/05-security-architecture.md`](../architecture/05-security-architecture.md)
- [`../architecture/06-data-architecture.md`](../architecture/06-data-architecture.md)
- [`../architecture/09-tenancy-architecture.md`](../architecture/09-tenancy-architecture.md)

---

## 3. Audience

Primary readers include:

- metadata architects;
- Product Studio architects;
- domain architects;
- backend engineers;
- frontend engineers;
- runtime-engine engineers;
- Integration Hub engineers;
- security architects;
- data architects;
- QA engineers;
- migration engineers;
- governance reviewers.

---

## 4. Scope

### 4.1 In Scope

- canonical artifact concepts;
- artifact identity and type;
- artifact schema;
- draft revision;
- review snapshot;
- approval snapshot;
- published artifact version;
- package;
- dependency lock;
- tenant overlay;
- activation reference;
- compatibility;
- lineage;
- migration;
- deprecation;
- retirement;
- validation evidence;
- runtime-provider binding;
- security classification;
- tenant scope;
- logical persistence;
- REST contracts;
- event contracts;
- quality controls.

### 4.2 Out of Scope

- complete JSON schemas for every artifact type;
- detailed database DDL;
- exact frontend editor implementation;
- exact package binary format;
- detailed runtime-engine implementation;
- final event payload files;
- detailed migration algorithms for every artifact type;
- exact API endpoint paths.

---

## 5. Artifact Model Objectives

The artifact model shall:

1. Provide stable identity across versions.
2. Separate mutable drafts from immutable publications.
3. Preserve exact dependency versions.
4. Support tenant overlays without copying full artifacts.
5. Support design-time evolution and runtime determinism.
6. Bind executable artifacts to approved runtime providers.
7. Preserve complete lineage.
8. Support layered validation.
9. Support review and approval evidence.
10. Support promotion without content mutation.
11. Support effective-dated activation.
12. Support migration across schema and provider versions.
13. Support deprecation and retirement.
14. prevent secret values from being embedded.
15. support future artifact types.
16. remain understandable to business and technical users.
17. support reproducible runtime behavior.

---

# Part I — Core Concepts

---

## 6. Artifact

An Artifact is a governed metadata definition with a stable identity and a lifecycle.

An artifact may describe:

- a product;
- a form;
- a field;
- a rule;
- a decision;
- a workflow;
- a document template;
- a notification template;
- a mapping;
- a report;
- a reference-data set;
- an AI prompt;
- an AI policy;
- a tenant overlay.

An Artifact is not the same as a published version.

The Artifact represents the long-lived identity.

---

## 7. Artifact Version

An Artifact Version is an immutable published representation of an artifact.

It includes:

- content;
- exact schema version;
- exact dependencies;
- runtime-provider binding;
- content hash;
- publication evidence;
- compatibility information;
- provenance.

A published version shall never be edited.

Any change creates a new version.

---

## 8. Draft Revision

A Draft Revision is an immutable snapshot of mutable design work.

The current working draft evolves by creating new revisions.

A Draft Revision supports:

- autosave;
- undo and restore;
- comparison;
- branch;
- review;
- approval binding;
- recovery.

---

## 9. Artifact Package

An Artifact Package is a deployable immutable unit containing one or more published artifact versions and an exact dependency closure.

A package supports:

- promotion;
- activation;
- runtime resolution;
- checksum verification;
- rollback;
- documentation;
- recovery.

---

## 10. Artifact Type

An Artifact Type defines the structural and behavioral contract of an artifact family.

An Artifact Type declares:

- schema;
- lifecycle policy;
- designer plugin;
- validators;
- runtime provider;
- compatibility;
- documentation provider;
- migration provider;
- security policy;
- tenant policy.

---

## 11. Artifact Dependency

An Artifact Dependency is an explicit typed relationship from one artifact to another artifact, component, provider, schema, or shared resource.

Examples:

- Product Version depends on Form.
- Workflow depends on Decision Table.
- Form depends on Field Definition.
- Mapping depends on Canonical Schema.
- AI Prompt depends on AI Policy.
- Document Template depends on Fragment Library.

---

## 12. Tenant Overlay

A Tenant Overlay is a constrained artifact that references a baseline artifact and contains only approved variations.

An overlay is not a full fork.

It shall preserve:

- baseline reference;
- baseline version range;
- permitted changes;
- compatibility;
- tenant identity;
- lineage;
- rollback.

---

# Part II — Artifact Identity

---

## 13. Stable Artifact Identifier

Every Artifact shall have a stable opaque identifier.

Recommended properties:

- globally unique within the platform;
- immutable;
- not derived from display name;
- not tenant-secret;
- safe for references;
- independent of version.

Example:

```text
artifactId: art_01J8F6M2N4S7Y9K3P5Q8R1T6V0
```

---

## 14. Human-Readable Key

An artifact may also have a human-readable key.

Example:

```text
motor-private-passenger-product
```

The key shall be:

- unique within its declared namespace;
- version-independent;
- tenant-aware where required;
- change-controlled.

The stable ID remains authoritative.

---

## 15. Namespace

A namespace organizes artifact identity.

Possible namespace dimensions include:

- platform;
- domain;
- tenant;
- product family;
- artifact type;
- shared catalogue.

Example:

```text
insurance.motor.product.motor-private-passenger
```

Namespaces support discovery and governance.

They shall not replace tenant authorization.

---

## 16. Display Name

Display name is mutable and localized.

It is not used as the authoritative reference.

---

## 17. External Reference

An artifact may retain external references such as:

- business requirement ID;
- regulatory reference;
- legacy product code;
- integration identifier;
- ticket ID.

External references shall be typed and governed.

---

# Part III — Canonical Artifact Record

---

## 18. Logical Artifact Structure

A canonical Artifact record should include:

```text
artifactId
artifactKey
artifactTypeId
namespace
tenantScope
owner
lifecycleStatus
currentDraftRevisionId
latestPublishedVersion
classification
tags
createdAt
createdBy
updatedAt
updatedBy
version
```

---

## 19. Tenant Scope

Tenant scope may be:

- `PLATFORM`;
- `DOMAIN`;
- `SHARED_CATALOGUE`;
- `TENANT`;
- `DEDICATED_DEPLOYMENT`.

Tenant-scoped artifacts shall include `tenantId`.

---

## 20. Ownership

Artifact ownership shall include:

- Business Owner;
- Technical Owner;
- Domain Owner;
- Steward;
- Support Owner.

Ownership may vary by artifact type.

---

## 21. Classification

Artifacts may be classified as:

- Public;
- Internal;
- Confidential;
- Restricted.

A rule or mapping may expose business-sensitive logic even when it contains no personal data.

---

## 22. Tags

Tags support:

- discovery;
- grouping;
- documentation;
- migration;
- reporting.

Tags shall not be used as authorization rules.

---

# Part IV — Artifact Type Model

---

## 23. Artifact Type Definition

A logical Artifact Type Definition should include:

```text
artifactTypeId
name
description
owner
schemaRef
schemaVersion
designerPluginRef
validatorRefs
runtimeProviderRef
migrationProviderRef
documentationProviderRef
lifecyclePolicyRef
securityPolicyRef
tenantPolicyRef
compatibilityRange
status
```

---

## 24. Artifact Type Status

Artifact Type status may be:

- Proposed;
- Experimental;
- Active;
- Deprecated;
- Retired.

Experimental artifact types shall not be activated in production unless explicitly allowed.

---

## 25. Artifact Type Admission

A new artifact type requires:

1. business need;
2. owner;
3. schema;
4. designer;
5. validators;
6. runtime provider or non-executable declaration;
7. lifecycle policy;
8. tenant policy;
9. security review;
10. migration plan;
11. test strategy;
12. documentation;
13. operational support.

---

## 26. Executable and Non-Executable Types

Artifact types shall declare whether they are executable.

### 26.1 Executable

Examples:

- Rule;
- Decision Table;
- Workflow;
- Expression;
- Mapping;
- AI Prompt.

Executable types require a runtime provider.

### 26.2 Non-Executable

Examples:

- Reference Data Documentation;
- Business Glossary;
- Design Note.

Non-executable artifacts may still be dependencies.

---

## 27. Composite Artifact Types

A composite artifact may contain child artifacts or references.

Examples:

- Product Version;
- Journey;
- Document Package.

Composite ownership shall remain explicit.

The model shall avoid embedding every child inline if independent lifecycle or reuse is required.

---

# Part V — Schema Model

---

## 28. Schema Role

The schema defines structural validity.

JSON Schema is the primary representation for metadata structure unless an ADR approves another format.

The schema shall define:

- required properties;
- data types;
- enumerations;
- formats;
- nested structures;
- extension points;
- validation constraints;
- schema version.

---

## 29. Schema Identity

A schema shall have:

```text
schemaId
schemaVersion
artifactTypeId
status
compatibility
publishedAt
owner
contentHash
```

---

## 30. Schema Versioning

Schema versions shall follow a governed versioning model.

Changes may be:

- backward-compatible;
- conditionally compatible;
- breaking.

A breaking change requires:

- migration provider;
- compatibility policy;
- affected artifact inventory;
- migration evidence;
- rollout plan.

---

## 31. Schema Extension

Extensions may be allowed through declared extension points.

An extension point shall define:

- allowed owner;
- allowed structure;
- validation;
- namespace;
- runtime behavior;
- tenant behavior.

Arbitrary additional properties shall be disabled by default for governed artifacts.

---

## 32. Schema Defaults

Schema defaults are design-time assistance.

Runtime shall not rely on implicit defaults unless package materialization explicitly resolves them.

Published content should contain effective values where deterministic behavior requires them.

---

# Part VI — Draft and Revision Model

---

## 33. Draft Record

A Draft record should include:

```text
draftId
artifactId
workspaceId
tenantId
status
currentRevisionId
createdBy
createdAt
updatedBy
updatedAt
lockVersion
```

---

## 34. Draft Revision Record

A Draft Revision should include:

```text
revisionId
draftId
artifactId
parentRevisionId
content
contentHash
changeSummary
author
createdAt
schemaVersion
designerVersion
dependencySnapshot
validationSummary
```

---

## 35. Revision Immutability

A saved revision is immutable.

Editing creates a new revision.

This protects:

- audit;
- review;
- approval;
- comparison;
- merge;
- recovery.

---

## 36. Current Draft

The current draft is a pointer to the most recent accepted revision.

It is not a mutable row containing untracked content.

---

## 37. Autosave

Autosave may create temporary or full revisions.

The policy shall define:

- frequency;
- retention;
- visibility;
- promotion to named revision;
- conflict handling.

---

## 38. Concurrency

Draft updates shall use optimistic concurrency.

A save request shall include:

- expected current revision;
- new content;
- change summary;
- client session.

A conflicting save shall not silently overwrite another author.

---

## 39. Branching

Branching may be supported when:

- parallel design is required;
- long-running product evolution is common;
- merge semantics are defined for the artifact type.

Branching shall not be enabled universally without merge support.

---

## 40. Merge

Merge may be:

- structural;
- field-aware;
- graph-aware;
- manual.

Text-only merge is insufficient for many structured artifact types.

---

# Part VII — Validation Evidence Model

---

## 41. Validation Run

A Validation Run should include:

```text
validationRunId
artifactId
revisionId
tenantId
requestedBy
requestedAt
completedAt
status
policyVersion
dependencySnapshot
validatorExecutions
summary
```

---

## 42. Validator Execution

A Validator Execution should include:

```text
validatorId
validatorVersion
startedAt
completedAt
status
resultCount
blockingCount
error
```

---

## 43. Validation Result

A Validation Result should include:

```text
resultId
validationRunId
validatorId
severity
code
message
location
suggestion
blocking
evidenceRef
```

---

## 44. Validation Binding

Validation evidence is bound to:

- exact revision;
- exact content hash;
- exact dependency snapshot;
- exact validator versions;
- exact policy version.

Any material change invalidates prior validation for publication purposes.

---

# Part VIII — Review and Approval Evidence

---

## 45. Review Request

A Review Request should include:

```text
reviewRequestId
artifactId
revisionId
requestedBy
requestedAt
reviewPolicyId
reviewers
status
dueAt
```

---

## 46. Review Comment

A Review Comment should include:

```text
commentId
reviewRequestId
author
location
message
status
createdAt
resolvedAt
```

---

## 47. Approval Record

An Approval Record should include:

```text
approvalId
artifactId
revisionId
contentHash
dependencySnapshot
validationRunId
approver
approverRole
decision
comment
approvedAt
policyVersion
```

---

## 48. Approval Invalidation

Approval becomes invalid when:

- content changes;
- dependency snapshot changes;
- required validation expires;
- policy changes materially;
- tenant scope changes;
- runtime provider compatibility changes.

---

# Part IX — Dependency Model

---

## 49. Dependency Types

Dependency types may include:

- `USES`;
- `INCLUDES`;
- `EXTENDS`;
- `REFERENCES`;
- `VALIDATED_BY`;
- `EXECUTED_BY`;
- `MAPPED_TO`;
- `OVERLAYS`;
- `REQUIRES_COMPONENT`;
- `REQUIRES_SCHEMA`.

---

## 50. Dependency Record

A dependency record should include:

```text
dependencyId
sourceArtifactId
sourceRevisionOrVersion
dependencyType
targetType
targetId
targetVersionConstraint
required
tenantRule
compatibilityRule
declaredBy
```

---

## 51. Version Constraint

A dependency may specify:

- exact version;
- compatible range;
- minimum version;
- baseline version;
- latest approved within a bounded release line.

Publication shall resolve all non-exact constraints to exact versions.

Runtime shall use only the resolved lock.

---

## 52. Dependency Lock

A Dependency Lock is an immutable list of exact references.

Example:

```text
artifactId: product-motor-v1
dependencies:
  - artifactId: proposal-form
    version: 3.2.0
    contentHash: ...
  - artifactId: underwriting-decision
    version: 1.4.1
    contentHash: ...
```

---

## 53. Dependency Closure

Publication computes transitive dependency closure.

The closure shall detect:

- missing dependency;
- incompatible version;
- retired dependency;
- tenant mismatch;
- forbidden cycle;
- runtime-provider conflict;
- schema conflict.

---

## 54. Circular Dependencies

Circular dependencies are prohibited by default.

A specialized artifact type may permit recursion only when:

- runtime semantics are deterministic;
- depth is bounded;
- validator supports it;
- migration supports it;
- performance is acceptable.

---

# Part X — Published Artifact Version

---

## 55. Published Version Record

A Published Artifact Version should include:

```text
artifactId
version
artifactTypeId
tenantScope
contentRef
contentHash
schemaId
schemaVersion
runtimeProviderRef
dependencyLockRef
validationEvidenceRef
approvalEvidenceRef
publishedBy
publishedAt
status
```

---

## 56. Version Number

Version numbering should communicate compatibility and evolution.

A semantic model is recommended:

```text
major.minor.patch
```

- Major: breaking behavior or contract.
- Minor: backward-compatible capability.
- Patch: compatible correction.

Domain governance may add effective-date or release-train references.

---

## 57. Immutability

After publication, the following shall not change:

- content;
- content hash;
- dependency lock;
- schema version;
- runtime-provider binding;
- validation evidence;
- approval evidence;
- publication time.

Administrative annotations may be stored separately.

---

## 58. Publication Status

A published version may be:

- Published;
- Promoted;
- Active;
- Superseded;
- Deprecated;
- Retired;
- Revoked.

Revocation is exceptional and indicates that use is prohibited due to severe defect or security risk.

---

# Part XI — Package Model

---

## 59. Package Purpose

A package groups a root artifact and exact dependencies into a portable runtime unit.

It supports:

- environment promotion;
- runtime retrieval;
- rollback;
- checksum verification;
- disaster recovery;
- export;
- documentation.

---

## 60. Package Manifest

A Package Manifest should include:

```text
packageId
packageVersion
rootArtifacts
includedArtifacts
dependencyLock
schemaVersions
runtimeProviders
tenantScope
classification
contentHashes
createdBy
createdAt
publicationEvidence
compatibility
```

---

## 61. Package Content

A package may contain:

- artifact content;
- schemas;
- dependency lock;
- generated documentation;
- optional preview assets;
- compatibility metadata;
- migration hints;
- signature or integrity metadata.

It shall not contain:

- secret values;
- access tokens;
- environment-specific credentials;
- mutable draft data.

---

## 62. Package Identity

Package identity shall be immutable.

A package may use:

- opaque ID;
- semantic version;
- content digest.

Content digest provides integrity, not business readability.

---

## 63. Package Storage

Package binary or structured content should be stored in object storage.

Registry metadata should be stored in an authoritative relational store.

---

## 64. Package Verification

Before registration or activation, verify:

- manifest;
- content hashes;
- schema support;
- runtime-provider support;
- tenant scope;
- signature where used;
- revocation status.

---

# Part XII — Overlay Model

---

## 65. Overlay Purpose

An overlay permits controlled variation without duplicating the entire baseline artifact.

Examples:

- tenant branding;
- labels;
- form ordering;
- approved threshold;
- notification wording;
- document footer;
- integration mapping selection.

---

## 66. Overlay Record

An overlay should include:

```text
overlayId
tenantId
baselineArtifactId
baselineVersionConstraint
overlayType
patchContent
allowedPaths
schemaVersion
validationEvidence
publishedVersion
status
```

---

## 67. Overlay Patch Model

The patch model shall be deterministic.

It may use:

- structured path replacement;
- keyed-list merge;
- add;
- remove where permitted;
- value override;
- extension-block injection.

Unrestricted merge semantics are prohibited.

---

## 68. Allowed Paths

Every baseline artifact type shall define which paths may be overlaid.

Protected paths may include:

- security policy;
- tenant identity;
- domain invariants;
- runtime-provider binding;
- mandatory audit;
- mandatory data classification.

---

## 69. Overlay Composition

Composition order shall be explicit.

Example:

1. platform baseline;
2. domain baseline;
3. product version;
4. tenant overlay;
5. locale overlay;
6. channel overlay.

Later layers may override only approved paths.

---

## 70. Overlay Compatibility

An overlay shall declare compatibility with the baseline version.

When a baseline changes, the platform shall determine whether the overlay:

- remains compatible;
- requires migration;
- requires review;
- is invalid.

---

# Part XIII — Runtime Provider Binding

---

## 71. Runtime Provider Reference

Executable artifact versions shall reference an approved runtime provider.

A provider reference should include:

```text
providerId
providerVersionRange
executionContractVersion
capabilities
resourceProfile
securityProfile
```

---

## 72. Provider Compatibility

Compatibility checks shall ensure:

- provider supports artifact schema;
- provider supports required features;
- provider supports tenant model;
- provider supports execution contract;
- environment has provider available;
- no revoked provider version is used.

---

## 73. Non-Executable Artifact Declaration

Non-executable artifact types shall explicitly declare:

```text
executionMode: NONE
```

This avoids ambiguous runtime expectations.

---

## 74. Execution Contract

The execution contract defines:

- input schema;
- output schema;
- context;
- error model;
- reason codes;
- trace model;
- resource limits;
- timeout;
- determinism expectations.

---

# Part XIV — Activation Model

---

## 75. Activation Reference

An Activation Record should include:

```text
activationId
packageId
artifactId
artifactVersion
environment
tenantId
effectiveFrom
effectiveTo
channel
locale
rolloutGroup
overlayRefs
status
activatedBy
activatedAt
rollbackPackageId
```

---

## 76. Activation Scope

An activation may apply to:

- all tenants;
- one tenant;
- tenant group;
- one channel;
- one locale;
- one rollout group;
- one product family;
- one environment.

---

## 77. Effective Dating

Activation may be effective-dated.

Runtime resolution shall use:

- request date;
- business effective date;
- environment;
- tenant;
- channel;
- locale;
- rollout group.

---

## 78. Overlap Rules

Overlapping activations shall be rejected unless the artifact type defines deterministic precedence.

Ambiguous resolution is prohibited.

---

## 79. Rollback Reference

Every high-risk activation should identify a rollback package.

Rollback does not mutate the failed package.

It creates a new activation record.

---

# Part XV — Compatibility Model

---

## 80. Compatibility Dimensions

Compatibility shall be evaluated across:

- artifact schema;
- dependency versions;
- designer plugin;
- runtime provider;
- platform release;
- domain extension;
- tenant overlay;
- activation environment;
- data migration.

---

## 81. Compatibility Result

A compatibility result may be:

- Compatible;
- Compatible with Warning;
- Migration Required;
- Incompatible;
- Unknown.

Unknown shall block production activation unless explicitly approved under exceptional policy.

---

## 82. Compatibility Matrix

A registry should maintain compatibility such as:

| Artifact Schema | Runtime Provider | Designer Plugin | Status |
|---|---|---|---|
| 1.x | 1.x–2.x | 1.x | Supported |
| 2.x | 2.x | 2.x | Supported |
| 1.x | 3.x | Any | Migration Required |

---

## 83. Compatibility Evidence

Compatibility evidence should record:

- artifact version;
- provider version;
- platform version;
- validator version;
- result;
- date;
- environment;
- test references.

---

# Part XVI — Migration Model

---

## 84. Migration Types

Migration may be required for:

- schema change;
- runtime-provider change;
- component change;
- dependency change;
- overlay compatibility;
- domain-model evolution;
- platform release.

---

## 85. Migration Plan

A Migration Plan should include:

```text
migrationPlanId
artifactTypeId
sourceVersionRange
targetVersion
migrationProvider
steps
manualReviewRequired
validationPolicy
rollbackPolicy
status
```

---

## 86. Migration Execution

Migration creates a new draft revision.

It shall not modify a published version.

---

## 87. Migration Report

A report should include:

- source artifact;
- source version;
- target schema;
- transformations;
- warnings;
- unsupported fields;
- manual actions;
- validation results;
- generated revision.

---

## 88. Bulk Migration

Bulk migration requires:

- artifact inventory;
- tenant scope;
- batch strategy;
- checkpoints;
- error handling;
- review;
- progress metrics;
- rollback or correction plan.

---

# Part XVII — Lineage and Provenance

---

## 89. Lineage Chain

```mermaid
flowchart LR
    Requirement["Requirement or Change Request"]
    Draft["Draft"]
    Revision["Revision"]
    Validation["Validation"]
    Review["Review and Approval"]
    Version["Published Version"]
    Package["Package"]
    Activation["Activation"]
    Runtime["Runtime Execution"]
    Supersession["Supersession or Retirement"]

    Requirement --> Draft
    Draft --> Revision
    Revision --> Validation
    Validation --> Review
    Review --> Version
    Version --> Package
    Package --> Activation
    Activation --> Runtime
    Runtime --> Supersession
```

---

## 90. Provenance Record

Provenance should include:

- creator;
- source requirement;
- imported source;
- AI assistance;
- migration source;
- review;
- publication;
- package;
- activation;
- runtime execution references.

---

## 91. AI Provenance

When AI contributes content, record:

- AI use case;
- model;
- prompt version;
- generated suggestion;
- accepting user;
- final content;
- validation;
- approval.

AI is never the accountable owner.

---

## 92. Import Provenance

Imported artifacts shall record:

- source system;
- source version;
- importer;
- transformation;
- validation;
- import time;
- original checksum.

---

# Part XVIII — Security Model

---

## 93. Artifact Permissions

Permissions may include:

```text
artifact.read
artifact.create
artifact.edit
artifact.review
artifact.approve
artifact.publish
artifact.promote
artifact.activate
artifact.deprecate
artifact.retire
artifact.export
artifact.migrate
```

---

## 94. Secret Prohibition

Artifact content shall not include:

- passwords;
- API keys;
- private keys;
- access tokens;
- full connection strings containing credentials.

Use secret references.

---

## 95. Sensitive Logic

Some artifacts contain confidential intellectual property.

Examples:

- pricing formulas;
- fraud rules;
- underwriting decisions;
- partner mappings;
- regulatory logic.

Access shall reflect classification.

---

## 96. Artifact Export

Exports shall include:

- authorization;
- tenant scope;
- classification;
- package checksum;
- provenance;
- no secret values;
- audit.

---

# Part XIX — Tenant Model

---

## 97. Tenant Ownership

Tenant-scoped artifacts belong to one tenant.

Shared baseline artifacts belong to platform or domain ownership.

---

## 98. Cross-Tenant Reuse

Reuse occurs through:

- published baseline reference;
- shared catalogue;
- package dependency;
- overlay.

Direct draft access across tenants is prohibited.

---

## 99. Dedicated Tenant Variant

A dedicated tenant may use the same artifact model with:

- dedicated package store;
- dedicated activation registry;
- dedicated runtime provider;
- dedicated governance policy.

---

## 100. Tenant Deletion

Tenant deletion shall address:

- drafts;
- revisions;
- comments;
- validation evidence;
- approvals;
- tenant overlays;
- tenant activations;
- preview data;
- exported copies;
- derived documentation.

Platform-owned baselines remain.

---

# Part XX — Logical Persistence

---

## 101. Store Ownership

| Data | Owner |
|---|---|
| Artifact identity | Product Studio Artifact Service |
| Draft and revisions | Draft Workspace |
| Type registry | Registry Capability |
| Dependencies | Dependency Capability |
| Validation evidence | Validation Capability |
| Review and approval | Review Capability |
| Published registry | Metadata Service |
| Package object | Package Store |
| Activation record | Metadata Service |
| Audit | Audit Service |

---

## 102. Relational Storage

PostgreSQL is appropriate for:

- artifact identity;
- lifecycle;
- drafts;
- revisions;
- reviews;
- approvals;
- registries;
- dependencies;
- package registry;
- activation registry.

---

## 103. Object Storage

Object storage is appropriate for:

- immutable package content;
- generated documentation;
- large preview assets;
- import and export files;
- validation attachments.

---

## 104. Search Index

A search index may support discovery.

It is derived and rebuildable.

---

## 105. Transaction Boundaries

A local transaction may update:

- draft pointer;
- revision metadata;
- lifecycle status;
- outbox event.

Publication and activation use coordinated processes across service boundaries.

---

# Part XXI — REST Contract Model

---

## 106. Artifact API Operations

Logical operations include:

- create artifact;
- get artifact;
- list artifacts;
- create revision;
- get revision;
- compare revisions;
- validate revision;
- request review;
- approve revision;
- publish revision;
- get published version;
- create package;
- promote package;
- activate package;
- deprecate version;
- retire version;
- migrate draft.

---

## 107. Request Concurrency

Update operations shall include:

- expected revision;
- expected aggregate version;
- idempotency key where appropriate.

---

## 108. Error Codes

Representative error codes include:

```text
ARTIFACT_NOT_FOUND
ARTIFACT_TYPE_UNSUPPORTED
REVISION_CONFLICT
VALIDATION_BLOCKING
APPROVAL_REQUIRED
DEPENDENCY_INCOMPATIBLE
PACKAGE_HASH_MISMATCH
ACTIVATION_CONFLICT
OVERLAY_INCOMPATIBLE
MIGRATION_REQUIRED
VERSION_RETIRED
TENANT_SCOPE_MISMATCH
```

---

# Part XXII — Event Model

---

## 109. Artifact Events

Representative events include:

- `ArtifactCreated`;
- `ArtifactRevisionCreated`;
- `ArtifactValidationCompleted`;
- `ArtifactReviewRequested`;
- `ArtifactApproved`;
- `ArtifactPublished`;
- `ArtifactPackageCreated`;
- `ArtifactPromoted`;
- `ArtifactActivated`;
- `ArtifactDeprecated`;
- `ArtifactRetired`;
- `ArtifactMigrationCompleted`.

---

## 110. Event Data

Events shall contain:

- event ID;
- artifact ID;
- version or revision;
- artifact type;
- tenant;
- correlation;
- actor or service;
- occurred time;
- status.

Artifact content should normally be referenced rather than embedded.

---

## 111. Event Ownership

The service that owns the state transition publishes the event.

Consumers shall not infer authority from unrelated events.

---

# Part XXIII — Validation and Quality Rules

---

## 112. Mandatory Quality Rules

Every published artifact shall have:

- stable identity;
- type;
- schema version;
- owner;
- tenant scope;
- classification;
- exact dependency lock;
- runtime-provider declaration;
- passing validation;
- approval evidence;
- content hash;
- publication record.

---

## 113. Package Quality Rules

Every package shall have:

- manifest;
- root artifact;
- exact included versions;
- hashes;
- compatibility;
- no secrets;
- tenant scope;
- publication evidence.

---

## 114. Overlay Quality Rules

Every overlay shall have:

- tenant;
- baseline;
- allowed paths;
- compatibility;
- validation;
- approval;
- version;
- rollback.

---

## 115. Architecture Fitness Functions

Automated controls should verify:

- no published artifact is mutable;
- every published version has a content hash;
- every executable type has a runtime provider;
- every dependency lock uses exact versions;
- every tenant artifact has tenant ID;
- every overlay path is allowed;
- every approval matches revision hash;
- every package manifest matches package content;
- no artifact contains secret patterns;
- every activation references a published package;
- no active version depends on a retired required dependency;
- every migration preserves the source version.

---

# Part XXIV — Representative Artifact Example

---

## 116. Motor Product Version Example

A Motor Product Version may reference:

- Proposal Form version 3.0.0;
- Coverage Catalogue version 2.1.0;
- Underwriting Decision version 1.4.0;
- Premium Rule Set version 2.2.1;
- Endorsement Workflow version 1.0.0;
- Policy Document Template version 4.0.0;
- Payment Connector Configuration version 1.3.0.

At publication, all references are locked.

At activation, the package is associated with:

- tenant;
- environment;
- effective date;
- channel;
- locale.

---

## 117. Example Package Manifest

```yaml
packageId: pkg_motor_v1_2026_07
packageVersion: 1.0.0
tenantScope: SHARED_CATALOGUE
rootArtifacts:
  - artifactId: motor-product-v1
    version: 1.0.0
includedArtifacts:
  - artifactId: proposal-form
    version: 3.0.0
  - artifactId: underwriting-decision
    version: 1.4.0
  - artifactId: premium-rules
    version: 2.2.1
runtimeProviders:
  - providerId: form-runtime
    contractVersion: 1
  - providerId: decision-engine
    contractVersion: 1
contentHashes:
  motor-product-v1: sha256:...
  proposal-form: sha256:...
```

---

# Part XXV — Risks and Trade-Offs

---

## 118. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| ART-001 | Artifact identity changes with display name | Broken references | Stable opaque ID |
| ART-002 | Published content remains mutable | Non-reproducible runtime | Immutable versions |
| ART-003 | Dependency ranges reach runtime unresolved | Inconsistent behavior | Publication lock |
| ART-004 | Overlay copies full baseline | Tenant fork | Patch-based overlay |
| ART-005 | Schema evolves without migration | Incompatible artifacts | Migration provider |
| ART-006 | Approval not bound to exact revision | Unauthorized content | Hash-bound approval |
| ART-007 | Package includes credentials | Security breach | Secret scanning |
| ART-008 | Runtime provider compatibility is missing | Execution failure | Compatibility registry |
| ART-009 | Circular dependencies emerge | Unbounded resolution | Cycle validation |
| ART-010 | AI-generated content lacks provenance | Accountability gap | AI lineage |
| ART-011 | Retired dependency remains active | Runtime defect | Impact analysis |
| ART-012 | Tenant scope is ambiguous | Cross-tenant exposure | Explicit tenant model |

---

## 119. Trade-Offs

### 119.1 Fine-Grained versus Composite Artifacts

Fine-grained artifacts improve reuse and independent lifecycle.

Composite artifacts simplify design.

The model should use independent artifacts where reuse, ownership, or versioning justify it.

### 119.2 Exact Versions versus Flexible Ranges

Flexible ranges improve authoring convenience.

Exact versions provide runtime determinism.

Ranges are allowed only at design time and are resolved at publication.

### 119.3 Overlay versus Copy

Overlay reduces duplication and drift.

Copy provides complete independence.

Copy should be exceptional and treated as a new artifact lineage.

### 119.4 Rich Schema versus Designer Simplicity

Rich schema improves precision.

Designers should shield business users from unnecessary technical complexity.

---

# Part XXVI — Decisions Confirmed

---

## 120. Artifact Model Decisions

This document confirms:

1. Artifact identity is stable and version-independent.
2. Draft revisions are immutable snapshots.
3. Published versions are immutable.
4. Runtime uses packages and activation records, not drafts.
5. Artifact types are registered and governed.
6. JSON Schema is the default structural schema model.
7. Design-time dependency ranges resolve to exact publication locks.
8. Packages contain immutable content and integrity metadata.
9. Overlays are constrained patches, not full forks.
10. Executable artifacts bind to runtime providers.
11. Approval binds to an exact revision and content hash.
12. Migration creates new drafts and never edits published versions.
13. Complete lineage is preserved.
14. Secret values are prohibited in artifact content.
15. Tenant scope is explicit in every relevant record.

---

# Part XXVII — Follow-On Documents

---

## 121. Planned Documents

The next Product Studio documents are:

1. `product-studio/04-designer-plugin-contract.md`
2. `product-studio/05-component-registry.md`
3. `product-studio/06-preview-and-simulation.md`
4. `product-studio/07-publication-and-promotion.md`
5. `product-studio/08-studio-security-model.md`
6. `product-studio/09-studio-data-model.md`
7. `product-studio/10-studio-api-contracts.md`
8. `product-studio/11-studio-frontend-architecture.md`
9. `product-studio/12-studio-test-strategy.md`
10. `product-studio/13-studio-delivery-roadmap.md`

---

# Part XXVIII — Review and Approval

---

## 122. Review Questions

1. Is artifact identity stable and clear?
2. Are draft and publication concepts correctly separated?
3. Is the artifact type model complete?
4. Is schema versioning sufficient?
5. Are revision and concurrency models safe?
6. Is validation evidence properly bound?
7. Is approval evidence properly bound?
8. Are dependencies explicit and locked?
9. Is the package model complete?
10. Are overlays sufficiently constrained?
11. Is runtime-provider binding clear?
12. Is activation deterministic?
13. Is compatibility measurable?
14. Is migration non-destructive?
15. Is lineage complete?
16. Are security and tenant rules sufficient?
17. Are persistence boundaries clear?
18. Are REST and event models adequate?
19. Are fitness functions enforceable?
20. Are follow-on documents correctly sequenced?

---

## 123. Approval Criteria

This document may move from `Draft` to `Review` when:

- core concepts are accepted;
- identity, type, schema, draft, revision, validation, approval, dependency, publication, package, overlay, runtime-provider, activation, compatibility, migration, lineage, security, tenancy, storage, API, and event models are accepted.

This document may move from `Review` to `Approved` when:

- Metadata and Product Studio Architect approves;
- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Domain Architects approve;
- Security Architect approves;
- Data Architect approves;
- Runtime Provider Owners approve;
- initial artifact types are registered;
- package manifest version 1 is approved;
- required artifact-model ADRs are accepted.

---

## 124. References

### 124.1 Repository References

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- foundation and architecture documents listed in Section 2;
- `04-designer-plugin-contract.md`;
- `05-component-registry.md`;
- `06-preview-and-simulation.md`;
- `07-publication-and-promotion.md`.

### 124.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- JSON Schema
- OpenAPI Specification
- Semantic Versioning concepts
- OpenTelemetry
- PostgreSQL
- Object storage architecture concepts
