# Documentation Roadmap
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the documentation strategy, repository structure, production roadmap, ownership model, review process, quality controls, traceability rules, publication standards, and completion criteria for the Metadata-Driven Enterprise Digital Platform architecture body of knowledge.

The platform documentation shall evolve into a coherent enterprise architecture book rather than a collection of disconnected files.

The documentation programme shall:

- preserve architectural intent;
- guide implementation;
- support Product Studio and Integration Hub work in parallel;
- establish shared vocabulary;
- define platform and domain boundaries;
- provide enforceable standards;
- support architecture reviews;
- support Cursor-based implementation;
- support onboarding;
- support operations;
- support audits;
- support future domains;
- remain maintainable for at least ten years.

This roadmap establishes:

- documentation principles;
- audience groups;
- document taxonomy;
- repository structure;
- numbering and naming;
- document lifecycle;
- required metadata;
- architecture viewpoints;
- production sequence;
- dependencies;
- ownership;
- review and approval;
- traceability;
- diagrams;
- API and event documentation;
- source-code linkage;
- operational documentation;
- AI-assisted documentation controls;
- quality metrics;
- automation;
- maintenance;
- archival;
- phased roadmap;
- definition of done.

---

## 2. Relationship to Other Foundation Documents

This document completes and operationalizes the initial foundation set:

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
- [`16-low-code-principles.md`](./16-low-code-principles.md)
- [`17-governance-model.md`](./17-governance-model.md)

The governance model establishes documentation as an architecture asset.

This roadmap defines how the remaining architecture, implementation, operational, and domain documents shall be produced and maintained.

---

## 3. Documentation Mission

The documentation mission is:

> Create a precise, navigable, reviewable, implementation-ready architecture knowledge base that enables multiple teams to build, operate, extend, and govern the platform without relying on undocumented tribal knowledge.

Documentation is part of the product.

A feature, service, artifact type, API, event, deployment, workflow, or domain capability is incomplete until its required documentation exists and is reviewed.

---

## 4. Documentation Objectives

The documentation programme shall provide:

1. A canonical source of architectural truth.
2. Clear separation between vision, standards, decisions, design, and implementation.
3. Traceability from business goal to architecture and code.
4. A stable implementation sequence.
5. Explicit ownership and review dates.
6. Reusable templates.
7. Consistent diagrams and terminology.
8. Versioned API and event contracts.
9. Operational and recovery guidance.
10. Domain-specific guidance without contaminating the platform kernel.
11. Multi-domain extensibility.
12. Searchable content suitable for humans, AI assistants, and development tools.
13. Exportable material for formal reviews and stakeholder communication.
14. Evidence for security, compliance, and architecture governance.
15. A practical basis for Cursor rules, agents, skills, and implementation prompts.

---

## 5. Documentation Principles

| Principle | Statement |
|---|---|
| One Canonical Source | Each architectural fact has one authoritative home |
| Documents Have Owners | Every document has an accountable owner |
| Decisions Are Explicit | Material choices are recorded in ADRs |
| Diagrams and Text Agree | Visual and written descriptions shall remain consistent |
| Implementation Is Traceable | Services, APIs, events, schemas, and code link to architecture |
| Documentation Is Versioned | Documents evolve through controlled revisions |
| Audience Is Explicit | Every document identifies its primary readers |
| Stable and Volatile Content Are Separated | Long-lived principles are not mixed with temporary implementation detail |
| Domain and Platform Content Are Separated | Domain specifics do not leak into generic platform documentation |
| Review Is Risk-Based | High-impact documents receive stronger review |
| Automation Checks Quality | Broken links, missing metadata, and stale content are detectable |
| Examples Are Executable Where Possible | Contracts and commands should be testable |
| No Undocumented Production Capability | Production services require documentation and runbooks |
| Documentation Is Search-Friendly | Headings, metadata, vocabulary, and links are consistent |
| Historical Decisions Are Preserved | Superseded content remains discoverable without appearing current |

---

# Part I — Audience Model

---

## 6. Primary Audiences

### 6.1 Executive and Management Audience

Needs:

- vision;
- business value;
- capability roadmap;
- investment;
- risks;
- delivery phases;
- governance;
- progress.

### 6.2 Enterprise and Platform Architects

Needs:

- principles;
- boundaries;
- viewpoints;
- context maps;
- technology standards;
- ADRs;
- quality attributes;
- cross-domain design.

### 6.3 Domain Architects and Domain Experts

Needs:

- ubiquitous language;
- bounded contexts;
- aggregates;
- workflows;
- domain events;
- business rules;
- product semantics;
- domain data.

### 6.4 Product Studio Team

Needs:

- artifact taxonomy;
- schemas;
- lifecycle;
- designer plugin contracts;
- preview;
- publication;
- activation;
- UI component standards.

### 6.5 Integration Hub Team

Needs:

- connector contracts;
- mappings;
- API registry;
- event catalogue;
- retries;
- security;
- monitoring;
- partner onboarding.

### 6.6 Backend Engineers

Needs:

- service responsibilities;
- REST APIs;
- data ownership;
- events;
- implementation standards;
- testing;
- deployment;
- operational requirements.

### 6.7 Frontend Engineers

Needs:

- React and TypeScript standards;
- Mantine UI patterns;
- metadata rendering;
- accessibility;
- state management;
- security;
- API use.

### 6.8 DevOps and Operations

Needs:

- Docker Compose topology;
- health checks;
- secrets;
- deployment;
- monitoring;
- backup;
- restore;
- incident runbooks;
- capacity.

### 6.9 Security, Privacy, and Compliance

Needs:

- identity;
- authorization;
- tenant isolation;
- data classification;
- audit;
- retention;
- threat models;
- control evidence.

### 6.10 QA and Test Engineers

Needs:

- quality scenarios;
- acceptance criteria;
- contract tests;
- integration tests;
- tenant tests;
- resilience tests;
- release gates.

### 6.11 Support and Service Management

Needs:

- service catalogue;
- user journeys;
- diagnostics;
- known failure modes;
- runbooks;
- escalation;
- version identification.

### 6.12 AI and Automation Teams

Needs:

- AI Gateway;
- model and prompt governance;
- RAG boundaries;
- tool contracts;
- evaluation;
- low-code and agent safety.

---

## 7. Audience-Level Views

The documentation system should support different reading paths.

```mermaid
flowchart LR
    Executive["Executive Reader"]
    Architect["Architect"]
    Engineer["Engineer"]
    Operator["Operator"]
    Auditor["Security or Auditor"]

    Vision["Vision and Business Context"]
    Foundation["Foundation and Principles"]
    Design["Architecture and Service Designs"]
    Build["Implementation Specifications"]
    Operate["Deployment and Runbooks"]
    Evidence["Governance and Evidence"]

    Executive --> Vision
    Executive --> Evidence
    Architect --> Foundation
    Architect --> Design
    Engineer --> Design
    Engineer --> Build
    Operator --> Operate
    Auditor --> Foundation
    Auditor --> Evidence
```

---

# Part II — Documentation Taxonomy

---

## 8. Document Families

The architecture repository shall use the following document families.

### 8.1 Foundation

Long-lived principles and strategic direction.

Examples:

- vision;
- business context;
- principles;
- quality attributes;
- boundaries;
- governance.

### 8.2 Architecture Views

System-level architecture from multiple viewpoints.

Examples:

- context;
- logical architecture;
- runtime;
- deployment;
- data;
- security;
- integration;
- tenancy;
- observability.

### 8.3 Platform Capability Specifications

Detailed specifications for reusable platform services.

Examples:

- Identity Platform;
- Metadata Service;
- Rule Engine;
- Workflow Engine;
- Document Service;
- Audit Service.

### 8.4 Domain Architecture

Domain-specific architecture and bounded contexts.

Examples:

- Insurance domain map;
- Policy context;
- Endorsement context;
- Claims context;
- Billing context.

### 8.5 Product Studio Documentation

Design-time architecture and authoring specifications.

Examples:

- Studio shell;
- artifact designers;
- plugin SDK;
- publication flow;
- preview;
- component registry.

### 8.6 Integration Hub Documentation

Integration capabilities and partner patterns.

Examples:

- connector runtime;
- mapping runtime;
- API registry;
- event catalogue;
- partner onboarding;
- monitoring.

### 8.7 Contracts

Machine-readable and human-readable contracts.

Examples:

- OpenAPI;
- event schemas;
- metadata schemas;
- configuration schemas;
- component contracts;
- AI tool contracts.

### 8.8 Data Documentation

Examples:

- data ownership;
- conceptual models;
- logical models;
- migrations;
- lineage;
- retention;
- data products.

### 8.9 Security Documentation

Examples:

- threat models;
- role catalogue;
- permission catalogue;
- data classification;
- privileged access;
- incident response.

### 8.10 Delivery and Operations

Examples:

- repository standards;
- development setup;
- Docker Compose;
- deployment;
- observability;
- backup;
- restore;
- runbooks;
- service objectives.

### 8.11 Governance and Decisions

Examples:

- ADRs;
- standards;
- exceptions;
- review records;
- capability maturity;
- roadmap.

### 8.12 Training and Onboarding

Examples:

- architecture overview;
- developer onboarding;
- Product Studio author training;
- integration designer training;
- support training.

---

## 9. Document-Type Hierarchy

```mermaid
flowchart TB
    Foundation["Foundation"]
    Views["Architecture Views"]
    Capabilities["Capability Specifications"]
    Domain["Domain Architecture"]
    Contracts["Contracts"]
    Delivery["Delivery and Operations"]
    Governance["Governance and Decisions"]
    Training["Training and Onboarding"]

    Foundation --> Views
    Views --> Capabilities
    Views --> Domain
    Capabilities --> Contracts
    Domain --> Contracts
    Capabilities --> Delivery
    Domain --> Delivery
    Governance --> Foundation
    Governance --> Views
    Governance --> Capabilities
    Delivery --> Training
```

---

# Part III — Repository Structure

---

## 10. Canonical Repository Structure

The recommended architecture repository structure is:

```text
enterprise-platform-architecture/
  README.md

  foundation/
    01-master-prompt.md
    02-platform-vision.md
    03-business-context.md
    04-architecture-principles.md
    05-quality-attributes.md
    06-platform-capability-map.md
    07-domain-platform-boundaries.md
    08-design-time-runtime-separation.md
    09-metadata-driven-platform-principles.md
    10-multi-tenancy-principles.md
    11-security-principles.md
    12-integration-principles.md
    13-data-principles.md
    14-cloud-native-principles.md
    15-ai-readiness-principles.md
    16-low-code-principles.md
    17-governance-model.md
    18-documentation-roadmap.md

  architecture/
    01-system-context.md
    02-logical-architecture.md
    03-runtime-architecture.md
    04-deployment-architecture.md
    05-security-architecture.md
    06-data-architecture.md
    07-integration-architecture.md
    08-observability-architecture.md
    09-tenancy-architecture.md
    10-disaster-recovery-architecture.md

  platform/
    identity/
    tenant-management/
    metadata/
    rule-engine/
    decision-engine/
    expression-engine/
    workflow/
    notification/
    document/
    file-storage/
    search/
    audit/
    configuration/
    reporting/
    scheduler/
    event-bus/
    integration-runtime/
    ai-gateway/

  product-studio/
    01-studio-vision.md
    02-studio-logical-architecture.md
    03-artifact-model.md
    04-designer-plugin-contract.md
    05-component-registry.md
    06-preview-and-simulation.md
    07-publication-and-promotion.md
    08-studio-security.md
    designers/

  integration-hub/
    01-hub-vision.md
    02-hub-logical-architecture.md
    03-connector-model.md
    04-mapping-runtime.md
    05-api-registry.md
    06-event-catalogue.md
    07-partner-onboarding.md
    08-integration-monitoring.md
    connectors/

  domains/
    insurance/
      01-domain-overview.md
      02-ubiquitous-language.md
      03-bounded-context-map.md
      04-domain-capability-map.md
      proposal/
      policy/
      endorsement/
      claims/
      billing/
      collections/
      renewal/
      cancellation/

  contracts/
    openapi/
    events/
    metadata-schemas/
    configuration-schemas/
    component-schemas/
    ai-tools/

  data/
    ownership/
    conceptual-models/
    logical-models/
    lineage/
    retention/
    data-products/

  security/
    threat-models/
    roles/
    permissions/
    data-classification/
    controls/
    incident-response/

  operations/
    compose/
    deployment/
    observability/
    backup-restore/
    runbooks/
    service-objectives/
    capacity/

  governance/
    adrs/
    standards/
    exceptions/
    reviews/
    maturity/
    roadmap/

  implementation/
    coding-standards/
    service-template/
    frontend-standards/
    testing/
    migration-guides/
    cursor/

  training/
    architecture-overview/
    developer-onboarding/
    product-studio/
    integration-hub/
    operations/
```

---

## 11. Repository README

The root `README.md` shall provide:

- platform summary;
- document map;
- reading paths;
- repository conventions;
- current status;
- owners;
- review process;
- contribution instructions;
- generated-document policy;
- links to current approved documents.

---

## 12. Folder README Files

Every major folder should contain a `README.md` explaining:

- purpose;
- included document types;
- owner;
- document order;
- naming rules;
- required templates;
- review process.

---

# Part IV — Naming and Numbering

---

## 13. File Naming

File names shall:

- use lowercase;
- use hyphens;
- avoid spaces;
- begin with an ordering number where sequence matters;
- describe content clearly;
- avoid temporary names such as `final`, `new`, `latest`, or `copy`.

### 13.1 Good Examples

```text
03-runtime-architecture.md
05-endorsement-workflow.md
adr-001-use-temporal-for-endorsement.md
policy-service-openapi.yaml
policy-issued-v1.json
```

### 13.2 Poor Examples

```text
architecture-final-new.md
serviceDoc2.md
policy_latest.yaml
temp-design.md
```

---

## 14. Document Identifiers

Important documents should use stable identifiers.

Examples:

```text
FND-001
ARCH-VIEW-003
PLAT-META-004
DOM-INS-END-002
OPS-RUN-014
ADR-027
STD-API-001
EXC-SEC-003
```

Identifiers remain stable even if the title changes.

---

## 15. Versioning

Documents shall use semantic-style versions where useful.

### 15.1 Major Version

Used when:

- architecture direction changes materially;
- responsibilities change;
- major assumptions change;
- previous implementation guidance becomes incompatible.

### 15.2 Minor Version

Used when:

- sections are added;
- guidance is expanded;
- compatible decisions are incorporated.

### 15.3 Patch Version

Used for:

- corrections;
- wording;
- broken links;
- diagram fixes;
- non-semantic updates.

---

# Part V — Document Metadata

---

## 16. Required Document Header

Every formal architecture document shall begin with:

```text
# Document Title
Version: x.y.z
Status: Draft | Review | Approved | Deprecated | Superseded
Last Updated: YYYY-MM-DD
Author: Team or Role
Document ID: Optional stable identifier
Owner: Accountable owner
Review Date: YYYY-MM-DD
```

### 16.1 Optional Metadata

- approvers;
- classification;
- audience;
- related ADRs;
- supersedes;
- superseded by;
- repository path;
- implementation status.

---

## 17. Status Model

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review
    Review --> Draft: Changes required
    Review --> Approved
    Approved --> Deprecated
    Approved --> Superseded
    Deprecated --> Superseded
    Superseded --> Archived
    Archived --> [*]
```

### 17.1 Draft

Actively being developed.

### 17.2 Review

Ready for formal review.

### 17.3 Approved

Current authoritative guidance.

### 17.4 Deprecated

Still valid temporarily but replacement is planned.

### 17.5 Superseded

Replaced by another document or version.

### 17.6 Archived

Preserved for history but excluded from current navigation.

---

# Part VI — Standard Document Structure

---

## 18. Architecture Document Template

A detailed architecture document should include, where relevant:

1. Purpose;
2. Scope;
3. Audience;
4. Context;
5. Goals;
6. Non-goals;
7. Principles;
8. Responsibilities;
9. Architecture;
10. Components;
11. Interactions;
12. Data;
13. APIs;
14. Events;
15. Security;
16. Multi-tenancy;
17. Deployment;
18. Observability;
19. Reliability;
20. Scalability;
21. Testing;
22. Migration;
23. Risks;
24. Trade-offs;
25. Alternatives;
26. Open questions;
27. References;
28. Review and approval criteria.

Not every document needs every section, but omissions shall be intentional.

---

## 19. Service Specification Template

Each platform or domain service specification should include:

- mission;
- capability ownership;
- bounded context;
- responsibilities;
- non-responsibilities;
- aggregate ownership;
- REST APIs;
- events;
- persistence;
- tenant model;
- security;
- dependencies;
- failure modes;
- deployment;
- observability;
- service objectives;
- tests;
- migration;
- runbooks;
- roadmap.

---

## 20. Workflow Specification Template

Each important workflow should include:

- business purpose;
- trigger;
- participants;
- owning domain;
- workflow ID strategy;
- tenant context;
- steps;
- Activities;
- signals;
- timers;
- human tasks;
- retries;
- compensation;
- cancellation;
- domain commands;
- events;
- failure states;
- audit;
- observability;
- versioning;
- replay constraints;
- acceptance tests.

---

## 21. API Specification Template

The human-readable API document should include:

- API purpose;
- owner;
- base path;
- authentication;
- tenant context;
- permissions;
- resources;
- commands;
- idempotency;
- errors;
- pagination;
- versioning;
- examples;
- deprecation.

The OpenAPI document is the machine-readable contract.

---

## 22. Event Specification Template

Every event document should include:

- event name;
- owner;
- meaning;
- producer;
- consumers;
- topic;
- partition key;
- envelope;
- payload schema;
- tenant behavior;
- ordering assumptions;
- idempotency guidance;
- retention;
- replay;
- privacy;
- compatibility.

---

## 23. Runbook Template

A runbook should include:

- service;
- owner;
- severity;
- symptoms;
- diagnostics;
- dashboards;
- likely causes;
- safe actions;
- unsafe actions;
- rollback;
- escalation;
- validation;
- evidence;
- post-incident follow-up.

---

# Part VII — Diagram Standards

---

## 24. Diagram Principle

Diagrams shall communicate decisions, not decorate documents.

Each diagram shall have:

- title or surrounding explanation;
- defined scope;
- consistent terminology;
- readable labels;
- relationship to text;
- maintained source.

---

## 25. Mermaid as Default

Mermaid should be the default diagram format for Markdown documentation when it can express the view clearly.

Advantages:

- text-based;
- version-controlled;
- reviewable;
- searchable;
- easy to update;
- suitable for repository workflows.

---

## 26. Diagram Types

Recommended diagram types include:

- system context;
- container or service view;
- component view;
- domain context map;
- sequence;
- state machine;
- flowchart;
- class model;
- entity relationship;
- deployment;
- data lineage;
- capability map.

---

## 27. Diagram Identification

Important diagrams should have stable IDs.

Examples:

```text
ARCH-VIEW-001 — System Context
ARCH-VIEW-003 — Runtime Architecture
DOM-INS-CTX-002 — Insurance Context Map
WF-END-001 — Endorsement Workflow
```

---

## 28. Diagram Consistency

A service name in diagrams shall match:

- service catalogue;
- API registry;
- Compose service name where relevant;
- documentation title;
- ownership records.

---

# Part VIII — Documentation Production Sequence

---

## 29. Roadmap Overview

The next documentation programme should proceed in controlled layers.

```mermaid
flowchart LR
    F["Foundation Complete"]
    A["Architecture Views"]
    P["Platform Services"]
    S["Product Studio"]
    I["Integration Hub"]
    D["Insurance Domain"]
    C["Contracts"]
    O["Operations"]
    M["Implementation Packs"]
    T["Training"]

    F --> A
    A --> P
    A --> S
    A --> I
    A --> D
    P --> C
    S --> C
    I --> C
    D --> C
    C --> O
    O --> M
    M --> T
```

Some streams may proceed in parallel after shared boundaries are stable.

---

## 30. Phase 1 — Foundation Completion

Status:

- files `01` through `18` define the initial foundation;
- remaining work includes cross-document review, link validation, glossary alignment, and approval.

### 30.1 Phase 1 Deliverables

- foundation index;
- consolidated glossary;
- cross-reference validation;
- principle conflicts resolved;
- foundation review package;
- approval record.

---

## 31. Phase 2 — Core Architecture Views

Recommended sequence:

1. `architecture/01-system-context.md`
2. `architecture/02-logical-architecture.md`
3. `architecture/03-runtime-architecture.md`
4. `architecture/04-deployment-architecture.md`
5. `architecture/05-security-architecture.md`
6. `architecture/06-data-architecture.md`
7. `architecture/07-integration-architecture.md`
8. `architecture/08-observability-architecture.md`
9. `architecture/09-tenancy-architecture.md`
10. `architecture/10-disaster-recovery-architecture.md`

### 31.1 Why This Phase Comes Next

The views create a shared map before teams define detailed services.

Without these views, service documents may diverge in:

- naming;
- ownership;
- boundaries;
- interactions;
- deployment;
- tenancy;
- security.

---

## 32. Phase 3 — Product Studio Architecture

Because implementation begins with Product Studio, its documentation should be produced immediately after the first architecture views.

Recommended sequence:

1. Studio vision and scope;
2. Studio logical architecture;
3. artifact model;
4. draft workspace;
5. designer plugin contract;
6. component registry;
7. validation framework;
8. preview and simulation;
9. publication and activation;
10. Studio security;
11. frontend architecture;
12. initial designer specifications.

### 32.1 Initial Designer Specifications

- Product Designer;
- Form Designer;
- Field Designer;
- Rule Designer;
- Workflow Designer;
- Decision Table Designer;
- Expression Designer;
- Mapping Designer;
- Document Template Designer;
- Notification Designer.

---

## 33. Phase 4 — Integration Hub Architecture

Integration Hub may proceed in parallel with Product Studio after shared architecture views are stable.

Recommended sequence:

1. Hub vision and scope;
2. logical architecture;
3. connector model;
4. mapping runtime;
5. API registry;
6. event catalogue;
7. partner onboarding;
8. credential and secret handling;
9. retries and dead-letter handling;
10. monitoring;
11. connector SDK;
12. initial connector specifications.

---

## 34. Phase 5 — Platform Service Specifications

Recommended priority:

### 34.1 Foundation Services

1. Identity Platform;
2. Tenant Management;
3. Metadata Service;
4. Configuration Service;
5. Audit Service;
6. Event Bus standards.

### 34.2 Execution Engines

7. Rule Engine;
8. Decision Engine;
9. Expression Engine;
10. Workflow Engine;
11. Scheduler.

### 34.3 Content and Communication

12. Document Service;
13. File Storage Service;
14. Notification Service;
15. Search Service;
16. Reporting Service.

### 34.4 Advanced Capabilities

17. Integration Runtime;
18. AI Gateway;
19. Low-Code Component Registry;
20. Reference Data Service.

---

## 35. Phase 6 — Insurance Domain Architecture

Recommended sequence:

1. Insurance domain overview;
2. ubiquitous language;
3. bounded-context map;
4. domain capability map;
5. Party or Business Person boundary;
6. Proposal;
7. Product Interpretation;
8. Underwriting;
9. Policy;
10. Endorsement;
11. Billing;
12. Claims;
13. Collections;
14. Renewal;
15. Cancellation.

### 35.1 Endorsement Priority

Endorsement should receive early detailed documentation because it validates:

- Temporal;
- policy versioning;
- rule execution;
- decision execution;
- billing adjustments;
- integrations;
- documents;
- notifications;
- effective dating;
- compensation.

---

## 36. Phase 7 — Contracts

Contracts should be created continuously alongside service and domain specifications.

Required contract families:

- OpenAPI;
- Kafka event schemas;
- metadata schemas;
- component schemas;
- configuration schemas;
- AI tool schemas;
- mapping schemas.

Contract documentation shall never wait until the end of implementation.

---

## 37. Phase 8 — Operations and Reliability

Required documentation:

- Compose topology;
- deployment guide;
- configuration guide;
- secret rotation;
- observability;
- backup;
- restore;
- disaster recovery;
- service objectives;
- capacity planning;
- incident response;
- runbooks.

---

## 38. Phase 9 — Cursor Implementation Pack

The architecture repository shall produce a Cursor-ready implementation pack.

Recommended documents:

- `AGENTS.md`;
- root architecture rules;
- Java service rules;
- frontend rules;
- metadata rules;
- API rules;
- event rules;
- testing rules;
- branch and worktree strategy;
- agent task templates;
- implementation phase prompts;
- code-review checklist;
- architecture fitness-function checklist.

### 38.1 Cursor Pack Purpose

The pack shall make architecture guidance actionable during implementation.

It shall not replace the canonical architecture documents.

---

## 39. Phase 10 — Training and Onboarding

Training material should include:

- platform overview;
- architecture principles;
- development setup;
- service-template use;
- Product Studio authoring;
- Integration Hub connector development;
- Temporal workflow development;
- multi-tenancy;
- security;
- operations;
- AI and low-code governance.

---

# Part IX — Parallel Workstreams

---

## 40. Controlled Parallelism

The programme shall support parallel work where dependencies are explicit.

```mermaid
flowchart TB
    Foundation["Approved Foundation"]
    CoreViews["Core Architecture Views"]
    Studio["Product Studio Stream"]
    Hub["Integration Hub Stream"]
    Platform["Platform Services Stream"]
    Insurance["Insurance Domain Stream"]
    Ops["Operations Stream"]

    Foundation --> CoreViews
    CoreViews --> Studio
    CoreViews --> Hub
    CoreViews --> Platform
    CoreViews --> Insurance
    Studio --> Ops
    Hub --> Ops
    Platform --> Ops
    Insurance --> Ops
```

### 40.1 Parallelism Rules

Parallel teams shall share:

- vocabulary;
- service catalogue;
- API rules;
- event envelope;
- tenant model;
- security model;
- data ownership;
- deployment baseline.

---

## 41. Product Studio and Integration Hub Parallelism

The Product Studio and Integration Hub streams may proceed in parallel.

Shared dependencies include:

- Metadata Service;
- Identity Platform;
- Tenant Management;
- Audit Service;
- Configuration Service;
- schema registry;
- OpenAPI standards;
- Docker Compose;
- observability.

Boundary disputes shall be resolved before both teams implement incompatible assumptions.

---

# Part X — Traceability

---

## 42. Traceability Model

The documentation system shall support traceability from strategy to operation.

```mermaid
flowchart LR
    Goal["Business Goal"]
    Capability["Capability"]
    Principle["Architecture Principle"]
    View["Architecture View"]
    Service["Service or Context"]
    Contract["API, Event, or Schema"]
    Code["Implementation"]
    Test["Test Evidence"]
    Deploy["Deployment"]
    Metric["Operational Metric"]

    Goal --> Capability
    Capability --> Principle
    Principle --> View
    View --> Service
    Service --> Contract
    Contract --> Code
    Code --> Test
    Test --> Deploy
    Deploy --> Metric
```

---

## 43. Traceability Identifiers

Documents should reference stable identifiers such as:

- capability ID;
- principle ID;
- quality-attribute scenario ID;
- service ID;
- API ID;
- event ID;
- schema ID;
- ADR ID;
- risk ID;
- test ID;
- runbook ID.

---

## 44. Code Linkage

Service repositories should link to:

- service specification;
- relevant ADRs;
- OpenAPI;
- events;
- database migrations;
- runbooks;
- deployment definitions.

The service `README.md` should provide these links.

---

## 45. Ticket and Roadmap Linkage

Implementation tickets should reference:

- architecture document;
- section;
- ADR;
- acceptance criteria;
- contract version;
- quality scenario.

---

# Part XI — Contracts and Generated Documentation

---

## 46. OpenAPI Documentation

OpenAPI shall be:

- stored in source control;
- validated in CI;
- rendered into browsable documentation;
- linked from service docs;
- versioned;
- reviewed for compatibility.

Swagger UI or an equivalent OpenAPI viewer may be used for UI teams and integration consumers.

---

## 47. Event Documentation

Event schemas shall be:

- stored in source control;
- catalogued;
- validated;
- rendered into human-readable documentation;
- linked to producers and consumers.

---

## 48. Metadata Schema Documentation

Every metadata schema should produce:

- field descriptions;
- constraints;
- examples;
- lifecycle;
- dependencies;
- runtime provider;
- migration guidance.

Generated schema documentation shall not replace semantic explanation.

---

## 49. Database Documentation

Database documentation should include:

- ownership;
- conceptual model;
- logical model;
- migrations;
- indexes;
- retention;
- backup;
- access restrictions.

Physical schema documentation shall remain service-owned.

---

# Part XII — Review and Approval

---

## 50. Review Types

### 50.1 Editorial Review

Checks:

- clarity;
- grammar;
- structure;
- links;
- terminology.

### 50.2 Technical Review

Checks:

- correctness;
- feasibility;
- consistency;
- implementation alignment.

### 50.3 Architecture Review

Checks:

- principles;
- boundaries;
- quality attributes;
- cross-team impact;
- ADRs.

### 50.4 Security and Privacy Review

Checks:

- identity;
- authorization;
- tenant isolation;
- data classification;
- privacy;
- audit;
- threats.

### 50.5 Operational Review

Checks:

- deployability;
- observability;
- backup;
- restore;
- capacity;
- support.

### 50.6 Domain Review

Checks:

- terminology;
- invariants;
- processes;
- business meaning;
- regulatory interpretation.

---

## 51. Risk-Based Review Matrix

| Document Type | Minimum Review |
|---|---|
| Foundation principle | Architecture Review Board |
| Domain aggregate specification | Domain Architect and Engineering |
| Public REST API | Service Owner, Integration, Security |
| Event schema | Producer Owner, Integration, Consumers |
| Security architecture | Security and Architecture |
| AI high-risk use case | AI Governance, Security, Data, Domain |
| Low-risk label configuration | Product Owner or delegated reviewer |
| Production runbook | Service Owner and Operations |
| Disaster recovery plan | Operations, Data, Security, Architecture |

---

## 52. Approval Evidence

Approval should record:

- document ID;
- version;
- approver;
- role;
- date;
- decision;
- conditions;
- unresolved risks;
- review date.

---

# Part XIII — Quality Assurance

---

## 53. Documentation Quality Dimensions

- correctness;
- completeness;
- consistency;
- clarity;
- traceability;
- freshness;
- navigability;
- testability;
- ownership;
- accessibility.

---

## 54. Automated Checks

CI should check:

- required header;
- valid status;
- valid dates;
- broken internal links;
- missing referenced files;
- duplicate document IDs;
- Mermaid syntax where tooling permits;
- prohibited technology references;
- missing owners;
- overdue review date;
- invalid file names;
- OpenAPI validity;
- event-schema validity;
- spelling of canonical service names.

---

## 55. Manual Quality Checklist

Reviewers should verify:

- document purpose is clear;
- scope and non-scope are explicit;
- responsibilities are unambiguous;
- diagrams agree with text;
- APIs and events have owners;
- tenant behavior is documented;
- security is documented;
- data ownership is documented;
- failure behavior is documented;
- alternatives and trade-offs are recorded;
- implementation guidance is actionable.

---

## 56. Documentation Metrics

Potential metrics:

- documents by status;
- overdue reviews;
- broken links;
- missing owners;
- services without specifications;
- APIs without OpenAPI;
- events without schemas;
- runbooks missing;
- average review time;
- stale diagrams;
- implementation tickets without architecture links;
- exceptions caused by missing guidance.

---

# Part XIV — Maintenance

---

## 57. Review Cadence

Suggested cadence:

| Document Type | Review Frequency |
|---|---|
| Platform vision | Annual or strategic change |
| Architecture principles | Annual or major incident |
| Quality attributes | Semi-annual |
| Architecture views | Quarterly or major change |
| Service specifications | Each major release |
| API and event contracts | Every change |
| Runbooks | Quarterly and after incidents |
| Security documentation | Quarterly or threat change |
| AI use-case documentation | Each model, prompt, or policy change |
| ADRs | When assumptions materially change |

---

## 58. Change Triggers

Documentation shall be updated when:

- architecture changes;
- service ownership changes;
- API changes;
- event changes;
- metadata schema changes;
- deployment changes;
- incident exposes a gap;
- new tenant isolation tier is introduced;
- model or AI policy changes;
- capability is deprecated;
- operational procedure changes.

---

## 59. Staleness Handling

A stale document shall be:

- flagged;
- assigned to owner;
- reviewed;
- updated;
- deprecated;
- superseded;
- archived.

Stale approved documentation is a governance risk.

---

## 60. Archival

Superseded documents shall remain available for:

- historical understanding;
- audit;
- migration;
- incident investigation.

Archived documents shall be excluded from the main current-document navigation.

---

# Part XV — AI-Assisted Documentation

---

## 61. AI Use in Documentation

AI may assist with:

- drafting;
- summarization;
- cross-reference suggestions;
- glossary consistency;
- diagram suggestions;
- test-case generation;
- change-impact analysis;
- broken-link explanation;
- release-note drafting.

---

## 62. AI Documentation Controls

AI-generated content shall:

- remain draft until reviewed;
- cite source documents internally where appropriate;
- avoid inventing decisions;
- preserve canonical terminology;
- not alter approved documents automatically;
- not expose secrets or restricted data;
- record material assistance where governance requires it.

---

## 63. Retrieval for Architecture Assistance

An internal architecture assistant may index approved documentation.

The retrieval system shall:

- distinguish approved and draft documents;
- return document version;
- preserve classification;
- respect repository access;
- avoid treating superseded documents as current;
- provide source references.

---

# Part XVI — Documentation for Cursor Implementation

---

## 64. Cursor Documentation Layers

Cursor-oriented documentation should be divided into:

### 64.1 Stable Rules

Examples:

- architecture boundaries;
- Java rules;
- REST standards;
- data ownership;
- tenant enforcement;
- testing;
- security.

### 64.2 Task-Specific Agent Instructions

Examples:

- implement Metadata Service draft API;
- implement Studio Form Designer;
- implement connector registry;
- implement Temporal endorsement worker.

### 64.3 Skills

Reusable implementation methods such as:

- create Spring Boot service;
- add OpenAPI endpoint;
- add Kafka event;
- add Flyway migration;
- add Testcontainers test;
- add React and Mantine UI module.

### 64.4 Repository Context

Examples:

- service map;
- module map;
- current phase;
- allowed dependencies;
- current ADRs;
- definition of done.

---

## 65. Cursor Pack Governance

Cursor instructions shall:

- link to canonical documents;
- avoid duplicating large architecture sections;
- identify precedence;
- be versioned;
- be reviewed;
- be updated when architecture changes;
- avoid hidden instructions that conflict with approved architecture.

---

## 66. Parallel Branch Documentation

Parallel implementation branches shall identify:

- workstream;
- owning team or agent;
- affected services;
- affected contracts;
- architecture references;
- merge dependencies;
- migration conflicts;
- acceptance criteria.

---

# Part XVII — Completion Criteria by Document Family

---

## 67. Foundation Completion Criteria

Foundation is complete when:

- all 18 documents exist;
- cross-links are valid;
- terminology is consistent;
- major principles do not conflict;
- owners are assigned;
- review comments are resolved;
- status moves to Approved.

---

## 68. Architecture View Completion Criteria

A view is complete when:

- scope is explicit;
- diagram exists;
- text explains the diagram;
- ownership is shown;
- security and tenancy are addressed;
- dependencies are identified;
- related ADRs are linked;
- review is complete.

---

## 69. Service Specification Completion Criteria

A service specification is complete when:

- responsibility and non-responsibility are explicit;
- APIs and events are defined;
- data ownership is defined;
- tenant behavior is defined;
- security is defined;
- deployment is defined;
- observability is defined;
- failure modes are defined;
- tests and runbooks are defined;
- owner approves it.

---

## 70. Contract Completion Criteria

A contract is complete when:

- machine-readable schema exists;
- owner exists;
- version exists;
- examples exist;
- compatibility is defined;
- tenant behavior is defined;
- security is defined;
- validation passes;
- consumer guidance exists.

---

## 71. Runbook Completion Criteria

A runbook is complete when:

- symptoms are recognizable;
- diagnostics are usable;
- actions are safe;
- escalation is defined;
- rollback is defined;
- validation is defined;
- owner has tested it.

---

# Part XVIII — Programme Roadmap

---

## 72. Roadmap Stages

### Stage 1 — Foundation Review

- validate 18 foundation files;
- normalize references;
- produce glossary;
- approve baseline.

### Stage 2 — Architecture Views

- create the ten core architecture views;
- establish diagram and service naming.

### Stage 3 — Product Studio and Integration Hub

- document both streams in parallel;
- lock shared platform contracts.

### Stage 4 — Foundation Platform Services

- Identity;
- Tenant;
- Metadata;
- Audit;
- Configuration;
- Event standards.

### Stage 5 — Execution Engines and Endorsement

- Rule;
- Decision;
- Expression;
- Workflow;
- Endorsement domain.

### Stage 6 — Remaining Insurance Core

- Policy;
- Billing;
- Claims;
- Collections;
- Renewal;
- Cancellation.

### Stage 7 — Operations and Production Readiness

- deployment;
- observability;
- backup;
- restore;
- disaster recovery;
- support.

### Stage 8 — Cursor Implementation Pack

- rules;
- agents;
- skills;
- workstream prompts;
- branch model.

### Stage 9 — Training and Adoption

- onboarding;
- design-time author training;
- integration training;
- operations training.

### Stage 10 — Second-Domain Validation

- choose second domain;
- validate platform neutrality;
- update architecture from evidence.

---

## 73. Suggested Immediate Next Documents

After foundation approval, the recommended next documents are:

1. `architecture/01-system-context.md`
2. `architecture/02-logical-architecture.md`
3. `architecture/03-runtime-architecture.md`
4. `product-studio/01-studio-vision.md`
5. `integration-hub/01-hub-vision.md`
6. `platform/metadata/01-metadata-service-overview.md`
7. `domains/insurance/03-bounded-context-map.md`
8. `domains/insurance/endorsement/01-endorsement-context.md`

This sequence supports controlled Product Studio implementation while Integration Hub proceeds in parallel.

---

# Part XIX — Risks

---

## 74. Documentation Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| DOC-001 | Documents become inconsistent | Conflicting implementation | Canonical ownership and reviews |
| DOC-002 | Documentation lags code | Loss of trust | Release gates and code linkage |
| DOC-003 | Too much documentation before evidence | Waste and delay | Risk-based sequencing |
| DOC-004 | Missing owner | Stale content | Mandatory ownership |
| DOC-005 | Diagrams drift from reality | Misleading architecture | Review and automated linkage |
| DOC-006 | Generated content invents decisions | Architecture error | Human review and source grounding |
| DOC-007 | Duplicate source of truth | Confusion | Canonical document policy |
| DOC-008 | Product Studio and Hub assumptions diverge | Rework | Shared architecture views |
| DOC-009 | Contracts documented late | Integration failure | Contract-first delivery |
| DOC-010 | Runbooks untested | Incident delay | Operational exercises |
| DOC-011 | Cursor instructions conflict with architecture | Incorrect code | Precedence and links |
| DOC-012 | Superseded documents appear current | Wrong decisions | Status and navigation controls |

---

# Part XX — Anti-Patterns

---

## 75. Prohibited Documentation Anti-Patterns

### 75.1 Final-New-Latest Files

File names shall not encode uncontrolled revision history.

### 75.2 Diagram Without Explanation

A diagram shall not stand alone without scope and interpretation.

### 75.3 Architecture Only in Presentation Slides

Slides may summarize but shall not replace canonical Markdown documentation.

### 75.4 Contract Only in Code

APIs, events, and schemas shall be documented and discoverable.

### 75.5 Documentation After Implementation

Documentation shall be created as part of design and delivery.

### 75.6 Copy-Pasted Principles

Documents shall link to canonical principles rather than duplicating and modifying them.

### 75.7 Unowned Runbook

Operational instructions require an accountable owner.

### 75.8 AI Auto-Approval

AI-generated architecture text shall not become approved automatically.

### 75.9 Hidden Cursor Rules

Implementation agents shall not rely on rules unavailable to human reviewers.

### 75.10 Archived Content in Current Navigation

Superseded content shall not appear as current guidance.

### 75.11 Documentation Without Audience

Every document shall have a clear use and reader.

### 75.12 Over-Documentation Without Prioritization

The programme shall document high-impact architecture first.

---

# Part XXI — Advantages

---

## 76. Advantages

### 76.1 Shared Understanding

Teams work from the same architecture and vocabulary.

### 76.2 Controlled Parallel Delivery

Product Studio, Integration Hub, platform, and domain teams can proceed with explicit dependencies.

### 76.3 Faster Onboarding

New team members can follow clear reading paths.

### 76.4 Better Implementation Quality

Services and contracts are designed before incompatible code is created.

### 76.5 Better Governance

ADRs, standards, and review evidence remain discoverable.

### 76.6 Better Operations

Runbooks, service objectives, and recovery procedures reduce incident risk.

### 76.7 Better AI Assistance

Structured, versioned documentation improves retrieval and implementation-agent accuracy.

---

# Part XXII — Limitations and Trade-Offs

---

## 77. Limitations

### 77.1 Ongoing Maintenance

Documentation requires continuing ownership.

### 77.2 Review Effort

Important documents require multidisciplinary review.

### 77.3 Risk of Premature Detail

Some implementation details should wait for evidence.

### 77.4 Tooling Investment

Automation, rendering, search, and validation require setup.

### 77.5 Parallel Change Complexity

Multiple teams may update linked documents simultaneously.

---

## 78. Trade-Off Matrix

| Decision | Benefit | Cost |
|---|---|---|
| Canonical Markdown repository | Reviewable and portable | Requires discipline |
| Detailed service specifications | Implementation clarity | Authoring effort |
| Contract-first documentation | Integration safety | Earlier design work |
| Mermaid diagrams | Version control | Visual limitations |
| Stable document IDs | Traceability | Governance overhead |
| AI-assisted drafting | Speed | Review and hallucination risk |
| Documentation release gates | Freshness | Delivery effort |
| Archived history | Auditability | Repository growth |

---

# Part XXIII — Metrics and Governance

---

## 79. Documentation Dashboard

The governance dashboard should track:

- total documents;
- documents by status;
- overdue review dates;
- broken links;
- documents without owners;
- services without specifications;
- APIs without OpenAPI;
- events without schemas;
- runbooks not tested;
- ADRs by status;
- stale Cursor rules;
- architecture-to-code traceability coverage.

---

## 80. Documentation Review Forum

A regular documentation review may include:

- Enterprise Platform Architect;
- Documentation Owner;
- Product Studio Architect;
- Integration Architect;
- Domain Architect;
- Security Architect;
- Operations Representative;
- Engineering Representatives.

The forum shall focus on:

- gaps;
- conflicts;
- stale content;
- delivery dependencies;
- ownership;
- approval;
- automation.

---

## 81. Documentation Fitness Functions

Automated controls should verify:

- required metadata header;
- valid file name;
- stable document ID where required;
- valid internal links;
- approved service names;
- no prohibited technologies;
- OpenAPI references;
- event-schema references;
- owner present;
- review date present;
- status valid;
- archived files excluded from current index;
- Cursor rules link to canonical architecture.

---

# Part XXIV — Open Questions

---

## 82. Open Questions

1. Which repository will become the canonical architecture repository?
2. Who owns the root documentation index?
3. Which rendering platform will publish the architecture book?
4. Which CI tools will validate Markdown and Mermaid?
5. Which document metadata fields are mandatory in Phase 1?
6. Which documents require stable identifiers?
7. Which review cadence is practical for each family?
8. How will approved and draft documents be separated in published views?
9. How will OpenAPI and event catalogues be rendered?
10. Which glossary tool or format will be used?
11. How will Cursor rules link to architecture sections?
12. Which documents are required before Product Studio coding begins?
13. Which documents are required before Integration Hub coding begins?
14. Which runbooks are required before initial production?
15. How will documentation freshness affect release approval?
16. Which AI model may assist internal documentation?
17. How will restricted architecture content be protected?
18. Which second domain will validate the documentation structure?
19. How will diagrams be tested for consistency?
20. Who approves the foundation set?

---

## 83. References

### 83.1 Repository References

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
- [`16-low-code-principles.md`](./16-low-code-principles.md)
- [`17-governance-model.md`](./17-governance-model.md)

### 83.2 External References

- ISO/IEC/IEEE 42010 architecture-description principles
- arc42 documentation concepts
- C4 model concepts
- Docs as Code practices
- Architecture Decision Record practices
- Team Topologies by Matthew Skelton and Manuel Pais
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- OpenAPI Specification
- AsyncAPI Specification
- JSON Schema
- Mermaid documentation concepts
- OpenTelemetry documentation concepts
- Docker Compose Specification

---

## 84. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- documentation mission and principles are accepted;
- audience model is accepted;
- taxonomy and repository structure are accepted;
- naming, numbering, metadata, status, and templates are accepted;
- diagram standards are accepted;
- production sequence and parallel workstreams are accepted;
- traceability model is accepted;
- review and quality controls are accepted;
- maintenance, AI assistance, Cursor linkage, and completion criteria are accepted;
- anti-patterns are accepted.

This document may move from `Review` to `Approved` when:

- canonical repository is selected;
- root documentation owner is assigned;
- repository structure is created;
- README and templates are created;
- foundation review is completed;
- next architecture-view documents are approved for production;
- CI validation is selected;
- document-review cadence is approved;
- required documentation fitness functions are implemented or scheduled.
