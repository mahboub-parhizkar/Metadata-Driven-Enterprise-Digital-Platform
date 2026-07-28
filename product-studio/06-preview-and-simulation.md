# Product Studio Preview and Simulation
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: PST-PRV-006  
Owner: Product Studio Preview and Simulation Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the preview and simulation architecture of Product Studio within the Metadata-Driven Enterprise Digital Platform.

Preview and simulation allow authorized users to evaluate draft metadata artifacts before publication and production activation.

The capability must provide confidence that a draft behaves as intended while preserving strict design-time and runtime separation.

It shall support:

- visual preview;
- scenario-based simulation;
- rule and decision evaluation;
- expression evaluation;
- workflow path simulation;
- form and journey rendering;
- document and notification rendering;
- integration mapping preview;
- mocked connector execution;
- AI prompt evaluation;
- expected domain-command inspection;
- runtime-compatible trace generation;
- comparison between expected and actual results;
- review and publication evidence.

Preview and simulation shall never become an alternate production runtime.

They shall not:

- issue real policies;
- update claims;
- create financial obligations;
- mutate production aggregates;
- call unrestricted external endpoints;
- send real customer communication unless an approved test provider is selected;
- execute production workflows;
- bypass domain validation;
- bypass tenant isolation;
- use mutable drafts in production request paths.

This document defines:

- preview concepts;
- simulation concepts;
- logical components;
- session lifecycle;
- scenario model;
- dependency resolution;
- runtime-provider adapters;
- mock and sandbox providers;
- side-effect policy;
- data isolation;
- execution traces;
- evidence;
- security;
- tenancy;
- APIs;
- events;
- persistence;
- observability;
- reliability;
- testing;
- governance;
- risks and approval criteria.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- [`03-artifact-model.md`](./03-artifact-model.md)
- [`04-designer-plugin-contract.md`](./04-designer-plugin-contract.md)
- [`05-component-registry.md`](./05-component-registry.md)

It is governed by:

- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/12-integration-principles.md`](../foundation/12-integration-principles.md)
- [`../foundation/15-ai-readiness-principles.md`](../foundation/15-ai-readiness-principles.md)
- [`../foundation/16-low-code-principles.md`](../foundation/16-low-code-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

It aligns with:

- [`../architecture/03-runtime-architecture.md`](../architecture/03-runtime-architecture.md)
- [`../architecture/05-security-architecture.md`](../architecture/05-security-architecture.md)
- [`../architecture/06-data-architecture.md`](../architecture/06-data-architecture.md)
- [`../architecture/07-integration-architecture.md`](../architecture/07-integration-architecture.md)
- [`../architecture/08-observability-architecture.md`](../architecture/08-observability-architecture.md)
- [`../architecture/09-tenancy-architecture.md`](../architecture/09-tenancy-architecture.md)

---

## 3. Audience

Primary readers include:

- Product Studio architects;
- preview and simulation engineers;
- designer-plugin developers;
- runtime-provider owners;
- domain architects;
- workflow engineers;
- Integration Hub engineers;
- AI Gateway engineers;
- security architects;
- data architects;
- QA engineers;
- Product Studio users;
- governance reviewers.

---

## 4. Scope

### 4.1 In Scope

- preview sessions;
- simulation sessions;
- scenario definitions;
- dependency snapshots;
- runtime-compatible evaluation;
- mock and sandbox providers;
- side-effect suppression;
- domain-command inspection;
- workflow simulation;
- integration preview;
- AI preview;
- execution trace;
- result comparison;
- evidence retention;
- security;
- tenancy;
- persistence;
- APIs;
- events;
- observability;
- testing;
- governance.

### 4.2 Out of Scope

- production workflow execution;
- production connector execution;
- final runtime-engine implementation;
- detailed UI wireframes;
- detailed test-data generation algorithms;
- full performance-test implementation;
- final sandbox-provider commercial agreements;
- production incident replay.

---

## 5. Objectives

Preview and simulation shall:

1. Evaluate draft behavior before publication.
2. Use production-compatible semantics where practical.
3. suppress production side effects.
4. preserve exact draft and dependency lineage.
5. support deterministic scenario replay.
6. expose execution traces and reason codes.
7. support tenant-safe test data.
8. support visual and behavioral validation.
9. support review and publication evidence.
10. identify runtime compatibility problems early.
11. support Integration Hub and AI use cases safely.
12. distinguish simulation results from production outcomes.
13. remain observable and auditable.
14. support both synchronous and long-running scenarios.
15. remain independent from production runtime availability where feasible.
16. avoid creating a second implementation of business semantics.
17. support future domains.

---

# Part I — Core Principles

---

## 6. Preview and Simulation Principles

| Principle | Statement |
|---|---|
| Production Semantics, Test Effects | Evaluation should match runtime meaning while side effects remain mocked or sandboxed |
| Drafts Remain Design-Time | Preview does not publish or activate a draft |
| Exact Snapshot | Every execution binds to one draft revision and one dependency snapshot |
| No Production Mutation | Preview cannot modify production business state |
| Tenant Isolation Continues | Preview data, traces, and providers are tenant-scoped |
| External Systems Are Controlled | Connector calls use mocks or approved sandboxes |
| Results Are Explainable | The system exposes decisions, paths, bindings, and reason codes |
| Evidence Is Reproducible | Saved evidence includes versions, inputs, and provider behavior |
| Failures Are Visible | Provider, validation, compatibility, and timeout failures are explicit |
| Runtime Is Authoritative | Preview cannot override runtime or domain-service rules |
| Sensitive Data Is Minimized | Synthetic or masked data is preferred |
| Human Review Remains Required | Successful simulation does not itself approve publication |
| Resource Use Is Bounded | Sessions have time, size, and concurrency limits |
| Mock Behavior Is Versioned | Mock and sandbox responses are controlled and traceable |
| Comparison Is First-Class | Expected and actual outcomes can be compared structurally |

---

# Part II — Concepts

---

## 7. Preview

Preview is an interactive design-time representation of one artifact or one focused behavior.

Examples:

- render a form;
- show conditional visibility;
- evaluate one rule;
- render one document;
- preview one mapping;
- evaluate one AI prompt;
- display a workflow diagram.

Preview is usually short-lived and user-driven.

---

## 8. Simulation

Simulation evaluates a scenario that may span multiple components, artifacts, states, and providers.

Examples:

- proposal journey from start to underwriting decision;
- endorsement validation and approval path;
- claim registration with document requirements;
- payment request using a mocked provider;
- workflow timer and escalation path;
- AI-assisted triage with human-review requirement.

Simulation may be synchronous or asynchronous depending on complexity.

---

## 9. Scenario

A Scenario is a versioned set of controlled inputs and expected outcomes.

A Scenario may include:

- initial business data;
- user context;
- tenant context;
- locale;
- channel;
- effective date;
- mock provider responses;
- simulated human decisions;
- expected rules;
- expected path;
- expected outputs;
- expected events;
- assertions.

---

## 10. Preview Session

A Preview Session is a short-lived execution context for one draft snapshot.

It records:

- session ID;
- tenant;
- user;
- artifact revision;
- dependency snapshot;
- preview mode;
- provider profile;
- start and expiry;
- status;
- correlation.

---

## 11. Simulation Run

A Simulation Run is one execution of a Scenario against an exact artifact and dependency snapshot.

It records:

- scenario version;
- draft revision;
- provider versions;
- mock profile;
- execution trace;
- output;
- assertions;
- result;
- evidence.

---

## 12. Preview Provider

A Preview Provider adapts an artifact or component to design-time rendering or evaluation.

It may be:

- frontend-only visual renderer;
- backend evaluation adapter;
- runtime-engine preview endpoint;
- mock provider;
- sandbox provider;
- trace renderer.

---

## 13. Mock Provider

A Mock Provider returns controlled deterministic behavior without contacting the real external or domain provider.

Mock behavior is selected by scenario or profile.

---

## 14. Sandbox Provider

A Sandbox Provider is an approved non-production service with test credentials and isolated data.

Sandbox use is more realistic than a mock but introduces availability and external dependency concerns.

---

# Part III — Logical Architecture

---

## 15. Component View

```mermaid
flowchart TB
    subgraph UI["Product Studio Frontend"]
        PreviewUI["Preview UI"]
        ScenarioUI["Scenario Editor"]
        TraceUI["Trace Viewer"]
        CompareUI["Expected versus Actual"]
    end

    subgraph API["Preview and Simulation APIs"]
        SessionAPI["Preview Session API"]
        ScenarioAPI["Scenario API"]
        SimulationAPI["Simulation API"]
        EvidenceAPI["Evidence API"]
    end

    subgraph Core["Preview and Simulation Core"]
        Coordinator["Preview Coordinator"]
        ScenarioEngine["Scenario Coordinator"]
        Snapshot["Snapshot Resolver"]
        Policy["Side-Effect Policy Engine"]
        Trace["Trace Collector"]
        Assert["Assertion Engine"]
        Compare["Comparison Engine"]
    end

    subgraph Providers["Provider Adapters"]
        Form["Form Preview Provider"]
        Rule["Rule and Decision Preview"]
        Workflow["Workflow Simulator"]
        Document["Document Preview"]
        Notification["Notification Preview"]
        Mapping["Mapping Preview"]
        Connector["Mock and Sandbox Connectors"]
        AI["AI Preview Adapter"]
        Domain["Mock Domain Command Adapter"]
    end

    subgraph Stores["Design-Time Stores"]
        Draft["Draft Revision Store"]
        ScenarioStore["Scenario Store"]
        Evidence["Evidence Store"]
        Object["Preview Object Store"]
    end

    UI --> API
    API --> Core
    Snapshot --> Draft
    Core --> Providers
    ScenarioEngine --> ScenarioStore
    Trace --> Evidence
    EvidenceAPI --> Evidence
    Document --> Object
    Notification --> Object
```

---

## 16. Preview Coordinator

The Preview Coordinator owns session-level orchestration.

It:

- validates authorization;
- resolves draft revision;
- resolves dependency snapshot;
- selects provider profile;
- enforces side-effect policy;
- starts provider execution;
- collects trace;
- handles timeout and cancellation;
- returns result;
- stores evidence when requested.

It does not implement every artifact behavior.

---

## 17. Scenario Coordinator

The Scenario Coordinator executes multi-step scenarios.

It may:

- initialize synthetic business state;
- execute multiple providers;
- sequence user actions;
- inject human decisions;
- advance simulated time;
- supply provider responses;
- evaluate assertions;
- create evidence.

---

## 18. Snapshot Resolver

The Snapshot Resolver creates an immutable execution snapshot containing:

- root draft revision;
- exact referenced draft or published versions;
- component versions;
- schemas;
- runtime-provider compatibility;
- tenant overlays;
- locale overlays;
- scenario inputs.

Preview shall never resolve a moving unbounded latest dependency during execution.

---

## 19. Side-Effect Policy Engine

The Side-Effect Policy Engine determines whether each requested action is:

- allowed as pure evaluation;
- allowed through mock;
- allowed through sandbox;
- blocked;
- requires explicit warning;
- requires additional permission.

---

## 20. Trace Collector

The Trace Collector gathers:

- artifact steps;
- component execution;
- input and output summaries;
- rule outcomes;
- decision reason codes;
- workflow transitions;
- mock calls;
- sandbox calls;
- warnings;
- timings;
- validation findings.

Sensitive payload values shall be minimized or redacted.

---

## 21. Assertion Engine

The Assertion Engine evaluates scenario expectations.

Assertions may target:

- output values;
- rule outcomes;
- decision codes;
- workflow states;
- expected commands;
- expected events;
- rendered content;
- validation findings;
- absence of forbidden side effects.

---

## 22. Comparison Engine

The Comparison Engine supports:

- expected versus actual;
- previous simulation versus current simulation;
- artifact version A versus artifact version B;
- tenant baseline versus overlay;
- provider profile A versus provider profile B.

---

# Part IV — Session Lifecycle

---

## 23. Preview Session States

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> Preparing
    Preparing --> Ready
    Ready --> Running
    Running --> Completed
    Running --> Failed
    Running --> Cancelled
    Ready --> Expired
    Completed --> Archived
    Failed --> Archived
    Cancelled --> Archived
    Expired --> Archived
    Archived --> [*]
```

---

## 24. Requested

A user or automated validation requests preview.

The request includes:

- artifact revision;
- tenant;
- mode;
- scenario or input;
- provider profile;
- desired evidence behavior.

---

## 25. Preparing

Preparation performs:

- authorization;
- snapshot resolution;
- compatibility validation;
- side-effect policy evaluation;
- provider availability checks;
- resource reservation.

---

## 26. Ready

The session is prepared and may execute.

Ready sessions expire after a bounded period.

---

## 27. Running

Providers execute under:

- time limit;
- memory limit;
- request limit;
- side-effect policy;
- tenant context;
- trace collection.

---

## 28. Completed

A Completed session contains:

- result;
- trace;
- warnings;
- assertions;
- provider details;
- compatibility details.

---

## 29. Failed

Failure classification shall distinguish:

- invalid draft;
- incompatible dependency;
- provider unavailable;
- sandbox failure;
- timeout;
- assertion failure;
- security denial;
- internal failure.

---

## 30. Cancelled and Expired

Cancellation and expiry shall:

- stop pending work where safe;
- release resources;
- record trace;
- avoid partial evidence ambiguity;
- preserve completed provider calls for diagnosis.

---

# Part V — Scenario Model

---

## 31. Scenario Record

A Scenario should include:

```text
scenarioId
scenarioKey
name
description
artifactType
owner
tenantScope
version
status
initialContext
steps
mockProfile
assertions
tags
createdBy
createdAt
```

---

## 32. Scenario Status

Scenario status may be:

- Draft;
- Active;
- Deprecated;
- Retired.

Active scenarios may be attached to publication policies.

---

## 33. Scenario Step Types

Possible step types include:

- set context;
- provide user input;
- execute artifact;
- trigger component;
- inject domain response;
- inject connector response;
- simulate human decision;
- advance time;
- assert state;
- assert output;
- assert event;
- assert absence of side effect.

---

## 34. Example Scenario

```yaml
scenarioId: motor-proposal-happy-path
version: 1.0.0
initialContext:
  channel: WEB
  locale: en-CA
  effectiveDate: 2026-08-01
steps:
  - type: USER_INPUT
    values:
      vehicleUse: PERSONAL
      driverAge: 42
  - type: EXECUTE_ARTIFACT
    artifactRef: motor-proposal-journey
  - type: INJECT_PROVIDER_RESPONSE
    provider: vehicle-registry-mock
    responseProfile: valid-private-passenger
assertions:
  - path: /decision/outcome
    equals: ELIGIBLE
  - expectedDomainCommand: proposal.create
  - forbiddenProductionSideEffects: true
```

---

## 35. Scenario Versioning

Scenarios are versioned because:

- expected behavior changes;
- mock profiles change;
- product versions evolve;
- regulations change;
- provider contracts change.

A saved evidence record shall identify exact scenario version.

---

## 36. Scenario Reuse

Scenarios may be reused across:

- artifact revisions;
- product versions;
- tenant overlays;
- migration tests;
- regression tests;
- release certification.

Compatibility must be validated before reuse.

---

# Part VI — Dependency Snapshot

---

## 37. Snapshot Contents

A preview snapshot should include:

```text
snapshotId
rootArtifactId
rootRevisionId
rootContentHash
dependencies
componentVersions
schemaVersions
runtimeProviders
overlays
providerProfile
scenarioVersion
createdAt
```

---

## 38. Draft Dependencies

A draft may reference:

- another draft revision;
- published artifact version;
- shared baseline;
- tenant overlay;
- registered component;
- runtime-provider contract.

Every reference is resolved to an exact snapshot.

---

## 39. Snapshot Immutability

Once execution starts, the snapshot is immutable.

A later draft save creates a new preview session or new simulation run.

---

## 40. Snapshot Compatibility

Preparation shall validate:

- schema compatibility;
- plugin compatibility;
- component compatibility;
- runtime-provider availability;
- overlay compatibility;
- tenant policy;
- provider profile compatibility.

---

# Part VII — Runtime-Compatible Semantics

---

## 41. Reuse of Runtime Engines

Where practical, preview shall call the same engine code or engine contract used at runtime, under a preview mode.

Examples:

- Rule Engine preview endpoint;
- Decision Engine preview endpoint;
- Expression Engine evaluation endpoint;
- Document Service preview endpoint;
- Mapping Runtime preview endpoint;
- AI Gateway evaluation endpoint.

This reduces semantic drift.

---

## 42. Preview Mode Contract

A preview-capable runtime provider shall support:

- immutable artifact input;
- tenant-safe context;
- side-effect policy;
- trace output;
- deterministic test options;
- bounded execution;
- explicit preview marker;
- no production mutation.

---

## 43. Domain Services

Domain services remain authoritative for invariants.

Preview may use one of these approaches:

1. pure validation endpoint;
2. dry-run command endpoint;
3. mock domain adapter based on registered contract;
4. isolated sandbox domain service.

Direct database simulation is prohibited.

---

## 44. Semantic Drift Detection

The platform should compare preview and runtime behavior through:

- shared contract tests;
- golden scenarios;
- provider certification;
- production-compatible engine libraries;
- version compatibility;
- trace comparison.

---

# Part VIII — Side-Effect Control

---

## 45. Side-Effect Classes

Preview applies the component side-effect classes defined by the Component Registry.

| Class | Preview Handling |
|---|---|
| `NONE` | Execute directly in controlled evaluator |
| `READ_ONLY` | Use approved sandbox, snapshot, or mock |
| `DOMAIN_COMMAND` | Produce expected command or use dry-run endpoint |
| `EXTERNAL_OPERATION` | Use mock or approved sandbox connector |
| `HUMAN_TASK` | Create simulated task only |
| `NOTIFICATION` | Render only or use test recipient provider |
| `DOCUMENT_GENERATION` | Generate preview object with watermark |
| `AI_TOOL_OPERATION` | Use AI Gateway preview policy |
| `ADMINISTRATIVE` | Block by default |

---

## 46. Production Mutation Guard

Every preview request shall carry an explicit preview marker.

Receiving providers shall independently reject production mutation when preview mode is active.

The Preview Coordinator alone is not the only control.

---

## 47. Dry-Run Domain Command

A dry-run command may return:

- validation result;
- expected state transition;
- expected events;
- reason codes;
- calculated values;
- warnings.

It shall not commit state.

---

## 48. Notification Preview

Notification preview may:

- render template;
- resolve test recipient;
- show subject and body;
- validate localization;
- produce safe test delivery.

It shall not send to real customer recipients by default.

---

## 49. Document Preview

Preview documents shall be:

- watermarked;
- stored in a design-time namespace;
- short-lived;
- tenant-scoped;
- excluded from production document history;
- clearly labeled as non-authoritative.

---

## 50. Administrative Actions

Administrative components are blocked in simulation unless a dedicated controlled exercise environment is used.

---

# Part IX — Mock and Sandbox Providers

---

## 51. Mock Profile

A Mock Profile defines deterministic provider behavior.

It may include:

```text
mockProfileId
providerId
operation
version
responseRules
latencyProfile
failureProfile
owner
status
```

---

## 52. Mock Response Rules

Mock responses may be selected by:

- scenario step;
- input match;
- explicit profile;
- sequence number;
- failure-injection rule.

---

## 53. Failure Injection

Simulation should support controlled injection of:

- timeout;
- retryable error;
- business rejection;
- malformed response;
- rate limit;
- partial availability;
- delayed callback;
- duplicate callback.

---

## 54. Sandbox Provider Registration

A sandbox provider shall define:

- provider ID;
- endpoint reference;
- credential reference;
- tenant policy;
- allowed operations;
- data policy;
- availability;
- rate limit;
- support owner;
- cleanup policy.

---

## 55. Sandbox Data

Sandbox data shall be:

- synthetic or approved test data;
- non-production;
- tenant-scoped;
- periodically cleaned;
- clearly distinguishable from production.

---

## 56. Mock Versioning

Mock behavior shall be versioned because changed mock behavior can alter simulation outcomes.

---

# Part X — Form and Journey Preview

---

## 57. Form Preview

Form preview shall support:

- layout;
- labels;
- localization;
- validation;
- conditional visibility;
- calculated fields;
- accessibility;
- responsive behavior;
- field bindings;
- stage transitions.

---

## 58. Journey Preview

Journey preview may show:

- current stage;
- next allowed stages;
- required data;
- validation blockers;
- decision results;
- expected domain commands;
- expected documents;
- expected notifications.

---

## 59. Device Profiles

Visual preview may support approved device profiles.

Device profiles are rendering aids and do not replace real browser testing.

---

## 60. Accessibility Preview

Accessibility checks may include:

- focus order;
- labels;
- contrast;
- keyboard navigation;
- error association;
- heading structure.

---

# Part XI — Rule, Decision, and Expression Preview

---

## 61. Rule Preview

Rule preview shall display:

- inputs;
- matched conditions;
- skipped conditions;
- outputs;
- reason codes;
- execution time;
- referenced data;
- rule version.

---

## 62. Decision Table Preview

Decision preview shall show:

- hit policy;
- matched rows;
- non-matched rows where requested;
- output;
- reason codes;
- conflict;
- default behavior.

---

## 63. Expression Preview

Expression preview shall show:

- input types;
- expression version;
- evaluated output;
- type conversion;
- warning;
- failure location.

---

## 64. Determinism

Given the same:

- artifact snapshot;
- inputs;
- reference-data version;
- provider profile;
- time context;

the evaluation should produce the same result unless the artifact explicitly depends on a non-deterministic approved source.

---

# Part XII — Workflow Simulation

---

## 65. Workflow Simulation Purpose

Workflow simulation evaluates paths without starting a production Temporal workflow.

It may use:

- workflow metadata interpreter;
- deterministic simulator;
- isolated test namespace;
- workflow replay tests for code-defined workflows.

---

## 66. Simulated Workflow State

Simulated state may include:

- current step;
- completed steps;
- pending human tasks;
- timers;
- expected Activities;
- mock results;
- compensation path;
- terminal outcome.

---

## 67. Human Task Simulation

A scenario may inject:

- approve;
- reject;
- request information;
- timeout;
- delegate;
- escalate.

No real task is assigned to production users.

---

## 68. Time Simulation

Simulation may advance logical time to test:

- deadlines;
- reminders;
- escalation;
- expiry;
- renewal windows;
- delayed callbacks.

---

## 69. Workflow Activity Preview

Activities are handled through:

- mock domain adapter;
- mock connector;
- test provider;
- dry-run service endpoint.

---

## 70. Code-Defined Workflow Verification

For domain-critical code-defined Temporal workflows, Product Studio simulation may display a conceptual path, but executable verification shall also include workflow replay and worker integration tests.

---

# Part XIII — Integration Preview

---

## 71. Mapping Preview

Mapping preview shall support:

- source payload;
- source validation;
- field mapping;
- transformations;
- reference-data lookup;
- target payload;
- errors;
- mapping version;
- trace.

---

## 72. Connector Preview

Connector preview may use:

- pure mock;
- recorded approved response;
- Integration Hub sandbox;
- provider sandbox.

---

## 73. Credential Handling

Preview uses secret references resolved only by approved backend services.

The frontend never receives secret values.

---

## 74. Callback Simulation

Simulation may inject:

- success callback;
- delayed callback;
- duplicate callback;
- invalid signature;
- mismatched tenant;
- provider business rejection.

---

## 75. Integration Trace

Trace should include:

- connector ID;
- connector version;
- mapping version;
- operation;
- mock or sandbox mode;
- sanitized request summary;
- sanitized response summary;
- retry and failure behavior.

---

# Part XIV — AI Preview

---

## 76. AI Preview Boundary

AI preview shall pass through AI Gateway.

The AI Gateway enforces:

- model allowlist;
- provider allowlist;
- tenant policy;
- prompt version;
- tool policy;
- data classification;
- output validation;
- cost limits;
- audit.

---

## 77. AI Evaluation Inputs

AI preview may include:

- prompt draft;
- system policy;
- synthetic user input;
- approved knowledge sources;
- mock tool results;
- expected output schema;
- evaluation rubric.

---

## 78. AI Output Handling

AI output remains untrusted.

It shall be:

- schema-validated;
- policy-validated;
- labeled as generated;
- compared to expected result;
- reviewed when high impact.

---

## 79. AI Cost and Reproducibility

AI preview evidence shall record:

- model;
- provider;
- prompt version;
- retrieval index version;
- source references;
- token or cost estimate;
- randomness settings where available.

Exact output reproducibility may not always be possible.

The evidence shall state this limitation.

---

## 80. Prompt Injection Testing

Simulation should include scenarios for:

- malicious retrieved content;
- conflicting user instructions;
- tool misuse;
- data-exfiltration attempts;
- invalid structured output.

---

# Part XV — Trace Model

---

## 81. Trace Structure

A simulation trace should include:

```text
traceId
sessionId
simulationRunId
artifactSnapshot
scenarioVersion
steps
providerCalls
warnings
errors
assertions
timing
result
```

---

## 82. Trace Step

A trace step should include:

```text
stepId
parentStepId
stepType
artifactId
componentInstanceId
providerId
startedAt
completedAt
inputSummary
outputSummary
reasonCodes
status
```

---

## 83. Trace Redaction

Trace shall not contain:

- passwords;
- access tokens;
- private keys;
- unrestricted personal data;
- full external payloads by default;
- secret values.

---

## 84. Trace Navigation

The Preview UI should allow navigation from trace step to:

- artifact element;
- component instance;
- rule row;
- workflow step;
- mapping field;
- validation result.

---

## 85. Trace Comparison

Trace comparison may identify:

- new branch;
- removed branch;
- changed decision;
- changed provider call;
- changed output;
- changed timing;
- new warning;
- missing expected event.

---

# Part XVI — Assertion and Comparison Model

---

## 86. Assertion Types

Assertions may include:

- equals;
- not equals;
- contains;
- matches schema;
- within range;
- event exists;
- event absent;
- command exists;
- state reached;
- path executed;
- warning absent;
- production side effect absent.

---

## 87. Assertion Severity

Assertions may be:

- Informational;
- Warning;
- Required;
- Publication Blocking.

Publication policy determines which scenario assertions are mandatory.

---

## 88. Structural Comparison

Structural comparison is preferred over plain text comparison for:

- JSON output;
- form structures;
- rules;
- decisions;
- workflow traces;
- documents with dynamic values.

---

## 89. Tolerance

Comparison may support controlled tolerance for:

- numeric values;
- timestamps;
- ordering where non-semantic;
- AI evaluation scores;
- rendered-layout metrics.

Tolerance must be explicit.

---

# Part XVII — Evidence Model

---

## 90. Simulation Evidence

A saved evidence record should include:

```text
evidenceId
artifactId
revisionId
contentHash
dependencySnapshotId
scenarioId
scenarioVersion
providerProfile
runtimeProviderVersions
startedBy
startedAt
completedAt
result
assertionSummary
traceRef
outputRefs
classification
```

---

## 91. Evidence Binding

Evidence is bound to:

- exact draft revision;
- exact dependency snapshot;
- exact scenario version;
- exact mock or sandbox profile;
- exact provider versions.

A later draft change does not inherit the evidence automatically.

---

## 92. Evidence Uses

Evidence may support:

- review;
- approval;
- publication;
- migration;
- regression;
- audit;
- incident diagnosis;
- release certification.

---

## 93. Evidence Retention

Retention depends on:

- artifact risk;
- publication policy;
- tenant contract;
- classification;
- regulatory need;
- storage cost.

Temporary previews may not require long-term retention.

---

# Part XVIII — Security Architecture

---

## 94. Authentication and Authorization

Preview and simulation require authenticated users.

Permissions may include:

```text
artifact.preview
artifact.simulate
scenario.create
scenario.edit
scenario.execute
scenario.approve
preview.use-sandbox
preview.view-sensitive-trace
preview.export-evidence
```

---

## 95. Side-Effect Authorization

Use of sandbox providers, test notifications, or expensive AI models may require additional permissions.

---

## 96. Data Classification

Session, scenario, trace, and evidence records shall carry classification.

---

## 97. Synthetic Data Preference

Synthetic data is preferred.

Masked data may be used only under approved policy.

Production personal data shall not be copied into preview by default.

---

## 98. File Security

Preview file inputs shall enforce:

- allowed type;
- size;
- malware scan;
- tenant scope;
- cleanup;
- safe parsing.

---

## 99. Network Security

Preview providers may access only registered endpoints.

Arbitrary outbound network access is prohibited.

---

## 100. Export Security

Trace or evidence export shall be:

- authorized;
- tenant-scoped;
- classified;
- redacted;
- encrypted where required;
- audited.

---

# Part XIX — Tenant Architecture

---

## 101. Tenant Context

Every session and simulation run shall include trusted tenant context.

---

## 102. Tenant Isolation

Isolation applies to:

- draft snapshot;
- scenario;
- mock profile;
- sandbox credentials;
- traces;
- output objects;
- evidence;
- metrics;
- exports.

---

## 103. Shared Scenario Catalogue

A shared scenario may be published to a governed catalogue.

Tenant users consume it through references and tenant-specific input overlays.

They do not edit the shared source unless authorized.

---

## 104. Tenant Overlay Simulation

Simulation shall support comparison between:

- baseline artifact;
- tenant overlay;
- effective composed artifact.

---

## 105. Cross-Tenant Simulation

Cross-tenant simulation is prohibited by default.

Platform-wide compatibility testing may execute separately under privileged automation and use synthetic tenant contexts.

---

# Part XX — Data and Persistence

---

## 106. Authoritative Stores

Product Studio Preview capability owns:

- sessions;
- scenarios;
- simulation runs;
- mock profiles;
- evidence metadata;
- trace metadata.

Object storage may hold:

- rendered documents;
- notification previews;
- trace attachments;
- exported evidence;
- test files.

---

## 107. PostgreSQL

PostgreSQL is appropriate for:

- session metadata;
- scenario records;
- run status;
- assertions;
- evidence registry;
- provider profiles;
- audit references.

---

## 108. Object Storage

Object storage is appropriate for:

- large traces;
- rendered outputs;
- files;
- document previews;
- exported evidence.

---

## 109. Redis

Redis may support:

- short-lived session state;
- provider-profile cache;
- cancellation coordination;
- rate limiting;
- temporary trace buffering.

Redis is not the authoritative evidence store.

---

## 110. Cleanup

Cleanup policies shall remove:

- expired sessions;
- temporary files;
- unretained traces;
- temporary sandbox data;
- abandoned outputs.

---

# Part XXI — REST API Model

---

## 111. Logical Operations

The capability should expose REST operations for:

- create preview session;
- prepare session;
- execute preview;
- cancel session;
- get session;
- create scenario;
- update scenario;
- version scenario;
- execute scenario;
- get simulation run;
- compare runs;
- save evidence;
- export evidence;
- list mock profiles;
- validate sandbox availability.

---

## 112. Create Session Request

A logical request may include:

```text
artifactId
revisionId
mode
scenarioId
scenarioVersion
providerProfileId
locale
channel
effectiveDate
retainEvidence
```

Tenant and user context come from trusted authentication.

---

## 113. Idempotency

Simulation start may use idempotency keys to prevent duplicate expensive runs.

---

## 114. Error Codes

Representative errors include:

```text
PREVIEW_REVISION_NOT_FOUND
PREVIEW_SNAPSHOT_INCOMPATIBLE
PREVIEW_PROVIDER_UNAVAILABLE
PREVIEW_SIDE_EFFECT_PROHIBITED
PREVIEW_TENANT_MISMATCH
PREVIEW_TIMEOUT
PREVIEW_CANCELLED
SCENARIO_NOT_FOUND
SCENARIO_INCOMPATIBLE
ASSERTION_FAILED
SANDBOX_UNAVAILABLE
EVIDENCE_EXPORT_DENIED
```

---

# Part XXII — Event Model

---

## 115. Events

Representative events include:

- `PreviewSessionCreated`;
- `PreviewSessionCompleted`;
- `PreviewSessionFailed`;
- `SimulationRunStarted`;
- `SimulationRunCompleted`;
- `SimulationRunFailed`;
- `SimulationEvidenceSaved`;
- `SandboxProviderUnavailable`;
- `MandatoryScenarioFailed`.

---

## 116. Event Data

Events should contain:

- session or run ID;
- artifact ID;
- revision ID;
- tenant;
- scenario;
- result;
- correlation;
- occurred time;
- sanitized failure category.

Large trace content shall be referenced rather than embedded.

---

# Part XXIII — Observability

---

## 117. Metrics

Metrics should include:

- sessions created;
- sessions completed;
- sessions failed;
- preparation latency;
- execution latency;
- provider latency;
- assertion failures;
- snapshot incompatibility;
- mock usage;
- sandbox usage;
- AI preview cost;
- trace size;
- evidence storage;
- cancellation;
- timeout.

---

## 118. Tracing

Distributed traces should link:

- Studio request;
- snapshot resolution;
- provider calls;
- mock or sandbox calls;
- assertion evaluation;
- evidence storage.

---

## 119. Dashboards

A Preview and Simulation dashboard should show:

- success rate;
- failure categories;
- mandatory scenario failures;
- provider health;
- sandbox health;
- performance;
- evidence backlog;
- tenant usage;
- AI cost;
- top incompatible dependencies.

---

## 120. Alerts

Alerts may include:

- mandatory scenario failure after platform release;
- provider incompatibility spike;
- sandbox outage;
- evidence-store failure;
- excessive timeout;
- cross-tenant policy violation;
- unexpected production-side-effect attempt.

---

# Part XXIV — Reliability and Resource Control

---

## 121. Timeout

Every session and provider call shall have explicit timeout.

---

## 122. Concurrency

Concurrency limits may apply by:

- tenant;
- user;
- artifact type;
- provider;
- environment;
- AI model;
- sandbox.

---

## 123. Queueing

Long-running simulations may run asynchronously through a controlled job queue or Temporal workflow.

The workflow coordinates design-time execution only.

---

## 124. Cancellation

Cancellation shall stop pending work where supported and prevent new provider steps.

Completed external sandbox operations may require cleanup.

---

## 125. Retry

Retries shall be bounded and error-aware.

Assertion failure and business rejection are not technical retry conditions.

---

## 126. Degraded Mode

When an optional provider is unavailable, policy may allow:

- mock fallback;
- partial preview;
- warning;
- blocked mandatory scenario.

The result shall clearly identify degraded execution.

---

# Part XXV — Testing Strategy

---

## 127. Required Test Categories

- session lifecycle tests;
- snapshot resolution tests;
- dependency compatibility tests;
- side-effect suppression tests;
- mock-provider tests;
- sandbox-provider tests;
- rule and decision preview tests;
- workflow simulation tests;
- mapping preview tests;
- AI preview tests;
- trace redaction tests;
- assertion tests;
- evidence-binding tests;
- tenant-isolation tests;
- timeout and cancellation tests;
- concurrency tests;
- API contract tests;
- event tests;
- observability tests.

---

## 128. Golden Scenarios

Each critical artifact family should maintain golden scenarios for:

- happy path;
- validation failure;
- business rejection;
- provider timeout;
- provider malformed response;
- tenant overlay;
- migration regression;
- security denial;
- rollback candidate.

---

## 129. Side-Effect Safety Tests

Tests shall verify that preview cannot:

- write production databases;
- start production workflows;
- send to real customer recipients;
- call unregistered endpoints;
- use production credentials;
- create authoritative business records.

---

## 130. Runtime Parity Tests

Runtime parity tests compare:

- preview result;
- isolated runtime result;
- contract expectations;
- trace semantics;
- reason codes.

---

## 131. Tenant Tests

Tenant tests shall verify:

- session isolation;
- scenario isolation;
- mock-profile isolation;
- sandbox-credential isolation;
- evidence isolation;
- output-object isolation;
- telemetry access.

---

## 132. Architecture Fitness Functions

Automated controls should verify:

- every run binds to exact revision and dependency snapshot;
- no preview provider has unrestricted production mutation access;
- every side-effecting component has mock, sandbox, dry-run, or block policy;
- every saved evidence record includes provider versions;
- every trace applies redaction;
- every preview object is stored in a design-time namespace;
- every scenario has tenant scope;
- every sandbox credential is referenced, not embedded;
- every mandatory scenario is executed before publication when policy requires;
- every session has timeout and expiry;
- every cross-tenant request is rejected;
- every AI preview passes through AI Gateway.

---

# Part XXVI — Governance

---

## 133. Ownership

Required owners include:

- Preview Platform Owner;
- Scenario Owner;
- Mock Provider Owner;
- Sandbox Provider Owner;
- Runtime Provider Owner;
- Security Owner;
- Domain Owner;
- Support Owner.

---

## 134. Scenario Governance

Mandatory scenarios require:

- owner;
- version;
- applicability;
- expected outcome;
- maintenance schedule;
- retirement policy;
- approval.

---

## 135. Provider Admission

A preview provider, mock, or sandbox requires:

- contract;
- owner;
- security review;
- tenant policy;
- data policy;
- timeout;
- observability;
- test evidence;
- support runbook.

---

## 136. Review Triggers

Review is required for:

- new side-effect class;
- new sandbox provider;
- production-compatible dry-run endpoint;
- new AI preview use case;
- new sensitive data use;
- new cross-artifact simulation;
- new long-running simulation;
- new evidence-retention requirement.

---

# Part XXVII — Representative End-to-End Flow

---

## 137. Motor Product Simulation

```mermaid
sequenceDiagram
    autonumber
    participant Designer
    participant Studio
    participant Snapshot
    participant Simulation
    participant Rule
    participant Decision
    participant DomainMock
    participant ConnectorMock
    participant Evidence

    Designer->>Studio: Execute motor proposal scenario
    Studio->>Snapshot: Resolve draft and dependencies
    Snapshot-->>Studio: Immutable snapshot
    Studio->>Simulation: Start run
    Simulation->>Rule: Evaluate eligibility rules
    Rule-->>Simulation: Rule trace
    Simulation->>Decision: Evaluate underwriting decision
    Decision-->>Simulation: Eligible with reason codes
    Simulation->>ConnectorMock: Simulate vehicle registry lookup
    ConnectorMock-->>Simulation: Valid vehicle response
    Simulation->>DomainMock: Validate expected proposal command
    DomainMock-->>Simulation: Dry-run accepted
    Simulation->>Evidence: Store trace and assertions
    Simulation-->>Designer: Passed with expected outcomes
```

---

## 138. Result Interpretation

A successful simulation means:

- the selected scenario passed;
- the draft snapshot was compatible;
- configured providers behaved as expected;
- assertions passed;
- no prohibited side effect occurred.

It does not mean:

- publication is automatically approved;
- every possible scenario is correct;
- production infrastructure is healthy;
- external providers will behave identically;
- domain governance is complete.

---

# Part XXVIII — Risks and Trade-Offs

---

## 139. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| PRV-001 | Preview semantics diverge from runtime | False confidence | Reuse runtime contracts and parity tests |
| PRV-002 | Preview performs production mutation | Severe operational impact | Layered side-effect controls |
| PRV-003 | Mock behavior is unrealistic | Missed defects | Versioned mocks and sandbox certification |
| PRV-004 | Production data enters preview | Privacy breach | Synthetic data preference |
| PRV-005 | Evidence is not bound to exact revision | Invalid approval evidence | Snapshot-bound evidence |
| PRV-006 | Sandbox outage blocks all design work | Productivity loss | Mock fallback and degraded mode |
| PRV-007 | AI output appears deterministic when it is not | Misleading result | Record model settings and limitations |
| PRV-008 | Trace contains secrets | Security breach | Redaction and scanning |
| PRV-009 | Scenario library becomes outdated | False assurance | Ownership and maintenance policy |
| PRV-010 | Long simulations consume shared resources | Noisy-neighbor effect | Quotas and concurrency controls |
| PRV-011 | Workflow simulation is mistaken for executable proof | Runtime defect | Separate workflow replay and integration tests |
| PRV-012 | Tenant overlay preview uses wrong baseline | Incorrect outcome | Exact composition snapshot |

---

## 140. Trade-Offs

### 140.1 Mock versus Sandbox

Mocks are fast and deterministic.

Sandboxes are more realistic but slower and less reliable.

Both are required for different confidence levels.

### 140.2 Runtime Reuse versus Isolation

Reusing runtime engines improves parity.

Dedicated preview modes and isolated data are required to preserve safety.

### 140.3 Rich Trace versus Data Exposure

Detailed traces improve diagnosis.

Redaction and classification limit sensitive payload capture.

### 140.4 Synchronous versus Asynchronous Execution

Simple previews should remain interactive.

Complex simulations should execute asynchronously with visible progress.

### 140.5 Evidence Retention versus Cost

High-risk publication evidence may require long retention.

Temporary visual previews should expire quickly.

---

# Part XXIX — Decisions Confirmed

---

## 141. Preview and Simulation Decisions

This document confirms:

1. Preview and simulation are design-time capabilities.
2. Every execution binds to an exact draft revision and dependency snapshot.
3. Production side effects are prohibited.
4. Runtime-compatible engine contracts are reused where practical.
5. Domain invariants remain owned by domain services.
6. Side-effecting components require mock, sandbox, dry-run, or block behavior.
7. Mock and sandbox providers are registered and versioned.
8. Scenarios and assertions are versioned.
9. Traces and evidence are tenant-scoped and redacted.
10. Workflow simulation does not replace workflow replay and worker tests.
11. AI preview passes through AI Gateway.
12. Saved evidence is bound to exact provider and scenario versions.
13. Long-running simulations may use Temporal as a design-time coordinator.
14. Preview objects remain separate from production documents and files.
15. Successful simulation does not automatically approve publication.

---

# Part XXX — Follow-On Documents

---

## 142. Planned Documents

The next Product Studio documents are:

1. `product-studio/07-publication-and-promotion.md`
2. `product-studio/08-studio-security-model.md`
3. `product-studio/09-studio-data-model.md`
4. `product-studio/10-studio-api-contracts.md`
5. `product-studio/11-studio-frontend-architecture.md`
6. `product-studio/12-studio-test-strategy.md`
7. `product-studio/13-studio-delivery-roadmap.md`

---

# Part XXXI — Review and Approval

---

## 143. Review Questions

1. Are preview and simulation clearly separated from production runtime?
2. Is the session lifecycle complete?
3. Is the scenario model sufficiently expressive?
4. Are dependency snapshots exact and immutable?
5. Are runtime-compatible semantics reused appropriately?
6. Are side-effect controls layered?
7. Are mock and sandbox provider models complete?
8. Are form, rule, decision, workflow, integration, and AI previews covered?
9. Is trace data sufficiently explainable and redacted?
10. Are assertions and comparisons deterministic enough?
11. Is evidence correctly bound?
12. Are security and tenant controls sufficient?
13. Are storage and cleanup rules clear?
14. Are APIs and events adequate?
15. Are observability and resource controls complete?
16. Are runtime parity tests sufficient?
17. Are governance and ownership practical?
18. Are risks and trade-offs explicit?
19. Is the design practical for Docker Compose?
20. Are follow-on documents correctly sequenced?

---

## 144. Approval Criteria

This document may move from `Draft` to `Review` when:

- principles, concepts, components, lifecycle, scenarios, snapshots, runtime compatibility, side-effect controls, mock and sandbox providers, artifact previews, workflow, integration, AI, traces, assertions, evidence, security, tenancy, data, APIs, events, observability, reliability, testing, and governance are accepted.

This document may move from `Review` to `Approved` when:

- Product Studio Preview and Simulation Architect approves;
- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Security Architect approves;
- Integration Architect approves;
- AI Platform Architect approves;
- Domain Architects approve;
- QA Architect approves;
- initial mandatory scenarios are selected;
- provider-admission ownership is assigned;
- required preview ADRs are accepted.

---

## 145. References

### 145.1 Repository References

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- [`03-artifact-model.md`](./03-artifact-model.md)
- [`04-designer-plugin-contract.md`](./04-designer-plugin-contract.md)
- [`05-component-registry.md`](./05-component-registry.md)
- foundation and architecture documents listed in Section 2;
- `07-publication-and-promotion.md`;
- `10-studio-api-contracts.md`;
- `12-studio-test-strategy.md`.

### 145.2 External References

- Domain-Driven Design by Eric Evans
- JSON Schema
- OpenAPI Specification
- Temporal durable-execution principles
- OpenTelemetry
- React
- TypeScript
- Mantine UI
- Test-double and contract-testing concepts
