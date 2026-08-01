# Product Studio Publication and Promotion Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: PST-PUB-007  
Owner: Product Studio Release and Governance Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the publication and promotion architecture for Product Studio within the Metadata-Driven Enterprise Digital Platform.

It establishes how approved design-time artifacts become immutable runtime packages, how those packages move across environments without mutation, how activation remains separate from publication, and how rollback, integrity, security, audit, tenant scope, compatibility, and operational evidence are preserved.

The architecture covers:

- publication eligibility;
- final validation;
- approval verification;
- dependency closure;
- immutable package creation;
- package manifests;
- content hashing;
- integrity verification;
- provenance;
- package registration;
- environment promotion;
- release channels;
- activation handoff;
- effective dating;
- tenant rollout;
- rollback;
- revocation;
- failure recovery;
- observability;
- audit;
- retention;
- disaster recovery;
- governance;
- testing.

Publication converts approved mutable design work into a stable immutable runtime unit.

Promotion moves the same immutable package through controlled environment stages.

Activation makes an exact package eligible for runtime resolution.

These three concepts are deliberately separate.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- [`03-artifact-model.md`](./03-artifact-model.md)
- [`04-designer-plugin-contract.md`](./04-designer-plugin-contract.md)
- [`05-component-registry.md`](./05-component-registry.md)
- [`06-preview-and-simulation.md`](./06-preview-and-simulation.md)

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

It aligns with:

- [`../architecture/03-runtime-architecture.md`](../architecture/03-runtime-architecture.md)
- [`../architecture/05-security-architecture.md`](../architecture/05-security-architecture.md)
- [`../architecture/06-data-architecture.md`](../architecture/06-data-architecture.md)
- [`../architecture/08-observability-architecture.md`](../architecture/08-observability-architecture.md)
- [`../architecture/09-tenancy-architecture.md`](../architecture/09-tenancy-architecture.md)
- [`../architecture/10-disaster-recovery-architecture.md`](../architecture/10-disaster-recovery-architecture.md)

---

## 3. Audience

Primary readers include:

- Product Studio architects;
- release and governance architects;
- metadata architects;
- backend engineers;
- runtime-provider owners;
- security architects;
- operations engineers;
- QA engineers;
- tenant operations teams;
- domain architects;
- audit and compliance teams;
- release managers.

---

## 4. Scope

### 4.1 In Scope

- publication request;
- publication eligibility;
- approval binding;
- final validation;
- dependency locking;
- package assembly;
- package manifest;
- integrity metadata;
- package registration;
- promotion;
- activation handoff;
- rollout scope;
- rollback;
- revocation;
- failure handling;
- tenant behavior;
- security;
- observability;
- retention;
- testing;
- governance.

### 4.2 Out of Scope

- complete artifact schemas;
- exact object-storage technology;
- detailed UI implementation;
- exact REST paths;
- exact database DDL;
- runtime engine execution details;
- final release-calendar policy;
- complete business continuity procedures.

---

## 5. Objectives

The publication and promotion architecture shall:

1. Prevent mutable drafts from reaching runtime.
2. Require exact approval and validation evidence.
3. Resolve all dependencies to exact versions.
4. Create immutable packages.
5. Preserve content integrity.
6. Support promotion without content change.
7. Keep activation separate from publication.
8. Support tenant- and environment-specific rollout.
9. Support safe rollback.
10. Support emergency revocation.
11. Preserve full lineage and audit.
12. Support reproducible recovery.
13. support independent runtime operation.
14. expose operational telemetry.
15. support multi-tenant governance.
16. remain practical for Docker Compose deployment.
17. provide clear ownership and approval boundaries.

---

# Part I — Core Principles

---

## 6. Publication Principles

| Principle | Statement |
|---|---|
| Publication Is Immutable | Published content never changes |
| Approval Is Exact | Approval binds to one revision and dependency snapshot |
| Dependencies Are Locked | Runtime never resolves open design-time ranges |
| Promotion Does Not Rebuild | The same package moves between stages |
| Activation Is Separate | Publication does not automatically make runtime use the package |
| Integrity Is Verifiable | Every package has content hashes and manifest evidence |
| Tenant Scope Is Explicit | Package and activation scope are never inferred |
| Rollback Uses Prior Packages | Rollback creates a new activation record |
| Revocation Is Exceptional | Severe defects may prohibit package use |
| Runtime Is Independent | Runtime reads immutable packages and activation records only |
| Publication Is Observable | Every gate, failure, and result is traceable |
| No Secrets in Packages | Packages contain references, not secret values |
| Recovery Is Reproducible | Package and manifest backups support deterministic restore |
| Separation of Duties Applies | High-risk publication and activation may require different actors |
| Failure Leaves No Ambiguity | Partial publication cannot appear active |

---

# Part II — Lifecycle Model

---

## 7. Publication and Promotion States

```mermaid
stateDiagram-v2
    [*] --> ApprovedRevision
    ApprovedRevision --> Publishing
    Publishing --> PublicationFailed
    Publishing --> Published
    PublicationFailed --> ApprovedRevision
    Published --> PromotedDevelopment
    PromotedDevelopment --> PromotedIntegration
    PromotedIntegration --> PromotedStaging
    PromotedStaging --> ProductionEligible
    ProductionEligible --> Active
    Active --> Superseded
    Active --> Deprecated
    Published --> Deprecated
    Deprecated --> Retired
    Published --> Revoked
    Active --> Revoked
    Superseded --> Retired
    Retired --> [*]
```

---

## 8. Approved Revision

An Approved Revision is a specific immutable draft revision with:

- passing required validation;
- approval evidence;
- exact content hash;
- exact dependency snapshot;
- valid tenant scope;
- valid runtime-provider compatibility;
- no unresolved blocking issues.

A later change creates a new revision and invalidates prior approval.

---

## 9. Published

Published means:

- package created;
- package immutable;
- manifest stored;
- content hashes verified;
- publication registry updated;
- publication event emitted;
- runtime compatibility recorded.

Published does not mean active.

---

## 10. Promoted

Promoted means the same package has passed the controls required for a target environment or release stage.

Promotion may add environment evidence, but it cannot alter package content.

---

## 11. Active

Active means Metadata Runtime has an activation record that selects the package for runtime resolution under an explicit scope.

---

## 12. Superseded

A package becomes Superseded when a newer package replaces it for the relevant scope.

It may remain valid for historical execution and rollback.

---

## 13. Deprecated

Deprecated means future use is discouraged and replacement guidance exists.

---

## 14. Revoked

Revoked means the package must not be newly activated or executed where policy enforces immediate prohibition.

Revocation may be required for:

- severe security defect;
- unsafe business behavior;
- corrupted package;
- invalid approval;
- legal prohibition.

---

# Part III — Logical Architecture

---

## 15. Publication and Promotion Components

```mermaid
flowchart TB
    User["Authorized Publisher"]
    API["Publication API"]
    Eligibility["Eligibility and Policy Service"]
    Validation["Final Validation Coordinator"]
    Dependency["Dependency Resolver"]
    Builder["Package Builder"]
    Integrity["Integrity and Signature Service"]
    PackageStore["Immutable Package Store"]
    Registry["Publication Registry"]
    Promotion["Promotion Service"]
    Metadata["Metadata Runtime"]
    Audit["Audit Service"]
    Kafka["Kafka"]
    Observe["Observability"]

    User --> API
    API --> Eligibility
    Eligibility --> Validation
    Validation --> Dependency
    Dependency --> Builder
    Builder --> Integrity
    Integrity --> PackageStore
    PackageStore --> Registry
    Registry --> Promotion
    Promotion --> Metadata
    API --> Audit
    Registry --> Kafka
    Promotion --> Kafka
    API --> Observe
    Builder --> Observe
    Promotion --> Observe
```

---

## 16. Publication API

The Publication API accepts publication requests and coordinates the publication process.

It owns no runtime execution.

Responsibilities include:

- authorization;
- idempotency;
- request validation;
- lifecycle verification;
- process initiation;
- status query;
- failure reporting.

---

## 17. Eligibility and Policy Service

This capability evaluates whether a revision is eligible for publication.

It checks:

- lifecycle state;
- approval evidence;
- separation of duties;
- tenant policy;
- artifact type policy;
- environment policy;
- required evidence;
- deprecation and revocation status;
- migration requirements.

---

## 18. Final Validation Coordinator

Final validation reruns mandatory validators against:

- exact revision;
- exact content hash;
- exact dependency snapshot;
- target publication policy;
- target tenant scope;
- registered runtime providers.

Cached validation may be reused only when policy confirms it remains valid.

---

## 19. Dependency Resolver

The Dependency Resolver computes the complete transitive closure and resolves all ranges to exact versions.

It verifies:

- dependency existence;
- compatibility;
- tenant scope;
- lifecycle status;
- runtime-provider compatibility;
- component compatibility;
- schema compatibility;
- absence of prohibited cycles.

---

## 20. Package Builder

The Package Builder assembles:

- root artifact versions;
- included artifact versions;
- exact component versions;
- schemas;
- dependency lock;
- runtime-provider references;
- compatibility metadata;
- documentation references;
- provenance;
- approval and validation references.

---

## 21. Integrity Service

The Integrity Service calculates and verifies:

- artifact content hashes;
- manifest hash;
- package hash;
- optional digital signature;
- source revision identity;
- package completeness.

---

## 22. Publication Registry

The Publication Registry is the Studio-side publication coordination catalogue / projection of published versions and packages. The authoritative Package Registry is Metadata Runtime (ADR-020).

It stores Studio-coordinated publication process views such as:

- package identity;
- artifact versions;
- manifest reference;
- content hashes;
- publication status;
- compatibility;
- tenant scope;
- provenance;
- promotion history;
- revocation state.

Authoritative package metadata, promotion eligibility, and activation remain owned by Metadata Runtime.

---

## 23. Promotion Service

Product Studio initiates and requests promotion. Metadata Runtime owns promotion eligibility as the system of record (ADR-020).

The Studio Promotion Service coordinates the request and verifies design-time and process gates such as:

- package integrity;
- environment eligibility;
- required tests;
- approvals;
- runtime-provider availability;
- target tenant policy;
- schema compatibility;
- release policy.

Promotion eligibility decisions and authoritative promotion records are owned by Metadata Runtime.

---

## 24. Metadata Runtime Boundary

Metadata Runtime owns:

- Package Registry used by runtime;
- promotion eligibility;
- activation registry;
- runtime resolution;
- environment and tenant activation state.

Product Studio owns drafts and publication requests, and may coordinate publication and promotion UX, but does not replace Metadata Runtime as package, promotion-eligibility, activation, or resolution authority (ADR-020).

---

# Part IV — Publication Eligibility

---

## 25. Eligibility Gate

A publication request shall be rejected unless all mandatory gates pass.

---

## 26. Mandatory Gates

Mandatory gates include:

1. artifact exists;
2. revision exists;
3. revision is approved;
4. approval matches revision hash;
5. required validators passed;
6. no blocking issue remains;
7. dependencies resolve;
8. dependencies are compatible;
9. runtime provider is available;
10. tenant scope is valid;
11. artifact type is active;
12. designer plugin is supported;
13. component versions are supported;
14. package contains no secrets;
15. separation of duties is satisfied;
16. publication permission exists.

---

## 27. Approval Binding

Approval shall bind to:

- artifact ID;
- revision ID;
- content hash;
- dependency snapshot;
- validation run;
- policy version;
- tenant scope;
- approver identity;
- approver role.

---

## 28. Evidence Expiry

Some evidence may expire.

Examples:

- security scan;
- compatibility test;
- regulatory approval;
- provider certification;
- external schema verification.

Expired evidence blocks publication when policy requires current evidence.

---

## 29. Emergency Publication

Emergency publication may use an exceptional policy only when:

- incident or regulatory urgency exists;
- authorized emergency approver approves;
- scope is restricted;
- risk is documented;
- rollback package exists;
- post-publication review is required;
- audit is complete.

Emergency publication shall not bypass integrity checks or tenant isolation.

---

# Part V — Final Validation

---

## 30. Validation Scope

Final validation covers:

- syntax;
- schema;
- semantics;
- dependency closure;
- component contracts;
- domain rules;
- security;
- tenant rules;
- runtime compatibility;
- migration state;
- package policy;
- scenario tests where required.

---

## 31. Validation Determinism

Validation shall use versioned validators and exact inputs.

The result shall be reproducible from:

- revision;
- dependency snapshot;
- validator versions;
- policy version;
- tenant context.

---

## 32. Validation Failure

A blocking validation failure returns the revision to correction.

It shall not create a partial package.

---

## 33. Warning Policy

Warnings may be accepted only when:

- policy allows;
- responsible approver accepts;
- justification is recorded;
- warning is included in publication evidence.

---

# Part VI — Dependency Closure

---

## 34. Design-Time Constraint versus Publication Lock

Design-time dependencies may use bounded version ranges.

Publication resolves every dependency to an exact version and hash.

Runtime never resolves an unbounded latest version.

---

## 35. Closure Contents

Dependency closure may include:

- artifacts;
- component definitions;
- schemas;
- runtime providers;
- migration providers;
- validation providers;
- reference data;
- integration mappings;
- AI policies;
- documentation fragments.

---

## 36. Closure Rules

The resolver shall reject:

- missing dependency;
- retired required dependency;
- revoked dependency;
- tenant-incompatible dependency;
- unsupported provider;
- unresolved cycle;
- conflicting schema versions;
- conflicting component versions;
- conflicting activation assumptions.

---

## 37. Dependency Lock Record

A dependency lock should include:

```text
lockId
rootArtifactId
rootArtifactVersion
resolvedDependencies
componentVersions
schemaVersions
runtimeProviders
contentHashes
createdAt
resolverVersion
```

---

# Part VII — Package Construction

---

## 38. Package Purpose

A package is the immutable unit of promotion, activation, rollback, and recovery.

---

## 39. Package Contents

A package may contain:

- root artifact content;
- dependency artifact content;
- component manifests;
- schemas;
- dependency lock;
- runtime-provider bindings;
- compatibility metadata;
- generated documentation;
- migration hints;
- provenance;
- validation and approval references;
- integrity metadata.

---

## 40. Prohibited Package Contents

A package shall not contain:

- passwords;
- API keys;
- access tokens;
- private keys;
- environment credentials;
- mutable drafts;
- unapproved binary code;
- unrestricted endpoint definitions;
- personal preview data.

---

## 41. Package Manifest

A canonical manifest should include:

```text
packageId
packageVersion
rootArtifacts
includedArtifacts
componentVersions
schemaVersions
runtimeProviders
dependencyLockRef
tenantScope
classification
contentHashes
manifestHash
createdBy
createdAt
validationEvidenceRefs
approvalEvidenceRefs
provenanceRefs
compatibility
```

---

## 42. Package Version

Package versioning should be stable and understandable.

Package version may align with the root product release while retaining an opaque package ID.

---

## 43. Content Addressing

A content hash may be used to:

- verify integrity;
- detect duplicate package content;
- support recovery;
- verify promotion;
- verify cache content.

Content address is not a replacement for business versioning.

---

## 44. Canonical Serialization

Package content shall be canonically serialized before hashing where practical.

This prevents meaningless differences caused by non-semantic ordering.

---

## 45. Package Assembly Evidence

Assembly evidence should include:

- builder version;
- source revision;
- dependency resolver version;
- package time;
- artifact count;
- component count;
- schema count;
- total size;
- hashes;
- warnings.

---

# Part VIII — Integrity and Signing

---

## 46. Integrity Objectives

Integrity controls shall detect:

- missing content;
- changed content;
- mismatched manifest;
- corrupted storage;
- unauthorized replacement;
- incomplete promotion.

---

## 47. Hash Hierarchy

A package may use:

- content hash per file;
- artifact hash;
- manifest hash;
- package root hash.

---

## 48. Digital Signature

A digital signature may be required for:

- production packages;
- regulated tenants;
- dedicated deployments;
- cross-organization transfer;
- disaster-recovery verification.

Signature policy shall define:

- signer;
- key custody;
- rotation;
- verification;
- revocation;
- audit.

---

## 49. Verification Points

Integrity verification occurs:

- after build;
- after storage;
- before promotion;
- before activation;
- during runtime load;
- during disaster recovery;
- during export or import.

---

# Part IX — Publication Workflow

---

## 50. Publication Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Publisher
    participant API as Publication API
    participant Policy
    participant Validation
    participant Dependency
    participant Builder
    participant Integrity
    participant Store as Package Store
    participant Registry
    participant Audit
    participant Kafka

    Publisher->>API: Publish approved revision
    API->>Policy: Verify eligibility and permissions
    Policy-->>API: Eligible
    API->>Validation: Run final validation
    Validation-->>API: Passing evidence
    API->>Dependency: Resolve exact dependency closure
    Dependency-->>API: Dependency lock
    API->>Builder: Build immutable package
    Builder->>Integrity: Calculate hashes and signature
    Integrity-->>Builder: Integrity metadata
    Builder->>Store: Write immutable package
    Store-->>Builder: Package reference
    Builder->>Registry: Register published package
    Registry->>Audit: Record publication
    Registry->>Kafka: Publish ArtifactPackagePublished
    Registry-->>Publisher: Publication result
```

---

## 51. Durable Coordination

Publication may use a durable Temporal workflow when:

- multiple services participate;
- large package assembly is asynchronous;
- external certification is required;
- retries must survive restart;
- manual approval is required during the process.

Temporal coordinates the process but does not own artifact or package state.

---

## 52. Idempotency

Publication requests shall use idempotency.

An idempotency scope may include:

- tenant;
- artifact;
- revision;
- requested package version;
- requester;
- key.

Repeated identical requests return the existing result.

---

## 53. Concurrent Publication

Concurrent publication of the same revision shall result in one package or a deterministic conflict.

---

# Part X — Package Storage and Registry

---

## 54. Immutable Package Store

The Package Store shall enforce immutability through:

- write-once object naming;
- versioning or retention protection;
- restricted deletion;
- content hash verification;
- separate production write permissions;
- audit.

---

## 55. Registry Record

A publication registry record should include:

```text
publicationId
packageId
packageVersion
rootArtifactId
rootArtifactVersion
tenantScope
manifestRef
packageHash
status
publishedBy
publishedAt
promotionState
revocationState
```

---

## 56. Package Discovery

Authorized users may search packages by:

- artifact;
- version;
- tenant scope;
- status;
- publication date;
- owner;
- promotion stage;
- compatibility;
- activation usage.

---

## 57. Package Deletion

Published packages shall not be routinely deleted.

Deletion requires:

- retention approval;
- no active references;
- no historical requirement;
- no legal hold;
- no rollback dependency;
- audit.

Revocation is preferred to destructive deletion when evidence must remain.

---

# Part XI — Promotion Architecture

---

## 58. Promotion Principle

Promotion moves the exact same package.

No rebuild, transformation, or content mutation is allowed.

---

## 59. Promotion Stages

Typical stages include:

- Development;
- Integration;
- Test;
- Staging;
- Production Eligible;
- Production.

Organizations may use fewer stages, but the immutable-package rule remains.

---

## 60. Promotion Record

A promotion record should include:

```text
promotionId
packageId
sourceStage
targetStage
requestedBy
approvedBy
requestedAt
completedAt
status
policyVersion
testEvidenceRefs
compatibilityEvidenceRefs
```

---

## 61. Promotion Gates

Promotion gates may include:

- package integrity;
- environment compatibility;
- runtime-provider availability;
- schema compatibility;
- test evidence;
- security scan;
- tenant policy;
- performance evidence;
- domain approval;
- operational readiness;
- rollback readiness.

---

## 62. Promotion Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Manager as Release Manager
    participant Promotion
    participant Registry
    participant Integrity
    participant Policy
    participant Target as Target Environment Registry
    participant Audit
    participant Kafka

    Manager->>Promotion: Promote package
    Promotion->>Registry: Load package and status
    Registry-->>Promotion: Package metadata
    Promotion->>Integrity: Verify package hash and signature
    Integrity-->>Promotion: Verified
    Promotion->>Policy: Evaluate target-stage gates
    Policy-->>Promotion: Approved
    Promotion->>Target: Register package as eligible
    Target-->>Promotion: Target-stage record
    Promotion->>Audit: Record promotion
    Promotion->>Kafka: Publish ArtifactPackagePromoted
    Promotion-->>Manager: Promotion result
```

---

## 63. Environment-Specific Configuration

Environment-specific credentials and endpoints shall not be embedded into the package.

Packages contain references to governed configuration contracts.

Runtime resolves environment-specific values through approved platform configuration and secret stores.

---

## 64. Promotion Failure

A failed promotion shall leave the source package unchanged.

The target stage shall not show the package as eligible unless all mandatory gates pass.

---

# Part XII — Activation Handoff

---

## 65. Activation Separation

Publication creates the package.

Promotion establishes stage eligibility.

Activation selects the package for runtime resolution.

---

## 66. Activation Request

An activation request should include:

```text
packageId
environment
tenantId
scopeType
effectiveFrom
effectiveTo
channel
locale
rolloutGroup
overlayRefs
rollbackPackageId
requestedBy
approvalRef
```

---

## 67. Activation Preconditions

Activation requires:

- package exists;
- package promoted to target stage;
- package integrity valid;
- package not revoked;
- tenant entitled;
- scope unambiguous;
- runtime providers available;
- overlays compatible;
- rollback plan defined where required;
- activation permission.

---

## 68. Activation Ownership

Metadata Runtime owns activation state and activation eligibility.

Product Studio may provide activation UI and governance coordination, and may request activation only (ADR-020).

---

## 69. Activation Event

Activation should emit:

- `ArtifactActivated`;
- exact package;
- tenant;
- environment;
- effective date;
- rollout scope;
- actor;
- rollback package.

---

# Part XIII — Effective Dating and Rollout

---

## 70. Effective-Dated Activation

Runtime may resolve a package based on business effective date rather than request time.

This is critical for insurance products, endorsements, renewals, and historical behavior.

---

## 71. Scope Dimensions

Activation scope may include:

- tenant;
- tenant group;
- product family;
- channel;
- locale;
- geography;
- rollout group;
- effective date;
- environment.

---

## 72. Overlap Detection

Overlapping activation rules shall be rejected unless deterministic precedence is defined and validated.

---

## 73. Canary Rollout

A package may be activated for:

- internal users;
- selected tenant;
- selected channel;
- selected rollout group;
- percentage-based cohort where deterministic assignment exists.

---

## 74. Rollout Observation

Rollout shall monitor:

- resolution success;
- runtime errors;
- business rejection changes;
- latency;
- tenant incidents;
- workflow failures;
- connector failures;
- AI policy failures where applicable.

---

# Part XIV — Rollback

---

## 75. Rollback Principle

Rollback activates a prior immutable package.

It does not mutate or delete the failed package.

---

## 76. Rollback Preconditions

Rollback requires:

- prior package available;
- prior package compatible with current runtime;
- tenant overlays compatible;
- domain data remains compatible;
- migration implications understood;
- authorization;
- reason;
- audit.

---

## 77. Rollback Sequence

```mermaid
flowchart LR
    Detect["Detect Defect"]
    Assess["Assess Impact and Data Compatibility"]
    Select["Select Prior Package"]
    Validate["Validate Rollback Compatibility"]
    Approve["Approve Rollback"]
    Activate["Create New Activation"]
    Observe["Observe Recovery"]
    Review["Post-Rollback Review"]

    Detect --> Assess --> Select --> Validate --> Approve --> Activate --> Observe --> Review
```

---

## 78. Rollback and Data Migration

A package rollback may not reverse domain data changes.

Where published metadata caused irreversible data evolution, rollback may require:

- compatibility adapter;
- compensating migration;
- forward fix;
- restricted mode;
- manual remediation.

---

## 79. Emergency Rollback

Emergency rollback may use pre-approved authority but shall still:

- validate package integrity;
- validate tenant scope;
- record reason;
- emit audit;
- start post-action review.

---

# Part XV — Revocation and Emergency Control

---

## 80. Revocation Triggers

Revocation may be triggered by:

- security vulnerability;
- invalid or compromised approval;
- corrupted package;
- legal prohibition;
- severe business defect;
- malicious content;
- compromised signing key.

---

## 81. Revocation Effects

Policy may require:

- block new activation;
- block package download;
- remove active activation;
- switch to rollback package;
- alert affected tenants;
- suspend related component or plugin;
- initiate incident response.

---

## 82. Revocation Evidence

A revocation record shall include:

- package;
- reason;
- severity;
- actor;
- time;
- affected activations;
- tenant impact;
- remediation;
- replacement package.

---

# Part XVI — Multi-Tenancy

---

## 83. Package Tenant Scope

A package shall declare one of:

- platform baseline;
- domain baseline;
- shared catalogue;
- tenant-specific;
- dedicated deployment.

---

## 84. Tenant-Specific Publication

Tenant-specific publication requires:

- tenant ownership;
- tenant approval policy;
- tenant-compatible dependencies;
- tenant-specific validation;
- no cross-tenant references;
- tenant-scoped package discovery.

---

## 85. Shared Package Activation

A shared package may be activated for many tenants.

Each tenant activation remains an independent record.

---

## 86. Tenant Overlay Publication

An overlay package shall include:

- tenant ID;
- baseline package reference;
- allowed patch paths;
- compatibility range;
- overlay hash;
- validation and approval evidence.

---

## 87. Cross-Tenant Protection

Publication, promotion, activation, rollback, and revocation APIs shall validate tenant scope end to end.

---

# Part XVII — Security

---

## 88. Permissions

Representative permissions include:

```text
artifact.publish
package.read
package.promote
package.activate
package.rollback
package.revoke
package.export
publication.policy.override
```

---

## 89. Separation of Duties

High-risk production changes may require distinct:

- author;
- reviewer;
- approver;
- publisher;
- activator.

---

## 90. Secret Scanning

Before publication, scan:

- artifact content;
- component defaults;
- examples;
- documentation;
- package manifest;
- imported assets.

---

## 91. Supply-Chain Security

Package creation shall use:

- approved builder image;
- versioned source;
- dependency provenance;
- controlled signing key;
- integrity checks;
- audit.

---

## 92. Export Security

Package export requires:

- authorization;
- tenant validation;
- classification;
- encryption where required;
- checksum;
- expiry;
- audit.

---

# Part XVIII — Data and Persistence

---

## 93. Data Ownership

| Data | Owner |
|---|---|
| Publication request | Product Studio Publication Capability |
| Publication process state | Product Studio Publication Capability |
| Package object | Immutable Package Store |
| Publication registry / Package Registry | Metadata Runtime Package Registry |
| Promotion record | Metadata Runtime |
| Activation record | Metadata Runtime |
| Audit evidence | Audit Service |
| Validation evidence | Validation Capability |
| Approval evidence | Review Capability |

---

## 94. PostgreSQL

PostgreSQL is appropriate for:

- publication requests;
- process status;
- registry records;
- promotion history;
- revocation records;
- idempotency records;
- outbox events.

---

## 95. Object Storage

Object storage is appropriate for:

- package content;
- manifests;
- generated documentation;
- signatures;
- integrity evidence;
- export bundles.

---

## 96. Transaction Boundaries

A local transaction may update:

- publication status;
- registry record;
- outbox event.

Cross-service publication requires coordinated reliable execution.

---

## 97. Transactional Outbox

Publication and promotion state changes that require Kafka events should use transactional outbox.

---

# Part XIX — REST API Model

---

## 98. Logical Operations

The publication and promotion APIs should support:

- request publication;
- get publication status;
- cancel publication where safe;
- get package manifest;
- verify package;
- request promotion;
- get promotion status;
- request activation;
- request rollback;
- revoke package;
- list affected activations;
- get publication evidence;
- export package.

---

## 99. Idempotency

Publication, promotion, activation, rollback, and revocation commands require idempotency where repeat submission is possible.

---

## 100. Error Codes

Representative error codes include:

```text
PUBLICATION_NOT_ELIGIBLE
APPROVAL_MISMATCH
VALIDATION_BLOCKING
DEPENDENCY_RESOLUTION_FAILED
PACKAGE_BUILD_FAILED
PACKAGE_HASH_MISMATCH
PACKAGE_ALREADY_EXISTS
PROMOTION_POLICY_FAILED
TARGET_ENVIRONMENT_INCOMPATIBLE
ACTIVATION_CONFLICT
ROLLBACK_INCOMPATIBLE
PACKAGE_REVOKED
TENANT_SCOPE_MISMATCH
SEPARATION_OF_DUTIES_VIOLATION
```

---

# Part XX — Event Model

---

## 101. Publication Events

Representative events include:

- `ArtifactPublicationRequested`;
- `ArtifactPublicationFailed`;
- `ArtifactPackagePublished`;
- `ArtifactPackagePromotionRequested`;
- `ArtifactPackagePromoted`;
- `ArtifactPackagePromotionFailed`;
- `ArtifactActivated`;
- `ArtifactRollbackActivated`;
- `ArtifactPackageRevoked`.

---

## 102. Event Envelope

Events shall include:

- event ID;
- package ID;
- artifact ID;
- tenant;
- environment;
- correlation;
- causation;
- actor or service;
- occurred time;
- status;
- reason where applicable.

---

## 103. Event Consumers

Consumers may include:

- Metadata Runtime;
- runtime cache invalidation;
- observability;
- audit correlation;
- tenant communication;
- documentation;
- deployment automation;
- disaster recovery catalogue.

---

# Part XXI — Failure Handling and Recovery

---

## 104. Failure Categories

Failures may occur during:

- eligibility;
- validation;
- dependency resolution;
- package build;
- integrity calculation;
- object storage write;
- registry write;
- event publication;
- promotion;
- activation handoff.

---

## 105. Failure State

A failure record shall include:

- publication or promotion ID;
- step;
- error code;
- retryable flag;
- sanitized error;
- attempts;
- last attempt;
- owner;
- required remediation.

---

## 106. Safe Retry

A retry is safe when:

- package identity is deterministic;
- object write is idempotent;
- registry write is idempotent;
- event publication is deduplicated;
- no mutable output is overwritten.

---

## 107. Partial Package

A partially written package shall never be registered as complete.

Temporary assembly objects shall use a separate staging namespace and expiry policy.

---

## 108. Registry-Store Inconsistency

Reconciliation shall detect:

- package exists without registry record;
- registry record exists without package;
- manifest hash mismatch;
- promotion record without verified package;
- activation referencing missing package.

---

## 109. Recovery Procedure

Recovery may:

- retry registration;
- rebuild package from exact approved revision;
- repair registry record;
- revoke corrupted package;
- restore from backup;
- recreate missing event;
- initiate rollback.

---

# Part XXII — Observability

---

## 110. Metrics

Required metrics include:

- publication requests;
- publication success;
- publication failure;
- validation duration;
- dependency-resolution duration;
- package-build duration;
- package size;
- integrity failure;
- promotion success;
- promotion failure;
- activation success;
- rollback count;
- revocation count;
- tenant impact;
- stage dwell time.

---

## 111. Traces

A trace should span:

- request;
- policy check;
- validation;
- dependency resolution;
- package build;
- storage;
- registry;
- event publication;
- promotion;
- activation handoff.

---

## 112. Dashboard

A publication dashboard should show:

- packages by stage;
- blocked publications;
- failed promotions;
- validation issues;
- incompatible runtime providers;
- packages awaiting activation;
- active packages by tenant;
- rollback readiness;
- revoked packages.

---

## 113. Alerts

Alerts should cover:

- repeated publication failure;
- package hash mismatch;
- missing package object;
- failed production promotion;
- activation referencing revoked package;
- excessive stage dwell time;
- failed rollback;
- signing-key expiry.

---

# Part XXIII — Retention and Disaster Recovery

---

## 114. Retention

Retention shall cover:

- package objects;
- manifests;
- publication records;
- promotion records;
- activation history;
- approval evidence;
- validation evidence;
- revocation evidence;
- export evidence.

---

## 115. Backup

Published packages and registries are critical recovery assets.

Backups shall preserve:

- object content;
- hashes;
- manifests;
- signatures;
- registry metadata;
- promotion state;
- activation references.

---

## 116. Restore Validation

Restore shall verify:

- package hash;
- manifest hash;
- registry consistency;
- signature validity;
- tenant scope;
- activation references;
- runtime compatibility.

---

## 117. Recovery Priority

Published runtime packages are higher recovery priority than mutable Studio drafts.

---

# Part XXIV — Testing

---

## 118. Required Test Categories

- eligibility tests;
- approval-binding tests;
- validation tests;
- dependency-resolution tests;
- package-build tests;
- canonicalization tests;
- hash-verification tests;
- secret-scanning tests;
- promotion-gate tests;
- activation-handoff tests;
- rollback tests;
- revocation tests;
- tenant-isolation tests;
- failure-recovery tests;
- outbox tests;
- disaster-recovery tests;
- observability tests.

---

## 119. Publication Contract Test

A publication contract test shall verify that:

- only approved revisions publish;
- approval hash matches;
- dependencies lock exactly;
- package is immutable;
- package hash is stable;
- registry record is complete;
- event is emitted once;
- runtime package can be resolved.

---

## 120. Promotion Contract Test

A promotion contract test shall verify:

- package content does not change;
- target gates execute;
- incompatible target is rejected;
- integrity is verified;
- promotion evidence is stored;
- promotion event is emitted.

---

## 121. Rollback Test

Rollback tests shall verify:

- prior package exists;
- compatibility is checked;
- new activation is created;
- history is preserved;
- tenant scope is correct;
- runtime resolves prior package.

---

## 122. Negative Tests

Negative tests should attempt:

- publish unapproved revision;
- publish changed content after approval;
- publish with unresolved dependency;
- promote corrupted package;
- activate revoked package;
- cross-tenant activation;
- bypass separation of duties;
- repeat command with conflicting payload;
- delete active package;
- rollback to incompatible package.

---

## 123. Fitness Functions

Automated controls should verify:

- every published package has a manifest;
- every package has a content hash;
- every package contains exact dependencies;
- every publication has approval and validation evidence;
- every production promotion verifies integrity;
- no package contains secret patterns;
- no activation references a draft;
- no activation references a revoked package;
- every rollback creates a new activation record;
- every tenant-scoped package has tenant ID;
- every package-store object is immutable;
- every registry record references an existing package;
- every production package has restore evidence according to policy.

---

# Part XXV — Governance

---

## 124. Governance Roles

Required roles include:

- Artifact Owner;
- Reviewer;
- Approver;
- Publisher;
- Release Manager;
- Activator;
- Runtime Provider Owner;
- Security Owner;
- Tenant Owner;
- Operations Owner.

---

## 125. Policy Catalogue

Publication policies may vary by:

- artifact type;
- tenant;
- environment;
- risk;
- side-effect class;
- regulatory domain;
- AI involvement;
- integration impact.

---

## 126. Review Triggers

Architecture or governance review is required for:

- new package format;
- new signing model;
- new promotion stage;
- new emergency override;
- new tenant rollout mechanism;
- new activation precedence rule;
- new revocation behavior;
- cross-organization package transfer.

---

## 127. Publication Catalogue

The publication catalogue should expose:

- package;
- root artifact;
- owners;
- status;
- promotion stages;
- active tenants;
- rollback package;
- validation evidence;
- approval evidence;
- revocation state;
- support runbook.

---

# Part XXVI — Risks and Trade-Offs

---

## 128. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| PUB-001 | Publication and activation are combined | Uncontrolled runtime change | Separate lifecycle and permissions |
| PUB-002 | Package rebuilt per environment | Content drift | Immutable promotion |
| PUB-003 | Approval not bound to hash | Unauthorized content | Exact approval binding |
| PUB-004 | Dependency range reaches runtime | Non-deterministic behavior | Exact lock |
| PUB-005 | Package contains credentials | Security breach | Secret scanning and references |
| PUB-006 | Partial package registered | Runtime failure | Staging namespace and atomic registration |
| PUB-007 | Rollback ignores data compatibility | Data inconsistency | Rollback compatibility review |
| PUB-008 | Revoked package remains active | Security or business harm | Activation enforcement and alerting |
| PUB-009 | Tenant scope lost during promotion | Cross-tenant exposure | End-to-end tenant validation |
| PUB-010 | Signing key unavailable | Promotion or recovery blockage | Key recovery and rotation plan |
| PUB-011 | Registry and package store diverge | Unresolvable runtime package | Reconciliation |
| PUB-012 | Emergency override becomes routine | Governance erosion | Restricted policy and post-review |

---

## 129. Trade-Offs

### 129.1 Strong Gates versus Delivery Speed

Stronger gates reduce production risk but may increase release time.

Risk-based policy shall determine which gates are synchronous, asynchronous, or pre-certified.

### 129.2 Package Granularity

Large packages simplify coordinated release.

Smaller packages reduce blast radius and improve reuse.

Package boundaries should follow coherent runtime and ownership needs.

### 129.3 Signing Every Package

Signing increases integrity assurance but adds key-management complexity.

Production and regulated packages should receive the strongest policy.

### 129.4 Immediate versus Scheduled Activation

Immediate activation supports urgent change.

Scheduled effective dating supports controlled business behavior.

Both are required under explicit governance.

---

# Part XXVII — Decisions Confirmed

---

## 130. Publication and Promotion Decisions

This document confirms:

1. Publication, promotion, and activation are separate concepts.
2. Only exact approved revisions may be published.
3. Final validation is mandatory.
4. All dependency ranges resolve to exact locks before packaging.
5. Published packages are immutable.
6. Promotion moves the same package without rebuilding.
7. Package integrity is verified through hashes and optional signatures.
8. Packages contain no secret values.
9. Metadata Runtime owns activation and promotion eligibility.
10. Rollback activates a prior immutable package.
11. Revocation is available for severe defects.
12. Tenant scope is preserved across publication, promotion, and activation.
13. Transactional outbox is preferred for publication events.
14. Runtime does not depend on Product Studio availability.
15. Publication and promotion are fully auditable and observable.

---

# Part XXVIII — Follow-On Documents

---

## 131. Planned Documents

The next Product Studio documents are:

1. `product-studio/08-studio-security-model.md`
2. `product-studio/09-studio-data-model.md`
3. `product-studio/10-studio-api-contracts.md`
4. `product-studio/11-studio-frontend-architecture.md`
5. `product-studio/12-studio-test-strategy.md`
6. `product-studio/13-studio-delivery-roadmap.md`

---

# Part XXIX — Review and Approval

---

## 132. Review Questions

1. Are publication, promotion, and activation clearly separated?
2. Are eligibility gates complete?
3. Is approval binding exact?
4. Is final validation reproducible?
5. Are dependencies locked deterministically?
6. Is package content complete but secret-free?
7. Is the manifest sufficient?
8. Are integrity controls adequate?
9. Is the publication workflow safely retryable?
10. Is package storage truly immutable?
11. Does promotion preserve identical content?
12. Is activation handoff correctly owned by Metadata Runtime?
13. Are effective dating and rollout scopes deterministic?
14. Is rollback safe?
15. Is revocation strong enough?
16. Are tenant boundaries preserved?
17. Are failure recovery and reconciliation complete?
18. Are observability and retention sufficient?
19. Are tests and fitness functions enforceable?
20. Are follow-on documents correctly sequenced?

---

## 133. Approval Criteria

This document may move from `Draft` to `Review` when:

- principles, lifecycle, components, eligibility, validation, dependency closure, package construction, integrity, publication workflow, storage, promotion, activation, rollout, rollback, revocation, tenancy, security, persistence, API, event, failure, observability, retention, testing, and governance models are accepted.

This document may move from `Review` to `Approved` when:

- Product Studio Release and Governance Architect approves;
- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Metadata Architect approves;
- Security Architect approves;
- Data Architect approves;
- Runtime Provider Owners approve;
- Operations Architect approves;
- package manifest version 1 is approved;
- publication and promotion policies are assigned owners;
- required publication ADRs are accepted.

---

## 134. References

### 134.1 Repository References

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- [`03-artifact-model.md`](./03-artifact-model.md)
- [`04-designer-plugin-contract.md`](./04-designer-plugin-contract.md)
- [`05-component-registry.md`](./05-component-registry.md)
- [`06-preview-and-simulation.md`](./06-preview-and-simulation.md)
- foundation and architecture documents listed in Section 2;
- `08-studio-security-model.md`;
- `09-studio-data-model.md`;
- `10-studio-api-contracts.md`.

### 134.2 External References

- Domain-Driven Design by Eric Evans
- JSON Schema
- OpenAPI Specification
- Semantic Versioning concepts
- OpenTelemetry
- Apache Kafka operational concepts
- Temporal durable-execution concepts
- Object storage immutability concepts
- Software supply-chain security guidance
