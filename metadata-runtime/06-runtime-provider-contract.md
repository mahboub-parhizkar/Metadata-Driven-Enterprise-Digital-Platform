# Metadata Runtime Provider Contract
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-PRV-006  
Owner: Runtime Provider Contract Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the contract between Metadata Runtime and Runtime Providers within the Metadata-Driven Enterprise Digital Platform.

A Runtime Provider is a governed execution component that interprets one or more approved metadata artifact types at runtime.

Metadata Runtime resolves and delivers the exact immutable package.

The Runtime Provider:

- verifies package integrity;
- loads supported artifact content;
- validates execution compatibility;
- executes artifact semantics;
- preserves tenant isolation;
- emits telemetry;
- reports health and compatibility;
- requests domain actions through authenticated REST commands;
- does not own domain invariants unless it is itself the owning domain service;
- does not read Product Studio drafts;
- does not mutate published package content;
- does not select arbitrary package versions.

Examples of Runtime Providers include:

- Form Runtime;
- Rule Engine;
- Decision Engine;
- Expression Engine;
- Workflow Engine;
- Document Service;
- Notification Service;
- Reporting Runtime;
- Search Runtime;
- AI Gateway;
- Reference Data Runtime.

**Clarification (ADR-022 / URI-OWN-021):** **Mapping Runtime is an Integration Hub module**, not a Metadata Runtime Provider Registry entry. Hub Mapping Runtime executes versioned mappings for connector I/O; it must not be registered as a Metadata Runtime Provider. For the canonical first vertical (**ADR-031**), Runtime Providers in scope are **Form** and **Rule/Decision**.

This document defines:

- provider identity;
- provider registration;
- provider versions;
- supported artifact types;
- schema compatibility;
- component compatibility;
- package loading;
- package verification;
- execution boundaries;
- tenant context;
- security;
- secret access;
- domain-command interaction;
- deterministic behavior;
- workflow-specific requirements;
- error contracts;
- retry and idempotency;
- health and readiness;
- telemetry;
- provider lifecycle;
- provider fallback;
- upgrade and migration;
- certification;
- APIs;
- events;
- deployment;
- testing;
- governance.

The contract is domain-neutral and supports insurance-first implementation.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)

It depends on Product Studio documents governing:

- artifact models;
- component registry;
- preview and simulation;
- publication and promotion;
- security;
- API contracts;
- test strategy.

It is governed by platform principles for:

- design-time and runtime separation;
- domain boundaries;
- security;
- tenancy;
- integration;
- data;
- observability;
- cloud-native operation;
- resilience;
- governance.

---

## 3. Audience

Primary readers include:

- Runtime Provider Contract Architects;
- Metadata Runtime architects;
- provider implementation teams;
- domain-service architects;
- Product Studio architects;
- security architects;
- integration architects;
- data architects;
- QA engineers;
- operations engineers;
- release engineers;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- provider identity;
- registration;
- versioning;
- supported artifacts;
- schema compatibility;
- component compatibility;
- package loading;
- execution contract;
- tenant context;
- security;
- secret access;
- domain-command interaction;
- error semantics;
- retry and idempotency;
- provider health;
- observability;
- lifecycle;
- fallback;
- upgrade;
- certification;
- APIs;
- events;
- deployment;
- testing;
- governance.

### 4.2 Out of Scope

- complete implementation of each provider;
- detailed rule language;
- detailed decision language;
- detailed workflow language;
- full document rendering format;
- exact connector implementations;
- exact AI-model provider integration;
- complete domain-service APIs;
- final deployment topology for every provider;
- detailed billing model for provider use.

---

## 5. Contract Objectives

The Runtime Provider contract shall:

1. Separate metadata resolution from execution.
2. Ensure providers execute only compatible immutable packages.
3. Preserve tenant isolation.
4. Prevent providers from selecting versions independently.
5. Preserve package and activation evidence.
6. standardize provider registration and compatibility.
7. standardize package verification.
8. standardize execution errors.
9. standardize telemetry and health.
10. standardize side-effect behavior.
11. preserve domain-service ownership.
12. support deterministic execution where required.
13. support safe retry and idempotency.
14. support provider upgrades without package ambiguity.
15. support certification before production use.
16. support multiple providers without kernel changes.
17. preserve runtime independence from Product Studio.

---

# Part I — Core Principles

---

## 6. Provider Principles

| Principle | Statement |
|---|---|
| Resolve Before Execute | Providers execute only packages resolved by Metadata Runtime |
| Package Is Immutable | Providers never modify package content |
| Provider Compatibility Is Explicit | Supported schemas, components, and capabilities are registered |
| Tenant Context Is Mandatory | Every execution preserves trusted tenant context |
| Domain Services Own Invariants | Providers request domain commands but do not bypass domain ownership |
| Secret Values Stay External | Packages contain references; providers retrieve secrets from approved stores |
| Execution Evidence Is Preserved | Package, activation, provider, and correlation are recorded |
| Failures Are Normalized | Providers return standard error categories and reason codes |
| Retry Is Controlled | Retry and idempotency rules are explicit |
| Health Is Observable | Provider readiness, compatibility, and dependency health are exposed |
| Determinism Is Declared | Deterministic and non-deterministic behavior is explicit |
| Side Effects Are Classified | External and domain mutations require stronger controls |
| Preview Is Safe | Preview suppresses or mocks production side effects |
| Provider Lifecycle Is Governed | Registration, activation, deprecation, suspension, and retirement are explicit |
| Fallback Is Certified | Alternate providers are used only when compatibility is approved |

---

# Part II — Provider Definition

---

## 7. Runtime Provider

A Runtime Provider is a production component that interprets one or more metadata artifact types according to a registered contract.

A provider may be:

- a dedicated platform service;
- a module within a larger service;
- a worker process;
- a rendering library behind a service boundary;
- a domain-owned execution component;
- an adapter to an approved external execution platform.

---

## 8. Provider Examples

### 8.1 Form Runtime

Interprets:

- Form;
- Form Stage;
- Field;
- field validation;
- navigation conditions;
- localized labels.

### 8.2 Rule Engine

Interprets:

- rules;
- conditions;
- actions;
- reason codes;
- expression references.

### 8.3 Decision Engine

Interprets:

- decision tables;
- decision graphs;
- input contracts;
- output contracts;
- reason codes.

### 8.4 Workflow Engine

Interprets:

- workflow plans;
- states;
- transitions;
- timers;
- human tasks;
- domain-command Activities;
- integration-operation Activities.

### 8.5 Document Service

Interprets:

- document templates;
- fragments;
- layout;
- bindings;
- localization;
- rendering rules.

### 8.6 Notification Service

Interprets:

- notification templates;
- recipient rules;
- channel rules;
- localization;
- delivery policy.

### 8.7 Mapping Runtime (Hub module — not a Metadata Runtime Provider)

Mapping Runtime interprets:

- source schema;
- target schema;
- field mappings;
- transformations;
- lookups;
- error mapping.

**Boundary:** Mapping Runtime lives in **Integration Hub** (see Hub `05` and **ADR-022**). It is listed here only for boundary clarity. It is **not** admitted to the Metadata Runtime Provider Registry. Do not treat Hub mapping packages as Metadata Runtime Provider executions.

---

## 9. Provider Boundary

A provider owns execution semantics for supported artifact types.

It does not own:

- artifact authoring;
- publication;
- package activation;
- package selection;
- unrelated domain data;
- Product Studio draft state;
- arbitrary tenant overrides;
- package lifecycle.

---

# Part III — Provider Identity and Registration

---

## 10. Provider Identity

A provider registration should include:

```text
providerId
providerName
providerVersion
contractVersion
owner
status
deploymentMode
supportedArtifactTypes
supportedSchemaRanges
supportedComponentRanges
capabilities
sideEffectClasses
tenantModes
environmentSupport
healthEndpoint
documentationRef
```

---

## 11. Provider ID

`providerId` is a stable logical identity.

Examples:

```text
form-runtime
rule-engine
decision-engine
workflow-engine
document-service
notification-service
mapping-runtime
```

---

## 12. Provider Version

`providerVersion` identifies one immutable provider release.

A provider release should map to:

- application build;
- contract implementation;
- supported schema matrix;
- supported component matrix;
- security and test evidence.

---

## 13. Contract Version

`contractVersion` identifies the provider-host interaction contract.

Provider version and contract version are separate.

---

## 14. Registration States

Recommended states:

- PROPOSED;
- REGISTERED;
- CERTIFIED;
- ACTIVE;
- DEPRECATED;
- SUSPENDED;
- RETIRED.

---

## 15. Registration Preconditions

Registration requires:

- named owner;
- supported artifact types;
- supported schema versions;
- supported components;
- execution semantics;
- error catalogue;
- security review;
- tenant model;
- health model;
- telemetry model;
- contract tests;
- support documentation;
- rollback strategy.

---

## 16. Provider Registration Flow

```mermaid
sequenceDiagram
    autonumber
    participant Owner as Provider Owner
    participant Registry as Provider Registry
    participant Certification as Certification Service
    participant Security as Security Review
    participant Ops as Operations Review

    Owner->>Registry: Submit provider version
    Registry->>Certification: Run contract certification
    Certification-->>Registry: Certification evidence
    Registry->>Security: Request security approval
    Security-->>Registry: Security evidence
    Registry->>Ops: Request operational approval
    Ops-->>Registry: Readiness evidence
    Registry-->>Owner: Provider version registered
```

---

# Part IV — Supported Artifact Contract

---

## 17. Artifact Support Declaration

A provider shall declare:

```text
artifactType
schemaVersionRange
componentVersionRanges
executionMode
requiredCapabilities
optionalCapabilities
maximumPackageSize
maximumArtifactSize
```

---

## 18. Schema Compatibility

Compatibility may be:

- exact;
- bounded compatible range;
- forward-compatible within declared constraints;
- backward-compatible within declared constraints.

Unsupported schemas shall fail before execution.

---

## 19. Component Compatibility

For component-based artifacts, the provider shall declare:

- component ID;
- supported versions;
- required capabilities;
- unsupported properties;
- side-effect support;
- migration requirements.

---

## 20. Capability Declaration

Capabilities may include:

```text
supportsConditionalFields
supportsLocalizedContent
supportsReasonCodes
supportsHumanTasks
supportsTimers
supportsDomainCommands
supportsSandboxPreview
supportsDeterministicReplay
supportsStreamingOutput
supportsBatchExecution
```

---

## 21. Capability Matching

A package may activate only when all required capabilities are satisfied.

Optional capabilities must define fallback behavior.

---

## 22. Unknown Artifact Content

Unknown required content shall fail closed.

Unknown non-executable extension metadata may be ignored only when the manifest explicitly permits it.

---

# Part V — Package Acquisition

---

## 23. Package Resolution

The provider shall obtain package identity through Metadata Runtime resolution or through a persisted domain reference.

The provider shall not independently search for a preferred package.

---

## 24. Package Acquisition Modes

Supported modes may include:

- package reference returned by resolution;
- signed package retrieval;
- provider-local preloaded package;
- deployment-managed package synchronization;
- direct verified object-store access.

---

## 25. Package Acquisition Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Client as Domain or UI Runtime
    participant Resolver as Metadata Resolver
    participant Provider as Runtime Provider
    participant Delivery as Package Delivery
    participant Store as Package Store

    Client->>Resolver: Resolve artifact context
    Resolver-->>Client: Package and provider binding
    Client->>Provider: Execute using package evidence
    Provider->>Delivery: Request verified package
    Delivery->>Store: Retrieve immutable package
    Store-->>Delivery: Package bytes
    Delivery-->>Provider: Package plus integrity metadata
    Provider->>Provider: Verify and load
    Provider-->>Client: Execution result
```

---

## 26. Provider-Local Cache

Providers may cache verified package content.

Cache keys shall include:

- package ID;
- package hash;
- provider version;
- parser or plan version where applicable.

---

## 27. Preloading

Providers may preload:

- active packages;
- scheduled packages;
- rollback packages;
- common baseline packages.

Preload is driven by authoritative lifecycle events.

---

## 28. Package Freshness

Because packages are immutable, freshness means:

- current activation binding;
- current revocation status;
- current provider compatibility;
- current tenant entitlement.

The package bytes themselves do not become newer in place.

---

# Part VI — Package Verification

---

## 29. Provider Verification Responsibilities

Before first use, a provider shall verify:

- package ID;
- package hash;
- manifest hash;
- relevant entry hashes;
- supported manifest version;
- supported schema;
- supported components;
- provider binding;
- tenant scope;
- package lifecycle evidence.

---

## 30. Verification Cache

Verification results may be cached by:

```text
packageId + packageHash + providerVersion
```

A provider-status or security-policy generation may invalidate the result.

---

## 31. Verification Failure

Verification failure shall:

- block execution;
- emit telemetry;
- record package and provider context;
- avoid partial execution;
- return a normalized failure;
- notify operations when severity requires.

---

## 32. Package Revocation Check

Providers shall receive or query revocation generation.

A locally cached package shall not continue indefinitely after revocation.

---

# Part VII — Execution Request Contract

---

## 33. Standard Execution Context

A provider execution request should include:

```text
tenantId
environment
packageId
packageHash
activationId
resolutionId
artifactId
artifactVersion
effectiveAt
correlationId
requestId
callerServiceId
locale
timezone
channel
jurisdiction
executionInput
```

---

## 34. Trusted Package Evidence

The provider shall validate that:

- package evidence came from an authorized resolver or owning domain record;
- tenant matches;
- environment matches;
- package hash matches;
- provider binding matches.

---

## 35. Execution Input

Execution input is provider-specific.

It shall have:

- versioned schema;
- size limit;
- classification;
- validation;
- tenant context;
- documented required and optional fields.

---

## 36. Execution Output

Execution output shall have:

- versioned schema;
- status;
- result;
- reason codes;
- warnings;
- package evidence;
- provider evidence;
- correlation;
- timing;
- side-effect evidence where applicable.

---

## 37. Standard Execution Evidence

A provider should return or emit:

```text
providerId
providerVersion
contractVersion
packageId
packageHash
activationId
artifactId
artifactVersion
executionId
startedAt
completedAt
outcome
reasonCodes
correlationId
```

---

# Part VIII — Execution Modes

---

## 38. Execution Mode Categories

Provider execution modes may include:

- PURE_EVALUATION;
- RENDERING;
- TRANSFORMATION;
- DOMAIN_COMMAND_REQUEST;
- EXTERNAL_OPERATION;
- HUMAN_TASK_COORDINATION;
- LONG_RUNNING_WORKFLOW;
- AI_INFERENCE;
- REPORT_GENERATION.

---

## 39. Pure Evaluation

Examples:

- expression evaluation;
- rule evaluation;
- decision table evaluation.

Characteristics:

- no external side effects;
- deterministic where required;
- safe retry;
- easy preview.

---

## 40. Rendering

Examples:

- form rendering;
- document rendering;
- notification content rendering.

Characteristics:

- output generation;
- may access reference data;
- should remain side-effect free until delivery.

---

## 41. Transformation

Examples:

- mapping;
- canonical-data conversion;
- template binding.

Characteristics:

- input to output;
- no domain mutation;
- deterministic where practical.

---

## 42. Domain Command Request

A provider may request an authenticated REST command to an owning domain service.

Examples:

- issue policy;
- create endorsement;
- register claim;
- create invoice;
- update case status.

The domain service:

- authenticates;
- authorizes;
- validates invariants;
- persists;
- emits domain events;
- returns result.

---

## 43. External Operation

Examples:

- partner API call;
- payment-provider call;
- document-delivery call;
- notification delivery.

External operations require:

- idempotency;
- timeout;
- retry;
- error normalization;
- secret access;
- audit;
- preview suppression.

---

## 44. Long-Running Workflow

Temporal may execute long-running workflows.

Workflow code shall be deterministic.

I/O shall occur through Activities.

Metadata Runtime resolves the workflow package.

The Workflow Engine owns execution state but not domain state.

---

## 45. AI Inference

AI providers shall use:

- approved model;
- approved use case;
- tenant-scoped context;
- minimized data;
- policy enforcement;
- output validation;
- provenance;
- human review for high-impact use cases.

---

# Part IX — Domain Command Boundary

---

## 46. Domain Ownership

A Runtime Provider shall not:

- write directly to another domain’s database;
- bypass domain authorization;
- create domain events directly on behalf of another service;
- mutate domain state through shared tables;
- encode hidden domain invariants solely in metadata.

---

## 47. Command Contract

A domain command request should include:

```text
commandId
commandType
tenantId
domainAggregateId
expectedVersion
idempotencyKey
requestedByService
metadataEvidence
payload
correlationId
```

---

## 48. Metadata Evidence in Commands

The command may include:

```text
packageId
packageHash
activationId
artifactId
artifactVersion
providerId
providerVersion
resolutionId
```

This supports traceability.

---

## 49. Command Rejection

Domain services may reject commands for:

- invariant violation;
- authorization failure;
- stale aggregate version;
- invalid state transition;
- duplicate request;
- unsupported metadata version;
- tenant mismatch.

The provider shall preserve the domain error without rewriting domain meaning.

---

## 50. Command Idempotency

Providers shall use stable idempotency keys for retried commands.

---

# Part X — Tenant and Security Contract

---

## 51. Tenant Context

Every provider execution shall include trusted tenant context.

The provider shall never infer tenant solely from package content.

---

## 52. Tenant Isolation

Tenant isolation applies to:

- package cache;
- execution input;
- execution output;
- secrets;
- external endpoints;
- logs;
- metrics;
- temporary files;
- workflow state;
- document output;
- AI context.

---

## 53. Service Authentication

Providers authenticate to:

- Metadata Runtime;
- secret stores;
- domain services;
- Integration Hub;
- Audit Service;
- object storage.

Separate service identities should be used where privilege differs.

---

## 54. Secret Access

Providers retrieve actual secret values from approved secret stores.

The package contains only:

- secret reference;
- purpose;
- provider;
- environment scope.

---

## 55. Secret Caching

Secret caching shall be:

- short-lived;
- encrypted where applicable;
- tenant-scoped;
- rotated;
- never logged;
- invalidated on revocation.

---

## 56. Data Minimization

Providers shall request and process only required data.

---

## 57. Sensitive Output

Sensitive output shall be:

- classified;
- protected in transit;
- protected at rest;
- masked in logs;
- subject to retention;
- tenant-scoped.

---

# Part XI — Determinism and Replay

---

## 58. Determinism Declaration

Each provider shall declare whether execution is:

- deterministic;
- conditionally deterministic;
- non-deterministic.

---

## 59. Deterministic Providers

Rule, decision, expression, mapping, and workflow-definition evaluation should be deterministic given:

- package;
- input;
- reference-data version;
- provider version;
- execution policy.

---

## 60. Reference Data

If reference data influences execution, the provider shall identify:

- reference-data package;
- version;
- hash;
- effective time.

---

## 61. Time and Randomness

Time and randomness shall be controlled.

Providers should accept:

- effective time;
- seeded randomness where needed;
- trusted clock abstraction.

---

## 62. Workflow Determinism

Temporal workflow code shall:

- avoid direct I/O;
- avoid non-deterministic APIs;
- use Activities for I/O;
- version workflow changes safely;
- preserve replay compatibility.

---

## 63. Replay Evidence

Replay should preserve:

- package evidence;
- provider version;
- input hash;
- reference-data version;
- execution policy;
- output hash.

---

# Part XII — Error Contract

---

## 64. Error Categories

Provider errors should use categories such as:

- INPUT_INVALID;
- PACKAGE_INVALID;
- PACKAGE_UNSUPPORTED;
- PROVIDER_INCOMPATIBLE;
- TENANT_UNAUTHORIZED;
- EXECUTION_REJECTED;
- DOMAIN_COMMAND_REJECTED;
- EXTERNAL_DEPENDENCY_FAILED;
- TIMEOUT;
- RATE_LIMITED;
- TEMPORARILY_UNAVAILABLE;
- INTERNAL_FAILURE.

---

## 65. Error Envelope

A standard provider error should include:

```text
errorCode
errorCategory
title
detail
retryable
fieldErrors
reasonCodes
packageId
providerId
executionId
correlationId
```

---

## 66. Error Stability

Error codes are stable contracts.

Human-readable messages may evolve and localize.

---

## 67. Internal Error Protection

Providers shall not expose:

- stack traces;
- secret values;
- internal database details;
- unmasked external-provider responses;
- security-policy internals.

---

## 68. Partial Failure

For batch or composite execution, the provider shall define:

- atomic;
- per-item partial success;
- best effort;
- compensation required.

---

# Part XIII — Retry, Timeout, and Idempotency

---

## 69. Retry Principles

Retry is allowed only when:

- operation is idempotent;
- duplicate effects are prevented;
- dependency failure is transient;
- timeout policy permits;
- retry count is bounded.

---

## 70. Retry Policy

Retry policy should declare:

```text
maximumAttempts
initialDelay
maximumDelay
backoffStrategy
jitter
retryableErrors
nonRetryableErrors
```

---

## 71. Timeout Policy

Timeouts shall be explicit for:

- package retrieval;
- domain commands;
- external operations;
- AI inference;
- document rendering;
- mapping;
- provider execution.

---

## 72. Idempotency

Side-effecting providers shall support:

- stable idempotency key;
- request hash;
- result replay;
- duplicate detection;
- retention period.

---

## 73. Circuit Breaker and Bulkhead

Resilience4j may provide:

- circuit breaker;
- timeout;
- retry;
- bulkhead;
- rate limiter.

Policies shall be dependency-specific.

---

# Part XIV — Preview and Simulation Contract

---

## 74. Preview Mode

Providers shall support preview where declared.

Preview mode shall:

- use exact draft or published package snapshot;
- use synthetic or masked data;
- suppress production side effects;
- use sandbox providers;
- produce trace;
- produce assertions;
- preserve tenant scope.

---

## 75. Side-Effect Suppression

In preview:

- domain commands are simulated;
- external calls are mocked or sandboxed;
- notifications are not delivered to real recipients;
- payments are not initiated;
- production workflow state is not created;
- secret use is minimized.

---

## 76. Preview Trace

A preview trace may include:

- step;
- input summary;
- output summary;
- rule outcome;
- decision reason;
- mocked command;
- mocked external call;
- warning;
- duration.

---

## 77. Preview Fidelity

Preview should use the same provider semantics as production wherever practical.

Mocking should replace external effects, not execution logic.

---

# Part XV — Health and Readiness

---

## 78. Health Model

A provider should expose:

- liveness;
- readiness;
- dependency health;
- package-cache health;
- compatibility state;
- queue depth;
- degraded mode.

---

## 79. Liveness

Liveness answers whether the process should be restarted.

---

## 80. Readiness

Readiness answers whether the provider can accept execution.

Readiness may depend on:

- package cache initialization;
- required database;
- secret store;
- object storage;
- domain-service dependencies;
- workflow workers;
- external providers.

---

## 81. Compatibility Readiness

A provider may be healthy but incompatible with a package.

Health and compatibility are separate.

---

## 82. Degraded Readiness

A provider may expose degraded state when:

- optional dependency is unavailable;
- local cache is rebuilding;
- fallback provider is active;
- external operation is limited.

---

# Part XVI — Observability

---

## 83. Metrics

Providers should emit:

- execution rate;
- success rate;
- failure rate;
- latency;
- package-load rate;
- package-cache hit rate;
- package-verification failure;
- unsupported schema;
- unsupported component;
- domain-command rejection;
- external dependency failure;
- retry count;
- timeout count;
- tenant rate;
- provider-version distribution.

---

## 84. Traces

Trace spans should cover:

- request validation;
- package acquisition;
- package verification;
- plan loading;
- execution;
- domain command;
- external operation;
- result serialization.

---

## 85. Structured Logs

Logs may include:

- provider ID;
- provider version;
- tenant;
- package ID;
- activation ID;
- artifact ID;
- execution ID;
- outcome;
- reason code;
- correlation.

Execution input and output shall not be logged by default.

---

## 86. Audit

Audit may be required for:

- side-effecting operation;
- provider fallback;
- privileged package inspection;
- secret access;
- manual retry;
- emergency override;
- AI high-impact inference;
- workflow administrative action.

---

## 87. Provider Dashboard

A dashboard should show:

- health;
- readiness;
- version inventory;
- package compatibility;
- execution latency;
- errors;
- dependency health;
- retry;
- timeout;
- tenant impact;
- deployment status.

---

# Part XVII — Provider Lifecycle

---

## 88. Lifecycle States

Recommended states:

- PROPOSED;
- REGISTERED;
- CERTIFIED;
- ACTIVE;
- DEPRECATED;
- SUSPENDED;
- RETIRED.

---

## 89. Proposed

The provider contract is under review.

---

## 90. Registered

Provider metadata exists but production activation is not yet permitted.

---

## 91. Certified

Contract, security, quality, and operational certification passed.

---

## 92. Active

The provider may be bound to new packages and activations.

---

## 93. Deprecated

Existing packages may continue.

New package binding should be discouraged or blocked by policy.

---

## 94. Suspended

Provider use is temporarily blocked.

---

## 95. Retired

Provider is no longer eligible.

Historical evidence remains.

---

## 96. Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> PROPOSED
    PROPOSED --> REGISTERED
    REGISTERED --> CERTIFIED
    CERTIFIED --> ACTIVE
    ACTIVE --> DEPRECATED
    ACTIVE --> SUSPENDED
    SUSPENDED --> ACTIVE
    SUSPENDED --> RETIRED
    DEPRECATED --> RETIRED
    RETIRED --> [*]
```

---

# Part XVIII — Provider Fallback

---

## 97. Fallback Principle

Fallback to another provider is allowed only when explicitly certified.

---

## 98. Fallback Declaration

A package or provider policy may declare:

```text
primaryProviderId
fallbackProviderId
equivalenceClass
supportedArtifacts
behavioralDifferences
activationPolicy
auditRequired
```

---

## 99. Fallback Preconditions

Fallback requires:

- provider compatibility;
- equivalent contract;
- tenant approval;
- environment approval;
- operational policy;
- package support;
- audit;
- observability.

---

## 100. Prohibited Fallback

Do not fallback when:

- semantics differ materially;
- side-effect behavior differs;
- output schema differs;
- security level is lower;
- tenant isolation mode is unsupported;
- package explicitly forbids fallback.

---

# Part XIX — Upgrade and Migration

---

## 101. Provider Upgrade

A provider upgrade requires:

- new immutable provider version;
- compatibility matrix;
- contract tests;
- package inventory;
- canary or staged rollout;
- rollback version;
- migration where required;
- operations readiness.

---

## 102. Package Impact Analysis

Before upgrade, identify:

- active packages;
- scheduled packages;
- deprecated packages;
- tenant overlays;
- incompatible schemas;
- incompatible components;
- long-running workflow executions.

---

## 103. Workflow Upgrade

Long-running workflows require special handling:

- workflow code versioning;
- compatible replay;
- worker routing;
- migration or continue-as-new strategy;
- package evidence preservation.

---

## 104. Provider Rollback

Provider rollback shall preserve:

- package compatibility;
- contract compatibility;
- workflow replay compatibility;
- tenant scope;
- execution evidence.

---

## 105. Schema Migration

If a provider drops support for an old schema:

- old provider remains available for retained packages;
- packages are migrated and republished;
- provider retirement waits for inventory clearance;
- historical replay remains supported according to policy.

---

# Part XX — Provider APIs

---

## 106. Provider Registry APIs

Representative operations:

```text
POST /api/metadata-runtime/v1/provider-versions
GET /api/metadata-runtime/v1/providers
GET /api/metadata-runtime/v1/providers/{providerId}/versions/{version}
POST /api/metadata-runtime/v1/providers/{providerId}/versions/{version}/commands/certify
POST /api/metadata-runtime/v1/providers/{providerId}/versions/{version}/commands/activate
POST /api/metadata-runtime/v1/providers/{providerId}/versions/{version}/commands/deprecate
POST /api/metadata-runtime/v1/providers/{providerId}/versions/{version}/commands/suspend
POST /api/metadata-runtime/v1/provider-compatibility-evaluations
```

---

## 107. Execution APIs

Provider-specific REST APIs may expose:

```text
POST /api/form-runtime/v1/renders
POST /api/rule-engine/v1/evaluations
POST /api/decision-engine/v1/decisions
POST /api/document-service/v1/renders
POST /api/mapping-runtime/v1/transformations
```

Workflow execution may use dedicated REST command APIs around Temporal workers.

---

## 108. Package Evidence Headers

Providers may accept standard headers or request fields for:

- tenant;
- package ID;
- package hash;
- activation ID;
- resolution ID;
- correlation.

The exact format shall be standardized.

---

## 109. Error Contract

Provider APIs shall use standard Problem Details-compatible errors.

---

## 110. OpenAPI

Every provider REST API shall publish governed OpenAPI.

---

# Part XXI — Provider Events

---

## 111. Provider Lifecycle Events

Representative events:

- ProviderVersionRegistered;
- ProviderVersionCertified;
- ProviderVersionActivated;
- ProviderVersionDeprecated;
- ProviderVersionSuspended;
- ProviderVersionRetired;
- ProviderCompatibilityChanged.

---

## 112. Execution Events

Durable execution events should be used selectively.

Examples:

- WorkflowStarted;
- WorkflowCompleted;
- WorkflowFailed;
- DomainCommandRequested;
- ExternalOperationFailed;
- DocumentRendered;
- NotificationDeliveryRequested.

High-volume pure evaluations should generally use telemetry rather than durable events unless business significance requires events.

---

## 113. Event Envelope

```text
eventId
eventType
eventVersion
occurredAt
tenantId
providerId
providerVersion
packageId
activationId
executionId
correlationId
reasonCode
```

---

# Part XXII — Deployment Architecture

---

## 114. Deployment Models

A provider may deploy as:

- independent service;
- independent worker;
- module within a platform service;
- domain-owned service;
- sidecar-like local runtime only when approved;
- external managed provider behind Integration Hub.

---

## 115. Initial Deployment

Initial deployment should favor operational simplicity.

Examples:

- Form Runtime in one service;
- Rule and Decision Engine in one service if boundaries remain explicit;
- Workflow workers as separate deployables;
- Mapping Runtime within Integration Hub (Hub module; **not** a Metadata Runtime Provider Registry entry — ADR-022);
- Document and Notification as separate services where side effects differ.

---

## 116. Docker Packaging

Providers shall use immutable Docker images.

Images shall include:

- build metadata;
- health endpoints;
- OpenTelemetry;
- secure defaults;
- no embedded secrets.

---

## 117. Docker Compose Baseline

Docker Compose may host initial development, integration, and controlled production deployments where suitable.

A future cluster orchestrator requires ADR and measurable need.

---

## 118. Scaling

Providers may scale by:

- request volume;
- artifact type;
- tenant;
- workflow task queue;
- external dependency;
- document-rendering load;
- AI inference load.

---

## 119. Isolation

High-risk providers may require:

- separate database;
- separate service identity;
- separate network policy;
- separate tenant deployment;
- stricter rate limits;
- dedicated support.

---

# Part XXIII — Certification

---

## 120. Certification Purpose

A provider version cannot become Active until certification passes.

---

## 121. Certification Areas

Certification shall cover:

- contract;
- schema compatibility;
- component compatibility;
- package verification;
- tenant isolation;
- security;
- secrets;
- side effects;
- idempotency;
- retry;
- errors;
- health;
- observability;
- performance;
- resilience;
- upgrade;
- rollback;
- documentation.

---

## 122. Golden Package Set

Each provider shall test against:

- minimal valid package;
- complex valid package;
- unsupported schema;
- unsupported component;
- corrupted package;
- revoked package;
- tenant package;
- overlay package;
- legacy package;
- large package.

---

## 123. Contract Test Kit

The platform should provide a reusable provider test kit.

```mermaid
flowchart LR
    Register["Registration"]
    Compatibility["Compatibility"]
    Load["Package Load"]
    Verify["Integrity Verification"]
    Execute["Execution"]
    Tenant["Tenant Isolation"]
    Failure["Failure Semantics"]
    Health["Health and Telemetry"]
    Upgrade["Upgrade and Rollback"]
    Certify["Certification"]

    Register --> Compatibility --> Load --> Verify --> Execute --> Tenant --> Failure --> Health --> Upgrade --> Certify
```

---

## 124. Side-Effect Certification

Side-effecting providers require evidence for:

- idempotency;
- duplicate prevention;
- timeout;
- retry;
- audit;
- preview suppression;
- compensation;
- domain-command ownership;
- external-provider sandboxing.

---

# Part XXIV — Testing

---

## 125. Test Categories

- provider registration tests;
- compatibility tests;
- package-load tests;
- integrity tests;
- schema tests;
- component tests;
- tenant-isolation tests;
- execution tests;
- determinism tests;
- error tests;
- retry tests;
- idempotency tests;
- secret tests;
- domain-command contract tests;
- preview tests;
- health tests;
- observability tests;
- performance tests;
- resilience tests;
- upgrade tests;
- rollback tests.

---

## 126. Negative Tests

Tests shall attempt:

- execute unregistered provider;
- load unsupported package;
- use wrong package hash;
- cross-tenant package cache;
- execute revoked package;
- use unsupported component;
- access secret outside tenant;
- retry non-idempotent operation;
- bypass domain service;
- perform real side effect in preview;
- use fallback without certification;
- expose stack trace.

---

## 127. Determinism Tests

For deterministic providers, identical:

- package;
- provider version;
- input;
- reference data;
- effective time;
- policy;

shall produce equivalent output and reason codes.

---

## 128. Performance Tests

Measure:

- package load;
- first execution;
- warm execution;
- cache hit;
- large artifact;
- concurrent tenant load;
- external dependency latency;
- workflow throughput;
- document-rendering throughput.

---

## 129. Resilience Tests

Inject:

- Metadata Runtime timeout;
- package-store timeout;
- secret-store failure;
- domain-service timeout;
- external-provider failure;
- Kafka interruption;
- Redis loss;
- worker restart;
- partial network failure.

---

## 130. Architecture Fitness Functions

Automated controls should verify:

- providers execute only resolved or persisted package evidence;
- package hash is verified before use;
- provider compatibility is checked;
- tenant context is mandatory;
- provider caches are tenant-safe;
- packages are immutable;
- providers do not read Product Studio drafts;
- domain mutations use owning service commands;
- preview suppresses production side effects;
- side-effecting operations use idempotency;
- provider APIs appear in OpenAPI;
- provider lifecycle changes emit audit and events;
- every Active provider version has certification evidence.

---

# Part XXV — Governance

---

## 131. Ownership

Named owners are required for:

- provider registry;
- provider contract;
- provider implementation;
- compatibility matrix;
- security;
- operations;
- certification;
- deprecation;
- retirement;
- package migration.

---

## 132. New Provider Admission

A new provider requires:

- business purpose;
- artifact types;
- contract version;
- schemas;
- components;
- side-effect classification;
- tenant model;
- security model;
- health model;
- test pack;
- operational owner;
- retirement strategy.

---

## 133. Contract Change

A breaking contract change requires:

- new contract version;
- compatibility plan;
- provider upgrade;
- package impact analysis;
- OpenAPI update;
- migration;
- test evidence;
- governance approval.

---

## 134. Capability Change

A capability change requires:

- manifest update;
- compatibility update;
- package impact;
- certification;
- documentation.

---

## 135. Exception Governance

Exceptions require:

- reason;
- risk assessment;
- compensating control;
- owner;
- expiry;
- approval;
- audit.

---

# Part XXVI — Risks and Trade-Offs

---

## 136. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| PRV-001 | Provider selects packages independently | Version drift | Resolve-before-execute contract |
| PRV-002 | Provider skips integrity verification | Tampering risk | Mandatory verification |
| PRV-003 | Provider supports schema implicitly | Runtime failure | Explicit compatibility matrix |
| PRV-004 | Provider cache is not tenant-safe | Cross-tenant exposure | Tenant-aware cache design |
| PRV-005 | Provider writes domain state directly | Boundary violation | Domain command contract |
| PRV-006 | Preview triggers production side effects | Operational incident | Side-effect suppression tests |
| PRV-007 | Provider fallback is uncertified | Inconsistent behavior | Certified equivalence |
| PRV-008 | Provider upgrade breaks old packages | Historical failure | Versioned support and inventory |
| PRV-009 | Workflow code becomes non-deterministic | Replay failure | Deterministic workflow rules |
| PRV-010 | Errors expose internal details | Security risk | Standard error envelope |
| PRV-011 | Secret values enter packages | Credential leak | Secret references only |
| PRV-012 | Provider health is confused with compatibility | Wrong diagnosis | Separate health and compatibility |

---

## 137. Trade-Offs

### 137.1 Independent Provider Services versus Shared Runtime

Independent services improve isolation and ownership.

Shared runtime reduces operational overhead.

The choice depends on side effects, scaling, and ownership.

### 137.2 Exact Provider Version versus Compatible Range

Exact binding improves predictability.

Compatible ranges improve operational flexibility.

High-risk providers should prefer exact binding.

### 137.3 Provider-Local Cache versus Central Delivery

Local cache improves latency and resilience.

Central delivery simplifies authorization and invalidation.

### 137.4 Rich Execution Output versus Stable Contracts

Rich output improves diagnostics.

Stable versioned output protects consumers.

### 137.5 Provider Fallback versus Controlled Failure

Fallback improves availability.

Controlled failure may be safer when semantics differ.

---

# Part XXVII — Decisions Confirmed

---

## 138. Runtime Provider Contract Decisions

This document confirms:

1. Metadata Runtime resolves packages and providers execute them.
2. Providers never select arbitrary package versions.
3. Provider identity, version, and contract version are separate.
4. Supported artifact, schema, component, and capability ranges are explicit.
5. Providers verify package integrity before use.
6. Every execution preserves tenant and package evidence.
7. Providers do not bypass domain-service ownership.
8. Side-effecting operations require idempotency and audit.
9. Preview suppresses production side effects.
10. Deterministic providers declare and test determinism.
11. Health and compatibility are separate.
12. Provider fallback requires certification.
13. Provider upgrades preserve package and historical compatibility.
14. Active provider versions require certification evidence.
15. Provider APIs use REST and governed OpenAPI.

---

# Part XXVIII — Follow-On Documents

---

## 139. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/07-cache-architecture.md`
2. `metadata-runtime/08-security-model.md`
3. `metadata-runtime/09-data-model.md`
4. `metadata-runtime/10-api-contracts.md`
5. `metadata-runtime/11-observability-and-operations.md`
6. `metadata-runtime/12-test-strategy.md`
7. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXIX — Review and Approval

---

## 140. Review Questions

1. Is the provider boundary clear?
2. Are provider identity and registration complete?
3. Are artifact, schema, and component compatibility explicit?
4. Is package acquisition safe?
5. Is package verification sufficient?
6. Is the execution request contract complete?
7. Are execution modes classified correctly?
8. Is domain ownership preserved?
9. Are tenant and secret boundaries complete?
10. Is determinism defined sufficiently?
11. Are errors stable and safe?
12. Are retry and idempotency rules complete?
13. Is preview behavior safe?
14. Are health and observability sufficient?
15. Is provider lifecycle complete?
16. Is fallback governed?
17. Are upgrade and migration controls sufficient?
18. Are APIs and events complete?
19. Are certification and tests enforceable?
20. Is the next document sequence correct?

---

## 141. Approval Criteria

This document may move from `Draft` to `Review` when:

- provider definition;
- identity;
- registration;
- artifact support;
- package acquisition;
- verification;
- execution request;
- execution modes;
- domain boundary;
- tenancy;
- security;
- determinism;
- errors;
- retry;
- preview;
- health;
- observability;
- lifecycle;
- fallback;
- upgrade;
- APIs;
- events;
- deployment;
- certification;
- testing;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Runtime Provider Contract Architect approves;
- Metadata Runtime Platform Architect approves;
- Product Studio Architect approves;
- Domain Service Architects approve;
- Security Architect approves;
- Integration Architect approves;
- Operations Architect approves;
- Quality Architect approves;
- provider-registry ownership is assigned;
- certification ownership is assigned;
- initial provider compatibility matrix is approved;
- required provider-contract ADRs are accepted.

---

## 142. References

### 142.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- Product Studio and platform documents referenced in Section 2;
- future Metadata Runtime documents listed in Section 139.

### 142.2 External References

- OpenAPI Specification
- JSON Schema
- PostgreSQL
- Redis
- Apache Kafka
- Temporal durable-execution principles
- OpenTelemetry
- Resilience4j
- Docker
- Testcontainers
- Domain-Driven Design
