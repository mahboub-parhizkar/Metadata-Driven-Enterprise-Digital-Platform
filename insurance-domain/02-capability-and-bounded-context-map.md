# Insurance Capability and Bounded Context Map
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-28  
Author: Enterprise Platform Architecture Team  
Document ID: INS-BCM-002  
Owner: Insurance Domain Architect  
Review Date: 2026-10-28  

---

## 1. Purpose

This document defines the capability map and bounded-context architecture for the insurance domain implemented on the Metadata-Driven Enterprise Digital Platform.

Its purpose is to ensure that insurance implementation is divided according to business ownership rather than:

- user-interface screens;
- workflow steps;
- vendor modules;
- database tables;
- technical layers;
- organizational reporting lines;
- temporary project structures.

The document establishes:

- the insurance capability hierarchy;
- bounded contexts;
- systems of record;
- aggregate ownership;
- data ownership;
- command ownership;
- event ownership;
- workflow boundaries;
- platform dependencies;
- external integration boundaries;
- context relationships;
- anti-corruption layers;
- implementation sequencing;
- capability admission rules;
- areas intentionally deferred.

The map shall prevent common architecture failures such as:

- Policy Administration owning product design;
- Workflow Runtime owning policy or claim state;
- Billing inferring truth from workflow history;
- Rating mutating proposal state;
- Product Studio storing issued-policy state;
- Claims using policy metadata as a substitute for policy snapshots;
- external connector payloads leaking into domain models;
- one shared insurance database becoming the integration mechanism;
- broker and customer identity being confused with platform user identity;
- financial values being represented as one undifferentiated premium field.

This document is domain-neutral across insurance lines wherever possible, but the first implementation target is motor insurance.

---

## 2. Relationship to Other Documents

This document follows:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`

It precedes:

1. `insurance-domain/03-canonical-insurance-model.md`
2. `insurance-domain/04-product-coverage-rating-and-underwriting.md`
3. `insurance-domain/05-proposal-and-quote-architecture.md`
4. `insurance-domain/06-policy-administration-architecture.md`
5. `insurance-domain/07-endorsement-renewal-and-cancellation.md`
6. `insurance-domain/08-claims-architecture.md`
7. `insurance-domain/09-billing-payments-and-collections.md`
8. `insurance-domain/10-party-broker-and-commission.md`
9. `insurance-domain/11-insurance-api-and-event-catalogue.md`
10. `insurance-domain/12-insurance-integration-map.md`
11. `insurance-domain/13-regulatory-security-and-audit.md`
12. `insurance-domain/14-insurance-data-and-reporting.md`
13. `insurance-domain/15-insurance-test-strategy.md`
14. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on the shared platform architecture for:

- Product Studio;
- Metadata Runtime;
- Runtime Providers;
- Integration Hub;
- Identity;
- Tenant Management;
- Audit;
- Workflow Runtime;
- Rule Runtime;
- Decision Runtime;
- Document Service;
- Notification Service;
- Search;
- Reporting;
- Scheduler;
- Event Bus;
- File Storage;
- AI Gateway;
- observability;
- deployment;
- testing.

---

## 3. Audience

Primary readers include:

- Insurance Domain Architects;
- enterprise architects;
- domain product owners;
- backend engineers;
- workflow architects;
- API architects;
- data architects;
- integration architects;
- security architects;
- operations engineers;
- quality engineers;
- program managers;
- implementation teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- capability hierarchy;
- bounded contexts;
- context responsibilities;
- aggregate ownership direction;
- system-of-record decisions;
- context relationships;
- dependencies;
- integration style;
- platform usage;
- anti-corruption layers;
- implementation priorities;
- deferred contexts;
- ownership rules;
- architecture fitness functions.

### 4.2 Out of Scope

- final aggregate schemas;
- final API payloads;
- final event schemas;
- final state machines;
- final database design;
- final service topology;
- final team structure;
- final deployment topology;
- final regulatory controls;
- final accounting model.

---

## 5. Mapping Principles

The bounded-context map follows these principles:

1. Each context has one primary business purpose.
2. Each business fact has one authoritative owner.
3. Domain services own business state and invariants.
4. Platform services provide reusable technical capabilities.
5. Contexts communicate through explicit REST commands, queries, and events.
6. Shared databases are prohibited across contexts.
7. Workflow Runtime coordinates but does not own domain truth.
8. Rules and decisions evaluate but do not commit domain state.
9. Financial state is separated from product, policy, and workflow state.
10. External vendor models are translated at integration boundaries.
11. Tenant scope is explicit in every context.
12. Historical state is preserved through snapshots, versions, and events.
13. Context boundaries may begin as modules and later become services.
14. Service extraction requires measured need and an architecture decision.
15. Insurance-line variation should extend contexts, not duplicate them.

---

# Part I — Capability Hierarchy

---

## 6. Insurance Capability Levels

The insurance capability model uses four levels:

- Level 0 — Insurance Domain;
- Level 1 — Major Business Capability;
- Level 2 — Business Sub-Capability;
- Level 3 — Operational Function.

---

## 7. Level 1 Capability Map

```mermaid
flowchart TB
    Insurance["Insurance Domain"]

    Product["Product and Coverage"]
    Rating["Rating"]
    UW["Underwriting"]
    Proposal["Proposal and Quote"]
    Policy["Policy Administration"]
    Change["Policy Change"]
    Claims["Claims"]
    Billing["Billing and Collections"]
    Payments["Payments"]
    Commission["Commission"]
    Party["Party and Intermediary"]
    Docs["Insurance Documents"]
    Reporting["Insurance Reporting"]
    Compliance["Regulatory and Compliance"]
    Reinsurance["Reinsurance"]

    Insurance --> Product
    Insurance --> Rating
    Insurance --> UW
    Insurance --> Proposal
    Insurance --> Policy
    Insurance --> Change
    Insurance --> Claims
    Insurance --> Billing
    Insurance --> Payments
    Insurance --> Commission
    Insurance --> Party
    Insurance --> Docs
    Insurance --> Reporting
    Insurance --> Compliance
    Insurance --> Reinsurance
```

---

## 8. Capability Classification

Capabilities are classified as:

### Core Differentiating Capabilities

- Product and Coverage;
- Rating;
- Underwriting;
- Proposal and Quote;
- Policy Administration;
- Claims.

### Supporting Insurance Capabilities

- Policy Change;
- Billing and Collections;
- Payments;
- Commission;
- Party and Intermediary;
- Insurance Documents;
- Insurance Reporting;
- Regulatory and Compliance.

### Deferred or Optional Capabilities

- Reinsurance;
- catastrophe management;
- advanced actuarial modeling;
- specialized health adjudication;
- complex commercial-program management.

---

## 9. Product and Coverage Capability

Level 2 capabilities:

- Product Definition;
- Product Versioning;
- Coverage Catalogue;
- Coverage Composition;
- Insured Object Model;
- Risk Classification;
- Limits and Deductibles;
- Exclusions and Conditions;
- Product Availability;
- Product Governance;
- Product Publication;
- Product Migration.

Level 3 functions include:

- create product;
- create product version;
- define coverage;
- define risk object;
- define mandatory coverage;
- define optional coverage;
- define coverage dependencies;
- approve product version;
- publish product package;
- deprecate product version.

---

## 10. Rating Capability

Level 2 capabilities:

- Rating Inputs;
- Rating Factors;
- Rating Tables;
- Base Premium;
- Discounts;
- Loadings;
- Taxes;
- Fees;
- Minimum Premium;
- Premium Breakdown;
- Calculation Evidence;
- Rerating;
- Rating Simulation.

Level 3 functions include:

- validate rating input;
- resolve rating package;
- calculate premium;
- explain factor;
- compare scenarios;
- rerate endorsement;
- rerate renewal;
- generate calculation evidence.

---

## 11. Underwriting Capability

Level 2 capabilities:

- Eligibility;
- Risk Appetite;
- Automated Decision;
- Referral;
- Manual Review;
- Authority Management;
- Conditional Approval;
- Decline;
- Exception Handling;
- Underwriting Evidence;
- Review Queue;
- Escalation.

Level 3 functions include:

- evaluate eligibility;
- create referral;
- request information;
- assign reviewer;
- approve;
- conditionally approve;
- decline;
- escalate;
- record reason;
- expire decision.

---

## 12. Proposal and Quote Capability

Level 2 capabilities:

- Application Capture;
- Applicant and Party Association;
- Insured Object Capture;
- Coverage Selection;
- Validation;
- Rating Request;
- Underwriting Request;
- Quote Creation;
- Quote Versioning;
- Quote Validity;
- Acceptance;
- Withdrawal;
- Expiration;
- Policy Conversion.

---

## 13. Policy Administration Capability

Level 2 capabilities:

- Policy Issuance;
- Policy Numbering;
- Policy Term;
- Policy Snapshot;
- Coverage Administration;
- Insured Object Administration;
- Party Roles;
- Policy Status;
- Policy History;
- Evidence;
- Policy Documents;
- Policy Search;
- Policy Inquiry.

---

## 14. Policy Change Capability

Policy Change contains three major sub-capabilities:

### Endorsement

- change request;
- effective date;
- rerating;
- underwriting;
- premium adjustment;
- policy version;
- documents;
- reversal.

### Renewal

- renewal eligibility;
- product migration;
- rerating;
- underwriting;
- renewal offer;
- acceptance;
- renewal issuance;
- non-renewal.

### Cancellation and Reinstatement

- cancellation request;
- cancellation reason;
- premium refund or balance;
- non-payment cancellation;
- approval;
- notice;
- reinstatement;
- lapse;
- voidance.

---

## 15. Claims Capability

Level 2 capabilities:

- First Notification of Loss;
- Claim Registration;
- Coverage Verification;
- Claimant Management;
- Exposure Management;
- Reserve Management;
- Assessment;
- Investigation;
- Fraud Referral;
- Service Provider Assignment;
- Document and Evidence Collection;
- Payment Authorization;
- Settlement;
- Recovery;
- Subrogation;
- Closure;
- Reopening;
- Claim Reporting.

---

## 16. Billing and Collections Capability

Level 2 capabilities:

- Billing Plan;
- Invoice;
- Installment Schedule;
- Receivable;
- Charge;
- Credit;
- Adjustment;
- Delinquency;
- Grace Period;
- Collection Case;
- Write-Off;
- Refund Obligation;
- Billing Reconciliation;
- Policy Financial Status.

---

## 17. Payments Capability

Level 2 capabilities:

- Payment Initiation;
- Payment Receipt;
- Payment Confirmation;
- Payment Allocation;
- Partial Payment;
- Overpayment;
- Failed Payment;
- Reversal;
- Refund Execution;
- Payment Reconciliation;
- Payment Provider Integration.

---

## 18. Commission Capability

Level 2 capabilities:

- Commission Agreement;
- Commission Schedule;
- Commission Calculation;
- Accrual;
- Adjustment;
- Clawback;
- Statement;
- Settlement;
- Dispute;
- Commission Reporting.

---

## 19. Party and Intermediary Capability

Level 2 capabilities:

- Person;
- Organization;
- Contact Point;
- Address;
- Business Role;
- Customer;
- Policyholder;
- Insured;
- Claimant;
- Beneficiary;
- Broker;
- Agent;
- Adjuster;
- Service Provider;
- Appointment;
- Authority;
- Delegation;
- Relationship;
- Consent.

---

## 20. Insurance Documents Capability

Level 2 capabilities:

- Document Requirement;
- Document Assembly;
- Document Generation;
- Wording Selection;
- Signature;
- Delivery;
- Receipt;
- Archival;
- Document Evidence;
- Jurisdiction-Specific Documents.

---

## 21. Insurance Reporting Capability

Level 2 capabilities:

- Operational Reporting;
- Portfolio Reporting;
- Underwriting Reporting;
- Policy Reporting;
- Claims Reporting;
- Billing Reporting;
- Collection Reporting;
- Commission Reporting;
- Regulatory Reporting;
- Financial Reporting Interface;
- Product Analytics;
- AI Model Monitoring.

---

## 22. Regulatory and Compliance Capability

Level 2 capabilities:

- Product Approval;
- Pricing Evidence;
- Underwriting Evidence;
- Document Compliance;
- Data Retention;
- Consent;
- Complaint Evidence;
- Regulatory Submission;
- Sanctions and Screening Policy;
- AI Governance;
- Audit;
- Jurisdiction Policy.

---

# Part II — Bounded Context Map

---

## 23. Recommended Bounded Contexts

The target insurance architecture contains these bounded contexts:

1. Product and Coverage Context;
2. Rating Context;
3. Underwriting Context;
4. Proposal and Quote Context;
5. Policy Administration Context;
6. Endorsement Context;
7. Renewal Context;
8. Cancellation and Reinstatement Context;
9. Claims Context;
10. Billing Context;
11. Payment Context;
12. Collections Context;
13. Commission Context;
14. Party and Intermediary Context;
15. Insurance Document Context;
16. Insurance Reporting Context;
17. Regulatory Evidence Context;
18. Reinsurance Context — deferred.

---

## 24. Context Landscape

```mermaid
flowchart LR
    Product["Product and Coverage"]
    Rating["Rating"]
    UW["Underwriting"]
    Proposal["Proposal and Quote"]
    Policy["Policy Administration"]
    Endorsement["Endorsement"]
    Renewal["Renewal"]
    Cancellation["Cancellation and Reinstatement"]
    Claims["Claims"]
    Billing["Billing"]
    Payment["Payment"]
    Collections["Collections"]
    Commission["Commission"]
    Party["Party and Intermediary"]
    Documents["Insurance Documents"]
    Reporting["Insurance Reporting"]
    Regulatory["Regulatory Evidence"]

    Product --> Rating
    Product --> UW
    Product --> Proposal
    Rating --> Proposal
    UW --> Proposal
    Proposal --> Policy
    Policy --> Endorsement
    Policy --> Renewal
    Policy --> Cancellation
    Policy --> Claims
    Policy --> Billing
    Billing --> Payment
    Billing --> Collections
    Policy --> Commission
    Payment --> Commission

    Party --> Proposal
    Party --> Policy
    Party --> Claims
    Party --> Commission

    Product --> Documents
    Proposal --> Documents
    Policy --> Documents
    Claims --> Documents
    Billing --> Documents

    Product --> Regulatory
    Rating --> Regulatory
    UW --> Regulatory
    Policy --> Regulatory
    Claims --> Regulatory
    Billing --> Regulatory

    Proposal --> Reporting
    Policy --> Reporting
    Claims --> Reporting
    Billing --> Reporting
    Commission --> Reporting
```

---

# Part III — Bounded Context Definitions

---

## 25. Product and Coverage Context

### Purpose

Own the business meaning of insurance products and coverage structures.

### Owns

- Product;
- Product Definition Version;
- Coverage Definition;
- Coverage Option;
- Insured Object Type;
- Risk Category;
- Limit Definition;
- Deductible Definition;
- Exclusion Definition;
- Product Availability;
- Product Governance Status;
- Product Migration Rule references.

### Does Not Own

- proposals;
- quotes;
- issued policies;
- rating calculations;
- underwriting decisions;
- invoices;
- claims;
- payments.

### Platform Dependencies

- Product Studio;
- Metadata Runtime;
- Rule Runtime;
- Decision Runtime;
- Document Service;
- Audit;
- Tenant Management.

### Key Outputs

- published product package;
- product availability;
- product version;
- coverage catalogue;
- migration guidance;
- product lifecycle events.

---

## 26. Rating Context

### Purpose

Calculate explainable monetary outputs for proposal, endorsement, and renewal scenarios.

### Owns

- Rating Request;
- Rating Result;
- Rating Component;
- Applied Factor;
- Discount Result;
- Loading Result;
- Tax Result;
- Fee Result;
- Rating Evidence;
- Rating Simulation.

### Does Not Own

- product definitions;
- proposal lifecycle;
- policy issuance;
- invoice;
- receivable;
- payment;
- accounting entry.

### Inputs

- product version;
- selected coverage;
- risk inputs;
- insured objects;
- jurisdiction;
- channel;
- effective date;
- tenant;
- rating package.

### Outputs

- total premium;
- premium breakdown;
- reason codes;
- warnings;
- referral indicators;
- evidence.

### Important Boundary

A Rating Result is a calculation record, not a billing obligation.

---

## 27. Underwriting Context

### Purpose

Own underwriting decisions, referrals, authorities, and evidence.

### Owns

- Underwriting Case;
- Referral;
- Underwriting Decision;
- Condition;
- Authority Level;
- Approval;
- Decline;
- Information Request;
- Underwriting Note;
- Decision Evidence.

### Does Not Own

- proposal application data;
- product definition;
- policy issuance;
- billing;
- claim adjudication.

### Relationships

- receives evaluated risk context from Proposal;
- uses Decision Runtime;
- may request Rating rerun;
- returns decision to Proposal or Renewal;
- preserves manual and automated evidence.

---

## 28. Proposal and Quote Context

### Purpose

Own the pre-contract insurance application and quote lifecycle.

### Owns

- Proposal;
- Proposal Version;
- Application Data Snapshot;
- Coverage Selection;
- Applicant Role;
- Proposal Validation State;
- Quote;
- Quote Version;
- Quote Validity;
- Acceptance Record;
- Conversion Reference.

### Does Not Own

- product definition;
- rating algorithms;
- underwriting authority;
- policy state;
- invoice;
- payment.

### Responsibilities

- collect application data;
- validate completeness;
- request rating;
- request underwriting;
- create quote;
- handle acceptance;
- convert accepted quote into policy command.

---

## 29. Policy Administration Context

### Purpose

Own issued insurance contracts and policy lifecycle truth.

### Owns

- Policy;
- Policy Term;
- Policy Version;
- Policy Snapshot;
- Policyholder Role;
- Insured Party Role;
- Insured Object Snapshot;
- Coverage Snapshot;
- Premium Snapshot;
- Policy Status;
- Policy Number;
- Policy Evidence.

### Does Not Own

- product authoring;
- active rating rules;
- invoice balance;
- payment allocation;
- claim reserve;
- workflow execution history.

### Responsibilities

- issue policy;
- preserve issued snapshot;
- answer policy inquiry;
- enforce policy invariants;
- receive policy-change results;
- publish policy events;
- preserve exact package evidence.

---

## 30. Endorsement Context

### Purpose

Own requested and approved in-term policy changes.

### Owns

- Endorsement Request;
- Endorsement Case;
- Proposed Policy Change;
- Endorsement Effective Date;
- Endorsement Rating Result Reference;
- Endorsement Underwriting Reference;
- Premium Difference;
- Endorsement Approval;
- Endorsement Completion Record;
- Endorsement Reversal.

### Does Not Own

- active policy root;
- billing receivable;
- rating algorithm;
- underwriting authority.

### Completion

A completed Endorsement sends an authenticated command to Policy Administration to create a new policy version.

---

## 31. Renewal Context

### Purpose

Own renewal evaluation and offer lifecycle.

### Owns

- Renewal Case;
- Renewal Eligibility;
- Renewal Product Selection;
- Renewal Rating Reference;
- Renewal Underwriting Reference;
- Renewal Offer;
- Renewal Acceptance;
- Non-Renewal Decision;
- Renewal Expiration.

### Does Not Own

- current policy term;
- new policy-term persistence;
- invoice;
- payment.

### Completion

An accepted renewal instructs Policy Administration to create the next term and Billing to create the new financial schedule.

---

## 32. Cancellation and Reinstatement Context

### Purpose

Own cancellation requests, decisions, notices, and reinstatement processes.

### Owns

- Cancellation Request;
- Cancellation Case;
- Cancellation Reason;
- Cancellation Method;
- Cancellation Effective Date;
- Refund Estimate Reference;
- Cancellation Approval;
- Cancellation Notice;
- Reinstatement Request;
- Reinstatement Decision.

### Does Not Own

- policy aggregate;
- receivable;
- refund payment;
- collection case.

### Coordination

- Policy Administration changes contract status;
- Billing calculates balance or refund obligation;
- Payment executes refund;
- Collections may initiate non-payment cancellation.

---

## 33. Claims Context

### Purpose

Own claim registration, assessment, financial exposure, settlement, and closure.

### Owns

- Claim;
- Loss Event;
- Claimant Role;
- Claim Exposure;
- Coverage Assessment;
- Reserve;
- Claim Assessment;
- Investigation;
- Fraud Referral Reference;
- Service Assignment;
- Claim Payment Authorization;
- Settlement;
- Recovery;
- Subrogation;
- Claim Closure;
- Reopening.

### Does Not Own

- policy contract;
- payment execution;
- external repair-provider records;
- workflow execution state;
- analytical fraud model.

### Important Boundary

Claims may copy or reference policy evidence, but it does not reconstruct original coverage from current product metadata.

---

## 34. Billing Context

### Purpose

Own amounts due from or owed to customers and intermediaries.

### Owns

- Billing Account;
- Billing Plan;
- Invoice;
- Invoice Line;
- Installment;
- Receivable;
- Charge;
- Credit;
- Adjustment;
- Refund Obligation;
- Billing Balance;
- Billing Status.

### Does Not Own

- payment provider transaction;
- payment allocation execution;
- policy contract;
- commission settlement;
- general ledger.

### Important Boundary

Billing owns receivables. Payment owns money movement and allocation execution.

---

## 35. Payment Context

### Purpose

Own payment transactions and their allocation to financial obligations.

### Owns

- Payment;
- Payment Attempt;
- Payment Method Reference;
- Payment Confirmation;
- Payment Reversal;
- Payment Allocation;
- Refund Payment;
- Provider Transaction Reference;
- Payment Reconciliation Result.

### Does Not Own

- invoice;
- receivable;
- policy;
- collection case;
- external payment-provider account.

### Integration

Payment uses Integration Hub for provider-specific communication.

---

## 36. Collections Context

### Purpose

Own delinquency handling and collection processes.

### Owns

- Delinquency;
- Collection Case;
- Collection Stage;
- Reminder;
- Promise to Pay;
- Grace Period;
- Escalation;
- Write-Off Recommendation;
- Non-Payment Cancellation Request;
- Collection Resolution.

### Does Not Own

- invoice;
- payment;
- policy cancellation;
- general ledger.

### Coordination

Collections responds to Billing events and may command Cancellation and Reinstatement through approved processes.

---

## 37. Commission Context

### Purpose

Own intermediary remuneration calculations and settlements.

### Owns

- Commission Agreement;
- Commission Schedule;
- Commission Calculation;
- Commission Accrual;
- Commission Adjustment;
- Clawback;
- Commission Statement;
- Commission Settlement;
- Commission Dispute.

### Does Not Own

- broker identity;
- premium receivable;
- payment receipt;
- policy contract;
- accounting ledger.

---

## 38. Party and Intermediary Context

### Purpose

Own business parties, business roles, relationships, and intermediary authorities.

### Owns

- Person;
- Organization;
- Contact Point;
- Address;
- Business Party Role;
- Relationship;
- Broker;
- Agent;
- Adjuster;
- Service Provider;
- Appointment;
- Delegation;
- Authority;
- Consent Reference.

### Does Not Own

- login credentials;
- authentication tokens;
- proposal;
- policy;
- claim;
- commission calculation.

### Important Boundary

Platform Identity User and Business Person remain separate.

---

## 39. Insurance Document Context

### Purpose

Own insurance-document requests, generated document records, delivery evidence, and archival references.

### Owns

- Insurance Document Request;
- Generated Document Record;
- Document Type;
- Wording Selection;
- Delivery Record;
- Signature Request Reference;
- Signature Completion Reference;
- Document Evidence;
- Document Archive Reference.

### Does Not Own

- template authoring;
- file-storage technology;
- policy state;
- proposal state;
- invoice state.

### Platform Usage

- Product Studio authors templates;
- Metadata Runtime resolves templates;
- Document Service renders;
- File Storage stores;
- Insurance Document Context records business evidence.

---

## 40. Insurance Reporting Context

### Purpose

Provide domain-specific operational, regulatory, and analytical read models.

### Owns

- reporting definitions;
- domain reporting projections;
- submission batches;
- report evidence;
- operational read models.

### Does Not Own

- transactional insurance aggregates;
- enterprise analytical warehouse;
- source business events.

### Data Sources

- domain events;
- approved extracts;
- snapshots;
- reporting metadata;
- external regulatory responses.

---

## 41. Regulatory Evidence Context

### Purpose

Preserve and manage regulatory and compliance evidence that spans multiple insurance contexts.

### Owns

- Regulatory Evidence Package;
- Jurisdiction Policy Reference;
- Product Approval Evidence;
- Pricing Evidence Reference;
- Underwriting Evidence Reference;
- Policy Issuance Evidence;
- Claim Decision Evidence;
- Complaint Evidence;
- AI Assistance Evidence;
- Regulatory Submission Evidence.

### Does Not Own

- source domain transactions;
- legal interpretation;
- product definitions;
- operational audit logs.

### Relationship to Audit Service

Audit Service records platform and user actions.

Regulatory Evidence Context assembles domain-level evidence for regulatory and business obligations.

---

## 42. Reinsurance Context

**Status: Deferred by Design**

Potential future ownership:

- Treaty;
- Facultative Placement;
- Cession;
- Retention;
- Reinsurance Premium;
- Reinsurance Recovery;
- Bordereau;
- Counterparty;
- Reinsurance Settlement.

Reinsurance shall not be embedded prematurely into Policy, Claims, or Billing.

---

# Part IV — Systems of Record

---

## 43. System-of-Record Matrix

| Business Fact | Authoritative Context |
|---|---|
| Product definition | Product and Coverage |
| Published metadata package | Metadata Runtime |
| Rating calculation | Rating |
| Underwriting decision | Underwriting |
| Proposal state | Proposal and Quote |
| Quote validity | Proposal and Quote |
| Issued policy | Policy Administration |
| In-term change case | Endorsement |
| Renewal offer | Renewal |
| Cancellation decision | Cancellation and Reinstatement |
| Claim state | Claims |
| Claim reserve | Claims |
| Invoice and receivable | Billing |
| Payment and allocation | Payment |
| Collection case | Collections |
| Commission accrual | Commission |
| Business person and broker | Party and Intermediary |
| Generated insurance document evidence | Insurance Document |
| Operational insurance report | Insurance Reporting |
| Platform audit action | Audit Service |
| Tenant master | Tenant Management |
| User authentication | Identity Platform |
| External connector configuration | Integration Hub |

---

## 44. Prohibited Ownership Patterns

The following are prohibited:

- Proposal owns Product Definition.
- Policy owns Rating Tables.
- Billing owns Payment Provider credentials.
- Workflow owns Claim status.
- Product Studio owns active Policy state.
- Claims owns Policy wording source.
- Reporting writes transactional state.
- Integration Hub owns invoice or payment truth.
- Commission owns broker master data.
- Identity owns policyholder business identity.
- Redis owns active financial state.

---

# Part V — Context Relationships

---

## 45. Relationship Types

Context relationships use:

- Customer–Supplier;
- Conformist;
- Published Language;
- Open Host Service;
- Anti-Corruption Layer;
- Partnership;
- Separate Ways.

---

## 46. Product and Coverage Relationships

- Product and Coverage is supplier to Rating.
- Product and Coverage is supplier to Underwriting.
- Product and Coverage is supplier to Proposal.
- Product and Coverage is supplier to Policy Administration.
- Product and Coverage uses Product Studio as an authoring platform.
- Product and Coverage publishes runtime packages through Metadata Runtime.

The Product and Coverage context defines business semantics.

Product Studio defines authoring mechanics.

---

## 47. Rating Relationships

- Proposal is customer of Rating.
- Endorsement is customer of Rating.
- Renewal is customer of Rating.
- Rating conforms to Product and Coverage definitions.
- Rating uses Runtime Providers through published contracts.
- Billing does not call Rating to reconstruct receivables.

Rating outputs are immutable evidence for the requesting business process.

---

## 48. Underwriting Relationships

- Proposal, Endorsement, and Renewal are customers of Underwriting.
- Underwriting is customer of Product and Coverage.
- Underwriting uses Decision Runtime.
- Underwriting may use Integration Hub for external risk sources.
- Underwriting publishes decisions through a stable domain contract.

---

## 49. Proposal-to-Policy Relationship

Proposal and Policy Administration shall use an explicit issuance command.

Proposal sends:

- accepted quote reference;
- product version;
- coverage selections;
- insured objects;
- parties;
- rating evidence;
- underwriting evidence;
- effective date;
- package evidence;
- idempotency key.

Policy validates and creates the issued contract.

Policy does not copy the Proposal database directly.

---

## 50. Policy-to-Billing Relationship

**Frozen pattern (ADR-028):** On `PolicyIssued` (and other explicitly catalogued billable policy facts), **Billing creates the obligation/invoice**.

Flow:

1. Policy Administration commits the Policy aggregate and writes a transactional outbox row in the same transaction.
2. Kafka (via outbox) delivers `PolicyIssued` under the shared event envelope.
3. Billing consumes the event idempotently and creates the Billing Obligation / Invoice.
4. **Policy never writes Billing tables** and does not share Billing datasources.

Policy Administration emits (among others):

- PolicyIssued;
- PolicyEndorsed;
- PolicyRenewed;
- PolicyCancelled;
- PolicyReinstated.

Synchronous Policy→Billing commands are discouraged as the primary path; if used for UX acknowledgement they must remain idempotent and must not share tables—the durable integration fact remains the event.

Billing remains responsible for financial obligation creation.

---

## 51. Policy-to-Claims Relationship

Claims uses Policy Administration through a stable inquiry or coverage-verification contract.

Claims records:

- policy evidence;
- policy term;
- coverage snapshot;
- claimant relationship;
- loss date;
- relevant wording references.

Claims must not query current Product Studio metadata as the source of original coverage.

---

## 52. Billing-to-Payment Relationship

Billing exposes obligations.

Payment executes and records money movement.

Payment allocation changes Billing through an authenticated command or event-supported application flow.

The contexts shall use idempotent allocation references.

---

## 53. Billing-to-Collections Relationship

Billing emits delinquency-related facts.

Collections owns collection strategy and case state.

Collections may request:

- reminders;
- payment-plan actions;
- non-payment cancellation;
- write-off review.

Collections does not update invoice rows directly.

---

## 54. Party Relationships

Other contexts reference Party IDs and role snapshots.

Transactions may preserve snapshots for:

- legal names;
- addresses;
- contact details;
- broker identity;
- party role.

The Party context remains the source for current business-party information.

---

# Part VI — Platform Integration Boundaries

---

## 55. Product Studio Boundary

Product Studio supports:

- product authoring;
- coverage authoring;
- rule authoring;
- decision authoring;
- form authoring;
- document-template authoring;
- workflow authoring;
- publication.

Insurance contexts define business semantics and approval rules.

---

## 56. Metadata Runtime Boundary

Insurance contexts use Metadata Runtime to resolve:

- forms;
- rating packages;
- underwriting decisions;
- workflows;
- document templates;
- notification templates;
- mapping packages;
- reference configurations.

Insurance transactions preserve exact package evidence.

---

## 57. Rule Runtime Boundary

Rule Runtime may evaluate:

- completeness;
- eligibility;
- coverage compatibility;
- referral criteria;
- endorsement constraints;
- claims validation;
- collection triggers.

Rule Runtime returns results.

The owning context decides whether to commit state.

---

## 58. Decision Runtime Boundary

Decision Runtime may evaluate:

- underwriting outcomes;
- approval routing;
- claims triage;
- fraud referral;
- renewal eligibility;
- document requirements.

Decision Runtime does not own the final business aggregate.

---

## 59. Workflow Runtime Boundary

Workflow Runtime coordinates:

- long-running underwriting;
- policy issuance;
- endorsement;
- renewal;
- cancellation;
- claims;
- collections;
- human review.

Every domain transition occurs through a command to the owning context.

---

## 60. Integration Hub Boundary

Integration Hub owns:

- connector identity;
- endpoint configuration;
- external authentication references;
- mappings;
- transformations;
- external retries;
- external correlation;
- connector monitoring.

Insurance contexts own the business intent and result interpretation.

---

## 61. Document and Notification Boundary

Document Service renders.

Notification Service sends.

Insurance contexts own:

- why the document or notification exists;
- business record;
- recipient role;
- document status;
- delivery evidence;
- legal or regulatory requirement.

---

## 62. Reporting Boundary

Insurance Reporting builds read models.

Enterprise analytics builds broader analytical products.

Transactional contexts remain authoritative.

---

# Part VII — Anti-Corruption Layers

---

## 63. External Provider Translation

Each external provider model shall be translated through Integration Hub or a context-owned anti-corruption layer.

Examples:

- payment gateway transaction;
- vehicle-data provider response;
- sanctions provider result;
- repair-network assignment;
- digital-signature status;
- accounting-system batch;
- regulatory submission response.

Vendor-specific fields shall not become core aggregate fields without explicit domain meaning.

---

## 64. Legacy Core Translation

During migration, legacy terms such as:

- contract;
- certificate;
- account;
- risk unit;
- transaction;
- movement;
- premium item;

shall be mapped explicitly to the target canonical model.

A legacy database table name shall not determine the new bounded context.

---

## 65. Broker and Aggregator Translation

Broker and aggregator payloads may differ from the internal Proposal model.

Use an anti-corruption layer for:

- external question codes;
- external coverage codes;
- external product IDs;
- external party IDs;
- quote status;
- premium breakdown;
- error codes.

---

# Part VIII — Shared Kernel and Duplication Rules

---

## 66. Shared Kernel Policy

A small shared insurance kernel may contain:

- Money value object;
- Currency code;
- Percentage;
- Effective Interval;
- Jurisdiction Code;
- Product Identifier;
- Policy Identifier;
- Claim Identifier;
- Party Identifier;
- Reason Code;
- Evidence Reference.

It shall not contain:

- aggregate persistence models;
- mutable entities;
- context-specific lifecycle states;
- repositories;
- service logic;
- broad utility classes.

---

## 67. Duplication Preference

Limited semantic duplication is preferable to accidental coupling.

Examples:

- Proposal may keep an applicant snapshot.
- Policy may keep a policyholder snapshot.
- Claims may keep a claimant snapshot.
- Commission may keep a broker agreement snapshot.

These snapshots serve different business purposes.

---

# Part IX — Data Ownership and Persistence

---

## 68. Database Ownership

Each bounded context owns its tables and migrations.

Initial deployment may use one PostgreSQL server, but contexts shall use:

- separate schemas or clearly separated tables;
- context-owned repositories;
- no cross-context joins in domain code;
- APIs or events for integration.

---

## 69. Read Models

Cross-context inquiry may use:

- API composition;
- dedicated read models;
- event-driven projections;
- search indexes;
- reporting stores.

It shall not use uncontrolled direct joins across context-owned transactional tables.

---

## 70. Eventual Consistency

Eventual consistency is acceptable for:

- reporting;
- search;
- commission preview;
- collection work queues;
- document-delivery status;
- analytical projections.

Strong consistency is required inside aggregate transactions for:

- policy issuance;
- claim reserve update;
- invoice creation;
- payment allocation;
- commission settlement;
- cancellation approval.

---

# Part X — API and Event Ownership Direction

---

## 71. Command Ownership

Representative commands:

| Command | Owner |
|---|---|
| CreateProductVersion | Product and Coverage |
| CalculatePremium | Rating |
| CreateUnderwritingCase | Underwriting |
| CreateProposal | Proposal and Quote |
| AcceptQuote | Proposal and Quote |
| IssuePolicy | Policy Administration |
| RequestEndorsement | Endorsement |
| AcceptRenewal | Renewal |
| ApproveCancellation | Cancellation and Reinstatement |
| RegisterClaim | Claims |
| SetReserve | Claims |
| CreateInvoice | Billing |
| RecordPayment | Payment |
| OpenCollectionCase | Collections |
| CalculateCommission | Commission |

---

## 72. Event Ownership

Representative events:

| Event | Owner |
|---|---|
| ProductVersionPublished | Product and Coverage |
| RatingCompleted | Rating |
| UnderwritingDecisionRecorded | Underwriting |
| ProposalCreated | Proposal and Quote |
| QuoteAccepted | Proposal and Quote |
| PolicyIssued | Policy Administration |
| EndorsementCompleted | Endorsement |
| RenewalAccepted | Renewal |
| PolicyCancellationApproved | Cancellation and Reinstatement |
| ClaimRegistered | Claims |
| ReserveChanged | Claims |
| InvoiceIssued | Billing |
| PaymentAllocated | Payment |
| CollectionCaseOpened | Collections |
| CommissionAccrued | Commission |

---

## 73. Event Use Restrictions

Events shall not be used as:

- authorization;
- source of secret values;
- replacement for required synchronous validation;
- substitute for aggregate state;
- mechanism for arbitrary database replication;
- hidden command channel.

---

# Part XI — Initial Implementation Boundaries

---

## 74. First Vertical Slice Contexts

The first motor proposal-and-quote slice should implement only:

- Product and Coverage;
- Rating;
- Underwriting — limited automatic decision;
- Proposal and Quote;
- Party and Intermediary — minimal party references;
- Insurance Documents — quote document record;
- Insurance Reporting — basic operational projection.

Platform dependencies:

- Product Studio;
- Metadata Runtime;
- Form Runtime;
- Rule Runtime or Decision Runtime;
- Document Service;
- Notification Service;
- Integration Hub mock connector;
- Identity and Tenant Management;
- Audit and Observability.

---

## 75. First Slice Exclusions

Defer:

- full Policy Administration;
- endorsement;
- renewal;
- cancellation;
- claims;
- billing;
- payment;
- collections;
- commission;
- reinsurance;
- advanced AI;
- broad regulatory reporting.

The first slice may create an issuance-ready payload without issuing a production policy.

---

## 76. Second Vertical Slice

The second slice should add:

- Policy Administration;
- policy issuance;
- policy snapshot;
- policy documents;
- basic billing plan handoff;
- policy inquiry;
- policy events.

---

## 77. Third Vertical Slice

The third slice should add:

- Billing;
- Payment;
- installment;
- payment allocation;
- failed payment;
- reconciliation.

---

## 78. Fourth Vertical Slice

The fourth slice should add:

- Endorsement;
- Renewal;
- Cancellation and Reinstatement.

---

## 79. Fifth Vertical Slice

The fifth slice should add:

- Claims;
- reserve;
- assessment;
- payment authorization;
- settlement;
- basic recovery.

---

# Part XII — Team and Module Guidance

---

## 80. Module Structure Direction

A possible initial modular structure:

```text
insurance/
  product-coverage/
  rating/
  underwriting/
  proposal-quote/
  policy-administration/
  endorsement/
  renewal/
  cancellation/
  claims/
  billing/
  payment/
  collections/
  commission/
  party-intermediary/
  insurance-documents/
  insurance-reporting/
  regulatory-evidence/
```

Each module should include:

- domain;
- application;
- infrastructure;
- API;
- events;
- tests.

---

## 81. Module Dependency Rules

- Proposal may depend on Product, Rating, Underwriting, and Party contracts.
- Policy may depend on Proposal issuance contracts and Party contracts.
- Claims may depend on Policy inquiry contracts and Party contracts.
- Billing may depend on Policy financial events.
- Payment may depend on Billing obligation contracts.
- Collections may depend on Billing delinquency events.
- Commission may depend on Policy and Payment events.
- Reporting may consume events from all contexts.
- No context may import another context’s persistence implementation.

---

## 82. Service Extraction Guidance

Keep contexts as modules initially when:

- scale is similar;
- release cadence is shared;
- team ownership is small;
- operational independence is not yet required.

Consider extraction when:

- independent scaling is measured;
- security isolation differs;
- availability objectives differ;
- deployment cadence differs;
- team ownership is stable;
- data ownership is already clean.

---

# Part XIII — Architecture Fitness Functions

---

## 83. Mandatory Controls

Automated architecture controls should verify:

1. Every aggregate belongs to one context.
2. No context imports another context’s repository.
3. No domain module calls Product Studio draft storage.
4. No workflow module mutates domain tables directly.
5. Rating cannot create invoice or policy records.
6. Billing cannot change policy status directly.
7. Claims cannot use current product metadata as original policy truth.
8. Payment provider payloads remain behind translation boundaries.
9. Identity User and Business Person are separate types.
10. Every domain command validates tenant context.
11. Every state change emits owned events through outbox.
12. Cross-context reads use contracts or projections.
13. Secret values do not enter domain events.
14. Financial amounts use decimal and currency.
15. Effective dates are explicit where required.
16. Package evidence is stored for metadata-driven decisions.
17. Support access remains scoped and audited.
18. Reinsurance types do not leak into first-release contexts.

---

# Part XIV — Risks and Trade-Offs

---

## 84. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-BCM-001 | Too many contexts are implemented as services immediately | Operational complexity | Modular monolith first |
| INS-BCM-002 | Contexts share one database model | Hidden coupling | Context-owned schemas and repositories |
| INS-BCM-003 | Proposal and Policy boundaries remain vague | Duplicate or missing truth | Explicit issuance contract |
| INS-BCM-004 | Billing and Payment are merged | Weak financial control | Separate obligations and money movement |
| INS-BCM-005 | Claims depends on current product metadata | Incorrect coverage interpretation | Policy snapshot and evidence |
| INS-BCM-006 | Workflow owns lifecycle | Untraceable business state | Domain state machines |
| INS-BCM-007 | Party becomes a universal mega-context | Delivery bottleneck | Business roles and snapshots |
| INS-BCM-008 | Reporting writes back into transactions | Integrity risk | Read-only reporting boundary |
| INS-BCM-009 | External vendor models leak into domain | Vendor lock-in | Anti-corruption layers |
| INS-BCM-010 | Commission is hidden inside Billing | Incorrect ownership | Dedicated Commission context |
| INS-BCM-011 | Regulatory evidence is scattered | Audit difficulty | Regulatory Evidence context |
| INS-BCM-012 | Reinsurance is embedded too early | Scope expansion | Deferred bounded context |

---

## 85. Trade-Offs

### 85.1 Number of Contexts versus Delivery Simplicity

More contexts improve ownership clarity.

Initial implementation may package several contexts into one deployable application while retaining strict module boundaries.

### 85.2 Party Centralization versus Transaction Snapshots

A central Party context improves current-data consistency.

Transactional snapshots remain necessary for legal and historical evidence.

### 85.3 Event-Driven Integration versus Immediate Consistency

Events reduce coupling.

Commands or synchronous validations remain necessary where immediate business confirmation is required.

### 85.4 Separate Financial Contexts versus Simpler Data Model

Separating Billing, Payment, Collections, and Commission increases architectural detail.

It prevents receivable, money movement, delinquency, and remuneration from being confused.

### 85.5 Generic Insurance Model versus Line-Specific Semantics

A generic foundation improves reuse.

Each line may extend through explicit subtype models or line-specific modules without weakening core meanings.

---

# Part XV — Confirmed Decisions

---

## 86. Bounded Context Decisions

This document confirms:

1. Insurance is divided by business ownership, not screens or workflows.
2. Product and Coverage owns product semantics.
3. Rating owns calculation evidence, not financial obligations.
4. Underwriting owns decisions and referrals.
5. Proposal and Quote owns pre-contract state.
6. Policy Administration owns issued contracts.
7. Endorsement, Renewal, and Cancellation are explicit contexts or strongly isolated modules.
8. Claims owns claim and reserve truth.
9. Billing owns receivables and obligations.
10. Payment owns payment transactions and allocation.
11. Collections owns delinquency cases.
12. Commission owns intermediary remuneration.
13. Party and Intermediary owns business parties and authorities.
14. Insurance Document owns generated document evidence.
15. Insurance Reporting owns read models, not transactional truth.
16. Regulatory Evidence assembles cross-domain compliance evidence.
17. Reinsurance is deferred.
18. Contexts may begin as modules and later become services.
19. Shared databases across contexts are prohibited.
20. The next document is the canonical insurance model.

---

# Part XVI — Review and Approval

---

## 87. Review Questions

1. Does the capability map cover the intended insurance scope?
2. Are core and supporting capabilities classified correctly?
3. Are bounded contexts appropriately separated?
4. Is Product and Coverage ownership clear?
5. Are Rating and Underwriting distinct?
6. Is Proposal-to-Policy conversion clear?
7. Are Endorsement, Renewal, and Cancellation separated appropriately?
8. Is Claims ownership complete?
9. Are Billing, Payment, Collections, and Commission boundaries correct?
10. Is Party and Intermediary appropriately scoped?
11. Is Insurance Document ownership clear?
12. Is Regulatory Evidence needed as a separate context?
13. Is Reinsurance correctly deferred?
14. Are platform boundaries respected?
15. Are the initial vertical slices appropriately sequenced?

---

## 88. Approval Criteria

This document may move from `Draft` to `Review` when:

- capability hierarchy;
- bounded contexts;
- ownership;
- systems of record;
- context relationships;
- platform boundaries;
- anti-corruption layers;
- implementation sequence;
- risks;
- fitness functions;

are accepted.

This document may move from `Review` to `Approved` when:

- Insurance Domain Architect approves;
- Enterprise Platform Architect approves;
- Product and Coverage Owner approves;
- Rating Owner approves;
- Underwriting Owner approves;
- Proposal Owner approves;
- Policy Administration Owner approves;
- Claims Owner approves;
- Billing and Payment Owners approve;
- Party and Intermediary Owner approves;
- Security Architect approves;
- Data Architect approves;
- Integration Architect approves;
- Program Delivery Lead approves.

---

## 89. References

### 89.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 89.2 External Reference Areas

- Domain-Driven Design;
- bounded-context mapping;
- insurance product architecture;
- policy administration;
- claims architecture;
- billing and receivables;
- payment allocation;
- event-driven architecture;
- anti-corruption layers;
- effective-dating patterns.
