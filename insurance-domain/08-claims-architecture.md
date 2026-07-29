# Claims Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-CLM-008  
Owner: Claims Domain Architect  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the architecture for Claims within the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

Claims is the authoritative business capability responsible for recording, assessing, managing, and resolving insured loss events after policy issuance.

The Claims context owns:

- First Notification of Loss;
- Claim;
- Claim Number;
- Loss Event;
- claimant roles;
- Claim Exposure;
- coverage assessment;
- liability assessment;
- reserve;
- investigation;
- fraud referral;
- service-provider assignment;
- evidence collection;
- claim document references;
- claim payment authorization;
- settlement;
- recovery;
- subrogation;
- salvage references;
- closure;
- reopening;
- claim history;
- claim evidence;
- operational claim status.

Claims shall remain the authoritative owner of claim state and claim financial exposure.

Claims shall not delegate business ownership to:

- Workflow Runtime;
- Policy Administration;
- Payment;
- Billing;
- Integration Hub;
- repair-network providers;
- fraud models;
- document systems;
- reporting projections;
- external adjuster platforms.

This architecture ensures that Claims:

- evaluates coverage using the Policy Version effective at loss time;
- preserves contract and loss evidence;
- separates Claim from Claim Exposure;
- separates Reserve from Payment Authorization and Settlement;
- supports multiple claimants and exposures;
- supports automatic and manual assessment;
- supports long-running workflows without hiding business truth;
- preserves fraud and investigation controls;
- coordinates external services through Integration Hub;
- authorizes payments without executing them;
- supports recoveries and subrogation;
- remains tenant-aware, secure, auditable, and operationally resilient.

This document prevents common implementation failures such as:

- treating workflow state as Claim state;
- using current Product metadata instead of issued Policy evidence;
- merging Claim, Exposure, Reserve, and Payment into one record;
- allowing Payment to determine claim liability;
- changing Reserve without authority evidence;
- overwriting coverage decisions;
- closing Claims while unresolved Exposures remain;
- allowing external repair providers to own claim truth;
- placing unrestricted medical, fraud, or legal data in events and logs;
- reopening Claims by changing status without a controlled command;
- paying a Claim without an approved authorization;
- calculating policy coverage inside Claims without Policy-time contract facts.

This document defines:

- context boundaries;
- Claims aggregates;
- FNOL;
- Claim Numbering;
- Loss Event;
- claimant and party roles;
- Claim Exposure;
- policy and coverage verification;
- Coverage Assessment;
- liability and damage assessment;
- Reserve architecture;
- investigation;
- fraud referral;
- service-provider assignment;
- documents and evidence;
- Claim Payment Authorization;
- Payment integration;
- Settlement;
- Recovery and Subrogation;
- Salvage;
- closure and reopening;
- workflow boundaries;
- APIs;
- events;
- persistence;
- security;
- privacy;
- observability;
- operations;
- testing;
- migration;
- first motor-claims slice;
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
- `insurance-domain/07-endorsement-renewal-and-cancellation.md`

It precedes:

1. `insurance-domain/09-billing-payments-and-collections.md`
2. `insurance-domain/10-party-broker-and-commission.md`
3. `insurance-domain/11-insurance-api-and-event-catalogue.md`
4. `insurance-domain/12-insurance-integration-map.md`
5. `insurance-domain/13-regulatory-security-and-audit.md`
6. `insurance-domain/14-insurance-data-and-reporting.md`
7. `insurance-domain/15-insurance-test-strategy.md`
8. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on:

- Policy Administration;
- Party and Intermediary;
- Payment;
- Billing;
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
- File Storage;
- Search;
- Reporting;
- AI Gateway;
- OpenTelemetry;
- PostgreSQL;
- Redis;
- Kafka.

---

## 3. Audience

Primary readers include:

- Claims Domain Architects;
- claims product owners;
- claims operations leaders;
- adjusters;
- coverage specialists;
- fraud teams;
- legal and recovery teams;
- Policy Administration teams;
- Payment teams;
- document teams;
- backend engineers;
- workflow architects;
- API architects;
- event architects;
- integration architects;
- data architects;
- security architects;
- QA engineers;
- operations engineers;
- reporting teams;
- regulatory and audit teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- FNOL;
- claim registration;
- Claim Number;
- Loss Event;
- claimant roles;
- Claim Exposure;
- policy-time coverage inquiry;
- Coverage Assessment;
- liability assessment;
- reserve;
- reserve authority;
- investigation;
- fraud referral;
- service-provider assignment;
- repair and assessment references;
- documents;
- evidence;
- payment authorization;
- settlement;
- recovery;
- subrogation;
- salvage references;
- closure;
- reopening;
- APIs;
- events;
- persistence;
- security;
- operations;
- testing;
- migration;
- first motor-claims slice.

### 4.2 Out of Scope

- policy contract ownership;
- payment execution;
- general ledger;
- detailed medical adjudication;
- detailed legal-case management;
- catastrophe-management platform;
- reinsurance recovery;
- final fraud model;
- final repair-network vendor;
- final medical-provider integration;
- final user-interface design;
- final production capacity targets;
- final jurisdiction-specific claims law.

---

## 5. Architectural Objectives

The architecture shall:

1. Make Claims the authoritative owner of claim state.
2. Separate Claim, Loss Event, Exposure, Reserve, Authorization, Settlement, and Recovery.
3. Use Policy-time evidence for coverage analysis.
4. Support multiple claimants and multiple Exposures.
5. Preserve every material assessment and decision.
6. Support automatic and manual triage.
7. Support fraud referral without exposing restricted details broadly.
8. Support external service providers through governed integrations.
9. Separate payment authorization from payment execution.
10. Support reserve authority and approval.
11. Support closure only when business invariants are satisfied.
12. Support controlled reopening.
13. Preserve documents, evidence, reasons, and package versions.
14. Support multiple tenants, products, channels, and jurisdictions.
15. Use Workflow Runtime for coordination rather than claim truth.
16. Support operational resilience and case recovery.
17. Support phased motor-claims implementation.
18. Preserve clear boundaries for future advanced Claims capabilities.

---

# Part I — Context Boundaries

---

## 6. Claims Responsibilities

Claims owns:

- Claim;
- Claim Number;
- Claim Status;
- Loss Event;
- Claimant Role Snapshot;
- Claim Exposure;
- Exposure Status;
- Coverage Assessment;
- Liability Assessment;
- Damage Assessment Reference;
- Reserve;
- Reserve Change;
- Investigation;
- Fraud Referral Reference;
- Service Assignment;
- Claim Document Requirement;
- Claim Evidence;
- Claim Payment Authorization;
- Settlement;
- Recovery;
- Subrogation;
- Salvage Reference;
- Closure;
- Reopening;
- Claim Transition History.

---

## 7. Responsibilities Not Owned

Claims does not own:

- Policy;
- Policy Version;
- Product Definition;
- Rating;
- Invoice;
- Receivable;
- Payment transaction;
- bank settlement;
- general ledger;
- Party master;
- connector configuration;
- workflow history;
- external repair record;
- analytical fraud model;
- document template.

---

## 8. System-of-Record Matrix

| Business Fact | Authoritative Owner |
|---|---|
| Issued Policy and Coverage Snapshot | Policy Administration |
| Claim | Claims |
| Loss Event | Claims |
| Claim Exposure | Claims |
| Coverage Assessment | Claims |
| Reserve | Claims |
| Claim Payment Authorization | Claims |
| Payment transaction | Payment |
| Invoice and Receivable | Billing |
| Current Party | Party and Intermediary |
| Generated Claim document | Insurance Document |
| External service configuration | Integration Hub |
| Fraud model | Approved AI or Decision capability |
| Claim operational projection | Insurance Reporting |
| Platform audit action | Audit Service |

---

## 9. Context Interaction

```mermaid
flowchart LR
    Channel["Customer, Broker, or Staff Channel"]
    Claims["Claims"]
    Policy["Policy Administration"]
    Party["Party and Intermediary"]
    Workflow["Workflow Runtime"]
    Rules["Rule Runtime"]
    Decision["Decision Runtime"]
    Integration["Integration Hub"]
    Docs["Insurance Document"]
    Payment["Payment"]
    Reporting["Insurance Reporting"]
    AI["AI Gateway"]

    Channel --> Claims
    Claims --> Policy
    Claims --> Party
    Claims --> Workflow
    Claims --> Rules
    Claims --> Decision
    Claims --> Integration
    Claims --> Docs
    Claims --> Payment
    Claims --> Reporting
    Claims --> AI
```

---

# Part II — Claim Aggregate

---

## 10. Claim Definition

A Claim is the authoritative record of an insurer’s handling of a reported loss associated with one or more Policy facts.

A Claim may contain:

- one Loss Event;
- multiple claimant roles;
- multiple Claim Exposures;
- multiple Coverage Assessments;
- multiple Reserves;
- multiple investigations;
- multiple payment authorizations;
- multiple settlements;
- recoveries;
- documents;
- history.

A Claim is not:

- a Policy;
- a Claim form;
- a Payment;
- a workflow instance;
- an Invoice;
- a repair order;
- a fraud-model result.

---

## 11. Claim Aggregate Root

Canonical fields:

```text
claimId
claimNumber
tenantId
policyId
policyTermId
lossEventId
status
reportedAt
lossOccurredAt
currentPolicyVersionId
primaryClaimantRoleReference
exposureSummary
reserveSummary
settlementSummary
fraudStatus
assignedTeam
assignedAdjuster
createdAt
updatedAt
aggregateVersion
```

Optional fields:

```text
catastropheReference
externalClaimReference
brokerReference
jurisdiction
channel
language
```

---

## 12. Claim Invariants

The Claim aggregate shall enforce:

1. Tenant is mandatory and immutable.
2. Claim Number is unique within configured scope.
3. Loss occurred time is recorded or explicitly unknown.
4. Claim references a valid Policy or approved non-policy intake path.
5. Policy-time evidence is preserved.
6. Every Exposure belongs to the Claim.
7. Every Reserve belongs to one Exposure or approved Claim-level category.
8. Payment Authorization references an approved Exposure and purpose.
9. Payment execution cannot be marked complete by Claims without Payment confirmation.
10. Claim closure requires closure criteria.
11. Closed Claims reopen only through explicit command.
12. Historical Coverage Assessments remain immutable.
13. Fraud referral status does not expose restricted content to general users.
14. Every state change uses owned commands.
15. State and outbox event commit atomically.
16. Cross-tenant references are rejected.
17. Money includes currency.
18. Metadata-driven decisions preserve Package Evidence.
19. Claim status is not inferred solely from workflow state.
20. External provider records are references, not Claim truth.

---

# Part III — Claim Lifecycle

---

## 13. Claim Status

Recommended Claim statuses:

```text
REPORTED
REGISTERED
TRIAGE_PENDING
ACTIVE
INVESTIGATION_PENDING
PAYMENT_PENDING
PARTIALLY_SETTLED
SETTLED
RECOVERY_PENDING
CLOSED
REOPENED
DENIED
WITHDRAWN
VOIDED
```

The initial slice may use a controlled subset.

---

## 14. Claim Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> REPORTED
    REPORTED --> REGISTERED
    REGISTERED --> TRIAGE_PENDING
    TRIAGE_PENDING --> ACTIVE
    TRIAGE_PENDING --> DENIED

    ACTIVE --> INVESTIGATION_PENDING
    INVESTIGATION_PENDING --> ACTIVE

    ACTIVE --> PAYMENT_PENDING
    PAYMENT_PENDING --> PARTIALLY_SETTLED
    PAYMENT_PENDING --> SETTLED
    PARTIALLY_SETTLED --> PAYMENT_PENDING
    PARTIALLY_SETTLED --> SETTLED

    SETTLED --> RECOVERY_PENDING
    SETTLED --> CLOSED
    RECOVERY_PENDING --> CLOSED

    CLOSED --> REOPENED
    REOPENED --> ACTIVE

    REPORTED --> WITHDRAWN
    REGISTERED --> VOIDED
```

---

## 15. Claim Status Rules

- `REPORTED` may represent incomplete FNOL.
- `REGISTERED` means a Claim identity and number exist.
- `TRIAGE_PENDING` means classification and initial routing are incomplete.
- `ACTIVE` means at least one Exposure requires action.
- `INVESTIGATION_PENDING` indicates unresolved investigation work.
- `PAYMENT_PENDING` indicates approved or expected payment activity.
- `PARTIALLY_SETTLED` means some but not all Exposures are resolved.
- `SETTLED` means indemnity obligations are resolved, but recovery may remain.
- `CLOSED` requires closure criteria.
- `REOPENED` preserves prior closure evidence.
- `DENIED` requires Coverage or liability evidence.
- `VOIDED` applies to invalid duplicate or erroneous registration, not deletion.

---

## 16. Claim Status versus Exposure Status

Claim and Exposure statuses are separate.

Example:

```text
Claim Status: ACTIVE

Exposure 1 — Vehicle Damage: SETTLED
Exposure 2 — Bodily Injury: INVESTIGATION_PENDING
Exposure 3 — Third-Party Property: ACTIVE
```

The Claim remains active until closure rules are satisfied.

---

# Part IV — First Notification of Loss

---

## 17. FNOL Definition

First Notification of Loss is the initial intake of a reported event that may lead to a Claim.

FNOL may originate from:

- policyholder;
- insured;
- claimant;
- broker;
- agent;
- repair provider;
- medical provider;
- police or authority;
- partner;
- internal staff;
- external system.

---

## 18. FNOL Record

Canonical fields:

```text
fnolId
tenantId
reportedAt
reportedByType
reportedByReference
policyReference
lossOccurredAt
lossLocation
lossType
description
involvedParties
involvedObjects
injuryIndicator
emergencyIndicator
attachments
sourceChannel
status
contentHash
```

---

## 19. FNOL Lifecycle

Recommended statuses:

```text
DRAFT
SUBMITTED
VALIDATED
MATCHED
REGISTERED
REJECTED
DUPLICATE
ABANDONED
```

---

## 20. FNOL Validation

Validation includes:

- tenant;
- source authority;
- minimum loss details;
- Policy reference or search information;
- loss date;
- duplicate indicators;
- involved party information;
- emergency indicators;
- data classification;
- attachment safety;
- jurisdiction.

---

## 21. Policy Matching

Policy matching may use:

- Policy Number;
- Policyholder;
- insured object identifier;
- vehicle identification number;
- effective date;
- broker;
- external reference.

A match does not prove coverage.

Policy Administration remains authoritative.

---

## 22. Duplicate Detection

Duplicate indicators may include:

- Policy;
- loss date and time;
- loss location;
- involved insured object;
- claimant;
- external report reference;
- prior Claim Number;
- content similarity.

Duplicate detection produces a recommendation.

A user with authority makes the final decision where needed.

---

## 23. Emergency Triage

FNOL may trigger urgent handling for:

- bodily injury;
- unsafe property;
- road assistance;
- emergency accommodation;
- medical treatment;
- legal notification;
- catastrophe response.

Urgent service coordination may begin before final Coverage Assessment under explicit authority and reservation-of-rights policy.

---

# Part V — Claim Number Architecture

---

## 24. Claim Number Purpose

Claim Number is a human-facing operational reference.

It is separate from Claim ID.

---

## 25. Numbering Scope

Claim Number may be scoped by:

- tenant;
- operating company;
- jurisdiction;
- line of business;
- year;
- catastrophe event.

The format is configurable.

---

## 26. Number Allocation Rules

- concurrency-safe;
- idempotent;
- not reused;
- tenant-aware;
- failure-safe;
- auditable;
- independent from Claim ID;
- compatible with migration.

---

# Part VI — Loss Event

---

## 27. Loss Event Definition

Loss Event represents the event or occurrence that caused reported loss.

Canonical fields:

```text
lossEventId
occurredAt
reportedAt
location
eventType
peril
description
weatherReference
authorityReportReference
catastropheReference
externalReferences
contentHash
```

---

## 28. Event Types

Examples:

- collision;
- theft;
- fire;
- flood;
- vandalism;
- bodily injury;
- liability incident;
- weather event;
- accidental damage;
- travel disruption.

---

## 29. Multiple Claims per Loss Event

Some lines may allow multiple Claims to reference one Loss Event.

Examples:

- catastrophe;
- fleet event;
- multi-party liability event.

The initial motor slice may use one Loss Event per Claim.

---

# Part VII — Claimant and Party Roles

---

## 30. Claim Party Roles

Roles may include:

- reporter;
- claimant;
- insured;
- policyholder;
- driver;
- owner;
- injured person;
- third party;
- witness;
- payee;
- repair provider;
- medical provider;
- adjuster;
- legal representative;
- recovery target.

---

## 31. Party Snapshot

Claims may preserve:

```text
partyId
roleType
legalName
contactSnapshot
addressSnapshot
identifiers
relationshipToPolicy
relationshipToLoss
effectiveAt
```

The snapshot preserves case evidence.

Party and Intermediary owns current Party data.

---

## 32. Unknown Party

The model should support an unknown or partially known third party.

Unknown-party records must:

- remain clearly marked;
- avoid fake Party IDs;
- support later matching;
- preserve source evidence;
- prevent uncontrolled duplication.

---

# Part VIII — Claim Exposure

---

## 33. Exposure Definition

A Claim Exposure represents one potential insurer obligation arising from a Claim.

Examples:

- insured vehicle damage;
- third-party vehicle damage;
- bodily injury;
- medical benefit;
- property damage;
- towing;
- rental vehicle;
- legal defense;
- loss of use.

---

## 34. Exposure Aggregate or Entity

Initial recommendation:

> Model Claim as aggregate root with Claim Exposures as strongly controlled child entities, while allowing later extraction if volume, financial authority, or operational ownership requires it.

Every Exposure has its own:

- status;
- coverage reference;
- claimant role;
- Reserve;
- assessment;
- payment authorization;
- settlement.

---

## 35. Exposure Fields

Canonical fields:

```text
claimExposureId
claimId
exposureNumber
exposureType
claimantRoleReference
insuredObjectReference
coverageSnapshotReference
status
coverageAssessmentId
liabilityAssessmentReference
reserveSummary
settlementSummary
assignedOwner
createdAt
updatedAt
version
```

---

## 36. Exposure Status

Recommended values:

```text
OPEN
COVERAGE_PENDING
ASSESSMENT_PENDING
INVESTIGATION_PENDING
RESERVED
PAYMENT_PENDING
PARTIALLY_SETTLED
SETTLED
DENIED
CLOSED
REOPENED
```

---

## 37. Exposure Invariants

- Exposure belongs to one Claim.
- Exposure Type is explicit.
- claimant role is present where applicable.
- coverage reference or no-coverage reason is present.
- Reserve changes are versioned.
- Payment Authorization cannot exceed authority without approval.
- Settlement preserves evidence.
- closed Exposure reopens only through command.
- denied Exposure preserves Coverage Assessment.

---

# Part IX — Policy and Coverage Verification

---

## 38. Policy-Time Inquiry

Claims requests Policy Administration:

```text
GetPolicyCoverageAtLossTime
- policyId
- lossOccurredAt
- claimantPartyId
- insuredObjectReference
- requestedCoverageCode
```

---

## 39. Policy Response

Policy Administration returns:

```text
policyId
policyTermId
policyVersionId
policyStatusAtLossTime
policyVersionHash
partyRoleSnapshots
insuredObjectSnapshots
coverageSnapshots
limits
deductibles
exclusions
conditions
wordingReferences
packageEvidence
```

---

## 40. Contract Facts versus Coverage Decision

Policy Administration provides contract facts.

Claims evaluates:

- whether the loss facts fall within coverage;
- whether an exclusion applies;
- whether a condition was satisfied;
- whether claimant and insured object relationships are valid;
- whether a deductible applies;
- whether a limit constrains payment.

Claims owns the Coverage Assessment.

---

## 41. Coverage Assessment

Canonical fields:

```text
coverageAssessmentId
claimId
claimExposureId
policyId
policyTermId
policyVersionId
coverageSnapshotId
lossFactsHash
outcome
reasonCodes
limit
deductible
exclusionsApplied
conditionsApplied
assessedAt
assessedBy
decisionSource
packageEvidence
contentHash
```

---

## 42. Coverage Outcomes

Recommended outcomes:

```text
COVERED
PARTIALLY_COVERED
NOT_COVERED
PENDING_INFORMATION
REFERRED
RESERVATION_OF_RIGHTS
```

---

## 43. Coverage Assessment Immutability

A material reassessment creates a new Coverage Assessment version.

Prior assessments remain available.

Reassessment requires:

- new information;
- corrected Policy evidence;
- legal determination;
- investigation result;
- authorized review;
- reopening.

---

## 44. Reservation of Rights

Reservation of Rights allows investigation or assistance while coverage remains unresolved.

The record should include:

- reason;
- scope;
- notice;
- effective time;
- approval;
- document reference;
- affected Exposures.

---

# Part X — Triage and Assignment

---

## 45. Triage Purpose

Triage determines:

- severity;
- complexity;
- urgency;
- likely coverage;
- fraud indicators;
- service needs;
- skill requirement;
- authority level;
- routing.

---

## 46. Triage Result

Canonical fields:

```text
triageId
claimId
severity
complexity
urgency
injuryIndicator
fraudIndicator
serviceNeeds
recommendedTeam
recommendedWorkflow
reasonCodes
decisionSource
packageEvidence
createdAt
```

---

## 47. Triage Automation

Rule Runtime or Decision Runtime may evaluate triage.

Claims records the authoritative result.

High-impact triage outcomes may require human confirmation.

---

## 48. Assignment

Assignment may consider:

- tenant;
- jurisdiction;
- line of business;
- language;
- severity;
- complexity;
- authority;
- workload;
- specialty;
- conflict of interest.

---

# Part XI — Assessment and Investigation

---

## 49. Damage Assessment

Damage assessment may be:

- internal;
- external adjuster;
- repair provider;
- digital image assessment;
- engineering assessment;
- medical assessment;
- legal assessment.

Claims stores normalized result references and business conclusions.

---

## 50. Assessment Record

Canonical fields:

```text
assessmentId
claimId
exposureId
assessmentType
source
assessorReference
assessmentDate
estimatedAmount
currency
findings
evidenceReferences
status
contentHash
```

---

## 51. Investigation

Investigation may address:

- loss facts;
- liability;
- identity;
- causation;
- damage extent;
- prior damage;
- policy conditions;
- fraud indicators;
- legal issues;
- recovery opportunities.

---

## 52. Investigation Record

Canonical fields:

```text
investigationId
claimId
exposureId
investigationType
status
assignedInvestigator
questions
findings
evidenceReferences
startedAt
completedAt
restricted
```

---

## 53. Liability Assessment

Liability Assessment may determine:

- insured liability;
- third-party liability;
- shared liability;
- unresolved liability;
- percentage allocation;
- defense requirement.

Liability result is distinct from Coverage Assessment.

---

# Part XII — Fraud Referral

---

## 54. Fraud Referral Purpose

Fraud Referral records the need for specialized review.

It does not itself determine fraud.

---

## 55. Fraud Referral Fields

```text
fraudReferralId
claimId
exposureId
triggerSource
reasonCodes
riskLevel
status
referredAt
restrictedCaseReference
outcomeReference
```

---

## 56. Fraud Sources

Possible sources:

- rule;
- model;
- adjuster;
- external data;
- duplicate detection;
- prior claim pattern;
- document inconsistency.

---

## 57. Fraud Data Boundary

Detailed fraud investigation data may belong in a restricted fraud capability.

General Claims users receive only:

- referral status;
- operational restriction;
- approved next action;
- limited reason category.

---

## 58. AI and Fraud

AI may assist with:

- anomaly detection;
- document comparison;
- pattern identification;
- case summarization.

AI shall not autonomously:

- deny a Claim;
- accuse a Party of fraud;
- authorize surveillance;
- release restricted evidence;
- alter Reserve or Payment Authorization.

---

# Part XIII — Reserve Architecture

---

## 59. Reserve Definition

A Reserve is an estimate of expected Claim cost.

Reserve is not:

- an Invoice;
- a Payment;
- a Settlement;
- a General Ledger posting;
- final liability.

---

## 60. Reserve Types

Examples:

```text
INDEMNITY
EXPENSE
LEGAL
MEDICAL
RECOVERY_OFFSET
```

The final catalogue is line and jurisdiction specific.

---

## 61. Reserve Fields

Canonical fields:

```text
reserveId
claimId
claimExposureId
reserveType
amount
currency
effectiveAt
reasonCode
calculationReference
authorityLevel
approvedBy
versionNumber
createdAt
supersedesReserveId
```

---

## 62. Reserve Changes

Reserve changes are append-only.

A new Reserve version is created for:

- initial estimate;
- assessment update;
- payment authorization;
- settlement;
- recovery expectation;
- closure;
- reopening.

---

## 63. Reserve Authority

Authority may depend on:

- amount;
- currency;
- exposure type;
- claim severity;
- user role;
- jurisdiction;
- tenant;
- fraud status;
- legal status.

High Reserve changes may require dual approval.

---

## 64. Reserve Summary

Claim and Exposure may expose derived summaries:

- current Reserve;
- cumulative approved payments;
- outstanding authorized amount;
- estimated recovery;
- net expected cost.

Derived summaries are not a replacement for Reserve history.

---

# Part XIV — Service Provider Assignment

---

## 65. Service Types

Potential services:

- towing;
- roadside assistance;
- repair;
- inspection;
- appraisal;
- medical assessment;
- legal defense;
- temporary accommodation;
- replacement vehicle;
- salvage;
- investigation.

---

## 66. Service Assignment

Canonical fields:

```text
serviceAssignmentId
claimId
exposureId
serviceType
providerPartyId
connectorReference
status
requestedAt
acceptedAt
completedAt
externalAssignmentReference
serviceEvidence
```

---

## 67. Integration Boundary

Claims issues canonical service requests.

Integration Hub translates to provider-specific operations.

External provider state does not become the Claim lifecycle automatically.

---

## 68. Service Completion

Service completion may update:

- assessment;
- repair estimate;
- document evidence;
- payment recommendation;
- claimant communication.

A provider cannot approve Claim payment.

---

# Part XV — Documents and Evidence

---

## 69. Claim Documents

Possible documents:

- FNOL confirmation;
- document request;
- reservation-of-rights letter;
- coverage decision letter;
- denial letter;
- settlement offer;
- release;
- payment authorization notice;
- repair authorization;
- recovery notice;
- closure letter.

---

## 70. Document Requirements

Document requirements may depend on:

- claim type;
- exposure;
- jurisdiction;
- severity;
- coverage;
- claimant role;
- investigation;
- payment amount.

Decision Runtime may determine requirements.

Claims owns the requirement record.

---

## 71. Claim Evidence

Evidence may include:

- photographs;
- videos;
- police report;
- repair estimate;
- medical report;
- witness statement;
- invoices;
- ownership documents;
- correspondence;
- digital signature;
- external data result.

---

## 72. Evidence Record

Canonical fields:

```text
claimEvidenceId
claimId
exposureId
evidenceType
fileReference
source
receivedAt
classification
hash
retentionPolicy
restricted
verificationStatus
```

---

## 73. Evidence Integrity

Evidence controls include:

- file hash;
- malware scanning;
- immutable archive reference;
- chain of custody;
- access audit;
- classification;
- retention;
- legal hold.

---

# Part XVI — Claim Payment Authorization

---

## 74. Payment Authorization Definition

Claim Payment Authorization is an approved instruction that a payment may be executed for a Claim purpose.

It is not the Payment transaction.

---

## 75. Authorization Fields

```text
claimPaymentAuthorizationId
claimId
exposureId
payeePartyId
payeeRole
purpose
amount
currency
deductibleApplied
otherAdjustments
authorityLevel
status
approvedBy
approvedAt
paymentRequestId
idempotencyKey
```

---

## 76. Authorization Status

Recommended values:

```text
DRAFT
APPROVAL_PENDING
APPROVED
PAYMENT_REQUESTED
PARTIALLY_PAID
PAID
REJECTED
CANCELLED
REVERSED
```

`PAID` requires confirmation from Payment.

---

## 77. Authorization Preconditions

- Coverage Assessment supports payment.
- liability decision is sufficient where required.
- payee identity and authority are verified.
- amount is within limit and authority.
- deductible and prior payments are considered.
- sanctions or compliance checks pass where required.
- settlement or invoice evidence exists where required.
- idempotency key is valid.

---

## 78. Payment Request

Claims sends:

```text
ExecuteClaimPayment
- paymentRequestId
- claimPaymentAuthorizationId
- claimId
- exposureId
- payeePartyId
- amount
- currency
- purpose
- paymentMethodReference
- authorizationHash
- idempotencyKey
```

Payment owns:

- provider interaction;
- payment status;
- reversal;
- reconciliation;
- execution evidence.

---

## 79. Payment Confirmation

Payment returns:

- Payment ID;
- status;
- provider reference;
- paid amount;
- paid time;
- failure reason;
- reversal reference.

Claims updates authorization status through an owned command or idempotent event consumer.

---

## 80. Partial Payment

Partial payments are supported when:

- authority allows;
- settlement permits;
- remaining obligation is explicit;
- Reserve is updated;
- payment allocation is preserved.

---

# Part XVII — Settlement

---

## 81. Settlement Definition

Settlement records the agreed resolution of one or more Claim Exposures.

---

## 82. Settlement Fields

```text
settlementId
claimId
exposureId
settlementType
agreedAmount
currency
terms
agreedAt
agreedBy
releaseReference
paymentAuthorizationReferences
status
contentHash
```

---

## 83. Settlement Types

Examples:

- cash settlement;
- repair settlement;
- replacement;
- medical settlement;
- liability settlement;
- structured settlement;
- denial with release;
- no-payment closure.

---

## 84. Settlement Approval

Approval may require:

- authority;
- legal review;
- claimant acceptance;
- release;
- coverage;
- liability;
- reserve;
- fraud clearance;
- compliance clearance.

---

## 85. Settlement versus Payment

Settlement records the business agreement.

Payment executes monetary obligations.

A Settlement may exist before payment completion.

---

# Part XVIII — Recovery, Subrogation, and Salvage

---

## 86. Recovery

Recovery represents amounts expected or received from another source.

Sources may include:

- responsible third party;
- other insurer;
- salvage;
- overpayment recovery;
- deductible recovery;
- legal recovery.

---

## 87. Recovery Fields

```text
recoveryId
claimId
exposureId
recoveryType
targetPartyId
expectedAmount
currency
recoveredAmount
status
legalReference
paymentReference
```

---

## 88. Subrogation

Subrogation records insurer rights to pursue recovery after payment.

Canonical fields:

```text
subrogationId
claimId
exposureId
legalBasis
targetPartyId
status
assignedOwner
recoveryReferences
evidence
```

---

## 89. Salvage

Salvage may be tracked through a reference to:

- vehicle;
- property;
- external salvage provider;
- estimated value;
- disposal status;
- recovery amount.

The initial slice may defer full salvage management.

---

# Part XIX — Closure and Reopening

---

## 90. Claim Closure

Closure criteria may include:

- all Exposures closed or denied;
- payment obligations resolved or transferred to tracked outstanding work;
- Reserves reduced appropriately;
- required documents complete;
- fraud and legal holds resolved;
- recovery status handled according to policy;
- closure reason;
- authority;
- final communication.

---

## 91. Closure Record

```text
claimClosureId
claimId
closureReason
closedAt
closedBy
outstandingRecoveryAllowed
outstandingLegalAllowed
finalReserveSummary
finalPaymentSummary
evidenceReferences
```

---

## 92. Reopening

Reopening may occur due to:

- new evidence;
- additional damage;
- reopened injury;
- payment issue;
- legal development;
- recovery issue;
- correction;
- regulatory direction.

---

## 93. Reopening Command

```text
ReopenClaim
- claimId
- closureId
- reasonCode
- newEvidenceReferences
- requestedBy
- authority
- idempotencyKey
```

Reopening preserves prior closure history.

---

# Part XX — Workflow Architecture

---

## 94. Workflow Use Cases

Workflow Runtime may coordinate:

- FNOL completion;
- triage;
- adjuster assignment;
- document collection;
- external assessment;
- fraud referral;
- repair assignment;
- medical review;
- payment approval;
- legal review;
- recovery;
- closure;
- reopening.

---

## 95. Workflow Boundaries

Workflow Runtime shall not:

- own Claim status;
- create Reserve directly;
- approve payment directly;
- decide coverage;
- close Claim directly;
- mutate Claims tables;
- expose restricted fraud data;
- replace Claim history.

Every business transition occurs through Claims commands.

---

## 96. Human Tasks

Human tasks may include:

- coverage review;
- liability review;
- reserve approval;
- settlement approval;
- fraud review;
- medical review;
- legal review;
- payment approval;
- reopening approval.

Task completion invokes an owned Claims command.

---

## 97. Workflow Determinism

Temporal workflows shall:

- remain deterministic;
- perform I/O through Activities;
- use stable Claim and Exposure identifiers;
- support replay;
- version long-running workflows;
- define retries and timeouts;
- preserve correlation;
- handle cancellation and compensation;
- avoid loading mutable Product Studio drafts.

---

# Part XXI — APIs

---

## 98. FNOL APIs

Representative endpoints:

```text
POST /api/insurance-claims/v1/fnol
GET  /api/insurance-claims/v1/fnol/{fnolId}
POST /api/insurance-claims/v1/fnol/{fnolId}/commands/save-draft
POST /api/insurance-claims/v1/fnol/{fnolId}/commands/submit
POST /api/insurance-claims/v1/fnol/{fnolId}/commands/validate
POST /api/insurance-claims/v1/fnol/{fnolId}/commands/register-claim
POST /api/insurance-claims/v1/fnol/{fnolId}/commands/mark-duplicate
```

---

## 99. Claim APIs

Representative endpoints:

```text
POST /api/insurance-claims/v1/claims
GET  /api/insurance-claims/v1/claims/{claimId}
GET  /api/insurance-claims/v1/claims
GET  /api/insurance-claims/v1/claims/by-number/{claimNumber}
GET  /api/insurance-claims/v1/claims/{claimId}/history
GET  /api/insurance-claims/v1/claims/{claimId}/evidence
GET  /api/insurance-claims/v1/claims/{claimId}/documents
GET  /api/insurance-claims/v1/claims/{claimId}/financial-summary
```

---

## 100. Claim Command APIs

Representative endpoints:

```text
POST /api/insurance-claims/v1/claims/{claimId}/commands/triage
POST /api/insurance-claims/v1/claims/{claimId}/commands/assign
POST /api/insurance-claims/v1/claims/{claimId}/commands/add-exposure
POST /api/insurance-claims/v1/claims/{claimId}/commands/assess-coverage
POST /api/insurance-claims/v1/claims/{claimId}/commands/create-investigation
POST /api/insurance-claims/v1/claims/{claimId}/commands/refer-fraud
POST /api/insurance-claims/v1/claims/{claimId}/commands/assign-service
POST /api/insurance-claims/v1/claims/{claimId}/commands/set-reserve
POST /api/insurance-claims/v1/claims/{claimId}/commands/authorize-payment
POST /api/insurance-claims/v1/claims/{claimId}/commands/record-settlement
POST /api/insurance-claims/v1/claims/{claimId}/commands/create-recovery
POST /api/insurance-claims/v1/claims/{claimId}/commands/close
POST /api/insurance-claims/v1/claims/{claimId}/commands/reopen
POST /api/insurance-claims/v1/claims/{claimId}/commands/withdraw
POST /api/insurance-claims/v1/claims/{claimId}/commands/void
```

---

## 101. Exposure APIs

Representative endpoints:

```text
GET  /api/insurance-claims/v1/claims/{claimId}/exposures
GET  /api/insurance-claims/v1/exposures/{exposureId}
POST /api/insurance-claims/v1/exposures/{exposureId}/commands/assess
POST /api/insurance-claims/v1/exposures/{exposureId}/commands/set-reserve
POST /api/insurance-claims/v1/exposures/{exposureId}/commands/authorize-payment
POST /api/insurance-claims/v1/exposures/{exposureId}/commands/settle
POST /api/insurance-claims/v1/exposures/{exposureId}/commands/close
POST /api/insurance-claims/v1/exposures/{exposureId}/commands/reopen
```

---

## 102. API Requirements

All APIs require:

- authentication;
- tenant validation;
- object-level authorization;
- permission;
- correlation;
- idempotency for commands;
- optimistic concurrency;
- standard errors;
- OpenAPI;
- audit;
- bounded pagination;
- field-level security;
- evidence-access controls.

---

## 103. Error Codes

Representative error codes:

```text
FNOL_NOT_FOUND
FNOL_INVALID_STATE
FNOL_DUPLICATE_SUSPECTED
CLAIM_NOT_FOUND
CLAIM_NUMBER_NOT_FOUND
CLAIM_INVALID_STATE
CLAIM_VERSION_CONFLICT
CLAIM_ALREADY_REGISTERED
POLICY_NOT_EFFECTIVE_AT_LOSS_TIME
POLICY_COVERAGE_EVIDENCE_UNAVAILABLE
CLAIM_EXPOSURE_NOT_FOUND
COVERAGE_ASSESSMENT_REQUIRED
RESERVE_AUTHORITY_EXCEEDED
PAYMENT_AUTHORIZATION_INVALID
PAYMENT_CONFIRMATION_MISMATCH
CLAIM_CLOSURE_CRITERIA_NOT_MET
CLAIM_REOPEN_NOT_PERMITTED
FRAUD_ACCESS_DENIED
TENANT_ACCESS_DENIED
```

---

# Part XXII — Events

---

## 104. FNOL Events

Representative events:

```text
FnolCreated
FnolSubmitted
FnolValidated
FnolMatchedToPolicy
FnolDuplicateDetected
ClaimRegistrationRequested
```

---

## 105. Claim Events

Representative events:

```text
ClaimRegistered
ClaimTriaged
ClaimAssigned
ClaimStatusChanged
ClaimDenied
ClaimWithdrawn
ClaimClosed
ClaimReopened
ClaimVoided
```

---

## 106. Exposure and Coverage Events

Representative events:

```text
ClaimExposureCreated
ClaimExposureStatusChanged
CoverageAssessmentRecorded
CoverageAssessmentRevised
ReservationOfRightsRecorded
LiabilityAssessmentRecorded
```

---

## 107. Financial Claim Events

Representative events:

```text
ClaimReserveEstablished
ClaimReserveChanged
ClaimPaymentAuthorized
ClaimPaymentRequested
ClaimPaymentConfirmed
ClaimPaymentFailed
ClaimSettlementRecorded
ClaimRecoveryCreated
ClaimRecoveryReceived
```

---

## 108. Investigation and Service Events

Representative events:

```text
ClaimInvestigationCreated
ClaimInvestigationCompleted
ClaimFraudReferralCreated
ClaimServiceAssigned
ClaimServiceCompleted
ClaimDocumentRequested
ClaimEvidenceReceived
```

---

## 109. Event Content

Events include:

- event ID;
- event type;
- version;
- tenant ID;
- Claim ID;
- Claim Number where permitted;
- Exposure ID where applicable;
- status;
- amount summary where permitted;
- currency;
- occurred time;
- effective time;
- correlation;
- causation;
- reason codes;
- limited references.

Events shall not contain:

- unrestricted medical data;
- unrestricted fraud data;
- full Policy Snapshot;
- full Claim evidence;
- payment credentials;
- package bytes;
- full legal notes;
- full document content.

---

## 110. Event Ordering

Ordering should be preserved by Claim ID where required.

Consumers shall be idempotent.

Events are not a substitute for authoritative Claim inquiry.

---

# Part XXIII — Data Architecture

---

## 111. Persistence Ownership

Suggested PostgreSQL schema:

```text
insurance_claims
```

Core tables:

- fnol;
- fnol_party;
- fnol_object;
- claim;
- claim_loss_event;
- claim_party_role_snapshot;
- claim_exposure;
- coverage_assessment;
- liability_assessment;
- claim_reserve;
- reserve_change;
- claim_investigation;
- fraud_referral_reference;
- service_assignment;
- claim_evidence;
- claim_document_reference;
- claim_payment_authorization;
- claim_payment_reference;
- settlement;
- recovery;
- subrogation;
- claim_closure;
- claim_reopening;
- claim_transition;
- claim_number_allocation;
- claim_idempotency;
- claim_outbox.

---

## 112. Claim Table

Representative fields:

```text
claim_id
tenant_id
claim_number
policy_id
policy_term_id
loss_event_id
status
reported_at
loss_occurred_at
current_policy_version_id
assigned_team
assigned_adjuster
fraud_status
aggregate_version
created_at
updated_at
```

---

## 113. Exposure Table

Representative fields:

```text
claim_exposure_id
claim_id
exposure_number
exposure_type
claimant_party_id
insured_object_reference
coverage_snapshot_reference
status
current_coverage_assessment_id
aggregate_version
created_at
updated_at
```

---

## 114. Reserve Table

Representative fields:

```text
reserve_id
claim_id
claim_exposure_id
reserve_type
amount
currency
effective_at
reason_code
authority_level
approved_by
version_number
supersedes_reserve_id
created_at
```

---

## 115. Payment Authorization Table

Representative fields:

```text
claim_payment_authorization_id
claim_id
claim_exposure_id
payee_party_id
purpose
amount
currency
status
authority_level
approved_by
approved_at
payment_request_id
aggregate_version
```

---

## 116. JSON Use

JSON may be used for:

- immutable FNOL detail;
- line-specific Loss Event detail;
- assessment evidence;
- external normalized references;
- restricted analytical evidence;
- immutable decision evidence.

JSON shall not replace:

- status;
- tenant;
- identifiers;
- money;
- currency;
- effective dates;
- primary relationships;
- Reserve history;
- Payment Authorization;
- lifecycle transitions.

---

## 117. Constraints

Important constraints:

- Claim Number unique by configured tenant scope.
- Exposure Number unique by Claim.
- every Exposure belongs to Claim.
- every Reserve belongs to Claim and approved Exposure scope.
- one current Coverage Assessment per Exposure and assessment version.
- Payment Request unique per Authorization.
- one active closure record.
- Reopening references closure.
- tenant immutable.
- idempotency unique by tenant and command.
- historical assessments and Reserves immutable.

---

## 118. Indexes

Important indexes:

- tenant and Claim Number;
- Policy and loss date;
- status and assigned team;
- assigned adjuster;
- Exposure status;
- Coverage Assessment outcome;
- Reserve authority queue;
- Payment Authorization status;
- fraud referral status;
- service assignment status;
- outbox status and age;
- idempotency key.

Sensitive fields require controlled indexing.

---

## 119. Transaction Boundaries

One transaction should include:

- Claim or Exposure state change;
- lifecycle transition;
- local evidence reference;
- idempotency result;
- outbox event.

Calls to Policy, Payment, Integration Hub, Document Service, and external systems occur outside the aggregate transaction through application orchestration or durable workflow Activities.

---

# Part XXIV — Security and Privacy

---

## 120. Authorization Permissions

Potential permissions:

```text
claims:fnol-create
claims:create
claims:read
claims:update
claims:triage
claims:assign
claims:coverage-assess
claims:reserve-set
claims:reserve-approve
claims:investigate
claims:fraud-refer
claims:payment-authorize
claims:settle
claims:recover
claims:close
claims:reopen
claims:evidence-read
claims:restricted-read
claims:support-read
```

---

## 121. Object-Level Authorization

Access may depend on:

- tenant;
- Claim relationship;
- Policy relationship;
- assigned team;
- assigned adjuster;
- authority level;
- claimant relationship;
- broker servicing authority;
- jurisdiction;
- support session;
- data classification;
- fraud restriction;
- legal hold.

---

## 122. Sensitive Claims Data

Claims may contain:

- medical information;
- injury information;
- fraud indicators;
- legal advice;
- government identifiers;
- photographs;
- financial details;
- payment details;
- witness details;
- third-party personal data.

Controls include:

- field classification;
- encryption;
- masking;
- purpose-based access;
- restricted roles;
- export controls;
- limited logging;
- data-loss prevention;
- support restrictions;
- retention and legal hold;
- non-production sanitization.

---

## 123. Fraud Access

Fraud data access shall be:

- role-restricted;
- case-specific;
- reason-based;
- audited;
- masked outside fraud teams;
- absent from general events and dashboards.

---

## 124. Medical Data Access

Medical data requires:

- explicit purpose;
- least privilege;
- role restriction;
- audit;
- limited sharing;
- jurisdictional retention;
- specialized masking.

---

## 125. Broker Access

Broker access may be limited to:

- Claims related to serviced Policies;
- permitted status and document views;
- customer-authorized information;
- non-restricted notes.

Broker access does not include internal fraud, legal, or Reserve details unless explicitly authorized.

---

## 126. Support Access

Support access shall be:

- time-bound;
- tenant-scoped;
- reason-based;
- read-only by default;
- masked;
- audited;
- revocable.

---

# Part XXV — Observability and Operations

---

## 127. Metrics

Recommended metrics:

```text
insurance_claims_registered_total
insurance_claims_active
insurance_claim_registration_duration_seconds
insurance_claim_triage_duration_seconds
insurance_claim_exposures_total
insurance_claim_coverage_assessment_duration_seconds
insurance_claim_reserve_changes_total
insurance_claim_payment_authorizations_total
insurance_claim_payment_failures_total
insurance_claim_closures_total
insurance_claim_reopens_total
insurance_claim_fraud_referrals_total
insurance_claim_outbox_backlog
```

---

## 128. Business Metrics

Measure:

- Claim frequency;
- Claim severity;
- average time to registration;
- average time to coverage decision;
- average time to first Reserve;
- average time to settlement;
- closure rate;
- reopening rate;
- denial rate;
- fraud referral rate;
- payment cycle time;
- recovery rate;
- exposure count per Claim.

Metrics remain tenant-scoped and privacy-aware.

---

## 129. Dashboards

Recommended dashboards:

- FNOL and Registration;
- Active Claims;
- Triage and Assignment;
- Coverage Assessment;
- Reserve Authority;
- Payment Authorization;
- Settlement;
- Fraud Referral;
- Service Provider Activity;
- Recovery and Subrogation;
- Closure and Reopening;
- Tenant Impact;
- Security and Restricted Access.

---

## 130. Alerts

Alert on:

- Claim registration failure spike;
- Policy coverage inquiry failure;
- unassigned severe Claims;
- Coverage Assessment backlog;
- Reserve authority queue delay;
- unusual Reserve change rate;
- Payment Authorization failure;
- Payment confirmation mismatch;
- fraud-referral access anomaly;
- service-provider backlog;
- outbox backlog;
- cross-tenant denial spike;
- sensitive-data logging detection;
- closed Claim with open Exposure.

---

## 131. Runbooks

Required runbooks:

- FNOL unavailable;
- duplicate Claim investigation;
- Policy coverage inquiry unavailable;
- Claim registration failure;
- Reserve mismatch;
- payment confirmation mismatch;
- service provider unavailable;
- fraud access incident;
- evidence-integrity issue;
- closed Claim with unresolved Exposure;
- reopening dispute;
- outbox backlog;
- search projection lag;
- cross-tenant access incident;
- migration discrepancy.

---

# Part XXVI — Testing Strategy

---

## 132. Unit Tests

Test:

- Claim lifecycle;
- Exposure lifecycle;
- Coverage Assessment outcomes;
- Reserve versioning;
- authority checks;
- Payment Authorization;
- closure criteria;
- reopening;
- duplicate handling;
- Claim Numbering;
- reason-code requirements;
- policy-time selection binding.

---

## 133. Aggregate Tests

Test:

- register Claim;
- add Exposure;
- record Coverage Assessment;
- set Reserve;
- update Reserve;
- create Investigation;
- refer fraud;
- assign service;
- authorize payment;
- record payment confirmation;
- record Settlement;
- create Recovery;
- close Claim;
- reopen Claim;
- reject invalid transitions.

---

## 134. Repository Tests

Use PostgreSQL through Testcontainers to verify:

- tenant predicates;
- unique Claim Number;
- optimistic locking;
- immutable assessments;
- Reserve history;
- Payment Authorization uniqueness;
- closure and reopening constraints;
- idempotency;
- outbox atomicity;
- migrations;
- indexes.

---

## 135. Contract Tests

Cover:

- Policy coverage-at-time inquiry;
- Party snapshots;
- Payment execution;
- Integration Hub service assignment;
- Document generation;
- Notification;
- fraud Decision Runtime;
- Rule Runtime;
- Search projection;
- Reporting events.

---

## 136. Security Tests

Attempt:

- cross-tenant Claim access;
- broker without servicing authority;
- unauthorized Reserve change;
- unauthorized payment approval;
- restricted fraud access;
- restricted medical access;
- altered Payment Authorization hash;
- forged Policy evidence;
- direct workflow mutation;
- support-session abuse;
- sensitive event leakage.

---

## 137. Performance Tests

Measure:

- FNOL save;
- Claim registration;
- current Claim inquiry;
- Claim search;
- Exposure creation;
- Reserve update;
- coverage query;
- Payment Authorization;
- concurrent updates;
- high-volume catastrophe-like registration;
- document upload;
- event publishing.

---

## 138. Resilience Tests

Simulate:

- Policy Administration unavailable;
- Payment unavailable;
- Integration Hub unavailable;
- Document Service unavailable;
- Kafka unavailable;
- Redis unavailable;
- Search unavailable;
- workflow-worker restart;
- database failover;
- external assessment delay.

Claim correctness shall not depend on Redis, Search, or external provider availability.

---

## 139. End-to-End Motor Claim Scenario

1. Submit FNOL for one active motor Policy.
2. Match Policy and identify Policy Version effective at loss time.
3. Register Claim and allocate Claim Number.
4. Create vehicle-damage Exposure.
5. Record Coverage Assessment.
6. Set initial Reserve.
7. Assign mock repair assessment.
8. Receive assessment result.
9. Update Reserve.
10. Record Settlement.
11. Authorize payment.
12. Execute payment through Payment.
13. Receive payment confirmation.
14. close Exposure.
15. close Claim.
16. verify documents, evidence, events, logs, metrics, and traces.
17. reopen Claim with new evidence and verify preserved closure history.

---

## 140. Architecture Fitness Functions

Automated controls should verify:

1. Claims does not import Product Studio draft modules.
2. Claims uses Policy-time evidence, not current Product metadata.
3. Claim, Exposure, Reserve, Authorization, Payment, and Settlement are separate types.
4. Workflow cannot mutate Claims tables.
5. Payment cannot decide Claim coverage.
6. Claims cannot mark payment complete without Payment confirmation.
7. Every Reserve change creates history.
8. closed Claim cannot contain open Exposure unless an explicit exception exists.
9. Reopening preserves closure history.
10. Coverage Assessment preserves Policy Version ID and hash.
11. sensitive fraud and medical data are absent from unrestricted events and logs.
12. state and outbox commit atomically.
13. every command is idempotent.
14. Money includes currency.
15. external provider DTOs remain outside domain packages.
16. Claim Number is separate from Claim ID.
17. Party master and Claim Party Snapshot are separate.
18. Payment Authorization requires authority evidence.
19. generated documents reference Claim and source assessment evidence.
20. cross-context persistence types are not imported.

---

# Part XXVII — Migration and Coexistence

---

## 141. Legacy Claims Migration

Legacy Claims may be migrated through:

- source inventory;
- canonical mapping;
- Claim ID assignment;
- Claim Number preservation;
- Policy reference;
- Loss Event reconstruction;
- Exposure reconstruction;
- Reserve history;
- payment history references;
- document references;
- closure and reopening history;
- migration evidence.

---

## 142. Migration Modes

Possible modes:

- active Claims only;
- full Claim history;
- summary history plus active Exposures;
- read-only legacy history;
- coexistence;
- claim-by-claim migration.

---

## 143. Incomplete Legacy Data

When source data is incomplete:

- preserve source fields;
- mark reconstruction confidence;
- avoid inventing Coverage Assessments;
- preserve documents;
- preserve payment references;
- document limitations;
- route sensitive cases for review.

---

## 144. Coexistence Rules

During coexistence:

- one system is authoritative per Claim;
- new actions route to the authoritative system;
- events synchronize read models;
- duplicate payments are prevented;
- Claim Number mappings are explicit;
- policy-time inquiry source is defined;
- migration cutover is auditable.

---

# Part XXVIII — First Motor Claims Slice

---

## 145. Slice Objective

The first Claims slice should prove Claim registration, coverage evidence, Reserve, service assessment, Payment Authorization, and closure for one motor product.

---

## 146. Slice Scope

Support:

- one tenant;
- one motor Policy;
- one Policy Version at loss time;
- one FNOL channel;
- one claimant;
- one insured vehicle;
- one vehicle-damage Exposure;
- one Coverage Assessment;
- one Reserve type;
- one mock repair assessment;
- one Settlement;
- one Payment Authorization;
- one Payment confirmation;
- one closure;
- one reopening.

---

## 147. Initial Claim Statuses

Pilot statuses:

```text
REPORTED
REGISTERED
ACTIVE
PAYMENT_PENDING
SETTLED
CLOSED
REOPENED
DENIED
VOIDED
```

---

## 148. Initial Exposure Types

Initial scope:

```text
INSURED_VEHICLE_DAMAGE
```

Future slices may add:

- third-party property damage;
- bodily injury;
- towing;
- rental vehicle;
- legal expense.

---

## 149. Initial Coverage Assessment

The pilot shall evaluate:

- Policy active at loss time;
- collision or comprehensive coverage present;
- insured vehicle match;
- deductible;
- limit;
- applicable exclusion;
- reason codes;
- Policy Version evidence.

---

## 150. Initial Reserve

Use one Indemnity Reserve in the Policy currency.

Test:

- initial Reserve;
- increased Reserve;
- reduced Reserve;
- authority threshold;
- history.

---

## 151. Initial Service Assignment

Use one mock repair-assessment connector.

The connector returns:

- assessment reference;
- estimated repair amount;
- total-loss indicator;
- evidence reference.

Claims records the normalized result.

---

## 152. Initial Payment Flow

Support:

- one approved payee;
- one currency;
- one Settlement;
- one Payment Authorization;
- one mock Payment execution;
- confirmation;
- failure and retry.

---

## 153. Pilot Exclusions

Exclude:

- bodily injury;
- complex liability;
- medical data;
- production fraud investigation;
- catastrophe;
- multiple currencies;
- multiple simultaneous Exposures;
- salvage;
- subrogation;
- complex legal settlement;
- reinsurance;
- autonomous AI decisions.

---

## 154. Pilot Exit Criteria

- FNOL registers exactly one Claim.
- Claim Number is unique.
- Policy Version at loss time is preserved.
- Coverage Assessment is explainable.
- Exposure is separately managed.
- Reserve history is immutable.
- service assignment uses Integration Hub contract.
- Settlement is separate from Payment.
- Payment Authorization is idempotent.
- Payment confirmation updates Claim correctly.
- closure criteria are enforced.
- reopening preserves prior closure.
- tenant isolation passes.
- observability and runbooks work.
- business owner accepts the result.

---

# Part XXIX — Risks and Trade-Offs

---

## 155. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-CLM-001 | Claims uses current Product metadata | Incorrect coverage decision | Policy-time evidence |
| INS-CLM-002 | Workflow owns Claim state | Hidden business truth | Claim aggregate commands |
| INS-CLM-003 | Claim and Exposure are merged | Weak multi-obligation handling | Explicit Exposure model |
| INS-CLM-004 | Reserve and Payment are merged | Financial control failure | Separate Reserve and Authorization |
| INS-CLM-005 | External provider owns Claim truth | Vendor lock-in and inconsistency | Canonical service assignment |
| INS-CLM-006 | Fraud details leak broadly | Legal and privacy risk | Restricted fraud boundary |
| INS-CLM-007 | Claim closes with open Exposures | Operational loss | Closure invariants |
| INS-CLM-008 | Reopening overwrites closure history | Audit failure | Explicit Reopening record |
| INS-CLM-009 | Payment is executed without authority | Financial loss | Claim Payment Authorization |
| INS-CLM-010 | Reserve changes lack history | Reporting and audit error | Append-only Reserve versions |
| INS-CLM-011 | Medical data enters ordinary logs | Privacy breach | classification and redaction |
| INS-CLM-012 | Pilot expands into full Claims platform | Delivery delay | narrow motor-damage slice |

---

## 156. Trade-Offs

### 156.1 Claim Aggregate Size versus Transactional Control

A Claim with multiple Exposures may become large.

Initial strong aggregate control simplifies correctness, while later extraction may be justified for scale.

### 156.2 Detailed Evidence versus Storage

Claims evidence creates significant storage and retention obligations.

Evidence is required for legal, operational, fraud, and regulatory reliability.

### 156.3 Automation versus Human Judgment

Automation improves triage and document processing.

Coverage, fraud, high Reserve, and Settlement decisions remain governed.

### 156.4 Synchronous Policy Inquiry versus Resilience

Policy-time inquiry is essential for coverage.

Claims should cache only verified evidence within the Claim, not depend continuously on Policy availability.

### 156.5 Separate Authorization and Payment versus Simplicity

Separation adds coordination.

It prevents Claims from becoming a money-movement system and supports financial controls.

---

# Part XXX — Confirmed Decisions

---

## 157. Architecture Decisions

This document confirms:

1. Claims owns Claim state and financial exposure.
2. Claim, Loss Event, Exposure, Coverage Assessment, Reserve, Payment Authorization, Settlement, and Recovery are separate concepts.
3. Claims uses Policy Version evidence effective at loss time.
4. Policy Administration provides contract facts; Claims decides coverage.
5. Workflow Runtime coordinates but does not own Claim state.
6. Reserve changes are append-only and authority-controlled.
7. Payment Authorization is separate from Payment execution.
8. Payment confirmation is required before Claims records paid status.
9. Fraud referral does not itself establish fraud.
10. Restricted fraud and medical data remain protected.
11. External service providers are integrated through canonical operations.
12. Claim closure requires explicit invariants.
13. Reopening preserves prior closure history.
14. Claim and Exposure status remain separate.
15. generated documents and evidence retain hashes and source references.
16. all state-changing commands are idempotent.
17. state changes and outbox events commit atomically.
18. Claims may begin as a module in a modular monolith.
19. the first implementation slice is one motor vehicle-damage Claim.
20. The next document is Billing, Payments, and Collections Architecture.

---

# Part XXXI — Review and Approval

---

## 158. Review Questions

1. Is Claims ownership clear?
2. Are Claim and Exposure separated correctly?
3. Is Policy-time coverage evidence sufficient?
4. Is Coverage Assessment ownership correct?
5. Are Reserve controls adequate?
6. Is Payment Authorization properly separated from Payment?
7. Are fraud and investigation boundaries clear?
8. Are service-provider integrations sufficiently constrained?
9. Are Settlement, Recovery, and Subrogation distinct?
10. Are closure and reopening rules complete?
11. Are APIs and events aligned with ownership?
12. Are persistence and constraints sufficient?
13. Are security and privacy controls adequate?
14. Is migration direction practical?
15. Is the motor-claims slice narrow enough?

---

## 159. Approval Criteria

This document may move from `Draft` to `Review` when:

- context boundaries;
- Claim aggregate;
- lifecycle;
- FNOL;
- numbering;
- Loss Event;
- party roles;
- Claim Exposure;
- policy-time inquiry;
- Coverage Assessment;
- triage;
- assessment;
- investigation;
- fraud;
- Reserve;
- service providers;
- documents;
- Payment Authorization;
- Settlement;
- Recovery;
- closure;
- reopening;
- workflows;
- APIs;
- events;
- data;
- security;
- operations;
- testing;
- migration;
- pilot;

are accepted.

This document may move from `Review` to `Approved` when:

- Claims Domain Architect approves;
- Insurance Domain Architect approves;
- Claims Product Owner approves;
- Policy Administration Owner approves;
- Payment Owner approves;
- Billing Owner approves;
- Party and Intermediary Owner approves;
- Insurance Document Owner approves;
- Integration Hub Architect approves;
- Workflow Architect approves;
- Security Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Regulatory and Audit Owner approves;
- Program Delivery Lead approves.

---

## 160. References

### 160.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`
- `insurance-domain/07-endorsement-renewal-and-cancellation.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 160.2 External Reference Areas

- claims administration;
- FNOL architecture;
- claims exposure modeling;
- coverage assessment;
- reserve management;
- claim payment authorization;
- fraud referral;
- recovery and subrogation;
- effective-dated Policy inquiry;
- event-driven domain modeling.
