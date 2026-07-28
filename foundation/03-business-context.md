# Business Context
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the business context for the Metadata-Driven Enterprise Digital Platform.

It explains why the platform is being created, which enterprise problems it is intended to solve, which stakeholders depend on it, what business capabilities it must enable, how value is expected to flow through the platform, and which constraints shape the architecture.

The document establishes the business frame within which later architecture decisions shall be evaluated. It is not a product feature list and it is not a technical component specification. It describes the enterprise forces that justify the platform and the outcomes against which the platform architecture shall be judged.

The business context is intentionally multi-domain. Insurance is the first implementation domain, but the strategic investment is a reusable enterprise platform capable of supporting future domains such as:

- banking;
- healthcare;
- government;
- logistics;
- enterprise resource planning;
- customer relationship management;
- telecommunications;
- utilities;
- manufacturing;
- retail;
- education;
- regulated public services.

The platform shall therefore be evaluated as a long-term enterprise capability rather than as an insurance application framework.

---

## 2. Relationship to Other Foundation Documents

This document is governed by:

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)

The master prompt defines the mandatory architecture and documentation rules. The platform vision defines the strategic target state. This business-context document explains the business environment, pressures, actors, value streams, and outcomes that make that target state necessary.

Later documents shall refine this context through:

- architecture principles;
- measurable quality attributes;
- capability maps;
- platform and domain boundaries;
- design-time and runtime separation;
- metadata principles;
- multi-tenancy principles;
- security principles;
- integration principles;
- data principles;
- cloud-native principles;
- artificial-intelligence readiness;
- low-code governance;
- architecture governance.

---

## 3. Executive Business Context

Enterprises operating in regulated or process-intensive industries frequently depend on large software estates that have evolved over many years.

These estates often contain:

- core transaction systems;
- separate channel applications;
- document-generation solutions;
- notification systems;
- workflow products;
- reporting databases;
- integration middleware;
- point solutions;
- manually maintained spreadsheets;
- product-specific rules;
- tenant-specific customizations;
- duplicated identity models;
- duplicated business-party records;
- direct database integrations;
- ungoverned scripts;
- manual operational processes.

Each system may have been locally rational when introduced. Over time, however, the total estate becomes expensive to change because business behavior is fragmented across applications and technologies.

A typical enterprise change may require coordinated modification of:

- backend services;
- frontend forms;
- database schemas;
- workflow definitions;
- integration mappings;
- notification templates;
- document templates;
- reports;
- security roles;
- tenant configurations;
- batch jobs;
- operational procedures.

This creates a structural mismatch between business expectations and software delivery capability.

Business leaders expect:

- rapid product launch;
- consistent digital experiences;
- regulatory responsiveness;
- lower operating cost;
- partner connectivity;
- tenant or business-unit variation;
- explainable decisions;
- auditable processes;
- artificial-intelligence adoption.

Traditional application portfolios often respond slowly because the same business concept is implemented differently in multiple systems.

The platform exists to remove this structural inefficiency.

It shall provide a shared digital foundation in which enterprise solutions are built from reusable platform services, independently governed domain services, and versioned metadata rather than from repeated, tightly coupled application implementations.

---

## 4. Business Problem Statement

The primary business problem is not the absence of software features.

The primary problem is the cost, risk, and delay created by repeated implementation of common capabilities and by the uncontrolled coupling of business logic to individual applications.

The problem can be expressed through seven recurring enterprise conditions.

### 4.1 Business Change Is More Frequent Than Application Release Capacity

Products, regulations, pricing structures, process steps, forms, eligibility rules, approval criteria, partner contracts, notification wording, and reporting needs change continuously.

When all variability is embedded in source code, even routine business changes require:

- developer availability;
- code modification;
- application rebuild;
- integration testing;
- coordinated deployment;
- regression testing;
- rollback planning.

This limits the enterprise’s ability to respond to market and regulatory change.

### 4.2 The Same Business Behavior Is Implemented Multiple Times

A validation rule may exist separately in:

- a browser;
- a mobile application;
- a partner portal;
- an API;
- a batch process;
- a workflow;
- a core system.

These implementations may diverge.

The consequences include:

- inconsistent outcomes;
- channel-specific defects;
- difficult audits;
- repeated testing;
- increased maintenance cost.

### 4.3 Generic Capabilities Are Rebuilt Inside Domain Applications

Domain teams often implement their own:

- notifications;
- document generation;
- file storage;
- workflow;
- search;
- reporting;
- audit;
- integration;
- rule execution;
- identity adapters.

This creates duplicate technology stacks, duplicate operational models, and inconsistent security controls.

### 4.4 Tenant Variation Becomes Source-Code Variation

A multi-tenant or multi-business-unit platform often begins with shared code but accumulates conditions such as:

```text
if tenant is A, use process X
if tenant is B, hide field Y
if tenant is C, calculate value Z differently
```

This approach produces:

- growing regression scope;
- unsafe release coupling;
- difficulty understanding active behavior;
- inability to upgrade tenants independently;
- hidden commercial commitments;
- security risk.

### 4.5 Integration Logic Becomes Business Logic

Integration middleware may gradually accumulate:

- eligibility decisions;
- process routing;
- calculation logic;
- domain validation;
- exception handling with business meaning.

This creates a central layer that is difficult to govern because it owns neither the source domain nor the destination domain.

### 4.6 Long-Running Processes Are Operationally Fragile

Business processes such as insurance endorsements may involve:

- human approval;
- external service calls;
- financial adjustments;
- future effective dates;
- document creation;
- notification;
- retry;
- compensation.

If these processes are implemented through local transactions, scheduled scripts, or in-memory coordination, failures can leave the business process in an unknown state.

### 4.7 Historical Behavior Is Difficult to Explain

Regulated enterprises must often answer questions such as:

- Which rule version was applied?
- Which product version was active?
- Which person approved the change?
- Which workflow path executed?
- Which policy version existed before and after the change?
- Which external system responded?
- Which document was generated?
- Which notification was delivered?

Without versioned artifacts and correlated execution evidence, these questions require manual investigation or cannot be answered reliably.

---

## 5. Business Drivers

### 5.1 Market Responsiveness

The enterprise needs to introduce and modify offerings faster than traditional application development cycles permit.

The platform shall support faster change for:

- products;
- forms;
- rules;
- decisions;
- workflows;
- notifications;
- documents;
- integrations;
- reports;
- dashboards;
- tenant configuration.

### 5.2 Regulatory Responsiveness

Regulated domains must adapt to changes in:

- law;
- reporting obligations;
- consumer disclosure;
- data protection;
- product eligibility;
- pricing constraints;
- document wording;
- retention;
- approval processes.

The platform shall make regulated changes traceable and effective-dated.

### 5.3 Cost Reduction Through Reuse

Common capabilities shall be implemented once and reused across domains and solutions.

The intended outcome is lower total cost of ownership through reduction of:

- duplicated services;
- duplicated integrations;
- duplicated operational tooling;
- duplicated security controls;
- duplicated rule implementations;
- duplicated document solutions;
- duplicated workflow solutions.

### 5.4 Consistent Customer and Partner Experience

Customers and partners expect equivalent outcomes across channels.

A product, rule, or decision shall not behave differently because it is accessed through a different user interface.

### 5.5 Multi-Tenant Commercial Model

The platform may support multiple customers, enterprises, subsidiaries, agencies, or business units.

The architecture must support:

- isolation;
- delegated administration;
- tenant-specific configuration;
- branding;
- feature entitlement;
- service limits;
- metadata overlays;
- audit separation.

### 5.6 Domain Expansion

The strategic value of the platform depends on its ability to support domains beyond insurance.

A second domain shall be able to reuse platform services without modifying the platform kernel.

### 5.7 Operational Resilience

Core processes must remain recoverable during:

- service restart;
- external-system failure;
- network timeout;
- delayed human action;
- host failure;
- deployment;
- message redelivery.

### 5.8 Explainability and Auditability

Business decisions and changes must be explainable through versioned evidence.

### 5.9 Artificial-Intelligence Adoption

The enterprise expects increasing use of artificial intelligence.

AI must be introduced through:

- governed model access;
- approved tools;
- protected data;
- observable execution;
- domain validation;
- human review where required.

### 5.10 Long-Term Maintainability

The platform shall be maintained for at least ten years.

The architecture must therefore reduce:

- hidden coupling;
- uncontrolled customization;
- vendor lock-in;
- shared data ownership;
- undocumented contracts;
- obsolete technology assumptions.

---

## 6. Business Objectives

The platform shall pursue the following business objectives.

| Objective ID | Objective | Intended Outcome |
|---|---|---|
| BO-001 | Reduce product-change lead time | Approved metadata changes can be delivered without rebuilding unrelated applications |
| BO-002 | Increase reuse | Multiple domains consume shared platform services |
| BO-003 | Improve consistency | Rules and decisions behave consistently across channels |
| BO-004 | Improve auditability | Historical behavior can be reconstructed using exact versions and execution evidence |
| BO-005 | Enable domain expansion | New domain services can be added without changing the platform kernel |
| BO-006 | Support tenant variation safely | Tenant differences are implemented through governed configuration and metadata |
| BO-007 | Improve process resilience | Long-running business processes survive temporary failures and restarts |
| BO-008 | Reduce duplicated operations | Shared deployment, observability, security, and support models are used |
| BO-009 | Improve integration speed | External systems are connected through reusable connectors, mappings, and contracts |
| BO-010 | Enable low-code delivery under governance | Authorized users can configure supported behavior without bypassing engineering controls |
| BO-011 | Enable AI safely | AI capabilities are introduced without bypassing security or domain authority |
| BO-012 | Improve total cost of ownership | The cost of future change grows more slowly than the number of products and domains |

---

## 7. Strategic Business Capabilities

The platform enables business capabilities but does not own every business capability.

The following distinction is mandatory:

- **Platform capabilities** are generic and reusable.
- **Domain capabilities** own business meaning.
- **Experience capabilities** present interactions.
- **Operating capabilities** keep the platform reliable and governed.

### 7.1 Platform Capability Groups

| Capability Group | Capabilities |
|---|---|
| Identity and Access | Authentication, authorization, roles, permissions, organizations, teams, service identities |
| Metadata Management | Artifact authoring, versioning, dependencies, publication, activation, resolution |
| Business Automation | Rules, decisions, expressions, workflows, scheduling |
| Communication | Notifications, documents, files |
| Integration | APIs, connectors, mapping, transformation, messaging, event distribution |
| Information Access | Search, reporting, dashboards, reference data |
| Governance | Audit, approvals, policy enforcement, configuration, feature management |
| Tenant Operations | Provisioning, isolation, entitlement, quotas, overlays |
| Platform Operations | Deployment, observability, backup, recovery, incident management |
| AI Enablement | Model access, prompts, policies, evaluation, traceability |

### 7.2 Insurance Domain Capability Groups

| Capability Group | Initial Capabilities |
|---|---|
| Product Application | Proposal capture, product selection, eligibility input |
| Policy Administration | Policy issuance, policy versioning, coverage management |
| Policy Change | Endorsement, effective-date handling, policy replacement |
| Claims | Claim registration, assessment, adjudication, settlement |
| Billing | Charges, invoices, payment obligations, adjustments |
| Collections | Delinquency, collection activity, recovery |
| Renewal | Renewal offer, repricing, renewal acceptance |
| Cancellation | Cancellation request, approval, effective termination |

### 7.3 Future Domain Examples

A future banking domain may add:

- account;
- payment;
- lending;
- deposit;
- card;
- limit management.

A future healthcare domain may add:

- patient administration;
- encounter;
- appointment;
- care plan;
- clinical documentation;
- billing.

A future government domain may add:

- citizen case;
- application;
- eligibility;
- permit;
- inspection;
- benefit.

These domains shall consume the same generic platform capabilities.

---

## 8. Enterprise Capability Map

```mermaid
flowchart TB
    Enterprise["Enterprise Digital Capability"]

    Enterprise --> Experience["Experience Management"]
    Enterprise --> Design["Solution and Product Design"]
    Enterprise --> Automation["Business Automation"]
    Enterprise --> Domains["Business Domains"]
    Enterprise --> Integration["Enterprise Integration"]
    Enterprise --> Information["Information and Insight"]
    Enterprise --> Governance["Governance and Control"]
    Enterprise --> Operations["Platform Operations"]

    Experience --> Channels["Digital Channels"]
    Experience --> Admin["Administration"]
    Experience --> Partner["Partner Experience"]
    Experience --> Accessibility["Accessibility and Localization"]

    Design --> ProductDesign["Product Design"]
    Design --> FormDesign["Form and Field Design"]
    Design --> RuleDesign["Rule and Decision Design"]
    Design --> WorkflowDesign["Workflow Design"]
    Design --> IntegrationDesign["API, Mapping and Connector Design"]
    Design --> ContentDesign["Document and Notification Design"]

    Automation --> Rules["Rule Execution"]
    Automation --> Decisions["Decision Execution"]
    Automation --> Expressions["Expression Execution"]
    Automation --> Workflows["Durable Workflow"]
    Automation --> Scheduling["Scheduling and Batch"]

    Domains --> Insurance["Insurance"]
    Domains --> Banking["Future Banking"]
    Domains --> Healthcare["Future Healthcare"]
    Domains --> Government["Future Government"]
    Domains --> Other["Other Future Domains"]

    Integration --> REST["REST APIs"]
    Integration --> Events["Kafka Events"]
    Integration --> Connectors["Connectors"]
    Integration --> Mapping["Mapping and Transformation"]

    Information --> Search["Search"]
    Information --> Reports["Reporting"]
    Information --> Dashboards["Dashboards"]
    Information --> Audit["Audit Evidence"]

    Governance --> Identity["Identity and Access"]
    Governance --> Tenancy["Tenant Governance"]
    Governance --> Metadata["Metadata Governance"]
    Governance --> Security["Security and Privacy"]
    Governance --> Architecture["Architecture Governance"]

    Operations --> Compose["Docker Compose Environments"]
    Operations --> Observability["Observability"]
    Operations --> Reliability["Reliability"]
    Operations --> Backup["Backup and Recovery"]
    Operations --> Support["Support and Incident Management"]
```

---

## 9. Stakeholder Context

### 9.1 Executive Sponsors

Executive sponsors require evidence that the platform:

- reduces future change cost;
- supports new revenue models;
- improves delivery speed;
- reduces duplicated investment;
- supports regulatory obligations;
- creates reusable enterprise capability.

They require transparent measures rather than architecture terminology alone.

### 9.2 Business Domain Leaders

Domain leaders require:

- control over domain outcomes;
- explicit ownership;
- configurable products and processes;
- safe change;
- explainability;
- operational visibility.

They must not lose authority to a generic platform team.

### 9.3 Product Managers

Product managers require:

- feature planning;
- release visibility;
- tenant targeting;
- version management;
- effective dating;
- product variation;
- measurable adoption.

### 9.4 Product Designers and Business Analysts

Designers require safe authoring tools for:

- products;
- forms;
- rules;
- decisions;
- workflows;
- notifications;
- documents;
- mappings;
- reports.

They require validation, preview, comparison, review, and approval.

### 9.5 Domain Engineering Teams

Domain engineers require:

- stable platform APIs;
- clear ownership boundaries;
- testable platform behavior;
- local development;
- predictable compatibility;
- freedom to model domain invariants correctly.

### 9.6 Platform Engineering Teams

Platform engineers require:

- reusable requirements;
- product ownership;
- bounded scope;
- service-level objectives;
- clear adoption expectations;
- controlled extensions.

### 9.7 Integration Teams

Integration teams require:

- API contracts;
- event schemas;
- partner onboarding;
- mapping tools;
- connector lifecycle;
- replay and monitoring.

### 9.8 Security and Privacy Teams

Security and privacy teams require:

- identity governance;
- tenant isolation;
- least privilege;
- audit;
- data classification;
- protected secrets;
- policy enforcement;
- incident evidence.

### 9.9 Operations and Support Teams

Operations teams require:

- reproducible environments;
- health checks;
- logs;
- metrics;
- traces;
- workflow visibility;
- backup;
- restore;
- capacity information;
- runbooks.

### 9.10 External Partners

Partners require:

- stable REST APIs;
- documented authentication;
- predictable errors;
- versioning;
- test environments;
- integration support;
- deprecation notice.

### 9.11 Tenants

Tenants require:

- isolation;
- delegated administration;
- configuration;
- branding;
- feature entitlement;
- support;
- audit access;
- predictable upgrades.

### 9.12 End Users

End users require:

- accurate behavior;
- usable interfaces;
- responsive performance;
- accessibility;
- consistent results;
- understandable messages;
- reliable processes.

---

## 10. Stakeholder Concerns Matrix

| Concern | Executives | Domain Leaders | Engineering | Security | Operations | Tenants |
|---|---:|---:|---:|---:|---:|---:|
| Delivery speed | High | High | High | Medium | Medium | High |
| Domain correctness | Medium | Critical | Critical | Medium | Medium | High |
| Reuse | High | Medium | High | Medium | High | Medium |
| Tenant isolation | High | High | High | Critical | Critical | Critical |
| Auditability | High | High | Medium | Critical | High | High |
| Configurability | High | Critical | High | High | Medium | Critical |
| Reliability | High | High | High | High | Critical | Critical |
| Integration | High | High | High | High | High | High |
| Cost | Critical | High | Medium | Medium | High | High |
| Maintainability | High | High | Critical | High | High | Medium |
| Explainability | High | Critical | High | Critical | Medium | High |
| Future domain expansion | Critical | Medium | High | Medium | High | Low |

---

## 11. Business Value Streams

### 11.1 Platform Capability Delivery

This value stream delivers a reusable platform capability.

```mermaid
flowchart LR
    Need["Identify Reusable Need"]
    Validate["Validate Cross-Domain Value"]
    Design["Design Capability and Contract"]
    Build["Implement Platform Service"]
    Govern["Security and Architecture Review"]
    Release["Release Version"]
    Adopt["Domain Adoption"]
    Operate["Operate and Measure"]
    Improve["Improve from Evidence"]

    Need --> Validate --> Design --> Build --> Govern --> Release --> Adopt --> Operate --> Improve
    Improve --> Validate
```

The critical control is validation of cross-domain value. A capability shall not become part of the platform solely because one domain requires it.

### 11.2 Metadata Change Delivery

```mermaid
flowchart LR
    Request["Business Change Request"]
    Author["Author Draft"]
    Validate["Validate"]
    Test["Test and Simulate"]
    Review["Review"]
    Approve["Approve"]
    Publish["Publish Immutable Version"]
    Promote["Promote"]
    Activate["Activate"]
    Monitor["Monitor"]
    Retire["Supersede or Retire"]

    Request --> Author --> Validate --> Test --> Review --> Approve --> Publish --> Promote --> Activate --> Monitor --> Retire
```

This value stream is central to the business case.

It allows selected changes to move faster than source-code releases while retaining governance.

### 11.3 Domain Feature Delivery

```mermaid
flowchart LR
    Opportunity["Business Opportunity"]
    Model["Domain Modeling"]
    Contract["API and Event Contracts"]
    Implement["Domain Implementation"]
    Configure["Metadata Configuration"]
    Integrate["Integration"]
    Verify["Verification"]
    Deploy["Deployment"]
    Measure["Outcome Measurement"]

    Opportunity --> Model --> Contract --> Implement --> Configure --> Integrate --> Verify --> Deploy --> Measure
```

### 11.4 Tenant Onboarding

```mermaid
flowchart LR
    Agreement["Commercial Agreement"]
    Define["Define Isolation and Entitlements"]
    Provision["Provision Tenant"]
    Identity["Configure Identity"]
    Configure["Apply Configuration"]
    Metadata["Activate Metadata Packages"]
    Integrate["Configure Integrations"]
    Validate["Validate Isolation and Operations"]
    Launch["Launch"]
    Support["Operate and Support"]

    Agreement --> Define --> Provision --> Identity --> Configure --> Metadata --> Integrate --> Validate --> Launch --> Support
```

### 11.5 Insurance Product Launch

```mermaid
flowchart LR
    ProductConcept["Define Insurance Product"]
    Coverage["Define Coverages and Commitments"]
    Questions["Design Questions and Forms"]
    Rules["Design Rules and Decisions"]
    Workflow["Design Process"]
    Docs["Design Documents and Notifications"]
    Integration["Configure Integrations"]
    Test["Simulate and Test"]
    Approve["Approve"]
    Publish["Publish Product Version"]
    Launch["Activate and Launch"]

    ProductConcept --> Coverage --> Questions --> Rules --> Workflow --> Docs --> Integration --> Test --> Approve --> Publish --> Launch
```

### 11.6 Endorsement Processing

```mermaid
flowchart LR
    Request["Receive Endorsement Request"]
    Validate["Validate Request"]
    Evaluate["Evaluate Eligibility and Impact"]
    Approve["Obtain Approval if Required"]
    Adjust["Apply Billing Adjustment"]
    Version["Create and Activate Policy Version"]
    Generate["Generate Documents"]
    Notify["Notify Parties"]
    Complete["Complete and Audit"]

    Request --> Validate --> Evaluate --> Approve --> Adjust --> Version --> Generate --> Notify --> Complete
```

Temporal shall coordinate this value stream. Domain services retain authority over each business state transition.

---

## 12. Business Operating Model

### 12.1 Federated Ownership

The platform shall use a federated operating model.

The platform team owns reusable capabilities.

Domain teams own domain outcomes.

Central architecture governance defines mandatory standards and resolves cross-cutting decisions.

This model avoids two extremes:

- a centralized platform team that becomes a bottleneck and owns business meaning;
- fully autonomous domain teams that duplicate every generic capability.

### 12.2 Platform-as-a-Product

The platform shall be managed as a product with:

- a roadmap;
- product management;
- service ownership;
- release management;
- adoption support;
- documentation;
- service objectives;
- usage metrics;
- deprecation policy.

### 12.3 Domain Product Teams

Each domain team shall own a complete business capability from design through operation.

A domain team should include access to:

- product expertise;
- domain analysis;
- engineering;
- testing;
- operations;
- security;
- data;
- integration.

### 12.4 Product Studio Governance

Product Studio users shall operate under defined roles.

Potential roles include:

- Designer;
- Reviewer;
- Approver;
- Publisher;
- Tenant Configurator;
- Platform Administrator;
- Auditor.

No single role should automatically possess all capabilities in regulated environments.

### 12.5 Environment Promotion

Metadata and software shall follow coordinated but distinct promotion models.

A metadata artifact may be ready to promote without a new application build, but only when its runtime schema and required capabilities are already deployed.

### 12.6 Support Model

Support responsibilities shall be divided by ownership.

| Issue Type | Primary Owner |
|---|---|
| Incorrect insurance invariant | Insurance domain team |
| Rule runtime failure | Rule Engine team |
| Incorrect rule content | Rule owner or domain team |
| Metadata publication failure | Metadata Platform team |
| Connector failure | Integration team |
| External partner outage | Integration operations with partner |
| Tenant access problem | Identity and tenant operations |
| Workflow infrastructure failure | Workflow platform operations |
| Endorsement business failure | Endorsement domain team |
| Host or Compose failure | Platform operations |

---

## 13. Business Information Context

The platform handles several categories of information.

### 13.1 Metadata

Metadata describes configurable behavior.

Examples include:

- products;
- forms;
- fields;
- rules;
- workflows;
- decisions;
- expressions;
- mappings;
- reports;
- dashboards;
- documents;
- notifications;
- reference data.

### 13.2 Domain Data

Domain data represents authoritative business state.

Insurance examples include:

- proposal;
- policy;
- policy version;
- endorsement;
- claim;
- invoice;
- payment obligation;
- collection case.

### 13.3 Identity Data

Identity data represents:

- users;
- service accounts;
- roles;
- permissions;
- organizations;
- teams;
- authentication relationships.

### 13.4 Business Party Data

Business-party data represents domain persons and organizations.

Business party is not the same concept as identity.

### 13.5 Operational Data

Operational data includes:

- logs;
- metrics;
- traces;
- health;
- workflow history;
- job status;
- delivery status;
- integration status.

### 13.6 Audit Data

Audit data records accountable activity.

### 13.7 Analytical Data

Analytical data supports:

- reporting;
- trend analysis;
- process analysis;
- management decisions;
- regulatory reporting;
- artificial-intelligence training where approved.

Analytical data shall not be obtained through unrestricted direct access to operational databases.

---

## 14. Business Event Context

Business and platform activity shall be represented through explicit events where asynchronous communication is appropriate.

### 14.1 Platform Events

Examples:

- `TenantProvisioned`;
- `MetadataArtifactPublished`;
- `MetadataArtifactActivated`;
- `WorkflowStarted`;
- `WorkflowCompleted`;
- `DocumentRendered`;
- `NotificationDelivered`.

### 14.2 Insurance Events

Examples:

- `ProposalSubmitted`;
- `PolicyIssued`;
- `EndorsementRequested`;
- `EndorsementCompleted`;
- `ClaimRegistered`;
- `BillingAdjustmentApplied`;
- `PolicyRenewed`;
- `PolicyCancelled`.

### 14.3 Business Meaning

An event represents a fact that has occurred.

An event is not a substitute for an unclear synchronous contract.

### 14.4 Event Consumers

Event consumers may include:

- other domain services;
- platform services;
- Integration Hub;
- reporting;
- search indexing;
- audit;
- external partners;
- artificial-intelligence monitoring services.

---

## 15. Business Rules and Decision Context

Business rules have different ownership types.

### 15.1 Domain Invariants

Domain invariants protect aggregate correctness.

They belong in domain code.

Examples:

- an issued policy cannot reference a nonexistent product version;
- an endorsement cannot modify a policy outside allowed temporal constraints;
- a billing adjustment cannot be applied twice.

### 15.2 Configurable Business Rules

Configurable rules represent expected variability.

Examples:

- required documents;
- eligibility thresholds;
- visibility;
- approval routing;
- default values;
- validation messages.

These may be executed by the Rule Engine.

### 15.3 Decisions

Decisions are explicit evaluated outcomes.

Examples:

- accept;
- reject;
- refer;
- approve;
- require additional evidence;
- select approval level.

These may be executed by the Decision Engine.

### 15.4 Workflow Policies

Workflow policies determine process progression.

They must not bypass domain invariants.

### 15.5 Business Ownership

Every rule and decision shall have:

- owner;
- purpose;
- version;
- effective date;
- test cases;
- approval;
- reason codes where required.

---

## 16. Multi-Tenant Business Context

### 16.1 Tenant Types

A tenant may represent:

- an external customer;
- an insurance carrier;
- a bank;
- a government department;
- a subsidiary;
- a business unit;
- a regulated legal entity;
- a hosted partner.

### 16.2 Tenant Differences

Tenant variation may include:

- branding;
- enabled products;
- process variants;
- document templates;
- notification templates;
- reference data;
- localization;
- integration endpoints;
- feature entitlement;
- data residency;
- retention;
- user administration;
- quotas.

### 16.3 Isolation Expectations

The business may offer different isolation tiers.

Examples include:

- shared application with logical data isolation;
- dedicated database;
- dedicated environment;
- isolated deployment.

The isolation tier shall be explicit in commercial and technical agreements.

### 16.4 Tenant Lifecycle

Tenant lifecycle includes:

- prospect;
- contracted;
- provisioning;
- active;
- suspended;
- terminating;
- archived;
- deleted where legally permitted.

### 16.5 Tenant Exit

Tenant exit shall address:

- data export;
- retention;
- deletion;
- legal hold;
- identity disablement;
- integration shutdown;
- metadata archival;
- audit preservation;
- document and file handling.

---

## 17. Insurance as the First Domain

### 17.1 Why Insurance Is an Appropriate First Domain

Insurance is suitable as the first domain because it contains significant variability and long-lived business processes.

It requires:

- products;
- forms;
- rules;
- decisions;
- workflows;
- documents;
- notifications;
- integrations;
- effective dating;
- audit;
- billing;
- claims;
- policy versioning.

These requirements exercise the platform’s principal capabilities.

### 17.2 Insurance Must Not Define the Platform

Insurance-specific concepts shall not be renamed as generic platform concepts.

For example:

- Policy is not a generic platform aggregate.
- Coverage is not a generic platform field type.
- Claim is not a generic workflow case.
- Premium is not a generic calculation concept.
- Endorsement is not a generic versioning mechanism.

### 17.3 Insurance Product Metadata

Insurance product metadata may define:

- product identity;
- edition;
- version;
- coverage options;
- commitments;
- questions;
- forms;
- rules;
- documents;
- workflows;
- decisions;
- external mappings.

The Insurance Core remains responsible for interpreting this metadata within domain invariants.

### 17.4 Insurance Domain Proof

The insurance implementation shall prove that:

- Product Studio can author real domain metadata;
- runtime engines can execute exact versions;
- domain services remain authoritative;
- long-running workflows are durable;
- tenant variation is governed;
- integrations are observable;
- historical behavior is explainable.

---

## 18. Endorsement Business Context

### 18.1 Definition

An endorsement is a controlled change to an existing insurance policy.

An endorsement may affect:

- insured parties;
- insured assets;
- coverages;
- limits;
- deductibles;
- premiums;
- billing;
- documents;
- effective dates.

### 18.2 Business Complexity

Endorsement processing may require:

- policy-state validation;
- product-version compatibility;
- temporal validation;
- eligibility rules;
- approval;
- premium recalculation;
- billing adjustment;
- policy-version creation;
- document generation;
- notification;
- external reporting.

### 18.3 Why Durable Workflow Is Required

An endorsement may span minutes, hours, days, or future effective dates.

Temporary failure must not lose process progress.

Temporal shall coordinate:

- steps;
- retries;
- timers;
- signals;
- approval;
- compensation;
- completion.

### 18.4 Endorsement Authority

The Endorsement Service owns the endorsement request and lifecycle.

The Policy Service owns policy state.

The Billing Service owns financial adjustment state.

The Workflow Engine owns durable orchestration state only.

### 18.5 Business Success Criteria

An endorsement process is successful when:

- the requested change is valid;
- the correct policy version is used;
- required approval is recorded;
- financial effects are idempotent;
- the new policy version is activated correctly;
- documents match the effective version;
- notifications are traceable;
- events are published;
- the complete process is auditable.

---

## 19. Regulatory and Compliance Context

The platform must be capable of supporting regulated domains.

Regulatory requirements vary by jurisdiction and domain, but common needs include:

- data minimization;
- consent;
- purpose limitation;
- access control;
- separation of duties;
- retention;
- deletion;
- legal hold;
- audit;
- explainability;
- effective dating;
- record integrity;
- document preservation;
- data residency;
- breach investigation.

The platform shall provide generic controls.

Each domain shall define specific regulatory policies.

The platform shall not claim automatic compliance merely because generic controls exist.

Compliance results from:

- configuration;
- domain behavior;
- operating procedures;
- evidence;
- legal interpretation;
- ongoing governance.

---

## 20. Commercial Context

### 20.1 Internal Platform Model

The platform may initially operate as an internal enterprise capability.

Business units consume shared services through an internal product model.

### 20.2 External Platform Model

The platform may later support external tenants.

Commercial packages may differentiate:

- feature entitlement;
- isolation tier;
- capacity;
- support level;
- retention;
- customization;
- integration limits;
- artificial-intelligence usage;
- reporting.

### 20.3 Cost Allocation

The operating model should support transparent cost allocation based on:

- tenant;
- domain;
- service consumption;
- storage;
- workflow volume;
- event volume;
- document volume;
- integration calls;
- AI usage.

### 20.4 Avoiding Uncontrolled Customization

Commercial commitments shall align with supported extension mechanisms.

Sales agreements shall not create hidden source-code forks.

---

## 21. Business Constraints

### 21.1 Technology Constraints

The current stack is:

- Java 21;
- Spring Boot;
- Spring Security;
- REST;
- OpenAPI;
- PostgreSQL;
- MongoDB where justified;
- Redis;
- Kafka;
- RabbitMQ where justified;
- Temporal;
- Docker;
- Docker Compose;
- React;
- TypeScript;
- Mantine UI.

### 21.2 Synchronous Communication Constraint

REST is used for internal and external synchronous communication.

### 21.3 Deployment Constraint

Docker Compose is the current deployment baseline.

The architecture shall not assume automatic cluster features.

### 21.4 Workflow Constraint

Temporal is used for durable workflow orchestration, initially for endorsement.

### 21.5 Long-Term Lifecycle Constraint

The platform shall be maintainable for at least ten years.

### 21.6 Multi-Domain Constraint

The platform kernel shall not require modification when a new domain is added.

### 21.7 Multi-Tenant Constraint

Tenant context must be enforced across application, data, event, workflow, cache, search, document, and audit boundaries.

### 21.8 Regulatory Constraint

The platform must support evidence, effective dating, audit, access control, retention, and privacy requirements.

---

## 22. Assumptions

The current business context assumes:

1. Insurance is the first implementation domain.
2. Future domains will reuse platform services.
3. Product Studio is a design-time application.
4. Runtime engines are independent services or bounded runtime capabilities.
5. Published metadata versions are immutable.
6. Domain services own authoritative business state.
7. REST is acceptable for internal and external synchronous interactions.
8. Kafka is the primary asynchronous event backbone.
9. Temporal is accepted for durable workflow execution.
10. Docker Compose is sufficient for the current delivery stage.
11. A future orchestrator may be introduced through an ADR if justified.
12. Tenants may require different isolation tiers.
13. Security and audit are mandatory.
14. Platform and domain teams can be assigned clear ownership.
15. Metadata can be governed through review and approval.
16. Business stakeholders will participate in artifact ownership and testing.
17. External integrations may be unreliable and must be isolated.
18. Operational telemetry is available across services.

---

## 23. Dependencies

The platform depends on enterprise capabilities outside its direct ownership.

These may include:

- identity provider;
- certificate authority;
- secret-management system;
- infrastructure hosting;
- network services;
- backup storage;
- monitoring platform;
- email and SMS providers;
- external payment systems;
- regulatory services;
- data warehouse;
- source control;
- continuous integration;
- artifact registry;
- security scanning.

Each dependency shall have:

- owner;
- contract;
- availability expectation;
- security model;
- failure policy;
- support process.

---

## 24. Business Risks

| Risk ID | Risk | Business Impact | Mitigation |
|---|---|---|---|
| BR-001 | Platform scope becomes too broad | Delayed delivery and high cost | Incremental insurance-first delivery |
| BR-002 | Insurance concepts leak into platform | Future domains require redesign | Explicit boundary governance |
| BR-003 | Domain teams bypass platform services | Duplicate investment | Platform product quality and adoption governance |
| BR-004 | Platform team centralizes domain authority | Delivery bottleneck | Federated ownership |
| BR-005 | Metadata is used for unsuitable logic | Complexity and defects | Metadata suitability criteria |
| BR-006 | Low-code changes bypass controls | Production instability | Same governance as software |
| BR-007 | Tenant customization becomes code forks | Upgrade failure | Governed overlays and extensions |
| BR-008 | Temporal workflow contains domain logic | Hidden ownership | Domain-service commands |
| BR-009 | Docker Compose is used beyond safe scale | Availability risk | Defined transition triggers |
| BR-010 | REST dependencies form deep chains | Latency and cascading failure | Events, workflow, caching, boundary review |
| BR-011 | Business owners do not own rules | Incorrect outcomes | Mandatory artifact ownership |
| BR-012 | Platform value is not measured | Investment uncertainty | Outcome metrics |
| BR-013 | External integrations are unreliable | Process failure | Durable retry and integration isolation |
| BR-014 | Audit evidence is incomplete | Regulatory exposure | Versioned execution and correlated audit |
| BR-015 | AI is adopted without governance | Data and decision risk | AI Gateway and domain validation |

---

## 25. Business Metrics

### 25.1 Delivery Metrics

| Metric | Purpose |
|---|---|
| Product change lead time | Measures responsiveness |
| Metadata publication lead time | Measures design-time efficiency |
| Software deployment frequency | Measures engineering flow |
| Change failure rate | Measures release quality |
| Mean time to restore | Measures operational recovery |
| Domain onboarding time | Measures platform reuse |
| Tenant onboarding time | Measures commercial scalability |

### 25.2 Reuse Metrics

| Metric | Purpose |
|---|---|
| Number of domains using each platform service | Measures reuse |
| Number of duplicate capabilities retired | Measures consolidation |
| Percentage of domain workflows using shared workflow capability | Measures adoption |
| Percentage of documents generated through Document Service | Measures standardization |
| Percentage of notifications delivered through Notification Service | Measures standardization |

### 25.3 Quality Metrics

| Metric | Purpose |
|---|---|
| Cross-channel rule inconsistency incidents | Measures behavioral consistency |
| Duplicate business effects | Measures idempotency quality |
| Cross-tenant incidents | Measures isolation |
| Untraceable business decisions | Measures auditability |
| Integration failure recovery rate | Measures resilience |
| Workflow recovery rate | Measures durable execution |

### 25.4 Governance Metrics

| Metric | Purpose |
|---|---|
| Percentage of published artifacts with tests | Measures metadata quality |
| Percentage of artifacts with named owners | Measures accountability |
| API compatibility violations | Measures contract governance |
| Event compatibility violations | Measures event governance |
| Unsupported tenant code branches | Measures customization control |
| Expired or unreviewed permissions | Measures access governance |

### 25.5 Financial Metrics

| Metric | Purpose |
|---|---|
| Cost per tenant | Measures operating efficiency |
| Cost per business transaction | Measures platform efficiency |
| Cost per metadata execution | Measures runtime efficiency |
| Cost per workflow instance | Measures orchestration efficiency |
| Avoided duplicate implementation cost | Measures reuse value |
| Maintenance cost growth relative to domain growth | Measures long-term sustainability |

---

## 26. Outcome Mapping

```mermaid
flowchart LR
    Drivers["Business Drivers"]
    Capabilities["Platform Capabilities"]
    Behaviors["Architecture Behaviors"]
    Outcomes["Business Outcomes"]

    Drivers --> Capabilities
    Capabilities --> Behaviors
    Behaviors --> Outcomes

    Drivers1["Faster Change"] --> Metadata["Metadata Lifecycle"]
    Metadata --> Immutable["Immutable Published Versions"]
    Immutable --> Outcome1["Reduced Change Lead Time"]

    Drivers2["Consistency"] --> Rules["Shared Runtime Engines"]
    Rules --> OneExecution["One Governed Execution Model"]
    OneExecution --> Outcome2["Consistent Channel Behavior"]

    Drivers3["Resilience"] --> Temporal["Durable Workflow"]
    Temporal --> Recovery["Retry and Recovery"]
    Recovery --> Outcome3["Reliable Endorsement Processing"]

    Drivers4["Expansion"] --> Boundaries["Platform and Domain Boundaries"]
    Boundaries --> Reuse["Reusable Platform Kernel"]
    Reuse --> Outcome4["Faster New-Domain Delivery"]

    Drivers5["Tenant Growth"] --> Tenancy["Tenant Governance"]
    Tenancy --> Isolation["Isolation and Overlays"]
    Isolation --> Outcome5["Safe Multi-Tenant Scale"]
```

---

## 27. Business Architecture Decisions Implied by This Context

The following decisions are implied by the business context and shall be formally represented in architecture principles or ADRs.

### 27.1 Platform and Domain Separation

The platform must remain domain-neutral.

### 27.2 Design-Time and Runtime Separation

Product Studio authors metadata; runtime services execute it.

### 27.3 Immutable Published Metadata

Historical behavior must be reproducible.

### 27.4 Independent Data Ownership

Services own their operational data.

### 27.5 REST Contract Standardization

Internal and external synchronous APIs use REST and OpenAPI.

### 27.6 Event-Driven Decoupling

Kafka is used where independent reaction and replay are required.

### 27.7 Durable Workflow

Temporal coordinates long-running processes.

### 27.8 Docker Compose Current Baseline

Current deployment design must be explicit about capabilities and limits.

### 27.9 Federated Governance

Platform and domain teams retain distinct ownership.

### 27.10 Governed Low-Code and AI

Configuration and AI do not bypass engineering, security, or domain authority.

---

## 28. High-Level Business Interaction Diagram

```mermaid
sequenceDiagram
    autonumber
    actor BusinessOwner as Business Owner
    participant Studio as Product Studio
    participant Metadata as Metadata Service
    participant Runtime as Runtime Engines
    actor Customer
    participant Channel as Digital Channel
    participant Domain as Domain Service
    participant Temporal as Temporal
    participant Integration as Integration Hub
    participant Partner as External Partner
    participant Audit as Audit Service

    BusinessOwner->>Studio: Author business configuration
    Studio->>Metadata: Validate and publish version
    Metadata-->>Runtime: Publication event and resolvable artifact

    Customer->>Channel: Submit business transaction
    Channel->>Domain: REST command
    Domain->>Runtime: Execute exact rule or decision version
    Runtime-->>Domain: Outcome and trace reference
    Domain->>Temporal: Start durable process when required
    Temporal->>Domain: Invoke idempotent business activities
    Domain->>Integration: Request external interaction
    Integration->>Partner: Invoke partner contract
    Partner-->>Integration: Return response
    Integration-->>Domain: Return mapped result
    Domain->>Audit: Record accountable transition
    Domain-->>Channel: Return business result
```

---

## 29. Scope Boundaries

### 29.1 Platform Responsibilities

The platform is responsible for:

- generic runtime capabilities;
- generic design-time governance;
- common integration capabilities;
- identity and tenant context;
- standard operational controls;
- common contracts;
- extension points.

### 29.2 Domain Responsibilities

A domain is responsible for:

- domain language;
- domain invariants;
- aggregates;
- domain services;
- domain data;
- domain events;
- domain metadata ownership;
- domain regulatory interpretation;
- domain operational outcomes.

### 29.3 Tenant Responsibilities

A tenant may be responsible for:

- delegated user administration;
- approved configuration;
- approved metadata overlays;
- data quality;
- business-process operation;
- integration credentials under policy;
- tenant-specific compliance procedures.

### 29.4 External Partner Responsibilities

An external partner is responsible for:

- contract compliance;
- credential protection;
- service availability;
- data accuracy;
- version migration;
- incident communication.

---

## 30. Advantages of the Business Model

### 30.1 Reusable Investment

Each reusable platform capability can support multiple domains.

### 30.2 Faster Controlled Change

Governed metadata can reduce the need for application rebuilds.

### 30.3 Better Accountability

Platform teams and domain teams have explicit ownership.

### 30.4 Better Tenant Management

Tenant variation is visible and governable.

### 30.5 Better Historical Evidence

Published versions and workflow histories support audit.

### 30.6 Better Resilience

Durable workflow and event-driven integration reduce fragility.

### 30.7 Better Future Expansion

The enterprise can add domains without rebuilding generic capabilities.

---

## 31. Limitations and Trade-Offs

### 31.1 Increased Governance

The platform requires more formal ownership, review, versioning, and compatibility management.

### 31.2 Higher Initial Investment

Reusable capabilities require stronger design than a single-purpose solution.

### 31.3 Platform Adoption Dependency

Business value depends on domain teams adopting the platform.

### 31.4 Risk of Premature Generalization

A generic capability may be designed before enough domain evidence exists.

### 31.5 Operational Complexity

Multiple services, Kafka, Temporal, data stores, and Docker Compose require mature operations.

### 31.6 Metadata Skill Requirements

Business and technical users need training to author safe artifacts.

### 31.7 Eventual Consistency

Event-driven integration may not provide immediate global consistency.

### 31.8 REST Dependency Management

REST standardization simplifies protocols but does not remove the need to control dependency depth and failure propagation.

---

## 32. Future Business Context Extensions

Future revisions may add:

- commercial service tiers;
- marketplace model;
- partner ecosystem;
- cross-domain customer journeys;
- regional deployment;
- data residency offerings;
- platform consumption billing;
- domain extension certification;
- artificial-intelligence governance model;
- data-product operating model;
- industry-specific compliance overlays;
- second-domain business case;
- cluster-orchestrator migration business case.

---

## 33. Open Business Questions

1. Which enterprise entity will own the platform product?
2. Which teams will own each initial platform service?
3. What is the approved first insurance release scope?
4. Which tenants or business units are initial adopters?
5. What isolation tiers are required?
6. Which business changes must be configurable in the first release?
7. Which changes must remain domain code?
8. What approval model is required for metadata?
9. Which regulatory jurisdictions are in initial scope?
10. What are the expected transaction volumes?
11. What are the expected product and metadata volumes?
12. What are the required service objectives?
13. What is the target tenant onboarding time?
14. Which external insurance systems must be integrated first?
15. Which endorsement types are included in the first Temporal workflow?
16. What operating team supports production Docker Compose environments?
17. What measurable conditions trigger a future orchestration-platform review?
18. Which future domain will validate multi-domain reuse?
19. How will platform costs be allocated?
20. How will platform adoption be measured and enforced?

---

## 34. References

### 34.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- `04-architecture-principles.md`
- `05-quality-attributes.md`
- `06-platform-capability-map.md`
- `07-domain-platform-boundaries.md`
- `08-design-time-runtime-separation.md`
- `09-metadata-driven-platform-principles.md`
- `10-multi-tenancy-principles.md`
- `17-governance-model.md`

### 34.2 External Architecture References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Designing Data-Intensive Applications by Martin Kleppmann
- Team Topologies by Matthew Skelton and Manuel Pais
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- Software Architecture: The Hard Parts by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani
- ISO/IEC/IEEE 42010 architecture-description principles
- OpenAPI Specification
- AsyncAPI Specification
- Docker Compose Specification
- Temporal durable-execution principles

---

## 35. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- the enterprise problem statement is accepted;
- platform and domain objectives are accepted;
- stakeholder groups are complete;
- initial value streams are accepted;
- insurance is accepted as the first domain but not the platform definition;
- endorsement is accepted as the first durable workflow;
- REST is accepted for internal and external synchronous communication;
- Docker Compose is accepted as the current deployment baseline;
- business metrics have accountable owners or an approved ownership plan.

This document may move from `Review` to `Approved` when:

- executive sponsors accept the business outcomes;
- platform and domain owners accept the federated operating model;
- initial adoption scope is identified;
- initial success measures are baselined;
- unresolved conflicts are recorded in ADRs or governance actions;
- the capability map and architecture principles are consistent with this context.
