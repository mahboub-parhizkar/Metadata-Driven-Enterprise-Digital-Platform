# Metadata Runtime Cache Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-CCH-007  
Owner: Metadata Runtime Cache Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the cache architecture for Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

Metadata Runtime must resolve exact immutable metadata packages with low latency while preserving correctness, tenant isolation, integrity, effective dating, provider compatibility, rollback, and historical interpretation.

Caching is therefore a performance and resilience mechanism, not an authority.

The cache architecture shall ensure that:

- authoritative package and activation state remains in owned persistent stores;
- cache loss reduces performance but does not change correctness;
- every cache key includes all dimensions that influence resolution;
- activation, package, provider, overlay, entitlement, and policy changes invalidate affected entries;
- revoked or suspended packages stop resolving according to policy;
- tenant-scoped content never leaks across tenants;
- effective-time boundaries are respected;
- high-volume providers can preload verified immutable packages;
- stale data is used only under explicit, bounded, risk-based policies;
- cache behavior is observable, testable, and recoverable;
- Product Studio remains outside the runtime cache dependency path.

This document defines:

- cache principles;
- cache layers;
- cache ownership;
- resolution-cache keys;
- package metadata caching;
- package-content caching;
- provider-local caching;
- activation generations;
- provider-compatibility generations;
- tenant-entitlement generations;
- overlay generations;
- invalidation;
- expiry;
- preloading;
- cache stampede protection;
- negative caching;
- stale-data policies;
- tenant isolation;
- security;
- failure handling;
- observability;
- deployment;
- APIs;
- events;
- persistence;
- testing;
- governance.

The architecture is domain-neutral and supports insurance-first runtime use cases.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- [`06-runtime-provider-contract.md`](./06-runtime-provider-contract.md)

It depends on Product Studio documents governing immutable publication, package construction, activation requests, runtime-provider registration, tenant security, observability, and testing.

It is governed by platform principles for design-time and runtime separation, tenancy, security, data ownership, cloud-native operation, resilience, observability, disaster recovery, and governance.

---

## 3. Audience

Primary readers include:

- Metadata Runtime Cache Architects;
- Metadata Runtime architects;
- backend engineers;
- runtime-provider owners;
- operations engineers;
- data architects;
- security architects;
- performance engineers;
- QA engineers;
- release engineers;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- cache principles;
- cache hierarchy;
- key design;
- cache record models;
- tenant isolation;
- generation-based invalidation;
- event-driven invalidation;
- time-based expiry;
- package metadata cache;
- package-content cache;
- provider-local cache;
- negative cache;
- preload;
- stampede protection;
- stale-data policy;
- failure handling;
- Redis use;
- local memory use;
- security;
- observability;
- deployment;
- APIs;
- events;
- testing;
- governance.

### 4.2 Out of Scope

- final Redis product selection;
- exact Redis cluster topology;
- exact memory sizing;
- final low-level serialization library;
- complete package-delivery implementation;
- complete database DDL;
- exact production service-level targets;
- full regional failover topology;
- detailed CDN design.

---

## 5. Cache Architecture Objectives

The cache architecture shall:

1. Reduce runtime resolution latency.
2. Reduce load on authoritative stores.
3. Preserve deterministic package selection.
4. Preserve tenant isolation.
5. Invalidate affected entries after authoritative change.
6. Respect effective-date boundaries.
7. Prevent revoked packages from remaining eligible.
8. Support provider-local verified package reuse.
9. Support scheduled activation preloading.
10. Survive cache loss without data loss.
11. Avoid stampedes after invalidation.
12. Expose cache status and generations.
13. Support safe incident response.
14. Remain testable and observable.
15. Support modular initial deployment.
16. Preserve future scale-out.
17. Remain independent from Product Studio.

---

# Part I — Cache Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| Cache Is Derived | Cache is rebuilt from authoritative package, activation, provider, and tenant state |
| Correctness Before Speed | A fast wrong package is unacceptable |
| Keys Are Complete | Every resolution dimension that affects selection appears in the key or generation |
| Tenant Is Part of Identity | Tenant scope is never an optional cache-key detail |
| Immutable Content Is Favored | Immutable packages are ideal for long-lived content caching |
| Eligibility Is Mutable | Activation, revocation, entitlement, and provider state require invalidation |
| Effective Time Is Bounded | Cache entries cannot outlive the next known eligibility boundary |
| Revocation Fails Closed | Revoked package use is stopped according to emergency policy |
| Local and Shared Caches Differ | In-process speed and shared consistency have separate roles |
| Events Accelerate Invalidation | Events are used, but generation checks protect against missed events |
| Stampedes Are Controlled | Rebuild traffic is coalesced and bounded |
| Negative Cache Is Conservative | Missing results are cached briefly and invalidated aggressively |
| Stale Use Is Explicit | Stale data is allowed only through approved risk-class policy |
| Cache State Is Observable | Hit, miss, age, generation, invalidation, and fallback are measured |
| Cache Failure Is Recoverable | Redis or local cache loss shall not destroy authoritative state |

---

## 7. Cache Authority Model

Authoritative state remains in:

- Package Registry;
- Activation Registry;
- Provider Compatibility Registry;
- Tenant Management;
- Overlay Registry;
- Package Object Store.

Derived cache state may exist in:

- in-process memory;
- Redis;
- runtime-provider local storage;
- package preload storage;
- edge or delivery cache where approved.

---

## 8. Cache versus Projection

A cache accelerates repeated access.

A projection restructures authoritative data for optimized reads.

Metadata Runtime may use both.

Examples:

- Redis resolution cache;
- relational active-activation projection;
- provider-local package cache.

A projection may have stronger persistence and rebuild semantics than a transient cache, but it remains derived.

---

# Part II — Cache Hierarchy

---

## 9. Logical Cache Layers

The cache hierarchy may contain:

1. L0 Request-Scoped Cache;
2. L1 In-Process Cache;
3. L2 Shared Redis Cache;
4. L3 Package Metadata Cache;
5. L4 Provider-Local Package Cache;
6. L5 Package Delivery Cache;
7. Optional Edge Static-Asset Cache.

```mermaid
flowchart LR
    Client["Runtime Client"]
    Resolver["Resolution Engine"]
    L0["L0 Request Cache"]
    L1["L1 In-Process Cache"]
    L2["L2 Redis Resolution Cache"]
    Registry["Authoritative Registries"]
    Delivery["Package Delivery"]
    Provider["Runtime Provider"]
    ProviderCache["Provider-Local Package Cache"]
    Store["Immutable Package Store"]

    Client --> Resolver
    Resolver --> L0
    L0 --> L1
    L1 --> L2
    L2 --> Registry
    Resolver --> Delivery
    Delivery --> Store
    Provider --> ProviderCache
    ProviderCache --> Delivery
```

---

## 10. L0 Request-Scoped Cache

L0 avoids repeated lookups within one request or transaction.

It may cache:

- normalized context;
- tenant authorization;
- provider compatibility result;
- package metadata;
- resolution result.

L0 ends with the request.

---

## 11. L1 In-Process Cache

L1 provides the lowest latency.

It may cache:

- normalized resolution results;
- package registry metadata;
- provider compatibility;
- tenant entitlement generations;
- policy metadata.

L1 is process-local and may become stale sooner than shared cache unless guarded by generations and short expiry.

---

## 12. L2 Redis Resolution Cache

L2 provides shared cache across resolver instances.

It should cache:

- resolution key to exact package result;
- activation generation;
- provider compatibility generation;
- tenant entitlement generation;
- overlay generation;
- short-lived negative results;
- single-flight coordination;
- preload status.

Redis remains non-authoritative.

---

## 13. Package Metadata Cache

Package metadata cache may contain:

- package ID;
- package version;
- package hash;
- lifecycle;
- promotion state;
- tenant scope;
- provider requirements;
- object reference;
- manifest summary.

It shall not contain secret values.

---

## 14. Provider-Local Package Cache

Runtime Providers may cache verified immutable package bytes or parsed execution plans.

This cache improves:

- first-request latency;
- resilience to package-store interruption;
- repeated execution speed;
- scheduled rollout readiness.

Provider-local cache invalidation differs from resolution invalidation because package bytes are immutable.

Revocation and compatibility state still require active checks.

---

## 15. Package Delivery Cache

Package Delivery may cache:

- package bytes;
- manifest;
- entry hashes;
- authorization-independent immutable content.

Authorization shall remain request-specific.

A shared delivery cache must not convert one tenant’s authorization into another tenant’s access.

---

# Part III — Cache Ownership

---

## 16. Ownership Matrix

| Cache | Owner | Authoritative Source |
|---|---|---|
| Request-Scoped Resolution | Resolution Engine | Activation and Package Registries |
| In-Process Resolution | Resolution Engine | Redis or authoritative registries |
| Shared Resolution | Resolution Cache Module | Activation and Package Registries |
| Package Metadata | Package Registry Adapter | Package Registry |
| Provider Compatibility | Compatibility Module | Provider Registry |
| Tenant Entitlement | Tenant Context Adapter | Tenant Management |
| Overlay Metadata | Overlay Composer | Overlay Registry |
| Provider Package Cache | Runtime Provider | Package Store and Package Registry |
| Package Delivery Cache | Package Delivery | Immutable Package Store |

---

## 17. Ownership Rules

A module shall not directly mutate another module’s cache entries except through:

- documented invalidation API;
- lifecycle event;
- generation update;
- owned cache adapter.

---

## 18. Cache Namespaces

Each logical cache shall have a dedicated namespace.

Examples:

```text
mdr:resolution:v1:
mdr:package-meta:v1:
mdr:provider-compat:v1:
mdr:tenant-generation:v1:
mdr:overlay-generation:v1:
mdr:negative-resolution:v1:
```

Namespace versions support safe cache-schema changes.

---

# Part IV — Resolution Cache Key

---

## 19. Key Purpose

The resolution cache key must uniquely represent every normalized input and generation that can affect package selection.

---

## 20. Key Dimensions

A logical key should include:

```text
tenantId
environment
artifactType
artifactKey
effectiveWindowId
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
overlayGeneration
resolutionPolicyVersion
keySchemaVersion
```

---

## 21. Mandatory Dimensions

The following are mandatory:

- tenant;
- environment;
- artifact identity;
- effective window or equivalent activation generation;
- resolution-policy version.

---

## 22. Optional Dimensions

Optional dimensions appear only when registered for the artifact type.

An absent dimension and wildcard dimension are not automatically equivalent.

---

## 23. Effective Window

The cache key should not include arbitrary high-precision timestamps when all timestamps within an activation interval resolve identically.

A calculated `effectiveWindowId` may represent:

- current activation generation;
- next effective boundary;
- historical interval ID;
- activation-set hash.

---

## 24. Key Schema Version

The cache-key schema shall be versioned.

A new resolution dimension requires a new key-schema version or a compatible generation strategy.

---

## 25. Key Hashing

The final Redis key may use a stable hash of the canonical key object.

The system shall retain diagnostic ability to reconstruct the logical dimensions.

---

## 26. Key Privacy

Keys shall avoid:

- personal names;
- customer identifiers;
- policy numbers;
- claim numbers;
- raw access tokens;
- secret references.

---

## 27. Key Collision

The key hash algorithm and encoding shall make collisions operationally negligible.

A cache record may include a canonical-key checksum for defense-in-depth.

---

# Part V — Resolution Cache Record

---

## 28. Resolution Record

A cache record may include:

```text
resolvedPackageId
packageVersion
packageHash
activationId
overlaySetId
providerBindings
resolutionPolicyVersion
resolutionReason
fallbackUsed
activationGeneration
packageGeneration
providerCompatibilityGeneration
tenantEntitlementGeneration
overlayGeneration
createdAt
validUntil
```

---

## 29. Validity Boundary

`validUntil` shall be no later than the earliest of:

- activation effective end;
- next scheduled activation effective start;
- tenant entitlement expiry;
- provider compatibility expiry;
- package suspension review time;
- policy-generation expiry;
- configured maximum TTL.

---

## 30. Package Generation

Package lifecycle changes may increment a registry generation.

Examples:

- suspension;
- revocation;
- archive;
- integrity failure;
- promotion change.

---

## 31. Record Integrity

Cache records may include:

- record version;
- serialized payload checksum;
- package hash;
- canonical-key checksum.

---

# Part VI — Generation Model

---

## 32. Generation Purpose

Generation values allow cache entries to become invalid without enumerating and deleting every key immediately.

---

## 33. Activation Generation

Activation generation changes when:

- activation is created;
- approved;
- scheduled;
- started;
- ended;
- suspended;
- resumed;
- superseded;
- rolled back;
- revoked;
- cancelled.

Generation scope should be as narrow as practical.

Possible scopes:

- tenant;
- tenant plus environment;
- tenant plus artifact;
- tenant plus artifact plus channel.

---

## 34. Package Generation

Package generation changes when package eligibility changes.

Examples:

- suspended;
- resumed;
- revoked;
- integrity failed;
- promotion changed.

---

## 35. Provider Compatibility Generation

Provider generation changes when:

- provider version becomes active;
- provider is suspended;
- compatibility matrix changes;
- capability changes;
- environment availability changes.

---

## 36. Tenant Entitlement Generation

Tenant generation changes when:

- entitlement is added;
- entitlement is removed;
- tenant is suspended;
- tenant group changes;
- isolation mode changes;
- channel eligibility changes.

---

## 37. Overlay Generation

Overlay generation changes when:

- overlay set is superseded;
- baseline package changes;
- overlay package is revoked;
- composition policy changes;
- tenant overlay entitlement changes.

---

## 38. Policy Generation

Policy generation changes when:

- resolution precedence changes;
- locale fallback changes;
- jurisdiction hierarchy changes;
- wildcard semantics change;
- fallback policy changes.

---

## 39. Generation Lookup

Generations may be cached locally for a short period.

Critical generations such as revocation may require:

- event push;
- Redis update;
- lightweight authoritative check;
- short local TTL.

---

# Part VII — Invalidation

---

## 40. Invalidation Objectives

Invalidation shall:

- remove or bypass stale entries;
- be tenant-scoped;
- be event-driven where possible;
- be resilient to missed events;
- preserve availability;
- remain observable.

---

## 41. Invalidation Triggers

Triggers include:

- activation lifecycle change;
- package lifecycle change;
- provider compatibility change;
- tenant entitlement change;
- overlay change;
- resolution-policy change;
- security incident;
- manual support action;
- restore or reconciliation finding.

---

## 42. Event-Driven Invalidation

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Administrative Module
    participant DB as Authoritative Store
    participant Outbox
    participant Kafka
    participant Invalidator as Cache Invalidator
    participant Redis
    participant Resolver

    Admin->>DB: Commit activation or package change
    Admin->>Outbox: Commit lifecycle event
    Outbox->>Kafka: Publish event
    Kafka->>Invalidator: Deliver event
    Invalidator->>Redis: Increment scoped generation
    Invalidator->>Redis: Delete targeted hot keys where practical
    Resolver->>Redis: Read new generation
```

---

## 43. Missed Event Protection

Generation comparison protects against missed deletion events.

Periodic reconciliation should compare:

- authoritative generation;
- Redis generation;
- resolver-local generation;
- provider-local revocation generation.

---

## 44. Targeted Deletion

Targeted deletion may be used for:

- known hot keys;
- one tenant and artifact;
- one activation;
- one package;
- one provider.

Generation invalidation remains the correctness mechanism.

---

## 45. Broad Flush

Broad cache flush is an incident tool, not a routine deployment strategy.

It may cause:

- database surge;
- object-store surge;
- latency increase;
- stampede.

Broad flush shall require authorization and observability.

---

## 46. Revocation Invalidation

Revocation requires the strongest invalidation.

It should trigger:

- package-generation increment;
- activation-generation increment;
- resolution-key invalidation;
- provider-local revocation signal;
- package-delivery block;
- alert;
- incident correlation.

---

## 47. Scheduled Boundary Invalidation

For scheduled activations, the cache record shall expire before the boundary even if no event is delivered.

---

# Part VIII — Expiry and TTL

---

## 48. TTL Principles

TTL is a safety boundary and resource-management tool.

TTL alone is insufficient for critical invalidation.

---

## 49. TTL Categories

Suggested categories:

- resolution success TTL;
- package metadata TTL;
- provider compatibility TTL;
- tenant entitlement TTL;
- negative-result TTL;
- local-memory TTL;
- signed-delivery TTL;
- provider package-cache retention.

---

## 50. Dynamic TTL

Resolution TTL should be dynamic.

It shall consider:

- next activation boundary;
- package lifecycle review;
- entitlement expiry;
- provider compatibility expiry;
- policy maximum.

---

## 51. Jitter

Expiry jitter reduces synchronized cache misses.

Jitter shall not extend entries past hard validity boundaries.

---

## 52. Local TTL

L1 local-memory TTL should generally be shorter than L2 Redis TTL.

---

## 53. Immutable Package TTL

Verified immutable package bytes may have long cache retention.

Revocation and retention policies still apply.

---

# Part IX — Negative Caching

---

## 54. Negative Cache Purpose

Negative caching reduces repeated load for known missing or invalid lookups.

---

## 55. Negative Results

Possible negative-cache categories:

- no activation;
- unsupported artifact key;
- tenant not entitled;
- package temporarily unavailable;
- provider incompatible.

---

## 56. Conservative Duration

Negative entries should use short TTLs because:

- new activation may be created;
- entitlement may change;
- provider compatibility may change;
- package availability may recover.

---

## 57. Negative Key

Negative cache keys use the same complete normalized dimensions and generations as positive resolution keys.

---

## 58. Security

Negative caching shall not reveal whether another tenant’s package or artifact exists.

---

## 59. Invalid Request

Malformed or unauthorized requests should generally not be cached.

---

# Part X — Cache Stampede Protection

---

## 60. Stampede Risk

Stampedes may occur after:

- deployment;
- Redis restart;
- broad invalidation;
- scheduled activation boundary;
- popular package expiry;
- incident recovery.

---

## 61. Single-Flight

Single-flight ensures one resolver instance rebuilds a given key while others wait briefly or use approved stale data.

---

## 62. Distributed Lock

A short-lived Redis lock may coordinate rebuild.

The lock shall:

- have bounded duration;
- include owner token;
- avoid indefinite blocking;
- tolerate lock-holder failure;
- not become an authority.

---

## 63. Request Coalescing

In-process request coalescing should combine identical concurrent resolution work.

---

## 64. Backpressure

The resolver should limit concurrent authoritative rebuilds.

---

## 65. Jittered Preload

Scheduled preloading should use jitter to avoid all providers loading at the same instant.

---

## 66. Stale-While-Revalidate

Stale-while-revalidate may be allowed only for low-risk artifact classes and only before hard validity boundaries.

It shall not be used for:

- revoked packages;
- expired activations;
- tenant-scope changes;
- high-impact decision or payment behavior;
- unknown integrity state.

---

# Part XI — Stale Data Policy

---

## 67. Staleness Categories

Possible states:

- FRESH;
- SOFT_STALE;
- HARD_STALE;
- REVOKED;
- UNKNOWN.

---

## 68. Fresh

All generations and validity boundaries match.

---

## 69. Soft Stale

The entry exceeded preferred freshness but remains within approved safe bounds.

Use may be permitted for low-risk rendering.

---

## 70. Hard Stale

A hard boundary passed or generation changed.

The entry shall not be used.

---

## 71. Revoked

The package or activation is revoked.

The entry shall not be used.

---

## 72. Unknown

Required generation or integrity state cannot be determined.

Policy decides whether to:

- perform authoritative lookup;
- use provider-local verified content with persisted package evidence;
- fail closed.

---

## 73. Risk Classes

Artifact types should declare cache risk classes such as:

- DISPLAY_LOW_RISK;
- CONTENT_MEDIUM_RISK;
- DECISION_HIGH_RISK;
- FINANCIAL_CRITICAL;
- REGULATORY_CRITICAL;
- WORKFLOW_CRITICAL.

Stale-use policy varies by risk.

---

## 74. High-Risk Policy

High-risk artifacts require:

- current activation;
- current package lifecycle;
- current provider compatibility;
- no stale entitlement;
- no stale overlay;
- fail closed on uncertainty.

---

# Part XII — Package Metadata Cache

---

## 75. Package Metadata Record

A package metadata cache may include:

```text
packageId
packageVersion
packageHash
manifestHash
status
promotedEnvironments
tenantScope
providerRequirements
objectRef
verificationState
generation
loadedAt
expiresAt
```

---

## 76. Cache Key

```text
packageId + packageGeneration + metadataSchemaVersion
```

---

## 77. Lifecycle Check

Package lifecycle must be revalidated through generation before use.

---

## 78. Object Reference

Object references may be cached.

Signed URLs shall not be cached beyond their expiry or shared across unauthorized audiences.

---

# Part XIII — Package Content and Provider Cache

---

## 79. Package Content Cache

Immutable package bytes may be cached by:

```text
packageId + packageHash
```

The hash is the content identity.

---

## 80. Parsed Plan Cache

Providers may cache parsed or compiled plans by:

```text
packageId
packageHash
providerId
providerVersion
planCompilerVersion
```

---

## 81. Local Storage

Provider-local disk cache may be used for large packages.

It shall support:

- encryption where required;
- tenant-aware authorization metadata;
- integrity check;
- bounded storage;
- eviction;
- revocation signal;
- restart recovery.

---

## 82. Package Eviction

Eviction policy may consider:

- last use;
- active activation;
- scheduled activation;
- rollback designation;
- package size;
- tenant priority;
- storage pressure.

---

## 83. Protected Packages

The following may be protected from ordinary eviction:

- currently active packages;
- scheduled next packages;
- declared rollback packages;
- critical baseline packages.

---

## 84. Revocation and Local Bytes

Revoked bytes may remain physically present for incident evidence, but execution shall be blocked.

---

# Part XIV — Preloading

---

## 85. Preload Objectives

Preloading reduces latency and rollout risk.

---

## 86. Preload Sources

Preload may be triggered by:

- ActivationScheduled;
- PackagePromoted;
- tenant onboarding;
- provider deployment;
- recovery;
- manual operational request.

---

## 87. Preload Set

A provider should preload:

- target package;
- required dependency packages;
- overlay set;
- rollback package;
- relevant schemas;
- generated plan.

---

## 88. Preload Verification

Preload shall:

- verify hash;
- verify provider compatibility;
- verify tenant scope;
- record success;
- report failure before activation.

---

## 89. Preload Readiness

Activation readiness may depend on preload success for:

- large packages;
- document templates;
- workflow plans;
- high-volume launch;
- isolated tenant deployments.

---

## 90. Preload Failure

Failure should:

- alert operations;
- mark readiness degraded;
- optionally block activation;
- preserve activation record;
- support retry;
- avoid silent fallback.

---

# Part XV — Tenant Isolation

---

## 91. Tenant-Aware Keys

Every tenant-scoped cache key shall include tenant identity or an approved baseline scope.

---

## 92. Shared Baseline Entries

A platform or domain baseline may be shared physically only when:

- package scope allows it;
- content is identical;
- authorization remains enforced;
- overlay and activation remain tenant-specific.

---

## 93. Tenant Switch

Interactive runtime applications shall clear or partition tenant-scoped caches on tenant change.

---

## 94. Dedicated Tenant Cache

Dedicated deployments may use separate Redis and provider caches.

The logical key model remains the same.

---

## 95. Cross-Tenant Defense

Tests shall attempt:

- same artifact key across tenants;
- same package ID under different tenant authorization;
- stale tenant membership;
- tenant-group change;
- copied Redis key;
- provider-local package reuse;
- signed URL reuse.

---

# Part XVI — Security

---

## 96. Cache Security Objectives

Protect:

- tenant boundaries;
- package confidentiality;
- package integrity;
- activation state;
- provider bindings;
- signed delivery references;
- support diagnostics.

---

## 97. Redis Access

Redis access shall use:

- authenticated service identities;
- network restriction;
- encryption in transit where supported;
- separate logical namespaces;
- least privilege;
- secure configuration;
- no public exposure.

---

## 98. Cache Encryption

Sensitive cache payloads may require application-level or platform-level encryption.

---

## 99. No Secret Values

Caches shall not store:

- access tokens;
- passwords;
- private keys;
- full secret values;
- raw credentials.

Short-lived secret caching belongs to approved provider-specific secret handling, not Metadata Runtime resolution cache.

---

## 100. Signed URL Security

Signed URLs shall be:

- short-lived;
- audience-scoped where possible;
- non-logged;
- tenant-authorized;
- invalidated or blocked after revocation.

---

## 101. Cache Poisoning Protection

Protection includes:

- trusted writers;
- record schema version;
- checksums;
- generation validation;
- strict deserialization;
- tenant authorization before use;
- package hash verification.

---

## 102. Support Access

Cache inspection shall be:

- permission-controlled;
- tenant-scoped;
- read-only by default;
- masked;
- audited.

---

# Part XVII — Failure Handling

---

## 103. Redis Failure

On Redis failure:

- L1 may continue briefly;
- authoritative resolution remains available;
- write failures are tolerated according to policy;
- latency increases;
- degraded telemetry is emitted;
- stampede controls shift to local mode.

---

## 104. In-Process Cache Failure

L1 cache failure affects only one instance.

The instance falls back to L2 or authoritative lookup.

---

## 105. Cache Corruption

If a record fails schema or checksum validation:

- discard it;
- perform authoritative lookup;
- emit corruption metric;
- record key namespace and generation;
- avoid using payload.

---

## 106. Generation Store Failure

If generations cannot be read:

- use authoritative lookup for high-risk artifacts;
- use bounded local generation only where policy allows;
- fail closed if package revocation state is unknown.

---

## 107. Event Delay

Delayed invalidation events are mitigated by:

- hard validity boundaries;
- generation checks;
- short critical TTLs;
- periodic reconciliation.

---

## 108. Object Store Failure

Verified provider-local packages may continue within policy.

New uncached package loads fail safely.

---

## 109. Database Failure

The resolver may use verified cached results until their hard validity boundary.

High-risk stale use requires explicit policy.

---

## 110. Full Cache Loss

Recovery sequence:

1. protect authoritative stores with rate limits;
2. enable request coalescing;
3. preload critical packages;
4. rebuild hot resolution keys;
5. monitor database and object-store load;
6. restore ordinary TTL and concurrency.

---

# Part XVIII — Redis Architecture Direction

---

## 111. Redis Responsibilities

Redis may provide:

- shared resolution cache;
- generation counters;
- negative cache;
- distributed single-flight;
- preload status;
- short-lived operational coordination.

---

## 112. Redis Non-Responsibilities

Redis shall not own:

- package lifecycle;
- activation history;
- approvals;
- package bytes as sole copy;
- provider registration;
- tenant entitlement.

---

## 113. Data Structures

Possible structures:

- string values for serialized cache records;
- hashes for generation maps;
- sets for targeted invalidation indexes;
- streams only if justified for operational coordination;
- locks with expiration for single-flight.

---

## 114. Key Indexes

Reverse indexes may support targeted deletion:

```text
activationId -> resolutionKeys
packageId -> resolutionKeys
tenantId -> hotResolutionKeys
providerId -> resolutionKeys
```

Reverse indexes are best-effort optimization.

---

## 115. Eviction Policy

Redis eviction shall not be the correctness mechanism.

The configured policy shall favor cache workload behavior and protect generation keys where practical.

---

## 116. Persistence

Redis persistence may help warm recovery but does not change its derived status.

---

# Part XIX — Local Memory Cache Direction

---

## 117. L1 Use Cases

L1 is suitable for:

- hot resolution results;
- package metadata;
- provider compatibility;
- resolution policies;
- tenant generations.

---

## 118. L1 Size

L1 shall be bounded by:

- entry count;
- memory;
- tenant share;
- artifact type;
- maximum package metadata size.

---

## 119. L1 Eviction

A weighted least-recently-used strategy may be used.

---

## 120. L1 Invalidation

L1 invalidation may use:

- local event subscriber;
- short TTL;
- generation check;
- process restart.

---

# Part XX — APIs and Operational Controls

---

## 121. Cache Administration APIs

Privileged REST operations may support:

```text
GET /api/metadata-runtime/v1/cache/status
GET /api/metadata-runtime/v1/cache/generations
POST /api/metadata-runtime/v1/cache/commands/invalidate
POST /api/metadata-runtime/v1/cache/commands/preload
POST /api/metadata-runtime/v1/cache/commands/reconcile
GET /api/metadata-runtime/v1/cache/entries/{resolutionKeyHash}
```

---

## 122. Invalidation Request

An invalidation request should specify:

- tenant;
- environment;
- artifact;
- activation;
- package;
- provider;
- reason;
- scope;
- correlation.

Broad invalidation requires elevated permission.

---

## 123. Preload Request

A preload request should specify:

- package IDs;
- provider IDs;
- tenant;
- environment;
- priority;
- deadline;
- reason.

---

## 124. Cache Inspection

Inspection shall return metadata, not sensitive package content.

---

## 125. API Concurrency and Idempotency

Preload and broad invalidation commands should use idempotency keys.

---

# Part XXI — Events

---

## 126. Invalidation Events

Representative events:

- ActivationScheduled;
- ActivationStarted;
- ActivationEnded;
- ActivationSuspended;
- ActivationResumed;
- ActivationSuperseded;
- ActivationRolledBack;
- PackageSuspended;
- PackageRevoked;
- ProviderCompatibilityChanged;
- TenantEntitlementChanged;
- OverlaySetChanged;
- ResolutionPolicyChanged.

---

## 127. Cache Operational Events

Representative events:

- CacheGenerationChanged;
- CachePreloadRequested;
- CachePreloadCompleted;
- CachePreloadFailed;
- CacheReconciliationFailed;
- CacheCorruptionDetected;
- CacheBroadInvalidationExecuted.

---

## 128. Event Envelope

```text
eventId
eventType
eventVersion
occurredAt
tenantId
environment
artifactType
artifactKey
activationId
packageId
providerId
generationType
generationValue
correlationId
reasonCode
```

---

## 129. Event Idempotency

Invalidation consumers shall handle duplicate events safely.

---

## 130. Event Ordering

Consumers may rely on aggregate-scoped ordering where defined.

Generation values protect against out-of-order delivery.

---

# Part XXII — Persistence and Rebuild

---

## 131. Authoritative Rebuild Sources

Cache rebuild uses:

- active activation records;
- package registry;
- provider registry;
- tenant entitlement;
- overlay registry;
- resolution-policy registry.

---

## 132. Generation Persistence

Generations may be persisted in PostgreSQL or derived from authoritative aggregate versions.

Redis may store the hot copy.

---

## 133. Warm-Up Inventory

A warm-up inventory may include:

- most-used tenant and artifact combinations;
- active package list;
- next scheduled packages;
- rollback packages;
- critical baseline packages.

---

## 134. Rebuild Job

A rebuild job shall:

- be bounded;
- be resumable;
- be tenant-aware;
- report progress;
- avoid overloading registries;
- preserve priority for live requests.

---

# Part XXIII — Observability

---

## 135. Metrics

Monitor:

- L1 hit rate;
- L2 hit rate;
- authoritative lookup rate;
- negative-cache hit rate;
- cache age;
- generation mismatch;
- invalidation count;
- invalidation delay;
- preload success;
- preload failure;
- Redis latency;
- Redis errors;
- serialization errors;
- cache corruption;
- stampede suppression;
- stale-use count;
- broad flush count;
- per-tenant cache share.

---

## 136. Traces

Trace spans should include:

- key construction;
- L1 lookup;
- L2 lookup;
- generation read;
- record validation;
- authoritative lookup;
- cache write;
- package preload;
- invalidation.

---

## 137. Logs

Structured logs may include:

- tenant;
- key hash;
- activation;
- package;
- provider;
- cache layer;
- hit or miss;
- age;
- generation;
- correlation;
- error code.

Logical key dimensions may be masked according to policy.

---

## 138. Dashboards

Dashboards should show:

- hit rates by layer;
- latency by hit and miss;
- invalidation delay;
- generation health;
- cache memory;
- eviction;
- hot tenants;
- hot artifacts;
- preload readiness;
- stale-use count;
- authoritative-store load.

---

## 139. Alerts

Alerts should detect:

- Redis unavailable;
- generation divergence;
- revoked package cache hit;
- invalidation backlog;
- preload failure before activation;
- cache corruption;
- authoritative lookup surge;
- one tenant dominating cache;
- excessive negative cache;
- stampede.

---

# Part XXIV — Performance and Capacity

---

## 140. Capacity Inputs

Capacity planning shall consider:

- tenant count;
- active artifacts per tenant;
- resolution dimensions;
- cache record size;
- package count;
- provider count;
- activation frequency;
- scheduled launch volume;
- request rate;
- locality of access.

---

## 141. Memory Budget

Cache memory shall have budgets for:

- resolution results;
- package metadata;
- generations;
- negative cache;
- reverse indexes;
- locks;
- preload status.

---

## 142. Per-Tenant Fairness

A large tenant should not evict all shared cache entries.

Possible controls:

- per-tenant quotas;
- weighted admission;
- namespace partitioning;
- dedicated cache for high-volume tenants;
- bounded hot-key sets.

---

## 143. Hot Key Protection

Hot keys may require:

- local replication;
- request coalescing;
- longer safe TTL;
- preloading;
- provider-local caching.

---

## 144. Serialization

Cache serialization shall be:

- versioned;
- compact;
- deterministic;
- safe to deserialize;
- backward-compatible during rolling deployment.

---

# Part XXV — Deployment Architecture

---

## 145. Initial Deployment

The initial deployment may use:

- Metadata Runtime application;
- Redis;
- PostgreSQL;
- Kafka;
- object storage;
- OpenTelemetry;
- Docker Compose.

---

## 146. Resolver Instances

Each resolver instance may have:

- local L1 cache;
- shared Redis connection;
- event subscriber;
- generation reader;
- metrics.

---

## 147. Provider Deployments

Each provider may have:

- local package cache;
- preload worker;
- revocation subscriber;
- package-verification module.

---

## 148. Future Scale

Future scaling may introduce:

- Redis replication or managed service;
- separate cache invalidator;
- dedicated cache per region;
- tenant-dedicated cache;
- package-distribution service;
- multi-region generation propagation.

Such changes require ADR and measurable need.

---

# Part XXVI — Testing

---

## 149. Test Categories

- key-construction tests;
- normalization tests;
- tenant-isolation tests;
- generation tests;
- invalidation tests;
- TTL tests;
- boundary-time tests;
- negative-cache tests;
- stampede tests;
- preload tests;
- revocation tests;
- package-cache tests;
- provider-local cache tests;
- serialization tests;
- Redis-failure tests;
- event-order tests;
- performance tests;
- capacity tests;
- recovery tests;
- security tests;
- observability tests.

---

## 150. Key Completeness Tests

For every registered resolution dimension:

- changing the dimension shall change the key or generation;
- absent and wildcard semantics shall be distinct where required;
- tenant shall always affect tenant-scoped keys;
- policy version shall affect selection-sensitive keys.

---

## 151. Boundary Tests

Test cache behavior at:

- activation start;
- activation end;
- scheduled replacement;
- daylight-saving transition;
- tenant entitlement expiry;
- provider compatibility change;
- package revocation.

---

## 152. Invalidation Tests

Verify:

- event-driven generation increment;
- targeted deletion;
- duplicate event;
- out-of-order event;
- missed event plus reconciliation;
- broad invalidation authorization;
- local L1 invalidation;
- provider-local revocation.

---

## 153. Stampede Tests

Simulate:

- cold startup;
- Redis loss;
- popular key expiry;
- scheduled product launch;
- broad invalidation;
- provider fleet restart.

Verify bounded authoritative load.

---

## 154. Tenant Tests

Attempt:

- key reuse across tenants;
- shared baseline leakage;
- tenant-group generation mismatch;
- signed URL reuse;
- provider-local package reuse without authorization;
- support inspection outside tenant scope.

---

## 155. Failure Tests

Inject:

- Redis timeout;
- Redis partial failure;
- corrupted cache record;
- generation lookup failure;
- Kafka delay;
- PostgreSQL restart;
- object-store failure;
- preload worker failure;
- resolver restart.

---

## 156. Architecture Fitness Functions

Automated controls should verify:

- cache is never authoritative;
- tenant is included in tenant-scoped keys;
- all registered dimensions affect key or generation;
- cache entries record policy version;
- cache entries do not outlive hard effective boundaries;
- revoked packages are blocked;
- high-risk artifacts do not use unapproved stale data;
- Redis failure falls back to authoritative resolution;
- package bytes are keyed by package hash;
- provider-local parsed plans include provider version;
- no secret values are cached;
- every broad invalidation emits audit;
- every preload verifies package integrity.

---

# Part XXVII — Governance

---

## 157. Ownership

Named owners are required for:

- cache architecture;
- key schema;
- generation model;
- invalidation policy;
- TTL policy;
- stale-data policy;
- Redis operations;
- provider-local cache;
- preload;
- security;
- capacity;
- incident response.

---

## 158. New Dimension Governance

A new resolution dimension requires:

- key impact;
- generation impact;
- invalidation impact;
- memory impact;
- privacy review;
- performance test;
- migration;
- approval.

---

## 159. TTL Governance

TTL changes require:

- risk analysis;
- activation-boundary analysis;
- stale-use analysis;
- performance evidence;
- rollback plan.

---

## 160. Stale-Use Governance

Stale use requires:

- artifact risk classification;
- maximum stale duration;
- prohibited states;
- observability;
- tenant policy;
- security approval;
- owner.

---

## 161. Broad Invalidation Governance

Broad invalidation requires:

- privileged permission;
- reason;
- expected impact;
- operational monitoring;
- audit;
- post-action review.

---

# Part XXVIII — Risks and Trade-Offs

---

## 162. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| CCH-001 | Cache key omits a dimension | Wrong package resolution | Versioned key schema |
| CCH-002 | Tenant is omitted from shared key | Cross-tenant exposure | Mandatory tenant identity |
| CCH-003 | TTL crosses activation boundary | Stale package use | Dynamic hard validity |
| CCH-004 | Missed invalidation event leaves stale entry | Incorrect behavior | Generation validation |
| CCH-005 | Revoked package remains provider-local | Security risk | Revocation generation and execution block |
| CCH-006 | Redis becomes authoritative | Data-loss risk | Authoritative fallback tests |
| CCH-007 | Broad flush overloads database | Availability incident | Single-flight and controlled rebuild |
| CCH-008 | Negative cache lasts too long | Delayed activation visibility | Conservative TTL |
| CCH-009 | Stale use is enabled broadly | High-risk incorrect behavior | Risk-class policy |
| CCH-010 | Provider cache key omits provider version | Plan incompatibility | Full parsed-plan key |
| CCH-011 | Signed URL is shared in cache | Unauthorized package access | Audience-bound short-lived delivery |
| CCH-012 | One tenant dominates cache | Shared performance degradation | Quotas and partitioning |

---

## 163. Trade-Offs

### 163.1 Longer TTL versus Faster Change Visibility

Longer TTL improves performance.

Generation invalidation and effective boundaries are required to preserve correctness.

### 163.2 Shared Redis versus Local Cache

Shared Redis improves consistency.

Local cache improves latency and survives some shared-cache failures.

Both are useful with different validity rules.

### 163.3 Event Deletion versus Generation Invalidation

Targeted deletion saves memory.

Generation invalidation is more reliable for correctness.

The architecture uses both.

### 163.4 Runtime Stale Use versus Fail Closed

Stale use improves availability.

Failing closed is safer for critical decision and financial behavior.

### 163.5 Provider Preload versus On-Demand Load

Preload reduces first-request latency.

On-demand loading reduces unused storage and network.

Scheduled critical packages should be preloaded.

---

# Part XXIX — Decisions Confirmed

---

## 164. Cache Architecture Decisions

This document confirms:

1. Cache is derived and non-authoritative.
2. Metadata Runtime uses a layered cache model.
3. Redis is the shared resolution-cache baseline.
4. Resolver instances may use bounded local memory cache.
5. Runtime Providers may use verified local package caches.
6. Cache keys include tenant and every registered resolution dimension.
7. Key schemas and cache record schemas are versioned.
8. Generation values are the primary invalidation-safety mechanism.
9. Event-driven deletion accelerates invalidation.
10. Cache entries cannot outlive hard effective boundaries.
11. Revocation triggers immediate generation change and provider notification.
12. Negative caching is conservative.
13. Stale use is risk-class controlled.
14. Preloading supports scheduled activation and rollback readiness.
15. Cache loss reduces performance but does not destroy correctness.

---

# Part XXX — Follow-On Documents

---

## 165. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/08-security-model.md`
2. `metadata-runtime/09-data-model.md`
3. `metadata-runtime/10-api-contracts.md`
4. `metadata-runtime/11-observability-and-operations.md`
5. `metadata-runtime/12-test-strategy.md`
6. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXXI — Review and Approval

---

## 166. Review Questions

1. Is cache authority clearly limited?
2. Are cache layers appropriately separated?
3. Is cache ownership clear?
4. Is the resolution-key model complete?
5. Are generation scopes appropriate?
6. Is invalidation resilient to missed events?
7. Are TTLs bounded by effective dates?
8. Is negative caching conservative?
9. Are stampede controls sufficient?
10. Is stale-data policy risk-based?
11. Is package metadata caching safe?
12. Is provider-local package caching safe?
13. Is preloading operationally useful?
14. Is tenant isolation complete?
15. Are security controls sufficient?
16. Is Redis responsibility appropriately bounded?
17. Are failure and recovery behaviors safe?
18. Are observability and capacity models complete?
19. Are testing and fitness functions enforceable?
20. Is the next document sequence correct?

---

## 167. Approval Criteria

This document may move from `Draft` to `Review` when:

- principles;
- hierarchy;
- ownership;
- key model;
- record model;
- generations;
- invalidation;
- expiry;
- negative cache;
- stampede control;
- stale policy;
- package metadata cache;
- provider cache;
- preload;
- tenancy;
- security;
- failure handling;
- Redis;
- local memory;
- APIs;
- events;
- persistence;
- observability;
- performance;
- deployment;
- testing;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Runtime Cache Architect approves;
- Metadata Runtime Platform Architect approves;
- Security Architect approves;
- Data Architect approves;
- Runtime Provider Owners approve;
- Operations Architect approves;
- Performance Architect approves;
- Quality Architect approves;
- key-schema ownership is assigned;
- invalidation and stale-use policies are approved;
- Redis operational ownership is assigned;
- required cache-architecture ADRs are accepted.

---

## 168. References

### 168.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- [`06-runtime-provider-contract.md`](./06-runtime-provider-contract.md)
- Product Studio and platform documents referenced in Section 2;
- future Metadata Runtime documents listed in Section 165.

### 168.2 External References

- Redis
- PostgreSQL
- Apache Kafka
- OpenTelemetry
- Resilience4j
- Docker
- Testcontainers
- Cache invalidation patterns
- Content-addressed storage patterns
- Effective-dating patterns
