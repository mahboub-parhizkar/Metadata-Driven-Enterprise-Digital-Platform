# Metadata Runtime Resolution Engine
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-RES-005  
Owner: Metadata Resolution Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the architecture and behavior of the Metadata Runtime Resolution Engine within the Metadata-Driven Enterprise Digital Platform.

The Resolution Engine is the production capability responsible for selecting the exact immutable metadata package that applies to a runtime request.

It evaluates trusted runtime context against approved activation records and package eligibility.

The engine shall resolve metadata deterministically by considering approved dimensions such as:

- tenant;
- environment;
- artifact type;
- artifact key;
- business-effective time;
- product family;
- business line;
- jurisdiction;
- channel;
- locale;
- rollout group;
- customer segment;
- feature entitlement;
- overlay set;
- provider compatibility.

The Resolution Engine shall never:

- read Product Studio drafts;
- infer an unbounded latest version;
- bypass activation;
- ignore tenant scope;
- select a revoked package;
- resolve an incompatible runtime provider;
- silently choose among ambiguous candidates;
- mutate domain state;
- execute domain invariants;
- treat cache as authoritative.

This document defines:

- resolution responsibilities;
- request context;
- context normalization;
- authorization;
- resolution keys;
- candidate discovery;
- eligibility filtering;
- deterministic precedence;
- ambiguity detection;
- fallback behavior;
- overlay resolution;
- runtime-provider validation;
- historical resolution;
- resolution evidence;
- cache interaction;
- package delivery handoff;
- security;
- observability;
- failure handling;
- REST APIs;
- events;
- persistence;
- testing;
- governance.

The engine is domain-neutral and supports insurance-first runtime use cases.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)

It depends on Product Studio documents governing:

- immutable publication;
- package generation;
- tenant security;
- API contracts;
- runtime-provider compatibility;
- preview and simulation.

It is governed by platform principles for:

- design-time and runtime separation;
- tenancy;
- security;
- data ownership;
- integration;
- cloud-native operation;
- observability;
- disaster recovery;
- governance.

---

## 3. Audience

Primary readers include:

- Metadata Resolution Architects;
- Metadata Runtime architects;
- backend engineers;
- runtime-provider owners;
- insurance-core architects;
- security architects;
- data architects;
- QA engineers;
- operations engineers;
- release engineers;
- tenant-governance teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- resolution request model;
- trusted context;
- normalization;
- authorization;
- resolution keys;
- candidate discovery;
- filtering;
- precedence;
- ambiguity;
- fallback;
- overlays;
- provider compatibility;
- package eligibility;
- historical resolution;
- evidence;
- cache interaction;
- package-delivery handoff;
- APIs;
- events;
- security;
- observability;
- resilience;
- testing;
- governance.

### 4.2 Out of Scope

- complete cache implementation;
- final package-delivery mechanism;
- exact database DDL;
- full activation administration implementation;
- full provider implementation;
- detailed Product Studio publication flow;
- exact production performance thresholds;
- final regional deployment topology.

---

## 5. Resolution Objectives

The Resolution Engine shall:

1. Resolve one exact package for one trusted runtime context.
2. Preserve deterministic behavior.
3. Enforce tenant isolation.
4. Respect package and activation lifecycle.
5. Enforce effective dating.
6. Apply only registered dimensions.
7. fail closed under ambiguity.
8. support controlled fallback.
9. verify provider compatibility.
10. preserve overlay lineage.
11. expose explainable evidence.
12. support historical interpretation.
13. scale independently from administration.
14. continue through cache failure.
15. remain independent from Product Studio.
16. avoid domain ownership leakage.
17. support future domains without kernel changes.

---

# Part I — Resolution Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| One Context, One Result | A valid request resolves to one exact package or a controlled failure |
| Activation Is Authoritative | Package existence does not imply eligibility |
| Context Is Trusted | Tenant and service authority are validated server-side |
| Dimensions Are Registered | Unknown selection dimensions are rejected or ignored only by explicit policy |
| Selection Is Deterministic | Precedence and tie-breaking are versioned |
| Ambiguity Fails Closed | Equal candidates never resolve silently |
| Package Status Is Enforced | Revoked, suspended, or unavailable packages cannot resolve |
| Provider Compatibility Is Enforced | Unsupported packages are rejected |
| Cache Is Derived | Cache improves latency but never owns truth |
| History Is Reproducible | Past effective context can resolve or reference exact prior package |
| Evidence Is Built In | Selection reason and policy version are returned or recorded |
| Fallback Is Explicit | Default behavior must be governed |
| Tenant Isolation Is End-to-End | Request, query, cache, result, event, and logs preserve tenant scope |
| Product Studio Is External | Runtime never reads drafts, comments, or mutable editor state |
| Domain Services Remain Owners | Resolution does not validate or persist domain transactions |

---

# Part II — Resolution Responsibilities

---

## 7. Primary Responsibilities

The Resolution Engine owns:

- request validation;
- trusted-context extraction;
- dimension normalization;
- tenant and artifact authorization;
- resolution-key construction;
- cache lookup;
- activation candidate discovery;
- eligibility filtering;
- precedence evaluation;
- ambiguity detection;
- package lifecycle verification;
- overlay-set resolution;
- provider-compatibility verification;
- resolution evidence;
- cache population;
- response construction.

---

## 8. Non-Responsibilities

The Resolution Engine does not own:

- package publication;
- package-content mutation;
- activation approval;
- package promotion;
- runtime-provider execution;
- domain invariants;
- domain persistence;
- domain events;
- business-person identity;
- secret values;
- Product Studio authoring.

---

## 9. Logical Collaboration

```mermaid
flowchart LR
    Client["Runtime Client"]
    Gateway["API Gateway"]
    Resolver["Resolution Engine"]
    Cache["Resolution Cache"]
    Activation["Activation Registry"]
    Package["Package Registry"]
    Compatibility["Provider Compatibility"]
    Overlay["Overlay Composer"]
    Delivery["Package Delivery"]
    Audit["Audit and Telemetry"]

    Client --> Gateway
    Gateway --> Resolver
    Resolver --> Cache
    Resolver --> Activation
    Resolver --> Package
    Resolver --> Compatibility
    Resolver --> Overlay
    Resolver --> Delivery
    Resolver --> Audit
```

---

# Part III — Resolution Request Model

---

## 10. Resolution Request

A resolution request may include:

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
productFamily
businessLine
featureEntitlements
requestAttributes
historicalMode
requestedProviderId
```

Not all dimensions apply to every artifact type.

---

## 11. Mandatory Request Fields

The minimum normal request should include:

- tenant;
- environment;
- artifact identity;
- effective time.

Service identity and authorization are derived from authentication.

---

## 12. Artifact Identity

Artifact lookup may use:

- artifact ID;
- artifact key plus namespace;
- product ID plus artifact role;
- package ID for direct authorized retrieval.

Direct package lookup is distinct from contextual resolution.

---

## 13. Effective Time

The request should use a trusted business-effective timestamp.

For current behavior, the server may supply current time.

For historical or future business operations, the caller may provide time only when authorized.

---

## 14. Optional Dimensions

Optional dimensions shall be:

- registered for the artifact type;
- normalized;
- documented;
- included in cache-key design;
- covered by conflict policy;
- covered by tests.

---

## 15. Request Attribute Restrictions

Arbitrary free-form attributes shall not influence package selection unless mapped to a registered dimension.

This prevents hidden policy and uncontrolled cache growth.

---

# Part IV — Trusted Context

---

## 16. Context Sources

Trusted context may come from:

- authenticated service identity;
- API Gateway;
- Tenant Management;
- domain-owned request;
- Identity Platform;
- approved rollout-assignment service;
- approved entitlement service.

---

## 17. Client Input versus Authority

A client may request:

- tenant;
- artifact;
- effective time;
- channel;
- locale.

The backend shall verify that the client is authorized for those values.

---

## 18. Service Identity

Each runtime client should have a registered service identity declaring:

- allowed tenants or tenant mode;
- allowed artifact types;
- allowed environments;
- package-delivery permissions;
- provider identity;
- rate profile.

---

## 19. Tenant Validation

Tenant validation shall confirm:

- tenant exists;
- tenant is active;
- service identity may access tenant;
- tenant isolation tier is supported;
- required entitlement exists;
- requested package scope is compatible.

---

## 20. Historical Access

Historical resolution may require stronger permission because it may reveal:

- prior product versions;
- discontinued rules;
- prior pricing logic;
- prior regulatory wording;
- archived tenant configurations.

---

# Part V — Context Normalization

---

## 21. Normalization Purpose

Normalization converts equivalent request values into one canonical representation.

It prevents:

- cache fragmentation;
- inconsistent precedence;
- duplicate activations;
- ambiguous locale handling;
- timezone mistakes.

---

## 22. Normalization Rules

Normalization should cover:

- tenant ID format;
- environment name;
- artifact type;
- artifact namespace and key;
- locale case and separator;
- jurisdiction code;
- channel ID;
- rollout group;
- customer segment;
- effective timestamp;
- timezone;
- entitlement keys.

---

## 23. Locale Normalization

Examples:

```text
en-ca -> en-CA
FR_ca -> fr-CA
```

Locale fallback remains separate from normalization.

---

## 24. Time Normalization

Effective time should be converted to:

- UTC instant;
- preserved business timezone where policy needs local-date interpretation;
- normalized precision.

---

## 25. Empty and Wildcard Handling

Empty values shall not automatically become wildcards.

Wildcard semantics are defined only in activation policy.

---

## 26. Normalized Context Object

A normalized context may include:

```text
normalizedTenantId
normalizedEnvironment
normalizedArtifactType
normalizedArtifactKey
effectiveInstant
businessTimezone
normalizedChannel
normalizedLocale
normalizedJurisdiction
normalizedRolloutGroup
normalizedCustomerSegment
entitlementGeneration
contextPolicyVersion
```

---

# Part VI — Resolution Key

---

## 27. Resolution Key Purpose

The resolution key represents all normalized dimensions that can influence package selection.

It is used for:

- cache lookup;
- diagnostics;
- metrics;
- deduplication;
- deterministic evidence.

---

## 28. Key Composition

A key should include:

```text
tenantId
environment
artifactType
artifactKey
effectiveTimeGeneration
channel
locale
jurisdiction
rolloutGroup
customerSegment
productFamily
businessLine
entitlementGeneration
activationGeneration
providerCompatibilityGeneration
resolutionPolicyVersion
```

---

## 29. Effective-Time Generation

Using the raw timestamp in every key may reduce cache efficiency.

An activation-generation model may identify intervals during which the same activation set applies.

The cache architecture document shall define the final strategy.

---

## 30. Key Canonicalization

Key serialization shall be:

- deterministic;
- versioned;
- collision-resistant;
- bounded;
- non-secret.

---

## 31. Key Privacy

The key should avoid raw personal or sensitive business values.

Customer IDs should not become resolution dimensions unless explicitly approved.

---

# Part VII — Candidate Discovery

---

## 32. Candidate Discovery Mission

Candidate discovery retrieves all activation records that could match the normalized context.

It shall minimize database work without excluding valid candidates.

---

## 33. Candidate Query

A candidate query may filter by:

- tenant or baseline scope;
- environment;
- artifact type;
- artifact key;
- effective interval;
- lifecycle status;
- channel exact or wildcard;
- locale exact or wildcard;
- jurisdiction exact, parent, or wildcard;
- rollout group exact or wildcard;
- customer segment exact or wildcard.

---

## 34. Eligible Activation States

Normally eligible states include:

- ACTIVE;
- approved SCHEDULED records whose effective time has arrived and whose interval is valid;
- explicit baseline states allowed by policy.

Ineligible states include:

- REQUESTED;
- VALIDATING;
- AWAITING_APPROVAL;
- CANCELLED;
- FAILED;
- REVOKED;
- ENDED outside interval;
- SUPERSEDED where no historical request applies.

---

## 35. Time Interval Query

Candidate discovery shall apply the documented interval semantics:

```text
effectiveFrom <= effectiveAt
AND
(effectiveTo IS NULL OR effectiveAt < effectiveTo)
```

---

## 36. Baseline Candidates

Candidate discovery may include:

- exact tenant;
- tenant group;
- domain baseline;
- platform baseline.

The resolver shall not assume a baseline exists.

---

## 37. Candidate Bound

A policy-defined maximum candidate count should protect the resolver.

Excessive candidates may indicate configuration error and should trigger controlled failure and alert.

---

# Part VIII — Eligibility Filtering

---

## 38. Filtering Stages

Candidate activations are filtered by:

1. tenant eligibility;
2. environment;
3. artifact identity;
4. effective interval;
5. lifecycle;
6. package state;
7. promotion state;
8. entitlement;
9. channel;
10. locale;
11. jurisdiction;
12. rollout group;
13. customer segment;
14. overlay compatibility;
15. provider compatibility.

---

## 39. Package State Filter

The package shall be:

- registered;
- verified;
- promoted to environment;
- available;
- not suspended;
- not revoked;
- retrievable according to policy.

---

## 40. Entitlement Filter

The tenant must be entitled to:

- package type;
- product family;
- runtime provider;
- channel;
- locale;
- optional feature.

---

## 41. Locale Filter

Locale filtering may consider:

- exact locale;
- language fallback;
- tenant default;
- package default;
- explicit wildcard.

The fallback chain must be versioned.

---

## 42. Jurisdiction Filter

Jurisdiction may use:

- exact region;
- parent region;
- domain baseline;
- explicit wildcard.

Hierarchy shall come from a governed reference source.

---

## 43. Rollout Filter

The context rollout group must match the activation group.

Percentage rollout assignment occurs outside or through a governed deterministic assignment helper.

---

# Part IX — Deterministic Selection

---

## 44. Selection Mission

Selection chooses one package from the eligible candidate set.

It shall be deterministic and explainable.

---

## 45. Selection Inputs

Selection uses:

- normalized context;
- eligible activations;
- precedence-policy version;
- specificity scores or ordered comparison;
- explicit priority where allowed;
- stable final tie-breaking rule.

---

## 46. Recommended Selection Sequence

A representative sequence is:

1. exact tenant over tenant group;
2. tenant group over domain baseline;
3. domain baseline over platform baseline;
4. exact artifact key over broader artifact role;
5. exact jurisdiction over parent or wildcard;
6. exact channel over wildcard;
7. exact locale over language or wildcard;
8. exact rollout group over wildcard;
9. exact customer segment over wildcard;
10. explicit approved priority;
11. stable activation identifier only where policy permits.

---

## 47. Specificity Model

A specificity model may assign ordered ranks rather than a simple numeric score.

Ordered ranks are easier to explain and reduce accidental equality.

---

## 48. Priority Use

Priority shall be:

- optional;
- constrained;
- documented;
- bounded;
- ignored when package is ineligible;
- unable to bypass tenant or security rules.

---

## 49. Final Tie-Breaker

A final tie-breaker shall not conceal invalid configuration.

Where two candidates are semantically equal, the engine should normally return ambiguity.

A stable ID tie-breaker is acceptable only for cases explicitly declared equivalent.

---

## 50. Selection Result

The selected activation yields:

- package ID;
- activation ID;
- overlay set;
- provider binding;
- policy version;
- reason;
- effective interval.

---

# Part X — Ambiguity Detection

---

## 51. Ambiguity Definition

Ambiguity exists when multiple eligible candidates remain equally preferred under the active policy.

---

## 52. Ambiguity Causes

Common causes include:

- overlapping equal-priority tenant activations;
- duplicate channel-specific activations;
- conflicting locale fallbacks;
- overlapping tenant-group membership;
- wildcard combinations;
- inconsistent jurisdiction hierarchy;
- rollout-group overlap;
- duplicated artifact aliases.

---

## 53. Ambiguity Response

The engine shall:

1. fail closed;
2. return a controlled error;
3. record correlation;
4. emit telemetry;
5. optionally publish an operational event;
6. expose privileged support evidence;
7. avoid cache population.

---

## 54. Ambiguity Error

Representative error:

```text
RESOLUTION_AMBIGUOUS
```

The public response should not expose unauthorized package details.

---

## 55. Ambiguity Prevention

Activation administration should prevent most ambiguity before activation.

The Resolution Engine remains the final safety boundary.

---

# Part XI — Fallback Behavior

---

## 56. Fallback Principles

Fallback shall be:

- explicit;
- versioned;
- tenant-safe;
- observable;
- bounded;
- unable to select revoked or incompatible packages.

---

## 57. Possible Fallbacks

Policy may allow:

- tenant default activation;
- domain baseline;
- platform baseline;
- default locale;
- prior approved package;
- controlled no-result response.

---

## 58. Prohibited Fallbacks

Prohibited fallback includes:

- latest registered package;
- latest published package;
- any package with matching artifact type;
- another tenant’s package;
- unpromoted package;
- revoked package;
- incompatible package.

---

## 59. Fallback Evidence

The resolution result shall indicate:

- fallback used;
- fallback level;
- reason;
- policy version;
- original requested dimensions.

---

## 60. Controlled Unavailability

For high-risk behavior, returning no package may be safer than fallback.

Examples:

- underwriting decision;
- payment rule;
- regulatory notice;
- domain-critical workflow.

---

# Part XII — Overlay Resolution

---

## 61. Overlay Responsibility

The Resolution Engine resolves the approved overlay set associated with the selected activation.

It does not author or mutate overlays.

---

## 62. Overlay Strategies

The engine may return:

- precomposed package;
- baseline plus immutable overlay set;
- final composed-content reference.

---

## 63. Overlay Checks

The engine shall verify:

- overlay set exists;
- tenant matches;
- baseline package matches;
- overlays are promoted;
- overlays are not revoked;
- composition policy is supported;
- protected-path evidence passed;
- final provider compatibility passed.

---

## 64. Overlay Evidence

Resolution evidence should include:

```text
baselinePackageId
overlaySetId
overlayPackageIds
compositionPolicyVersion
composedHash
```

---

## 65. Overlay Failure

If overlay validation fails, the engine shall fail closed unless an explicit baseline fallback policy exists.

---

# Part XIII — Provider Compatibility

---

## 66. Compatibility Responsibility

The engine confirms that required runtime providers are eligible to execute the selected package in the target context.

---

## 67. Compatibility Inputs

Compatibility uses:

- package provider requirements;
- environment provider inventory;
- provider versions;
- provider capabilities;
- tenant isolation mode;
- package schema versions;
- component versions;
- provider status.

---

## 68. Requested Provider

A runtime client may request a specific provider only when:

- the client is registered as that provider;
- package requirements allow it;
- environment policy allows it;
- compatibility passes.

---

## 69. Provider Binding Result

The result may include:

```text
providerId
providerVersion
contractVersion
bindingReason
compatibilityEvidenceId
```

---

## 70. Provider Incompatibility

Incompatibility produces a controlled failure:

```text
PROVIDER_INCOMPATIBLE
```

It shall not trigger arbitrary fallback to another provider unless certified fallback is declared.

---

# Part XIV — Package Eligibility and Delivery Handoff

---

## 71. Final Package Check

Before returning a resolution, verify:

- package record exists;
- package lifecycle allows resolution;
- target environment promotion exists;
- object reference exists;
- integrity state is valid;
- tenant scope matches;
- retention state permits access.

---

## 72. Delivery Handoff

The resolver may return:

- package metadata;
- package-delivery token;
- signed retrieval reference;
- provider-local cache reference;
- preloaded-package confirmation.

---

## 73. Separation from Delivery

Resolution chooses the package.

Package Delivery authorizes and transfers package bytes.

This separation supports independent scaling and security.

---

# Part XV — Historical Resolution

---

## 74. Historical Modes

Historical resolution may operate in:

1. Direct Evidence Mode;
2. Reconstructed Context Mode.

---

## 75. Direct Evidence Mode

The caller provides persisted:

- package ID;
- package hash;
- activation ID.

Metadata Runtime verifies that evidence and retrieves historical metadata.

This is preferred.

---

## 76. Reconstructed Context Mode

The caller provides:

- tenant;
- artifact;
- historical effective time;
- relevant dimensions.

The engine evaluates historical activation records using the policy version effective at that time where available.

---

## 77. Policy Version for History

Historical reconstruction should use:

- recorded activation-policy version;
- recorded resolution-policy version;
- preserved dimension semantics.

Using only the current policy may produce incorrect history.

---

## 78. Historical Confidence

A reconstructed result may include:

- EXACT;
- RECONSTRUCTED_HIGH_CONFIDENCE;
- RECONSTRUCTED_WITH_GAPS;
- UNRESOLVABLE.

---

## 79. Historical Result

A historical result should identify:

- package ID;
- package version;
- package hash;
- activation ID;
- effective interval;
- policy version;
- reconstruction mode;
- confidence;
- evidence references.

---

# Part XVI — Resolution Evidence

---

## 80. Evidence Purpose

Resolution evidence supports:

- audit;
- support;
- incident response;
- domain persistence;
- decision explanation;
- compliance;
- debugging.

---

## 81. Standard Evidence

A standard result should include:

```text
resolutionId
tenantId
environment
artifactType
artifactKey
effectiveAt
activationId
packageId
packageVersion
packageHash
overlaySetId
providerBindings
resolutionPolicyVersion
resolutionReason
fallbackUsed
cacheStatus
correlationId
resolvedAt
```

---

## 82. Privileged Evidence

Privileged support evidence may include:

- candidate activation IDs;
- rejected candidates;
- rejection reasons;
- specificity comparison;
- entitlement checks;
- package-lifecycle checks;
- provider-compatibility details.

---

## 83. Evidence Persistence

Not every resolution requires permanent persistence.

High-value domain operations should persist package evidence in the owning domain record or event.

Metadata Runtime may retain sampled or policy-required evidence.

---

## 84. Evidence Privacy

Evidence shall avoid:

- personal data;
- raw tokens;
- secret values;
- unnecessary business payloads.

---

# Part XVII — Cache Interaction

---

## 85. Cache Lookup

Cache lookup occurs after:

- authentication;
- tenant authorization;
- context normalization;
- resolution-key construction.

---

## 86. Cached Result Validation

A cached result should include generations for:

- activation state;
- package registry;
- provider compatibility;
- tenant entitlement;
- overlay set;
- resolution policy.

---

## 87. Cache Hit

On a valid cache hit, the engine may still perform lightweight checks for:

- package revocation generation;
- provider status generation;
- tenant status generation.

---

## 88. Cache Miss

On a miss, the engine performs authoritative resolution and stores the safe result.

---

## 89. Cache Bypass

Bypass may be used for:

- privileged diagnostics;
- suspected stale cache;
- historical reconstruction;
- incident response;
- test mode.

Cache bypass requires permission or internal policy.

---

## 90. Cache Failure

Cache failure shall not change selection correctness.

The engine falls back to authoritative stores and emits degraded-state telemetry.

---

# Part XVIII — Security Architecture

---

## 91. Authentication

Resolution clients authenticate using approved service identities.

Interactive support users authenticate through Identity Platform.

---

## 92. Authorization

Authorization checks:

- service identity;
- tenant;
- environment;
- artifact type;
- package delivery entitlement;
- provider registration;
- historical access;
- support scope.

---

## 93. Least Privilege

A Form Runtime may resolve Form packages.

It should not automatically resolve:

- underwriting decision packages;
- mapping packages;
- restricted document packages.

---

## 94. Tenant Isolation

Tenant isolation applies to:

- request validation;
- activation query;
- package lookup;
- cache key;
- overlay set;
- evidence;
- logs;
- metrics;
- package delivery.

---

## 95. Abuse Controls

The engine should enforce:

- request-rate limits;
- bounded candidate counts;
- bounded dimensions;
- bounded historical range;
- payload-size limits;
- service-specific quotas;
- anti-enumeration behavior.

---

## 96. Support Access

Support inspection shall be:

- tenant-scoped;
- reason-bound;
- time-limited;
- read-only where possible;
- audited.

---

# Part XIX — Failure Handling

---

## 97. Failure Categories

Representative failures include:

- invalid request;
- unauthorized tenant;
- no activation;
- ambiguous activation;
- package unavailable;
- package revoked;
- provider incompatible;
- overlay incompatible;
- cache unavailable;
- database unavailable;
- object store unavailable;
- entitlement unavailable.

---

## 98. Controlled Error Codes

Representative codes:

```text
RESOLUTION_CONTEXT_INVALID
RESOLUTION_TENANT_UNAUTHORIZED
RESOLUTION_NO_ACTIVATION
RESOLUTION_AMBIGUOUS
RESOLUTION_PACKAGE_UNAVAILABLE
RESOLUTION_PACKAGE_REVOKED
RESOLUTION_PROVIDER_INCOMPATIBLE
RESOLUTION_OVERLAY_INCOMPATIBLE
RESOLUTION_DEPENDENCY_UNAVAILABLE
RESOLUTION_HISTORICAL_UNRESOLVABLE
```

---

## 99. Retryability

Errors should declare whether retry may help.

Examples:

- cache unavailable: retryable but authoritative fallback should normally occur;
- database unavailable: retryable according to resilience policy;
- ambiguity: not retryable until configuration changes;
- package revoked: not retryable;
- provider temporarily unavailable: resolution may succeed but execution may fail separately.

---

## 100. Resilience4j Use

Resilience4j may provide:

- bounded retry;
- timeout;
- circuit breaker;
- bulkhead;
- rate limiter.

Policies shall differ by dependency.

---

## 101. Fail Closed

The engine shall fail closed for:

- ambiguity;
- tenant mismatch;
- package integrity uncertainty;
- provider incompatibility;
- overlay mismatch;
- revoked package;
- unknown required policy.

---

# Part XX — REST API

---

## 102. Resolution Endpoint

Representative operation:

```text
POST /api/metadata-runtime/v1/resolutions
```

---

## 103. Request Example

```json
{
  "tenantId": "ten_001",
  "environment": "production",
  "artifactType": "FORM",
  "artifactKey": "motor-proposal",
  "effectiveAt": "2026-09-01T10:00:00Z",
  "channel": "broker-portal",
  "locale": "en-CA",
  "jurisdiction": "CA-BC",
  "rolloutGroup": "pilot"
}
```

---

## 104. Response Example

```json
{
  "resolutionId": "res_123",
  "activationId": "act_456",
  "packageId": "pkg_789",
  "packageVersion": "2.0.0",
  "packageHash": "sha256:...",
  "artifactType": "FORM",
  "artifactKey": "motor-proposal",
  "effectiveAt": "2026-09-01T10:00:00Z",
  "providerBindings": [
    {
      "providerId": "form-runtime",
      "providerVersion": "1.4.0"
    }
  ],
  "resolutionPolicyVersion": "1.0.0",
  "fallbackUsed": false,
  "cacheStatus": "MISS",
  "correlationId": "corr_100"
}
```

---

## 105. Historical Endpoint

Representative operation:

```text
POST /api/metadata-runtime/v1/historical-resolutions
```

---

## 106. Explain Endpoint

Privileged support operation:

```text
GET /api/metadata-runtime/v1/resolutions/{resolutionId}/explanation
```

---

## 107. Direct Verification Endpoint

A provider may verify persisted evidence:

```text
POST /api/metadata-runtime/v1/package-evidence-verifications
```

---

## 108. API Behavior

The API shall support:

- OpenAPI documentation;
- standard Problem Details errors;
- correlation;
- service authentication;
- tenant authorization;
- bounded payloads;
- rate control;
- idempotent read semantics.

---

# Part XXI — Events

---

## 109. Resolution Events

High-volume successful resolutions may be represented primarily through telemetry rather than durable business events.

Operational events may include:

- ResolutionAmbiguous;
- ResolutionNoActivation;
- ResolutionPackageUnavailable;
- ResolutionPackageRevoked;
- ResolutionProviderIncompatible;
- ResolutionPolicyChanged;
- HistoricalResolutionFailed.

---

## 110. Event Publication Threshold

Publishing an event for every successful resolution may create unnecessary volume.

The architecture should use:

- metrics and traces for ordinary success;
- sampled logs;
- durable events for exceptional or governance-relevant conditions.

---

## 111. Event Envelope

```text
eventId
eventType
eventVersion
occurredAt
tenantId
artifactType
artifactKey
activationId
packageId
environment
correlationId
reasonCode
```

---

# Part XXII — Persistence

---

## 112. Authoritative State

The Resolution Engine owns little authoritative mutable state.

Authoritative state remains in:

- Activation Registry;
- Package Registry;
- Provider Compatibility Registry;
- Tenant Management.

---

## 113. Optional Resolution Record

A resolution record may be retained for:

- regulated decisions;
- incident evidence;
- support;
- sampled analysis.

Suggested fields:

```text
resolution_id
tenant_id
environment
artifact_type
artifact_key
effective_at
activation_id
package_id
package_hash
overlay_set_id
provider_binding_hash
policy_version
fallback_used
cache_status
resolved_at
correlation_id
retention_class
```

---

## 114. Resolution Policy Registry

A policy registry should store:

- policy ID;
- policy version;
- supported dimensions;
- precedence;
- fallback;
- ambiguity behavior;
- effective dates;
- status.

---

## 115. No Hidden State

Selection behavior shall not depend on unversioned in-memory configuration.

---

# Part XXIII — Observability

---

## 116. Metrics

Monitor:

- resolution request rate;
- resolution success;
- resolution latency;
- cache hit rate;
- no-activation rate;
- ambiguity rate;
- provider incompatibility;
- overlay incompatibility;
- fallback rate;
- historical-resolution rate;
- candidate count;
- database latency;
- cache latency;
- package-lookup latency;
- policy-version distribution.

---

## 117. Traces

A resolution trace should contain spans for:

- authentication;
- tenant authorization;
- normalization;
- key creation;
- cache lookup;
- candidate query;
- filtering;
- precedence;
- package verification;
- provider compatibility;
- overlay resolution;
- response construction.

---

## 118. Logs

Structured logs may include:

- resolution ID;
- tenant;
- artifact;
- activation;
- package;
- environment;
- policy version;
- fallback;
- cache status;
- correlation;
- error code.

---

## 119. Dashboards

Dashboards should show:

- latency by cache status;
- failures by reason;
- ambiguity by tenant;
- no-activation by artifact;
- provider incompatibility;
- fallback use;
- historical-resolution health;
- dependency health;
- candidate-count anomalies.

---

## 120. SLO Direction

Service objectives should distinguish:

- cache-hit resolution;
- cache-miss resolution;
- historical resolution;
- support explanation;
- package-delivery handoff.

---

# Part XXIV — Performance and Scalability

---

## 121. Scalability Model

The engine should be stateless and horizontally scalable.

Shared state remains in:

- PostgreSQL;
- Redis;
- registries;
- object storage.

---

## 122. Read Optimization

Read optimization may include:

- tenant-scoped indexes;
- active-activation projections;
- interval indexes;
- provider-compatibility cache;
- local package-metadata cache;
- precomputed specificity fields.

---

## 123. Candidate Query Efficiency

The database query should reduce candidates before application selection.

However, correctness shall not depend on database-specific ordering.

---

## 124. Bounded Resolution

The engine shall bound:

- candidate count;
- query time;
- provider checks;
- overlay layers;
- explanation size;
- historical search range.

---

## 125. Hot Tenant Isolation

Rate limits and bulkheads should prevent one tenant from exhausting shared resolver capacity.

---

# Part XXV — Testing

---

## 126. Test Categories

- normalization tests;
- authorization tests;
- tenant-isolation tests;
- resolution-key tests;
- candidate-query tests;
- effective-time tests;
- precedence tests;
- ambiguity tests;
- fallback tests;
- locale tests;
- jurisdiction tests;
- rollout tests;
- overlay tests;
- provider-compatibility tests;
- package-lifecycle tests;
- cache tests;
- historical-resolution tests;
- API tests;
- performance tests;
- resilience tests;
- observability tests.

---

## 127. Golden Resolution Scenarios

Maintain scenarios for:

- exact tenant match;
- tenant group;
- domain baseline;
- platform baseline;
- channel override;
- locale override;
- jurisdiction override;
- rollout group;
- customer segment;
- overlay set;
- no activation;
- ambiguity;
- revoked package;
- incompatible provider;
- historical resolution;
- cache hit;
- cache invalidation.

---

## 128. Determinism Tests

Repeated resolution with identical:

- context;
- activation state;
- package registry;
- provider registry;
- policy version;

shall return identical package and evidence.

---

## 129. Boundary-Time Tests

Test:

- exact effective start;
- one instant before start;
- exact effective end;
- one instant before end;
- daylight-saving transition;
- timezone-local midnight;
- future scheduled activation;
- historical ended activation.

---

## 130. Ambiguity Tests

Test:

- equal tenant activations;
- conflicting wildcards;
- overlapping tenant groups;
- duplicate rollout rules;
- equal priority;
- conflicting locale fallback;
- conflicting jurisdiction hierarchy.

---

## 131. Security Tests

Attempt:

- forged tenant;
- unauthorized artifact;
- provider impersonation;
- cross-tenant cache key;
- historical access without permission;
- explanation endpoint enumeration;
- package delivery outside provider scope;
- excessive candidate injection.

---

## 132. Resilience Tests

Inject:

- Redis outage;
- PostgreSQL restart;
- provider registry timeout;
- Tenant Management timeout;
- package registry timeout;
- policy registry unavailable;
- object store unavailable;
- stale cache generation.

---

## 133. Architecture Fitness Functions

Automated controls should verify:

- resolution never reads Product Studio draft stores;
- every request validates tenant and environment;
- every selected package has an eligible activation;
- every selected package is verified and promoted;
- revoked packages never resolve;
- ambiguity fails closed;
- policy version is recorded;
- cache key includes all registered dimensions;
- fallback is explicit;
- overlay lineage is preserved;
- provider compatibility passes;
- historical resolution records confidence;
- successful resolution never mutates domain state.

---

# Part XXVI — Governance

---

## 134. Ownership

Named owners are required for:

- Resolution Engine;
- context model;
- normalization;
- precedence policy;
- fallback policy;
- locale fallback;
- jurisdiction hierarchy;
- rollout assignment;
- provider compatibility;
- historical reconstruction;
- SLOs.

---

## 135. New Dimension Governance

A new resolution dimension requires:

- business need;
- trusted source;
- normalization;
- activation-model support;
- precedence;
- conflict semantics;
- cache-key impact;
- privacy assessment;
- API change;
- persistence change;
- migration;
- tests;
- approval.

---

## 136. Policy Change Governance

A policy change requires:

- version increment;
- impact analysis;
- candidate replay;
- ambiguity analysis;
- cache invalidation;
- regression test;
- rollout plan;
- rollback plan;
- approval.

---

## 137. Explainability Governance

Support explanation shall be:

- accurate;
- versioned;
- permission-controlled;
- non-sensitive;
- correlated to actual selection.

---

# Part XXVII — Risks and Trade-Offs

---

## 138. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| RES-001 | Selection policy is implicit | Non-deterministic behavior | Versioned policy |
| RES-002 | Cache key omits dimension | Wrong package | Registered key schema |
| RES-003 | Candidate query excludes valid baseline | Missing resolution | Golden baseline tests |
| RES-004 | Ambiguity is hidden by database order | Unsafe behavior | Fail closed |
| RES-005 | Historical lookup uses current policy | Incorrect audit result | Preserve policy versions |
| RES-006 | Fallback chooses latest package | Uncontrolled behavior | Explicit fallback only |
| RES-007 | Provider check is skipped on cache hit | Runtime failure | Compatibility generation |
| RES-008 | Tenant-group change leaves stale cache | Cross-tenant error | Entitlement generation |
| RES-009 | Explanation exposes restricted metadata | Data leak | Privileged masked endpoint |
| RES-010 | Arbitrary attributes influence selection | Cache explosion and hidden policy | Registered dimensions only |
| RES-011 | Resolver executes provider logic | Boundary violation | Resolve only |
| RES-012 | High-volume evidence persistence overloads database | Performance degradation | Policy-based persistence |

---

## 139. Trade-Offs

### 139.1 Central Resolution versus Provider-Local Logic

Central resolution ensures consistency.

Provider-local selection may reduce latency but creates policy drift.

Providers may cache results, not reimplement selection.

### 139.2 Rich Context versus Simplicity

Rich context enables targeted behavior.

It increases conflict, privacy, cache, and testing complexity.

### 139.3 Reconstructed History versus Persisted Evidence

Reconstruction is useful.

Persisted package evidence is more reliable for high-value records.

### 139.4 Strong Consistency versus Read Availability

Activation mutation requires strong consistency.

Resolution may use verified caches and projections.

### 139.5 Full Evidence versus Performance

Detailed candidate evidence improves support.

It should be produced selectively or sampled to preserve performance.

---

# Part XXVIII — Decisions Confirmed

---

## 140. Resolution Engine Decisions

This document confirms:

1. Resolution selects one exact immutable package or returns a controlled failure.
2. Activation is authoritative.
3. Tenant, environment, artifact, and effective time are mandatory.
4. Additional dimensions require governance.
5. Context is normalized before selection.
6. Resolution keys are versioned and complete.
7. Candidate discovery and deterministic selection are separate stages.
8. Ambiguity fails closed.
9. Fallback is explicit and cannot use implicit latest.
10. Overlay lineage is preserved.
11. Provider compatibility is enforced.
12. Historical resolution prefers persisted package evidence.
13. Cache is derived.
14. Product Studio is not a runtime dependency.
15. The resolver does not execute domain behavior.

---

# Part XXIX — Follow-On Documents

---

## 141. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/06-runtime-provider-contract.md`
2. `metadata-runtime/07-cache-architecture.md`
3. `metadata-runtime/08-security-model.md`
4. `metadata-runtime/09-data-model.md`
5. `metadata-runtime/10-api-contracts.md`
6. `metadata-runtime/11-observability-and-operations.md`
7. `metadata-runtime/12-test-strategy.md`
8. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXX — Review and Approval

---

## 142. Review Questions

1. Is the Resolution Engine boundary clear?
2. Is the request context complete?
3. Are trusted-context rules sufficient?
4. Is normalization deterministic?
5. Is the resolution key complete?
6. Is candidate discovery safe?
7. Is eligibility filtering complete?
8. Is precedence explainable?
9. Does ambiguity fail closed?
10. Is fallback explicit?
11. Is overlay resolution safe?
12. Is provider compatibility enforced?
13. Is package-delivery separation clear?
14. Is historical resolution sufficient?
15. Is evidence complete?
16. Is cache interaction safe?
17. Are security and failure handling sufficient?
18. Are APIs and observability complete?
19. Are testing and fitness functions enforceable?
20. Is the next document sequence correct?

---

## 143. Approval Criteria

This document may move from `Draft` to `Review` when:

- responsibilities;
- request context;
- trusted context;
- normalization;
- resolution key;
- candidate discovery;
- filtering;
- deterministic selection;
- ambiguity;
- fallback;
- overlays;
- provider compatibility;
- package eligibility;
- delivery handoff;
- history;
- evidence;
- cache interaction;
- security;
- failure handling;
- APIs;
- events;
- persistence;
- observability;
- performance;
- testing;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Resolution Architect approves;
- Metadata Runtime Platform Architect approves;
- Security Architect approves;
- Data Architect approves;
- Runtime Provider Owners approve;
- Tenant Management Owner approves;
- Operations Architect approves;
- Quality Architect approves;
- resolution-policy ownership is assigned;
- initial dimension and precedence policies are approved;
- historical-resolution policy is approved;
- required resolution-engine ADRs are accepted.

---

## 144. References

### 144.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- Product Studio and platform documents referenced in Section 2;
- future Metadata Runtime documents listed in Section 141.

### 144.2 External References

- OpenAPI Specification
- JSON Schema
- PostgreSQL
- Redis
- Apache Kafka
- OpenTelemetry
- Resilience4j
- Effective-dating patterns
- Deterministic routing and policy-selection patterns
- Testcontainers
- Docker
