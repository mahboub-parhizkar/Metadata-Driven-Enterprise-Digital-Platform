# Canonical Insurance Model
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-28  
Author: Enterprise Platform Architecture Team  
Document ID: INS-CIM-003  
Owner: Insurance Domain Data Architect  
Review Date: 2026-10-28  

---

## 1. Purpose

This document defines the canonical insurance model for the Insurance Domain implemented on the Metadata-Driven Enterprise Digital Platform.

The model establishes a shared business vocabulary for:

- product definitions;
- coverage;
- risk;
- proposal and quote;
- policy;
- policy change;
- claims;
- billing;
- payments;
- collections;
- commission;
- parties and intermediaries;
- documents;
- evidence;
- reporting.

The model is canonical in meaning, not a mandate for one shared database schema.

Each bounded context owns its own aggregates, persistence model, lifecycle, and APIs.

The canonical model exists to:

- align terminology;
- reduce accidental semantic duplication;
- support API and event design;
- support mappings between bounded contexts;
- support external integration;
- preserve business meaning across metadata, runtime execution, and transactions;
- separate business concepts that are often incorrectly merged;
- support historical reconstruction;
- support multiple insurance lines;
- support multiple tenants and jurisdictions;
- support regulatory evidence;
- support phased implementation.

The model shall prevent common errors such as:

- treating Product Definition and Policy as the same concept;
- treating Premium, Invoice, Payment, and Accounting Entry as the same value;
- treating Person and User as the same identity;
- treating Coverage and Claim Exposure as the same concept;
- treating Policy Status and Billing Status as one state;
- treating workflow history as the business record;
- treating external vendor payloads as canonical domain entities;
- treating current product metadata as the source of original policy terms;
- storing mutable business state inside published metadata packages.

---

## 2. Relationship to Other Documents

This document follows:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`

It precedes:

1. `insurance-domain/04-product-coverage-rating-and-underwriting.md`
2. `insurance-domain/05-proposal-and-quote-architecture.md`
3. `insurance-domain/06-policy-administration-architecture.md`
4. `insurance-domain/07-endorsement-renewal-and-cancellation.md`
5. `insurance-domain/08-claims-architecture.md`
6. `insurance-domain/09-billing-payments-and-collections.md`
7. `insurance-domain/10-party-broker-and-commission.md`
8. `insurance-domain/11-insurance-api-and-event-catalogue.md`
9. `insurance-domain/12-insurance-integration-map.md`
10. `insurance-domain/13-regulatory-security-and-audit.md`
11. `insurance-domain/14-insurance-data-and-reporting.md`
12. `insurance-domain/15-insurance-test-strategy.md`
13. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on shared platform models for:

- tenant;
- identity;
- metadata package;
- activation;
- provider;
- workflow;
- document;
- notification;
- audit;
- file;
- event;
- configuration;
- reference data.

---

## 3. Audience

Primary readers include:

- Insurance Domain Architects;
- domain data architects;
- backend engineers;
- API architects;
- event architects;
- Product Studio teams;
- Metadata Runtime teams;
- Runtime Provider teams;
- integration architects;
- reporting architects;
- QA engineers;
- security architects;
- business analysts;
- product owners;
- regulatory and audit teams.

---

## 4. Scope

### 4.1 In Scope

- canonical terms;
- entities;
- aggregates;
- value objects;
- identifiers;
- relationships;
- snapshots;
- effective dating;
- evidence;
- financial distinctions;
- party roles;
- product and policy distinction;
- claim concepts;
- billing and payment concepts;
- commission concepts;
- cross-context references;
- modeling rules;
- canonical diagrams;
- model governance.

### 4.2 Out of Scope

- final database tables;
- final API payloads;
- final event payloads;
- final state machines;
- detailed pricing formulas;
- detailed accounting model;
- jurisdiction-specific legal definitions;
- final tax engine;
- final claims adjudication model;
- final reinsurance model;
- final user-interface schemas.

---

## 5. Canonical Modeling Principles

1. Canonical meaning does not imply shared persistence.
2. Each bounded context owns its own transactional representation.
3. Cross-context references use stable identifiers and snapshots.
4. Historical transactions preserve the facts valid at the time.
5. Effective dates are explicit for time-sensitive concepts.
6. Money always includes currency.
7. Percentages and rates use explicit scale and meaning.
8. Identifiers are opaque and context-owned.
9. Person and Identity User are distinct.
10. Product Definition and Policy are distinct.
11. Coverage Definition and Coverage Snapshot are distinct.
12. Rating Result and Invoice are distinct.
13. Claim Reserve and Claim Payment are distinct.
14. Document Template and Generated Document are distinct.
15. External provider objects remain outside the canonical model.
16. Domain events refer to canonical business facts.
17. Metadata references never replace transactional state.
18. Snapshots are first-class historical records.
19. The model must support multiple insurance lines without erasing line-specific meaning.
20. Deferred concepts remain explicit rather than being hidden in generic fields.

---

# Part I — Model Layers

---

## 6. Canonical Model Layers

The insurance model is organized into four layers:

1. Definition Layer;
2. Transaction Layer;
3. Financial Layer;
4. Evidence and Analytical Layer.

```mermaid
flowchart TB
    Definition["Definition Layer"]
    Transaction["Transaction Layer"]
    Financial["Financial Layer"]
    Evidence["Evidence and Analytical Layer"]

    Definition --> Transaction
    Transaction --> Financial
    Transaction --> Evidence
    Financial --> Evidence
```

---

## 7. Definition Layer

The Definition Layer describes what may be offered or evaluated.

It includes:

- Insurance Product;
- Product Definition Version;
- Coverage Definition;
- Insured Object Type;
- Risk Attribute Definition;
- Limit Definition;
- Deductible Definition;
- Exclusion Definition;
- Rating Model Reference;
- Underwriting Model Reference;
- Document Requirement;
- Product Availability.

The Definition Layer is effective-dated, versioned, published, and immutable after release.

---

## 8. Transaction Layer

The Transaction Layer records business activity.

It includes:

- Proposal;
- Quote;
- Underwriting Case;
- Policy;
- Policy Term;
- Endorsement;
- Renewal;
- Cancellation;
- Claim;
- Claim Exposure;
- Billing Account;
- Invoice;
- Payment;
- Collection Case;
- Commission Accrual.

Transactional records are owned by bounded contexts.

---

## 9. Financial Layer

The Financial Layer separates calculation from obligation and money movement.

It includes:

- Premium Calculation;
- Written Premium;
- Earned Premium;
- Tax;
- Fee;
- Invoice;
- Receivable;
- Payment;
- Payment Allocation;
- Refund Obligation;
- Commission Accrual;
- Claim Reserve;
- Claim Payment Authorization;
- Accounting Reference.

---

## 10. Evidence and Analytical Layer

The Evidence and Analytical Layer includes:

- Package Evidence;
- Rating Evidence;
- Underwriting Evidence;
- Policy Issuance Evidence;
- Claim Decision Evidence;
- Document Evidence;
- Audit Reference;
- Regulatory Evidence Package;
- Reporting Projection;
- Analytical Fact.

---

# Part II — Shared Identifiers and Value Objects

---

## 11. Identifier Principles

Every aggregate root uses an opaque identifier.

Examples:

```text
ProductId
ProductVersionId
CoverageDefinitionId
ProposalId
QuoteId
PolicyId
PolicyTermId
EndorsementId
RenewalId
CancellationId
ClaimId
ClaimExposureId
InvoiceId
PaymentId
CollectionCaseId
CommissionAgreementId
PartyId
BrokerId
DocumentRecordId
```

Identifiers shall not encode:

- tenant;
- date;
- product type;
- status;
- jurisdiction;
- database sequence;
- business meaning.

Human-readable numbers may exist separately.

---

## 12. Business Numbers

Business numbers include:

- Proposal Number;
- Quote Number;
- Policy Number;
- Claim Number;
- Invoice Number;
- Payment Reference;
- Commission Statement Number.

These numbers:

- may be tenant-specific;
- may follow jurisdictional or operational patterns;
- are not the aggregate identifier;
- may change formatting without changing identity;
- require uniqueness rules within an explicit scope.

---

## 13. Tenant Scope

Every tenant-owned business record includes:

```text
tenantId
tenantScopeType
```

Optional related scope may include:

```text
tenantGroupId
operatingCompanyId
brandId
marketId
```

Tenant scope shall not be inferred from a policy or claim number.

---

## 14. Effective Interval

Canonical value object:

```text
EffectiveInterval
- effectiveFrom
- effectiveTo
```

Rules:

- start is inclusive;
- end is exclusive unless a context explicitly defines otherwise;
- open-ended intervals are allowed where valid;
- overlapping intervals require context-specific validation;
- timestamps are UTC instants;
- business timezone may be recorded separately.

---

## 15. Money

Canonical value object:

```text
Money
- amount
- currency
```

Rules:

- decimal representation;
- no binary floating-point;
- currency required;
- rounding policy explicit;
- scale explicit;
- zero and negative values allowed only where semantically valid.

---

## 16. Percentage and Rate

Canonical value objects:

```text
Percentage
- value
- scale

Rate
- value
- basis
- unit
```

A percentage, annual rate, loss ratio, commission rate, and tax rate are not interchangeable.

---

## 17. Quantity

Canonical value object:

```text
Quantity
- value
- unit
```

Examples:

- vehicle count;
- insured area;
- cargo weight;
- employee count;
- distance;
- duration.

---

## 18. Address Snapshot

Canonical snapshot:

```text
AddressSnapshot
- line1
- line2
- city
- region
- postalCode
- countryCode
- effectiveAt
- sourcePartyId
```

A transaction may preserve an address snapshot even when Party later changes.

---

## 19. Contact Snapshot

Canonical snapshot:

```text
ContactSnapshot
- email
- phone
- preferredChannel
- language
- effectiveAt
```

---

## 20. Jurisdiction

Canonical value object:

```text
Jurisdiction
- countryCode
- regionCode
- authorityCode
```

The hierarchy and validation source are governed separately.

---

## 21. Reason Code

Canonical value object:

```text
ReasonCode
- code
- category
- version
- messageKey
```

Free-text explanation may accompany a reason code but shall not replace it.

---

## 22. Evidence Reference

Canonical value object:

```text
EvidenceReference
- evidenceType
- evidenceId
- sourceContext
- createdAt
- hash
```

---

# Part III — Product and Coverage Model

---

## 23. Insurance Product

An Insurance Product is a stable business identity representing an offerable insurance concept.

Examples:

- Personal Motor;
- Homeowners;
- Travel;
- Small Commercial Property;
- Fleet Motor.

Canonical attributes:

```text
InsuranceProduct
- productId
- tenantScope
- productCode
- name
- lineOfBusiness
- productFamily
- owner
- lifecycleStatus
```

The Insurance Product is not itself effective-dated behavior.

That behavior belongs to Product Definition Version.

---

## 24. Product Definition Version

A Product Definition Version is an immutable governed version of an Insurance Product.

Canonical attributes:

```text
ProductDefinitionVersion
- productVersionId
- productId
- version
- effectiveInterval
- jurisdictionScope
- channelScope
- tenantScope
- governanceStatus
- packageEvidence
```

It may reference:

- coverage definitions;
- forms;
- rating packages;
- underwriting packages;
- workflow packages;
- document packages;
- notification packages;
- mapping packages.

---

## 25. Coverage Definition

A Coverage Definition describes a type of protection that may be included in a product.

Canonical attributes:

```text
CoverageDefinition
- coverageDefinitionId
- code
- name
- coverageCategory
- coveredPerils
- insuredObjectType
- limitDefinition
- deductibleDefinition
- mandatory
- optional
- effectiveInterval
- jurisdictionScope
```

A Coverage Definition is not the same as coverage attached to a Policy.

---

## 26. Coverage Option

A Coverage Option is an allowed selectable configuration of a Coverage Definition.

It may define:

- fixed limit;
- selectable limit range;
- deductible choices;
- eligibility rule reference;
- dependency rule;
- exclusivity rule;
- default selection;
- premium behavior.

---

## 27. Coverage Package

A Coverage Package is a governed grouping of Coverage Options.

Examples:

- Basic;
- Standard;
- Premium;
- Statutory Minimum;
- Optional Protection Bundle.

Coverage Package is a product-definition concept.

It is not a Metadata Runtime package.

The terms shall remain distinct.

---

## 28. Insured Object Type

An Insured Object Type defines what may be insured.

Examples:

- Vehicle;
- Property;
- Person;
- Trip;
- Shipment;
- Business Operation;
- Equipment.

Canonical attributes:

```text
InsuredObjectType
- insuredObjectTypeId
- code
- schemaReference
- riskAttributeDefinitions
- validationReference
- classification
```

---

## 29. Risk Attribute Definition

Defines a risk input used by:

- rating;
- underwriting;
- eligibility;
- reporting;
- claims.

Examples for motor:

- vehicle make;
- vehicle model;
- model year;
- use type;
- annual distance;
- driver age;
- claims history;
- territory.

A Risk Attribute Definition belongs to the definition layer.

The entered value belongs to a proposal, policy snapshot, or claim.

---

## 30. Peril

A Peril is a cause of loss.

Examples:

- collision;
- theft;
- fire;
- flood;
- liability event;
- accidental damage.

Perils may be linked to:

- coverage definitions;
- exclusions;
- claim classifications;
- reporting.

---

## 31. Limit Definition

A Limit Definition describes how maximum insurer liability may be represented.

Examples:

- per occurrence;
- per person;
- aggregate;
- per item;
- annual aggregate;
- sublimit.

A Limit Value attached to a Policy is a snapshot selected or calculated under the Product Definition Version.

---

## 32. Deductible Definition

A Deductible Definition describes customer participation in a loss.

Examples:

- fixed amount;
- percentage;
- waiting period;
- franchise;
- per occurrence;
- annual aggregate.

---

## 33. Exclusion Definition

An Exclusion Definition describes circumstances outside coverage.

Exclusions may be:

- product-level;
- coverage-level;
- policy-specific;
- endorsement-specific;
- jurisdiction-specific.

Issued-policy exclusions shall be snapshotted.

---

## 34. Product Availability

Product Availability defines whether a Product Definition Version may be offered for a context.

Possible dimensions:

- tenant;
- jurisdiction;
- channel;
- customer segment;
- broker;
- effective time;
- campaign;
- risk class.

Availability does not replace Metadata Runtime activation.

Product business availability and metadata package activation are related but distinct.

---

# Part IV — Party and Role Model

---

## 35. Party

A Party is a person or organization participating in insurance business.

Canonical types:

```text
Party
- Person
- Organization
```

Party is distinct from:

- authenticated user;
- service identity;
- tenant;
- policy role;
- claim role.

---

## 36. Person

Canonical concepts:

```text
Person
- legalName
- preferredName
- dateOfBirth
- identifiers
- contactPoints
- addresses
- consentReferences
```

Sensitive attributes are classified and access-controlled.

---

## 37. Organization

Canonical concepts:

```text
Organization
- legalName
- tradingName
- registrationIdentifiers
- organizationType
- contactPoints
- addresses
```

---

## 38. Business Party Role

A Party may play roles such as:

- Applicant;
- Policyholder;
- Insured;
- Driver;
- Beneficiary;
- Claimant;
- Broker;
- Agent;
- Adjuster;
- Repairer;
- Medical Provider;
- Payee;
- Payer;
- Commission Recipient.

Roles are contextual and time-aware.

---

## 39. Party Snapshot

Transactions may preserve:

```text
PartySnapshot
- partyId
- roleType
- legalName
- identifiers
- addressSnapshot
- contactSnapshot
- effectiveAt
```

The snapshot is not automatically updated when the current Party changes.

---

## 40. Intermediary

An Intermediary is a Party authorized to act in distribution or servicing.

Types may include:

- Broker;
- Agent;
- Managing General Agent;
- Affinity Partner;
- Aggregator;
- Delegated Authority Partner.

---

## 41. Appointment and Authority

Canonical concepts:

```text
Appointment
- intermediaryId
- insurerId
- jurisdiction
- effectiveInterval
- status

Authority
- authorityType
- limit
- productScope
- transactionScope
- approvalLevel
```

---

# Part V — Proposal and Quote Model

---

## 42. Proposal

A Proposal is an application for insurance before a binding contract exists.

Canonical attributes:

```text
Proposal
- proposalId
- proposalNumber
- tenantId
- productVersionId
- status
- requestedEffectiveDate
- channel
- jurisdiction
- applicantRoles
- insuredObjects
- coverageSelections
- applicationSnapshot
- evidenceReferences
```

---

## 43. Proposal Version

A Proposal Version is a controlled snapshot of proposal content used for:

- validation;
- rating;
- underwriting;
- quote generation;
- acceptance evidence.

It should include a content hash.

---

## 44. Application Data Snapshot

Canonical concepts:

```text
ApplicationDataSnapshot
- schemaVersion
- data
- capturedAt
- sourceChannel
- formPackageEvidence
- validationEvidence
- hash
```

This snapshot is not the Product Studio form definition.

---

## 45. Coverage Selection

A Coverage Selection records requested coverage choices.

Canonical attributes:

```text
CoverageSelection
- coverageDefinitionId
- optionId
- selectedLimit
- selectedDeductible
- insuredObjectReference
- effectiveDate
```

---

## 46. Quote

A Quote is an insurer offer based on one Proposal Version, Rating Result, and Underwriting Decision.

Canonical attributes:

```text
Quote
- quoteId
- quoteNumber
- proposalId
- proposalVersionId
- ratingResultId
- underwritingDecisionId
- offeredTerms
- premiumSummary
- validFrom
- validTo
- status
- documentReference
```

---

## 47. Quote Version

A new Quote Version is created when material inputs change.

Examples:

- coverage selection;
- risk data;
- effective date;
- rating version;
- underwriting condition;
- discount;
- tax;
- fee.

---

## 48. Quote Acceptance

Canonical concepts:

```text
QuoteAcceptance
- quoteId
- acceptedAt
- acceptedBy
- acceptanceChannel
- declarations
- consentReferences
- paymentIntentReference
- issuanceRequestReference
```

Acceptance does not itself create a Policy.

---

# Part VI — Rating and Underwriting Model

---

## 49. Rating Request

Canonical attributes:

```text
RatingRequest
- ratingRequestId
- purpose
- productVersionId
- proposalVersionId
- policyVersionId
- insuredObjects
- coverageSelections
- riskInputs
- effectiveAt
- jurisdiction
- channel
- packageEvidence
```

Purposes include:

- NEW_BUSINESS;
- ENDORSEMENT;
- RENEWAL;
- CANCELLATION;
- SIMULATION.

---

## 50. Rating Result

Canonical attributes:

```text
RatingResult
- ratingResultId
- ratingRequestId
- status
- totalPremium
- components
- taxes
- fees
- discounts
- loadings
- minimumPremiumAdjustment
- warnings
- referralIndicators
- calculationEvidence
- createdAt
```

---

## 51. Premium Component

Canonical concepts:

```text
PremiumComponent
- componentType
- coverageReference
- insuredObjectReference
- baseAmount
- factorApplications
- adjustedAmount
- reasonCodes
```

---

## 52. Underwriting Case

Canonical attributes:

```text
UnderwritingCase
- underwritingCaseId
- purpose
- proposalId
- endorsementId
- renewalId
- riskSummary
- referralReasons
- status
- assignedAuthority
- evidenceReferences
```

---

## 53. Underwriting Decision

Canonical attributes:

```text
UnderwritingDecision
- underwritingDecisionId
- caseId
- outcome
- conditions
- exclusions
- premiumAdjustmentRecommendation
- authorityLevel
- reasonCodes
- decisionSource
- decidedAt
- validUntil
- packageEvidence
```

Possible outcomes:

- ACCEPT;
- ACCEPT_WITH_CONDITIONS;
- REFER;
- DECLINE;
- REQUEST_INFORMATION;
- EXPIRE.

---

# Part VII — Policy Model

---

## 54. Policy

A Policy is the authoritative insurance contract identity.

Canonical attributes:

```text
Policy
- policyId
- policyNumber
- tenantId
- productId
- currentTermId
- status
- policyholderRole
- issueDate
- originalEffectiveDate
- evidenceReferences
```

---

## 55. Policy Term

A Policy Term represents a bounded period of coverage.

Canonical attributes:

```text
PolicyTerm
- policyTermId
- policyId
- termNumber
- effectiveFrom
- effectiveTo
- status
- productVersionId
- policyVersionId
```

---

## 56. Policy Version

A Policy Version is an immutable representation of policy terms valid for a subperiod.

Created by:

- issuance;
- endorsement;
- correction;
- reinstatement;
- cancellation;
- renewal term creation.

Canonical attributes:

```text
PolicyVersion
- policyVersionId
- policyTermId
- versionNumber
- effectiveInterval
- transactionType
- sourceTransactionId
- policySnapshot
- createdAt
```

---

## 57. Policy Snapshot

Canonical content:

```text
PolicySnapshot
- productDefinitionSnapshot
- partyRoleSnapshots
- insuredObjectSnapshots
- coverageSnapshots
- limitSnapshots
- deductibleSnapshots
- exclusionSnapshots
- premiumSnapshot
- wordingReferences
- ratingEvidence
- underwritingEvidence
- packageEvidence
- documentReferences
- hash
```

---

## 58. Insured Object Snapshot

Examples:

```text
VehicleSnapshot
PropertySnapshot
PersonRiskSnapshot
TripSnapshot
ShipmentSnapshot
```

The canonical model allows line-specific extensions.

---

## 59. Coverage Snapshot

Canonical attributes:

```text
CoverageSnapshot
- coverageDefinitionId
- coverageCode
- name
- effectiveInterval
- insuredObjectReference
- limit
- deductible
- exclusions
- premiumComponentReferences
- wordingReferences
```

---

## 60. Premium Snapshot

Canonical attributes:

```text
PremiumSnapshot
- totalWrittenPremium
- coveragePremiums
- taxes
- fees
- discounts
- loadings
- currency
- ratingResultId
- calculationHash
```

The Premium Snapshot is not an Invoice.

---

# Part VIII — Policy Change Model

---

## 61. Endorsement

Canonical attributes:

```text
Endorsement
- endorsementId
- policyId
- policyTermId
- requestDate
- requestedEffectiveDate
- changeSet
- status
- ratingResultId
- underwritingDecisionId
- premiumDifference
- resultingPolicyVersionId
```

---

## 62. Policy Change Set

A Policy Change Set describes proposed differences.

Examples:

- add vehicle;
- remove vehicle;
- change address;
- change driver;
- change limit;
- add coverage;
- remove coverage;
- update use type;
- correct party details.

---

## 63. Renewal

Canonical attributes:

```text
Renewal
- renewalId
- policyId
- expiringTermId
- proposedProductVersionId
- eligibilityStatus
- ratingResultId
- underwritingDecisionId
- offer
- status
- resultingTermId
```

---

## 64. Cancellation

Canonical attributes:

```text
Cancellation
- cancellationId
- policyId
- policyTermId
- cancellationType
- requestedEffectiveDate
- approvedEffectiveDate
- reasonCode
- premiumAdjustmentReference
- refundObligationReference
- status
```

---

## 65. Reinstatement

Canonical attributes:

```text
Reinstatement
- reinstatementId
- policyId
- cancellationId
- requestedAt
- effectiveAt
- conditions
- billingClearanceReference
- underwritingReference
- resultingPolicyVersionId
```

---

# Part IX — Claims Model

---

## 66. Claim

Canonical attributes:

```text
Claim
- claimId
- claimNumber
- tenantId
- policyId
- policyTermId
- lossEventId
- reportedAt
- lossOccurredAt
- status
- claimantRoles
- exposures
- evidenceReferences
```

---

## 67. Loss Event

Canonical attributes:

```text
LossEvent
- lossEventId
- occurredAt
- location
- eventType
- peril
- description
- externalReferences
```

Multiple Claims may reference one Loss Event in some lines.

---

## 68. Claim Exposure

A Claim Exposure represents one potential insurer obligation.

Examples:

- vehicle damage;
- bodily injury;
- property damage;
- medical benefit;
- liability defense;
- lost baggage.

Canonical attributes:

```text
ClaimExposure
- claimExposureId
- claimId
- coverageSnapshotReference
- claimantRole
- exposureType
- status
- reserve
- settlement
```

---

## 69. Coverage Assessment

Canonical attributes:

```text
CoverageAssessment
- assessmentId
- claimId
- policyVersionId
- coverageSnapshotId
- lossFacts
- outcome
- reasonCodes
- assessedAt
- assessor
- packageEvidence
```

Possible outcomes:

- COVERED;
- NOT_COVERED;
- PARTIALLY_COVERED;
- PENDING_INFORMATION;
- REFERRED.

---

## 70. Reserve

A Reserve is an estimate of expected claim cost.

Canonical attributes:

```text
Reserve
- reserveId
- claimExposureId
- reserveType
- amount
- currency
- effectiveAt
- reasonCode
- approvedBy
```

Reserve is not payment and not settlement.

---

## 71. Claim Payment Authorization

Canonical attributes:

```text
ClaimPaymentAuthorization
- authorizationId
- claimId
- exposureId
- payeeRole
- amount
- currency
- purpose
- approvalLevel
- status
- paymentRequestReference
```

---

## 72. Settlement

Canonical attributes:

```text
Settlement
- settlementId
- claimExposureId
- agreedAmount
- currency
- terms
- agreementDate
- releaseReference
- paymentAuthorizations
```

---

## 73. Recovery and Subrogation

Canonical concepts:

```text
Recovery
- recoveryId
- claimId
- recoveryType
- responsibleParty
- expectedAmount
- recoveredAmount
- status

Subrogation
- subrogationId
- claimId
- legalBasis
- targetParty
- status
```

---

# Part X — Billing, Payment, and Collections Model

---

## 74. Billing Account

A Billing Account groups financial obligations for a payer relationship.

Canonical attributes:

```text
BillingAccount
- billingAccountId
- tenantId
- payerPartyId
- policyReferences
- currency
- billingMethod
- status
```

---

## 75. Billing Plan

Canonical attributes:

```text
BillingPlan
- billingPlanId
- frequency
- installmentCount
- dueDateRules
- depositRequirement
- paymentMethodRequirement
- lateFeePolicyReference
```

---

## 76. Invoice

Canonical attributes:

```text
Invoice
- invoiceId
- invoiceNumber
- billingAccountId
- policyId
- policyTermId
- issueDate
- dueDate
- status
- lines
- totalAmount
- outstandingAmount
```

---

## 77. Invoice Line

Canonical attributes:

```text
InvoiceLine
- invoiceLineId
- lineType
- sourceTransactionType
- sourceTransactionId
- amount
- tax
- fee
- coverageReference
- servicePeriod
```

---

## 78. Receivable

A Receivable is an amount owed.

Canonical attributes:

```text
Receivable
- receivableId
- invoiceLineId
- originalAmount
- outstandingAmount
- dueDate
- status
```

---

## 79. Payment

Canonical attributes:

```text
Payment
- paymentId
- payerPartyId
- amount
- currency
- receivedAt
- methodReference
- providerTransactionReference
- status
```

---

## 80. Payment Allocation

Canonical attributes:

```text
PaymentAllocation
- allocationId
- paymentId
- receivableId
- amount
- allocatedAt
- reversalReference
```

---

## 81. Refund Obligation

Canonical attributes:

```text
RefundObligation
- refundObligationId
- billingAccountId
- sourceTransactionId
- amount
- currency
- status
- payeePartyId
```

---

## 82. Collection Case

Canonical attributes:

```text
CollectionCase
- collectionCaseId
- billingAccountId
- delinquentReceivables
- stage
- openedAt
- gracePeriodEnd
- status
- nonPaymentCancellationReference
```

---

## 83. Write-Off

Canonical attributes:

```text
WriteOff
- writeOffId
- receivableId
- amount
- reasonCode
- approvedAt
- accountingReference
```

---

# Part XI — Commission Model

---

## 84. Commission Agreement

Canonical attributes:

```text
CommissionAgreement
- agreementId
- intermediaryId
- insurerId
- productScope
- jurisdictionScope
- effectiveInterval
- settlementTerms
- status
```

---

## 85. Commission Schedule

Canonical attributes:

```text
CommissionSchedule
- scheduleId
- agreementId
- calculationBasis
- rate
- thresholds
- clawbackRules
- effectiveInterval
```

---

## 86. Commission Accrual

Canonical attributes:

```text
CommissionAccrual
- accrualId
- policyId
- policyTransactionId
- intermediaryId
- basisAmount
- rate
- accruedAmount
- currency
- status
```

---

## 87. Commission Adjustment

Canonical attributes:

```text
CommissionAdjustment
- adjustmentId
- accrualId
- adjustmentType
- amount
- reasonCode
- sourceTransactionId
```

---

## 88. Commission Settlement

Canonical attributes:

```text
CommissionSettlement
- settlementId
- intermediaryId
- statementPeriod
- accruals
- adjustments
- totalAmount
- currency
- status
- paymentReference
```

---

# Part XII — Document and Evidence Model

---

## 89. Document Template Reference

Canonical reference:

```text
DocumentTemplateReference
- artifactId
- packageId
- packageHash
- activationId
- templateVersion
```

---

## 90. Generated Document Record

Canonical attributes:

```text
GeneratedDocumentRecord
- documentRecordId
- documentType
- sourceContext
- sourceAggregateId
- templateReference
- fileReference
- generatedAt
- language
- jurisdiction
- hash
- status
```

---

## 91. Document Delivery Record

Canonical attributes:

```text
DocumentDeliveryRecord
- deliveryId
- documentRecordId
- recipientRole
- channel
- destinationSnapshot
- sentAt
- deliveryStatus
- receiptReference
```

---

## 92. Package Evidence

Canonical attributes:

```text
PackageEvidence
- packageId
- packageVersion
- packageHash
- activationId
- providerId
- providerVersion
- resolutionPolicyVersion
- resolvedAt
```

---

## 93. Decision Evidence

Canonical attributes:

```text
DecisionEvidence
- decisionType
- inputHash
- packageEvidence
- ruleResults
- reasonCodes
- modelReference
- humanReviewReference
- decidedAt
```

---

## 94. Calculation Evidence

Canonical attributes:

```text
CalculationEvidence
- calculationType
- inputHash
- packageEvidence
- factorApplications
- intermediateResults
- roundingPolicy
- resultHash
```

---

# Part XIII — Status and Lifecycle Modeling

---

## 95. Status Rules

Every aggregate status shall:

- belong to one bounded context;
- be changed only by owned commands;
- use explicit transitions;
- preserve transition history;
- emit domain events;
- include reason codes where applicable;
- not be inferred from another context’s state.

---

## 96. Cross-Context Status Examples

Policy status and Billing status may differ.

Example:

```text
Policy: ACTIVE
Billing Account: DELINQUENT
Collection Case: OPEN
Payment: FAILED
```

This is valid and must not be collapsed into one generic status.

---

## 97. Lifecycle History

Canonical transition record:

```text
LifecycleTransition
- aggregateType
- aggregateId
- previousStatus
- newStatus
- commandType
- reasonCode
- changedAt
- changedBy
- correlationId
```

---

# Part XIV — Effective Dating and Temporal Semantics

---

## 98. Time Dimensions

The canonical model distinguishes:

- transaction time;
- business effective time;
- issue time;
- reported time;
- processing time;
- posting time;
- settlement time;
- accounting period.

---

## 99. Product Time

Product Definition Versions are effective-dated.

A product may be:

- authored before effective date;
- published before effective date;
- activated before effective date;
- available only within a jurisdictional period.

---

## 100. Policy Time

Policy uses:

- issue date;
- original effective date;
- term start;
- term end;
- policy-version effective interval;
- cancellation effective date;
- reinstatement effective date.

---

## 101. Claim Time

Claims distinguish:

- loss occurred at;
- reported at;
- registered at;
- assessed at;
- reserved at;
- settled at;
- closed at.

---

## 102. Billing Time

Billing distinguishes:

- invoice issue date;
- due date;
- service period;
- payment received date;
- payment posted date;
- grace period;
- write-off date.

---

# Part XV — Canonical Relationships

---

## 103. High-Level Relationship Diagram

```mermaid
erDiagram
    INSURANCE_PRODUCT ||--o{ PRODUCT_DEFINITION_VERSION : has
    PRODUCT_DEFINITION_VERSION ||--o{ COVERAGE_DEFINITION : includes
    PROPOSAL }o--|| PRODUCT_DEFINITION_VERSION : uses
    PROPOSAL ||--o{ QUOTE : produces
    QUOTE ||--o| POLICY : may_create
    POLICY ||--o{ POLICY_TERM : has
    POLICY_TERM ||--o{ POLICY_VERSION : contains
    POLICY_VERSION ||--o{ COVERAGE_SNAPSHOT : preserves
    POLICY ||--o{ ENDORSEMENT : changes
    POLICY ||--o{ RENEWAL : renews
    POLICY ||--o{ CANCELLATION : may_cancel
    POLICY ||--o{ CLAIM : supports
    CLAIM ||--o{ CLAIM_EXPOSURE : contains
    POLICY ||--o{ INVOICE : creates_obligation
    INVOICE ||--o{ RECEIVABLE : contains
    PAYMENT ||--o{ PAYMENT_ALLOCATION : allocates
    RECEIVABLE ||--o{ PAYMENT_ALLOCATION : receives
    POLICY ||--o{ COMMISSION_ACCRUAL : generates
    PARTY ||--o{ PARTY_ROLE : plays
```

---

## 104. Product-to-Policy Relationship

A Policy references:

- Insurance Product identity;
- Product Definition Version identity;
- package evidence;
- product-definition snapshot;
- coverage snapshots.

The Policy does not dynamically inherit future Product changes.

---

## 105. Proposal-to-Policy Relationship

A Policy issuance request references:

- accepted Quote;
- Proposal Version;
- Rating Result;
- Underwriting Decision;
- selected coverages;
- parties;
- insured objects;
- effective date;
- package evidence.

---

## 106. Policy-to-Claim Relationship

A Claim references:

- Policy;
- Policy Term;
- Policy Version applicable at loss time;
- Coverage Snapshots;
- claimant roles;
- loss date.

---

## 107. Policy-to-Billing Relationship

Billing obligations reference:

- Policy;
- Policy Term;
- Policy transaction;
- premium snapshot;
- source transaction type;
- service period.

---

## 108. Payment-to-Billing Relationship

Payment Allocation links Payment to Receivable.

Payment and Invoice are not directly merged.

---

# Part XVI — Line-of-Business Extension Model

---

## 109. Generic Core

The generic core supports:

- product;
- coverage;
- risk object;
- proposal;
- quote;
- policy;
- claim;
- billing;
- payment;
- party;
- evidence.

---

## 110. Motor Extensions

Motor may add:

- Vehicle;
- Driver;
- Vehicle Use;
- Territory;
- Vehicle Damage Exposure;
- Third-Party Liability Exposure;
- Repair Assignment;
- Total Loss Assessment.

---

## 111. Property Extensions

Property may add:

- Building;
- Contents;
- Occupancy;
- Construction Type;
- Location Hazard;
- Catastrophe Zone;
- Property Damage Exposure.

---

## 112. Travel Extensions

Travel may add:

- Trip;
- Traveler;
- Destination;
- Travel Period;
- Medical Benefit;
- Cancellation Benefit;
- Baggage Exposure.

---

## 113. Extension Rules

Line-specific models shall:

- extend canonical meaning;
- remain in explicit modules;
- not overload generic fields;
- preserve common identifiers and evidence;
- define their own validations;
- define their own reporting dimensions;
- avoid changing unrelated lines.

---

# Part XVII — External Mapping Rules

---

## 114. Canonical Mapping

External schemas map to canonical concepts through Integration Hub.

Examples:

```text
External Vehicle Record -> Vehicle Snapshot
External Payment Transaction -> Payment Attempt
External Broker Account -> Intermediary Reference
External Repair Order -> Service Assignment Reference
External Regulatory Form -> Regulatory Submission
```

---

## 115. Mapping Restrictions

External payloads shall not:

- become aggregate persistence models;
- define internal lifecycle states;
- introduce provider-specific status into canonical enums without mapping;
- bypass tenant validation;
- bypass reason-code normalization;
- expose credentials;
- redefine canonical identifiers.

---

# Part XVIII — Persistence and Serialization Guidance

---

## 116. Persistence Rules

- each context owns tables;
- snapshots may use relational columns plus validated JSON where justified;
- money uses decimal and currency;
- status uses explicit controlled values;
- temporal fields use UTC instants;
- immutable evidence hashes are stored;
- optimistic concurrency applies to mutable aggregates;
- transition history is append-only;
- cross-context foreign keys are generally avoided.

---

## 117. JSON Use

JSON may be used for:

- line-specific extension attributes;
- immutable snapshots;
- calculation evidence;
- decision evidence;
- external response evidence.

JSON shall not be used to avoid modeling:

- money;
- status;
- identity;
- effective interval;
- core relationships;
- tenant;
- aggregate version;
- lifecycle transitions.

---

## 118. Serialization Versioning

Serialized snapshots and evidence include:

```text
schemaVersion
canonicalModelVersion
createdAt
hash
```

Readers shall support declared historical versions according to retention policy.

---

# Part XIX — Validation Rules

---

## 119. Universal Validation Rules

- tenant required;
- identifier required;
- currency required for money;
- effective interval valid;
- status valid;
- reason code required for exceptional transition;
- package evidence required for metadata-driven decisions;
- hash required for immutable snapshot;
- cross-context references validated through contracts;
- secret values prohibited.

---

## 120. Financial Validation Rules

- invoice total equals line totals plus taxes and fees;
- allocation cannot exceed available payment unless overpayment policy allows;
- allocation cannot exceed outstanding receivable;
- reserve cannot use unsupported currency;
- commission calculation records basis and rate;
- refund obligation is not considered paid until Payment confirms execution.

---

## 121. Policy Validation Rules

- issued policy has one current term;
- term has at least one effective Policy Version;
- Policy Version intervals do not overlap;
- coverage snapshots refer to insured objects where required;
- premium snapshot currency is consistent within policy term unless explicitly supported;
- package evidence is present.

---

## 122. Claim Validation Rules

- loss date is evaluated against Policy Version effective time;
- exposure references coverage assessment;
- reserve belongs to one exposure;
- payment authorization cannot exceed authority without approval;
- settlement preserves agreement evidence;
- closed claim may reopen only through explicit command.

---

# Part XX — Security and Privacy Classification

---

## 123. Data Classification

Suggested classes:

### Public

- generic product marketing names;
- public coverage descriptions.

### Internal

- product configuration;
- operational reference data.

### Confidential

- proposal;
- policy;
- billing;
- commission;
- business-party data.

### Highly Restricted

- claims medical data;
- fraud investigation;
- payment credentials;
- government identifiers;
- sensitive underwriting evidence;
- legal documents.

---

## 124. Access Rules

Access is based on:

- tenant;
- role;
- purpose;
- business relationship;
- jurisdiction;
- case assignment;
- authority level;
- support session;
- data classification.

---

## 125. Snapshot Privacy

Snapshots preserve historical truth but create retention responsibility.

The architecture shall define:

- legal basis;
- retention period;
- masking;
- support access;
- analytics use;
- deletion or anonymization where permitted.

---

# Part XXI — Model Governance

---

## 126. Canonical Model Ownership

The canonical model is governed jointly by:

- Insurance Domain Architect;
- Domain Data Architect;
- Product and Coverage Owner;
- Policy Administration Owner;
- Claims Owner;
- Billing and Payment Owners;
- Party and Intermediary Owner;
- Reporting Owner;
- Security Architect.

---

## 127. Change Admission

A new canonical concept requires:

- business definition;
- owning context;
- identifier;
- lifecycle;
- relationships;
- effective-date behavior;
- security classification;
- API and event impact;
- persistence impact;
- reporting impact;
- migration strategy.

---

## 128. Naming Governance

Canonical names shall not be changed casually.

Synonyms and legacy names may be documented in a glossary.

Example:

```text
Policyholder
Preferred canonical term

Contract Holder
Legacy synonym

Named Insured
Jurisdiction-specific related term
```

---

## 129. Enum Governance

Status and type lists require:

- owner;
- version;
- meaning;
- allowed transitions;
- unknown-value handling;
- deprecation path.

---

## 130. Model Versioning

The canonical model uses semantic document versioning.

Breaking semantic changes require:

- impact analysis;
- migration plan;
- API and event review;
- package compatibility review;
- reporting review;
- architecture approval.

---

# Part XXII — Architecture Fitness Functions

---

## 131. Mandatory Controls

Automated controls should verify:

1. Money always includes currency.
2. Product Definition and Policy are separate types.
3. Coverage Definition and Coverage Snapshot are separate types.
4. Rating Result cannot be persisted as Invoice.
5. Reserve and Payment are separate types.
6. User identity and Party are separate types.
7. Every tenant-owned aggregate contains tenant context.
8. Every immutable snapshot contains a hash.
9. Every metadata-driven transaction contains Package Evidence.
10. Policy Version intervals do not overlap.
11. Cross-context persistence types are not imported directly.
12. External provider DTOs remain outside domain packages.
13. JSON is not used for core money or status.
14. Business numbers are separate from aggregate identifiers.
15. Every exceptional transition has a reason code.
16. Claim coverage assessment uses policy-time evidence.
17. Payment Allocation links Payment and Receivable explicitly.
18. Commission basis and rate are preserved.
19. Generated documents retain template and file evidence.
20. Reinsurance concepts remain outside first-release modules.

---

# Part XXIII — Risks and Trade-Offs

---

## 132. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-CIM-001 | Canonical model becomes one shared database | Tight coupling | Context-owned persistence |
| INS-CIM-002 | Product and Policy are merged | Historical inconsistency | Definition and snapshot separation |
| INS-CIM-003 | Premium, Invoice, and Payment are merged | Financial errors | Explicit financial concepts |
| INS-CIM-004 | Party becomes identical to Identity User | Security and business confusion | Separate identity models |
| INS-CIM-005 | Generic model hides line-specific semantics | Weak domain behavior | Explicit extension modules |
| INS-CIM-006 | Snapshots are omitted | Historical reconstruction failure | Snapshot requirements |
| INS-CIM-007 | External schemas become canonical | Vendor lock-in | Mapping boundaries |
| INS-CIM-008 | JSON replaces domain modeling | Validation and reporting weakness | Controlled JSON policy |
| INS-CIM-009 | Effective dates are inconsistent | Wrong product or policy behavior | Shared interval semantics |
| INS-CIM-010 | Reason codes are free text | Weak explainability | Governed reason catalogue |
| INS-CIM-011 | Claim reserve and settlement are combined | Financial control failure | Separate claim concepts |
| INS-CIM-012 | Commission is derived after the fact without evidence | Disputes | Immutable accrual evidence |

---

## 133. Trade-Offs

### 133.1 Canonical Consistency versus Context Autonomy

Canonical meaning improves integration.

Contexts may use internal names or structures when they preserve the agreed business semantics.

### 133.2 Snapshot Storage versus Historical Reliability

Snapshots increase storage volume.

They are required for policy, claim, regulatory, and dispute evidence.

### 133.3 Generic Core versus Line-Specific Richness

A generic core supports reuse.

Line-specific modules preserve real insurance meaning without polluting all contexts.

### 133.4 Strong Types versus Development Speed

Strong value objects require more implementation effort.

They prevent financial, temporal, and identity errors.

### 133.5 Explicit Financial Concepts versus Simplicity

Separating premium, receivable, payment, reserve, and commission increases model size.

It prevents major accounting and operational ambiguity.

---

# Part XXIV — Confirmed Decisions

---

## 134. Canonical Model Decisions

This document confirms:

1. The canonical model defines meaning, not shared persistence.
2. Product Definition and Policy are separate.
3. Coverage Definition and Coverage Snapshot are separate.
4. Proposal and Quote are pre-contract concepts.
5. Policy contains Terms and immutable Policy Versions.
6. Endorsement, Renewal, Cancellation, and Reinstatement create explicit change records.
7. Claim contains Exposures, Coverage Assessments, Reserves, Authorizations, and Settlements.
8. Premium Calculation, Invoice, Receivable, Payment, and Accounting Reference are separate.
9. Billing, Payment, Collections, and Commission use separate concepts.
10. Party and Identity User are separate.
11. Business roles are contextual.
12. Transactions preserve party and address snapshots.
13. Package, decision, calculation, and document evidence are first-class.
14. Effective dating is explicit.
15. Line-specific models extend the generic core.
16. External provider schemas remain behind mappings.
17. JSON is controlled and does not replace core modeling.
18. Canonical model changes are governed.
19. Architecture fitness functions enforce critical distinctions.
20. The next document defines Product, Coverage, Rating, and Underwriting in detail.

---

# Part XXV — Review and Approval

---

## 135. Review Questions

1. Does the canonical model reflect the intended insurance semantics?
2. Are definition and transaction layers clearly separated?
3. Are financial concepts sufficiently distinct?
4. Are identifiers and business numbers handled correctly?
5. Is effective dating consistent?
6. Is Product Definition correctly separated from Policy?
7. Are Coverage Definition and Coverage Snapshot distinct?
8. Are Proposal and Quote concepts clear?
9. Is the Policy Version model sufficient?
10. Are Claims concepts complete enough?
11. Are Billing, Payment, Collections, and Commission distinctions correct?
12. Are Party and Intermediary concepts appropriate?
13. Is evidence modeled adequately?
14. Are line-of-business extensions governed correctly?
15. Are persistence and JSON rules appropriate?

---

## 136. Approval Criteria

This document may move from `Draft` to `Review` when:

- canonical terms;
- identifiers;
- value objects;
- product model;
- party model;
- proposal model;
- rating model;
- policy model;
- policy-change model;
- claim model;
- billing model;
- payment model;
- commission model;
- document model;
- evidence model;
- temporal model;
- relationships;
- extension model;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Insurance Domain Architect approves;
- Insurance Domain Data Architect approves;
- Product and Coverage Owner approves;
- Rating Owner approves;
- Underwriting Owner approves;
- Proposal Owner approves;
- Policy Administration Owner approves;
- Claims Owner approves;
- Billing Owner approves;
- Payment Owner approves;
- Commission Owner approves;
- Party and Intermediary Owner approves;
- Reporting Architect approves;
- Security Architect approves;
- Integration Architect approves.

---

## 137. References

### 137.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 137.2 External Reference Areas

- insurance product modeling;
- policy administration;
- claims modeling;
- billing and receivables;
- payment allocation;
- commission management;
- effective dating;
- event-driven domain modeling;
- canonical data models;
- regulatory evidence.
