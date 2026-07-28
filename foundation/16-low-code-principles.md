# Low-Code Principles
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the principles, boundaries, architecture, governance model, runtime controls, and adoption strategy for low-code capabilities in the Metadata-Driven Enterprise Digital Platform.

Low-code in this architecture means that authorized users can assemble, configure, validate, test, and publish selected digital behavior through governed visual and metadata-driven tools without directly changing application source code.

Low-code SHALL accelerate delivery without weakening:

- domain ownership;
- business invariants;
- security;
- tenant isolation;
- auditability;
- performance;
- deterministic execution;
- source control;
- compatibility;
- operational support;
- long-term maintainability.

The platform shall support low-code authoring for appropriate concerns such as:

- forms;
- fields;
- layouts;
- validations;
- rules;
- decisions;
- workflows;
- mappings;
- notifications;
- documents;
- reports;
- dashboards;
- lookups;
- localized content;
- tenant overlays;
- approved integration configuration.

The platform shall not attempt to replace all software engineering with visual configuration.

This document establishes:

- low-code scope;
- user personas;
- composition boundaries;
- reusable component contracts;
- designer plugin architecture;
- artifact governance;
- testing and simulation;
- design-time/runtime separation;
- security;
- tenant controls;
- runtime limits;
- extensibility;
- escape hatches to typed code;
- AI-assisted authoring;
- delivery;
- observability;
- ownership;
- anti-patterns;
- phased adoption.

---

## 2. Relationship to Other Foundation Documents

This document is governed by:

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- [`09-metadata-driven-platform-principles.md`](./09-metadata-driven-platform-principles.md)
- [`10-multi-tenancy-principles.md`](./10-multi-tenancy-principles.md)
- [`11-security-principles.md`](./11-security-principles.md)
- [`12-integration-principles.md`](./12-integration-principles.md)
- [`13-data-principles.md`](./13-data-principles.md)
- [`14-cloud-native-principles.md`](./14-cloud-native-principles.md)
- [`15-ai-readiness-principles.md`](./15-ai-readiness-principles.md)

The metadata principles define governed artifacts, schemas, versioning, publication, activation, and runtime resolution.

The design-time/runtime separation document establishes Product Studio as a design-time capability only.

The domain and platform boundary document requires domain services to retain business meaning and invariants.

The security and multi-tenancy documents require permissions, tenant scope, segregation of duties, and safe runtime execution.

The AI readiness document permits AI-assisted authoring while requiring all generated artifacts to follow normal governance.

This document converts those foundations into a complete low-code doctrine.

---

## 3. Low-Code Objectives

The low-code platform shall provide:

- faster controlled delivery;
- reusable building blocks;
- safe business participation;
- reduced repetitive coding;
- consistent user experiences;
- visual composition;
- governed variability;
- domain-specific authoring;
- traceability from design to runtime;
- tenant-safe customization;
- testable behavior;
- reversible change;
- clear escalation to engineering.

The low-code platform shall avoid:

- hidden programming languages;
- unreviewed production changes;
- business users editing domain invariants;
- direct database access;
- arbitrary script execution;
- unrestricted external calls;
- source-code forks per tenant;
- uncontrolled component marketplaces;
- runtime dependence on Product Studio;
- generated systems that engineering cannot inspect or support.

---

## 4. Low-Code Principles Summary

| Principle | Statement |
|---|---|
| Low-Code Is Governed Metadata | Low-code output is versioned metadata, not opaque platform state |
| Domain Authority Remains in Code | Core invariants remain with domain services |
| Design-Time Is Separate | Product Studio authors; runtime services execute |
| Composition Uses Approved Components | Authors assemble registered, typed building blocks |
| Visual Does Not Mean Uncontrolled | Every visual artifact has schema, tests, ownership, and lifecycle |
| Progressive Complexity | Simple tasks remain simple; advanced needs expose controlled depth |
| Escape Hatches Are Explicit | Typed extensions are available when metadata is unsuitable |
| Reuse Before Duplication | Authors use catalogued components and templates |
| Tenant Variation Uses Overlays | Tenant differences do not create code forks |
| Runtime Is Deterministic | Published artifacts resolve exact versions |
| Security Is Non-Overridable | Low-code cannot weaken platform or domain security |
| Validation Precedes Publication | Syntax, semantics, compatibility, and policy are checked |
| Preview Has No Production Effects | Simulation uses isolated data and adapters |
| Generated Artifacts Are Inspectable | Definitions, dependencies, versions, and traces are visible |
| AI Assistance Produces Drafts | AI does not bypass approval or publication |
| Operational Ownership Is Mandatory | Every low-code solution has support and lifecycle ownership |

---

# Part I — Low-Code Scope

---

## 5. Low-Code Definition

Low-code is a governed capability for composing approved artifacts through visual, declarative, or guided interfaces.

A low-code artifact SHALL have:

- formal type;
- schema;
- owner;
- version;
- lifecycle;
- dependencies;
- validation;
- tests;
- runtime provider;
- security policy;
- tenant policy;
- audit history.

Low-code is not defined by the presence of a visual editor alone.

A visual editor without governance is only an editing tool.

---

## 6. Low-Code Suitability Model

```mermaid
flowchart TD
    Start["Candidate Capability"]
    Variable{"Varies by tenant, product, channel, locale, or time?"}
    Reusable{"Can it use approved reusable components?"}
    Bounded{"Can behavior be typed and bounded?"}
    Invariant{"Does it enforce a core domain invariant?"}
    Testable{"Can it be validated and simulated?"}
    LC["Implement as Low-Code Artifact"]
    Hybrid["Use Low-Code + Typed Extension"]
    Code["Implement in Typed Code"]
    Review["Architecture Review"]

    Start --> Variable
    Variable -- No --> Code
    Variable -- Yes --> Reusable
    Reusable -- No --> Invariant
    Reusable -- Yes --> Bounded
    Bounded -- No --> Hybrid
    Bounded -- Yes --> Invariant
    Invariant -- Yes --> Code
    Invariant -- No --> Testable
    Testable -- Yes --> LC
    Testable -- No --> Review
    Review --> Hybrid
```

### 6.1 Strong Low-Code Candidates

- field configuration;
- layout composition;
- validations;
- visibility conditions;
- business rules;
- decision tables;
- workflow routing;
- notifications;
- document templates;
- mappings;
- dashboards;
- reports;
- reference data;
- localization;
- tenant branding;
- controlled integration settings.

### 6.2 Weak Low-Code Candidates

- aggregate invariants;
- complex financial algorithms;
- performance-critical algorithms;
- cryptographic operations;
- unrestricted data processing;
- infrastructure control;
- low-level protocol implementation;
- highly specialized user interaction;
- behavior that cannot be tested deterministically.

---

## 7. Low-Code versus No-Code

The platform uses low-code as the primary term.

Different users require different levels of control.

### 7.1 Guided Configuration

Suitable for:

- branding;
- labels;
- simple fields;
- options;
- feature configuration.

### 7.2 Visual Composition

Suitable for:

- forms;
- pages;
- workflows;
- decision tables;
- dashboards;
- document structures.

### 7.3 Advanced Declarative Authoring

Suitable for:

- expressions;
- complex mappings;
- reusable rule fragments;
- integration policies.

### 7.4 Typed Engineering Extension

Suitable for behavior outside safe declarative boundaries.

The platform shall allow progression between these levels without pretending all users require the same complexity.

---

# Part II — User Personas and Authority

---

## 8. Low-Code Personas

### 8.1 Business Configurator

May configure:

- labels;
- options;
- branding;
- simple forms;
- reference data;
- approved templates.

### 8.2 Product Designer

May author:

- product metadata;
- forms;
- rules;
- journeys;
- workflows;
- decisions;
- document packages.

### 8.3 Domain Designer

May author domain-specific metadata under domain governance.

### 8.4 Integration Designer

May author:

- mappings;
- connector configuration;
- routing;
- transformation tests.

### 8.5 Report Designer

May author:

- datasets;
- filters;
- measures;
- dashboards;
- reports.

### 8.6 Platform Engineer

Creates:

- runtime engines;
- designer plugins;
- component definitions;
- extension APIs;
- validation providers.

### 8.7 Domain Engineer

Creates:

- domain services;
- domain runtime providers;
- invariants;
- domain extension components.

### 8.8 Reviewer and Approver

Reviews business meaning, technical safety, security, tenant impact, and operational readiness.

---

## 9. Authority Matrix

| Action | Configurator | Product Designer | Domain Designer | Engineer | Approver | Publisher |
|---|---:|---:|---:|---:|---:|---:|
| Create simple draft | Yes | Yes | Yes | Yes | No | No |
| Create advanced rule | Limited | Yes | Yes | Yes | No | No |
| Create typed extension | No | No | No | Yes | No | No |
| Validate | Yes | Yes | Yes | Yes | Yes | Yes |
| Preview | Yes | Yes | Yes | Yes | Yes | Optional |
| Submit review | Yes | Yes | Yes | Yes | No | No |
| Approve | No by default | No by default | No by default | No by default | Yes | Optional |
| Publish | No | No | No | No | Optional | Yes |
| Activate in production | No | No | No | No | Optional | Authorized publisher |

Permissions shall remain tenant-, namespace-, artifact-, and environment-scoped.

---

# Part III — Low-Code Architecture

---

## 10. High-Level Architecture

```mermaid
flowchart TB
    subgraph Design["Product Studio Design-Time"]
        Shell["Studio Shell"]
        Plugins["Designer Plugins"]
        Catalog["Component Catalog"]
        Workspace["Draft Workspace"]
        Validation["Validation"]
        Preview["Preview and Simulation"]
        Review["Review and Approval"]
    end

    subgraph Control["Metadata Control Plane"]
        Registry["Artifact Registry"]
        Schemas["Schema Registry"]
        Dependencies["Dependency Graph"]
        Publish["Publication Service"]
        Activation["Activation Registry"]
        Package["Immutable Package Store"]
    end

    subgraph Runtime["Runtime Plane"]
        Resolver["Artifact Resolver"]
        Renderer["UI Renderer"]
        Rules["Rule Engine"]
        Decisions["Decision Engine"]
        Workflow["Temporal-backed Workflow Runtime"]
        Mapping["Mapping Runtime"]
        Document["Document Runtime"]
        Notification["Notification Runtime"]
    end

    subgraph Domain["Domain Plane"]
        Insurance["Insurance Core"]
        Future["Future Domain Services"]
    end

    Shell --> Plugins
    Plugins --> Catalog
    Plugins --> Workspace
    Workspace --> Validation
    Validation --> Preview
    Preview --> Review
    Review --> Publish

    Publish --> Registry
    Publish --> Schemas
    Publish --> Dependencies
    Publish --> Package
    Activation --> Registry

    Resolver --> Activation
    Resolver --> Package
    Renderer --> Resolver
    Rules --> Resolver
    Decisions --> Resolver
    Workflow --> Resolver
    Mapping --> Resolver
    Document --> Resolver
    Notification --> Resolver

    Insurance --> Runtime
    Future --> Runtime
```

---

## 11. Product Studio Boundary

Product Studio owns:

- authoring;
- composition;
- collaboration;
- validation display;
- preview;
- review;
- publication requests;
- dependency visualization;
- version comparison.

Product Studio does not own:

- production transactions;
- authoritative runtime execution;
- domain persistence;
- external provider effects;
- active workflow state;
- final domain decisions.

---

## 12. Runtime Boundary

Runtime providers own:

- exact artifact resolution;
- execution;
- resource limits;
- compatibility;
- runtime trace;
- caching;
- safe failure.

Runtime providers do not own:

- draft editing;
- business aggregate state;
- domain approval authority;
- arbitrary tenant customization.

---

# Part IV — Component Model

---

## 13. Reusable Component Principle

Low-code authors SHALL compose approved components rather than create unrestricted executable logic.

A component is a reusable, versioned, typed building block with design-time and runtime contracts.

---

## 14. Component Categories

### 14.1 UI Components

Examples:

- text input;
- number input;
- date input;
- select;
- table;
- file upload;
- address group;
- person summary;
- policy summary;
- action panel.

### 14.2 Rule Components

Examples:

- comparison;
- range check;
- required rule;
- reference-data lookup;
- eligibility predicate;
- calculation fragment.

### 14.3 Workflow Components

Examples:

- human approval;
- service Activity;
- timer;
- wait for signal;
- rule evaluation;
- decision evaluation;
- notification;
- document generation.

### 14.4 Integration Components

Examples:

- REST connector operation;
- mapping;
- external authentication profile;
- retry policy;
- provider error normalization.

### 14.5 Document Components

Examples:

- header;
- footer;
- policy summary;
- table;
- signature block;
- conditional fragment.

### 14.6 Reporting Components

Examples:

- dataset;
- measure;
- filter;
- chart;
- table;
- export control.

---

## 15. Component Contract

Every registered component shall define:

- component ID;
- category;
- owner;
- version;
- input schema;
- output schema;
- configuration schema;
- events;
- permissions;
- tenant behavior;
- runtime provider;
- design-time renderer;
- validation;
- accessibility behavior;
- localization behavior;
- performance limits;
- deprecation;
- migration.

### 15.1 Component Example

```mermaid
classDiagram
    class LowCodeComponent {
        +String componentId
        +String category
        +String version
        +String owner
        +Schema inputSchema
        +Schema outputSchema
        +Schema configurationSchema
        +String runtimeProvider
        +String designerProvider
        +SecurityPolicy security
        +TenantPolicy tenancy
        +ResourcePolicy limits
    }
```

---

## 16. Component Registry

The Component Registry shall provide:

- searchable catalogue;
- ownership;
- versions;
- examples;
- supported contexts;
- compatibility;
- deprecation;
- usage metrics;
- documentation;
- support information.

### 16.1 Registry Governance

A component shall not become generally available until:

- contract review;
- security review;
- accessibility review where applicable;
- runtime test;
- design-time test;
- documentation;
- ownership;
- support plan.

---

## 17. Domain Components

Domain teams may register domain-specific components.

Insurance examples:

- coverage selector;
- insured-risk panel;
- policy-summary widget;
- endorsement-change component;
- claim-loss form;
- premium-impact display.

Domain components remain semantically owned by Insurance Core.

They shall not be promoted to generic platform components without evidence of cross-domain reuse.

---

# Part V — Designer Plugin Architecture

---

## 18. Designer Plugin

Each artifact type shall have a designer plugin or equivalent authoring provider.

### 18.1 Plugin Contract

A plugin shall define:

- artifact type;
- schema;
- editor;
- palette;
- property panel;
- default templates;
- validation adapter;
- dependency extractor;
- preview adapter;
- comparison view;
- publication serializer;
- migration adapter;
- permissions;
- documentation.

### 18.2 Plugin Isolation

Designer plugins shall not:

- access production databases;
- execute external provider effects;
- embed secrets;
- bypass Studio authorization;
- alter other artifact types without an explicit contract.

---

## 19. Studio Shell Services

The Studio shell should provide:

- authentication;
- tenant context;
- workspace;
- navigation;
- plugin loading;
- component search;
- save;
- undo and redo;
- comments;
- review;
- version history;
- validation;
- publication;
- audit.

Plugins shall reuse shell capabilities rather than implement independent governance.

---

## 20. Plugin Versioning

A plugin version shall declare:

- supported artifact schema versions;
- supported runtime-provider versions;
- migration availability;
- compatibility status.

A new plugin shall not silently rewrite existing drafts or published artifacts.

---

# Part VI — Composition Model

---

## 21. Composition Graph

Low-code solutions shall be represented as typed dependency graphs.

```mermaid
flowchart LR
    Product["Product Definition"]
    Journey["Journey"]
    Form["Form"]
    Fields["Fields"]
    Rules["Rules"]
    Decision["Decision"]
    Workflow["Workflow"]
    Mapping["Mapping"]
    Document["Document"]
    Notification["Notification"]

    Product --> Journey
    Journey --> Form
    Form --> Fields
    Form --> Rules
    Product --> Decision
    Product --> Workflow
    Workflow --> Decision
    Workflow --> Mapping
    Workflow --> Document
    Workflow --> Notification
```

### 21.1 Graph Requirements

- every dependency explicit;
- version locked at publication;
- cycles validated;
- missing dependencies blocked;
- impact analysis available;
- tenant overlays visible;
- ownership visible.

---

## 22. Typed Connections

Components shall connect only when output and input contracts are compatible.

### 22.1 Connection Validation

Validate:

- data type;
- cardinality;
- nullability;
- classification;
- tenant scope;
- domain ownership;
- runtime compatibility.

### 22.2 Prohibited Implicit Conversion

Unsafe automatic conversion is prohibited.

Conversions shall use registered transformation components.

---

## 23. Context Variables

Low-code artifacts may use approved context variables.

Examples:

- tenant;
- user;
- organization;
- locale;
- channel;
- effective date;
- product version;
- domain resource reference.

Context variables shall be:

- typed;
- documented;
- permission-aware;
- immutable during one execution unless explicitly changed by an authorized process.

---

## 24. Expressions

Expressions shall use a restricted language.

They shall not support:

- arbitrary code;
- direct file access;
- direct network access;
- database access;
- unrestricted loops;
- unrestricted recursion;
- reflection.

Expressions shall have:

- typed input;
- typed output;
- execution timeout;
- function allowlist;
- test cases;
- trace.

---

# Part VII — Forms and User Experience

---

## 25. Metadata-Driven Forms

Forms may define:

- pages;
- sections;
- fields;
- groups;
- repeatable structures;
- validations;
- visibility;
- enablement;
- defaults;
- help;
- localization;
- accessibility;
- responsive layout.

### 25.1 Rendering Boundary

The runtime renderer shall interpret published form metadata.

The browser shall not become the authoritative owner of validation or domain logic.

---

## 26. UI Component Safety

UI components shall enforce:

- input sanitization;
- output encoding;
- accessibility;
- tenant branding boundaries;
- data classification;
- field masking;
- size limits;
- file-upload policy.

Metadata shall not inject arbitrary scripts or unsafe HTML.

---

## 27. Accessibility

Low-code UI artifacts shall support:

- keyboard access;
- semantic labels;
- screen-reader compatibility;
- focus order;
- error identification;
- contrast rules;
- localization expansion;
- responsive behavior.

Accessibility validation should be part of publication gates for customer-facing experiences.

---

## 28. Localization

Low-code artifacts shall externalize:

- labels;
- help text;
- error messages;
- document text;
- notification text.

Localization shall use governed bundles and fallback rules.

---

# Part VIII — Rules, Decisions, and Workflows

---

## 29. Rule Authoring

Rule designers may support:

- guided conditions;
- reusable predicates;
- formulas;
- reason codes;
- priority;
- effective dates;
- test cases.

Rules return outcomes or intents.

They do not directly mutate domain state.

---

## 30. Decision Authoring

Decision designers may support:

- decision tables;
- trees;
- scoring;
- approval matrices;
- hit policy;
- reason codes;
- expected outputs.

Every decision artifact shall include tests.

---

## 31. Workflow Authoring

Workflow designers may support:

- steps;
- transitions;
- human tasks;
- timers;
- signals;
- service Activities;
- rules;
- decisions;
- compensation;
- cancellation;
- escalation.

Temporal is the durable runtime substrate.

### 31.1 Workflow Boundary

Workflow metadata may define coordination.

Domain services still own:

- aggregate state;
- transition validity;
- business outcome;
- persistence;
- domain events.

---

## 32. Human Tasks

Human-task components shall define:

- assignment policy;
- candidate roles;
- tenant;
- due date;
- escalation;
- required evidence;
- available decisions;
- authorization;
- audit.

Human-task configuration shall not grant permissions beyond Identity Platform policy.

---

# Part IX — Integration and Data Boundaries

---

## 33. Low-Code Integration

Low-code may configure approved integration capabilities.

Examples:

- mapping;
- endpoint selection from registered connectors;
- retry profile;
- event subscription;
- routing;
- field transformation.

### 33.1 Integration Restrictions

Low-code authors shall not:

- create arbitrary network destinations;
- embed credentials;
- bypass API Gateway;
- call service databases;
- publish unregistered event schemas;
- implement domain approval in mapping logic.

---

## 34. Data Access

Low-code components shall access data through:

- registered REST APIs;
- governed datasets;
- approved search interfaces;
- approved reporting sources;
- runtime context.

Direct SQL is prohibited.

### 34.1 Dataset Contract

A low-code dataset shall define:

- owner;
- schema;
- authorization;
- tenant behavior;
- pagination;
- filtering;
- classification;
- performance limits;
- freshness.

---

## 35. File Access

File components shall use the File Service.

They shall define:

- accepted types;
- size limit;
- scanning;
- classification;
- retention;
- access policy;
- tenant storage path.

---

# Part X — Lifecycle and Governance

---

## 36. Artifact Lifecycle

Low-code artifacts shall follow the standard lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Validating
    Validating --> Draft: Failed
    Validating --> Review: Passed
    Review --> Draft: Changes requested
    Review --> Approved
    Approved --> Published
    Published --> Active
    Active --> Superseded
    Active --> Suspended
    Suspended --> Active
    Published --> Withdrawn
    Superseded --> Retired
    Withdrawn --> Retired
    Retired --> [*]
```

---

## 37. Publication Package

A published low-code package shall contain:

- artifact identity;
- artifact version;
- schema version;
- component versions;
- dependency lock;
- content hash;
- runtime compatibility;
- tenant scope;
- security classification;
- approval evidence;
- test evidence;
- provenance.

---

## 38. Separation of Duties

High-risk artifacts may require:

- distinct author;
- distinct reviewer;
- distinct approver;
- distinct publisher.

Risk-based governance shall avoid unnecessary delay for low-risk changes while maintaining mandatory controls for impactful behavior.

---

## 39. Source Control Integration

Published artifacts should be exportable to a human-readable, version-controlled representation.

### 39.1 Objectives

- change history;
- review;
- environment promotion;
- rollback;
- disaster recovery;
- engineering inspection;
- documentation generation.

### 39.2 Source of Truth

The authoritative source-of-truth model shall be explicit.

Possible models:

- Metadata Service as source of truth with repository export;
- repository as promotion source after Studio publication;
- governed dual workflow with immutable package identity.

The platform shall avoid uncontrolled divergence between Studio and Git.

---

# Part XI — Validation and Testing

---

## 40. Validation Layers

Every low-code artifact shall pass:

1. syntax validation;
2. schema validation;
3. type validation;
4. semantic validation;
5. dependency validation;
6. compatibility validation;
7. security validation;
8. tenant validation;
9. accessibility validation where relevant;
10. performance-limit validation;
11. domain validation where relevant.

---

## 41. Test Cases

Executable artifacts shall support reusable tests.

### 41.1 Test Types

- positive;
- negative;
- boundary;
- tenant;
- security;
- effective-date;
- localization;
- performance;
- dependency failure;
- backward compatibility;
- regression.

### 41.2 Test Structure

```mermaid
classDiagram
    class LowCodeTestCase {
        +UUID testId
        +String artifactId
        +String artifactVersion
        +String name
        +Object input
        +Object expectedOutput
        +List expectedErrors
        +String tenantContext
        +Instant effectiveDate
        +String runtimeVersion
    }
```

---

## 42. Preview and Simulation

Preview SHALL use runtime-compatible semantics while suppressing production effects.

Preview shall provide:

- selected draft version;
- selected component versions;
- synthetic or masked data;
- mocked connectors;
- execution trace;
- warnings;
- expected domain calls;
- side-effect suppression.

### 42.1 Preview Prohibitions

- real payment;
- real policy issuance;
- production event publication;
- real customer notification;
- production database mutation;
- uncontrolled external call.

---

## 43. Impact Analysis

Before publication, the platform should show:

- dependent artifacts;
- affected tenants;
- active product versions;
- affected workflows;
- affected reports;
- component deprecations;
- runtime compatibility;
- security impact.

---

# Part XII — Runtime Safety

---

## 44. Deterministic Resolution

Runtime shall resolve:

- exact artifact version;
- exact component versions;
- exact dependency versions;
- tenant overlays;
- locale;
- channel;
- effective date.

Undefined “latest” resolution is prohibited.

---

## 45. Runtime Limits

Each runtime provider shall enforce limits such as:

- maximum artifact size;
- maximum graph depth;
- maximum rule count;
- maximum expression time;
- maximum workflow branching;
- maximum document size;
- maximum mapping recursion;
- maximum report result size.

---

## 46. Safe Failure

When a low-code artifact fails, runtime shall:

- return a controlled error;
- preserve domain state;
- emit trace;
- identify artifact and component versions;
- avoid partial side effects;
- trigger compensation where defined;
- alert the responsible owner.

---

## 47. Runtime Cache

Only immutable published artifacts may be cached.

Cache keys shall include:

- tenant;
- artifact ID;
- exact version;
- overlay version;
- locale;
- channel.

---

# Part XIII — Tenant Customization

---

## 48. Tenant Overlay Principle

Tenant customization shall use governed overlays, not source-code forks.

### 48.1 Allowed Overlay Examples

- labels;
- branding;
- layout;
- optional fields;
- notification wording;
- document fragments;
- reference-data values;
- selected rule thresholds where approved;
- connector configuration references.

### 48.2 Protected Elements

Tenant overlays shall not change:

- platform security policy;
- domain invariants;
- prohibited tool permissions;
- protected data classification;
- runtime limits beyond entitlement;
- another tenant’s artifact.

---

## 49. Overlay Compatibility

An overlay shall declare:

- base artifact;
- base version;
- overlay version;
- allowed override scope;
- effective dates;
- approval;
- compatibility.

An incompatible base upgrade shall block activation until the overlay is migrated or removed.

---

## 50. Tenant Self-Service

Tenant self-service may be provided for low-risk artifacts.

Examples:

- branding;
- labels;
- simple reference data;
- approved notification templates;
- safe report layouts.

Higher-risk configuration shall require platform or domain review.

---

# Part XIV — Extension and Escape Hatches

---

## 51. Escape Hatch Principle

Low-code shall not force unsuitable behavior into metadata.

When a requirement exceeds safe declarative capability, the platform shall provide an explicit engineering extension path.

---

## 52. Extension Types

### 52.1 Registered Function

A typed function available to expressions or rules.

### 52.2 Runtime Component

A reusable component with design-time and runtime providers.

### 52.3 Domain Activity

A Temporal Activity that calls a domain REST API.

### 52.4 Connector Operation

A registered external integration operation.

### 52.5 Custom Renderer

An approved React and TypeScript UI component.

### 52.6 Domain Metadata Type

A domain-owned artifact type with schema, validator, and runtime provider.

---

## 53. Extension Registration

An extension shall define:

- owner;
- purpose;
- contract;
- security;
- tenant behavior;
- performance;
- compatibility;
- tests;
- documentation;
- deprecation;
- support.

### 53.1 Extension Review

Extensions require engineering and architecture review because they expand platform behavior.

---

## 54. Extension Sandboxing

Where practical, extensions shall be isolated by:

- process;
- service;
- permission;
- timeout;
- resource limits;
- network policy;
- tool contract.

Extensions shall not receive broad platform privileges by default.

---

## 55. Generated Code

Generated code may be used where it improves:

- type safety;
- performance;
- deployment;
- debugging.

### 55.1 Generated Code Requirements

- reproducible;
- traceable to source artifact;
- inspectable;
- testable;
- versioned;
- not manually edited;
- regenerated through controlled tooling.

Generated code shall not obscure ownership or runtime behavior.

---

# Part XV — AI-Assisted Low-Code

---

## 56. AI Authoring Assistance

AI may help authors:

- generate draft forms;
- generate rule candidates;
- suggest workflow steps;
- create decision-table rows;
- propose mappings;
- generate tests;
- explain errors;
- identify dependencies;
- draft documentation.

---

## 57. Draft-Only AI Rule

AI-generated low-code artifacts SHALL begin as drafts.

They shall pass:

- schema validation;
- semantic validation;
- security validation;
- tests;
- human review;
- approval;
- publication.

---

## 58. AI Traceability

AI-assisted artifacts shall record:

- AI execution ID;
- model;
- prompt version;
- source context;
- generated revision;
- human changes;
- review result;
- publication result.

---

## 59. AI Prohibitions

AI shall not:

- publish directly;
- activate production artifacts;
- create unrestricted extensions;
- add unauthorized connectors;
- weaken security;
- override tenant boundaries;
- approve its own generated artifact.

---

# Part XVI — Security

---

## 60. Low-Code Security Model

Security applies to:

- artifact authoring;
- component use;
- data access;
- tool use;
- publication;
- activation;
- runtime execution;
- support operations.

### 60.1 Permission Dimensions

- tenant;
- namespace;
- artifact type;
- operation;
- environment;
- component category;
- data classification;
- domain.

---

## 61. Security Non-Override

Low-code metadata shall not override:

- authentication;
- authorization;
- tenant enforcement;
- service identity;
- audit;
- secret handling;
- data classification;
- retention policy;
- domain validation.

---

## 62. Secret Handling

Low-code artifacts may reference approved secret identifiers.

They shall not contain secret values.

Designers shall not be able to retrieve secret values through Studio preview or runtime trace.

---

## 63. Malicious Artifact Protection

Controls shall prevent:

- script injection;
- unsafe HTML;
- expression escape;
- path traversal;
- arbitrary endpoint access;
- resource exhaustion;
- unauthorized data access;
- cross-tenant references;
- recursive dependency abuse.

---

# Part XVII — Observability and Support

---

## 64. Low-Code Execution Trace

An execution trace should include:

- tenant;
- artifact ID;
- artifact version;
- component versions;
- runtime provider;
- caller;
- input reference;
- output reference;
- duration;
- errors;
- domain action reference;
- correlation ID.

---

## 65. Metrics

### 65.1 Authoring Metrics

- drafts created;
- validation failures;
- review duration;
- publication duration;
- rollback count;
- abandoned drafts;
- component reuse.

### 65.2 Runtime Metrics

- execution count;
- latency;
- error rate;
- resource-limit violation;
- tenant usage;
- component usage;
- compatibility failure;
- fallback rate.

### 65.3 Quality Metrics

- production defects by artifact;
- change failure rate;
- authoring lead time;
- reuse ratio;
- approval rejection rate;
- rollback recovery time.

---

## 66. Support Tooling

Support users should be able to inspect:

- active version;
- dependency graph;
- tenant overlays;
- execution trace;
- validation history;
- publication history;
- component versions;
- known deprecations.

Support shall not edit published artifacts or domain data directly.

---

# Part XVIII — Deployment and Operations

---

## 67. Deployment Units

Low-code platform deployment may include:

- Product Studio UI;
- Product Studio API;
- designer plugins;
- Metadata Service;
- validation services;
- preview coordinator;
- publication service;
- activation service;
- runtime providers;
- component registry;
- package store.

---

## 68. Docker Compose Profiles

Possible profiles:

```text
lowcode-studio
lowcode-control-plane
lowcode-runtime
lowcode-preview
lowcode-development
lowcode-observability
```

Runtime shall continue when the Studio profile is unavailable.

---

## 69. Component Deployment

A new runtime component may require:

- new Docker image;
- new component-registry entry;
- compatibility declaration;
- security review;
- rollout;
- runtime validation.

Artifact publication and component deployment are independent but compatibility-linked lifecycles.

---

## 70. Rollback

Rollback may involve:

- reactivating previous artifact;
- reverting component version;
- disabling tenant overlay;
- restoring prior package;
- disabling feature entitlement.

Rollback shall preserve historical execution references.

---

# Part XIX — Ownership and Governance

---

## 71. Ownership Roles

Every low-code solution shall identify:

- Business Owner;
- Domain Owner;
- Artifact Owner;
- Component Owner;
- Designer;
- Reviewer;
- Approver;
- Publisher;
- Runtime Owner;
- Support Owner;
- Security Reviewer where required.

---

## 72. Low-Code Centre of Enablement

The organization should establish a Low-Code Centre of Enablement or equivalent governance capability.

### 72.1 Responsibilities

- standards;
- templates;
- training;
- component catalogue;
- governance;
- review guidance;
- reuse;
- quality metrics;
- support model;
- community practices.

### 72.2 Boundary

The Centre of Enablement shall not become the owner of every domain artifact.

Domain teams retain semantic ownership.

---

## 73. Citizen Development Policy

Citizen development may be allowed for approved low-risk artifact types.

### 73.1 Required Controls

- training;
- certification or role assignment;
- sandbox;
- templates;
- limited component palette;
- review;
- automated tests;
- tenant scope;
- publication restrictions;
- support ownership.

### 73.2 Prohibited Citizen Actions

- typed extension development;
- security-policy changes;
- unrestricted integrations;
- production database access;
- high-impact workflow publication without review;
- secret management;
- cross-tenant artifacts.

---

## 74. Review Questions

Every low-code proposal shall answer:

1. Why is low-code appropriate?
2. Who is the author persona?
3. Which artifact type is used?
4. Which components are composed?
5. Which domain owns the meaning?
6. Which runtime executes it?
7. What data is accessed?
8. How is tenant scope enforced?
9. What validation exists?
10. What tests are required?
11. How is preview isolated?
12. What publication process applies?
13. What security classification applies?
14. Which components are reusable?
15. What performance limits apply?
16. What support owner exists?
17. What happens if the artifact fails?
18. What escape hatch exists?
19. Does AI assist authoring?
20. Can the solution be understood by engineering?

---

## 75. Fitness Functions

Automated controls should verify:

- artifact schema exists;
- owner exists;
- dependencies are explicit;
- exact component versions are locked;
- security permissions are declared;
- tenant scope is declared;
- tests exist;
- preview suppresses side effects;
- published artifacts are immutable;
- no embedded secrets;
- no direct database access;
- no arbitrary scripts;
- runtime compatibility;
- accessibility checks where applicable;
- approval before activation;
- AI-generated artifacts remain drafts;
- source-control export where required.

---

# Part XX — Anti-Patterns

---

## 76. Prohibited Low-Code Anti-Patterns

### 76.1 Low-Code as Universal Solution

Not every requirement belongs in metadata or visual tooling.

### 76.2 Hidden Programming Language

The platform shall not create unrestricted scripting disguised as configuration.

### 76.3 Studio as Runtime

Product Studio shall not execute production transactions.

### 76.4 Business Invariant in UI Logic

Core invariants shall not exist only in forms or browser components.

### 76.5 Arbitrary SQL

Low-code artifacts shall not execute SQL.

### 76.6 Arbitrary Endpoint

Authors shall not enter unrestricted external URLs for runtime calls.

### 76.7 Embedded Secret

Credentials shall not appear in artifacts.

### 76.8 Tenant Fork

Tenant customization shall not create copied source-code applications.

### 76.9 Component Without Owner

Every reusable component requires ownership and support.

### 76.10 Published Artifact Mutation

Published artifacts shall not be edited in place.

### 76.11 Preview with Real Side Effects

Preview shall not perform production actions.

### 76.12 Auto-Publish AI Output

AI-generated artifacts shall not bypass governance.

### 76.13 Opaque Generated Application

Engineering shall be able to inspect artifacts, dependencies, and runtime traces.

### 76.14 Low-Code Without Exit Strategy

A solution shall have an escalation path when declarative capability is insufficient.

---

# Part XXI — Advantages

---

## 77. Advantages

### 77.1 Faster Change

Approved business variation can be delivered without rebuilding unrelated services.

### 77.2 Business Participation

Domain experts can contribute directly within controlled boundaries.

### 77.3 Reuse

Component catalogues reduce duplication.

### 77.4 Consistency

Common renderers and runtimes provide consistent behavior.

### 77.5 Tenant Customization

Overlays support tenant variation without code forks.

### 77.6 Traceability

Every runtime execution can be linked to a published artifact and component set.

### 77.7 Engineering Focus

Engineers can focus on domain capabilities, runtime providers, and reusable components.

---

# Part XXII — Limitations and Trade-Offs

---

## 78. Limitations

### 78.1 Platform Complexity

Designers, schemas, validators, runtimes, and component registries require substantial engineering.

### 78.2 Governance Cost

Authoring speed must be balanced with review and publication controls.

### 78.3 Debugging Complexity

Behavior may span many artifacts and components.

### 78.4 Compatibility Burden

Published artifacts may require long-term component and runtime support.

### 78.5 User Training

Business authors require training to use visual tools safely.

### 78.6 Performance Limits

Generic runtimes may be slower than specialized code for some workloads.

---

## 79. Trade-Off Matrix

| Decision | Benefit | Cost |
|---|---|---|
| Approved component catalogue | Safety and reuse | Slower component onboarding |
| Visual composition | Accessibility | Complex editor engineering |
| Strict schemas | Reliability | Reduced flexibility |
| Tenant overlays | Customization | Resolution complexity |
| Source-control export | Audit and review | Synchronization design |
| Explicit escape hatches | Correct architecture | Additional extension governance |
| Runtime limits | Stability | Some solutions require code |
| Citizen development | Delivery capacity | Training and oversight |

---

# Part XXIII — Risks

---

## 80. Low-Code Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| LC-001 | Domain logic leaks into UI metadata | Weak invariants | Domain-service validation |
| LC-002 | Hidden scripting evolves | Security and maintenance risk | Restricted languages |
| LC-003 | Component sprawl | Inconsistent experience | Registry governance |
| LC-004 | Tenant overlay conflict | Incorrect behavior | Compatibility and precedence |
| LC-005 | Unreviewed production change | Business incident | Publication controls |
| LC-006 | Opaque runtime failure | Slow support | Execution tracing |
| LC-007 | Unsupported old artifacts | Runtime failure | Compatibility matrix |
| LC-008 | Citizen developer overreach | Security breach | Role and artifact restrictions |
| LC-009 | Preview side effect | Data corruption | Sandbox adapters |
| LC-010 | AI-generated defect | Incorrect runtime behavior | Draft-only AI and tests |
| LC-011 | Low-code used for unsuitable algorithm | Performance or correctness failure | Suitability review |
| LC-012 | No support owner | Operational backlog | Mandatory ownership |

---

# Part XXIV — Phased Adoption

---

## 81. Phase 1 — Foundation

- Studio shell;
- artifact registry;
- schema registry;
- draft lifecycle;
- validation;
- publication;
- activation;
- component registry;
- role model.

### 81.1 Initial Artifact Types

- forms;
- fields;
- simple rules;
- reference data;
- localization;
- notification templates.

---

## 82. Phase 2 — Business Automation

- decision tables;
- workflows;
- document templates;
- mappings;
- preview;
- dependency graph;
- impact analysis.

---

## 83. Phase 3 — Tenant Self-Service

- branding;
- safe overlays;
- tenant reports;
- notification wording;
- approved reference data;
- controlled publication.

---

## 84. Phase 4 — Advanced Extensibility

- custom component SDK;
- domain metadata types;
- generated code;
- marketplace review;
- extension sandboxing.

---

## 85. Phase 5 — AI-Assisted Authoring

- draft generation;
- test generation;
- mapping suggestions;
- validation explanations;
- dependency assistance;
- governance-aware AI.

---

# Part XXV — Future Extensions

---

## 86. Future Extensions

Future revisions may add:

- collaborative real-time editing;
- branch and merge;
- reusable solution packages;
- component marketplace;
- certified third-party components;
- automated accessibility repair;
- formal workflow verification;
- domain-specific Studio editions;
- cross-domain composition;
- visual data-product design;
- advanced simulation;
- low-code mobile experiences;
- tenant package marketplace;
- automated migration generation;
- AI-assisted refactoring;
- visual agent design with strict tool policy.

---

## 87. Open Questions

1. Which low-code artifact types are required in Phase 1?
2. Which personas may author each artifact type?
3. Which component registry implementation will be selected?
4. How will Studio plugins be loaded and versioned?
5. Which source-control synchronization model will be used?
6. Which expression language will be selected?
7. Which components may tenants override?
8. Which tenant self-service capabilities are allowed first?
9. Which accessibility gates are mandatory?
10. Which artifact types require security review?
11. Which runtime limits apply to rules and workflows?
12. How will component deprecation be managed?
13. Which custom extension SDK is required?
14. How will generated code be stored and inspected?
15. Which workflows require code-defined Temporal implementations?
16. Which citizen-development training is required?
17. Which AI authoring capabilities are introduced first?
18. How will low-code solution ownership be transferred?
19. Which metrics define successful reuse?
20. Which low-code fitness functions shall block release?

---

## 88. References

### 88.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- [`09-metadata-driven-platform-principles.md`](./09-metadata-driven-platform-principles.md)
- [`10-multi-tenancy-principles.md`](./10-multi-tenancy-principles.md)
- [`11-security-principles.md`](./11-security-principles.md)
- [`12-integration-principles.md`](./12-integration-principles.md)
- [`13-data-principles.md`](./13-data-principles.md)
- [`14-cloud-native-principles.md`](./14-cloud-native-principles.md)
- [`15-ai-readiness-principles.md`](./15-ai-readiness-principles.md)
- `17-governance-model.md`
- `18-documentation-roadmap.md`

### 88.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- Team Topologies by Matthew Skelton and Manuel Pais
- JSON Schema
- OpenAPI Specification
- AsyncAPI Specification
- Web Content Accessibility Guidelines concepts
- Temporal durable-execution principles
- OpenTelemetry
- Docker Compose Specification

---

## 89. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- low-code suitability boundaries are accepted;
- personas and authority levels are accepted;
- component and plugin models are accepted;
- composition and typed-connection principles are accepted;
- form, rule, decision, workflow, integration, and data boundaries are accepted;
- publication, testing, preview, and runtime controls are accepted;
- tenant overlays and self-service limits are accepted;
- extension and escape-hatch principles are accepted;
- AI-assisted authoring boundaries are accepted;
- citizen-development controls and anti-patterns are accepted.

This document may move from `Review` to `Approved` when:

- initial artifact types are selected;
- Studio and component ownership are assigned;
- plugin and component contracts are defined;
- source-control synchronization is approved;
- citizen-development policy is approved;
- tenant self-service scope is approved;
- extension SDK scope is defined;
- required low-code fitness functions are implemented or scheduled.
