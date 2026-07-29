# Endorsement, Renewal, Cancellation, and Reinstatement Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-ERC-007  
Owner: Policy Change Domain Architect  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the architecture for Endorsement, Renewal, Cancellation, and Reinstatement within the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

These capabilities govern how an issued Policy changes after initial issuance.

They are responsible for:

- in-term changes;
- future-dated changes;
- backdated changes;
- rerating;
- underwriting reassessment;
- premium differences;
- billing adjustments;
- policy-version creation;
- term transition;
- renewal offers;
- non-renewal;
- voluntary cancellation;
- insurer-initiated cancellation;
- non-payment cancellation;
- flat cancellation;
- pro-rata cancellation;
- short-rate cancellation;
- reinstatement;
- notices;
- evidence;
- audit;
- regulatory controls.

The architecture ensures that Policy changes are not implemented as uncontrolled updates to the current Policy row.

Every material change shall:

- originate from an owned policy-change case;
- preserve the source Policy Version;
- use explicit effective dates;
- use current and historical business evidence;
- invoke Rating and Underwriting when required;
- produce a new immutable Policy Version or Policy Term;
- coordinate financial consequences through Billing;
- preserve documents and notifications;
- remain idempotent and auditable.

This document prevents common implementation failures such as:

- overwriting Policy state in place;
- allowing Billing to cancel a Policy directly;
- performing endorsement changes without rerating;
- changing Product Definition Version silently during a term;
- creating renewal terms without preserving the expiring term;
- calculating cancellation refunds inside Policy Administration;
- using workflow history as the policy-change record;
- restoring cancelled coverage without reinstatement evidence;
- applying backdated changes without assessing claims and financial impact;
- treating non-renewal as cancellation;
- regenerating documents without version evidence;
- merging endorsement, renewal, cancellation, and reinstatement into one generic transaction with unclear invariants.

This document defines:

- bounded contexts and responsibilities;
- Endorsement architecture;
- Renewal architecture;
- Cancellation architecture;
- Reinstatement architecture;
- policy-change classification;
- effective dating;
- future and backdated processing;
- Rating and Underwriting coordination;
- Policy Administration commands;
- Billing and Payment coordination;
- Claims impact;
- documents and notifications;
- workflow boundaries;
- APIs;
- events;
- persistence;
- security;
- observability;
- testing;
- migration;
- first motor-insurance implementation slices;
- risks;
- governance;
- acceptance criteria.

---

## 2. Relationship to Other Documents

This document follows:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`

It precedes:

1. `insurance-domain/08-claims-architecture.md`
2. `insurance-domain/09-billing-payments-and-collections.md`
3. `insurance-domain/10-party-broker-and-commission.md`
4. `insurance-domain/11-insurance-api-and-event-catalogue.md`
5. `insurance-domain/12-insurance-integration-map.md`
6. `insurance-domain/13-regulatory-security-and-audit.md`
7. `insurance-domain/14-insurance-data-and-reporting.md`
8. `insurance-domain/15-insurance-test-strategy.md`
9. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on:

- Policy Administration;
- Product and Coverage;
- Rating;
- Underwriting;
- Billing;
- Payment;
- Collections;
- Claims;
- Party and Intermediary;
- Insurance Document;
- Notification Service;
- Metadata Runtime;
- Rule Runtime;
- Decision Runtime;
- Workflow Runtime;
- Integration Hub;
- Identity;
- Tenant Management;
- Audit;
- Reporting;
- Search;
- File Storage;
- OpenTelemetry;
- PostgreSQL;
- Redis;
- Kafka.

---

## 3. Audience

Primary readers include:

- Policy Change Domain Architects;
- Endorsement Product Owners;
- Renewal Product Owners;
- Cancellation Product Owners;
- Policy Administration teams;
- Rating teams;
- Underwriting teams;
- Billing teams;
- Collections teams;
- Claims teams;
- document and notification teams;
- backend engineers;
- API architects;
- event architects;
- workflow architects;
- data architects;
- security architects;
- QA engineers;
- operations engineers;
- regulatory and audit teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- endorsement requests;
- endorsement cases;
- policy change sets;
- effective dates;
- rerating;
- underwriting reassessment;
- premium differences;
- policy-version application;
- renewal eligibility;
- renewal product migration;
- renewal rating;
- renewal underwriting;
- renewal offer;
- renewal acceptance;
- non-renewal;
- cancellation requests;
- cancellation reasons;
- cancellation methods;
- cancellation effective dates;
- premium adjustments;
- refund obligations;
- non-payment cancellation;
- reinstatement;
- billing clearance;
- documents;
- notifications;
- APIs;
- events;
- persistence;
- security;
- operations;
- testing;
- migration;
- first motor slices.

### 4.2 Out of Scope

- detailed Policy aggregate internals;
- detailed Rating algorithms;
- detailed Underwriting decision models;
- detailed Billing ledger;
- payment-provider implementation;
- collections strategy internals;
- claims adjudication;
- commission settlement;
- general ledger;
- reinsurance;
- final jurisdiction-specific cancellation law;
- final short-rate tables;
- final user-interface design;
- final production capacity targets.

---

## 5. Architectural Objectives

The architecture shall:

1. Make policy-change cases explicit and auditable.
2. Preserve the source Policy Version for every change.
3. Use immutable Policy Versions rather than overwriting current state.
4. Distinguish Endorsement, Renewal, Cancellation, and Reinstatement.
5. Support future-dated and backdated changes safely.
6. Invoke Rating and Underwriting according to materiality.
7. Separate premium adjustment from Billing obligation.
8. Separate cancellation decision from Policy status change.
9. Separate refund obligation from Payment execution.
10. Support non-payment cancellation without giving Collections direct Policy ownership.
11. Support renewal to a new Product Definition Version.
12. Preserve notices, documents, reason codes, and approvals.
13. Support idempotent commands and safe retries.
14. Support Claims impact review for backdated changes.
15. Support multiple tenants, channels, products, and jurisdictions.
16. Use workflows for coordination, not business ownership.
17. Support phased implementation in a modular monolith.
18. Enable future extraction when operational requirements justify it.

---

# Part I — Context Boundaries

---

## 6. Endorsement Context

Endorsement owns:

- Endorsement Request;
- Endorsement Case;
- Change Set;
- requested effective date;
- source Policy Version reference;
- validation status;
- Rating reference;
- Underwriting reference;
- premium difference;
- approval;
- completion reference;
- reversal reference;
- Endorsement evidence.

Endorsement does not own:

- current Policy state;
- Product Definition;
- Rating Result;
- Underwriting Decision;
- Invoice;
- Payment;
- Claim.

---

## 7. Renewal Context

Renewal owns:

- Renewal Case;
- renewal eligibility;
- expiring Term reference;
- target Product Definition Version;
- migration result;
- Renewal Rating reference;
- Renewal Underwriting reference;
- Renewal Offer;
- Renewal acceptance;
- non-renewal decision;
- renewal expiration;
- renewal evidence.

Renewal does not own:

- current Policy Term;
- new Policy Term persistence;
- Invoice;
- Payment;
- Product Definition;
- Underwriting authority.

---

## 8. Cancellation and Reinstatement Context

Cancellation and Reinstatement owns:

- Cancellation Request;
- Cancellation Case;
- cancellation type;
- reason;
- requested effective date;
- approved effective date;
- cancellation method;
- approval evidence;
- notice;
- Reinstatement Request;
- Reinstatement Case;
- billing clearance;
- underwriting reassessment reference;
- reinstatement decision;
- evidence.

It does not own:

- Policy aggregate;
- Billing balance;
- Payment execution;
- Collection Case;
- Claims state.

---

## 9. System-of-Record Matrix

| Business Fact | Authoritative Owner |
|---|---|
| Current Policy and Policy Version | Policy Administration |
| Endorsement Case | Endorsement |
| Renewal Case and Renewal Offer | Renewal |
| Cancellation Decision | Cancellation and Reinstatement |
| Reinstatement Decision | Cancellation and Reinstatement |
| Rating Result | Rating |
| Underwriting Decision | Underwriting |
| Invoice and Receivable | Billing |
| Payment and Refund Execution | Payment |
| Collection Case | Collections |
| Claim and Claim Exposure | Claims |
| Generated policy-change document | Insurance Document |
| Current Party | Party and Intermediary |
| Published runtime package | Metadata Runtime |

---

## 10. Context Interaction

```mermaid
flowchart LR
    Policy["Policy Administration"]
    Endorsement["Endorsement"]
    Renewal["Renewal"]
    Cancellation["Cancellation and Reinstatement"]
    Product["Product and Coverage"]
    Rating["Rating"]
    UW["Underwriting"]
    Billing["Billing"]
    Payment["Payment"]
    Collections["Collections"]
    Claims["Claims"]
    Docs["Insurance Document"]
    Notify["Notification Service"]

    Policy --> Endorsement
    Policy --> Renewal
    Policy --> Cancellation

    Endorsement --> Product
    Endorsement --> Rating
    Endorsement --> UW
    Endorsement --> Policy
    Endorsement --> Billing
    Endorsement --> Claims
    Endorsement --> Docs
    Endorsement --> Notify

    Renewal --> Product
    Renewal --> Rating
    Renewal --> UW
    Renewal --> Policy
    Renewal --> Billing
    Renewal --> Docs
    Renewal --> Notify

    Collections --> Cancellation
    Cancellation --> Policy
    Cancellation --> Billing
    Billing --> Payment
    Cancellation --> Claims
    Cancellation --> Docs
    Cancellation --> Notify
```

---

# Part II — Shared Policy-Change Concepts

---

## 11. Policy Change Case

A Policy Change Case is a controlled business process that proposes or decides a change to an issued Policy.

Shared attributes:

```text
caseId
tenantId
policyId
policyTermId
sourcePolicyVersionId
caseType
status
requestedAt
requestedBy
requestedEffectiveDate
reasonCode
channel
jurisdiction
correlationId
aggregateVersion
```

---

## 12. Case Types

Canonical types:

```text
ENDORSEMENT
RENEWAL
CANCELLATION
REINSTATEMENT
```

Correction and administrative change may remain within Endorsement or Policy Administration according to business governance.

---

## 13. Change Materiality

A change is material when it affects:

- coverage;
- insured object;
- risk attributes;
- limit;
- deductible;
- exclusion;
- underwriting condition;
- premium;
- tax;
- fee;
- legal wording;
- effective date;
- policyholder or insured role;
- jurisdiction;
- channel where contract terms differ.

Material changes normally require:

- new Policy Version;
- rerating;
- possible underwriting;
- document regeneration;
- Billing adjustment;
- evidence.

---

## 14. Non-Material Changes

Examples may include:

- contact preference;
- communication channel;
- internal servicing note;
- display-only label;
- operational assignment.

The materiality policy shall be explicit.

A non-material update shall not be used to bypass contract versioning.

---

## 15. Source Policy Version

Every policy-change case binds to one source Policy Version.

The binding includes:

```text
sourcePolicyVersionId
sourcePolicyVersionHash
sourceEffectiveInterval
sourceProductVersionId
```

This prevents changes from being applied to an unexpected or superseded version.

---

## 16. Effective Date Semantics

Every case records:

- requested effective date;
- approved effective date;
- processing time;
- recorded time;
- source Policy Version effective interval.

The architecture distinguishes:

- same-day change;
- future-dated change;
- backdated change;
- retroactive correction;
- renewal-term effective date;
- cancellation effective date;
- reinstatement effective date.

---

## 17. Idempotency

Every state-changing command requires:

- tenant-scoped idempotency key;
- command type;
- request hash;
- original response;
- expiry or retention policy.

Repeated identical requests return the original result.

Conflicting reuse fails.

---

# Part III — Endorsement Architecture

---

## 18. Endorsement Definition

An Endorsement is a governed in-term Policy change.

Examples:

- add or remove vehicle;
- add or remove driver;
- change address;
- change vehicle use;
- change annual distance;
- add or remove coverage;
- change limit;
- change deductible;
- add exclusion;
- remove exclusion;
- update insured-party role;
- add lienholder;
- change garaging location;
- correct material policy information.

---

## 19. Endorsement Aggregate Root

Canonical fields:

```text
endorsementId
tenantId
policyId
policyTermId
sourcePolicyVersionId
endorsementNumber
status
changeSet
requestedEffectiveDate
approvedEffectiveDate
ratingResultId
underwritingDecisionId
premiumDifference
billingAdjustmentReference
resultingPolicyVersionId
createdAt
updatedAt
aggregateVersion
```

---

## 20. Endorsement Lifecycle

Recommended states:

```text
DRAFT
DATA_COMPLETE
VALIDATED
RATING_PENDING
RATED
UNDERWRITING_PENDING
REFERRED
APPROVED
APPLICATION_PENDING
COMPLETED
REJECTED
WITHDRAWN
EXPIRED
REVERSED
```

---

## 21. Endorsement Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> DATA_COMPLETE
    DATA_COMPLETE --> VALIDATED
    VALIDATED --> RATING_PENDING
    RATING_PENDING --> RATED
    RATED --> UNDERWRITING_PENDING
    UNDERWRITING_PENDING --> REFERRED
    REFERRED --> UNDERWRITING_PENDING
    UNDERWRITING_PENDING --> APPROVED
    APPROVED --> APPLICATION_PENDING
    APPLICATION_PENDING --> COMPLETED

    DRAFT --> WITHDRAWN
    DATA_COMPLETE --> WITHDRAWN
    VALIDATED --> REJECTED
    UNDERWRITING_PENDING --> REJECTED
    APPROVED --> EXPIRED
    COMPLETED --> REVERSED
```

---

## 22. Endorsement Change Set

Canonical structure:

```text
PolicyChangeSet
- partyRoleChanges
- insuredObjectChanges
- coverageChanges
- limitChanges
- deductibleChanges
- exclusionChanges
- conditionChanges
- addressChanges
- effectiveDate
- source
- contentHash
```

---

## 23. Change Operations

Supported operations may include:

```text
ADD
REMOVE
REPLACE
CORRECT
TERMINATE
REACTIVATE
```

Each operation shall target a canonical Policy element.

---

## 24. Endorsement Validation

Validation includes:

- Policy exists;
- source Policy Version is valid;
- Policy is changeable;
- requested effective date is permitted;
- target item exists where required;
- change is allowed by Product Definition;
- coverage dependency remains valid;
- jurisdiction permits the change;
- claims and financial impact policy is satisfied;
- duplicate change is not already pending;
- required authorization exists.

---

## 25. Endorsement Rating

Rating purpose is:

```text
ENDORSEMENT
```

The Rating Request includes:

- source Policy Version;
- proposed change set;
- effective date;
- remaining term;
- current premium snapshot;
- target product behavior;
- package evidence.

The Rating Result should produce:

- revised premium;
- premium difference;
- taxes;
- fees;
- proration;
- minimum premium adjustment;
- reason codes;
- calculation evidence.

---

## 26. Premium Difference

Canonical fields:

```text
currency
previousWrittenPremium
revisedWrittenPremium
premiumDifference
taxDifference
feeDifference
totalFinancialDifference
prorationMethod
calculationEvidence
```

Premium Difference is not an Invoice or Refund Payment.

Billing converts the approved difference into obligations or credits.

---

## 27. Endorsement Underwriting

Underwriting may be required when changes affect:

- risk appetite;
- insured object;
- driver;
- use type;
- location;
- coverage;
- limit;
- deductible;
- exclusions;
- risk attributes;
- authority threshold.

Minor administrative changes may bypass Underwriting under explicit policy.

---

## 28. Endorsement Approval

Approval requires:

- valid source Policy Version;
- complete change set;
- valid Rating Result where required;
- acceptable Underwriting Decision where required;
- authority;
- effective date;
- premium difference;
- document requirements;
- Billing impact classification;
- Claims impact classification;
- reason codes.

---

## 29. Applying an Endorsement

Endorsement sends:

```text
ApplyEndorsement
- endorsementId
- policyId
- policyTermId
- sourcePolicyVersionId
- sourcePolicyVersionHash
- approvedEffectiveDate
- approvedChangeSet
- ratingEvidence
- underwritingEvidence
- packageEvidence
- idempotencyKey
```

Policy Administration:

1. validates source version;
2. validates non-overlap;
3. creates a new immutable Policy Version;
4. updates current Policy projection where applicable;
5. publishes PolicyEndorsed;
6. returns resulting Policy Version.

---

## 30. Endorsement Billing Handoff

After Policy application, Endorsement or Policy sends Billing:

```text
CreateEndorsementBillingAdjustment
- endorsementId
- policyId
- policyTermId
- resultingPolicyVersionId
- effectiveAt
- premiumDifference
- taxDifference
- feeDifference
- sourceHash
- idempotencyKey
```

Billing determines:

- charge;
- credit;
- invoice adjustment;
- refund obligation;
- installment-plan change.

---

## 31. Endorsement Reversal

Reversal is not deletion.

A reversal requires:

- original Endorsement;
- source and resulting Policy Versions;
- reason;
- approval;
- effective date;
- rerating;
- Billing reversal;
- document regeneration;
- Claims impact review.

Policy Administration creates a new Policy Version representing the reversal outcome.

---

# Part IV — Renewal Architecture

---

## 32. Renewal Definition

Renewal manages the transition from an expiring Policy Term to a proposed next Term.

Renewal is not:

- a simple date extension;
- an in-place update to the current Term;
- automatic use of the latest Product Definition without validation;
- guaranteed acceptance.

---

## 33. Renewal Aggregate Root

Canonical fields:

```text
renewalId
tenantId
policyId
expiringPolicyTermId
sourcePolicyVersionId
targetProductVersionId
renewalNumber
status
eligibilityResult
migrationResult
ratingResultId
underwritingDecisionId
renewalOffer
acceptanceReference
nonRenewalDecision
resultingPolicyTermId
createdAt
updatedAt
aggregateVersion
```

---

## 34. Renewal Lifecycle

Recommended states:

```text
SCHEDULED
ELIGIBILITY_PENDING
ELIGIBLE
INELIGIBLE
MIGRATION_PENDING
RATING_PENDING
RATED
UNDERWRITING_PENDING
REFERRED
OFFER_PENDING
OFFERED
ACCEPTED
DECLINED
EXPIRED
NON_RENEWED
ISSUANCE_PENDING
COMPLETED
CANCELLED
```

---

## 35. Renewal Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED
    SCHEDULED --> ELIGIBILITY_PENDING
    ELIGIBILITY_PENDING --> ELIGIBLE
    ELIGIBILITY_PENDING --> INELIGIBLE

    ELIGIBLE --> MIGRATION_PENDING
    MIGRATION_PENDING --> RATING_PENDING
    RATING_PENDING --> RATED
    RATED --> UNDERWRITING_PENDING
    UNDERWRITING_PENDING --> REFERRED
    REFERRED --> UNDERWRITING_PENDING
    UNDERWRITING_PENDING --> OFFER_PENDING
    OFFER_PENDING --> OFFERED
    OFFERED --> ACCEPTED
    OFFERED --> DECLINED
    OFFERED --> EXPIRED
    INELIGIBLE --> NON_RENEWED
    ACCEPTED --> ISSUANCE_PENDING
    ISSUANCE_PENDING --> COMPLETED
```

---

## 36. Renewal Scheduling

Renewal cases may be created by Scheduler based on:

- Term expiry date;
- product lead time;
- jurisdictional notice period;
- tenant policy;
- broker channel;
- underwriting review time;
- document delivery requirements.

Scheduling creates a Renewal Case but does not predetermine the result.

---

## 37. Renewal Eligibility

Eligibility may evaluate:

- Policy status;
- Term status;
- claims history;
- payment status;
- collection status;
- product availability;
- underwriting policy;
- regulatory restrictions;
- broker appointment;
- unresolved conditions;
- fraud or compliance hold.

Renewal Context owns the eligibility result.

---

## 38. Product Version Selection

Renewal may use:

- same Product Definition Version;
- successor Product Definition Version;
- mandated migration target;
- tenant-specific target;
- replacement product.

The target version must be explicit.

---

## 39. Product Migration

Migration evaluates:

- coverage mapping;
- limit mapping;
- deductible mapping;
- insured-object compatibility;
- exclusion changes;
- wording changes;
- rating-input changes;
- underwriting changes;
- document changes;
- customer notice requirements.

Migration produces:

```text
RenewalMigrationResult
- sourceProductVersionId
- targetProductVersionId
- mappedCoverages
- unmappedItems
- mandatoryChanges
- optionalChanges
- warnings
- contentHash
```

---

## 40. Renewal Rating

Rating purpose is:

```text
RENEWAL
```

The request includes:

- expiring Policy Version;
- target Product Definition Version;
- migrated coverage selections;
- updated risk inputs;
- claims and policy history where permitted;
- effective date of next Term;
- package evidence.

---

## 41. Renewal Underwriting

Renewal Underwriting may consider:

- claims history;
- loss ratio;
- payment history where permitted;
- changed risk attributes;
- product migration;
- regulatory restrictions;
- prior conditions;
- external data freshness;
- manual review thresholds.

---

## 42. Renewal Offer

Canonical fields:

```text
renewalOfferId
renewalId
policyId
expiringTermId
targetProductVersionId
offeredEffectiveFrom
offeredEffectiveTo
offeredTerms
premiumSummary
conditions
validFrom
validTo
documentReference
status
contentHash
```

---

## 43. Renewal Offer Validity

The offer is valid only when:

- target Product Version remains approved;
- Rating Result is valid;
- Underwriting Decision is valid;
- effective date remains unchanged;
- required conditions remain satisfied;
- offer has not expired or been superseded.

---

## 44. Renewal Acceptance

Acceptance requires:

- current Renewal Offer;
- valid offer interval;
- declarations;
- consent;
- authority;
- no blocking conditions;
- idempotency;
- content-hash match.

---

## 45. Creating the Renewal Term

Renewal sends:

```text
CreateRenewalTerm
- renewalId
- policyId
- expiringTermId
- sourcePolicyVersionId
- targetProductVersionId
- effectiveFrom
- effectiveTo
- acceptedTerms
- ratingEvidence
- underwritingEvidence
- packageEvidence
- acceptanceEvidence
- idempotencyKey
```

Policy Administration creates:

- new Policy Term;
- initial Policy Version;
- new Policy Snapshot;
- Term transition history.

---

## 46. Renewal Billing Handoff

Billing receives:

- new Term ID;
- initial Policy Version ID;
- premium;
- taxes;
- fees;
- billing-plan preference;
- payer;
- source evidence;
- idempotency key.

Billing creates the new Term’s financial obligations.

---

## 47. Non-Renewal

Non-Renewal is distinct from Cancellation.

It means the insurer will not create the next Term.

Canonical fields:

```text
nonRenewalDecisionId
renewalId
reasonCodes
decisionSource
authority
decidedAt
noticeDeadline
documentReference
evidence
```

The current Term remains valid until its expiry unless separately cancelled.

---

## 48. Renewal Decline by Customer

Customer decline means:

- no next Term;
- current Term continues until expiry;
- renewal offer closes;
- required notice or confirmation is recorded.

---

# Part V — Cancellation Architecture

---

## 49. Cancellation Definition

Cancellation terminates Policy coverage before the scheduled Term end or voids coverage under explicit rules.

Cancellation may be:

- customer-requested;
- insurer-initiated;
- non-payment;
- compliance-related;
- underwriting-related;
- duplicate or erroneous issuance;
- flat cancellation;
- pro-rata cancellation;
- short-rate cancellation;
- statutory cancellation.

---

## 50. Cancellation Aggregate Root

Canonical fields:

```text
cancellationId
tenantId
policyId
policyTermId
sourcePolicyVersionId
cancellationNumber
cancellationType
status
requestedEffectiveDate
approvedEffectiveDate
reasonCode
method
premiumAdjustmentReference
refundObligationReference
approvalEvidence
noticeReference
resultingPolicyVersionId
createdAt
updatedAt
aggregateVersion
```

---

## 51. Cancellation Lifecycle

Recommended states:

```text
REQUESTED
VALIDATION_PENDING
VALIDATED
APPROVAL_PENDING
APPROVED
NOTICE_PENDING
APPLICATION_PENDING
COMPLETED
REJECTED
WITHDRAWN
EXPIRED
REVERSED
```

---

## 52. Cancellation Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> REQUESTED
    REQUESTED --> VALIDATION_PENDING
    VALIDATION_PENDING --> VALIDATED
    VALIDATION_PENDING --> REJECTED
    VALIDATED --> APPROVAL_PENDING
    APPROVAL_PENDING --> APPROVED
    APPROVAL_PENDING --> REJECTED
    APPROVED --> NOTICE_PENDING
    NOTICE_PENDING --> APPLICATION_PENDING
    APPLICATION_PENDING --> COMPLETED

    REQUESTED --> WITHDRAWN
    VALIDATED --> WITHDRAWN
    APPROVED --> EXPIRED
    COMPLETED --> REVERSED
```

---

## 53. Cancellation Types

Recommended values:

```text
CUSTOMER_REQUEST
INSURER_INITIATED
NON_PAYMENT
UNDERWRITING
COMPLIANCE
DUPLICATE_ISSUANCE
ERROR_CORRECTION
FLAT
STATUTORY
```

Type and method are separate.

---

## 54. Cancellation Methods

Recommended methods:

```text
FLAT
PRO_RATA
SHORT_RATE
FULL_TERM
STATUTORY_TABLE
CUSTOM
```

Method determines premium adjustment.

It does not determine the business reason.

---

## 55. Cancellation Validation

Validation includes:

- Policy exists;
- Policy is cancellable;
- source Policy Version is valid;
- effective date is permitted;
- notice period is satisfied;
- reason is valid;
- authority exists;
- open Claims impact is reviewed where required;
- Billing status is known where relevant;
- Collections request is valid for non-payment;
- duplicate cancellation is absent;
- Product and jurisdiction rules are satisfied.

---

## 56. Cancellation Rating

Rating purpose is:

```text
CANCELLATION
```

The calculation may determine:

- earned premium;
- unearned premium;
- short-rate adjustment;
- tax adjustment;
- fee adjustment;
- minimum retained premium;
- refund estimate;
- balance due.

The result is evidence.

Billing remains authoritative for financial obligation.

---

## 57. Cancellation Approval

Approval may require:

- customer authority;
- insurer authority;
- compliance approval;
- underwriting approval;
- Billing clearance;
- Claims review;
- notice confirmation;
- dual approval for backdated or high-impact cancellation.

---

## 58. Applying Cancellation

Cancellation sends:

```text
ApplyPolicyCancellation
- cancellationId
- policyId
- policyTermId
- sourcePolicyVersionId
- sourcePolicyVersionHash
- approvedEffectiveDate
- cancellationType
- cancellationMethod
- reasonCode
- ratingEvidence
- approvalEvidence
- packageEvidence
- idempotencyKey
```

Policy Administration:

1. validates source version;
2. creates cancellation Policy Version;
3. updates Term and Policy status;
4. preserves history;
5. publishes PolicyCancelled;
6. returns resulting Policy Version.

---

## 59. Cancellation Billing Handoff

Billing receives:

```text
CreateCancellationBillingAdjustment
- cancellationId
- policyId
- policyTermId
- resultingPolicyVersionId
- effectiveAt
- premiumAdjustment
- taxAdjustment
- feeAdjustment
- method
- sourceHash
- idempotencyKey
```

Billing determines:

- remaining balance;
- credit;
- refund obligation;
- write-off need;
- installment cancellation;
- reconciliation.

---

## 60. Refund Boundary

Cancellation may create a Refund Obligation in Billing.

Payment executes the refund.

Cancellation does not mark the refund as paid.

---

## 61. Non-Payment Cancellation

Collections may request cancellation through:

```text
RequestNonPaymentCancellation
- collectionCaseId
- policyId
- billingAccountId
- delinquencyEvidence
- earliestEffectiveDate
- noticeEvidence
- idempotencyKey
```

Cancellation Context validates business and regulatory rules.

Policy Administration applies the approved cancellation.

Collections cannot change Policy status directly.

---

## 62. Flat Cancellation

Flat cancellation generally means the contract is treated as having no effective coverage under defined circumstances.

It requires:

- explicit eligibility;
- no incompatible Claim or exposure;
- reason;
- authority;
- premium and Billing treatment;
- document evidence;
- regulatory compliance.

Flat cancellation is not ordinary deletion.

---

## 63. Cancellation Notice

Notice records:

```text
noticeId
cancellationId
documentType
recipientRoles
requiredBy
generatedAt
sentAt
deliveryStatus
templateEvidence
fileReference
```

---

# Part VI — Reinstatement Architecture

---

## 64. Reinstatement Definition

Reinstatement restores coverage after cancellation or lapse when permitted.

Reinstatement is not deletion of the cancellation record.

It creates explicit new Policy history.

---

## 65. Reinstatement Aggregate Root

Canonical fields:

```text
reinstatementId
tenantId
policyId
policyTermId
sourceCancellationId
sourcePolicyVersionId
status
requestedEffectiveDate
approvedEffectiveDate
billingClearanceReference
underwritingDecisionId
conditions
approvalEvidence
resultingPolicyVersionId
createdAt
updatedAt
aggregateVersion
```

---

## 66. Reinstatement Lifecycle

Recommended states:

```text
REQUESTED
VALIDATION_PENDING
BILLING_CLEARANCE_PENDING
UNDERWRITING_PENDING
REFERRED
APPROVAL_PENDING
APPROVED
APPLICATION_PENDING
COMPLETED
REJECTED
WITHDRAWN
EXPIRED
```

---

## 67. Reinstatement Preconditions

Possible requirements:

- cancellation type permits reinstatement;
- reinstatement window remains open;
- required payment is received or arrangement approved;
- no disqualifying Claim exists;
- risk remains acceptable;
- required documents are present;
- authority exists;
- effective date is permitted;
- Product Definition supports reinstatement;
- jurisdiction permits reinstatement.

---

## 68. Billing Clearance

Billing Clearance may confirm:

- overdue amount paid;
- partial payment accepted;
- payment plan approved;
- fees paid;
- balance within tolerance;
- refund reversed;
- reconciliation complete.

Billing Clearance is a reference, not copied Billing state.

---

## 69. Reinstatement Underwriting

Underwriting may be required when:

- coverage gap exists;
- risk changed;
- new Claim occurred;
- time since cancellation exceeds threshold;
- product rules require review;
- original cancellation was underwriting-related.

---

## 70. Applying Reinstatement

Cancellation and Reinstatement sends:

```text
ApplyPolicyReinstatement
- reinstatementId
- policyId
- policyTermId
- sourceCancellationId
- sourcePolicyVersionId
- approvedEffectiveDate
- conditions
- billingClearanceReference
- underwritingEvidence
- packageEvidence
- idempotencyKey
```

Policy Administration creates a new Policy Version and updates Policy or Term status.

---

## 71. Reinstatement Financial Impact

Billing may need to:

- restore installments;
- create reinstatement fee;
- reverse cancellation credit;
- create new receivable;
- reconcile payment allocation;
- update collection status.

---

# Part VII — Backdated and Future-Dated Processing

---

## 72. Future-Dated Changes

Future-dated policy changes are allowed when:

- Product and jurisdiction rules permit;
- source Policy Version remains valid;
- no conflicting future change exists;
- effective interval remains non-overlapping;
- scheduled readiness passes;
- document and Billing timing are defined.

---

## 73. Future Change Conflict

Conflicts may occur when:

- two Endorsements target overlapping dates;
- Renewal and Endorsement affect the same future period;
- Cancellation precedes a scheduled Endorsement;
- Reinstatement conflicts with Renewal;
- Product migration changes the target model.

Conflict policy shall define:

- priority;
- rejection;
- supersession;
- recomputation;
- manual review.

---

## 74. Backdated Changes

Backdated processing requires elevated control because it may affect:

- earned premium;
- invoices;
- payments;
- Claims;
- coverage assessment;
- documents;
- commission;
- reporting;
- regulation.

---

## 75. Backdated Impact Assessment

Canonical result:

```text
BackdatedImpactAssessment
- sourcePolicyVersionId
- requestedEffectiveDate
- affectedPolicyVersions
- affectedInvoices
- affectedPayments
- affectedClaims
- affectedDocuments
- affectedCommission
- regulatoryWarnings
- approvalRequirement
```

---

## 76. Claims Impact

For a backdated change, Claims review may determine:

- whether a Claim occurred in the affected interval;
- whether coverage interpretation changes;
- whether a reserve or settlement exists;
- whether legal review is required.

Policy change shall not silently rewrite Claim evidence.

---

## 77. Backdated Approval

May require:

- elevated permission;
- reason code;
- impact assessment;
- Billing confirmation;
- Claims confirmation;
- underwriting approval;
- compliance approval;
- dual authorization;
- audit.

---

# Part VIII — Workflow Architecture

---

## 78. Workflow Use Cases

Workflow Runtime may coordinate:

- Endorsement review;
- manual Underwriting;
- Renewal scheduling;
- document collection;
- Renewal offer delivery;
- non-payment cancellation;
- cancellation notice period;
- reinstatement review;
- Billing retry;
- document regeneration;
- exception escalation.

---

## 79. Workflow Boundaries

Workflow Runtime shall not:

- own Endorsement status;
- own Renewal Offer;
- approve Cancellation without domain command;
- mutate Policy tables;
- calculate authoritative premium;
- mark Refund as paid;
- modify Claim state;
- bypass authority.

Every business state transition occurs through the owning context.

---

## 80. Temporal Workflow Rules

Temporal workflows shall:

- remain deterministic;
- perform I/O through Activities;
- use stable case identifiers;
- support replay;
- version long-running workflows;
- define retry policy;
- define cancellation behavior;
- preserve correlation;
- avoid mutable Product Studio content.

---

# Part IX — Documents and Notifications

---

## 81. Endorsement Documents

Possible documents:

- Endorsement Schedule;
- revised Policy Schedule;
- premium adjustment notice;
- revised certificate;
- coverage-change notice.

---

## 82. Renewal Documents

Possible documents:

- Renewal Offer;
- renewal schedule;
- product-change notice;
- non-renewal notice;
- comparison summary;
- revised wording.

---

## 83. Cancellation Documents

Possible documents:

- cancellation request acknowledgment;
- cancellation notice;
- non-payment notice;
- refund statement;
- final account notice;
- reinstatement confirmation.

---

## 84. Document Evidence

Every generated document references:

- source case;
- source Policy Version;
- resulting Policy Version where applicable;
- template artifact;
- package evidence;
- file hash;
- generated time;
- delivery record;
- recipient snapshot.

---

## 85. Notification Rules

Notifications may be sent for:

- Endorsement submitted;
- information required;
- Endorsement approved;
- revised premium;
- Renewal Offer available;
- Renewal expiry approaching;
- non-renewal;
- cancellation notice;
- payment required before reinstatement;
- reinstatement completed.

Notification Service sends.

The owning domain context determines business intent.

---

# Part X — APIs

---

## 86. Endorsement APIs

Representative endpoints:

```text
POST /api/insurance-endorsement/v1/endorsements
GET  /api/insurance-endorsement/v1/endorsements/{endorsementId}
GET  /api/insurance-endorsement/v1/endorsements
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/save-draft
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/validate
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/request-rating
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/request-underwriting
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/approve
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/apply
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/withdraw
POST /api/insurance-endorsement/v1/endorsements/{endorsementId}/commands/reverse
GET  /api/insurance-endorsement/v1/endorsements/{endorsementId}/evidence
```

---

## 87. Renewal APIs

Representative endpoints:

```text
POST /api/insurance-renewal/v1/renewals
GET  /api/insurance-renewal/v1/renewals/{renewalId}
GET  /api/insurance-renewal/v1/renewals
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/evaluate-eligibility
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/migrate-product
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/request-rating
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/request-underwriting
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/create-offer
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/accept
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/decline
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/non-renew
POST /api/insurance-renewal/v1/renewals/{renewalId}/commands/create-term
GET  /api/insurance-renewal/v1/renewals/{renewalId}/evidence
```

---

## 88. Cancellation APIs

Representative endpoints:

```text
POST /api/insurance-cancellation/v1/cancellations
GET  /api/insurance-cancellation/v1/cancellations/{cancellationId}
GET  /api/insurance-cancellation/v1/cancellations
POST /api/insurance-cancellation/v1/cancellations/{cancellationId}/commands/validate
POST /api/insurance-cancellation/v1/cancellations/{cancellationId}/commands/calculate-adjustment
POST /api/insurance-cancellation/v1/cancellations/{cancellationId}/commands/approve
POST /api/insurance-cancellation/v1/cancellations/{cancellationId}/commands/apply
POST /api/insurance-cancellation/v1/cancellations/{cancellationId}/commands/withdraw
POST /api/insurance-cancellation/v1/cancellations/{cancellationId}/commands/reverse
GET  /api/insurance-cancellation/v1/cancellations/{cancellationId}/evidence
```

---

## 89. Reinstatement APIs

Representative endpoints:

```text
POST /api/insurance-cancellation/v1/reinstatements
GET  /api/insurance-cancellation/v1/reinstatements/{reinstatementId}
POST /api/insurance-cancellation/v1/reinstatements/{reinstatementId}/commands/validate
POST /api/insurance-cancellation/v1/reinstatements/{reinstatementId}/commands/request-billing-clearance
POST /api/insurance-cancellation/v1/reinstatements/{reinstatementId}/commands/request-underwriting
POST /api/insurance-cancellation/v1/reinstatements/{reinstatementId}/commands/approve
POST /api/insurance-cancellation/v1/reinstatements/{reinstatementId}/commands/apply
POST /api/insurance-cancellation/v1/reinstatements/{reinstatementId}/commands/withdraw
GET  /api/insurance-cancellation/v1/reinstatements/{reinstatementId}/evidence
```

---

## 90. API Requirements

All APIs require:

- authentication;
- tenant validation;
- object-level authorization;
- permission;
- correlation;
- idempotency;
- optimistic concurrency;
- standard errors;
- OpenAPI;
- audit;
- bounded pagination;
- sensitive-data filtering;
- effective-date validation.

---

## 91. Error Codes

Representative error codes:

```text
POLICY_CHANGE_NOT_FOUND
POLICY_CHANGE_INVALID_STATE
POLICY_CHANGE_VERSION_CONFLICT
SOURCE_POLICY_VERSION_STALE
EFFECTIVE_DATE_INVALID
EFFECTIVE_INTERVAL_CONFLICT
ENDORSEMENT_VALIDATION_FAILED
ENDORSEMENT_RATING_REQUIRED
ENDORSEMENT_UNDERWRITING_REQUIRED
RENEWAL_INELIGIBLE
RENEWAL_OFFER_EXPIRED
RENEWAL_PRODUCT_MIGRATION_FAILED
CANCELLATION_NOT_PERMITTED
CANCELLATION_NOTICE_INCOMPLETE
CANCELLATION_METHOD_INVALID
REINSTATEMENT_NOT_PERMITTED
BILLING_CLEARANCE_REQUIRED
CLAIMS_IMPACT_REVIEW_REQUIRED
TENANT_ACCESS_DENIED
```

---

# Part XI — Events

---

## 92. Endorsement Events

Representative events:

```text
EndorsementRequested
EndorsementValidated
EndorsementRatingRequested
EndorsementRated
EndorsementUnderwritingRequested
EndorsementReferred
EndorsementApproved
EndorsementApplicationRequested
EndorsementCompleted
EndorsementRejected
EndorsementWithdrawn
EndorsementReversed
```

---

## 93. Renewal Events

Representative events:

```text
RenewalScheduled
RenewalEligibilityEvaluated
RenewalProductMigrationCompleted
RenewalRatingRequested
RenewalRated
RenewalUnderwritingRequested
RenewalReferred
RenewalOfferCreated
RenewalOfferAccepted
RenewalOfferDeclined
RenewalOfferExpired
PolicyNonRenewalDecided
RenewalTermCreationRequested
RenewalCompleted
```

---

## 94. Cancellation Events

Representative events:

```text
CancellationRequested
CancellationValidated
CancellationAdjustmentCalculated
CancellationApproved
CancellationNoticeGenerated
CancellationApplicationRequested
CancellationCompleted
CancellationRejected
CancellationWithdrawn
CancellationReversed
```

---

## 95. Reinstatement Events

Representative events:

```text
ReinstatementRequested
ReinstatementValidated
ReinstatementBillingClearanceRequested
ReinstatementBillingCleared
ReinstatementUnderwritingRequested
ReinstatementApproved
ReinstatementApplicationRequested
ReinstatementCompleted
ReinstatementRejected
ReinstatementWithdrawn
```

---

## 96. Event Content

Events include:

- event ID;
- event type;
- version;
- tenant ID;
- case ID;
- Policy ID;
- Policy Term ID;
- source Policy Version ID;
- resulting Policy Version ID where applicable;
- status;
- effective date;
- occurred time;
- correlation;
- causation;
- reason codes;
- limited financial summary where permitted.

Events shall not contain:

- full Policy Snapshot;
- full Rating Evidence;
- unrestricted Underwriting notes;
- payment credentials;
- package bytes;
- full personal data;
- document content.

---

# Part XII — Data Architecture

---

## 97. Persistence Ownership

Suggested PostgreSQL schemas:

```text
insurance_endorsement
insurance_renewal
insurance_cancellation
```

---

## 98. Endorsement Tables

Core tables:

- endorsement;
- endorsement_change_set;
- endorsement_rating_reference;
- endorsement_underwriting_reference;
- endorsement_approval;
- endorsement_billing_reference;
- endorsement_transition;
- endorsement_evidence;
- endorsement_idempotency;
- endorsement_outbox.

---

## 99. Renewal Tables

Core tables:

- renewal;
- renewal_eligibility;
- renewal_migration_result;
- renewal_rating_reference;
- renewal_underwriting_reference;
- renewal_offer;
- renewal_acceptance;
- non_renewal_decision;
- renewal_transition;
- renewal_evidence;
- renewal_idempotency;
- renewal_outbox.

---

## 100. Cancellation Tables

Core tables:

- cancellation;
- cancellation_adjustment_reference;
- cancellation_approval;
- cancellation_notice_reference;
- reinstatement;
- reinstatement_billing_clearance;
- reinstatement_underwriting_reference;
- reinstatement_approval;
- cancellation_transition;
- reinstatement_transition;
- cancellation_evidence;
- cancellation_idempotency;
- cancellation_outbox.

---

## 101. Case Table Fields

Representative fields:

```text
case_id
tenant_id
policy_id
policy_term_id
source_policy_version_id
status
requested_effective_date
approved_effective_date
reason_code
aggregate_version
created_at
updated_at
```

---

## 102. JSON Use

JSON may be used for:

- immutable Change Set;
- migration result;
- offer terms;
- evidence;
- line-specific changes.

JSON shall not replace:

- status;
- tenant;
- identifiers;
- money;
- currency;
- effective dates;
- reason codes;
- primary relationships;
- lifecycle transitions.

---

## 103. Constraints

Important constraints:

- case numbers unique by tenant where used;
- source Policy Version belongs to Policy Term;
- one completed application per case;
- effective dates valid;
- one accepted Renewal Offer;
- one resulting Policy Version per completed Endorsement;
- one resulting Policy Term per completed Renewal;
- one completed Cancellation per source state unless reversal exists;
- one active Reinstatement request per cancellation where required;
- tenant immutable;
- idempotency unique by tenant and command.

---

## 104. Indexes

Important indexes:

- tenant and case number;
- Policy and status;
- requested effective date;
- source Policy Version;
- Renewal schedule date;
- Renewal Offer expiry;
- non-payment cancellation queue;
- Reinstatement status;
- outbox status and age;
- idempotency key.

---

## 105. Transaction Boundaries

One transaction should include:

- case state change;
- lifecycle transition;
- idempotency result;
- outbox event;
- local evidence reference.

Calls to Rating, Underwriting, Policy, Billing, Documents, and Payment occur outside the aggregate transaction through application orchestration.

---

# Part XIII — Security and Regulatory Controls

---

## 106. Authorization Permissions

Potential permissions:

```text
endorsement:create
endorsement:read
endorsement:update
endorsement:rate
endorsement:underwrite
endorsement:approve
endorsement:apply
endorsement:reverse

renewal:create
renewal:read
renewal:evaluate
renewal:offer
renewal:accept
renewal:non-renew
renewal:create-term

cancellation:create
cancellation:read
cancellation:approve
cancellation:apply
cancellation:reverse

reinstatement:create
reinstatement:read
reinstatement:approve
reinstatement:apply

policy-change:backdate
policy-change:evidence-read
policy-change:support-read
```

---

## 107. Object-Level Authorization

Access may depend on:

- tenant;
- Policy relationship;
- broker appointment;
- servicing authority;
- internal assignment;
- authority level;
- jurisdiction;
- support session;
- data classification;
- cancellation reason sensitivity.

---

## 108. Approval Controls

High-impact actions may require:

- step-up authentication;
- dual approval;
- authority threshold;
- separation of duties;
- reason code;
- case note;
- impact assessment;
- compliance approval.

Examples:

- backdated Endorsement;
- insurer-initiated cancellation;
- flat cancellation;
- non-renewal;
- cancellation reversal;
- reinstatement after long gap.

---

## 109. Regulatory Controls

The architecture shall support:

- notice periods;
- permitted cancellation reasons;
- cancellation-method restrictions;
- reinstatement windows;
- renewal notice deadlines;
- non-renewal reasons;
- customer explanation;
- document wording;
- jurisdiction-specific approval;
- retention;
- audit.

---

## 110. Sensitive Data

Policy-change cases may contain:

- personal data;
- underwriting information;
- payment delinquency;
- claim references;
- compliance reasons;
- sensitive notes.

Controls include:

- classification;
- masking;
- encryption;
- purpose-based access;
- restricted events;
- restricted logs;
- support controls;
- retention policy.

---

# Part XIV — Observability and Operations

---

## 111. Endorsement Metrics

Recommended metrics:

```text
insurance_endorsements_created_total
insurance_endorsements_completed_total
insurance_endorsement_duration_seconds
insurance_endorsement_rating_failures_total
insurance_endorsement_referrals_total
insurance_endorsement_application_failures_total
insurance_endorsement_reversals_total
```

---

## 112. Renewal Metrics

Recommended metrics:

```text
insurance_renewals_scheduled_total
insurance_renewals_eligible_total
insurance_renewals_ineligible_total
insurance_renewal_offers_total
insurance_renewal_acceptance_rate
insurance_renewal_nonrenewal_total
insurance_renewal_term_creation_failures_total
insurance_renewal_duration_seconds
```

---

## 113. Cancellation Metrics

Recommended metrics:

```text
insurance_cancellations_requested_total
insurance_cancellations_completed_total
insurance_nonpayment_cancellations_total
insurance_cancellation_adjustment_failures_total
insurance_cancellation_notice_failures_total
insurance_reinstatements_requested_total
insurance_reinstatements_completed_total
insurance_reinstatement_failures_total
```

---

## 114. Dashboards

Recommended dashboards:

- Endorsement Volume and Completion;
- Endorsement Financial Impact;
- Renewal Pipeline;
- Renewal Offer and Acceptance;
- Non-Renewal;
- Cancellation Volume and Reasons;
- Non-Payment Cancellation;
- Reinstatement;
- Backdated Change Review;
- Billing Handoff;
- Document and Notification Completion;
- Tenant Impact;
- Security and Approval.

---

## 115. Alerts

Alert on:

- Endorsement application failure spike;
- overlapping Policy Version conflict;
- Renewal schedule backlog;
- Renewal Offer generation failure;
- missed notice deadline;
- non-renewal notice failure;
- Cancellation application failure;
- refund-obligation backlog;
- Reinstatement clearance mismatch;
- outbox backlog;
- cross-tenant denial spike;
- unusual backdated-change rate;
- unusual cancellation reversal rate.

---

## 116. Runbooks

Required runbooks:

- Endorsement stuck in application pending;
- stale source Policy Version;
- Rating or Underwriting unavailable;
- Renewal schedule backlog;
- Renewal Offer expiry issue;
- Product migration failure;
- Cancellation notice failure;
- non-payment cancellation dispute;
- refund-obligation mismatch;
- Reinstatement Billing clearance mismatch;
- backdated impact incident;
- Claims conflict;
- outbox backlog;
- cross-tenant access incident.

---

# Part XV — Testing Strategy

---

## 117. Endorsement Unit Tests

Test:

- lifecycle;
- materiality;
- source Policy Version binding;
- Change Set validation;
- effective date;
- premium difference;
- Underwriting requirement;
- approval;
- application;
- reversal;
- idempotency.

---

## 118. Renewal Unit Tests

Test:

- scheduling;
- eligibility;
- migration;
- target Product Version;
- Rating binding;
- Underwriting binding;
- offer validity;
- acceptance;
- non-renewal;
- next-Term creation;
- idempotency.

---

## 119. Cancellation Unit Tests

Test:

- reason;
- type;
- method;
- notice;
- effective date;
- approval;
- premium adjustment reference;
- application;
- reversal;
- non-payment request;
- idempotency.

---

## 120. Reinstatement Unit Tests

Test:

- reinstatement window;
- Billing clearance;
- Underwriting requirement;
- approval;
- effective date;
- application;
- financial impact;
- idempotency.

---

## 121. Repository Tests

Use PostgreSQL through Testcontainers to verify:

- tenant predicates;
- optimistic locking;
- unique case numbers;
- source Policy Version references;
- accepted Renewal Offer uniqueness;
- completed application uniqueness;
- immutable evidence;
- outbox atomicity;
- migrations;
- indexes;
- idempotency.

---

## 122. Contract Tests

Cover:

- Policy current and historical inquiry;
- Product and Coverage validation;
- Rating;
- Underwriting;
- Policy application commands;
- Billing adjustments;
- Payment refund;
- Collections cancellation request;
- Claims impact query;
- Insurance Document;
- Notification Service;
- Reporting events.

---

## 123. Security Tests

Attempt:

- cross-tenant case access;
- broker without servicing authority;
- unauthorized backdated change;
- unauthorized cancellation;
- unauthorized reversal;
- forged source Policy Version hash;
- stale offer acceptance;
- invalid Billing clearance;
- support-session abuse;
- sensitive reason exposure.

---

## 124. Performance Tests

Measure:

- Endorsement creation;
- validation;
- Rating coordination;
- application;
- Renewal scheduling;
- offer creation;
- acceptance;
- cancellation application;
- Reinstatement processing;
- concurrent cases on one Policy;
- batch renewal creation;
- notice generation.

---

## 125. Resilience Tests

Simulate:

- Policy unavailable;
- Rating unavailable;
- Underwriting unavailable;
- Billing unavailable;
- Payment unavailable;
- Document Service unavailable;
- Notification Service unavailable;
- Kafka unavailable;
- Redis unavailable;
- workflow-worker restart;
- database failover.

---

## 126. End-to-End Endorsement Scenario

1. Retrieve active motor Policy.
2. Request addition of a driver.
3. Create Endorsement Case.
4. Create Change Set.
5. Validate Product rules.
6. Rerate remaining Term.
7. Refer to Underwriting if threshold exceeded.
8. Approve.
9. Apply Endorsement to Policy.
10. Create new Policy Version.
11. Send Billing adjustment.
12. Generate revised Policy Schedule.
13. Verify events, evidence, metrics, logs, and traces.

---

## 127. End-to-End Renewal Scenario

1. Schedule Renewal before Term expiry.
2. Evaluate eligibility.
3. Select target Product Version.
4. Migrate coverage.
5. Rerate.
6. Underwrite.
7. Create Renewal Offer.
8. Generate notice.
9. Accept offer.
10. Create next Policy Term.
11. Create initial Policy Version.
12. Create Billing obligations.
13. Verify history and evidence.

---

## 128. End-to-End Cancellation Scenario

1. Request customer cancellation.
2. Validate effective date and authority.
3. Calculate pro-rata premium adjustment.
4. Approve.
5. Generate notice.
6. Apply cancellation to Policy.
7. Create cancellation Policy Version.
8. Create Billing adjustment.
9. Create Refund Obligation if applicable.
10. Verify refund is not marked paid until Payment confirms.
11. Verify events, evidence, and history.

---

## 129. End-to-End Reinstatement Scenario

1. Retrieve cancelled Policy.
2. Request Reinstatement within allowed window.
3. Obtain Billing clearance.
4. Obtain Underwriting decision where required.
5. Approve.
6. Apply Reinstatement.
7. Create new Policy Version.
8. Recreate or adjust Billing obligations.
9. Generate confirmation.
10. Verify audit and evidence.

---

## 130. Architecture Fitness Functions

Automated controls should verify:

1. Endorsement, Renewal, Cancellation, and Reinstatement are distinct domain types.
2. Every case references one source Policy Version.
3. Completed changes create a new Policy Version or Policy Term.
4. Policy state is changed only through Policy Administration commands.
5. Billing cannot cancel or reinstate Policy directly.
6. Collections cannot cancel Policy directly.
7. Payment execution remains separate from Refund Obligation.
8. Rating Result is not persisted as Billing state.
9. Backdated changes require impact assessment.
10. Claims impact is reviewed where required.
11. Workflow cannot mutate policy-change tables directly.
12. State and outbox commit atomically.
13. Every command is idempotent.
14. Money includes currency.
15. Renewal creates a new Policy Term.
16. Non-Renewal does not cancel the current Term.
17. Reinstatement does not delete Cancellation history.
18. Generated documents bind to source and resulting Policy Versions.
19. Sensitive reasons are absent from unrestricted events.
20. External DTOs do not enter domain packages.

---

# Part XVI — Migration and Coexistence

---

## 131. Legacy Change Migration

Legacy policy changes may be represented as:

- reconstructed Endorsements;
- reconstructed Term transitions;
- Cancellation records;
- Reinstatement records;
- summary historical transactions;
- source evidence references.

---

## 132. Migration Rules

Migration shall preserve:

- source transaction ID;
- source Policy Number;
- effective date;
- processing date;
- transaction type;
- premium difference;
- source document;
- source status;
- confidence or completeness marker.

---

## 133. Incomplete Legacy History

When legacy data lacks full Change Sets:

- preserve available source record;
- mark reconstruction level;
- create current Policy Snapshot;
- avoid inventing missing detail;
- retain document references;
- document limitations.

---

## 134. Coexistence

During coexistence:

- one system remains authoritative for each Policy Term;
- changes route to the authoritative system;
- events synchronize projections;
- duplicate processing is prevented;
- renewal-based migration may move authority to the new platform.

---

# Part XVII — First Motor Insurance Slices

---

## 135. Endorsement Slice

Initial scope:

- change annual distance;
- add or remove optional collision coverage;
- change deductible;
- future-dated effective date;
- rerating;
- simple Underwriting referral;
- Policy Version creation;
- Billing adjustment;
- revised Policy Schedule.

---

## 136. Renewal Slice

Initial scope:

- one-year motor Term;
- same product or one successor Product Version;
- basic migration;
- rerating;
- simple Underwriting;
- Renewal Offer;
- acceptance;
- next Term creation;
- new Billing plan;
- Renewal notice.

---

## 137. Cancellation Slice

Initial scope:

- customer-requested cancellation;
- pro-rata method;
- one cancellation reason;
- one notice;
- Policy Version creation;
- Billing adjustment;
- Refund Obligation reference.

---

## 138. Reinstatement Slice

Initial scope:

- reinstatement after non-payment cancellation;
- fixed allowed window;
- Billing clearance;
- no material risk change;
- Policy Version creation;
- reinstatement confirmation.

---

## 139. Pilot Exclusions

Exclude:

- complex short-rate tables;
- multiple simultaneous future changes;
- production backdating;
- complex Claims conflicts;
- multi-jurisdiction cancellation law;
- multiple payment providers;
- commission adjustments;
- reinsurance;
- autonomous AI decisions.

---

## 140. Pilot Exit Criteria

- Endorsement creates a new immutable Policy Version.
- Renewal creates a new Policy Term.
- Cancellation preserves history and creates Billing adjustment.
- Reinstatement preserves Cancellation evidence.
- Rating and Underwriting bind to the source change case.
- effective dates do not overlap.
- Billing and Payment ownership remain separate.
- Claims impact control exists.
- documents bind to Policy Versions.
- tenant isolation passes.
- idempotency passes.
- observability and runbooks work.
- business owners accept the outcomes.

---

# Part XVIII — Risks and Trade-Offs

---

## 141. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-ERC-001 | Policy changes overwrite current state | Lost history | Immutable Policy Versions |
| INS-ERC-002 | Endorsement applies to stale Policy Version | Incorrect contract | Source-version hash |
| INS-ERC-003 | Renewal silently adopts latest Product Version | Uncontrolled product change | Explicit migration |
| INS-ERC-004 | Billing cancels Policy directly | Ownership violation | Cancellation command boundary |
| INS-ERC-005 | Refund obligation treated as paid refund | Financial error | Payment execution separation |
| INS-ERC-006 | Non-Renewal treated as Cancellation | Incorrect contract status | Separate lifecycles |
| INS-ERC-007 | Backdated change ignores Claims | Coverage dispute | Impact assessment |
| INS-ERC-008 | Reinstatement deletes Cancellation history | Audit failure | New Policy Version |
| INS-ERC-009 | Workflow owns change status | Hidden business truth | Domain-owned cases |
| INS-ERC-010 | Overlapping future changes | Invalid Policy history | Conflict detection |
| INS-ERC-011 | Notice deadlines are missed | Regulatory risk | scheduling, alerts, runbooks |
| INS-ERC-012 | Pilot includes every change type | Delivery delay | Narrow phased slices |

---

## 142. Trade-Offs

### 142.1 Separate Contexts versus Delivery Simplicity

Separate policy-change contexts improve ownership and lifecycle clarity.

They may initially be deployed together as modules.

### 142.2 Immutable History versus Storage

Every material change creates new evidence and Policy Versions.

This is necessary for Claims, Billing, disputes, and regulation.

### 142.3 Future Scheduling versus Conflict Complexity

Future changes improve customer and operational experience.

They require conflict detection and readiness controls.

### 142.4 Backdating Flexibility versus Risk

Backdating supports corrections and operational realities.

It requires elevated authority and cross-domain impact review.

### 142.5 Automated Renewal versus Human Control

Automation reduces operational cost.

Eligibility, Underwriting, and regulatory decisions remain explicit.

---

# Part XIX — Confirmed Decisions

---

## 143. Architecture Decisions

This document confirms:

1. Endorsement, Renewal, Cancellation, and Reinstatement are explicit business capabilities.
2. Every policy-change case references one source Policy Version.
3. Material changes create new immutable Policy Versions.
4. Renewal creates a new Policy Term.
5. Non-Renewal does not cancel the current Term.
6. Reinstatement does not delete Cancellation history.
7. Policy Administration alone changes Policy state.
8. Rating calculates financial differences but does not create Billing obligations.
9. Billing owns charges, credits, receivables, and Refund Obligations.
10. Payment owns refund execution.
11. Collections may request non-payment cancellation but cannot apply it directly.
12. Backdated changes require impact assessment and elevated control.
13. Claims impact must be reviewed where affected.
14. Product migration is explicit during Renewal.
15. Workflow Runtime coordinates but does not own case state.
16. Documents and notices bind to source and resulting Policy Versions.
17. All commands are idempotent.
18. State changes and outbox events commit atomically.
19. The first implementation uses narrow motor Endorsement, Renewal, Cancellation, and Reinstatement slices.
20. The next document is Claims Architecture.

---

# Part XX — Review and Approval

---

## 144. Review Questions

1. Are the policy-change contexts separated correctly?
2. Is source Policy Version binding sufficient?
3. Are Endorsement lifecycle and Change Set complete?
4. Is Rating and Underwriting coordination clear?
5. Is premium difference separated from Billing?
6. Is Renewal product migration explicit enough?
7. Are Renewal Offer and acceptance sufficiently controlled?
8. Is Non-Renewal separated correctly?
9. Are Cancellation reason, type, and method distinct?
10. Is Refund Obligation separated from Payment execution?
11. Is non-payment cancellation ownership correct?
12. Is Reinstatement sufficiently governed?
13. Are backdated and future-dated controls adequate?
14. Are documents, APIs, events, and persistence aligned?
15. Are the motor slices appropriately narrow?

---

## 145. Approval Criteria

This document may move from `Draft` to `Review` when:

- context boundaries;
- shared policy-change concepts;
- Endorsement;
- Renewal;
- Cancellation;
- Reinstatement;
- effective dating;
- future changes;
- backdated processing;
- Rating;
- Underwriting;
- Policy commands;
- Billing;
- Payment;
- Collections;
- Claims impact;
- workflows;
- documents;
- APIs;
- events;
- persistence;
- security;
- operations;
- testing;
- migration;
- pilot slices;

are accepted.

This document may move from `Review` to `Approved` when:

- Policy Change Architect approves;
- Insurance Domain Architect approves;
- Policy Administration Owner approves;
- Endorsement Owner approves;
- Renewal Owner approves;
- Cancellation and Reinstatement Owner approves;
- Product and Coverage Owner approves;
- Rating Owner approves;
- Underwriting Owner approves;
- Billing Owner approves;
- Payment Owner approves;
- Collections Owner approves;
- Claims Owner approves;
- Insurance Document Owner approves;
- Security Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Program Delivery Lead approves.

---

## 146. References

### 146.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 146.2 External Reference Areas

- insurance policy endorsements;
- renewal processing;
- policy cancellation;
- reinstatement;
- effective-dated contract changes;
- premium proration;
- non-payment cancellation;
- policy migration;
- document and notice governance;
- event-driven domain modeling.
