# Policy Administration Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-POL-006  
Owner: Policy Administration Domain Architect  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the architecture for Policy Administration within the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

Policy Administration is the authoritative business capability responsible for creating, maintaining, versioning, and exposing issued insurance contracts.

The context owns:

- Policy identity;
- Policy Number;
- Policy Term;
- Policy Version;
- Policy Snapshot;
- policy status;
- policyholder and insured-party roles;
- insured-object snapshots;
- coverage snapshots;
- premium snapshots;
- policy evidence;
- policy document references;
- issuance;
- policy inquiry;
- policy history;
- policy-version selection by effective time;
- controlled application of approved policy changes.

The architecture shall ensure that an issued Policy is:

- legally and operationally traceable;
- reproducible from preserved evidence;
- independent from mutable design-time systems;
- effective-dated;
- versioned rather than overwritten;
- tenant-aware;
- secure;
- auditable;
- interoperable with Billing, Claims, Endorsement, Renewal, Cancellation, Documents, Reporting, and Integration Hub.

Policy Administration shall not become:

- a product-authoring system;
- a rating engine;
- an underwriting engine;
- a billing ledger;
- a payment processor;
- a workflow state store;
- a claims system;
- a shared database for all insurance capabilities;
- a repository for mutable Product Studio drafts.

This architecture prevents common implementation failures such as:

- issuing policies directly from UI submissions;
- copying Proposal database rows without validation;
- changing current policy state in place and losing history;
- reconstructing policy terms from current product metadata;
- treating the latest Product Definition Version as the issued contract;
- merging Policy status with Billing status;
- allowing workflow definitions to own contract state;
- generating policy documents without preserving template and content evidence;
- accepting duplicate issuance requests;
- changing coverage without an authorized policy-change process;
- exposing cross-tenant policy data through search or support tools.

This document defines:

- Policy Administration boundaries;
- Policy aggregate structure;
- issuance architecture;
- Policy Number architecture;
- Policy Term and Policy Version models;
- Policy Snapshot contents;
- policy lifecycle;
- temporal semantics;
- party and insured-object snapshots;
- coverage, limits, deductibles, exclusions, and conditions;
- premium and calculation evidence;
- document generation;
- Billing and Claims boundaries;
- search and inquiry;
- APIs;
- events;
- persistence;
- security;
- privacy;
- observability;
- operations;
- testing;
- first motor-policy implementation slice;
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

It precedes:

1. `insurance-domain/07-endorsement-renewal-and-cancellation.md`
2. `insurance-domain/08-claims-architecture.md`
3. `insurance-domain/09-billing-payments-and-collections.md`
4. `insurance-domain/10-party-broker-and-commission.md`
5. `insurance-domain/11-insurance-api-and-event-catalogue.md`
6. `insurance-domain/12-insurance-integration-map.md`
7. `insurance-domain/13-regulatory-security-and-audit.md`
8. `insurance-domain/14-insurance-data-and-reporting.md`
9. `insurance-domain/15-insurance-test-strategy.md`
10. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on:

- Proposal and Quote;
- Product and Coverage;
- Rating;
- Underwriting;
- Party and Intermediary;
- Endorsement;
- Renewal;
- Cancellation and Reinstatement;
- Billing;
- Claims;
- Insurance Document;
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
- Notification Service;
- OpenTelemetry;
- PostgreSQL;
- Redis;
- Kafka.

---

## 3. Audience

Primary readers include:

- Policy Administration Domain Architects;
- insurance product owners;
- policy operations leaders;
- underwriting teams;
- billing teams;
- claims teams;
- document teams;
- backend engineers;
- API architects;
- event architects;
- workflow architects;
- data architects;
- integration architects;
- security architects;
- QA engineers;
- operations engineers;
- reporting teams;
- regulatory and audit teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- policy issuance;
- policy identity;
- policy numbering;
- policy terms;
- policy versions;
- policy snapshots;
- effective dating;
- status;
- party roles;
- insured-object snapshots;
- coverage snapshots;
- limits;
- deductibles;
- exclusions;
- conditions;
- premium snapshots;
- issuance evidence;
- policy documents;
- policy inquiry;
- policy history;
- billing handoff;
- claims inquiry boundary;
- APIs;
- events;
- persistence;
- security;
- operations;
- testing;
- migration direction;
- first motor-policy slice.

### 4.2 Out of Scope

- product authoring;
- rating algorithms;
- underwriting-decision internals;
- endorsement workflow detail;
- renewal workflow detail;
- cancellation workflow detail;
- claims adjudication;
- invoice and payment internals;
- commission settlement;
- general ledger;
- reinsurance;
- final regulatory wording;
- final policy-number format for every tenant;
- final user-interface design;
- final production capacity targets.

---

## 5. Architectural Objectives

The architecture shall:

1. Make Policy Administration the authoritative owner of issued contracts.
2. Separate Policy identity, Term, Version, and Snapshot.
3. Preserve every material policy state through immutable versions.
4. Support issuance from an accepted Quote through an explicit command.
5. Prevent duplicate issuance.
6. Preserve exact product, rating, underwriting, package, and document evidence.
7. Support effective-dated policy history.
8. Keep Product Definition separate from issued Policy state.
9. Keep Billing state separate from Policy status.
10. Support Claims coverage verification using policy-time evidence.
11. Support Endorsement, Renewal, Cancellation, and Reinstatement through explicit contracts.
12. Support multiple tenants, channels, jurisdictions, and insurance lines.
13. Support policy inquiry without exposing internal persistence.
14. Support strong security, privacy, audit, and support access.
15. Remain operational when Product Studio is unavailable.
16. Support migration from legacy policy systems.
17. Enable future service extraction without requiring it initially.

---

# Part I — Context Boundaries

---

## 6. Policy Administration Responsibilities

Policy Administration owns:

- Policy;
- Policy Number;
- Policy Term;
- Policy Version;
- Policy Snapshot;
- Policy Status;
- Policyholder Role Snapshot;
- Insured Party Role Snapshot;
- Insured Object Snapshot;
- Coverage Snapshot;
- Limit Snapshot;
- Deductible Snapshot;
- Exclusion Snapshot;
- Condition Snapshot;
- Premium Snapshot;
- Policy Evidence;
- issuance result;
- policy-version selection;
- policy inquiry;
- policy history;
- policy search projection;
- controlled application of approved changes.

---

## 7. Responsibilities Not Owned

Policy Administration does not own:

- Product Definition Version;
- Coverage Definition;
- Rating Result;
- Underwriting Decision;
- Proposal;
- Quote;
- Endorsement Case;
- Renewal Case;
- Cancellation Case;
- Claim;
- Invoice;
- Receivable;
- Payment;
- Collection Case;
- Commission Agreement;
- workflow execution history;
- external connector credentials.

---

## 8. System-of-Record Matrix

| Business Fact | Authoritative Owner |
|---|---|
| Product Definition Version | Product and Coverage |
| Accepted Quote | Proposal and Quote |
| Rating Result | Rating |
| Underwriting Decision | Underwriting |
| Issued Policy | Policy Administration |
| Policy Term | Policy Administration |
| Policy Version | Policy Administration |
| In-term change case | Endorsement |
| Renewal offer | Renewal |
| Cancellation decision | Cancellation and Reinstatement |
| Invoice and receivable | Billing |
| Claim | Claims |
| Generated policy document evidence | Insurance Document |
| Current Party | Party and Intermediary |
| Published runtime package | Metadata Runtime |
| Platform audit action | Audit Service |

---

## 9. Context Interaction

```mermaid
flowchart LR
    Proposal["Proposal and Quote"]
    Product["Product and Coverage"]
    Rating["Rating"]
    UW["Underwriting"]
    Policy["Policy Administration"]
    Endorsement["Endorsement"]
    Renewal["Renewal"]
    Cancellation["Cancellation and Reinstatement"]
    Billing["Billing"]
    Claims["Claims"]
    Docs["Insurance Document"]
    Party["Party and Intermediary"]
    Reporting["Insurance Reporting"]

    Proposal --> Policy
    Product --> Policy
    Rating --> Policy
    UW --> Policy
    Party --> Policy

    Policy --> Billing
    Policy --> Claims
    Policy --> Docs
    Policy --> Reporting

    Endorsement --> Policy
    Renewal --> Policy
    Cancellation --> Policy
```

---

# Part II — Policy Aggregate

---

## 10. Policy Definition

A Policy is the stable identity of an issued insurance contract.

A Policy may contain:

- one or more Policy Terms;
- one or more Policy Versions per term;
- multiple policy changes over time;
- references to related Claims;
- references to Billing obligations;
- references to documents and evidence.

A Policy is not:

- a Product Definition;
- a Quote;
- an Invoice;
- a workflow instance;
- a claim;
- a mutable metadata package.

---

## 11. Policy Aggregate Root

Canonical fields:

```text
policyId
policyNumber
tenantId
productId
currentTermId
status
policyholderRoleReference
originalIssueDate
originalEffectiveDate
currentVersionId
createdAt
updatedAt
aggregateVersion
```

Optional fields may include:

```text
brandId
operatingCompanyId
distributionChannel
brokerReference
legacyPolicyReference
```

---

## 12. Policy Invariants

The Policy aggregate shall enforce:

1. Tenant is mandatory and immutable.
2. Policy Number is unique within the approved scope.
3. Policy has one current Term at a time unless overlapping terms are explicitly supported.
4. Every Term has at least one Policy Version.
5. Policy Version effective intervals do not overlap within a Term.
6. The current Policy Version belongs to the current Term.
7. Issuance requires valid accepted Quote evidence.
8. Issuance is idempotent.
9. Product Definition Version cannot change within a Policy Version.
10. Material changes create new Policy Versions.
11. Historical Policy Versions are immutable.
12. Policy status changes use owned commands.
13. Policy state is not changed directly by Billing, Claims, Workflow, or Integration Hub.
14. Every metadata-driven state includes Package Evidence.
15. Policy documents reference the exact Policy Version.
16. Cancellation, Reinstatement, Endorsement, and Renewal use approved source transactions.
17. Cross-tenant references are rejected.
18. Policyholder role is present.
19. Coverage snapshots are consistent with insured-object snapshots.
20. Financial snapshots use explicit currency.

---

# Part III — Policy Lifecycle

---

## 13. Policy Status

Recommended Policy statuses:

```text
PENDING_ISSUANCE
ACTIVE
SUSPENDED
CANCELLED
LAPSED
EXPIRED
VOIDED
CLOSED
```

The initial implementation may use a subset.

---

## 14. Policy Term Status

Recommended Term statuses:

```text
PENDING
ACTIVE
CANCELLED
EXPIRED
LAPSED
RENEWED
VOIDED
```

---

## 15. Policy Version Status

Policy Version is normally immutable and effective-dated.

Possible operational status:

```text
PENDING_EFFECTIVE
EFFECTIVE
SUPERSEDED
VOIDED
```

Status does not replace the effective interval.

---

## 16. Policy Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> PENDING_ISSUANCE
    PENDING_ISSUANCE --> ACTIVE
    PENDING_ISSUANCE --> VOIDED

    ACTIVE --> SUSPENDED
    SUSPENDED --> ACTIVE

    ACTIVE --> CANCELLED
    ACTIVE --> EXPIRED
    ACTIVE --> LAPSED

    CANCELLED --> ACTIVE: Reinstatement
    LAPSED --> ACTIVE: Reinstatement

    EXPIRED --> CLOSED
    CANCELLED --> CLOSED
    VOIDED --> CLOSED
```

---

## 17. Status Ownership

Policy Administration owns Policy status.

Other contexts may request status changes:

- Cancellation requests cancellation;
- Renewal causes a Term transition;
- Collections requests non-payment cancellation;
- Underwriting may request suspension or review;
- Compliance may request restriction;
- Billing reports delinquency.

A request does not directly change Policy state.

---

## 18. Status Independence

Policy status and financial status are separate.

Example:

```text
Policy Status: ACTIVE
Billing Account Status: DELINQUENT
Collection Case Status: OPEN
Payment Status: FAILED
```

This state is valid until an approved cancellation or suspension command changes the Policy.

---

# Part IV — Policy Term Architecture

---

## 19. Policy Term Definition

A Policy Term represents a bounded coverage period.

Canonical fields:

```text
policyTermId
policyId
termNumber
effectiveFrom
effectiveTo
status
productVersionId
currentPolicyVersionId
renewalSourceTermId
createdAt
updatedAt
aggregateVersion
```

---

## 20. Term Rules

- Term start is inclusive.
- Term end is exclusive unless jurisdictional policy defines otherwise.
- Term duration is product-specific.
- A Term preserves the Product Definition Version selected for that term.
- Renewal normally creates a new Term.
- Endorsement normally creates a new Policy Version within the same Term.
- Cancellation shortens or terminates the effective coverage interval through an explicit Policy Version and Term status transition.
- Reinstatement creates an explicit new Policy Version or status transition with evidence.

---

## 21. Term Numbering

Term Number is:

- sequential within Policy;
- separate from Policy Number;
- immutable;
- useful for renewal history;
- not globally unique.

Example:

```text
Policy ABC-10045
Term 1: 2026-09-01 to 2027-09-01
Term 2: 2027-09-01 to 2028-09-01
```

---

## 22. Renewal Relationship

Renewal Context owns:

- eligibility;
- rerating;
- underwriting;
- renewal offer;
- acceptance;
- non-renewal.

Policy Administration owns:

- creation of the next Term;
- next-term Policy Version;
- Term status transition;
- preservation of prior Term.

---

# Part V — Policy Version Architecture

---

## 23. Policy Version Definition

A Policy Version is an immutable representation of policy terms valid for an Effective Interval.

A new Policy Version may result from:

- issuance;
- endorsement;
- correction;
- cancellation;
- reinstatement;
- approved administrative change;
- renewal-term creation.

---

## 24. Policy Version Fields

Canonical fields:

```text
policyVersionId
policyTermId
versionNumber
effectiveFrom
effectiveTo
transactionType
sourceTransactionId
productVersionId
policySnapshot
contentHash
createdAt
createdBy
supersedesPolicyVersionId
```

---

## 25. Transaction Types

Recommended values:

```text
ISSUANCE
ENDORSEMENT
CORRECTION
CANCELLATION
REINSTATEMENT
RENEWAL
VOIDANCE
ADMINISTRATIVE_CHANGE
```

---

## 26. Version Interval Rules

- Intervals within one Term do not overlap.
- A new version may split an existing interval.
- Future-dated versions are allowed.
- Backdated versions require special authorization and recalculation impact analysis.
- Voidance does not delete historical evidence.
- Current-time inquiry selects the version effective now.
- Historical inquiry selects the version effective at the requested business time.

---

## 27. Versioning Example

```text
Policy Term: 2026-09-01 to 2027-09-01

Version 1
Effective: 2026-09-01 to 2026-12-15
Transaction: ISSUANCE

Version 2
Effective: 2026-12-15 to 2027-03-01
Transaction: ENDORSEMENT

Version 3
Effective: 2027-03-01 to 2027-09-01
Transaction: ENDORSEMENT
```

The earlier versions remain immutable and queryable.

---

## 28. Policy Version Hash

The content hash should cover:

- Product Definition snapshot;
- party roles;
- insured objects;
- coverages;
- limits;
- deductibles;
- exclusions;
- conditions;
- premium snapshot;
- wording references;
- rating evidence;
- underwriting evidence;
- package evidence.

The hash supports:

- document binding;
- Claims coverage verification;
- audit;
- migration comparison;
- tamper detection.

---

# Part VI — Policy Snapshot

---

## 29. Policy Snapshot Purpose

A Policy Snapshot preserves the issued or changed contract terms independent of future Product Definition changes.

It is the authoritative historical representation of what the insurer agreed to cover for a specific interval.

---

## 30. Snapshot Structure

Canonical structure:

```text
PolicySnapshot
- productDefinitionSnapshot
- partyRoleSnapshots
- insuredObjectSnapshots
- coverageSnapshots
- limitSnapshots
- deductibleSnapshots
- exclusionSnapshots
- conditionSnapshots
- premiumSnapshot
- wordingReferences
- ratingEvidence
- underwritingEvidence
- packageEvidence
- documentReferences
- declarations
- jurisdiction
- channel
- contentHash
```

---

## 31. Product Definition Snapshot

The snapshot should preserve:

- Product ID;
- Product Version ID;
- product code;
- product name;
- line of business;
- jurisdiction;
- relevant business definitions;
- package evidence.

The full design-time model need not be duplicated if exact immutable evidence is retained and legal requirements are met.

---

## 32. Party Role Snapshots

Policy may preserve roles such as:

- Policyholder;
- Named Insured;
- Additional Insured;
- Driver;
- Beneficiary;
- Payer;
- Broker;
- Agent;
- Lienholder;
- Loss Payee.

Each role snapshot should include:

```text
partyId
roleType
legalName
identifiers
addressSnapshot
contactSnapshot
effectiveInterval
authorityReference
```

---

## 33. Party Master Boundary

Party and Intermediary owns current business-party data.

Policy owns historical role snapshots.

Updating Party master data does not automatically rewrite prior Policy Versions.

A controlled administrative update may create:

- a new Policy Version;
- a non-contractual contact projection update;
- both, depending on business meaning.

---

## 34. Insured Object Snapshots

Examples:

- Vehicle Snapshot;
- Property Snapshot;
- Person Risk Snapshot;
- Trip Snapshot;
- Shipment Snapshot.

The snapshot records the insured object as understood for that Policy Version.

---

## 35. Motor Vehicle Snapshot

Representative fields:

```text
policyInsuredObjectId
vin
make
model
modelYear
vehicleValue
useType
annualDistance
garagingRegion
ownershipType
financingStatus
antiTheftFeatures
sourceProposalObjectId
contentHash
```

---

## 36. Coverage Snapshot

Canonical fields:

```text
policyCoverageId
coverageDefinitionId
coverageCode
coverageName
insuredObjectReference
effectiveInterval
limit
deductible
coveredPerils
exclusions
conditions
wordingReferences
premiumComponentReferences
```

---

## 37. Limit Snapshot

The Limit Snapshot records:

- amount;
- currency;
- limit type;
- aggregation basis;
- coverage reference;
- insured-object reference;
- effective interval.

---

## 38. Deductible Snapshot

The Deductible Snapshot records:

- amount or percentage;
- currency where applicable;
- deductible type;
- basis;
- coverage reference;
- effective interval.

---

## 39. Exclusion Snapshot

An Exclusion Snapshot records:

- exclusion code;
- description reference;
- source;
- coverage reference;
- reason;
- effective interval;
- wording reference.

Sources may include:

- product;
- jurisdiction;
- underwriting;
- endorsement;
- manual exception.

---

## 40. Condition Snapshot

A Condition Snapshot records obligations or restrictions such as:

- vehicle inspection;
- restricted use;
- required security device;
- payment condition;
- document condition;
- higher deductible;
- named-driver restriction.

---

# Part VII — Premium and Financial Snapshot

---

## 41. Premium Snapshot

Policy preserves the premium accepted at issuance or policy change.

Canonical fields:

```text
currency
totalWrittenPremium
coveragePremiums
discounts
loadings
taxes
fees
minimumPremiumAdjustment
ratingResultId
calculationHash
ratingPackageEvidence
```

---

## 42. Premium versus Billing

Premium Snapshot describes contract pricing.

Billing owns:

- Invoice;
- Installment;
- Receivable;
- Charge;
- Credit;
- Adjustment;
- Refund Obligation;
- Outstanding Balance.

Policy shall not infer payment status from Premium Snapshot.

---

## 43. Written Premium

Written Premium is the premium associated with the policy transaction.

It is distinct from:

- earned premium;
- invoiced amount;
- collected amount;
- outstanding amount;
- accounting revenue.

The initial Policy context preserves written premium evidence.

More advanced earning and accounting belong to financial architecture or reporting.

---

## 44. Policy Financial Reference

Policy may retain references to:

- Billing Account ID;
- Billing Plan ID;
- initial Invoice request;
- financial adjustment request;
- refund estimate reference.

These references do not transfer ownership of financial state to Policy.

---

# Part VIII — Issuance Architecture

---

## 45. Issuance Purpose

Issuance converts an accepted Quote into an authoritative Policy.

Issuance is a domain command, not a database copy operation.

---

## 46. Issuance Preconditions

Issuance requires:

- authenticated caller;
- tenant validation;
- issuance permission;
- accepted Quote;
- current Quote Version;
- valid Proposal Version;
- valid Product Definition Version;
- requested effective date;
- policyholder role;
- insured objects;
- coverage selections;
- Rating Evidence;
- Underwriting Evidence;
- package evidence;
- declarations and consent;
- idempotency key;
- optimistic concurrency where applicable.

---

## 47. Issuance Command

Canonical command:

```text
IssuePolicy
- issuanceRequestId
- tenantId
- proposalId
- proposalVersionId
- quoteId
- quoteVersionId
- acceptanceId
- productId
- productVersionId
- requestedEffectiveDate
- partyRoleSnapshots
- insuredObjectSnapshots
- coverageSelections
- offeredTerms
- premiumSnapshot
- ratingEvidence
- underwritingEvidence
- packageEvidence
- documentRequirements
- billingPreferences
- idempotencyKey
```

---

## 48. Issuance Validation

Policy Administration independently verifies:

- accepted Quote exists;
- Quote is not expired or superseded;
- acceptance hash matches;
- Proposal Version matches;
- product version matches;
- product is available;
- package evidence is valid;
- coverage selections are complete;
- underwriting conditions are satisfied;
- currency is supported;
- effective date is permitted;
- no duplicate successful issuance exists.

---

## 49. Issuance Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Proposal as Proposal and Quote
    participant Policy as Policy Administration
    participant Numbering as Policy Numbering
    participant Docs as Insurance Document
    participant Billing
    participant Events as Event Bus

    Proposal->>Policy: IssuePolicy command
    Policy->>Policy: Validate evidence and idempotency
    Policy->>Numbering: Allocate policy number
    Numbering-->>Policy: Policy number
    Policy->>Policy: Create Policy, Term, Version, Snapshot
    Policy->>Events: Publish PolicyIssued through outbox
    Policy->>Docs: Request policy documents
    Policy->>Billing: Request initial financial obligations
    Policy-->>Proposal: Issued policy reference
```

---

## 50. Issuance Transaction Boundary

One database transaction should include:

- Policy creation;
- Policy Term creation;
- Policy Version creation;
- Policy Snapshot persistence;
- lifecycle transition;
- idempotency record;
- outbox event.

External Document and Billing calls occur after commit through:

- event consumers;
- durable workflow Activities;
- application orchestration.

---

## 51. Issuance Idempotency

The same issuance request shall return the original Policy result.

Rules:

- idempotency is scoped by tenant and command type;
- same key and same content returns existing result;
- same key and different content fails;
- successful issuance is unique by accepted Quote or Issuance Request;
- failed transient attempts may be retried safely;
- permanent validation failures are preserved.

---

## 52. Duplicate Prevention

Duplicate checks may use:

- Issuance Request ID;
- accepted Quote ID;
- acceptance ID;
- idempotency key;
- external migration reference;
- explicit business duplicate rules.

A duplicate check must not rely only on customer name or vehicle identifier.

---

## 53. Issuance Outcomes

Possible outcomes:

```text
ISSUED
PENDING
REJECTED
DUPLICATE
```

`PENDING` may be used when an asynchronous prerequisite is required.

The initial slice should prefer a direct issued result when all prerequisites are satisfied.

---

## 54. Issuance Rejection

Representative reasons:

- invalid acceptance;
- stale Quote;
- unsupported Product Version;
- missing party role;
- invalid effective date;
- invalid coverage;
- missing evidence;
- unsatisfied underwriting condition;
- duplicate issuance;
- numbering failure;
- package incompatibility.

Rejection shall not create partial Policy state.

---

# Part IX — Policy Number Architecture

---

## 55. Policy Number Purpose

Policy Number is a human-facing contract reference.

It is separate from Policy ID.

---

## 56. Numbering Requirements

Policy numbering may be scoped by:

- tenant;
- operating company;
- line of business;
- jurisdiction;
- year;
- product;
- channel.

The scope and format are tenant-governed.

---

## 57. Numbering Service Boundary

Policy numbering may be:

- a module inside Policy Administration;
- a shared platform numbering capability;
- an external legacy allocation service during migration.

Regardless of implementation, Policy Administration owns the business use of the allocated number.

---

## 58. Number Allocation Rules

- allocation is concurrency-safe;
- a number is not reused;
- abandoned numbers are retained as allocated where required;
- allocation failure does not create partial Policy state;
- format validation is explicit;
- tenant scope is mandatory;
- external numbering is idempotent.

---

## 59. Example Format

Example only:

```text
MTR-2026-00000125
```

The architecture does not mandate this format.

---

# Part X — Effective Dating and Temporal Semantics

---

## 60. Policy Time Dimensions

Policy Administration distinguishes:

- issue date;
- original effective date;
- Term start;
- Term end;
- Policy Version effective from;
- Policy Version effective to;
- transaction recorded at;
- cancellation effective date;
- reinstatement effective date;
- migration effective date.

---

## 61. Current Policy View

The current view is derived from:

- current Policy Term;
- Policy Version effective at current business time;
- Policy status.

Current view is a projection, not a separate source of truth.

---

## 62. Historical Policy View

Historical inquiry accepts:

```text
policyId
effectiveAt
```

It returns the Policy Version valid at that business time.

The API must distinguish:

- current inquiry;
- historical inquiry;
- direct Policy Version retrieval.

---

## 63. Future-Dated Changes

Future Policy Versions may be created by approved policy-change processes.

Operational controls shall:

- validate non-overlap;
- preserve current version;
- make future version visible in policy history;
- support cancellation or replacement before effective time;
- publish lifecycle events.

---

## 64. Backdated Changes

Backdated changes require:

- explicit permission;
- reason code;
- impact analysis;
- rerating;
- Billing adjustment;
- document regeneration;
- Claims impact review where relevant;
- audit;
- optional dual approval.

---

# Part XI — Policy Documents

---

## 65. Document Types

Policy-related documents may include:

- policy schedule;
- certificate;
- wording;
- declarations;
- coverage summary;
- invoice notice;
- broker copy;
- proof of insurance;
- jurisdictional notice.

---

## 66. Document Generation Boundary

Policy Administration owns:

- document request intent;
- Policy Version reference;
- document requirement;
- recipient role;
- business status.

Insurance Document Context owns:

- generated document record;
- delivery record;
- signature reference;
- archive reference.

Document Service renders the content.

---

## 67. Policy Document Request

Canonical content:

```text
documentRequestId
policyId
policyTermId
policyVersionId
documentType
recipientRoles
language
jurisdiction
templatePackageEvidence
policyContentHash
```

---

## 68. Document Evidence

Policy stores references to:

- template artifact;
- package ID;
- package hash;
- activation ID;
- generated file;
- file hash;
- generation time;
- delivery status;
- recipient snapshot.

---

## 69. Regeneration

A document may be regenerated only through a controlled request.

The regenerated document shall:

- preserve the same Policy Version;
- record a new Generated Document Record;
- preserve template and provider versions;
- not overwrite prior evidence.

---

# Part XII — Billing Boundary

---

## 70. Billing Handoff

Policy Administration informs Billing about contract financial obligations.

Representative facts:

- Policy ID;
- Term ID;
- Policy Version ID;
- transaction type;
- written premium;
- taxes;
- fees;
- effective interval;
- billing preference;
- payer role;
- source evidence.

---

## 71. Initial Billing Request

Canonical request:

```text
CreatePolicyBillingObligation
- policyId
- policyTermId
- policyVersionId
- policyTransactionType
- payerPartyId
- currency
- premiumComponents
- taxes
- fees
- billingPlanPreference
- effectiveAt
- sourceHash
- idempotencyKey
```

---

## 72. Billing Response

Billing may return:

- Billing Account ID;
- Billing Plan ID;
- Invoice ID;
- pending status;
- rejection reason.

Policy preserves references.

Billing remains authoritative for amounts due.

---

## 73. Billing Failure

Billing failure does not automatically invalidate an issued Policy unless product or jurisdiction rules require it.

Possible handling:

- Policy issued and Billing retry pending;
- Policy remains pending issuance;
- workflow escalates;
- manual intervention;
- compensation through voidance.

The business policy shall be explicit.

---

# Part XIII — Claims Boundary

---

## 74. Claims Coverage Inquiry

Claims may request:

```text
GetPolicyCoverageAtLossTime
- policyId
- lossOccurredAt
- claimantPartyId
- insuredObjectReference
- requestedCoverageCode
```

Policy Administration returns:

- applicable Policy Term;
- applicable Policy Version;
- coverage snapshots;
- limits;
- deductibles;
- exclusions;
- conditions;
- wording references;
- policy status at loss time;
- content hash;
- evidence references.

---

## 75. Coverage Verification Boundary

Policy Administration provides contract facts.

Claims owns the Coverage Assessment outcome.

Policy shall not decide claim coverage eligibility after loss facts are evaluated.

---

## 76. Claim Registration Reference

Policy may maintain a non-authoritative reference or count of related Claims for inquiry.

Claims remains the system of record.

---

# Part XIV — Policy Change Boundaries

---

## 77. Endorsement Application

Endorsement owns the change case.

Policy Administration applies an approved Endorsement through:

```text
ApplyEndorsement
- endorsementId
- policyId
- sourcePolicyVersionId
- requestedEffectiveDate
- approvedChangeSet
- ratingEvidence
- underwritingEvidence
- packageEvidence
- idempotencyKey
```

Policy creates a new Policy Version.

---

## 78. Renewal Application

Renewal owns the renewal offer and acceptance.

Policy Administration applies accepted Renewal through:

```text
CreateRenewalTerm
- renewalId
- policyId
- expiringTermId
- targetProductVersionId
- effectiveInterval
- acceptedTerms
- ratingEvidence
- underwritingEvidence
- packageEvidence
- idempotencyKey
```

Policy creates a new Term and initial Policy Version.

---

## 79. Cancellation Application

Cancellation and Reinstatement owns decision and evidence.

Policy Administration applies cancellation through:

```text
ApplyPolicyCancellation
- cancellationId
- policyId
- policyTermId
- effectiveAt
- reasonCode
- method
- approvalEvidence
- idempotencyKey
```

---

## 80. Reinstatement Application

Policy Administration applies approved reinstatement through:

```text
ApplyPolicyReinstatement
- reinstatementId
- policyId
- policyTermId
- effectiveAt
- conditions
- billingClearanceReference
- underwritingEvidence
- idempotencyKey
```

---

# Part XV — Policy Inquiry and Search

---

## 81. Policy Inquiry

Policy inquiry should support:

- Policy ID;
- Policy Number;
- current Term;
- current Policy Version;
- historical Policy Version;
- party role;
- insured object;
- coverage summary;
- status;
- document references;
- Billing references;
- Claim references;
- evidence.

---

## 82. Search Boundary

Search may use a dedicated index or read model.

Search projections may include:

- Policy Number;
- product;
- Policyholder name;
- insured object;
- vehicle identification number;
- status;
- Term dates;
- broker;
- tenant;
- jurisdiction.

Search index is not authoritative.

---

## 83. Search Security

Search must apply:

- tenant filtering;
- role filtering;
- object authorization;
- field masking;
- result limits;
- support-session rules;
- audit for sensitive searches.

---

## 84. Consistency

Search may be eventually consistent.

Direct Policy retrieval remains authoritative.

The UI should indicate when projections may lag if operationally significant.

---

# Part XVI — APIs

---

## 85. Policy APIs

Representative endpoints:

```text
POST /api/insurance-policy/v1/policies
GET  /api/insurance-policy/v1/policies/{policyId}
GET  /api/insurance-policy/v1/policies
GET  /api/insurance-policy/v1/policies/by-number/{policyNumber}
GET  /api/insurance-policy/v1/policies/{policyId}/terms
GET  /api/insurance-policy/v1/policies/{policyId}/versions
GET  /api/insurance-policy/v1/policies/{policyId}/versions/{policyVersionId}
GET  /api/insurance-policy/v1/policies/{policyId}/effective-version
GET  /api/insurance-policy/v1/policies/{policyId}/coverage
GET  /api/insurance-policy/v1/policies/{policyId}/evidence
GET  /api/insurance-policy/v1/policies/{policyId}/documents
```

---

## 86. Policy Command APIs

Representative endpoints:

```text
POST /api/insurance-policy/v1/policies/commands/issue
POST /api/insurance-policy/v1/policies/{policyId}/commands/apply-endorsement
POST /api/insurance-policy/v1/policies/{policyId}/commands/create-renewal-term
POST /api/insurance-policy/v1/policies/{policyId}/commands/apply-cancellation
POST /api/insurance-policy/v1/policies/{policyId}/commands/apply-reinstatement
POST /api/insurance-policy/v1/policies/{policyId}/commands/suspend
POST /api/insurance-policy/v1/policies/{policyId}/commands/resume
POST /api/insurance-policy/v1/policies/{policyId}/commands/void
POST /api/insurance-policy/v1/policies/{policyId}/commands/request-document
```

---

## 87. Coverage Inquiry API

Representative endpoint:

```text
POST /api/insurance-policy/v1/policies/{policyId}/queries/coverage-at-time
```

Request:

```text
effectiveAt
insuredObjectReference
coverageCode
claimantRoleReference
```

---

## 88. API Requirements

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
- field-level security where required.

---

## 89. Error Codes

Representative error codes:

```text
POLICY_NOT_FOUND
POLICY_NUMBER_NOT_FOUND
POLICY_ALREADY_ISSUED
POLICY_ISSUANCE_DUPLICATE
POLICY_INVALID_STATE
POLICY_VERSION_CONFLICT
POLICY_EFFECTIVE_INTERVAL_CONFLICT
POLICY_TERM_NOT_FOUND
POLICY_VERSION_NOT_FOUND
POLICY_COVERAGE_NOT_FOUND
POLICY_EVIDENCE_INVALID
POLICY_PRODUCT_VERSION_INVALID
POLICY_UNDERWRITING_CONDITION_UNSATISFIED
POLICY_CHANGE_SOURCE_INVALID
POLICY_TENANT_ACCESS_DENIED
```

---

# Part XVII — Events

---

## 90. Policy Events

Representative events:

```text
PolicyIssuanceRequested
PolicyIssued
PolicyIssuanceRejected
PolicyActivated
PolicySuspended
PolicyResumed
PolicyVersionCreated
PolicyEndorsed
PolicyRenewed
PolicyCancelled
PolicyReinstated
PolicyExpired
PolicyLapsed
PolicyVoided
PolicyClosed
PolicyDocumentRequested
PolicyDocumentGenerated
```

---

## 91. Event Content

Events include:

- event ID;
- event type;
- version;
- tenant ID;
- Policy ID;
- Policy Number where permitted;
- Term ID;
- Policy Version ID;
- transaction type;
- effective time;
- occurred time;
- correlation;
- causation;
- reason code;
- limited business references.

Events shall not contain:

- full Policy Snapshot;
- unrestricted party data;
- payment credentials;
- package bytes;
- sensitive underwriting notes;
- full document content.

---

## 92. Event Consumers

Potential consumers:

- Billing;
- Claims;
- Insurance Document;
- Notification;
- Commission;
- Search;
- Insurance Reporting;
- Regulatory Evidence;
- Integration Hub;
- customer and broker portals.

---

## 93. Event Ordering

Ordering should be preserved by Policy ID where required.

Consumers shall be idempotent.

Events are not a substitute for direct authoritative Policy retrieval.

---

# Part XVIII — Data Architecture

---

## 94. Persistence Ownership

Suggested PostgreSQL schema:

```text
insurance_policy
```

Core tables:

- policy;
- policy_term;
- policy_version;
- policy_snapshot;
- policy_party_role_snapshot;
- policy_insured_object_snapshot;
- policy_coverage_snapshot;
- policy_limit_snapshot;
- policy_deductible_snapshot;
- policy_exclusion_snapshot;
- policy_condition_snapshot;
- policy_premium_snapshot;
- policy_evidence;
- policy_document_reference;
- policy_financial_reference;
- policy_transition;
- policy_number_allocation;
- policy_idempotency;
- policy_outbox.

---

## 95. Policy Table

Representative fields:

```text
policy_id
tenant_id
policy_number
product_id
status
current_term_id
current_version_id
policyholder_party_id
original_issue_date
original_effective_date
aggregate_version
created_at
updated_at
```

---

## 96. Policy Term Table

Representative fields:

```text
policy_term_id
policy_id
term_number
effective_from
effective_to
status
product_version_id
current_policy_version_id
renewal_source_term_id
aggregate_version
created_at
updated_at
```

---

## 97. Policy Version Table

Representative fields:

```text
policy_version_id
policy_term_id
version_number
effective_from
effective_to
transaction_type
source_transaction_id
product_version_id
content_hash
snapshot_schema_version
created_at
created_by
supersedes_policy_version_id
```

---

## 98. Snapshot Persistence

Policy Snapshot may be represented using:

- normalized relational tables for core searchable fields;
- immutable JSON for line-specific detail;
- stored content hash;
- schema version;
- canonical model version.

The design should avoid one unvalidated JSON document containing all policy state.

---

## 99. Constraints

Important constraints:

- Policy Number unique by configured tenant scope.
- Term Number unique by Policy.
- Policy Version number unique by Term.
- Policy Version effective intervals do not overlap.
- current Term belongs to Policy.
- current Version belongs to current Term.
- one successful issuance per Issuance Request.
- one Policy per accepted Quote unless explicit multi-policy issuance exists.
- tenant ID immutable.
- historical versions immutable.
- content hash immutable.

---

## 100. Indexes

Important indexes:

- tenant and Policy Number;
- tenant and status;
- product and effective date;
- Policyholder reference;
- insured-object identifiers;
- current Term;
- Policy Version effective interval;
- source transaction ID;
- outbox status and age;
- idempotency key.

Sensitive identifiers require careful indexing and access controls.

---

## 101. Database Ownership

Policy Administration owns its tables and migrations.

Other contexts shall not:

- write Policy tables;
- join Policy tables in transactional domain logic;
- bypass Policy APIs;
- use database triggers to change Policy state.

---

# Part XIX — Security and Privacy

---

## 102. Authorization Permissions

Potential permissions:

```text
policy:issue
policy:read
policy:search
policy:history-read
policy:evidence-read
policy:coverage-read
policy:apply-endorsement
policy:create-renewal-term
policy:apply-cancellation
policy:apply-reinstatement
policy:suspend
policy:void
policy:document-request
policy:support-read
```

---

## 103. Object-Level Authorization

Access may depend on:

- tenant;
- Policyholder relationship;
- insured relationship;
- broker appointment;
- agent authority;
- internal role;
- Claim assignment;
- support session;
- jurisdiction;
- data classification.

Knowing Policy Number is not sufficient.

---

## 104. Sensitive Policy Data

Policy may contain:

- personal identifiers;
- addresses;
- vehicle identifiers;
- health-related information for some products;
- underwriting conditions;
- financial terms;
- legal documents.

Controls include:

- encryption;
- masking;
- purpose-based access;
- field classification;
- export restrictions;
- limited logging;
- retention policy;
- support-session controls;
- non-production sanitization.

---

## 105. Broker Access

Broker access requires:

- active appointment;
- tenant relationship;
- Policy relationship;
- servicing authority;
- product and jurisdiction authority;
- channel permission.

---

## 106. Claims Access

Claims services receive only the policy facts required for:

- coverage verification;
- claimant relationship;
- insured object;
- wording;
- limit;
- deductible;
- exclusions;
- effective time.

Broad Policy export is not required.

---

## 107. Support Access

Support access shall be:

- time-bound;
- tenant-scoped;
- reason-based;
- read-only by default;
- masked;
- audited;
- revocable.

---

## 108. Evidence Protection

Rating, Underwriting, and Package Evidence may contain sensitive business logic.

Access may require:

- special permission;
- support session;
- compliance role;
- restricted export;
- audit.

---

# Part XX — Observability and Operations

---

## 109. Metrics

Recommended metrics:

```text
insurance_policies_issued_total
insurance_policy_issuance_failures_total
insurance_policy_issuance_duration_seconds
insurance_policy_versions_created_total
insurance_policy_effective_interval_conflicts_total
insurance_policy_number_allocation_failures_total
insurance_policy_document_requests_total
insurance_policy_billing_handoff_failures_total
insurance_policy_coverage_queries_total
insurance_policy_search_requests_total
insurance_policy_outbox_backlog
```

---

## 110. Business Metrics

Measure:

- policies issued;
- issuance conversion;
- issuance rejection reasons;
- time from accepted Quote to issued Policy;
- active policies;
- policies by product;
- policies by tenant and channel;
- Term renewal rate;
- cancellation rate;
- average Policy Version count;
- document-generation completion.

Business metrics remain tenant-scoped and privacy-aware.

---

## 111. Dashboards

Recommended dashboards:

- Policy Issuance;
- Policy Inventory;
- Policy Version Activity;
- Policy Number Allocation;
- Billing Handoff;
- Document Generation;
- Claims Coverage Inquiry;
- Search and Inquiry;
- Error and Retry;
- Tenant Impact;
- Security and Support Access.

---

## 112. Alerts

Alert on:

- issuance failure spike;
- duplicate issuance anomaly;
- Policy Number allocation failure;
- Policy Version interval conflict;
- missing Package Evidence;
- Billing handoff backlog;
- document-generation backlog;
- outbox backlog;
- cross-tenant denial spike;
- sensitive-data logging detection;
- search index lag beyond threshold.

---

## 113. Runbooks

Required runbooks:

- issuance API unavailable;
- duplicate issuance investigation;
- Policy Number allocation failure;
- invalid Policy Version interval;
- Billing handoff failure;
- document-generation failure;
- Policy evidence mismatch;
- Claims coverage-query failure;
- cross-tenant access incident;
- outbox backlog;
- search projection lag;
- backdated-change incident;
- Policy migration discrepancy.

---

# Part XXI — Testing Strategy

---

## 114. Unit Tests

Test:

- Policy lifecycle;
- Term lifecycle;
- Policy Version interval rules;
- current-version selection;
- historical-version selection;
- issuance preconditions;
- idempotency;
- Policy Number validation;
- snapshot hash;
- status independence;
- change-source validation;
- reason-code requirements.

---

## 115. Aggregate Tests

Test:

- issue Policy;
- create Term;
- create initial Policy Version;
- apply Endorsement;
- create renewal Term;
- apply Cancellation;
- apply Reinstatement;
- suspend and resume;
- expire;
- void;
- reject invalid transitions;
- preserve history.

---

## 116. Repository Tests

Use PostgreSQL through Testcontainers to verify:

- tenant predicates;
- unique Policy Number;
- optimistic locking;
- non-overlapping Policy Version intervals;
- immutable historical versions;
- idempotency;
- outbox atomicity;
- migrations;
- indexes;
- historical queries.

---

## 117. Contract Tests

Cover:

- Proposal issuance handoff;
- Product and Coverage validation;
- Rating Evidence;
- Underwriting Evidence;
- Party snapshots;
- Billing handoff;
- Claims coverage inquiry;
- Insurance Document request;
- Search projection;
- Reporting events.

---

## 118. Security Tests

Attempt:

- cross-tenant Policy access;
- Policy Number enumeration;
- broker without appointment;
- unauthorized history access;
- unauthorized evidence access;
- direct Policy Version mutation;
- forged issuance command;
- altered acceptance hash;
- duplicate issuance;
- support-session abuse;
- sensitive search query leakage.

---

## 119. Performance Tests

Measure:

- Policy issuance;
- current Policy inquiry;
- historical Policy inquiry;
- coverage-at-time query;
- Policy search;
- concurrent issuance;
- Policy Number allocation;
- Policy Version creation;
- event publishing;
- document-request throughput.

---

## 120. Resilience Tests

Simulate:

- Product and Coverage unavailable;
- Proposal unavailable after command submission;
- Billing unavailable;
- Document Service unavailable;
- Kafka unavailable;
- Redis unavailable;
- Search unavailable;
- numbering dependency unavailable;
- workflow-worker restart;
- database failover.

Correctness shall not depend on Redis or Search.

---

## 121. End-to-End Motor Scenario

1. Create and accept motor Quote.
2. Send IssuePolicy command.
3. Validate Product, Rating, Underwriting, and acceptance evidence.
4. Allocate Policy Number.
5. Create Policy.
6. Create Term 1.
7. Create Policy Version 1.
8. Persist applicant, vehicle, coverage, premium, and package snapshots.
9. Commit outbox event.
10. Publish PolicyIssued.
11. Request Policy schedule and certificate.
12. Send initial Billing obligation.
13. Query current Policy.
14. Query Policy Version by effective date.
15. Query coverage for a simulated loss date.
16. Verify audit, events, metrics, logs, traces, and evidence.

---

## 122. Architecture Fitness Functions

Automated controls should verify:

1. Policy Administration does not import Product Studio draft modules.
2. Policy Administration does not create Rating or Underwriting state.
3. Proposal data is received through a contract, not copied from its database.
4. Historical Policy Versions are immutable.
5. Policy Version intervals do not overlap.
6. Policy Snapshot contains Package Evidence.
7. Policy status and Billing status are separate.
8. Billing cannot mutate Policy tables.
9. Claims cannot mutate Policy tables.
10. Workflow cannot mutate Policy tables.
11. Every issuance command is idempotent.
12. Every successful issuance creates one Policy, one Term, and one initial Policy Version.
13. Money contains currency.
14. Policy Number is separate from Policy ID.
15. Generated documents reference one Policy Version.
16. Claims coverage inquiry uses policy-time evidence.
17. Cross-context persistence types are not imported.
18. State and outbox commit atomically.
19. Sensitive Policy data is absent from unrestricted events and logs.
20. Backdated changes require explicit authorization and evidence.

---

# Part XXII — Migration and Coexistence

---

## 123. Legacy Migration Principles

Legacy policies shall be migrated through:

- explicit source inventory;
- canonical mapping;
- source evidence retention;
- Policy ID assignment;
- Policy Number preservation where required;
- Term reconstruction;
- Policy Version reconstruction;
- coverage and premium snapshot creation;
- validation;
- reconciliation;
- migration evidence.

---

## 124. Migration Modes

Possible modes:

- full Policy migration;
- active Policy only;
- summary history plus current snapshot;
- read-only legacy history;
- coexistence with legacy system;
- renewal-based migration.

---

## 125. Renewal-Based Migration

A lower-risk approach may be:

1. retain legacy Policy as authoritative until renewal;
2. import current Policy snapshot for inquiry;
3. perform renewal in the new platform;
4. create next Term in Policy Administration;
5. preserve legacy reference;
6. reconcile documents and Billing.

---

## 126. Shadow Comparison

Before cutover:

- reconstruct Policy snapshot;
- compare coverage;
- compare limits;
- compare deductibles;
- compare premium;
- compare dates;
- compare party roles;
- compare documents;
- classify differences.

---

## 127. Migration Constraints

Migration shall not:

- overwrite legacy evidence;
- invent missing historical facts without marking them;
- collapse multiple Terms;
- merge Product Definition and Policy Snapshot;
- reuse tenant-unsafe identifiers;
- silently change currency;
- omit source references.

---

# Part XXIII — First Motor Insurance Slice

---

## 128. Slice Objective

The first Policy Administration slice should prove issuance and historical contract integrity for one motor product.

---

## 129. Slice Scope

Support:

- one tenant;
- one broker channel;
- one motor Product Definition Version;
- one accepted Quote;
- one applicant;
- one Policyholder;
- one vehicle;
- one primary driver;
- three coverages;
- one Policy Term;
- one Policy Version;
- one premium currency;
- one Policy schedule;
- one certificate;
- one Billing handoff;
- one coverage-at-time query.

---

## 130. Initial Policy Statuses

Pilot statuses:

```text
PENDING_ISSUANCE
ACTIVE
CANCELLED
EXPIRED
VOIDED
```

Endorsement and Renewal states are added in subsequent slices.

---

## 131. Initial Snapshot Content

Persist:

- Product ID and Version;
- Policyholder snapshot;
- broker reference;
- vehicle snapshot;
- driver snapshot;
- liability coverage;
- collision coverage;
- comprehensive coverage;
- limits;
- deductibles;
- exclusions;
- premium;
- taxes;
- fee;
- Rating Evidence;
- Underwriting Evidence;
- Package Evidence;
- Quote acceptance evidence.

---

## 132. Initial Billing Handoff

Send:

- Policy ID;
- Term ID;
- Policy Version ID;
- payer Party ID;
- total premium;
- taxes;
- fee;
- requested billing preference;
- source hash;
- idempotency key.

A mock or basic Billing consumer may be used initially.

---

## 133. Initial Documents

Generate:

- Policy Schedule;
- Proof of Insurance or Certificate.

Preserve:

- template package evidence;
- Policy Version hash;
- generated file hash;
- generation time;
- recipient role.

---

## 134. Pilot Exclusions

Exclude:

- multiple vehicles;
- fleet policies;
- multiple Terms;
- full endorsement;
- full renewal;
- production cancellation;
- production claims;
- complex billing;
- commissions;
- multi-language wording;
- multiple jurisdictions;
- reinsurance;
- advanced AI.

---

## 135. Pilot Exit Criteria

- accepted Quote issues exactly one Policy;
- Policy Number is unique;
- Term and Policy Version are created;
- Snapshot is immutable;
- current and historical queries work;
- Package, Rating, Underwriting, and acceptance evidence are preserved;
- Policy documents are generated;
- Billing handoff is idempotent;
- Claims coverage query returns correct Policy Version;
- tenant isolation passes;
- duplicate issuance is rejected safely;
- observability and runbooks work;
- Product Studio outage does not stop policy inquiry;
- business owner accepts the result.

---

# Part XXIV — Risks and Trade-Offs

---

## 136. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-POL-001 | Policy is reconstructed from current Product metadata | Historical and legal error | Immutable Policy Snapshot |
| INS-POL-002 | Policy changes overwrite current row | Lost history | Policy Version model |
| INS-POL-003 | Duplicate issuance creates multiple contracts | Financial and legal risk | Idempotency and unique source references |
| INS-POL-004 | Billing status changes Policy directly | Ownership violation | Explicit cancellation contract |
| INS-POL-005 | Policy and Term are merged | Renewal history weakness | Separate Policy and Term |
| INS-POL-006 | Document is not bound to Policy Version | Evidence failure | Content hash and template evidence |
| INS-POL-007 | Claims uses current product rules | Wrong coverage assessment | Policy-time coverage inquiry |
| INS-POL-008 | Policy Number allocation is unsafe | Duplicate references | Concurrency-safe numbering |
| INS-POL-009 | Backdated changes are uncontrolled | Financial and claims impact | Special authorization and impact analysis |
| INS-POL-010 | Search index is treated as authoritative | Stale decisions | Direct Policy retrieval |
| INS-POL-011 | Snapshots become unvalidated JSON | Data-quality and reporting issues | Hybrid relational and schema validation |
| INS-POL-012 | Pilot expands into full Policy Administration | Delivery delay | Narrow issuance-first slice |

---

## 137. Trade-Offs

### 137.1 Immutable Versions versus Storage

Policy Versions and snapshots increase storage.

They provide legal, claims, billing, and audit reliability.

### 137.2 Separate Policy and Term versus Simplicity

A separate Term model adds complexity.

It is required for renewals, lapse, expiration, and long-term history.

### 137.3 Rich Snapshot versus Reference-Only Model

References reduce duplication.

Snapshots protect against changed Product, Party, Rating, Underwriting, and wording data.

### 137.4 Synchronous Issuance versus Operational Resilience

A synchronous issued response is convenient.

Documents, Billing, and notifications may complete asynchronously after Policy commit.

### 137.5 Modular Monolith versus Independent Service

A module is faster initially.

The context boundary supports later extraction when scale, security, or ownership requires it.

---

# Part XXV — Confirmed Decisions

---

## 138. Architecture Decisions

This document confirms:

1. Policy Administration owns issued insurance contracts.
2. Policy, Policy Term, Policy Version, and Policy Snapshot are distinct concepts.
3. Historical Policy Versions are immutable.
4. Product Definition is not Policy state.
5. Issuance uses an explicit authenticated and idempotent command.
6. Proposal database rows are not copied directly.
7. Every issued Policy preserves Product, Rating, Underwriting, Package, and acceptance evidence.
8. Policy Number is separate from Policy ID.
9. Policy status is separate from Billing status.
10. Billing owns receivables and payment state.
11. Claims owns Coverage Assessment but uses Policy-time contract facts.
12. Endorsement, Renewal, Cancellation, and Reinstatement use explicit source transactions.
13. Policy documents bind to one Policy Version.
14. Current and historical Policy inquiries are distinct.
15. Search is derived and not authoritative.
16. Backdated changes require elevated control.
17. Context-owned tables and migrations are mandatory.
18. State changes and outbox events commit atomically.
19. The first implementation slice is motor-policy issuance with one Term and one Version.
20. The next document is Endorsement, Renewal, and Cancellation Architecture.

---

# Part XXVI — Review and Approval

---

## 139. Review Questions

1. Is Policy Administration ownership clear?
2. Are Policy, Term, Version, and Snapshot separated correctly?
3. Is issuance sufficiently controlled?
4. Is Policy Number architecture appropriate?
5. Are effective-dating rules complete?
6. Is Policy Snapshot content sufficient?
7. Are party and insured-object snapshots appropriate?
8. Are premium and Billing boundaries clear?
9. Is Claims coverage inquiry properly separated?
10. Are policy-change boundaries correct?
11. Are APIs and events aligned with ownership?
12. Are persistence and constraints sufficient?
13. Are security and privacy controls adequate?
14. Is migration direction practical?
15. Is the motor-policy slice narrow enough?

---

## 140. Approval Criteria

This document may move from `Draft` to `Review` when:

- context boundaries;
- aggregate structure;
- lifecycle;
- Term model;
- Version model;
- Snapshot model;
- issuance;
- numbering;
- effective dating;
- party roles;
- insured objects;
- coverage;
- premium;
- documents;
- Billing boundary;
- Claims boundary;
- policy-change boundaries;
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

- Policy Administration Architect approves;
- Insurance Domain Architect approves;
- Proposal and Quote Owner approves;
- Product and Coverage Owner approves;
- Rating Owner approves;
- Underwriting Owner approves;
- Endorsement Owner approves;
- Renewal Owner approves;
- Cancellation Owner approves;
- Billing Owner approves;
- Claims Owner approves;
- Party and Intermediary Owner approves;
- Insurance Document Owner approves;
- Security Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Program Delivery Lead approves.

---

## 141. References

### 141.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 141.2 External Reference Areas

- policy administration systems;
- insurance contract versioning;
- effective-dated policy models;
- policy issuance;
- policy numbering;
- claims coverage verification;
- billing handoff;
- document evidence;
- event-driven domain modeling;
- insurance migration patterns.
