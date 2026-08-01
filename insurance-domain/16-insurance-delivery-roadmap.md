# Insurance Delivery Roadmap
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-DRM-016  
Owner: Insurance Platform Delivery Architect  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the delivery roadmap for implementing the Insurance Domain on the Metadata-Driven Enterprise Digital Platform.

It translates the approved architecture direction into a controlled execution plan covering:

- architecture freeze;
- implementation governance;
- delivery phases;
- workstreams;
- dependencies;
- milestones;
- release gates;
- team structure;
- engineering practices;
- Product Design Studio;
- Metadata Runtime;
- Runtime Providers;
- Integration Hub;
- insurance-domain modules;
- first motor-insurance vertical slices;
- security;
- testing;
- data;
- operations;
- migration;
- rollout;
- business acceptance;
- architecture compliance.

The roadmap is designed for a delivery model in which:

- Product Design Studio begins first;
- Integration Hub begins in parallel;
- shared platform foundations are established before domain expansion;
- the first end-to-end insurance journey proves the architecture;
- insurance capabilities are added incrementally;
- each phase has explicit entry and exit criteria;
- business state remains owned by bounded contexts;
- infrastructure and reusable platform capabilities remain domain-neutral;
- Cursor-based engineering is governed through repository rules, skills, branch isolation, architecture decisions, and automated quality gates.

This roadmap does not prescribe one calendar commitment independent of team size.

It defines relative delivery waves and dependencies so the program can be planned using:

- two-week iterations;
- monthly architecture checkpoints;
- quarterly business milestones;
- controlled production releases;
- evidence-based progression.

The roadmap prevents common delivery failures such as:

- implementing all bounded contexts simultaneously;
- building user interfaces before stable contracts;
- allowing Product Studio drafts to become runtime state;
- postponing security, audit, observability, and testing;
- creating Integration Hub connectors directly inside domain services;
- starting Claims before Policy historical inquiry is stable;
- starting Commission before Policy and Payment events are reliable;
- building reporting before source contracts and reconciliation exist;
- allowing teams to use shared database tables across contexts;
- implementing generic infrastructure without a proving insurance slice;
- promoting unfinished capabilities because code is complete;
- measuring progress only by feature count;
- allowing architecture documents to drift from implementation;
- using uncontrolled AI coding agents across the same files and branches;
- merging parallel implementation branches without contract checks;
- entering migration before target-domain invariants are proven;
- delaying operational readiness until production deployment;
- expanding the first release into a full enterprise-insurance suite.

This document defines:

- delivery principles;
- architecture-freeze criteria;
- execution governance;
- roadmap structure;
- workstream responsibilities;
- dependency map;
- phase model;
- controlled parallelization;
- Product Studio implementation;
- Metadata Runtime implementation;
- Integration Hub implementation;
- insurance bounded-context implementation;
- first motor journey;
- data and reporting delivery;
- security and regulatory delivery;
- test and release strategy;
- Cursor and repository implementation controls;
- staffing model;
- environments;
- milestone and acceptance framework;
- migration and rollout;
- risks;
- next-phase planning.

---

## 2. Relationship to Other Documents

This document completes the Insurance Domain Architecture Pack:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`
- `insurance-domain/07-endorsement-renewal-and-cancellation.md`
- `insurance-domain/08-claims-architecture.md`
- `insurance-domain/09-billing-payments-and-collections.md`
- `insurance-domain/10-party-broker-and-commission.md`
- `insurance-domain/11-insurance-api-and-event-catalogue.md`
- `insurance-domain/12-insurance-integration-map.md`
- `insurance-domain/13-regulatory-security-and-audit.md`
- `insurance-domain/14-insurance-data-and-reporting.md`
- `insurance-domain/15-insurance-test-strategy.md`
- `insurance-domain/16-insurance-delivery-roadmap.md`

It also depends on the Enterprise Platform Architecture, Product Studio Architecture, Metadata Runtime Architecture, Runtime Provider Architecture, Integration Hub Architecture, security, data, workflow, operations, API, event, and testing standards.

---

## 3. Audience

Primary readers include:

- executive sponsors;
- program directors;
- product leadership;
- enterprise and domain architects;
- engineering managers;
- delivery managers;
- Product Studio teams;
- Integration Hub teams;
- insurance-domain teams;
- platform teams;
- security and compliance teams;
- data teams;
- operations teams;
- quality teams;
- migration teams;
- business acceptance owners;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- architecture baseline and freeze;
- program governance;
- implementation phases;
- workstreams;
- milestones;
- dependency management;
- parallel delivery rules;
- repository and branch strategy;
- Cursor agent controls;
- quality gates;
- security gates;
- operational readiness;
- first motor vertical slice;
- progressive insurance capability rollout;
- migration preparation;
- production rollout;
- acceptance and measurement.

### 4.2 Out of Scope

- final commercial budget;
- final staffing headcount;
- final vendor contracts;
- final production dates;
- final cloud-region selection;
- final infrastructure sizing;
- final regulatory filing calendar;
- final migration volume;
- final support organization;
- final customer launch plan;
- final enterprise portfolio prioritization.

---

## 5. Delivery Objectives

The program shall:

1. Freeze the architecture before uncontrolled implementation begins.
2. Establish reusable platform foundations before broad domain expansion.
3. Start Product Studio and Integration Hub in parallel under stable contracts.
4. Prove metadata publication and runtime execution before building many products.
5. Deliver one complete motor-insurance journey before adding product breadth.
6. Keep bounded-context ownership enforceable in code and data.
7. Make security, audit, testing, and observability part of every increment.
8. Use REST, OpenAPI, and documented events as integration contracts.
9. Use PostgreSQL as the default operational database.
10. Use Kafka and transactional outbox for domain-event publication.
11. Use Temporal for durable coordination, not business-state ownership.
12. Use Testcontainers and automated architecture checks from the first iteration.
13. Control parallel Cursor agents through branch and file ownership.
14. Require measurable exit criteria for each phase.
15. Preserve a modular-monolith option for early delivery.
16. Prepare extraction boundaries without premature distribution.
17. Support production rollout through feature flags and controlled tenants.
18. Make architecture and operational evidence part of release approval.
19. Avoid migration until target capabilities and reconciliation are proven.
20. Create a stable base for future non-insurance domains.

---

# Part I — Delivery Principles

## 6. Architecture Before Scale

The program shall prove architecture through one vertical slice before scaling teams, products, connectors, and jurisdictions.

The first slice must demonstrate:

- design-time authoring;
- package publication;
- runtime package resolution;
- domain execution;
- external integration;
- persistence;
- events;
- workflow;
- security;
- audit;
- reporting;
- operations.

## 7. Thin Vertical Slices

Each increment should cross enough layers to deliver a demonstrable business outcome.

A slice is preferred over isolated horizontal construction when it can prove:

- user value;
- architecture;
- contract;
- operability;
- evidence.

Horizontal platform work remains necessary, but every major platform capability must have a proving consumer.

## 8. Controlled Parallelism

Parallel work is allowed only when:

- ownership is explicit;
- contracts are stable enough;
- files and modules do not overlap unnecessarily;
- integration tests exist;
- merge order is planned;
- architecture decisions are documented.

## 9. Contract First

Before implementation of a cross-team interaction:

- OpenAPI contract is drafted;
- event contract is drafted;
- ownership is approved;
- error behavior is defined;
- idempotency is defined;
- test examples exist.

## 10. Modular Monolith First Where Appropriate

Early insurance services may be delivered in one deployable application with:

- separate modules;
- separate schemas;
- separate domain packages;
- strict dependency direction;
- independent contracts;
- independent test suites.

Extraction occurs only when justified by scale, ownership, availability, release cadence, or regulatory isolation.

## 11. No Shared Business Tables

No workstream may accelerate delivery by sharing mutable business tables across bounded contexts.

Cross-context access uses:

- REST APIs;
- domain events;
- approved read models;
- governed data products.

## 12. Build Operability with the Feature

Every feature includes:

- logs;
- metrics;
- traces;
- alerts;
- runbook;
- audit;
- support behavior;
- failure handling.

## 13. Evidence-Based Progress

A phase is complete only when its acceptance evidence exists.

Code completion alone is insufficient.

---

# Part II — Architecture Freeze

## 14. Insurance Architecture Freeze

The Insurance Domain Architecture may be frozen as version `1.0` when:

- all sixteen documents are reviewed;
- bounded contexts are accepted;
- system-of-record ownership is accepted;
- canonical model is accepted;
- API and event catalogue is accepted;
- Integration Hub boundary is accepted;
- security and audit controls are accepted;
- test strategy is accepted;
- delivery roadmap is accepted;
- unresolved contradictions are documented;
- deferred topics are recorded;
- Architecture Decision Records are created for critical choices.

## 15. Freeze Does Not Mean No Change

A frozen baseline means:

- implementation may rely on it;
- changes follow governance;
- incompatible changes require review;
- decisions are versioned;
- architecture drift is visible.

## 16. Required Architecture Decision Records

Initial records should cover:

```text
ADR-001 Modular Monolith Starting Model
ADR-002 PostgreSQL Default Persistence
ADR-003 REST and OpenAPI Contract Standard
ADR-004 Kafka and Transactional Outbox
ADR-005 Temporal Coordination Boundary
ADR-006 Product Studio Design-Time Isolation
ADR-007 Immutable Published Metadata Packages
ADR-008 Integration Hub External-System Boundary
ADR-009 Tenant Isolation Model
ADR-010 Policy Versioning and Effective Dating
ADR-011 Payment and Billing Separation
ADR-012 Business Audit versus Technical Logging
ADR-013 Testcontainers and Production-Like Repository Tests
ADR-014 Cursor Agent and Branch Governance
```

## 17. Architecture Exception Process

An implementation exception requires:

- exception ID;
- requested deviation;
- reason;
- affected contexts;
- risk;
- temporary or permanent status;
- compensating control;
- owner;
- expiry;
- review;
- update to architecture documents where approved.

---

# Part III — Program Governance

## 18. Governance Bodies

Recommended governance:

### Architecture Council

Owns:

- architecture baseline;
- cross-context decisions;
- exception approval;
- platform consistency;
- extraction decisions.

### Product Council

Owns:

- business priorities;
- release scope;
- acceptance;
- Product Studio backlog;
- product-version governance.

### Security and Regulatory Council

Owns:

- security controls;
- privacy;
- evidence;
- regulatory readiness;
- risk acceptance.

### Delivery Council

Owns:

- milestones;
- dependency management;
- capacity;
- release sequence;
- issue escalation.

### Data and Quality Council

Owns:

- Data Products;
- metrics;
- test evidence;
- reconciliation;
- migration quality.

## 19. Decision Hierarchy

Decisions should be made at the lowest competent level.

Escalation occurs when a decision affects:

- multiple bounded contexts;
- public contracts;
- security;
- regulatory controls;
- financial integrity;
- shared platform behavior;
- roadmap milestones.

## 20. Weekly and Monthly Cadence

Recommended cadence:

- daily team coordination;
- weekly workstream integration review;
- weekly contract review;
- biweekly increment demonstration;
- monthly architecture review;
- monthly security and quality review;
- milestone readiness review before each phase exit.

## 21. Program Evidence Repository

Maintain:

```text
architecture/
adrs/
contracts/
events/
test-evidence/
security-evidence/
release-evidence/
migration/
runbooks/
decision-log/
risk-register/
```

---

# Part IV — Workstreams

## 22. Workstream A — Platform Foundations

Owns:

- repository structure;
- shared build;
- identity integration;
- tenant context;
- API conventions;
- error model;
- audit integration;
- observability;
- PostgreSQL baseline;
- Kafka baseline;
- outbox;
- Redis policy;
- Temporal baseline;
- Testcontainers;
- deployment templates.

## 23. Workstream B — Product Design Studio

Owns:

- product authoring;
- coverage authoring;
- form and rule authoring;
- validation;
- review;
- approval;
- package creation;
- publication;
- audit;
- Studio UI.

## 24. Workstream C — Metadata Runtime and Providers

Owns:

- package registry;
- verification;
- promotion;
- activation;
- resolution;
- runtime cache;
- form runtime;
- rule runtime;
- decision runtime;
- package evidence.

## 25. Workstream D — Integration Hub

Owns:

- canonical integration operations;
- connector framework;
- mapping runtime;
- credentials references;
- callback gateway;
- resilience;
- connector evidence;
- provider simulators;
- reconciliation adapters.

## 26. Workstream E — Insurance Core

Owns:

- Product runtime contracts;
- Proposal and Quote;
- Policy Administration;
- Endorsement;
- Renewal;
- Cancellation and Reinstatement.

## 27. Workstream F — Claims

Owns:

- FNOL;
- Claim;
- Exposure;
- coverage assessment;
- Reserve;
- service assignment;
- Claim Payment Authorization;
- Settlement;
- closure and reopening.

## 28. Workstream G — Insurance Finance

Owns:

- Billing;
- Payment;
- Collections;
- refunds;
- reconciliation;
- Commission.

## 29. Workstream H — Party and Distribution

Owns:

- Party;
- Intermediary;
- Appointment;
- Authority;
- Delegation;
- servicing relationship;
- broker access.

## 30. Workstream I — Security, Regulatory, and Audit

Owns:

- authorization policy;
- support sessions;
- evidence packages;
- regulatory submissions;
- retention;
- Legal Hold;
- security monitoring;
- privacy controls.

## 31. Workstream J — Data and Reporting

Owns:

- event and snapshot ingestion;
- Data Products;
- semantic metrics;
- data quality;
- lineage;
- reconciliation;
- dashboards;
- exports.

## 32. Workstream K — Quality and Release

Owns:

- test architecture;
- environment strategy;
- automated gates;
- end-to-end suites;
- performance;
- resilience;
- release evidence;
- go-live readiness.

---

# Part V — Dependency Map

## 33. Critical Dependencies

```mermaid
flowchart LR
    Foundation["Platform Foundations"]
    Studio["Product Design Studio"]
    Runtime["Metadata Runtime and Providers"]
    Hub["Integration Hub"]
    Party["Party and Distribution"]
    Proposal["Proposal and Quote"]
    Policy["Policy Administration"]
    Finance["Billing and Payment"]
    Claims["Claims"]
    Commission["Commission"]
    Data["Data and Reporting"]
    Security["Security and Regulatory"]
    Quality["Quality and Release"]

    Foundation --> Studio
    Foundation --> Runtime
    Foundation --> Hub
    Foundation --> Party
    Foundation --> Security
    Foundation --> Quality

    Studio --> Runtime
    Runtime --> Proposal
    Hub --> Proposal
    Party --> Proposal
    Proposal --> Policy
    Policy --> Finance
    Policy --> Claims
    Policy --> Commission
    Finance --> Commission
    Policy --> Data
    Claims --> Data
    Finance --> Data
    Commission --> Data

    Security --> Studio
    Security --> Proposal
    Security --> Policy
    Security --> Claims
    Security --> Finance
    Quality --> Studio
    Quality --> Runtime
    Quality --> Hub
    Quality --> Proposal
    Quality --> Policy
    Quality --> Claims
    Quality --> Finance
```

## 34. Sequence Constraints

The program shall not:

- build Quote runtime before package resolution exists;
- issue Policy before accepted Quote evidence exists;
- start full Claims coverage handling before Policy as-of inquiry exists;
- settle Commission before Payment confirmation contracts exist;
- build enterprise dashboards before source events and metrics are governed;
- start production migration before target reconciliation works.

---

# Part VI — Delivery Phase Model

## 35. Phase Overview

Recommended phases:

```text
Phase 0 — Architecture Freeze and Engineering Foundations
Phase 1 — Product Studio and Integration Hub Foundations
Phase 2 — Metadata Runtime and Motor Product Publication
Phase 3 — Motor Proposal/Quote First Vertical (VerifyVehicle simulator)
Phase 4 — Billing, Payment, and Broker Commission
Phase 5 — Policy Servicing and Renewal
Phase 6 — Motor Claims
Phase 7 — Regulatory Evidence and Reporting
Phase 8 — Production Pilot and Controlled Migration
Phase 9 — Product and Jurisdiction Expansion
```

**Scope label note (ADR-031):** Phase 3 is the canonical first vertical — Motor **Proposal/Quote** + Form + Rule/Decision + Hub **VerifyVehicle simulator**. Production **Policy issuance** is a **later milestone** after architecture freeze sign-off and Priority gates (not Phase 3 / M1 exit criteria). Phase numbering and delivery dates are unchanged; only scope labels are clarified.

The phases may overlap under the dependency and quality rules in this document.

---

# Part VII — Phase 0: Architecture Freeze and Foundations

## 36. Objectives

- freeze Enterprise Platform and Insurance Domain architecture;
- create repository structure;
- establish coding rules;
- establish development environments;
- establish continuous integration;
- establish security baseline;
- establish observability;
- establish test framework;
- create first Architecture Decision Records.

## 37. Deliverables

- versioned architecture pack;
- ADR repository;
- module dependency rules;
- shared Spring Boot baseline;
- React and TypeScript baseline;
- OpenAPI tooling;
- PostgreSQL migration baseline;
- Kafka and outbox baseline;
- Temporal baseline;
- identity and tenant middleware;
- audit client;
- OpenTelemetry baseline;
- Testcontainers suite;
- Docker Compose local environment;
- build and release pipeline;
- Cursor rules, skills, and agent instructions.

## 38. Repository Baseline

Recommended structure:

```text
platform/
  foundation/
  identity/
  tenant/
  audit/
  metadata-runtime/
  runtime-providers/
  integration-hub/

insurance/
  product/
  party/
  proposal/
  policy/
  endorsement/
  renewal/
  cancellation/
  claims/
  billing/
  payment/
  collections/
  commission/
  regulatory/
  reporting/

contracts/
  openapi/
  events/

architecture/
  enterprise-platform/
  insurance-domain/
  adrs/

delivery/
  roadmap/
  runbooks/
  release-evidence/
```

## 39. Exit Criteria

- architecture baseline approved;
- module boundaries enforced;
- local environment reproducible;
- one sample API publishes OpenAPI;
- one sample aggregate persists with PostgreSQL;
- one outbox event publishes to Kafka;
- one Temporal workflow runs and replays;
- tenant and audit middleware work;
- test pipeline passes;
- security scans run;
- Cursor controls are documented.

---

# Part VIII — Phase 1: Product Studio and Integration Hub Foundations

## 40. Product Studio Objectives

Implement the minimum design-time capability required to author a motor product.

Scope:

- Product;
- Product Version;
- Coverage Definition;
- insured-object schema;
- form schema;
- rule artifact;
- document artifact reference;
- validation;
- review;
- approval;
- publication request;
- audit.

## 41. Integration Hub Objectives

Implement the minimum connector framework in parallel.

Scope:

- Connector Definition;
- Connector Instance;
- canonical operation;
- request mapping;
- response mapping;
- error mapping;
- timeout;
- retry;
- circuit breaker;
- idempotency;
- callback verification;
- evidence;
- provider simulator.

## 42. Parallelization Rule

Product Studio and Integration Hub may proceed in parallel because they interact through stable platform contracts rather than shared implementation.

Shared dependencies:

- Identity;
- Tenant;
- Audit;
- OpenAPI;
- metadata-package schema;
- canonical operation envelope;
- secrets references;
- observability.

## 43. First Product Studio Slice

Author:

- one motor product;
- one vehicle schema;
- one driver schema;
- mandatory liability coverage;
- optional collision coverage;
- two deductible choices;
- one eligibility rule;
- one pricing rule reference;
- one application form;
- one Quote document template reference.

## 44. First Integration Hub Slice

Simulate:

- vehicle verification;
- Payment authorization and confirmation;
- repair assessment;
- email;
- digital signature;
- motor registry;
- accounting export.

## 45. Exit Criteria

- Product Version can be authored and validated;
- draft and approved states are separate;
- package publication request is generated;
- connector can execute one canonical operation;
- duplicate operation is idempotent;
- callback signature simulation works;
- connector evidence is queryable;
- security and audit controls pass;
- contracts are published;
- component and contract tests pass.

---

# Part IX — Phase 2: Metadata Runtime and Motor Publication

## 46. Objectives

Implement production-safe package publication, activation, resolution, and runtime execution.

## 47. Deliverables

- Package Registry;
- package validation;
- content hash;
- signature verification;
- dependency validation;
- environment promotion;
- tenant assignment;
- activation;
- rollback;
- package resolution;
- local runtime cache;
- package evidence;
- Form Runtime;
- Rule Runtime;
- Decision Runtime.

## 48. Publication Flow

```mermaid
sequenceDiagram
    autonumber
    participant Studio as Product Design Studio
    participant Registry as Metadata Registry
    participant Approval as Approval Control
    participant Runtime as Metadata Runtime
    participant Provider as Runtime Provider

    Studio->>Registry: Submit immutable package
    Registry->>Registry: Validate and hash
    Approval->>Registry: Approve promotion
    Registry->>Runtime: Activate package for tenant and environment
    Runtime->>Provider: Resolve approved artifact
    Provider-->>Runtime: Execute with evidence
```

## 49. Critical Tests

- draft isolation;
- tamper detection;
- incompatible package rejection;
- active-version resolution;
- rollback;
- cache invalidation;
- runtime restart;
- package evidence;
- tenant isolation;
- historical version retrieval.

## 50. Exit Criteria

- one approved motor package is active;
- runtime never reads Studio drafts;
- package hash and version appear in execution evidence;
- rollback succeeds;
- runtime providers execute deterministic tests;
- OpenAPI contracts and event contracts pass;
- observability and runbooks exist.

---

# Part X — Phase 3: Motor Proposal/Quote First Vertical

## 51. Objectives

Deliver the canonical first vertical (**ADR-031**):

```text
Broker or staff creates Proposal
→ validates motor risk (Form + Rule/Decision)
→ VerifyVehicle via Hub simulator
→ obtains Rating / Underwriting outcomes as in scope
→ offers Quote
→ accepts Quote
```

Production Policy issuance is **out of scope** for this phase's first-vertical exit criteria. Issuance remains a later controlled milestone after freeze sign-off and Priority gates.

## 52. Scope

### Party and Distribution

- insurer Organization;
- Brokerage;
- Broker Person;
- customer Person;
- broker Appointment;
- Quote and Bind Authority (as needed for quote acceptance);
- Servicing Relationship.

### Proposal and Quote (in scope)

- Proposal;
- Proposal Version;
- motor form;
- vehicle verification via **Hub simulator** (`VerifyVehicle`);
- coverage selection;
- validation;
- Rating (as available for the slice);
- simple Underwriting decision consumption;
- Quote;
- acceptance;
- `QuoteAccepted` / `ProposalConverted` facts.

### Policy (deferred from first vertical)

Production Policy Number / Policy / Term / Version issuance is **not** Phase 3 first-vertical mandatory scope (ADR-031). Design contracts may remain catalogued for later milestones; release gates for production issuance remain conditional.

## 53. Rating and Underwriting Scope

Rating supports:

- base premium;
- one vehicle factor;
- one driver factor;
- optional collision premium;
- deductible adjustment;
- fee and tax placeholder;
- deterministic evidence.

Underwriting supports:

- auto-accept;
- one referral rule;
- approve with condition;
- decline;
- authority evidence.

## 54. User Interfaces

Deliver only the UI needed for:

- broker Proposal;
- validation;
- referral handling;
- Quote display;
- acceptance;
- optional Policy inquiry stubs only if needed for UX continuity (not production issuance).

UI uses generated or contract-verified clients from OpenAPI.

## 55. Exit Criteria

- broker authority is enforced;
- Proposal is versioned;
- **VerifyVehicle** provider **simulation** works via Hub;
- Quote is immutable after offer;
- expired Quote cannot be accepted;
- duplicate acceptance is idempotent;
- Form + Rule/Decision path executes from activated packages;
- events and audit are correct for Proposal/Quote path;
- first end-to-end motor **Proposal/Quote + simulator** journey passes;
- production Policy issuance, Billing, Payment, Claims, and real connectors are **not** required for Phase 3 first-vertical exit (ADR-031).

---

# Part XI — Phase 4: Billing, Payment, and Commission

## 56. Objectives

Convert Policy issuance into controlled financial obligations and broker remuneration.

## 57. Billing Scope

- Billing Account;
- annual Invoice;
- monthly Installments;
- Receivables;
- balance;
- payment status projection;
- Billing document.

## 58. Payment Scope

- tokenized Payment Method Reference;
- Payment;
- Payment Attempt;
- provider simulator;
- callback;
- confirmation;
- Allocation;
- reversal;
- reconciliation.

## 59. Commission Scope

- Commission Agreement;
- one active Schedule;
- written-premium basis;
- Accrual;
- Statement;
- Settlement;
- Payment request;
- Payment confirmation.

## 60. Exit Criteria

- PolicyIssued creates one Billing Obligation;
- duplicate event creates no duplicate Invoice;
- installments equal Invoice total;
- Payment callback is authenticated and idempotent;
- Allocation cannot exceed Payment or Receivable;
- Commission Accrual is unique by Policy transaction;
- Settlement is not paid before Payment confirmation;
- finance reconciliation passes;
- security and separation-of-duties tests pass.

---

# Part XII — Phase 5: Policy Servicing and Renewal

## 61. Objectives

Support in-term change, Renewal, customer cancellation, non-payment cancellation request, and Reinstatement.

## 62. Endorsement Slice

- annual-distance change;
- deductible change;
- optional coverage addition or removal;
- rerating;
- optional referral;
- future effective date;
- new Policy Version;
- Billing adjustment;
- revised document.

## 63. Renewal Slice

- eligibility;
- successor Product Version;
- coverage migration;
- rerating;
- Underwriting;
- Renewal Offer;
- acceptance;
- next Policy Term;
- Billing obligations;
- renewal document.

## 64. Cancellation Slice

- customer-requested cancellation;
- pro-rata method;
- cancellation notice;
- Policy Version;
- Billing credit;
- Refund Obligation;
- Commission clawback.

## 65. Collections Slice

- failed Payment;
- overdue Receivable;
- Collection Case;
- reminder;
- grace period;
- non-payment cancellation request.

## 66. Reinstatement Slice

- Billing clearance;
- allowed window;
- approval;
- Policy Version;
- Billing-plan restoration;
- document.

## 67. Exit Criteria

- source Policy Version binding works;
- effective intervals do not overlap;
- historical inquiry returns correct coverage;
- Billing adjustments reconcile;
- Collections cannot change Policy directly;
- Refund Obligation is separate from Refund Payment;
- Renewal creates a new Term;
- Reinstatement preserves Cancellation evidence;
- notices and deadlines are observable;
- end-to-end servicing tests pass.

---

# Part XIII — Phase 6: Motor Claims

## 68. Objectives

Deliver a complete motor vehicle-damage Claim flow.

## 69. Scope

- FNOL;
- Policy matching;
- Claim Number;
- Loss Event;
- Claim;
- vehicle-damage Exposure;
- Policy coverage at loss time;
- Coverage Assessment;
- initial Reserve;
- repair assessment;
- Reserve update;
- Settlement;
- Claim Payment Authorization;
- Payment execution;
- closure;
- reopening.

## 70. Claims Dependency Readiness

Before Claims begins full implementation:

- Policy as-of query is stable;
- Policy snapshots are complete;
- Payment claim-purpose contract is available;
- Integration Hub repair operation is available;
- document and file evidence controls exist;
- restricted access controls exist.

## 71. Exit Criteria

- loss-time Policy Version is selected correctly;
- Claim and Exposure are separate;
- Reserve history is immutable;
- repair provider result is normalized;
- Settlement and Payment are separate;
- Payment does not exceed authorization;
- closure criteria are enforced;
- reopening preserves prior closure;
- Claim events and audit are correct;
- first motor Claim end-to-end journey passes.

---

# Part XIV — Phase 7: Regulatory Evidence and Reporting

## 72. Objectives

Deliver trusted evidence, operational reporting, management metrics, and regulatory-reporting foundations.

## 73. Regulatory Scope

- Evidence Package;
- evidence collection;
- validation;
- approval;
- simulated submission;
- acknowledgment;
- correction;
- Legal Hold;
- retention evidence.

## 74. Data Product Scope

Deliver:

```text
Motor Quote Funnel
Motor Policy Portfolio
Motor Claims Performance
Motor Billing and Collections
Motor Broker and Commission
Motor Regulatory Evidence Index
```

## 75. Metric Scope

Govern:

- Proposal Count;
- Quote Conversion;
- Policies Issued;
- Written Premium;
- Active Policies;
- Renewal Acceptance;
- Cancellation Rate;
- Claim Count;
- Average Reserve;
- Claim Paid Amount;
- Payment Success;
- Outstanding Receivable;
- Commission Accrued;
- Commission Settled.

## 76. Exit Criteria

- source contracts are registered;
- ingestion is repeatable;
- Data Products reconcile;
- metric definitions are approved;
- reports preserve Tenant ID and currency;
- historical Policy meaning is correct;
- sensitive data is masked;
- exports are audited;
- Evidence Package is complete;
- simulated regulatory submission succeeds;
- Legal Hold blocks deletion.

---

# Part XV — Phase 8: Production Pilot and Controlled Migration

## 77. Objectives

Operate the platform with a controlled production tenant, narrow product, limited channel, and explicit support model.

## 78. Pilot Scope

Recommended constraints:

- one tenant;
- one motor product;
- one jurisdiction;
- one broker channel;
- limited user cohort;
- limited transaction volume;
- provider simulators replaced only where certification is complete;
- no broad legacy migration;
- manual operational oversight.

## 79. Pilot Readiness

Required:

- production infrastructure;
- backup and recovery;
- security review;
- penetration test for exposed surfaces;
- production connector certification;
- operations training;
- support model;
- business continuity;
- incident process;
- release evidence;
- migration rehearsal;
- rollback plan.

## 80. Pilot Migration

Prefer:

- new business on new platform;
- selected test or employee Policies;
- renewal-based migration;
- active-record migration only after reconciliation.

Avoid full historical migration during initial pilot unless legally necessary.

## 81. Pilot Monitoring

Monitor:

- Quote conversion;
- issuance failures;
- Payment failures;
- integration errors;
- Policy mismatches;
- Claim handling;
- security denials;
- outbox backlog;
- workflow failures;
- data reconciliation;
- user support;
- manual overrides.

## 82. Pilot Exit Criteria

- target volume operates safely;
- no unresolved critical incident;
- financial reconciliation matches;
- tenant isolation passes production controls;
- business users accept workflows;
- support response is effective;
- rollback remains viable;
- regulatory evidence is complete;
- production metrics meet provisional objectives;
- expansion is approved.

---

# Part XVI — Phase 9: Expansion

## 83. Expansion Dimensions

Expansion may occur by:

- additional motor product;
- additional tenant;
- additional broker;
- additional jurisdiction;
- additional provider;
- additional Claim Exposure;
- additional billing plan;
- additional document;
- additional regulatory report;
- additional line of business.

## 84. Expansion Order

Recommended order:

1. deeper motor capability;
2. additional motor product;
3. additional distribution channel;
4. additional tenant;
5. additional jurisdiction;
6. adjacent personal-lines product;
7. commercial or complex insurance only after platform maturity.

## 85. Expansion Gate

Each expansion validates:

- Product metadata compatibility;
- jurisdiction rules;
- security and privacy;
- provider readiness;
- documents;
- reporting;
- operations;
- migration;
- support capacity;
- business acceptance.

---

# Part XVII — Cursor and Repository Implementation Controls

## 86. Purpose

Cursor and AI-assisted coding may accelerate implementation only under controlled repository practices.

## 87. Repository Rules

The repository shall include rules for:

- architecture boundaries;
- allowed dependencies;
- package naming;
- test requirements;
- OpenAPI;
- event contracts;
- persistence;
- security;
- logging;
- forbidden patterns;
- documentation;
- pull-request evidence.

## 88. Agents File

`AGENTS.md` should define:

- project architecture;
- active phase;
- allowed modules;
- naming conventions;
- commands;
- tests;
- branch rules;
- output expectations;
- files not to edit;
- decision escalation.

## 89. Skills

Recommended reusable skills:

```text
create-spring-domain-module
create-rest-openapi-contract
create-postgresql-migration
create-outbox-event
create-testcontainer-repository-test
create-temporal-workflow
create-react-metadata-form
create-integration-hub-connector
run-architecture-fitness-checks
prepare-release-evidence
```

## 90. Branch Strategy

Recommended branch model:

```text
main
release/*
feature/<context>/<capability>
contract/<context>/<contract>
integration/<milestone>
hotfix/*
```

## 91. Parallel Agent Rule

Parallel agents shall not modify the same source files unless an explicit merge owner is assigned.

Recommended division:

- Agent A: API contracts;
- Agent B: domain model;
- Agent C: persistence;
- Agent D: tests;
- Agent E: UI;
- Agent F: connector;
- Agent G: documentation.

## 92. Contract Branches

Cross-team API and event contracts should merge before dependent implementation branches.

## 93. Agent Output Review

Every agent-produced change requires:

- compile;
- tests;
- architecture checks;
- security scan;
- human review;
- contract review where relevant;
- updated documentation.

## 94. Prohibited Agent Behavior

Agents shall not:

- change architecture silently;
- create shared cross-context tables;
- add provider SDKs to domain modules;
- disable tests;
- store secrets;
- bypass tenant checks;
- edit generated contracts manually without source change;
- implement unsupported technology;
- merge directly to main.

## 95. Cursor Phase Control

At the start of each phase, update:

- `AGENTS.md`;
- allowed modules;
- milestone objective;
- accepted architecture decisions;
- active contracts;
- test commands;
- definition of done;
- known deferred work.

---

# Part XVIII — Engineering Standards

## 96. Backend Standards

Use:

- Java 21;
- Spring Boot;
- Spring Security;
- Spring Data;
- Spring Kafka;
- PostgreSQL;
- Flyway or Liquibase;
- Testcontainers;
- Resilience4j;
- OpenTelemetry;
- Temporal Java SDK;
- REST and OpenAPI.

## 97. Frontend Standards

Use:

- React;
- TypeScript;
- Mantine;
- generated or verified API clients;
- metadata-driven forms;
- accessible components;
- localized formatting;
- server-side business validation.

## 98. Persistence Standards

- one schema per context or clear module ownership;
- migrations in source control;
- optimistic locking;
- tenant-aware constraints;
- outbox;
- JSON only for governed extensibility;
- no direct cross-context queries.

## 99. Event Standards

- past-tense business facts;
- standard envelope;
- Tenant ID;
- version;
- correlation;
- aggregate key;
- minimized payload;
- idempotent consumers;
- compatibility tests.

## 100. Workflow Standards

- deterministic workflow code;
- I/O through Activities;
- stable identifiers;
- retry and timeout policy;
- versioning;
- replay tests;
- domain command ownership.

---

# Part XIX — Staffing and Team Topology

## 101. Initial Team Model

A practical initial model may include:

- Enterprise Platform Architecture;
- Product Studio team;
- Metadata Runtime team;
- Integration Hub team;
- Insurance Core team;
- Party and Finance team;
- Claims team introduced before Phase 6;
- Security and Regulatory specialists;
- Data and Reporting team;
- Quality and Release team;
- Product and business representatives.

## 102. Stream-Aligned Teams

Teams should align to stable business or platform ownership rather than temporary technical layers.

## 103. Enabling Teams

Temporary enabling support may cover:

- security;
- data;
- Temporal;
- Kafka;
- React metadata runtime;
- testing;
- migration;
- Cursor adoption.

## 104. Ownership Continuity

The team that builds a capability should initially support it in production.

This improves:

- operability;
- accountability;
- feedback;
- design quality.

---

# Part XX — Environment Strategy

## 105. Environments

Recommended environments:

```text
LOCAL
CONTINUOUS_INTEGRATION
DEVELOPMENT
INTEGRATION
SYSTEM_TEST
PERFORMANCE
SECURITY
MIGRATION
PRE_PRODUCTION
PRODUCTION
```

## 106. Local Environment

Docker Compose should provide:

- PostgreSQL;
- Kafka;
- Redis;
- Temporal;
- object-storage simulator;
- provider simulators;
- observability tools as practical.

## 107. Ephemeral Environments

Use ephemeral environments for:

- pull requests;
- contract branches;
- integration milestones;
- demonstrations;
- migration rehearsals where feasible.

## 108. Environment Promotion

Promote:

- application artifacts;
- metadata packages;
- connector versions;
- database migrations;
- configuration;
- test evidence.

Do not rebuild artifacts between approved environments without traceability.

---

# Part XXI — Release Strategy

## 109. Release Unit

A release may include:

- application version;
- database migration;
- metadata-package version;
- connector version;
- workflow version;
- document template version;
- feature flags;
- release evidence.

## 110. Feature Flags

Feature flags may control:

- tenant;
- product;
- channel;
- jurisdiction;
- capability;
- user cohort.

Feature flags shall not replace authorization or Product Definition.

## 111. Deployment Strategy

Possible strategies:

- rolling deployment;
- canary;
- blue-green;
- tenant-based activation;
- product-version activation.

## 112. Rollback

Rollback planning covers:

- application;
- package activation;
- connector routing;
- workflow version;
- database migration;
- event consumer;
- feature flag.

Data rollback is avoided where append-only correction is safer.

## 113. Release Evidence

Release evidence includes:

- commit and artifact hash;
- dependency manifest;
- test result;
- security result;
- migration result;
- performance result;
- contract compatibility;
- operational readiness;
- approvals;
- rollback plan.

---

# Part XXII — Milestones and Measures

## 114. Milestone M0 — Architecture Baseline

Outcome:

- architecture frozen;
- ADRs approved;
- repository and governance ready.

## 115. Milestone M1 — Author and Integrate (first vertical)

Outcome (**ADR-031**):

- motor product can be authored;
- Form + Rule/Decision providers participate;
- VerifyVehicle executes via Hub **simulator**;
- Proposal/Quote path is demonstrable;
- production Policy issuance / Billing / Payment / Claims / real connectors are **out of scope** for M1 success.

## 116. Milestone M2 — Publish and Execute

Outcome:

- approved package is published, activated, resolved, and executed.

## 117. Milestone M3 — Quote Path Proven (Policy issuance later)

Outcome:

- broker creates Proposal and offers/accepts Quote on the first-vertical path (ADR-031).
- Production Policy issuance is a **later milestone** after architecture freeze sign-off and Priority gates—not an M3 first-vertical requirement.

## 118. Milestone M4 — Bill and Collect

Outcome:

- Invoice, Payment, Allocation, and Commission work.

## 119. Milestone M5 — Service Policy

Outcome:

- Endorsement, Renewal, Cancellation, and Reinstatement work.

## 120. Milestone M6 — Handle Claim

Outcome:

- motor vehicle-damage Claim is settled and paid.

## 121. Milestone M7 — Report and Prove

Outcome:

- Data Products reconcile and Evidence Package is approved.

## 122. Milestone M8 — Production Pilot

Outcome:

- controlled real operation meets acceptance and risk criteria.

## 123. Progress Measures

Measure:

- milestone acceptance;
- architecture exceptions;
- contract stability;
- test pass;
- defect escape;
- reconciliation exceptions;
- security findings;
- workflow failures;
- deployment frequency;
- lead time;
- support volume;
- manual override rate;
- business acceptance.

Avoid measuring progress only through:

- code volume;
- story count;
- number of services;
- number of tables;
- number of agents.

---

# Part XXIII — Definition of Ready and Done

## 124. Definition of Ready

A delivery item is ready when:

- business outcome is clear;
- owning context is known;
- architecture reference exists;
- contract impact is known;
- security classification is known;
- tenant behavior is known;
- acceptance examples exist;
- dependencies are ready or scheduled;
- test approach exists;
- migration impact is considered.

## 125. Definition of Done

A delivery item is done when:

- implementation is complete;
- invariants are tested;
- repository tests pass;
- API and event contracts pass;
- security controls pass;
- tenant isolation passes;
- audit exists;
- observability exists;
- runbook exists;
- documentation is updated;
- Product Owner accepts;
- architecture compliance passes;
- no unapproved exception remains.

---

# Part XXIV — Migration Roadmap

## 126. Migration Principles

- target capability first;
- source inventory second;
- mapping third;
- rehearsal before production;
- reconciliation at every stage;
- no invented historical data;
- explicit source authority;
- rollback readiness.

## 127. Migration Waves

Recommended waves:

1. reference data and Product;
2. Party and broker;
3. new business only;
4. selected active Policies;
5. open Billing items;
6. active Claims;
7. Commission balances;
8. historical archive where justified.

## 128. Renewal-Based Migration

Where possible, move Policies to the new platform at Renewal.

Benefits:

- natural Product Version transition;
- clean Term boundary;
- reduced historical mutation;
- simpler Billing setup;
- easier customer communication.

## 129. Migration Exit Criteria

- counts reconcile;
- amounts reconcile;
- Policy versions are valid;
- Claim Reserves match;
- open Receivables match;
- Payments and Allocations match;
- Commission balances match;
- Party references resolve;
- documents are accessible;
- Legal Holds are preserved;
- rollback is tested.

---

# Part XXV — Operational Readiness

## 130. Readiness Areas

- monitoring;
- alerting;
- logging;
- tracing;
- support access;
- runbooks;
- incident management;
- backup;
- recovery;
- capacity;
- provider support;
- security response;
- business continuity;
- data reconciliation.

## 131. Support Model

Define:

- first-line support;
- domain support;
- platform support;
- provider escalation;
- security escalation;
- business escalation;
- incident commander;
- communication.

## 132. Production Control Room

For pilot and major releases, maintain a temporary control room with:

- business;
- engineering;
- operations;
- security;
- data;
- provider support;
- decision authority.

## 133. Post-Release Review

Review:

- incidents;
- failures;
- performance;
- support tickets;
- manual work;
- reconciliation;
- security;
- user feedback;
- architecture exceptions;
- next release actions.

---

# Part XXVI — Risks and Mitigations

## 134. Delivery Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-DRM-001 | architecture is not frozen | rework and conflicting implementation | baseline and ADRs |
| INS-DRM-002 | too many contexts start together | dependency chaos | phased slices |
| INS-DRM-003 | Product Studio and runtime are coupled | production draft risk | package boundary |
| INS-DRM-004 | domain teams build provider clients | vendor coupling | Integration Hub enforcement |
| INS-DRM-005 | shared tables accelerate short-term work | long-term ownership failure | module and schema controls |
| INS-DRM-006 | Claims starts before Policy as-of inquiry | coverage errors | dependency gate |
| INS-DRM-007 | finance delivery lacks reconciliation | financial drift | mandatory financial gates |
| INS-DRM-008 | reporting starts from unstable sources | inconsistent metrics | governed source contracts |
| INS-DRM-009 | Cursor agents edit overlapping files | merge conflicts and hidden drift | branch and file ownership |
| INS-DRM-010 | security and operations are delayed | unsafe pilot | phase-integrated controls |
| INS-DRM-011 | migration begins too early | data corruption | target-first migration |
| INS-DRM-012 | first release expands beyond motor slice | missed milestones | strict pilot scope |
| INS-DRM-013 | modular monolith becomes unstructured | extraction difficulty | architecture fitness functions |
| INS-DRM-014 | premature service extraction | operational complexity | evidence-based extraction |
| INS-DRM-015 | waivers become permanent | accumulated risk | expiry and review |
| INS-DRM-016 | business acceptance occurs only at end | late discovery | increment demonstrations |

## 135. Program-Level Mitigations

- maintain one integrated dependency board;
- require contract review before coding;
- maintain architecture fitness functions;
- limit work in progress;
- demonstrate each increment;
- preserve rollback paths;
- prioritize financial and tenant controls;
- measure architecture exceptions;
- maintain explicit deferred scope.

---

# Part XXVII — Deferred Capabilities

## 136. Deferred from Initial Motor Program

- bodily injury Claims;
- complex liability;
- catastrophe management;
- reinsurance;
- profit commission;
- complex broker hierarchies;
- multiple currencies;
- multiple jurisdictions;
- complex tax;
- advanced earned-premium accounting;
- production AI decisioning;
- autonomous fraud decisions;
- broad historical migration;
- external collection agencies;
- complex salvage;
- health and life products;
- commercial package products.

## 137. Deferred Capability Admission

A deferred capability enters the roadmap only when:

- owner exists;
- architecture impact is assessed;
- dependencies are ready;
- business priority is approved;
- test and operational implications are known;
- current milestone is protected.

---

# Part XXVIII — Architecture Completion and Next Program Step

## 138. Insurance Architecture Pack Completion

Completion of this document marks the drafting completion of the Insurance Domain Architecture Pack version `1.0`.

The next program step is not immediate broad implementation.

The next step is:

1. review and freeze the Enterprise Platform Architecture;
2. review and freeze the Insurance Domain Architecture;
3. create the Cursor Implementation Control Pack;
4. create implementation epics and milestones;
5. begin Phase 0 foundations;
6. start Product Design Studio and Integration Hub under controlled parallel delivery;
7. prove the first motor vertical slice.

## 139. Cursor Implementation Control Pack

The control pack should include:

```text
AGENTS.md
architecture-rules.md
module-boundaries.md
branching-strategy.md
cursor-skills/
definition-of-ready.md
definition-of-done.md
phase-0-backlog.md
phase-1-backlog.md
contract-first-workflow.md
release-evidence-template.md
architecture-exception-template.md
```

## 140. Initial Implementation Backlog

The first backlog should contain only:

- repository and build baseline;
- tenant and identity context;
- audit and observability;
- PostgreSQL and migrations;
- Kafka and outbox;
- Temporal baseline;
- OpenAPI baseline;
- Product Studio Product Version;
- Metadata package schema;
- Integration Hub canonical operation;
- provider simulator;
- Testcontainers;
- architecture fitness checks.

---

# Part XXIX — Confirmed Decisions

## 141. Architecture and Delivery Decisions

This roadmap confirms:

1. the Insurance Domain Architecture Pack is delivered as sixteen controlled documents.
2. architecture is frozen before broad implementation.
3. Product Design Studio and Integration Hub begin in parallel.
4. Metadata Runtime follows immediately and proves immutable package execution.
5. the first business vertical slice is motor Proposal/Quote + Form + Rule/Decision + VerifyVehicle Hub simulator (**ADR-031**); production Policy issuance is later and gated.
6. Billing, Payment, and Commission follow Policy issuance (after issuance milestone is unblocked).
7. policy servicing precedes production Claims expansion.
8. Claims depends on stable Policy historical inquiry and Payment contracts.
9. Regulatory Evidence and Data Products are delivered before production expansion.
10. production starts with a controlled tenant, product, jurisdiction, channel, and volume.
11. modular monolith is acceptable when module and schema boundaries are enforced.
12. extraction is evidence-based rather than aspirational.
13. REST, OpenAPI, PostgreSQL, Kafka, outbox, Temporal, Testcontainers, and OpenTelemetry are standard foundations.
14. Product Studio drafts never influence runtime directly.
15. external providers are accessed only through Integration Hub.
16. every phase has measurable exit criteria.
17. financial and tenant controls are non-negotiable release gates.
18. Cursor agents operate through explicit branches, file ownership, rules, skills, and human review.
19. migration begins only after target capability and reconciliation are proven.
20. the next formal program artifact is the Enterprise Platform and Insurance Architecture Freeze package followed by the Cursor Implementation Control Pack.

---

# Part XXX — Review and Approval

## 142. Review Questions

1. Are the phases correctly sequenced?
2. Are Product Studio and Integration Hub parallelization rules safe?
3. Are platform foundations sufficient?
4. Is the first motor slice narrow enough?
5. Are dependencies between Policy, Finance, Claims, and Reporting correct?
6. Are phase exit criteria measurable?
7. Are Cursor and branch controls adequate?
8. Is the modular-monolith starting model governed sufficiently?
9. Are migration and pilot rules practical?
10. Are security, quality, and operations integrated early enough?
11. Are staffing and team boundaries clear?
12. Are release and rollback controls sufficient?
13. Are deferred capabilities explicit?
14. Is the next program step clear?
15. Can implementation begin without reopening major architecture questions?

## 143. Approval Criteria

This document may move from `Draft` to `Review` when:

- architecture-freeze criteria;
- governance;
- workstreams;
- dependencies;
- phase sequence;
- milestones;
- Cursor controls;
- engineering standards;
- staffing;
- environment strategy;
- release strategy;
- migration;
- operational readiness;
- risks;
- deferred scope;
- next-step plan;

are accepted.

It may move from `Review` to `Approved` when:

- Executive Sponsor approves;
- Enterprise Architect approves;
- Insurance Domain Architect approves;
- Platform Engineering Lead approves;
- Product Studio Lead approves;
- Metadata Runtime Lead approves;
- Integration Hub Lead approves;
- Insurance Product Lead approves;
- Policy, Claims, Finance, Party, Commission, and Data Owners approve;
- Security and Regulatory Leads approve;
- Quality Architect approves;
- Operations Architect approves;
- Migration Lead approves;
- Program Delivery Lead approves.

---

## 144. References

### 144.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`
- `insurance-domain/07-endorsement-renewal-and-cancellation.md`
- `insurance-domain/08-claims-architecture.md`
- `insurance-domain/09-billing-payments-and-collections.md`
- `insurance-domain/10-party-broker-and-commission.md`
- `insurance-domain/11-insurance-api-and-event-catalogue.md`
- `insurance-domain/12-insurance-integration-map.md`
- `insurance-domain/13-regulatory-security-and-audit.md`
- `insurance-domain/14-insurance-data-and-reporting.md`
- `insurance-domain/15-insurance-test-strategy.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- platform security, data, API, event, workflow, operations, and testing documents.

### 144.2 External Reference Areas

- domain-driven delivery;
- platform engineering;
- thin vertical slices;
- modular monoliths;
- contract-first development;
- continuous delivery;
- architecture fitness functions;
- Team Topologies;
- secure software delivery;
- controlled migration and production rollout.
