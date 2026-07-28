# Platform Capability Map
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the authoritative capability map for the Metadata-Driven Enterprise Digital Platform.

The capability map describes what the platform must be able to do, independent of specific implementation details, organizational structures, or deployment boundaries.

It provides a stable business and architecture view that supports:

- platform scope management;
- platform and domain separation;
- service decomposition;
- roadmap planning;
- team ownership;
- investment prioritization;
- reuse analysis;
- architecture governance;
- domain onboarding;
- platform maturity assessment;
- dependency analysis;
- gap identification.

The capability map is intentionally technology-neutral at its highest levels. Technology mappings are included only where they clarify current implementation direction.

The map distinguishes five capability classes:

1. Experience Capabilities;
2. Design-Time Capabilities;
3. Runtime Platform Capabilities;
4. Integration and Operations Capabilities;
5. Domain Capabilities.

This distinction is essential because the platform shall remain domain-neutral while enabling insurance and future domains.

---

## 2. Relationship to Other Foundation Documents

This document is governed by:

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)

The platform vision defines the strategic direction.

The business context defines enterprise needs.

The architecture principles define mandatory boundaries and decision rules.

The quality attributes define measurable expectations.

This capability map organizes the required business and technical capabilities into a coherent structure that can later be mapped to services, products, teams, and implementation phases.

---

## 3. Capability Definition

A capability is an ability that the enterprise, platform, or domain must possess to achieve a business or operational outcome.

A capability is not necessarily:

- one service;
- one application;
- one team;
- one database;
- one API;
- one metadata artifact;
- one deployment unit.

A capability may be realized by multiple components.

A component may contribute to multiple capabilities.

For example:

- the Metadata Service supports artifact governance, publication, activation, and runtime resolution;
- Product Studio supports several design-time capabilities;
- Temporal supports durable workflow execution but does not own business process meaning;
- Insurance Core realizes insurance-domain capabilities by consuming platform capabilities.

---

## 4. Capability Classification Rules

### 4.1 Platform Capability

A capability is a platform capability when:

- it is reusable across multiple domains;
- its semantics can remain domain-neutral;
- it can be provided through a stable contract;
- it has independent lifecycle and ownership;
- it does not own domain aggregates;
- it does not enforce domain-specific invariants.

### 4.2 Domain Capability

A capability is a domain capability when:

- it owns domain meaning;
- it owns business aggregates;
- it enforces domain invariants;
- it owns domain outcomes;
- it publishes domain or integration events;
- it requires domain-specific language.

### 4.3 Experience Capability

A capability is an experience capability when it supports interaction, usability, navigation, rendering, authoring, or administration.

Experience capabilities shall not become authoritative owners of business logic.

### 4.4 Operational Capability

A capability is operational when it supports deployment, observability, reliability, support, recovery, security operations, or platform administration.

### 4.5 Integration Capability

A capability is an integration capability when it enables communication, protocol adaptation, mapping, transformation, partner connectivity, or event distribution.

Integration capability shall not become a hidden business domain.

---

## 5. Capability Map Overview

```mermaid
flowchart TB
    Platform["Enterprise Digital Platform Capabilities"]

    Platform --> Experience["Experience Capabilities"]
    Platform --> DesignTime["Design-Time Capabilities"]
    Platform --> Runtime["Runtime Platform Capabilities"]
    Platform --> Integration["Integration Capabilities"]
    Platform --> DataInfo["Information and Data Capabilities"]
    Platform --> SecurityGov["Security, Governance and Tenancy"]
    Platform --> Operations["Operations and Delivery Capabilities"]
    Platform --> AI["AI Enablement Capabilities"]
    Platform --> Domains["Domain Capabilities"]

    Experience --> RuntimeChannels["Runtime Channels"]
    Experience --> StudioExperience["Studio Experience"]
    Experience --> AdminExperience["Administration Experience"]

    DesignTime --> MetadataAuthoring["Metadata Authoring"]
    DesignTime --> Validation["Validation and Simulation"]
    DesignTime --> Publication["Review, Publication and Promotion"]

    Runtime --> RuleRuntime["Rule Runtime"]
    Runtime --> WorkflowRuntime["Workflow Runtime"]
    Runtime --> DecisionRuntime["Decision Runtime"]
    Runtime --> ExpressionRuntime["Expression Runtime"]
    Runtime --> NotificationRuntime["Notification Runtime"]
    Runtime --> DocumentRuntime["Document Runtime"]

    Integration --> REST["REST APIs"]
    Integration --> Kafka["Kafka Events"]
    Integration --> Connectors["Connectors"]
    Integration --> Mapping["Mapping and Transformation"]

    DataInfo --> Search["Search"]
    DataInfo --> Reporting["Reporting"]
    DataInfo --> ReferenceData["Reference Data"]
    DataInfo --> FileStorage["File and Object Storage"]

    SecurityGov --> Identity["Identity and Access"]
    SecurityGov --> Tenant["Tenant Management"]
    SecurityGov --> Audit["Audit"]
    SecurityGov --> Config["Configuration and Feature Management"]

    Operations --> Compose["Docker Compose Environments"]
    Operations --> Observability["Observability"]
    Operations --> Reliability["Reliability and Recovery"]
    Operations --> DevSecOps["DevSecOps"]

    AI --> AIGateway["AI Gateway"]
    AI --> AIPolicy["AI Policy and Evaluation"]
    AI --> AgentTools["Agent Tool Governance"]

    Domains --> Insurance["Insurance Domain"]
    Domains --> Banking["Future Banking Domain"]
    Domains --> Healthcare["Future Healthcare Domain"]
    Domains --> Government["Future Government Domain"]
```

---

# Part I — Experience Capabilities

---

## 6. Experience Capability Group

Experience capabilities support interaction with users, designers, administrators, partners, and operators.

These capabilities shall remain separate from authoritative business logic.

### 6.1 Runtime Channel Experience

#### Purpose

Provide end-user digital experiences for domain transactions.

#### Includes

- responsive web applications;
- mobile-ready experiences;
- partner portals;
- internal operations portals;
- customer portals;
- tenant-branded experiences;
- accessibility;
- localization;
- session handling;
- authorization-aware navigation;
- error presentation;
- metadata-driven form rendering.

#### Primary Consumers

- customers;
- employees;
- partners;
- claims handlers;
- underwriters;
- billing users;
- administrators.

#### Current Technology Direction

- React;
- TypeScript;
- Mantine UI;
- generated REST clients;
- metadata-driven rendering components.

#### Non-Responsibilities

- domain invariants;
- authoritative decision execution;
- workflow state ownership;
- persistent business state;
- direct database access.

---

### 6.2 Product Studio Experience

#### Purpose

Provide a governed authoring environment for metadata artifacts.

#### Includes

- workspace management;
- designer navigation;
- artifact explorer;
- version comparison;
- dependency visualization;
- validation display;
- preview;
- simulation;
- comments;
- review;
- approval;
- publication;
- environment promotion;
- tenant overlay authoring;
- audit history.

#### Primary Consumers

- product designers;
- business analysts;
- domain experts;
- integration designers;
- document designers;
- report designers;
- platform administrators.

#### Quality Expectations

- clear validation feedback;
- safe preview;
- explainable dependencies;
- permission-aware operations;
- no production side effects during preview.

---

### 6.3 Administration Experience

#### Purpose

Provide operational and delegated administration interfaces.

#### Includes

- user administration;
- role administration;
- tenant administration;
- feature entitlement;
- configuration;
- metadata activation;
- workflow support;
- integration support;
- audit review;
- service health views;
- support tooling.

#### Non-Responsibilities

- unrestricted data correction;
- direct database manipulation;
- bypass of service authorization;
- silent business-state override.

---

### 6.4 Operator and Support Experience

#### Purpose

Provide operational visibility and controlled support actions.

#### Includes

- service status;
- workflow search;
- failed-activity inspection;
- event lag views;
- integration failure views;
- document status;
- notification status;
- tenant diagnostics;
- runbook links;
- controlled retry;
- controlled replay;
- controlled cancellation.

#### Required Controls

- support role separation;
- tenant-scoped access;
- audit;
- reason capture;
- approval for high-risk actions.

---

# Part II — Design-Time Capabilities

---

## 7. Metadata Authoring Capability Group

### 7.1 Product Definition Authoring

#### Purpose

Define business product structures through metadata.

#### Includes

- product identity;
- editions;
- versions;
- features;
- packages;
- domain-specific attributes;
- dependencies;
- effective dating;
- product lifecycle.

#### Platform Boundary

The platform provides product metadata governance.

Domain services interpret product meaning.

Insurance-specific concepts such as coverages and commitments remain domain-owned.

---

### 7.2 Form Authoring

#### Includes

- forms;
- pages;
- sections;
- groups;
- tabs;
- layouts;
- conditional regions;
- repeatable structures;
- validation messages;
- localization;
- accessibility metadata.

### 7.3 Field Authoring

#### Includes

- identifiers;
- labels;
- data types;
- formats;
- constraints;
- default values;
- lookups;
- visibility;
- enablement;
- required state;
- help content;
- masking;
- classification.

### 7.4 Rule Authoring

#### Includes

- validation rules;
- formulas;
- visibility rules;
- enablement rules;
- required rules;
- defaulting;
- autofill;
- lookup rules;
- routing rules;
- event rules;
- workflow trigger rules.

### 7.5 Workflow Authoring

#### Includes

- workflow definition;
- tasks;
- transitions;
- timers;
- human approvals;
- service activities;
- signals;
- compensation;
- escalation;
- cancellation;
- versioning.

Temporal provides runtime durability.

The Workflow Designer authors metadata or workflow definitions but does not execute production business logic.

### 7.6 Decision Authoring

#### Includes

- decision tables;
- decision trees;
- scoring tables;
- approval matrices;
- reason codes;
- outcome mapping;
- test cases.

### 7.7 Expression Authoring

#### Includes

- expression editing;
- syntax validation;
- context variables;
- function catalogue;
- type checking;
- deterministic preview;
- resource-limit validation.

### 7.8 API Design

#### Includes

- REST resource definitions;
- request schemas;
- response schemas;
- errors;
- authentication requirements;
- authorization requirements;
- tenant behavior;
- idempotency;
- versioning;
- deprecation;
- examples.

### 7.9 Mapping and Transformation Design

#### Includes

- source schema;
- target schema;
- field mapping;
- transformation;
- defaults;
- reference data mapping;
- error policy;
- test cases;
- effective version.

### 7.10 Notification Design

#### Includes

- template;
- channel;
- recipient rules;
- localization;
- consent constraints;
- branding;
- variables;
- fallback channel;
- delivery policy.

### 7.11 Document Template Design

#### Includes

- templates;
- fragments;
- variables;
- conditions;
- styling;
- output format;
- localization;
- signature placeholders;
- retention classification.

### 7.12 Report Design

#### Includes

- datasets;
- measures;
- dimensions;
- filters;
- sorting;
- grouping;
- export;
- authorization;
- scheduling.

### 7.13 Dashboard Design

#### Includes

- widgets;
- layouts;
- filters;
- refresh;
- drill-down;
- tenant scope;
- role visibility.

### 7.14 Reference Data Design

#### Includes

- code lists;
- labels;
- effective dates;
- hierarchy;
- localization;
- tenant overrides;
- deprecation.

### 7.15 Localization Design

#### Includes

- translation bundles;
- labels;
- messages;
- locale formats;
- fallback locale;
- tenant-specific terminology.

---

## 8. Design-Time Governance Capability Group

### 8.1 Draft Management

- artifact creation;
- artifact editing;
- draft status;
- ownership;
- version control;
- conflict handling.

### 8.2 Validation

Validation shall include:

- schema validation;
- semantic validation;
- dependency validation;
- compatibility validation;
- security validation;
- tenant validation;
- performance-limit validation.

### 8.3 Testing

- example-based tests;
- negative tests;
- boundary tests;
- expected outcomes;
- workflow simulation;
- rule tests;
- decision tests;
- mapping tests;
- template tests.

### 8.4 Preview and Simulation

- sandbox runtime;
- controlled data;
- side-effect suppression;
- trace inspection;
- exact version display;
- mocked integrations;
- deterministic replay where possible.

### 8.5 Review and Approval

- reviewer assignment;
- separation of duties;
- comments;
- requested changes;
- approval;
- rejection;
- approval evidence.

### 8.6 Publication

- immutable package creation;
- content hash;
- provenance;
- dependency lock;
- schema version;
- publication event.

### 8.7 Promotion

- environment promotion;
- compatibility validation;
- tenant targeting;
- activation schedule;
- rollback readiness.

### 8.8 Activation

- effective date;
- tenant;
- environment;
- channel;
- locale;
- product version;
- overlay precedence.

### 8.9 Retirement

- supersession;
- withdrawal;
- deactivation;
- retention;
- historical accessibility;
- deletion restrictions.

---

# Part III — Runtime Platform Capabilities

---

## 9. Metadata Runtime Capability Group

### 9.1 Artifact Resolution

Resolve one exact artifact version based on:

- tenant;
- namespace;
- artifact type;
- artifact identifier;
- semantic version;
- product version;
- effective date;
- environment;
- locale;
- channel;
- overlay.

### 9.2 Runtime Cache Management

- immutable artifact cache;
- tenant-aware keys;
- version-aware keys;
- cache warming;
- invalidation events;
- degraded operation;
- cache metrics.

### 9.3 Artifact Compatibility

- runtime-schema compatibility;
- engine compatibility;
- dependency compatibility;
- extension compatibility.

### 9.4 Execution Trace Linkage

- artifact ID;
- version;
- execution ID;
- tenant;
- caller;
- correlation ID;
- input reference;
- output reference;
- duration;
- status.

---

## 10. Business Rule Execution

### Purpose

Execute generic governed rules.

### Supported Rule Types

- validation;
- formula;
- visibility;
- enablement;
- required state;
- default value;
- autofill;
- lookup;
- mapping intent;
- workflow trigger;
- event rule;
- decision rule;
- eligibility;
- classification;
- enrichment;
- routing.

### Consumers

- Product Studio Preview;
- Insurance Core;
- future domain services;
- REST clients;
- batch jobs;
- Temporal Activities;
- event consumers;
- channels through APIs.

### Non-Responsibilities

- direct domain persistence;
- unrestricted external access;
- domain aggregate ownership;
- hidden tenant branching.

---

## 11. Decision Execution

### Includes

- decision tables;
- decision graphs;
- scoring;
- approval selection;
- reason codes;
- explainability;
- trace;
- effective dating;
- tenant-specific decision versions.

### Quality Requirements

- deterministic outcome;
- exact artifact version;
- reason codes;
- bounded execution time;
- protected trace data.

---

## 12. Expression Execution

### Includes

- primitive operations;
- comparisons;
- boolean logic;
- date operations;
- string operations;
- collections;
- null handling;
- allowlisted functions.

### Prohibited Capabilities

- file access;
- process execution;
- network access;
- database access;
- reflection;
- unrestricted loops;
- unrestricted recursion.

---

## 13. Workflow Execution

### Current Runtime

Temporal.

### Includes

- durable workflows;
- human tasks;
- service activities;
- timers;
- signals;
- retries;
- compensation;
- cancellation;
- escalation;
- suspension;
- resumption;
- workflow visibility;
- worker versioning;
- task queues.

### Initial Mandatory Use Case

Insurance endorsement lifecycle.

### Non-Responsibilities

- authoritative policy state;
- authoritative billing state;
- direct database mutation;
- domain invariant enforcement.

---

## 14. Notification Execution

### Includes

- request acceptance;
- template resolution;
- recipient resolution;
- channel selection;
- localization;
- provider routing;
- retry;
- delivery status;
- suppression;
- consent;
- audit;
- failed-delivery handling.

### Channels

- email;
- SMS;
- push;
- in-application notification;
- governed webhook notification.

---

## 15. Document Execution

### Includes

- template resolution;
- data binding;
- fragment composition;
- rendering;
- output format;
- document metadata;
- version trace;
- security;
- retention;
- storage;
- retrieval.

### Potential Formats

- PDF;
- HTML;
- DOCX where required;
- structured digital document output.

---

## 16. File Management

### Includes

- upload;
- download;
- metadata;
- virus scanning;
- classification;
- retention;
- access control;
- tenant isolation;
- object-storage abstraction;
- signed or authorized access;
- lifecycle management.

---

## 17. Scheduling and Job Execution

### Includes

- scheduled trigger;
- recurring job;
- batch partitioning;
- job status;
- retries;
- cancellation;
- tenant context;
- audit;
- operational visibility.

### Boundary

Durable long-running business processes shall use Temporal.

The Scheduler shall not replace workflow orchestration.

---

# Part IV — Identity, Security, Governance, and Tenancy

---

## 18. Identity and Access Management

### Capabilities

- authentication;
- federation;
- OAuth 2.0;
- OpenID Connect;
- LDAP integration;
- multi-factor authentication;
- users;
- service accounts;
- API keys;
- workload identities;
- sessions;
- credential policy.

### Business Boundary

Identity User is separate from Business Person.

---

## 19. Authorization

### Capabilities

- role-based access control;
- attribute-based access control;
- resource-based policy;
- tenant scope;
- organization scope;
- delegated administration;
- service authorization;
- permission review;
- entitlement audit.

### Enforcement

The resource-owning service enforces authorization.

---

## 20. Organization and Team Management

### Capabilities

- organizations;
- organization units;
- groups;
- teams;
- memberships;
- hierarchy;
- delegated administration;
- effective dating.

### Boundary

Organization structure does not replace tenant identity.

---

## 21. Tenant Management

### Capabilities

- tenant provisioning;
- tenant status;
- isolation tier;
- quotas;
- entitlements;
- branding;
- default configuration;
- default metadata packages;
- tenant suspension;
- tenant termination;
- tenant export;
- tenant deletion where permitted.

---

## 22. Feature Management

### Capabilities

- feature definitions;
- tenant entitlement;
- staged activation;
- environment targeting;
- user cohort targeting where approved;
- expiration;
- audit.

### Boundary

Feature flags shall not become permanent architecture branches.

---

## 23. Configuration Management

### Capabilities

- environment configuration;
- service configuration;
- tenant configuration;
- configuration versioning;
- validation;
- audit;
- rollout;
- rollback.

### Separation

Configuration is distinct from:

- secrets;
- metadata;
- business data;
- operational state.

---

## 24. Audit Management

### Capabilities

- audit event acceptance;
- tamper resistance;
- retention;
- tenant isolation;
- search;
- export;
- access control;
- correlation;
- legal hold;
- evidence reconstruction.

---

## 25. Policy Governance

### Capabilities

- generic policy definitions;
- authorization policy;
- data policy;
- retention policy;
- AI policy;
- integration policy;
- publication policy.

---

# Part V — Integration Capabilities

---

## 26. API Management

### Capabilities

- API registration;
- ownership;
- discovery;
- OpenAPI publication;
- versioning;
- deprecation;
- authentication policy;
- authorization policy;
- rate limits;
- quotas;
- documentation;
- examples;
- partner onboarding.

---

## 27. REST Runtime

### Capabilities

- request routing;
- authentication;
- request validation;
- tenant context;
- rate limiting;
- correlation;
- error standardization;
- response protection;
- observability.

### Scope

REST is the synchronous protocol for internal and external communication.

---

## 28. Event Management

### Capabilities

- Kafka topic governance;
- event ownership;
- schema management;
- compatibility;
- partition strategy;
- retention;
- replay;
- consumer groups;
- dead-letter handling;
- event catalogue.

---

## 29. Connector Management

### Capabilities

- connector registration;
- lifecycle;
- configuration;
- credentials reference;
- protocol adapter;
- health;
- test connection;
- versioning;
- tenant endpoint variation;
- monitoring.

---

## 30. Mapping and Transformation

### Capabilities

- source schema;
- target schema;
- field mapping;
- transformation;
- defaulting;
- enrichment;
- validation;
- error handling;
- test cases;
- versioning;
- runtime trace.

---

## 31. Integration Orchestration

### Capabilities

- route selection;
- synchronous mediation;
- asynchronous mediation;
- retry;
- timeout;
- circuit breaker;
- dead-letter handling;
- replay;
- correlation;
- external status tracking.

### Boundary

Integration orchestration shall not replace domain workflow or domain state.

---

## 32. Partner Management

### Capabilities

- partner identity;
- credentials;
- endpoint registration;
- contract versions;
- test environment;
- quotas;
- support contact;
- incident communication;
- deprecation communication.

---

# Part VI — Information and Data Capabilities

---

## 33. Search

### Capabilities

- indexing;
- tenant filtering;
- authorization filtering;
- full-text search;
- structured search;
- faceting;
- ranking;
- result highlighting;
- index rebuild;
- index versioning;
- operational monitoring.

### Boundary

Search indexes are read models.

They are not systems of record.

---

## 34. Reporting

### Capabilities

- report definitions;
- datasets;
- filters;
- measures;
- dimensions;
- export;
- scheduling;
- tenant scope;
- authorization;
- operational reporting;
- regulatory reporting support.

### Boundary

Reporting shall not use unrestricted direct access to operational service databases.

---

## 35. Dashboarding

### Capabilities

- widgets;
- layout;
- drill-down;
- filters;
- refresh;
- role visibility;
- tenant visibility;
- business KPIs;
- operational KPIs.

---

## 36. Reference Data

### Capabilities

- code lists;
- effective dates;
- hierarchy;
- localization;
- tenant overrides;
- deprecation;
- publication;
- runtime resolution;
- audit.

---

## 37. Data Product Enablement

### Capabilities

- data-product definition;
- ownership;
- schema;
- quality;
- lineage;
- access policy;
- distribution;
- analytical consumption.

### Future Scope

This capability may be implemented after operational platform foundations are stable.

---

## 38. Data Classification and Protection

### Capabilities

- classification;
- field policy;
- masking;
- tokenization;
- encryption;
- retention;
- deletion;
- export;
- legal hold;
- residency.

---

# Part VII — Operations and Delivery Capabilities

---

## 39. Container Packaging

### Capabilities

- Docker image creation;
- base-image governance;
- image scanning;
- tagging;
- signing;
- provenance;
- registry publication;
- image retention.

---

## 40. Docker Compose Environment Management

### Capabilities

- service composition;
- dependency startup;
- profiles;
- environment overlays;
- network configuration;
- volume configuration;
- health checks;
- resource limits;
- local development;
- integration testing;
- controlled deployment.

### Current Baseline

Docker Compose is the current orchestration and composition baseline.

### Limitations to Manage Explicitly

- multi-host placement;
- failover;
- rolling replacement;
- automated recovery;
- autoscaling;
- secret distribution;
- certificate distribution.

---

## 41. Observability

### Capabilities

- logs;
- metrics;
- traces;
- dashboards;
- alerts;
- correlation;
- tenant-aware diagnostics;
- workflow visibility;
- Kafka lag;
- metadata execution metrics;
- security signals.

---

## 42. Reliability Management

### Capabilities

- timeout policy;
- retry policy;
- circuit breakers;
- bulkheads;
- idempotency;
- backpressure;
- queue limits;
- dependency health;
- graceful degradation.

---

## 43. Backup and Recovery

### Capabilities

- database backup;
- object-storage backup;
- configuration backup;
- metadata backup;
- Temporal persistence backup;
- restore;
- validation;
- recovery exercises;
- retention.

---

## 44. Release Management

### Capabilities

- software versioning;
- metadata versioning;
- release notes;
- compatibility;
- staged rollout;
- rollback;
- environment promotion;
- deprecation;
- support windows.

---

## 45. DevSecOps

### Capabilities

- source control;
- continuous integration;
- automated tests;
- dependency scanning;
- secret scanning;
- container scanning;
- software bill of materials;
- artifact signing;
- policy gates;
- deployment automation;
- documentation validation.

---

## 46. Service Catalogue

### Capabilities

- service identity;
- owner;
- repository;
- APIs;
- events;
- data stores;
- deployment;
- service objectives;
- runbook;
- dependencies;
- support contact.

---

## 47. Incident Management

### Capabilities

- detection;
- classification;
- escalation;
- communication;
- mitigation;
- recovery;
- post-incident review;
- action tracking.

---

# Part VIII — AI Enablement Capabilities

---

## 48. AI Gateway

### Capabilities

- model-provider abstraction;
- model routing;
- authentication;
- authorization;
- tenant scope;
- rate limits;
- cost limits;
- prompt versioning;
- response schema validation;
- redaction;
- logging;
- fallback.

---

## 49. Prompt and AI Artifact Governance

### Capabilities

- prompt templates;
- system instructions;
- tool definitions;
- model policy;
- evaluation criteria;
- versioning;
- publication;
- approval;
- rollback.

---

## 50. AI Evaluation

### Capabilities

- offline evaluation;
- test datasets;
- quality metrics;
- safety evaluation;
- drift monitoring;
- cost monitoring;
- model comparison;
- release approval.

---

## 51. Agent Tool Governance

### Capabilities

- tool registration;
- REST tool contracts;
- permission scopes;
- tenant context;
- action limits;
- audit;
- approval;
- revocation;
- simulation.

### Prohibited Capabilities

- direct database credentials;
- unrestricted network access;
- unrestricted file access;
- bypass of domain validation.

---

## 52. Human Review

### Capabilities

- review queue;
- confidence threshold;
- approval;
- rejection;
- correction;
- reason capture;
- escalation;
- feedback loop.

---

# Part IX — Insurance Domain Capabilities

---

## 53. Proposal Management

### Capabilities

- proposal creation;
- applicant data capture;
- product selection;
- risk data capture;
- document collection;
- rule evaluation;
- decision routing;
- proposal submission;
- proposal versioning.

---

## 54. Policy Administration

### Capabilities

- policy issuance;
- policy versioning;
- coverage state;
- commitment state;
- effective dating;
- policy activation;
- policy inquiry;
- policy document association.

---

## 55. Endorsement Management

### Capabilities

- endorsement request;
- endorsement validation;
- effective-date handling;
- impact calculation;
- approval;
- billing adjustment coordination;
- policy-version creation;
- document generation;
- completion;
- rejection;
- cancellation.

### Runtime Coordination

Temporal.

### Domain Ownership

- Endorsement Service owns endorsement lifecycle.
- Policy Service owns policy state.
- Billing Service owns financial state.

---

## 56. Claims Management

### Capabilities

- claim registration;
- loss capture;
- coverage verification;
- assessment;
- reserving;
- adjudication;
- settlement;
- recovery;
- claim document management;
- fraud support.

---

## 57. Billing Management

### Capabilities

- charge creation;
- invoice;
- schedule;
- allocation;
- adjustment;
- refund;
- payment obligation;
- financial event publication.

---

## 58. Collections Management

### Capabilities

- delinquency identification;
- collection case;
- contact strategy;
- promise to pay;
- escalation;
- recovery;
- write-off integration.

---

## 59. Renewal Management

### Capabilities

- renewal eligibility;
- repricing;
- renewal offer;
- renewal decision;
- acceptance;
- policy replacement;
- documents;
- notification.

---

## 60. Cancellation Management

### Capabilities

- cancellation request;
- cancellation reason;
- approval;
- effective date;
- billing impact;
- policy termination;
- documents;
- notification.

---

## 61. Insurance Product Interpretation

### Capabilities

- insurance product version interpretation;
- coverage interpretation;
- commitment interpretation;
- product eligibility;
- insurance-specific validation;
- product-to-policy mapping.

### Boundary

Product Studio authors metadata.

Insurance Core owns insurance interpretation.

---

# Part X — Capability Ownership Model

---

## 62. Ownership Roles

Each capability shall have:

- Business Owner;
- Product Owner;
- Architecture Owner;
- Engineering Owner;
- Operational Owner;
- Security Reviewer;
- Data Owner where applicable.

---

## 63. Capability Ownership Matrix

| Capability | Primary Ownership |
|---|---|
| Product Studio | Studio Product Team |
| Metadata Service | Metadata Platform Team |
| Rule Engine | Automation Platform Team |
| Decision Engine | Automation Platform Team |
| Expression Engine | Automation Platform Team |
| Workflow Engine | Workflow Platform Team |
| Temporal Infrastructure | Platform Operations and Workflow Platform Team |
| Identity Platform | Identity and Security Team |
| Tenant Management | Platform Governance Team |
| Integration Hub | Integration Platform Team |
| API Registry | Integration Platform Team |
| Event Backbone | Platform Operations and Integration Team |
| Notification Service | Communication Platform Team |
| Document Service | Content Platform Team |
| File Storage | Content Platform Team |
| Search Service | Information Platform Team |
| Reporting Service | Information and Data Team |
| Audit Service | Security and Governance Team |
| Insurance Proposal | Insurance Domain Team |
| Insurance Policy | Insurance Domain Team |
| Insurance Endorsement | Insurance Domain Team |
| Insurance Claims | Insurance Domain Team |
| Insurance Billing | Insurance Domain Team |

---

## 64. Platform Capability Acceptance Criteria

A capability may be classified as a platform capability only when:

1. At least two domains or solution areas have a credible need.
2. The capability can be expressed without domain-specific meaning.
3. A stable contract can be defined.
4. Independent ownership is available.
5. Operational responsibility is assigned.
6. Tenant and security behavior is understood.
7. Compatibility policy is defined.
8. The capability reduces duplication.
9. The platform team can support adoption.
10. Domain teams retain their invariants.

---

# Part XI — Capability Dependencies

---

## 65. High-Level Dependency Map

```mermaid
flowchart TB
    Identity["Identity Platform"]
    Tenant["Tenant Management"]
    Metadata["Metadata Service"]
    Config["Configuration Service"]
    Rules["Rule Engine"]
    Decisions["Decision Engine"]
    Expressions["Expression Engine"]
    Workflow["Temporal-backed Workflow Engine"]
    Notification["Notification Service"]
    Document["Document Service"]
    File["File Storage"]
    Search["Search Service"]
    Reporting["Reporting Service"]
    Integration["Integration Hub"]
    Kafka["Kafka Event Backbone"]
    Audit["Audit Service"]
    Insurance["Insurance Core"]

    Tenant --> Identity
    Metadata --> Identity
    Metadata --> Tenant
    Rules --> Metadata
    Decisions --> Metadata
    Expressions --> Metadata
    Workflow --> Identity
    Workflow --> Tenant
    Notification --> Metadata
    Notification --> File
    Document --> Metadata
    Document --> File
    Search --> Kafka
    Reporting --> Kafka
    Integration --> Kafka
    Audit --> Kafka
    Insurance --> Identity
    Insurance --> Tenant
    Insurance --> Metadata
    Insurance --> Rules
    Insurance --> Decisions
    Insurance --> Workflow
    Insurance --> Notification
    Insurance --> Document
    Insurance --> Integration
    Insurance --> Kafka
    Insurance --> Audit
```

### Dependency Rule

A dependency does not imply shared data ownership.

Dependencies shall be realized through:

- REST;
- Kafka events;
- governed artifact packages;
- controlled adapters.

---

## 66. Capability Dependency Principles

### 66.1 Identity Is Foundational

All protected capabilities depend on identity or service identity.

### 66.2 Tenant Management Is Cross-Cutting

Tenant context affects every capability.

### 66.3 Metadata Is a Control-Plane Capability

Runtime engines depend on published metadata but shall not depend on Product Studio availability.

### 66.4 Kafka Supports Decoupled Reaction

Search, reporting, audit, and integration may consume events.

### 66.5 Temporal Coordinates Multiple Owners

Temporal workflows call domain and platform services but do not own their data.

---

# Part XII — Capability Maturity Model

---

## 67. Maturity Levels

| Level | Name | Description |
|---|---|---|
| 0 | Absent | Capability does not exist |
| 1 | Initial | Manual, local, or experimental |
| 2 | Managed | Owned, documented, repeatable |
| 3 | Standardized | Shared patterns and contracts |
| 4 | Governed | Metrics, compatibility, policy, audit |
| 5 | Optimized | Automated improvement and mature scale |

---

## 68. Initial Target Maturity

| Capability | Initial Target |
|---|---:|
| Metadata Governance | 4 |
| Product Studio | 3 |
| Rule Engine | 3 |
| Decision Engine | 3 |
| Expression Engine | 3 |
| Workflow Engine | 4 |
| Identity Platform | 4 |
| Tenant Management | 4 |
| Integration Hub | 3 |
| Kafka Governance | 4 |
| Docker Compose Operations | 3 |
| Observability | 4 |
| Audit | 4 |
| Insurance Endorsement | 4 |
| AI Gateway | 2 |
| Low-Code Composition | 2 |

### Interpretation

High-risk foundational capabilities require stronger maturity earlier.

AI and advanced low-code may begin at lower maturity and increase after core governance is stable.

---

# Part XIII — Delivery Prioritization

---

## 69. Capability Delivery Sequence

### Phase 1 — Foundation

- Identity integration;
- tenant context;
- Docker Compose;
- observability;
- service templates;
- API standards;
- Kafka baseline;
- Temporal baseline.

### Phase 2 — Metadata Core

- artifact model;
- versioning;
- validation;
- publication;
- activation;
- runtime resolution;
- Studio shell.

### Phase 3 — Initial Designers

- Product Designer;
- Form Designer;
- Field Designer;
- Rule Designer;
- Mapping Designer.

### Phase 4 — Runtime Engines

- Expression Engine;
- Rule Engine;
- Decision Engine;
- Workflow Engine;
- Notification;
- Document;
- File.

### Phase 5 — Integration Hub

- REST integration;
- connectors;
- mapping;
- transformation;
- Kafka integration;
- monitoring.

### Phase 6 — Insurance Core

- proposal;
- policy;
- product interpretation;
- domain events.

### Phase 7 — Endorsement

- Endorsement Service;
- Temporal workflow;
- billing coordination;
- policy-version activation;
- document and notification integration.

### Phase 8 — Extended Insurance

- claims;
- billing;
- collections;
- renewals;
- cancellation.

### Phase 9 — Second Domain Validation

- domain onboarding;
- new metadata extensions;
- platform reuse measurement.

---

## 70. Capability Prioritization Criteria

Each capability shall be prioritized using:

- business value;
- reuse potential;
- dependency criticality;
- regulatory need;
- risk reduction;
- domain demand;
- operational readiness;
- implementation complexity;
- team ownership;
- maturity gap.

---

# Part XIV — Capability Boundaries and Anti-Patterns

---

## 71. Capability Boundary Rules

### 71.1 Product Studio

Owns authoring experience.

Does not own runtime execution.

### 71.2 Metadata Service

Owns artifact governance.

Does not own domain meaning.

### 71.3 Rule Engine

Owns generic rule execution.

Does not own domain state.

### 71.4 Workflow Engine

Owns durable coordination.

Does not own domain aggregates.

### 71.5 Integration Hub

Owns adaptation and mediation.

Does not own business decisions.

### 71.6 Identity Platform

Owns security principals.

Does not own business persons.

### 71.7 Insurance Core

Owns insurance business state.

Does not own generic platform capabilities.

---

## 72. Capability Anti-Patterns

The following are prohibited:

- one “Core Platform Service” owning unrelated capabilities;
- one metadata JSON document storing every artifact without schemas;
- Product Studio directly updating production domain databases;
- Integration Hub containing underwriting logic;
- Rule Engine directly issuing policies;
- Temporal workflow variables serving as the policy system of record;
- shared database used as integration;
- tenant-specific source-code branches;
- reporting directly querying all service databases;
- AI agent directly updating domain tables;
- hidden runtime logic in React components;
- duplicate notification or document services inside domains.

---

# Part XV — Capability Metrics

---

## 73. Capability Health Metrics

Each capability should measure:

- adoption;
- availability;
- latency;
- error rate;
- cost;
- tenant usage;
- domain usage;
- support incidents;
- change lead time;
- compatibility failures;
- security findings;
- documentation completeness.

---

## 74. Reuse Metrics

| Metric | Description |
|---|---|
| Domain Adoption Count | Number of domains using the capability |
| Tenant Adoption Count | Number of tenants using the capability |
| Duplicate Capability Reduction | Retired duplicate implementations |
| Contract Reuse | Number of consumers using stable API or event |
| Metadata Reuse | Number of artifacts reused or extended |
| Platform Change Ratio | Portion of domain changes requiring platform modification |

A healthy platform should reduce the Platform Change Ratio over time.

---

# Part XVI — Advantages

---

## 75. Advantages

### 75.1 Scope Clarity

The map provides a stable definition of what belongs to the platform.

### 75.2 Ownership Clarity

Capabilities can be assigned to accountable teams.

### 75.3 Roadmap Structure

Delivery can be sequenced around capability dependencies.

### 75.4 Reuse Visibility

The enterprise can identify duplicate capabilities.

### 75.5 Domain Independence

Future domains can be added without redefining the platform.

### 75.6 Governance

Architecture reviews can evaluate capability placement before implementation.

---

# Part XVII — Limitations

---

## 76. Limitations

### 76.1 Capability Maps Are Not Deployment Diagrams

A capability does not imply one service.

### 76.2 Capability Boundaries Require Validation

The map must be refined through real domain implementation.

### 76.3 Ownership May Change

Team structures may evolve while capability boundaries remain stable.

### 76.4 Maturity Targets Are Provisional

Targets require operational evidence.

### 76.5 Platform Extraction Can Be Premature

A capability should not become shared merely because it appears reusable.

---

# Part XVIII — Future Extensions

---

## 77. Future Extensions

Future versions may add:

- capability heat maps;
- investment maps;
- service mappings;
- team topology mapping;
- cost allocation;
- data-product capabilities;
- marketplace capabilities;
- regional operation capabilities;
- advanced AI capabilities;
- cluster orchestration capabilities;
- process-mining capabilities;
- second-domain capability maps.

---

## 78. Open Questions

1. Which capabilities shall begin as independent services?
2. Which capabilities shall begin as modules?
3. Which teams own each initial capability?
4. Which capabilities are required for the first insurance release?
5. Which capabilities are required before Product Studio can publish production metadata?
6. Which services provide Reference Data?
7. Which search technology will be selected?
8. Which reporting architecture will be selected?
9. Which Identity Provider will be selected?
10. Which API Gateway will be selected?
11. Which capabilities require dedicated tenant isolation?
12. Which capabilities require separate operational support?
13. Which capability metrics will be measured first?
14. Which capability will validate a second domain?
15. Which capabilities may be externally commercialized?

---

## 79. References

### 79.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- `07-domain-platform-boundaries.md`
- `08-design-time-runtime-separation.md`
- `09-metadata-driven-platform-principles.md`
- `10-multi-tenancy-principles.md`
- `17-governance-model.md`
- `18-documentation-roadmap.md`

### 79.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Team Topologies by Matthew Skelton and Manuel Pais
- TOGAF capability-based planning concepts
- Business Architecture Guild capability mapping concepts
- ISO/IEC/IEEE 42010 architecture-description principles
- OpenAPI Specification
- AsyncAPI Specification
- Docker Compose Specification
- Temporal durable-execution principles

---

## 80. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- capability classes are accepted;
- platform and domain capabilities are separated;
- Product Studio and runtime capabilities are separated;
- ownership categories are accepted;
- capability dependencies are accepted;
- initial maturity targets are accepted;
- delivery sequencing is accepted;
- insurance capabilities are correctly classified.

This document may move from `Review` to `Approved` when:

- accountable owners are assigned;
- initial service mappings are produced;
- capability gaps are assessed;
- roadmap priorities are approved;
- duplicated capabilities are identified;
- second-domain validation scope is selected.
