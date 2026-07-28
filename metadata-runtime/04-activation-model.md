# Metadata Runtime Activation Model
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-ACT-004  
Owner: Metadata Activation Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the activation model for Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

Activation is the governed, effective-dated declaration that determines where, when, and under which runtime context an immutable metadata package is eligible for resolution.

A package can exist, be verified, and be promoted without being active.

Runtime use begins only through an approved activation.

The activation model shall ensure that runtime package eligibility is:

- explicit;
- deterministic;
- tenant-aware;
- environment-aware;
- effective-dated;
- channel-aware where required;
- locale-aware where required;
- jurisdiction-aware where required;
- compatible with runtime providers;
- auditable;
- reversible;
- conflict-free;
- historically reproducible.

This document defines:

- activation identity;
- activation scope;
- activation dimensions;
- activation lifecycle;
- effective dating;
- scheduling;
- approval;
- conflict detection;
- precedence;
- fallback;
- rollout groups;
- overlays;
- tenant entitlement;
- provider compatibility;
- rollback;
- suspension;
- revocation response;
- APIs;
- events;
- persistence;
- observability;
- security;
- testing;
- governance.

The model is domain-neutral and supports insurance-first runtime use cases.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)

It depends on:

- [`../product-studio/07-publication-and-promotion.md`](../product-studio/07-publication-and-promotion.md)
- [`../product-studio/08-studio-security-model.md`](../product-studio/08-studio-security-model.md)
- [`../product-studio/09-studio-data-model.md`](../product-studio/09-studio-data-model.md)
- [`../product-studio/10-studio-api-contracts.md`](../product-studio/10-studio-api-contracts.md)

It is governed by the platform principles for:

- runtime separation;
- tenancy;
- security;
- data ownership;
- integration;
- observability;
- effective dating;
- governance;
- disaster recovery.

---

## 3. Audience

Primary readers include:

- Metadata Activation Architects;
- Metadata Runtime architects;
- Product Studio architects;
- backend engineers;
- runtime-provider owners;
- release engineers;
- tenant-governance teams;
- security architects;
- data architects;
- QA engineers;
- operations engineers;
- business product owners;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- activation identity;
- activation aggregate;
- activation dimensions;
- effective time;
- scheduling;
- lifecycle;
- package eligibility;
- tenant and environment scope;
- channel, locale, jurisdiction, rollout, and segment dimensions;
- conflicts;
- precedence;
- approval;
- separation of duties;
- overlays;
- rollback;
- suspension;
- revocation response;
- APIs;
- events;
- persistence;
- observability;
- security;
- testing;
- governance.

### 4.2 Out of Scope

- complete resolution-engine algorithm;
- full package manifest schema;
- exact relational DDL;
- final scheduler implementation;
- exact user-interface design;
- full disaster-recovery procedures;
- complete tenant-entitlement model;
- detailed runtime-provider implementation.

---

## 5. Activation Objectives

The activation model shall:

1. Make package eligibility explicit.
2. Prevent implicit latest-version selection.
3. Preserve deterministic runtime selection.
4. Support future and historical effective times.
5. Preserve tenant isolation.
6. Support controlled rollout.
7. Support channel and locale variation.
8. Prevent ambiguous overlaps.
9. Require package verification and promotion.
10. Require provider compatibility.
11. Support tenant overlays safely.
12. Support rollback to prior immutable packages.
13. Preserve append-only history.
14. support strong audit.
15. remain testable and explainable.
16. fail closed under ambiguity.
17. support multiple domains without kernel changes.

---

# Part I — Activation Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| Activation Is Explicit | A package is not used until an activation exists |
| Package Content Is Immutable | Activation never edits package content |
| Effective Time Is First-Class | Eligibility is evaluated against business-effective time |
| Tenant Scope Is Mandatory | Tenant or approved baseline scope is always explicit |
| Determinism Is Required | The same context resolves to the same activation |
| Ambiguity Fails Closed | Equal candidates do not silently compete |
| Approval Is Bound | Production activation is tied to exact package and scope |
| History Is Append-Only | Corrections create superseding records |
| Rollback Creates New State | Rollback creates a superseding activation |
| Promotion Is Required | Production activation requires production-promoted package |
| Provider Compatibility Is Required | Incompatible packages cannot activate |
| Overlay Compatibility Is Required | Tenant overlays must match baseline and policy |
| Scheduler Is Not the Sole Authority | Effective-time evaluation remains authoritative |
| Runtime Is Independent | Existing activations continue during Product Studio outage |
| Security Is Least Privilege | Administrative activation rights are distinct from resolution rights |

---

# Part II — Activation Definition

---

## 7. Activation

An Activation is an immutable scope-and-time declaration that binds one metadata package to a defined runtime context.

An activation answers:

- which package;
- for which tenant or baseline;
- in which environment;
- for which artifact lookup;
- from what effective time;
- until what effective time;
- for which channel;
- for which locale;
- for which jurisdiction;
- for which rollout group;
- with which approved overlays;
- under which policy version.

---

## 8. Activation Is Not Deployment

Activation does not deploy application code.

Activation changes runtime metadata eligibility.

Application and provider deployment remains a separate platform-engineering concern.

---

## 9. Activation Is Not Publication

Publication creates an immutable package.

Promotion authorizes package use in an environment.

Activation makes the promoted package eligible for a particular runtime context.

---

## 10. Activation Boundary

The activation boundary should align with a meaningful runtime selection boundary.

Examples:

- one Product Version for one tenant;
- one Form for one channel;
- one Workflow for one product family;
- one Document Template for one locale;
- one Mapping for one partner integration;
- one Rule Set for one jurisdiction.

---

# Part III — Activation Identity

---

## 11. Activation Identity Fields

A logical activation should include:

```text
activationId
activationVersion
packageId
tenantScope
tenantId
environment
artifactType
artifactKey
effectiveFrom
effectiveTo
status
policyVersion
aggregateVersion
createdAt
createdBy
approvedAt
approvedBy
```

---

## 12. Activation ID

`activationId` is an opaque stable identifier.

Each immutable activation record receives a unique ID.

---

## 13. Activation Version

An activation may have a human-readable version or revision sequence.

The stable activation ID remains authoritative.

---

## 14. Supersession Link

An activation may declare:

```text
supersedesActivationId
supersessionReason
```

Supersession preserves history.

---

## 15. Correlation and Change References

An activation may reference:

```text
changeRequestId
releaseId
incidentId
approvalRecordId
rollbackRequestId
```

These references support governance and audit.

---

# Part IV — Activation Scope

---

## 16. Scope Dimensions

Supported activation dimensions may include:

- tenant scope;
- tenant ID;
- environment;
- artifact type;
- artifact key;
- product family;
- business line;
- jurisdiction;
- channel;
- locale;
- rollout group;
- customer segment;
- feature entitlement;
- effective time.

Not every artifact type may use every dimension.

---

## 17. Registered Dimensions

Each artifact type shall declare allowed resolution dimensions.

Unregistered dimensions shall not be silently accepted.

---

## 18. Required Dimensions

The minimum required dimensions normally include:

- tenant scope;
- environment;
- artifact identity;
- effective time.

---

## 19. Wildcard Dimensions

Wildcards may be supported for selected dimensions.

Examples:

- all channels;
- all locales;
- all jurisdictions;
- all rollout groups.

Wildcard semantics shall be explicit.

---

## 20. Dimension Normalization

Dimensions shall use canonical forms.

Examples:

- normalized locale;
- normalized channel ID;
- normalized jurisdiction code;
- normalized environment;
- normalized tenant ID;
- UTC timestamp plus business timezone metadata.

---

## 21. Scope Specificity

A more specific activation may override a broader activation when the policy explicitly allows it.

For example:

- tenant-specific over domain baseline;
- channel-specific over all channels;
- locale-specific over default locale;
- rollout-group-specific over general tenant activation.

Specificity shall be versioned and testable.

---

# Part V — Tenant Scope

---

## 22. Tenant Scope Types

Supported scope types may include:

- PLATFORM;
- DOMAIN_BASELINE;
- TENANT_GROUP;
- TENANT;
- DEDICATED_DEPLOYMENT.

---

## 23. Platform Scope

A platform-scope activation may serve as a global baseline.

Use requires explicit tenant eligibility.

---

## 24. Domain Baseline Scope

A domain baseline may apply to all tenants within a business domain.

Examples:

- insurance motor baseline;
- claims baseline;
- banking onboarding baseline.

---

## 25. Tenant Group Scope

A tenant-group activation may support:

- regional groups;
- brand groups;
- regulatory groups;
- partner groups.

Tenant-group membership comes from Tenant Management.

---

## 26. Tenant Scope

A tenant activation applies to exactly one tenant.

Cross-tenant resolution is prohibited.

---

## 27. Dedicated Deployment Scope

A dedicated tenant deployment may use the same logical activation model with physically isolated infrastructure.

---

## 28. Tenant Entitlement

Activation validation shall verify that the tenant is entitled to:

- package type;
- product family;
- runtime provider;
- channel;
- locale;
- feature;
- overlay.

---

# Part VI — Environment Scope

---

## 29. Environment

Representative environments:

- development;
- integration;
- test;
- staging;
- pilot production;
- production.

---

## 30. Promotion Requirement

An activation may reference only a package promoted to the target environment.

---

## 31. Environment Isolation

Production activation records shall not reference non-production package objects or credentials.

---

## 32. Environment-Specific Providers

Provider compatibility may differ by environment.

Activation validation shall use target-environment provider inventory.

---

# Part VII — Effective Dating

---

## 33. Effective Time

`effectiveFrom` and `effectiveTo` define the business-effective eligibility interval.

The interval should use a documented convention such as:

```text
[effectiveFrom, effectiveTo)
```

The start is inclusive.

The end is exclusive.

---

## 34. Open-Ended Activation

An activation may omit `effectiveTo` to remain active until superseded or ended.

---

## 35. Future Activation

Future activation supports:

- planned product launch;
- regulatory change;
- renewal cycle;
- seasonal behavior;
- partner migration;
- tenant rollout.

---

## 36. Historical Activation

Historical records remain queryable after they end.

They support:

- audit;
- claim interpretation;
- policy interpretation;
- document regeneration;
- decision explanation;
- incident review.

---

## 37. Business Timezone

An activation may include:

```text
businessTimezone
effectiveDatePolicy
```

This avoids ambiguity around local midnight.

---

## 38. Clock Source

Runtime resolution shall use a trusted server-side clock.

Client-provided effective time may be accepted only for legitimate historical or future business operations and must be authorized.

---

## 39. Scheduler Role

A scheduler may update operational status such as Scheduled to Active.

Correct resolution shall still evaluate effective intervals directly.

A missed scheduler execution shall not cause incorrect package selection.

---

# Part VIII — Activation Lifecycle

---

## 40. Lifecycle States

Recommended states:

- REQUESTED;
- VALIDATING;
- AWAITING_APPROVAL;
- APPROVED;
- SCHEDULED;
- ACTIVE;
- SUSPENDED;
- SUPERSEDED;
- ENDED;
- REVOKED;
- ROLLED_BACK;
- CANCELLED;
- FAILED.

---

## 41. Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> VALIDATING
    VALIDATING --> AWAITING_APPROVAL
    VALIDATING --> FAILED
    AWAITING_APPROVAL --> APPROVED
    AWAITING_APPROVAL --> CANCELLED
    APPROVED --> SCHEDULED
    APPROVED --> ACTIVE
    SCHEDULED --> ACTIVE
    SCHEDULED --> CANCELLED
    ACTIVE --> SUSPENDED
    ACTIVE --> SUPERSEDED
    ACTIVE --> ENDED
    ACTIVE --> REVOKED
    ACTIVE --> ROLLED_BACK
    SUSPENDED --> ACTIVE
    SUSPENDED --> REVOKED
    SUPERSEDED --> [*]
    ENDED --> [*]
    REVOKED --> [*]
    ROLLED_BACK --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

---

## 42. Requested

An activation request exists but has not completed validation.

---

## 43. Validating

The system checks package, scope, conflicts, providers, overlays, entitlements, and approval requirements.

---

## 44. Awaiting Approval

Validation passed and required approvals remain outstanding.

---

## 45. Approved

The activation is authorized.

If the effective time is future, it moves to Scheduled.

If immediate, it may become Active.

---

## 46. Scheduled

The activation is approved and begins in the future.

---

## 47. Active

The activation is currently eligible for runtime resolution.

---

## 48. Suspended

The activation is temporarily ineligible.

Suspension preserves the record and may allow controlled resumption.

---

## 49. Superseded

A newer activation replaces the activation for the same scope.

---

## 50. Ended

The effective interval completed normally.

---

## 51. Revoked

The package or activation is unsafe, invalid, or prohibited.

---

## 52. Rolled Back

The activation was replaced through an approved rollback action.

---

# Part IX — Activation Validation

---

## 53. Validation Layers

Activation validation includes:

1. package validation;
2. environment promotion;
3. tenant scope;
4. entitlement;
5. dimension validity;
6. effective-time validity;
7. overlap and ambiguity;
8. overlay compatibility;
9. provider compatibility;
10. rollback readiness;
11. security policy;
12. approval policy;
13. separation of duties.

---

## 54. Package Validation

The package shall be:

- registered;
- verified;
- promoted;
- available;
- not suspended;
- not revoked;
- retrievable;
- integrity-valid.

---

## 55. Effective-Time Validation

Validation shall detect:

- end before start;
- past activation not allowed;
- excessive future scheduling;
- invalid timezone;
- conflict with regulatory blackout;
- conflict with freeze window.

---

## 56. Scope Validation

Validation shall detect:

- unsupported dimension;
- invalid wildcard;
- tenant mismatch;
- environment mismatch;
- artifact-type mismatch;
- package root mismatch.

---

## 57. Overlay Validation

Validation shall check:

- overlay package exists;
- baseline package matches;
- composition order;
- protected paths;
- provider compatibility;
- tenant scope;
- final hash or composition evidence.

---

## 58. Provider Validation

Validation shall confirm that required providers are:

- registered;
- active;
- compatible;
- available in target environment;
- allowed for tenant isolation mode.

---

# Part X — Conflict Detection

---

## 59. Conflict Definition

A conflict exists when two or more activations can match the same normalized runtime context and effective time without deterministic precedence.

---

## 60. Conflict Dimensions

Conflict analysis shall consider:

- tenant scope;
- environment;
- artifact type;
- artifact key;
- effective interval;
- channel;
- locale;
- jurisdiction;
- rollout group;
- customer segment;
- priority;
- wildcard semantics.

---

## 61. Overlap Detection

Two activations overlap when:

- their effective intervals intersect;
- their scope dimensions intersect;
- their artifact lookup intersects;
- neither has deterministic precedence.

---

## 62. Exact Duplicate

An exact duplicate activation may be treated as:

- idempotent repeat;
- conflict;
- redundant request.

Policy shall define the behavior.

---

## 63. Ambiguous Wildcards

Examples of ambiguity:

- one activation for all channels and one for all locales with no precedence;
- two tenant-group activations containing the same tenant;
- two equal-priority rollout groups;
- locale wildcard versus language-only locale without specificity policy.

---

## 64. Conflict Result

Conflict analysis should return:

```text
conflictId
candidateActivationIds
conflictDimensions
effectiveOverlap
reasonCode
suggestedResolution
blocking
```

---

## 65. Conflict Resolution Options

A user may resolve conflict by:

- narrowing scope;
- changing effective dates;
- ending prior activation;
- increasing specificity;
- using approved priority;
- cancelling one activation;
- creating explicit supersession.

---

# Part XI — Precedence and Selection Policy

---

## 66. Precedence Purpose

Precedence defines how a more specific activation may override a broader activation.

It shall not hide unresolved ambiguity.

---

## 67. Representative Precedence

A possible policy:

1. exact tenant;
2. tenant group;
3. domain baseline;
4. platform baseline;
5. exact artifact key;
6. exact jurisdiction;
7. exact channel;
8. exact locale;
9. exact rollout group;
10. exact customer segment;
11. explicit priority;
12. stable activation ID only as documented final tie-breaker.

The final policy shall be versioned.

---

## 68. Priority

Priority may be permitted only for approved use cases.

Priority shall not override:

- tenant isolation;
- package revocation;
- provider incompatibility;
- invalid effective time;
- protected overlay policy.

---

## 69. Policy Version

Every activation and resolution result should reference the policy version used.

---

## 70. Policy Change

A precedence-policy change requires:

- impact analysis;
- conflict re-evaluation;
- cache invalidation;
- regression tests;
- governance approval;
- migration plan where required.

---

# Part XII — Rollout Groups

---

## 71. Rollout Group Purpose

Rollout groups support controlled release to subsets of traffic or users.

Examples:

- pilot;
- internal;
- early adopter;
- 10-percent cohort;
- partner group;
- branch group.

---

## 72. Stable Assignment

Assignment to a rollout group should be stable for one business entity where required.

Random reassignment may create inconsistent experiences.

---

## 73. Assignment Ownership

Rollout-group assignment is owned by an approved service or tenant configuration.

Metadata Runtime consumes the trusted group value.

---

## 74. Rollout Safety

Rollout activation shall define:

- target group;
- rollback package;
- monitoring;
- success threshold;
- stop condition;
- end date where applicable.

---

## 75. Percentage Rollout

Percentage rollout should use stable deterministic bucketing based on an approved key.

The exact algorithm shall be versioned and observable.

---

# Part XIII — Locale and Channel

---

## 76. Locale Scope

Locale-specific activations may support:

- translated forms;
- documents;
- notifications;
- product wording;
- regulatory disclosures.

---

## 77. Locale Fallback

Fallback may follow an explicit chain such as:

```text
fr-CA -> fr -> tenant default -> platform default
```

Fallback shall be deterministic.

---

## 78. Channel Scope

Channel-specific activations may support:

- broker portal;
- direct web;
- mobile;
- call center;
- partner API;
- internal operations.

---

## 79. Channel Compatibility

A package may declare allowed channels.

Activation shall not bind a package to an unsupported channel.

---

# Part XIV — Jurisdiction and Business Segment

---

## 80. Jurisdiction

Jurisdiction may represent:

- country;
- province;
- state;
- regulatory region;
- municipality.

---

## 81. Jurisdiction Hierarchy

A governed hierarchy may support inheritance.

Examples:

- country baseline;
- province override;
- state override.

Hierarchy must be explicit.

---

## 82. Customer Segment

Customer-segment activation may support:

- retail;
- commercial;
- fleet;
- affinity;
- public sector.

Segment ownership belongs to an approved domain or customer service.

---

## 83. Business Line

Business-line scope may distinguish:

- motor;
- property;
- health;
- life;
- banking lending;
- government licensing.

---

# Part XV — Overlay Activation

---

## 84. Overlay Set

An activation may reference an immutable overlay set.

An overlay set should include:

```text
overlaySetId
baselinePackageId
overlayPackageIds
compositionPolicyVersion
composedHash
tenantId
```

---

## 85. Overlay Activation Rules

The activation shall verify:

- baseline package exact match;
- overlay tenant match;
- overlay promotion;
- overlay provider compatibility;
- protected-path compliance;
- composition evidence.

---

## 86. Overlay Change

Changing overlay content requires:

- new overlay package;
- new overlay set;
- new activation or supersession;
- validation and approval.

---

## 87. Runtime Composition Evidence

When runtime composition is allowed, the resolution result shall expose:

- baseline package ID;
- overlay package IDs;
- composition order;
- final content hash;
- composition-policy version.

---

# Part XVI — Approval and Separation of Duties

---

## 88. Approval Policy

Approval requirements may vary by:

- environment;
- tenant;
- package type;
- risk class;
- side-effect class;
- rollout group;
- emergency status.

---

## 89. Production Approval

Production activation should normally require:

- package promoted to production;
- activation validation;
- independent approver;
- rollback package;
- change reason;
- release reference;
- support readiness.

---

## 90. Separation of Duties

Policy may prohibit one person from being all of:

- package publisher;
- activation requester;
- activation approver;
- production activator.

---

## 91. Emergency Approval

Emergency activation or rollback may use a break-glass path.

It requires:

- strong authentication;
- incident reference;
- reason;
- limited privilege;
- immediate audit;
- post-action review.

---

## 92. Approval Binding

Approval shall bind to:

- exact package ID;
- exact activation scope;
- exact effective interval;
- exact overlay set;
- exact policy version.

Any material change requires reapproval.

---

# Part XVII — Activation Scheduling

---

## 93. Scheduling Service

A Scheduler may provide:

- upcoming activation notifications;
- status transition;
- readiness check;
- preload trigger;
- cache generation update;
- operational alert.

---

## 94. Pre-Activation Checks

Before effective start, the system should recheck:

- package status;
- provider compatibility;
- tenant entitlement;
- overlay status;
- object availability;
- rollback package;
- environment readiness.

---

## 95. Package Preload

Scheduled activations may trigger runtime providers to preload:

- target package;
- overlay set;
- rollback package.

---

## 96. Activation Start

At effective start:

- resolver eligibility changes;
- cache generation changes;
- ActivationStarted event is published;
- monitoring begins.

---

## 97. Activation End

At effective end:

- activation becomes ineligible;
- next eligible activation resolves;
- cache generation changes;
- ActivationEnded event is published.

---

# Part XVIII — Rollback

---

## 98. Rollback Principle

Rollback creates a new superseding activation for a previously approved immutable package.

It does not modify package content or erase history.

---

## 99. Rollback Preconditions

Rollback validation shall confirm:

- target package exists;
- target package is verified;
- target package is promoted;
- target package is not revoked;
- target package is compatible;
- tenant scope matches;
- overlay compatibility passes;
- approval exists;
- effective time is valid.

---

## 100. Rollback Flow

```mermaid
sequenceDiagram
    autonumber
    participant Operator
    participant API as Activation API
    participant Validator
    participant Registry as Activation Registry
    participant Cache
    participant Kafka
    participant Audit

    Operator->>API: Request rollback
    API->>Validator: Validate target and scope
    Validator-->>API: Rollback eligible
    API->>Registry: Create superseding activation
    Registry-->>API: Commit rollback activation
    API->>Cache: Increment activation generation
    API->>Kafka: Publish ActivationRolledBack
    API->>Audit: Record evidence
    API-->>Operator: Return rollback activation
```

---

## 101. Rollback Effective Time

Rollback may be:

- immediate;
- scheduled;
- retroactive only under exceptional governed correction.

Retroactive activation shall not rewrite historical domain records.

---

## 102. Rollback Package

A production activation should identify a tested rollback package where policy requires.

---

# Part XIX — Suspension and Revocation

---

## 103. Activation Suspension

Suspension temporarily blocks one activation.

Use cases:

- provider outage;
- tenant incident;
- data issue;
- temporary legal hold;
- controlled investigation.

---

## 104. Package Revocation Impact

If a package is revoked:

- all active and scheduled activations referencing it are identified;
- new resolution is blocked;
- cache is invalidated;
- fallback policy is evaluated;
- incidents and tenant notifications may be triggered.

---

## 105. Automatic Suspension

A package revocation may automatically suspend dependent activations.

The action shall be auditable and reversible only through governed review.

---

## 106. Safe Fallback

Allowed fallback may include:

- explicit rollback package;
- prior active package;
- platform baseline;
- controlled unavailability.

Arbitrary latest selection is prohibited.

---

# Part XX — Persistence Model

---

## 107. Authoritative Store

PostgreSQL is the default authoritative activation store.

---

## 108. Logical Entities

Suggested entities:

- Activation;
- ActivationScope;
- ActivationDimension;
- ActivationApproval;
- ActivationConflict;
- ActivationTransition;
- ActivationRollback;
- ActivationValidation;
- ActivationPolicy;
- ActivationOutboxEvent;
- ActivationIdempotencyRecord.

---

## 109. Activation Table Fields

A logical record may include:

```text
activation_id
package_id
tenant_scope
tenant_id
environment
artifact_type
artifact_key
effective_from
effective_to
channel
locale
jurisdiction
rollout_group
customer_segment
priority
overlay_set_id
rollback_package_id
status
policy_version
aggregate_version
created_at
created_by
approved_at
approved_by
```

---

## 110. Append-Only History

State transitions should be recorded separately.

The current activation row may store current status, while transition history remains append-only.

---

## 111. Indexes

Recommended indexes include:

- tenant and artifact and environment;
- effective interval;
- active status;
- package ID;
- scheduled start;
- rollout group;
- jurisdiction;
- channel;
- locale;
- superseded activation;
- rollback package.

---

## 112. Constraints

Database constraints should enforce:

- valid effective interval;
- required tenant ID for tenant scope;
- non-null environment;
- non-null package ID;
- supported status;
- unique idempotency key scope.

Application-level conflict validation remains necessary for multidimensional overlap.

---

# Part XXI — REST APIs

---

## 113. API Families

REST APIs should support:

- activation request;
- validation;
- approval;
- query;
- scheduling;
- cancellation;
- suspension;
- resume;
- supersession;
- rollback;
- conflict inspection;
- historical lookup;
- support explanation.

---

## 114. Representative Operations

```text
POST /api/metadata-runtime/v1/activation-requests
GET /api/metadata-runtime/v1/activations/{activationId}
GET /api/metadata-runtime/v1/activations
POST /api/metadata-runtime/v1/activations/{activationId}/commands/approve
POST /api/metadata-runtime/v1/activations/{activationId}/commands/cancel
POST /api/metadata-runtime/v1/activations/{activationId}/commands/suspend
POST /api/metadata-runtime/v1/activations/{activationId}/commands/resume
POST /api/metadata-runtime/v1/rollback-requests
GET /api/metadata-runtime/v1/activation-conflicts/{conflictId}
GET /api/metadata-runtime/v1/activation-history
```

---

## 115. Concurrency

Mutable activation administration shall use:

- ETag;
- aggregate version;
- `If-Match`;
- idempotency key.

---

## 116. Long-Running Operations

Complex validation, broad conflict analysis, or mass rollback may return operation resources.

---

## 117. Error Codes

Representative codes:

```text
PACKAGE_NOT_VERIFIED
PACKAGE_NOT_PROMOTED
PACKAGE_REVOKED
TENANT_SCOPE_MISMATCH
ACTIVATION_SCOPE_INVALID
ACTIVATION_TIME_INVALID
ACTIVATION_CONFLICT
ACTIVATION_AMBIGUOUS
PROVIDER_INCOMPATIBLE
OVERLAY_INCOMPATIBLE
APPROVAL_REQUIRED
SEPARATION_OF_DUTIES_VIOLATION
ROLLBACK_TARGET_INVALID
ACTIVATION_ALREADY_SUPERSEDED
```

---

# Part XXII — Events

---

## 118. Activation Events

Representative events:

- ActivationRequested;
- ActivationValidationPassed;
- ActivationValidationFailed;
- ActivationApprovalRequired;
- ActivationApproved;
- ActivationScheduled;
- ActivationStarted;
- ActivationEnded;
- ActivationSuspended;
- ActivationResumed;
- ActivationSuperseded;
- ActivationRolledBack;
- ActivationRevoked;
- ActivationCancelled;
- ActivationConflictDetected.

---

## 119. Event Envelope

```text
eventId
eventType
eventVersion
occurredAt
tenantId
activationId
packageId
environment
effectiveFrom
effectiveTo
correlationId
causationId
reasonCode
```

---

## 120. Event Consumers

Consumers include:

- Resolution Cache;
- Runtime Providers;
- Package Preloader;
- Product Studio;
- Operations;
- Audit;
- Tenant Management;
- Release Tooling;
- Incident Management.

---

## 121. Event Ordering

Ordering should be guaranteed per activation aggregate where needed.

Consumers shall not assume global ordering.

---

# Part XXIII — Security

---

## 122. Permissions

Representative permissions:

```text
metadata.activation.read
metadata.activation.request
metadata.activation.validate
metadata.activation.approve
metadata.activation.schedule
metadata.activation.suspend
metadata.activation.resume
metadata.activation.rollback
metadata.activation.cancel
metadata.activation.support.inspect
```

---

## 123. Administrative Separation

Activation administration shall use stronger controls than runtime resolution.

---

## 124. Object-Level Authorization

Possession of activation ID does not grant access.

The backend verifies:

- tenant;
- environment;
- artifact;
- scope;
- role;
- support session.

---

## 125. Sensitive Scope

Activation scope may reveal:

- planned product launch;
- tenant strategy;
- rollout cohorts;
- regulatory behavior;
- commercial segments.

Support and export views shall be controlled.

---

## 126. Audit

Audit shall capture:

- requester;
- approver;
- package;
- scope;
- effective time;
- policy version;
- reason;
- rollback reference;
- support or emergency context.

---

# Part XXIV — Observability

---

## 127. Metrics

Monitor:

- activation request count;
- validation duration;
- approval duration;
- scheduled count;
- active count;
- conflict count;
- ambiguity count;
- rollback count;
- suspension count;
- revocation impact;
- provider incompatibility;
- overlay incompatibility;
- activation-generation changes;
- scheduler delay.

---

## 128. Tracing

Trace activation flows across:

- API Gateway;
- Activation API;
- Package Registry;
- Provider Compatibility;
- Tenant Management;
- Audit;
- Kafka;
- Cache invalidation;
- Scheduler.

---

## 129. Logs

Structured logs may include:

- activation ID;
- package ID;
- tenant;
- environment;
- artifact key;
- effective interval;
- status;
- policy version;
- correlation;
- error code.

Sensitive cohort details may require masking.

---

## 130. Dashboards

Dashboards should show:

- active activations;
- upcoming activations;
- conflicts;
- failed validations;
- approval backlog;
- rollbacks;
- suspensions;
- revoked-package impact;
- tenant distribution;
- activation health.

---

# Part XXV — Testing

---

## 131. Test Categories

- aggregate unit tests;
- effective-time tests;
- timezone tests;
- conflict tests;
- precedence tests;
- wildcard tests;
- tenant-isolation tests;
- provider-compatibility tests;
- overlay tests;
- approval tests;
- separation-of-duties tests;
- scheduler tests;
- rollback tests;
- revocation tests;
- API tests;
- event tests;
- persistence tests;
- performance tests;
- recovery tests.

---

## 132. Effective-Time Test Matrix

Tests should cover:

- immediate activation;
- future activation;
- open-ended activation;
- bounded activation;
- boundary instant;
- daylight-saving transition;
- timezone difference;
- overlapping intervals;
- historical lookup;
- late scheduler execution.

---

## 133. Conflict Test Matrix

Tests should cover:

- exact duplicate;
- tenant versus baseline;
- channel-specific overlap;
- locale wildcard;
- jurisdiction hierarchy;
- rollout group overlap;
- equal priority;
- customer-segment overlap;
- overlay mismatch.

---

## 134. Rollback Tests

Tests shall verify:

- valid prior package;
- revoked target package;
- incompatible provider;
- tenant mismatch;
- immediate rollback;
- scheduled rollback;
- duplicate rollback request;
- rollback during provider outage;
- historical preservation.

---

## 135. Tenant Tests

Tests shall attempt:

- approve another tenant’s activation;
- rollback another tenant’s package;
- inspect another tenant’s conflicts;
- reuse another tenant’s idempotency key;
- activate tenant package under platform scope;
- resolve stale tenant-group membership.

---

## 136. Architecture Fitness Functions

Automated controls should verify:

- every activation references an immutable package;
- every production activation references production-promoted package;
- every activation has tenant scope and environment;
- effective intervals are valid;
- ambiguity fails closed;
- policy version is recorded;
- approval binds exact scope;
- rollback creates a new activation;
- history is append-only;
- revoked packages cannot remain eligible;
- cache invalidation event follows effective change;
- every privileged action emits audit.

---

# Part XXVI — Governance

---

## 137. Ownership

Named owners are required for:

- activation model;
- resolution dimensions;
- precedence policy;
- effective-time policy;
- approval policy;
- rollout policy;
- rollback policy;
- emergency policy;
- tenant entitlement integration;
- operations.

---

## 138. New Dimension Governance

A new activation dimension requires:

- business justification;
- normalization;
- precedence;
- conflict semantics;
- cache-key impact;
- API changes;
- persistence changes;
- migration;
- tests;
- approval.

---

## 139. Policy Catalogue

Governed policies should include:

- activation scope;
- effective dating;
- precedence;
- wildcard use;
- priority use;
- approval;
- separation of duties;
- rollback;
- suspension;
- revocation fallback;
- rollout groups;
- locale fallback;
- jurisdiction hierarchy.

---

## 140. Exception Governance

Exceptions require:

- reason;
- scope;
- risk assessment;
- compensating control;
- owner;
- expiry;
- approval;
- audit.

---

# Part XXVII — Risks and Trade-Offs

---

## 141. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| ACT-001 | Activation dimensions grow without control | Ambiguity and cache complexity | Governed dimension admission |
| ACT-002 | Scheduler is treated as sole authority | Incorrect activation after delay | Effective-time evaluation |
| ACT-003 | Equal candidates are silently selected | Non-deterministic behavior | Fail closed |
| ACT-004 | Priority becomes an override escape | Hidden behavior | Restricted priority policy |
| ACT-005 | Tenant-group membership changes unexpectedly | Wrong package | Generation and entitlement checks |
| ACT-006 | Locale fallback is inconsistent | Wrong content | Versioned fallback chain |
| ACT-007 | Rollback mutates existing activation | Lost history | Superseding activation |
| ACT-008 | Approval is not bound to scope | Unauthorized change | Exact approval binding |
| ACT-009 | Revoked package remains active | Security or legal risk | Automatic suspension and cache invalidation |
| ACT-010 | Percentage rollout is unstable | User inconsistency | Deterministic bucketing |
| ACT-011 | Overlay set changes in place | Non-reproducible behavior | Immutable overlay set |
| ACT-012 | Retroactive correction rewrites history | Audit failure | Append-only correction |

---

## 142. Trade-Offs

### 142.1 Rich Scope versus Operational Simplicity

Rich dimensions enable targeted activation.

They increase conflict and testing complexity.

### 142.2 Immediate Status Transition versus Effective-Time Evaluation

Status transitions help operations.

Effective-time evaluation remains the source of correctness.

### 142.3 Priority versus Specificity

Priority is flexible.

Specificity is easier to explain.

The architecture prefers specificity and restricts priority.

### 142.4 Tenant Group versus Individual Tenant Activations

Tenant groups reduce administration.

Individual activations provide stronger control and clearer audit.

### 142.5 Automatic Fallback versus Controlled Unavailability

Automatic fallback improves availability.

Controlled unavailability may be safer for high-risk behavior.

Fallback is policy-driven.

---

# Part XXVIII — Decisions Confirmed

---

## 143. Activation Model Decisions

This document confirms:

1. Activation explicitly controls package eligibility.
2. Activation is separate from publication and promotion.
3. Every activation references one immutable package.
4. Tenant, environment, artifact, and effective time are first-class.
5. Additional dimensions are governed per artifact type.
6. Effective intervals use explicit boundary semantics.
7. Resolution ambiguity fails closed.
8. Precedence policy is versioned.
9. Production activation requires approval.
10. Approval binds exact package, scope, time, overlay, and policy.
11. Rollback creates a superseding activation.
12. Activation history is append-only.
13. Scheduler status is operational; effective-time evaluation remains authoritative.
14. Revoked packages cannot remain eligible.
15. New dimensions require governance approval.

---

# Part XXIX — Follow-On Documents

---

## 144. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/05-resolution-engine.md`
2. `metadata-runtime/06-runtime-provider-contract.md`
3. `metadata-runtime/07-cache-architecture.md`
4. `metadata-runtime/08-security-model.md`
5. `metadata-runtime/09-data-model.md`
6. `metadata-runtime/10-api-contracts.md`
7. `metadata-runtime/11-observability-and-operations.md`
8. `metadata-runtime/12-test-strategy.md`
9. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXX — Review and Approval

---

## 145. Review Questions

1. Is activation clearly separated from publication and promotion?
2. Is activation identity complete?
3. Are scope dimensions governed?
4. Is tenant scope sufficient?
5. Is environment scope explicit?
6. Are effective-time semantics unambiguous?
7. Is lifecycle complete?
8. Are validation layers sufficient?
9. Is conflict detection comprehensive?
10. Is precedence deterministic?
11. Are rollout groups safe?
12. Are locale and jurisdiction policies clear?
13. Are overlays immutable?
14. Is approval binding complete?
15. Is scheduling safe?
16. Is rollback append-only?
17. Are suspension and revocation responses sufficient?
18. Are APIs, events, and persistence complete?
19. Are testing and fitness functions enforceable?
20. Is the next document sequence correct?

---

## 146. Approval Criteria

This document may move from `Draft` to `Review` when:

- activation definition;
- identity;
- scope;
- dimensions;
- tenancy;
- environment;
- effective dating;
- lifecycle;
- validation;
- conflicts;
- precedence;
- rollout;
- locale;
- jurisdiction;
- overlays;
- approval;
- scheduling;
- rollback;
- suspension;
- revocation;
- persistence;
- APIs;
- events;
- security;
- observability;
- testing;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Activation Architect approves;
- Metadata Runtime Platform Architect approves;
- Security Architect approves;
- Data Architect approves;
- Tenant Management Owner approves;
- Runtime Provider Owners approve;
- Operations Architect approves;
- Quality Architect approves;
- activation-policy ownership is assigned;
- initial resolution dimensions are approved;
- production approval policy is approved;
- required activation-model ADRs are accepted.

---

## 147. References

### 147.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- Product Studio and platform documents listed in Section 2;
- future Metadata Runtime documents listed in Section 144.

### 147.2 External References

- Effective-dating patterns
- OpenAPI Specification
- JSON Schema
- PostgreSQL
- Apache Kafka
- OpenTelemetry
- Temporal durable-execution principles
- Docker
- Testcontainers
