# Insurance Domain Vision
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-28  
Author: Enterprise Platform Architecture Team  
Document ID: INS-VSN-001  
Owner: Insurance Domain Architect  
Review Date: 2026-10-28  

---

## 1. Purpose

This document defines the vision for the insurance domain built on the Metadata-Driven Enterprise Digital Platform.

The insurance domain is the first business domain used to prove that the platform can support:

- complex product definitions;
- configurable coverage;
- effective-dated rules;
- rating and underwriting;
- proposal and quote;
- policy issuance;
- endorsement;
- renewal;
- cancellation;
- claims;
- billing;
- payments;
- collections;
- commissions;
- documents;
- notifications;
- external integrations;
- regulatory evidence;
- reporting;
- AI-assisted operations;
- long-running workflows.

The vision is intentionally domain-focused.

It does not redefine the platform kernel.

It establishes how insurance business capabilities shall use:

- Product Studio;
- Metadata Runtime;
- Runtime Providers;
- Integration Hub;
- Identity;
- Tenant Management;
- Rule Runtime;
- Decision Runtime;
- Workflow Runtime;
- Document Service;
- Notification Service;
- Reporting;
- Audit;
- AI Gateway;
- platform data, security, and observability standards.

The purpose is to prevent insurance implementation from becoming:

- a set of disconnected services;
- a workflow-owned business model;
- a rules engine used as a system of record;
- a product-definition database mixed with policy transactions;
- a billing implementation without financial control;
- a claims process without aggregate ownership;
- a configuration platform containing mutable production state;
- a collection of tenant-specific forks.

This document defines:

- insurance domain purpose;
- strategic objectives;
- business scope;
- design principles;
- domain and platform boundaries;
- capability vision;
- product and policy distinction;
- lifecycle vision;
- tenant model;
- integration vision;
- data and evidence vision;
- workflow vision;
- AI vision;
- regulatory direction;
- first production slice;
- evolution path;
- risks;
- governance;
- acceptance criteria.

---

## 2. Relationship to Other Documents

This document follows:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`

It depends on:

- Enterprise Digital Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security Architecture;
- Platform Tenancy Architecture;
- Platform Data Architecture;
- Platform API and Event Standards;
- Platform Observability and Operations;
- Platform Test Strategy.

It precedes:

1. `insurance-domain/02-capability-and-bounded-context-map.md`
2. `insurance-domain/03-canonical-insurance-model.md`
3. `insurance-domain/04-product-coverage-rating-and-underwriting.md`
4. `insurance-domain/05-proposal-and-quote-architecture.md`
5. `insurance-domain/06-policy-administration-architecture.md`
6. `insurance-domain/07-endorsement-renewal-and-cancellation.md`
7. `insurance-domain/08-claims-architecture.md`
8. `insurance-domain/09-billing-payments-and-collections.md`
9. `insurance-domain/10-party-broker-and-commission.md`
10. `insurance-domain/11-insurance-api-and-event-catalogue.md`
11. `insurance-domain/12-insurance-integration-map.md`
12. `insurance-domain/13-regulatory-security-and-audit.md`
13. `insurance-domain/14-insurance-data-and-reporting.md`
14. `insurance-domain/15-insurance-test-strategy.md`
15. `insurance-domain/16-insurance-delivery-roadmap.md`

---

## 3. Audience

Primary readers include:

- Insurance Domain Architects;
- enterprise architects;
- insurance product owners;
- underwriting leaders;
- policy administration teams;
- claims leaders;
- billing and finance teams;
- broker-channel teams;
- compliance and legal teams;
- Product Studio architects;
- Metadata Runtime architects;
- Runtime Provider owners;
- Integration Hub architects;
- backend engineers;
- workflow architects;
- data architects;
- security architects;
- operations engineers;
- quality engineers;
- program sponsors.

---

## 4. Scope

### 4.1 In Scope

- insurance domain boundaries;
- business capability vision;
- product and policy concepts;
- proposal and quote;
- rating;
- underwriting;
- policy administration;
- endorsement;
- renewal;
- cancellation;
- claims;
- billing;
- payments;
- collections;
- commissions;
- parties and intermediaries;
- documents;
- notifications;
- integrations;
- regulatory evidence;
- reporting;
- AI-assisted operations;
- implementation priorities.

### 4.2 Out of Scope

- final aggregate definitions;
- final API schemas;
- final event schemas;
- detailed state machines;
- final accounting design;
- final regulatory jurisdiction mapping;
- exact premium algorithms;
- exact claims workflow;
- exact commission formulas;
- final user-interface design;
- vendor selection;
- final production topology;
- final service-level targets.

---

## 5. Vision Statement

The insurance domain shall provide a configurable, explainable, effective-dated, tenant-aware, and operationally reliable insurance platform that allows an insurer to define products once, activate them safely, transact policies and claims through owned domain services, integrate with external ecosystems, and evolve product behavior without rebuilding the platform for every product, channel, or market.

The platform shall enable insurance organizations to:

- launch products faster;
- reuse product and coverage definitions;
- separate product configuration from policy transactions;
- preserve exact product behavior for every issued policy;
- automate rating and underwriting safely;
- support manual review where required;
- manage policy changes over time;
- process claims through governed lifecycles;
- operate billing and collections with financial integrity;
- support brokers and intermediaries;
- generate jurisdiction-correct documents;
- retain evidence for audit and regulation;
- integrate external services through governed contracts;
- use AI as an assistive capability without surrendering domain control;
- support multiple tenants and deployment models.

---

# Part I — Strategic Context

---

## 6. Why Insurance Is the First Domain

Insurance is an appropriate first domain because it requires the platform to prove nearly every major architectural capability:

- product configuration;
- effective dating;
- versioning;
- rules;
- decisions;
- workflows;
- documents;
- calculations;
- human approval;
- external integrations;
- financial processing;
- audit;
- tenant separation;
- regulatory evidence;
- historical reconstruction;
- long-running processes.

A successful insurance implementation demonstrates that the platform can support other complex domains such as:

- banking;
- healthcare;
- government;
- logistics;
- ERP;
- telecom;
- utilities;
- case management.

---

## 7. Business Problems Addressed

Traditional insurance platforms frequently suffer from:

- product logic distributed across code, spreadsheets, rules, and documents;
- long product-launch cycles;
- duplicated product implementations;
- inconsistent policy behavior by channel;
- difficult regulatory changes;
- fragile endorsement logic;
- opaque pricing;
- underwriting logic embedded in applications;
- claims workflows that own state implicitly;
- billing and policy state divergence;
- limited audit evidence;
- vendor-specific lock-in;
- tenant-specific forks;
- high cost of integration;
- difficult historical reconstruction.

The target architecture addresses these problems through:

- governed product metadata;
- immutable publication;
- effective-dated activation;
- domain-owned transactional aggregates;
- dedicated Runtime Providers;
- explicit contracts;
- event-driven integration;
- standardized audit;
- tested operational controls.

---

## 8. Strategic Objectives

The insurance architecture shall support:

1. Faster product launch.
2. Product reuse across channels and tenants.
3. Safe tenant variation.
4. Explainable rating and underwriting.
5. Consistent policy lifecycle behavior.
6. Strong claims ownership.
7. Financially controlled billing.
8. Effective regulatory change.
9. Stable external integration.
10. Operational resilience.
11. Historical traceability.
12. Incremental modernization.
13. AI-assisted productivity.
14. Multi-domain platform reuse.

---

## 9. Non-Goals

The first version shall not attempt to:

- implement every insurance line;
- create one universal model for all regulatory jurisdictions;
- replace every external core system immediately;
- implement reinsurance deeply;
- build a complete actuarial modeling suite;
- make AI autonomous for high-impact decisions;
- place all insurance behavior in metadata;
- eliminate human underwriting;
- implement all accounting functions inside Policy Administration;
- build a universal claims process for every product from day one.

---

# Part II — Insurance Architecture Principles

---

## 10. Core Principles

| Principle | Statement |
|---|---|
| Domain Services Own Business Truth | Proposal, Policy, Claim, Billing, and other aggregates remain in owning services |
| Product Definition Is Not Policy State | Product metadata describes available behavior; policies preserve issued snapshots |
| Rules Do Not Own Transactions | Rules calculate or decide; domain services validate and commit |
| Workflows Coordinate | Workflow Runtime manages durable progression but not aggregate truth |
| Effective Dating Is Mandatory | Product, policy, endorsement, rate, wording, and regulatory behavior are time-aware |
| Every Issued Policy Is Reproducible | Exact package, calculation, decision, and document evidence is retained |
| Financial State Is Explicit | Premium calculation, receivable, payment, and accounting are distinct concepts |
| Claims Are Domain-Owned | Claim state, reserves, decisions, and settlements are not hidden in workflow history |
| Tenant Variation Is Governed | Tenants use baselines, overlays, entitlements, and activation—not forks |
| Human Decisions Are First-Class | Manual underwriting, claims, and exception handling are modeled explicitly |
| Regulatory Evidence Is Built In | Reason codes, versions, approvals, and historical state are retained |
| Integration Is Mediated | External calls pass through governed Integration Hub contracts |
| AI Is Assistive by Default | AI may recommend, summarize, classify, or extract, but high-impact actions remain controlled |
| APIs and Events Are Explicit | Commands, queries, and domain events are versioned and owned |
| Failure Must Be Safe | Ambiguity, incompatible packages, invalid financial state, and missing evidence fail safely |

---

## 11. Domain Ownership Principle

Insurance business services own:

- aggregate state;
- invariants;
- persistence;
- domain commands;
- domain events;
- audit references;
- effective dates;
- concurrency;
- business reason codes.

They may call platform capabilities for:

- metadata resolution;
- rule evaluation;
- decision execution;
- workflow coordination;
- document generation;
- notifications;
- external integration;
- search;
- reporting;
- AI assistance.

They shall not delegate ownership of business truth to those capabilities.

---

## 12. Metadata Boundary

Metadata may define:

- product structures;
- coverage options;
- form layouts;
- rating tables;
- rule definitions;
- decision models;
- workflow definitions;
- mapping definitions;
- document templates;
- notification templates;
- provider configuration references;
- validation schemas.

Metadata shall not contain:

- active policy state;
- claim state;
- customer balances;
- payment records;
- reserve balances;
- settlement state;
- live broker balances;
- mutable business transactions;
- secret values.

---

# Part III — Platform and Insurance Separation

---

## 13. Platform Capabilities

The shared platform provides:

- Product Studio;
- Metadata Runtime;
- Rule Runtime;
- Decision Runtime;
- Workflow Runtime;
- Expression Runtime;
- Integration Hub;
- Document Service;
- Notification Service;
- Search;
- Audit;
- Identity;
- Tenant Management;
- Configuration;
- Reporting foundation;
- Scheduler;
- Event Bus;
- File Storage;
- AI Gateway;
- observability;
- security;
- deployment.

---

## 14. Insurance Capabilities

The insurance domain provides:

- Product and Coverage;
- Rating;
- Underwriting;
- Proposal and Quote;
- Policy Administration;
- Endorsement;
- Renewal;
- Cancellation;
- Claims;
- Billing;
- Payments and Collections;
- Commission;
- Party and Intermediary;
- Insurance Documents;
- Insurance Reporting;
- insurance-specific regulatory behavior.

---

## 15. Separation Model

```mermaid
flowchart TB
    subgraph Platform["Shared Platform"]
        Studio["Product Studio"]
        Runtime["Metadata Runtime"]
        Rules["Rule Runtime"]
        Decisions["Decision Runtime"]
        Workflow["Workflow Runtime"]
        Integration["Integration Hub"]
        Docs["Document Service"]
        Notify["Notification Service"]
        AI["AI Gateway"]
        Identity["Identity and Tenant"]
        Audit["Audit and Observability"]
    end

    subgraph Insurance["Insurance Domain"]
        Product["Product and Coverage"]
        Rating["Rating"]
        UW["Underwriting"]
        Proposal["Proposal and Quote"]
        Policy["Policy Administration"]
        Change["Endorsement Renewal Cancellation"]
        Claims["Claims"]
        Billing["Billing and Collections"]
        Party["Party Broker Commission"]
        Reporting["Insurance Reporting"]
    end

    Studio --> Runtime
    Runtime --> Rules
    Runtime --> Decisions
    Runtime --> Workflow

    Proposal --> Runtime
    Proposal --> Rating
    Proposal --> UW
    Policy --> Runtime
    Change --> Runtime
    Claims --> Runtime
    Billing --> Runtime

    Insurance --> Integration
    Insurance --> Docs
    Insurance --> Notify
    Insurance --> AI
    Insurance --> Identity
    Insurance --> Audit
```

---

# Part IV — Insurance Capability Vision

---

## 16. Product and Coverage

Product and Coverage defines what can be sold.

It should own:

- insurance product identity;
- product definition versions;
- product availability;
- coverage catalogue;
- coverage combinations;
- insured-object types;
- risk categories;
- limits;
- deductibles;
- optional benefits;
- exclusions;
- fees;
- taxes references;
- product eligibility references;
- rating-model references;
- underwriting-model references;
- document-set references.

Product Studio may author these definitions.

The Product and Coverage domain determines business meaning and governance.

---

## 17. Rating

Rating calculates price-related outputs from:

- product version;
- risk inputs;
- insured objects;
- coverage selections;
- rating factors;
- tables;
- expressions;
- rules;
- effective dates;
- jurisdiction;
- channel;
- discounts;
- loadings;
- taxes;
- fees.

Rating shall produce:

- calculation result;
- calculation components;
- applied factors;
- rule and table versions;
- reason codes;
- package evidence;
- warnings;
- referral indicators.

Rating does not create a policy or invoice.

---

## 18. Underwriting

Underwriting determines whether and under what conditions a risk may be accepted.

It should support:

- automatic acceptance;
- automatic decline;
- referral;
- manual review;
- information request;
- conditional approval;
- coverage restriction;
- pricing adjustment recommendation;
- approval authority;
- reason codes;
- decision evidence;
- escalation.

Underwriting decisions may be driven by Decision Runtime but are owned as insurance business records by the **Underwriting** bounded context. Proposal may request underwriting and apply outcomes to the proposal journey; it does not own the underwriting decision SoR. (Architecture freeze / context map alignment.)

---

## 19. Proposal and Quote

Proposal and Quote handles the pre-policy lifecycle.

It should support:

- application capture;
- party association;
- insured-object capture;
- coverage selection;
- validation;
- rating;
- underwriting;
- quote generation;
- quote validity;
- acceptance;
- rejection;
- withdrawal;
- expiration;
- conversion to policy.

Proposal is a business aggregate.

A form is only an interaction mechanism.

A workflow is only coordination.

---

## 20. Policy Administration

Policy Administration owns the legally and operationally binding insurance contract.

It should support:

- policy issuance;
- policy numbering;
- policy term;
- effective and expiry dates;
- policyholder;
- insured parties;
- insured objects;
- coverages;
- limits;
- deductibles;
- exclusions;
- premium snapshot;
- taxes and fees;
- wording references;
- documents;
- status;
- history;
- endorsements;
- renewal references;
- cancellation references.

The issued policy shall preserve the exact product and calculation evidence used at issuance.

---

## 21. Endorsement

Endorsement manages in-term changes to an active policy.

It should support:

- requested change;
- effective date;
- validation;
- rerating;
- underwriting;
- premium difference;
- tax and fee difference;
- billing adjustment;
- policy snapshot update;
- document generation;
- approval;
- reversal;
- backdated processing.

Endorsement shall not overwrite historical policy state.

---

## 22. Renewal

Renewal manages the transition from one policy term to the next.

It should support:

- renewal eligibility;
- product-version migration;
- rerating;
- underwriting;
- revised terms;
- renewal offer;
- acceptance;
- non-renewal;
- lapse;
- renewal issuance;
- new billing plan;
- documents and notifications.

Renewal creates a new term or new policy version according to the final domain model.

---

## 23. Cancellation

Cancellation should support:

- customer-requested cancellation;
- insurer-initiated cancellation;
- non-payment cancellation;
- flat cancellation;
- pro-rata cancellation;
- short-rate cancellation;
- cancellation date;
- reason;
- approval;
- refund or balance;
- document generation;
- reinstatement where permitted.

Cancellation must coordinate with Billing while preserving clear ownership.

---

## 24. Claims

Claims manages the loss lifecycle.

It should support:

- first notification of loss;
- loss event;
- claimant;
- policy and coverage verification;
- exposure;
- reserve;
- assessment;
- investigation;
- fraud referral;
- service provider assignment;
- document and evidence collection;
- payment authorization;
- settlement;
- recovery;
- subrogation;
- closure;
- reopening.

Claims must own claim truth.

Workflow Runtime may coordinate activities, but claim status and financial state remain in Claims.

---

## 25. Billing

Billing converts policy financial obligations into receivables and schedules.

It should support:

- invoice;
- installment plan;
- due dates;
- charges;
- credits;
- adjustments;
- taxes;
- fees;
- outstanding balance;
- delinquency;
- write-off;
- policy-related financial references.

Billing shall not derive its authoritative state solely from Policy status.

---

## 26. Payments and Collections

Payments and Collections should support:

- payment receipt;
- allocation;
- partial payment;
- overpayment;
- refund;
- failed payment;
- reversed payment;
- collection case;
- reminder;
- grace period;
- escalation;
- cancellation request for non-payment;
- reinstatement coordination;
- reconciliation.

A payment provider integration does not own the insurer’s receivable or allocation state.

---

## 27. Commission

Commission should support:

- broker or intermediary agreement;
- commission schedule;
- commission calculation;
- accrual;
- adjustment;
- clawback;
- statement;
- settlement;
- dispute;
- audit.

Commission shall be distinct from premium calculation and billing.

---

## 28. Party and Intermediary

Party and Intermediary should support:

- person;
- organization;
- business roles;
- policyholder;
- insured;
- claimant;
- beneficiary;
- broker;
- agent;
- adjuster;
- service provider;
- authority;
- appointment;
- delegation;
- contact channels.

Identity User remains separate from Business Person.

---

## 29. Insurance Documents

Insurance Documents should support:

- proposal summary;
- quote;
- policy schedule;
- wording;
- certificate;
- endorsement;
- renewal notice;
- cancellation notice;
- claim correspondence;
- invoice;
- payment receipt;
- commission statement.

Templates are metadata.

Generated documents are transactional records and evidence.

---

## 30. Insurance Reporting

Insurance Reporting should support:

- operational reporting;
- portfolio reporting;
- underwriting reporting;
- claims reporting;
- billing and collection reporting;
- commission reporting;
- regulatory reporting;
- financial reporting interfaces;
- audit evidence;
- product-performance analytics.

Transactional services are not the analytical warehouse.

---

# Part V — Product Definition and Policy Snapshot Vision

---

## 31. Product Definition

A Product Definition describes what may be offered.

It is:

- effective-dated;
- versioned;
- governed;
- reusable;
- configurable;
- published;
- activated;
- resolved.

It may include references to:

- forms;
- rules;
- decisions;
- rating;
- workflows;
- documents;
- notifications;
- integrations.

---

## 32. Product Definition Version

A Product Definition Version is a specific governed version of an insurance product definition.

It may change because of:

- pricing;
- coverage;
- regulation;
- wording;
- eligibility;
- underwriting;
- tax;
- channel;
- jurisdiction;
- business strategy.

It shall not mutate after publication.

---

## 33. Policy Snapshot

An issued policy must preserve a transactional snapshot of:

- product definition version;
- selected coverages;
- insured objects;
- parties;
- rating result;
- underwriting result;
- terms;
- limits;
- deductibles;
- exclusions;
- premium;
- taxes;
- fees;
- documents;
- package evidence;
- issue time;
- effective time.

The policy does not depend on re-resolving current product metadata to understand its original terms.

---

## 34. Why Snapshotting Matters

Snapshotting protects against:

- product version changes;
- rule changes;
- rating table changes;
- document template changes;
- provider upgrades;
- tenant configuration changes;
- regulatory changes;
- deleted external reference data;
- historical disputes.

---

# Part VI — Lifecycle Vision

---

## 35. Insurance Lifecycle Overview

```mermaid
flowchart LR
    Product["Product Defined"]
    Proposal["Proposal Created"]
    Rated["Rated"]
    Underwritten["Underwritten"]
    Quoted["Quote Offered"]
    Accepted["Quote Accepted"]
    Policy["Policy Issued"]
    Changed["Endorsed"]
    Renewed["Renewed"]
    Cancelled["Cancelled"]
    Claim["Claim Registered"]
    Settled["Claim Settled"]

    Product --> Proposal
    Proposal --> Rated
    Rated --> Underwritten
    Underwritten --> Quoted
    Quoted --> Accepted
    Accepted --> Policy
    Policy --> Changed
    Changed --> Policy
    Policy --> Renewed
    Policy --> Cancelled
    Policy --> Claim
    Claim --> Settled
```

---

## 36. Lifecycle Ownership

- Product lifecycle belongs to Product and Coverage.
- Proposal lifecycle belongs to Proposal and Quote.
- Underwriting decision lifecycle belongs to **Underwriting** (Underwriting owns UW decisions; Proposal requests and consumes outcomes).
- Policy lifecycle belongs to Policy Administration.
- Endorsement lifecycle belongs to Endorsement.
- Renewal lifecycle belongs to Renewal.
- Cancellation lifecycle belongs to **Cancellation** (Cancellation context owns cancellation cases; Policy Administration applies resulting Policy status).
- Claim lifecycle belongs to Claims.
- Invoice lifecycle belongs to Billing.
- Payment lifecycle belongs to Payments.
- Collection lifecycle belongs to Collections.
- Commission lifecycle belongs to Commission.

Workflow definitions coordinate these lifecycles but do not replace them.

Lifecycle ownership above is frozen to the capability and bounded-context map (architecture-freeze cross-pack remediation).

---

## 37. Effective Dating

Effective dating applies to:

- product versions;
- rate tables;
- rules;
- underwriting models;
- document wording;
- taxes;
- fees;
- policy terms;
- endorsements;
- renewals;
- cancellations;
- broker agreements;
- commissions;
- regulatory behavior.

The architecture shall distinguish:

- transaction time;
- business effective time;
- issue time;
- processing time;
- accounting time where relevant.

---

# Part VII — Tenant and Deployment Vision

---

## 38. Tenant Types

Potential tenant models include:

- insurer tenant;
- insurance-group tenant;
- managing general agent;
- broker tenant;
- delegated authority tenant;
- regional tenant;
- dedicated regulatory deployment.

The authoritative tenant model belongs to Tenant Management.

---

## 39. Tenant Variation

Tenant variation should use:

- baseline product definitions;
- tenant product versions;
- approved overlays;
- tenant entitlements;
- activation;
- provider configuration;
- document branding;
- integration configuration;
- jurisdiction configuration.

Tenant variation should not use:

- code forks;
- copied services;
- unmanaged database changes;
- hidden runtime flags;
- tenant-specific secrets inside packages.

---

## 40. Broker and Channel Variation

Channel-specific behavior may affect:

- form;
- validation;
- commission;
- document;
- notification;
- workflow;
- integration;
- eligibility;
- rating where legally permitted.

Channel variation shall be explicit and auditable.

---

# Part VIII — Integration Vision

---

## 41. Integration Principles

Insurance integrations shall:

- use Integration Hub;
- use canonical operations;
- use governed connector configuration;
- reference secrets securely;
- be idempotent where possible;
- record external correlation;
- normalize errors;
- enforce timeouts;
- support retries safely;
- preserve audit evidence;
- avoid direct provider-specific logic in domain services.

---

## 42. Integration Categories

Potential integrations include:

- identity verification;
- payment providers;
- banking;
- broker portals;
- aggregators;
- vehicle data;
- property data;
- credit data;
- sanctions checks;
- address validation;
- geospatial data;
- repair networks;
- medical providers;
- fraud systems;
- digital signatures;
- tax services;
- document delivery;
- regulatory reporting;
- accounting and ERP.

---

## 43. Canonical Operations

Examples:

```text
VerifyIdentity
RetrieveVehicleData
RetrievePropertyData
CheckSanctions
SubmitPayment
QueryPaymentStatus
SendDocumentForSignature
RetrieveSignedDocument
CreateRepairAssignment
SubmitRegulatoryReport
PostAccountingBatch
```

Canonical operations remain stable even when connector vendors change.

---

# Part IX — Workflow Vision

---

## 44. Workflow Responsibilities

Workflow Runtime may coordinate:

- proposal completion;
- underwriting review;
- policy issuance;
- endorsement processing;
- renewal preparation;
- cancellation approval;
- claims investigation;
- repair assignment;
- document collection;
- payment authorization;
- collections escalation.

---

## 45. Workflow Boundaries

Workflow Runtime shall not own:

- proposal truth;
- policy truth;
- claim truth;
- invoice balance;
- payment allocation;
- reserve balance;
- commission balance.

Workflow state describes progress.

Domain state describes business truth.

---

## 46. Human Tasks

Human tasks may include:

- underwriting review;
- policy exception approval;
- claims assessment;
- fraud review;
- reserve approval;
- payment approval;
- cancellation approval;
- complaint handling.

Human-task completion must call the owning domain command.

---

# Part X — AI Vision

---

## 47. AI Use Cases

Potential assistive use cases:

- application data extraction;
- document classification;
- underwriting summary;
- claims summary;
- fraud signal enrichment;
- policy comparison;
- customer communication drafting;
- broker support;
- knowledge retrieval;
- operational anomaly detection;
- model monitoring.

---

## 48. AI Restrictions

AI shall not autonomously:

- bind high-risk coverage;
- decline regulated applicants without governed decision evidence;
- alter issued policy state;
- approve high-value claims;
- release payments;
- change reserves;
- cancel policies;
- modify ledger balances;
- bypass human authority;
- invoke arbitrary tools.

---

## 49. AI Evidence

AI-assisted actions should record:

- model;
- model version;
- prompt package;
- input classification;
- tool use;
- output;
- confidence;
- human review;
- accepted or rejected recommendation;
- correlation;
- time.

---

# Part XI — Security, Privacy, and Regulatory Vision

---

## 50. Security Priorities

Insurance security shall emphasize:

- tenant isolation;
- party data protection;
- claims confidentiality;
- financial integrity;
- broker delegation;
- support access;
- document protection;
- external integration security;
- package integrity;
- audit.

---

## 51. Privacy

The architecture shall support:

- data minimization;
- purpose limitation;
- consent;
- retention;
- access control;
- correction;
- deletion where legally allowed;
- masking;
- non-production sanitization;
- jurisdictional restrictions.

---

## 52. Regulatory Evidence

The platform should preserve evidence for:

- pricing;
- underwriting;
- approval;
- policy issuance;
- wording;
- endorsement;
- cancellation;
- claims decisions;
- reserves;
- settlements;
- complaints;
- payments;
- commissions;
- AI assistance.

---

## 53. Explainability

Explainability shall use:

- reason codes;
- calculation components;
- applied rules;
- decision paths;
- model version;
- policy version;
- package hash;
- approval evidence;
- human notes where appropriate.

---

# Part XII — Data and Reporting Vision

---

## 54. Transactional Data

Transactional services own:

- proposals;
- quotes;
- policies;
- endorsements;
- renewals;
- cancellations;
- claims;
- reserves;
- invoices;
- payments;
- collections;
- commissions.

---

## 55. Reference and Metadata Data

Product Studio and shared reference-data capabilities own:

- product definitions;
- coverage catalogue;
- rules;
- rating tables;
- document templates;
- workflow definitions;
- mappings;
- reference classifications.

---

## 56. Analytical Data

The enterprise data platform or reporting domain should receive governed events and extracts for:

- portfolio analytics;
- loss analysis;
- pricing analysis;
- claims analytics;
- collection analytics;
- regulatory reporting;
- model monitoring;
- product performance.

---

## 57. Evidence Model

Important transactions shall persist:

- package ID;
- package hash;
- activation ID;
- provider version;
- rule or decision evidence;
- calculation result;
- human approval;
- correlation;
- event IDs;
- generated document IDs.

---

# Part XIII — First Production Slice

---

## 58. Pilot Objective

The first insurance slice should prove the platform architecture with controlled business risk.

---

## 59. Recommended Pilot

Recommended pilot (canonical first vertical — **ADR-031**):

> Motor insurance **Proposal/Quote** for one tenant, one broker channel, one locale, and one product version, with **Form** + **Rule/Decision** providers and **VerifyVehicle** via **Hub simulator**.

The pilot should include:

- Product Studio product version;
- one proposal form (Form provider);
- Rule/Decision provider evaluation for eligibility / simple UW outcome;
- quote generation;
- package publication;
- Metadata Runtime registration;
- activation;
- Form Runtime rendering;
- Proposal aggregate;
- **VerifyVehicle** through Integration Hub **simulator** (not a real vehicle provider);
- full observability;
- rollback package.

---

## 60. Pilot Exclusions

The first pilot / first vertical (**ADR-031**) shall **explicitly exclude**:

- production **Policy issuance**;
- **Billing**, **Payment**, and **Claims** production paths;
- **real** external connectors (simulator-only for VerifyVehicle);
- production claims;
- broad billing;
- complex collections;
- reinsurance;
- high-risk automated underwriting;
- multi-country regulation;
- advanced tenant overlays;
- many brokers;
- many payment providers;
- complex endorsements;
- autonomous AI.

---

## 61. Pilot Success Criteria

- product version publishes successfully;
- package verifies;
- activation resolves deterministically;
- form renders;
- proposal persists;
- Rule/Decision evaluation has reason codes;
- quote can be generated/offered on the proposal path;
- VerifyVehicle simulator path completes via Hub;
- tenant isolation passes;
- observability is complete;
- rollback works;
- Product Studio outage does not stop existing quote flow;
- business owner accepts the outcome;
- success does **not** require production Policy issuance, Billing, Payment, Claims, or real connectors (ADR-031).

---

# Part XIV — Evolution Roadmap Vision

---

## 62. Evolution Stages

### Stage 1 — Proposal and Quote (first vertical / ADR-031)

- product definition;
- form;
- rule/decision;
- VerifyVehicle Hub simulator;
- quote path (no production Policy issuance).

### Stage 2 — Policy Issuance (later milestone; after freeze sign-off and Priority gates)

- policy aggregate;
- issuance;
- numbering;
- snapshot;
- documents;
- notifications.

### Stage 3 — Billing

- invoice;
- installment;
- payment;
- allocation;
- reconciliation.

### Stage 4 — Policy Change

- endorsement;
- renewal;
- cancellation;
- reinstatement.

### Stage 5 — Claims

- first notification;
- coverage verification;
- reserve;
- assessment;
- settlement.

### Stage 6 — Broker and Commission

- intermediary;
- delegation;
- commission;
- statement.

### Stage 7 — Advanced Analytics and AI

- fraud assistance;
- underwriting assistance;
- claims assistance;
- model monitoring;
- operational intelligence.

---

## 63. Multi-Line Expansion

Potential sequence:

1. Motor;
2. Property;
3. Travel;
4. Small commercial;
5. Health-related administration where permitted;
6. complex commercial products.

Each new line requires:

- capability gap analysis;
- product-model review;
- integration review;
- regulatory review;
- provider compatibility;
- pilot.

---

# Part XV — Risks and Trade-Offs

---

## 64. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-VSN-001 | Product metadata becomes policy state | Historical and legal inconsistency | Policy snapshots and domain ownership |
| INS-VSN-002 | Rules own business decisions without evidence | Audit failure | Domain decision records and reason codes |
| INS-VSN-003 | Workflow owns lifecycle state | Hidden business truth | Aggregate state machines |
| INS-VSN-004 | Billing and policy diverge | Financial and customer impact | Explicit ownership and events |
| INS-VSN-005 | Tenant variation becomes code forks | High maintenance cost | Baselines, overlays, activation |
| INS-VSN-006 | AI makes uncontrolled decisions | Regulatory and financial risk | Tool allowlists and human approval |
| INS-VSN-007 | Claims architecture is delayed | Inconsistent later integration | Dedicated claims pack before implementation |
| INS-VSN-008 | Product model is over-generalized | Weak domain semantics | Insurance canonical model |
| INS-VSN-009 | Financial values are treated as one concept | Accounting errors | Premium, receivable, payment, ledger separation |
| INS-VSN-010 | Pilot scope is too broad | Delayed proof and unstable rollout | Narrow proposal-and-quote pilot |
| INS-VSN-011 | External connectors leak into domain code | Vendor lock-in | Integration Hub canonical operations |
| INS-VSN-012 | Historical evidence is incomplete | Dispute and audit failure | Package and transaction evidence |

---

## 65. Trade-Offs

### 65.1 Configuration versus Code

Metadata improves speed and reuse.

Core invariants, financial controls, and transactional ownership remain in code.

### 65.2 Shared Platform versus Domain Autonomy

Shared platform reduces duplication.

Insurance services retain domain-specific semantics and cannot be reduced to generic workflows.

### 65.3 Automation versus Human Review

Automation improves efficiency.

Human review remains first-class for high-risk exceptions.

### 65.4 Product Reuse versus Tenant Variation

Shared baselines improve maintenance.

Tenant variation requires governed overlays and entitlements.

### 65.5 Historical Reproducibility versus Storage Cost

Snapshot and evidence retention increase storage.

They are necessary for legal, operational, and audit reliability.

---

# Part XVI — Confirmed Decisions

---

## 66. Vision Decisions

This document confirms:

1. Insurance is the first proving domain for the enterprise platform.
2. Product definitions are separate from policy transactions.
3. Issued policies retain immutable business snapshots and package evidence.
4. Domain services own insurance aggregates and invariants.
5. Workflows coordinate but do not own business truth.
6. Rules and decisions calculate or recommend but do not commit domain state.
7. Rating, underwriting, policy, claims, billing, payments, and commissions are distinct capabilities.
8. Financial concepts are modeled separately.
9. Tenant variation uses governed metadata and activation rather than code forks.
10. External interactions use Integration Hub.
11. AI is assistive by default and controlled for high-impact use.
12. Regulatory evidence is built into business transactions.
13. The first pilot / first vertical is Motor Proposal/Quote + Form + Rule/Decision + VerifyVehicle Hub simulator (**ADR-031**); production Policy issuance is a later milestone.
14. Claims and billing require dedicated architecture before broad coding.
15. The next document is the capability and bounded-context map.

---

# Part XVII — Review and Approval

---

## 67. Review Questions

1. Does the vision reflect the intended insurance platform?
2. Are platform and insurance boundaries clear?
3. Is product definition sufficiently separated from policy state?
4. Are rating and underwriting distinct?
5. Are proposal and policy responsibilities clear?
6. Are endorsement, renewal, and cancellation first-class?
7. Is Claims correctly treated as a domain owner?
8. Are billing, payment, and commission sufficiently separated?
9. Is the tenant model direction appropriate?
10. Is the integration vision correct?
11. Is workflow ownership constrained correctly?
12. Are AI restrictions appropriate?
13. Is regulatory evidence sufficiently emphasized?
14. Is the pilot scope appropriately narrow?
15. Is the evolution sequence practical?

---

## 68. Approval Criteria

This document may move from `Draft` to `Review` when:

- scope;
- vision;
- principles;
- platform boundaries;
- capability vision;
- product and policy distinction;
- lifecycle direction;
- tenancy;
- integration;
- workflow;
- AI;
- regulatory direction;
- data direction;
- pilot;
- evolution path;

are accepted.

This document may move from `Review` to `Approved` when:

- Insurance Domain Architect approves;
- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Metadata Runtime Architect approves;
- Integration Hub Architect approves;
- Security Architect approves;
- Data Architect approves;
- Underwriting Product Owner approves;
- Policy Administration Product Owner approves;
- Claims Product Owner approves;
- Billing Product Owner approves;
- Program Delivery Lead approves.

---

## 69. References

### 69.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- Enterprise Digital Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 69.2 External Reference Areas

- insurance product architecture;
- policy administration patterns;
- claims management patterns;
- billing and receivables architecture;
- effective-dating patterns;
- event-driven domain design;
- regulatory evidence practices;
- actuarial and underwriting governance.
