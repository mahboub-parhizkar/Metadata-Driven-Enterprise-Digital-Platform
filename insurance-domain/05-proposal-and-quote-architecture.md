# Proposal and Quote Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-28  
Author: Enterprise Platform Architecture Team  
Document ID: INS-PRQ-005  
Owner: Proposal and Quote Domain Architect  
Review Date: 2026-10-28  

---

## 1. Purpose

This document defines the architecture for Proposal and Quote within the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

Proposal and Quote is the pre-contract business capability responsible for transforming an insurance application into one or more valid, explainable, and governable offers.

The context coordinates:

- product selection;
- application capture;
- party association;
- insured-object capture;
- coverage selection;
- validation;
- enrichment;
- rating;
- underwriting;
- quote generation;
- quote revision;
- quote acceptance;
- withdrawal;
- expiration;
- issuance handoff.

The Proposal and Quote context shall remain the authoritative owner of pre-contract insurance state.

It shall not delegate business ownership to:

- the form renderer;
- Product Studio;
- Metadata Runtime;
- Rating;
- Underwriting;
- Workflow Runtime;
- external broker systems;
- document generation;
- payment providers.

This architecture prevents common implementation failures such as:

- treating a form submission as a Proposal aggregate;
- creating quotes without preserving the exact proposal version;
- rerating without invalidating prior offers;
- accepting an expired quote;
- allowing mutable Product Studio drafts to influence an active quote;
- overwriting applicant declarations;
- hiding proposal state inside workflow history;
- issuing a policy by copying proposal database tables;
- storing uncontrolled external payloads as canonical proposal data;
- allowing a quote to become binding without explicit acceptance evidence.

This document defines:

- context boundaries;
- aggregate ownership;
- Proposal and Quote models;
- lifecycle states;
- proposal versions;
- application snapshots;
- party and insured-object references;
- coverage selection;
- validation;
- enrichment;
- rating and underwriting orchestration;
- quote creation;
- quote revision;
- validity;
- acceptance;
- withdrawal and expiration;
- issuance handoff;
- workflow boundaries;
- Product Studio and Runtime Provider integration;
- APIs;
- events;
- persistence;
- security;
- privacy;
- observability;
- testing;
- motor-insurance first slice;
- risks;
- governance.

---

## 2. Relationship to Other Documents

This document follows:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`

It precedes:

1. `insurance-domain/06-policy-administration-architecture.md`
2. `insurance-domain/07-endorsement-renewal-and-cancellation.md`
3. `insurance-domain/08-claims-architecture.md`
4. `insurance-domain/09-billing-payments-and-collections.md`
5. `insurance-domain/10-party-broker-and-commission.md`
6. `insurance-domain/11-insurance-api-and-event-catalogue.md`
7. `insurance-domain/12-insurance-integration-map.md`
8. `insurance-domain/13-regulatory-security-and-audit.md`
9. `insurance-domain/14-insurance-data-and-reporting.md`
10. `insurance-domain/15-insurance-test-strategy.md`
11. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on:

- Product and Coverage;
- Rating;
- Underwriting;
- Party and Intermediary;
- Product Studio;
- Metadata Runtime;
- Form Runtime;
- Rule Runtime;
- Decision Runtime;
- Workflow Runtime;
- Integration Hub;
- Document Service;
- Notification Service;
- Identity;
- Tenant Management;
- Audit;
- File Storage;
- Search;
- Reporting;
- OpenTelemetry;
- PostgreSQL;
- Redis;
- Kafka.

---

## 3. Audience

Primary readers include:

- Proposal and Quote Domain Architects;
- insurance product owners;
- digital-sales teams;
- broker-channel teams;
- underwriting teams;
- rating teams;
- backend engineers;
- frontend engineers;
- workflow architects;
- API architects;
- integration architects;
- security architects;
- data architects;
- QA engineers;
- operations engineers;
- regulatory and audit teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- proposal creation;
- proposal updates;
- proposal versions;
- application snapshots;
- applicant roles;
- insured objects;
- coverage selection;
- validation;
- enrichment;
- product availability;
- rating requests;
- underwriting cases;
- quote generation;
- quote versions;
- quote validity;
- quote acceptance;
- declarations;
- consent;
- withdrawal;
- expiration;
- conversion readiness;
- issuance handoff;
- APIs;
- events;
- persistence;
- security;
- operations;
- testing.

### 4.2 Out of Scope

- product-authoring details;
- rating algorithms;
- underwriting authority internals;
- policy aggregate design;
- invoice and receivable design;
- payment execution;
- claims;
- commission settlement;
- final user-interface design;
- final broker-portal architecture;
- final customer-identity verification vendor;
- final digital-signature vendor;
- final regulatory wording.

---

## 5. Architectural Objectives

The architecture shall:

1. Make Proposal the authoritative pre-contract aggregate.
2. Preserve immutable Proposal Versions.
3. Link every Quote to one exact Proposal Version.
4. Preserve exact product, rating, underwriting, and package evidence.
5. Support multiple quote versions without overwriting history.
6. Support direct, broker, partner, and assisted channels.
7. Support partial saves and resumable applications.
8. Separate validation, enrichment, rating, and underwriting.
9. Prevent expired or superseded quotes from being accepted.
10. Support explicit declarations and consent.
11. Support idempotent acceptance and issuance handoff.
12. Protect personal and sensitive risk data.
13. Remain operational when Product Studio is unavailable.
14. Use workflows only for coordination.
15. Support future product lines and jurisdictions.

---

# Part I — Context Boundaries

---

## 6. Proposal and Quote Context Responsibilities

The context owns:

- Proposal;
- Proposal Number;
- Proposal Version;
- Application Data Snapshot;
- Applicant Role Reference;
- Insured Object;
- Coverage Selection;
- Validation State;
- Enrichment Reference;
- Rating Reference;
- Underwriting Reference;
- Quote;
- Quote Version;
- Quote Validity;
- Quote Acceptance;
- Proposal Withdrawal;
- Proposal Expiration;
- Issuance Request Reference;
- Proposal Evidence.

---

## 7. Responsibilities Not Owned

The context does not own:

- Product Definition;
- Coverage Definition;
- rating formula;
- Rating Result;
- Underwriting Decision;
- Party master;
- policy contract;
- invoice;
- payment;
- authentication;
- connector configuration;
- document templates.

---

## 8. System-of-Record Matrix

| Business Fact | Owner |
|---|---|
| Product Definition Version | Product and Coverage |
| Published form or rule package | Metadata Runtime |
| Current business Party | Party and Intermediary |
| Proposal state | Proposal and Quote |
| Proposal Version | Proposal and Quote |
| Rating Result | Rating |
| Underwriting Decision | Underwriting |
| Quote and validity | Proposal and Quote |
| Quote acceptance | Proposal and Quote |
| Policy | Policy Administration |
| Generated quote document | Insurance Document |
| Identity authentication | Identity Platform |
| Tenant | Tenant Management |

---

## 9. Context Interaction

```mermaid
flowchart LR
    Channel["Customer or Broker Channel"]
    Form["Form Runtime"]
    Proposal["Proposal and Quote"]
    Product["Product and Coverage"]
    Rating["Rating"]
    UW["Underwriting"]
    Party["Party and Intermediary"]
    Integration["Integration Hub"]
    Docs["Insurance Document"]
    Policy["Policy Administration"]
    Workflow["Workflow Runtime"]

    Channel --> Form
    Form --> Proposal
    Proposal --> Product
    Proposal --> Party
    Proposal --> Integration
    Proposal --> Rating
    Proposal --> UW
    Proposal --> Docs
    Proposal --> Policy
    Proposal --> Workflow
```

---

# Part II — Proposal Aggregate

---

## 10. Proposal Definition

A Proposal is an application for insurance before a legally binding policy exists.

It represents:

- requested insurance;
- applicant intent;
- risk information;
- requested effective date;
- selected coverages;
- current processing state;
- pre-contract evidence.

It does not represent:

- an issued policy;
- a receivable;
- a payment;
- a claim;
- a published product definition.

---

## 11. Proposal Aggregate Root

Canonical fields:

```text
proposalId
proposalNumber
tenantId
productId
selectedProductVersionId
channel
jurisdiction
requestedEffectiveDate
status
currentProposalVersionId
currentQuoteId
applicantRoleReferences
insuredObjects
coverageSelections
validationSummary
ratingReference
underwritingReference
issuanceReference
createdAt
updatedAt
version
```

---

## 12. Proposal Number

Proposal Number is:

- human-readable;
- tenant-scoped;
- separate from Proposal ID;
- generated by an owned numbering policy;
- immutable after assignment;
- safe for support and inquiry;
- not used as an authorization boundary.

---

## 13. Proposal Lifecycle

Recommended Proposal states:

```text
DRAFT
DATA_COMPLETE
VALIDATED
RATING_PENDING
RATED
UNDERWRITING_PENDING
REFERRED
QUOTABLE
QUOTED
ACCEPTED
ISSUANCE_PENDING
CONVERTED
WITHDRAWN
EXPIRED
DECLINED
CANCELLED
```

---

## 14. Lifecycle Diagram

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
    UNDERWRITING_PENDING --> QUOTABLE
    QUOTABLE --> QUOTED
    QUOTED --> ACCEPTED
    ACCEPTED --> ISSUANCE_PENDING
    ISSUANCE_PENDING --> CONVERTED

    DRAFT --> WITHDRAWN
    DATA_COMPLETE --> WITHDRAWN
    VALIDATED --> WITHDRAWN
    QUOTED --> WITHDRAWN
    QUOTED --> EXPIRED
    UNDERWRITING_PENDING --> DECLINED
    REFERRED --> DECLINED
    ACCEPTED --> CANCELLED
```

---

## 15. Lifecycle Rules

- `DRAFT` may be incomplete.
- `DATA_COMPLETE` means required application fields are present.
- `VALIDATED` means structural and business validation passed.
- `RATED` requires one current valid Rating Result.
- `QUOTABLE` requires acceptable Underwriting Decision.
- `QUOTED` requires at least one active Quote Version.
- `ACCEPTED` requires valid acceptance evidence.
- `CONVERTED` requires Policy issuance confirmation.
- `EXPIRED` and `WITHDRAWN` are terminal for new acceptance.
- `DECLINED` requires Underwriting evidence.
- a material change after quote creation creates a new Proposal Version and supersedes affected Quotes.

---

## 16. Proposal Invariants

The aggregate shall enforce:

1. Tenant is mandatory.
2. Product identity is mandatory.
3. Requested effective date is valid.
4. Every current Quote references the current Proposal Version.
5. An expired Quote cannot be accepted.
6. A superseded Quote cannot be accepted.
7. Acceptance is idempotent.
8. A converted Proposal cannot be converted again.
9. Product Version cannot change silently after rating.
10. Material data changes invalidate rating and underwriting references.
11. Applicant role is present before quote.
12. Coverage selections are valid for the selected Product Version.
13. Package evidence exists for metadata-driven validation.
14. Proposal state changes use owned commands.

---

# Part III — Proposal Versioning

---

## 17. Proposal Version

A Proposal Version is an immutable snapshot of proposal content used for:

- validation;
- rating;
- underwriting;
- quote generation;
- acceptance evidence;
- issuance handoff.

Canonical fields:

```text
proposalVersionId
proposalId
versionNumber
schemaVersion
productVersionId
applicationDataSnapshot
partyRoleSnapshots
insuredObjectSnapshots
coverageSelections
requestedEffectiveDate
channel
jurisdiction
metadataEvidence
contentHash
createdAt
createdBy
supersedesVersionId
```

---

## 18. When a New Version Is Required

Create a new Proposal Version when a material input changes.

Examples:

- Product Definition Version;
- requested effective date;
- applicant declaration;
- insured object;
- driver;
- risk attribute;
- coverage selection;
- limit;
- deductible;
- jurisdiction;
- channel;
- payment-plan selection when pricing is affected.

---

## 19. Non-Material Changes

Non-material operational changes may not require a new Proposal Version.

Examples:

- support note;
- internal assignment;
- display preference;
- non-binding contact preference;
- workflow correlation.

The materiality policy shall be explicit and versioned.

---

## 20. Proposal Version Hash

The content hash should cover:

- product version;
- application data;
- party snapshots;
- insured objects;
- coverage selections;
- requested effective date;
- channel;
- jurisdiction;
- declarations affecting risk.

The hash supports:

- duplicate detection;
- evidence;
- acceptance binding;
- rating binding;
- underwriting binding;
- issuance validation.

---

# Part IV — Application Capture

---

## 21. Form Runtime Boundary

Form Runtime:

- renders the resolved form package;
- validates presentation-level schema;
- captures user input;
- emits a structured submission.

Proposal and Quote:

- validates business meaning;
- stores the Application Data Snapshot;
- manages lifecycle;
- determines whether data is materially complete;
- invokes Rating and Underwriting.

The form itself is not the Proposal aggregate.

---

## 22. Application Data Snapshot

Canonical fields:

```text
schemaVersion
formArtifactId
formPackageId
formPackageHash
activationId
capturedAt
capturedBy
sourceChannel
data
validationEvidence
contentHash
```

---

## 23. Partial Save

The context should support:

- save draft;
- resume;
- autosave;
- explicit completion;
- abandonment;
- timeout;
- version-safe update.

Partial save shall:

- validate tenant;
- preserve optimistic concurrency;
- prevent cross-session overwrite;
- avoid triggering binding decisions prematurely;
- classify sensitive fields.

---

## 24. Dynamic Questions

Dynamic questions may depend on:

- prior answers;
- product version;
- jurisdiction;
- channel;
- insured-object type;
- eligibility;
- underwriting referral;
- external enrichment.

Dynamic behavior is driven by governed metadata and Runtime Providers.

The Proposal aggregate stores answers and evidence, not the display logic.

---

## 25. Declarations

Declarations may include:

- truthfulness;
- completeness;
- authorization to obtain information;
- prior-loss disclosure;
- vehicle-use declaration;
- consent to electronic delivery;
- consent to data processing.

Declaration records include:

```text
declarationCode
declarationVersion
accepted
acceptedAt
acceptedBy
channel
evidenceReference
```

---

# Part V — Party and Insured Object Association

---

## 26. Party References

Proposal may reference:

- applicant;
- policyholder candidate;
- insured person;
- driver;
- owner;
- payer;
- beneficiary;
- broker;
- agent.

Current Party data is obtained through Party and Intermediary.

Proposal preserves required snapshots.

---

## 27. Party Snapshot Use

Proposal Version may preserve:

- legal name;
- date of birth where permitted;
- address;
- contact details;
- role;
- identifiers;
- broker identity.

Snapshots support:

- rating;
- underwriting;
- acceptance;
- issuance evidence;
- later dispute resolution.

---

## 28. Insured Object

Canonical proposal-side object:

```text
proposalInsuredObjectId
insuredObjectType
sourcePartyId
objectData
riskAttributes
externalReferences
schemaVersion
contentHash
```

---

## 29. Motor Vehicle Example

Motor proposal object may include:

```text
vehicleId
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
```

---

## 30. Driver Example

Driver association may include:

```text
partyId
role
licenseRegion
licenseYears
dateOfBirth
claimsCount
convictionsCount
primaryDriver
relationshipToApplicant
```

Sensitive data remains access-controlled.

---

# Part VI — Coverage Selection

---

## 31. Coverage Selection Model

Canonical fields:

```text
coverageSelectionId
coverageDefinitionId
coverageOptionId
insuredObjectReference
selectedLimit
selectedDeductible
selected
effectiveAt
source
selectionEvidence
```

---

## 32. Coverage Validation

Validation includes:

- coverage belongs to Product Definition Version;
- mandatory coverage selected;
- prohibited combination rejected;
- required dependency present;
- limit allowed;
- deductible allowed;
- insured object compatible;
- jurisdiction permitted;
- channel permitted;
- applicant eligible.

---

## 33. Defaulting

Defaults may be applied from product metadata.

The proposal record shall distinguish:

- user-selected;
- broker-selected;
- system-defaulted;
- underwriter-imposed;
- migrated.

This distinction matters for consent and explainability.

---

# Part VII — Validation and Enrichment

---

## 34. Validation Layers

Validation occurs in layers:

1. schema validation;
2. required-field validation;
3. cross-field validation;
4. product validation;
5. coverage validation;
6. party-role validation;
7. insured-object validation;
8. jurisdiction validation;
9. channel validation;
10. eligibility precheck.

---

## 35. Validation Result

Canonical result:

```text
validationId
proposalVersionId
status
errors
warnings
ruleEvidence
packageEvidence
validatedAt
```

Statuses:

```text
VALID
VALID_WITH_WARNINGS
INVALID
```

---

## 36. External Enrichment

Potential enrichment:

- vehicle data;
- address validation;
- prior insurance;
- claims history;
- sanctions;
- identity verification;
- property data;
- credit-related data where lawful.

Integration Hub owns connector mechanics.

Proposal stores normalized references and evidence.

---

## 37. Enrichment Rules

External enrichment shall:

- require purpose and permission;
- be tenant-aware;
- use canonical operations;
- preserve source and timestamp;
- preserve confidence or match result;
- avoid silently overwriting applicant declarations;
- expose discrepancies for resolution.

---

## 38. Applicant versus External Data

When applicant data conflicts with external data:

- preserve both;
- record discrepancy;
- determine resolution policy;
- route to validation or underwriting;
- avoid silent replacement;
- preserve evidence.

---

# Part VIII — Rating Coordination

---

## 39. Rating Request Creation

Proposal creates a Rating Request from one immutable Proposal Version.

The request includes:

- proposal and version;
- product version;
- insured objects;
- coverage selections;
- risk attributes;
- effective date;
- jurisdiction;
- channel;
- package evidence;
- idempotency key.

---

## 40. Rating Binding

A Rating Result is valid for Proposal only when:

- Proposal Version ID matches;
- product version matches;
- purpose is `NEW_BUSINESS`;
- result is not expired;
- currency matches product context;
- content hash matches;
- required warnings are acknowledged;
- package evidence is valid.

---

## 41. Rating Invalidation

Invalidate or supersede Rating Result when:

- material proposal data changes;
- effective date changes;
- product version changes;
- coverage changes;
- external data becomes stale;
- rating validity expires;
- underwriting requires rerating;
- regulatory rule requires rerating.

---

## 42. Rating Failure

Rating failures are classified as:

- invalid input;
- unsupported product;
- missing reference data;
- incompatible package;
- technical dependency failure;
- calculation error;
- timeout.

The Proposal shall not become `RATED` until an acceptable result exists.

---

# Part IX — Underwriting Coordination

---

## 43. Underwriting Case Creation

Proposal creates an Underwriting Case after:

- required validation passes;
- rating completes or referral conditions are known;
- product version is fixed;
- material proposal content is snapshotted.

---

## 44. Automated Decision

Automated Underwriting may return:

- accept;
- accept with conditions;
- refer;
- decline;
- request information.

Proposal stores only the reference and summary.

Underwriting owns the authoritative decision.

---

## 45. Referral Handling

A referred Proposal may:

- enter a work queue;
- request documents;
- request corrected data;
- request inspection;
- request rerating;
- await manual decision.

Proposal status becomes `REFERRED`.

Workflow Runtime may coordinate tasks.

---

## 46. Decision Binding

An Underwriting Decision is valid only when:

- Proposal Version matches;
- product version matches;
- purpose is new business;
- decision has not expired;
- conditions are satisfied or accepted;
- authority is valid;
- required rating reference matches.

---

## 47. Conditional Acceptance

Conditions may require:

- higher deductible;
- lower limit;
- excluded use;
- additional document;
- inspection;
- premium loading;
- payment condition.

Material conditions may require a new Proposal Version and rerating.

---

## 48. Decline

A declined proposal shall preserve:

- decision;
- reason codes;
- product and decision versions;
- effective time;
- authority;
- explanation;
- review or appeal path where applicable.

---

# Part X — Quote Architecture

---

## 49. Quote Definition

A Quote is an insurer offer based on:

- one Proposal Version;
- one Rating Result;
- one acceptable Underwriting Decision;
- one Product Definition Version;
- one requested effective date;
- one set of offered terms.

---

## 50. Quote Aggregate or Entity

Quote may be implemented as:

- a child entity within Proposal for simple products; or
- a separate aggregate for high-volume or independently managed offers.

Initial recommendation:

> Implement Quote as a child entity of Proposal while preserving a separate Quote ID and immutable Quote Versions.

Service extraction may occur later if scale or ownership requires it.

---

## 51. Quote Fields

Canonical fields:

```text
quoteId
quoteNumber
proposalId
currentQuoteVersionId
status
validFrom
validTo
currency
createdAt
acceptedAt
supersededAt
withdrawnAt
version
```

---

## 52. Quote Version

Canonical fields:

```text
quoteVersionId
quoteId
versionNumber
proposalVersionId
ratingResultId
underwritingDecisionId
productVersionId
offeredTerms
premiumSummary
conditions
documentReference
contentHash
createdAt
supersedesVersionId
```

---

## 53. Quote Lifecycle

Recommended states:

```text
DRAFT
OFFERED
ACCEPTED
SUPERSEDED
EXPIRED
WITHDRAWN
DECLINED
CANCELLED
CONVERTED
```

---

## 54. Quote Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> OFFERED
    OFFERED --> ACCEPTED
    OFFERED --> SUPERSEDED
    OFFERED --> EXPIRED
    OFFERED --> WITHDRAWN
    OFFERED --> CANCELLED
    ACCEPTED --> CONVERTED
    ACCEPTED --> CANCELLED
```

---

## 55. Quote Validity

Validity may depend on:

- valid-from and valid-to;
- requested effective date;
- product availability;
- rating validity;
- underwriting validity;
- external data freshness;
- payment or identity conditions;
- jurisdiction.

A Quote cannot be accepted outside its validity interval.

---

## 56. Quote Supersession

A Quote is superseded when:

- a new material Proposal Version is created;
- rerating produces changed premium;
- underwriting conditions change;
- product version changes;
- effective date changes;
- insurer issues a revised offer.

Superseded Quotes remain queryable for evidence.

---

## 57. Offered Terms

Offered Terms include:

- coverages;
- limits;
- deductibles;
- exclusions;
- conditions;
- premium;
- taxes;
- fees;
- effective date;
- expiry date;
- payment-plan eligibility;
- required documents;
- declarations.

---

## 58. Quote Document

The Quote document is generated from:

- Quote Version;
- document template package;
- jurisdiction;
- language;
- product wording references;
- premium breakdown;
- conditions.

Insurance Document Context owns the generated document record.

Proposal stores the reference.

---

# Part XI — Acceptance

---

## 59. Acceptance Requirements

Quote acceptance requires:

- Quote is `OFFERED`;
- current time is within validity;
- Quote Version is current;
- Proposal Version is unchanged;
- required declarations accepted;
- required consent recorded;
- required conditions acknowledged;
- identity and authority validated;
- no blocking underwriting referral;
- idempotency key;
- optimistic concurrency.

---

## 60. Acceptance Record

Canonical fields:

```text
acceptanceId
quoteId
quoteVersionId
proposalId
acceptedAt
acceptedByType
acceptedById
acceptanceChannel
declarations
consentReferences
signatureReference
clientRequestId
contentHash
```

---

## 61. Accepted-By Types

Examples:

- applicant;
- authorized representative;
- broker;
- agent;
- internal staff;
- partner system.

The system validates authority before acceptance.

---

## 62. Digital Signature

Digital signature may be:

- required;
- optional;
- deferred to issuance;
- jurisdiction-specific.

Integration Hub handles signature-provider interaction.

Proposal stores signature evidence reference.

---

## 63. Acceptance Idempotency

Repeated identical acceptance requests shall return the original Acceptance Record.

Same idempotency key with different content shall fail.

---

## 64. Post-Acceptance Changes

After acceptance:

- material changes invalidate acceptance;
- corrections require controlled cancellation or new quote;
- acceptance evidence remains immutable;
- issuance request must use the accepted Quote Version hash.

---

# Part XII — Issuance Handoff

---

## 65. Issuance Boundary

Proposal does not create Policy state directly.

It sends an explicit command to Policy Administration.

---

## 66. Issuance Request

Canonical command content:

```text
issuanceRequestId
proposalId
proposalVersionId
quoteId
quoteVersionId
acceptanceId
tenantId
productId
productVersionId
requestedEffectiveDate
partyRoleSnapshots
insuredObjectSnapshots
coverageSelections
offeredTerms
premiumSummary
ratingEvidence
underwritingEvidence
packageEvidence
documentReferences
idempotencyKey
```

---

## 67. Policy Validation

Policy Administration independently validates:

- idempotency;
- acceptance;
- product version;
- effective date;
- tenant;
- policyholder role;
- coverage snapshot completeness;
- rating evidence;
- underwriting evidence;
- issuance permissions.

---

## 68. Issuance Outcomes

Possible outcomes:

```text
ISSUED
PENDING
REJECTED
DUPLICATE
```

Proposal transitions:

- `ISSUANCE_PENDING` while awaiting result;
- `CONVERTED` after Policy issuance;
- back to controlled review if rejected.

---

## 69. Issuance Failure

Failure reasons may include:

- invalid acceptance;
- stale Quote;
- unsupported product;
- effective-date conflict;
- duplicate issuance;
- missing party data;
- missing evidence;
- policy-number allocation failure;
- downstream unavailability.

Proposal preserves the attempt and reason.

---

# Part XIII — Workflow Architecture

---

## 70. Workflow Use Cases

Workflow Runtime may coordinate:

- long-running application;
- external enrichment;
- manual underwriting;
- document collection;
- acceptance signing;
- issuance retry;
- broker follow-up;
- quote expiration notice.

---

## 71. Workflow Boundaries

Workflow Runtime shall not:

- own Proposal status;
- create Quote without domain command;
- accept Quote directly;
- issue Policy directly;
- update Proposal tables;
- store authoritative applicant declarations.

Every transition occurs through Proposal and Quote commands.

---

## 72. Workflow Determinism

Temporal workflows shall:

- use deterministic workflow code;
- place I/O in Activities;
- preserve Proposal and Quote identifiers;
- use explicit retry policy;
- handle cancellation;
- support versioning and replay;
- avoid embedding mutable Product Studio content.

---

# Part XIV — APIs

---

## 73. Proposal APIs

Representative endpoints:

```text
POST /api/insurance-proposal/v1/proposals
GET  /api/insurance-proposal/v1/proposals/{proposalId}
GET  /api/insurance-proposal/v1/proposals
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/save-draft
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/complete-data
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/validate
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/request-rating
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/request-underwriting
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/generate-quote
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/withdraw
POST /api/insurance-proposal/v1/proposals/{proposalId}/commands/expire
GET  /api/insurance-proposal/v1/proposals/{proposalId}/versions
GET  /api/insurance-proposal/v1/proposals/{proposalId}/evidence
```

---

## 74. Quote APIs

Representative endpoints:

```text
GET  /api/insurance-proposal/v1/quotes/{quoteId}
GET  /api/insurance-proposal/v1/proposals/{proposalId}/quotes
POST /api/insurance-proposal/v1/quotes/{quoteId}/commands/accept
POST /api/insurance-proposal/v1/quotes/{quoteId}/commands/withdraw
POST /api/insurance-proposal/v1/quotes/{quoteId}/commands/cancel
POST /api/insurance-proposal/v1/quotes/{quoteId}/commands/request-issuance
GET  /api/insurance-proposal/v1/quotes/{quoteId}/versions
GET  /api/insurance-proposal/v1/quotes/{quoteId}/document
```

---

## 75. API Requirements

All APIs require:

- authentication;
- tenant validation;
- permission;
- object-level authorization;
- correlation;
- idempotency for commands;
- ETag or aggregate version;
- standard errors;
- OpenAPI;
- audit;
- bounded pagination;
- sensitive-data filtering.

---

## 76. Error Codes

Representative error codes:

```text
PROPOSAL_NOT_FOUND
PROPOSAL_VERSION_CONFLICT
PROPOSAL_INVALID_STATE
PROPOSAL_DATA_INCOMPLETE
PROPOSAL_VALIDATION_FAILED
PRODUCT_NOT_AVAILABLE
RATING_RESULT_INVALID
UNDERWRITING_DECISION_INVALID
QUOTE_NOT_FOUND
QUOTE_EXPIRED
QUOTE_SUPERSEDED
QUOTE_ALREADY_ACCEPTED
QUOTE_ACCEPTANCE_CONFLICT
ISSUANCE_ALREADY_REQUESTED
TENANT_ACCESS_DENIED
```

---

# Part XV — Events

---

## 77. Proposal Events

Representative events:

```text
ProposalCreated
ProposalDraftSaved
ProposalVersionCreated
ProposalDataCompleted
ProposalValidated
ProposalValidationFailed
ProposalRatingRequested
ProposalRated
ProposalUnderwritingRequested
ProposalReferred
ProposalDeclined
ProposalBecameQuotable
ProposalWithdrawn
ProposalExpired
ProposalConverted
```

**Ownership (ADR-030):** Proposal owns conversion/acceptance facts (`ProposalConverted`, and `QuoteAccepted` under Quote Events). Policy owns issuance request/result facts.

---

## 78. Quote Events

Representative events:

```text
QuoteCreated
QuoteOffered
QuoteSuperseded
QuoteExpired
QuoteWithdrawn
QuoteAccepted
QuoteCancelled
```

**Ownership (ADR-030):** Proposal/Quote owns `QuoteAccepted` and `ProposalConverted` (listed under Proposal Events). Policy Administration owns `PolicyIssuanceRequested`, `PolicyIssued`, and `PolicyIssuanceRejected`. Quote acceptance/conversion may *request* issuance; Proposal must not emit Policy issuance lifecycle events.

---

## 79. Event Content

Events include:

- event ID;
- event type;
- version;
- tenant;
- aggregate ID;
- proposal or quote number where allowed;
- status;
- occurred time;
- correlation;
- causation;
- reason codes;
- limited references.

Events shall not contain:

- full application data;
- government identifiers;
- payment credentials;
- full external reports;
- package bytes;
- unrestricted underwriting notes.

---

# Part XVI — Data Architecture

---

## 80. Persistence Ownership

Suggested PostgreSQL schema:

```text
insurance_proposal
```

Core tables:

- proposal;
- proposal_version;
- application_snapshot;
- proposal_party_role;
- proposal_insured_object;
- coverage_selection;
- proposal_validation;
- proposal_enrichment_reference;
- proposal_rating_reference;
- proposal_underwriting_reference;
- quote;
- quote_version;
- quote_acceptance;
- issuance_request;
- proposal_transition;
- proposal_outbox;
- proposal_idempotency.

---

## 81. Proposal Table

Representative fields:

```text
proposal_id
tenant_id
proposal_number
product_id
selected_product_version_id
status
current_proposal_version_id
current_quote_id
requested_effective_date
channel
jurisdiction
aggregate_version
created_at
updated_at
```

---

## 82. Proposal Version Table

Representative fields:

```text
proposal_version_id
proposal_id
version_number
schema_version
product_version_id
application_snapshot_json
party_snapshot_json
insured_object_snapshot_json
coverage_selection_json
requested_effective_date
content_hash
created_at
created_by
supersedes_version_id
```

JSON use is acceptable for immutable line-specific snapshots when validated.

---

## 83. Quote Table

Representative fields:

```text
quote_id
proposal_id
quote_number
status
current_quote_version_id
valid_from
valid_to
currency
aggregate_version
created_at
updated_at
```

---

## 84. Quote Version Table

Representative fields:

```text
quote_version_id
quote_id
version_number
proposal_version_id
rating_result_id
underwriting_decision_id
product_version_id
offered_terms_json
premium_summary_json
conditions_json
document_record_id
content_hash
created_at
supersedes_version_id
```

---

## 85. Constraints

Important constraints:

- Proposal Number unique by tenant.
- Quote Number unique by tenant.
- Proposal Version unique by Proposal and version number.
- Quote Version unique by Quote and version number.
- current Proposal Version belongs to Proposal.
- current Quote belongs to Proposal.
- Acceptance unique for accepted Quote Version.
- one successful Policy conversion per Proposal.
- tenant ID immutable.
- content hashes immutable.

---

## 86. Indexes

Important indexes:

- tenant and proposal number;
- proposal status and updated time;
- product version and status;
- broker or channel reference;
- quote status and validity;
- accepted quotes;
- issuance-pending proposals;
- outbox status and age;
- idempotency key and tenant.

---

## 87. Transaction Boundaries

One transaction should include:

- Proposal state change;
- Proposal Version creation;
- lifecycle transition;
- outbox event;
- idempotency result.

External Rating, Underwriting, Document, and Policy calls occur outside the aggregate transaction through application orchestration.

---

# Part XVII — Security and Privacy

---

## 88. Authorization Roles

Potential permissions:

```text
proposal:create
proposal:read
proposal:update
proposal:validate
proposal:rate
proposal:underwrite
proposal:quote
quote:accept
proposal:withdraw
proposal:issue
proposal:support-read
proposal:evidence-read
```

---

## 89. Object-Level Authorization

Access may depend on:

- tenant;
- applicant;
- broker relationship;
- agent delegation;
- assigned underwriter;
- internal role;
- support session;
- channel;
- jurisdiction.

Knowing a Proposal ID is never sufficient.

---

## 90. Sensitive Data

Proposal may contain:

- personal identifiers;
- date of birth;
- address;
- claims history;
- convictions;
- financial information;
- vehicle identifiers;
- health-related information in some products.

Controls include:

- field classification;
- encryption;
- masking;
- purpose-based access;
- restricted logs;
- limited exports;
- retention policy;
- non-production sanitization.

---

## 91. Broker Access

Broker access requires:

- active appointment;
- tenant relationship;
- product authority;
- customer relationship or consent;
- channel permission;
- transaction scope.

Broker access is evaluated server-side.

---

## 92. Support Access

Support access shall be:

- time-bound;
- tenant-scoped;
- read-only by default;
- reason-based;
- audited;
- masked according to classification.

---

## 93. Consent

Consent records include:

- purpose;
- consent version;
- accepted by;
- accepted at;
- channel;
- withdrawal status;
- evidence reference.

Consent is not inferred from ordinary API use.

---

# Part XVIII — Observability and Operations

---

## 94. Metrics

Recommended metrics:

```text
insurance_proposals_created_total
insurance_proposals_active
insurance_proposal_versions_total
insurance_proposal_validation_failures_total
insurance_proposal_rating_failures_total
insurance_proposal_referrals_total
insurance_quotes_created_total
insurance_quotes_accepted_total
insurance_quotes_expired_total
insurance_quote_acceptance_failures_total
insurance_policy_issuance_requests_total
insurance_policy_issuance_failures_total
insurance_proposal_duration_seconds
```

---

## 95. Funnel Metrics

Measure:

- created to data complete;
- data complete to validated;
- validated to rated;
- rated to quoted;
- quoted to accepted;
- accepted to issued;
- abandonment;
- referral;
- decline;
- expiration.

Funnel analytics must preserve privacy and tenant boundaries.

---

## 96. Dashboards

Recommended dashboards:

- Proposal Volume and Funnel;
- Validation Failures;
- Rating and Underwriting Dependencies;
- Quote Validity and Acceptance;
- Broker Channel Performance;
- Issuance Handoff;
- Error and Retry;
- Tenant Impact;
- Security and Support Access.

---

## 97. Alerts

Alert on:

- proposal creation failure spike;
- validation dependency failure;
- rating or underwriting outage;
- Quote acceptance errors;
- expired Quote acceptance attempts;
- duplicate issuance anomaly;
- outbox backlog;
- sensitive-data logging detection;
- tenant-isolation denial spike.

---

## 98. Runbooks

Required runbooks:

- Proposal API unavailable;
- Rating dependency unavailable;
- Underwriting dependency unavailable;
- Quote generation failure;
- Quote document failure;
- acceptance conflict;
- issuance handoff failure;
- duplicate issuance investigation;
- proposal data-integrity issue;
- cross-tenant access incident;
- outbox backlog;
- stuck workflow.

---

# Part XIX — Testing Strategy

---

## 99. Unit Tests

Test:

- lifecycle transitions;
- materiality rules;
- Proposal Version hash;
- Quote validity;
- acceptance rules;
- supersession;
- withdrawal;
- expiration;
- issuance idempotency;
- reason-code requirements.

---

## 100. Aggregate Tests

Test:

- create Proposal;
- save draft;
- complete data;
- create Proposal Version;
- bind Rating;
- bind Underwriting;
- create Quote;
- supersede Quote;
- accept Quote;
- request issuance;
- mark converted;
- reject invalid transitions.

---

## 101. Repository Tests

Use PostgreSQL through Testcontainers to verify:

- tenant predicates;
- unique numbers;
- optimistic locking;
- immutable versions;
- accepted Quote uniqueness;
- idempotency;
- outbox atomicity;
- indexes;
- migrations.

---

## 102. Contract Tests

Cover:

- Form Runtime submission;
- Product availability;
- Party inquiry;
- Integration Hub enrichment;
- Rating request and result;
- Underwriting case and decision;
- Insurance Document generation;
- Policy issuance.

---

## 103. Security Tests

Attempt:

- cross-tenant access;
- broker without appointment;
- acceptance without authority;
- expired Quote acceptance;
- copied idempotency key;
- sensitive evidence access;
- support-session abuse;
- direct Proposal Version mutation;
- issuance with altered hash.

---

## 104. Performance Tests

Measure:

- draft save latency;
- Proposal Version creation;
- validation;
- quote retrieval;
- acceptance;
- issuance command;
- concurrent updates;
- high-volume broker submissions;
- expiry job.

---

## 105. Resilience Tests

Simulate:

- Product service unavailable;
- Rating unavailable;
- Underwriting unavailable;
- Party unavailable;
- Document Service unavailable;
- Kafka unavailable;
- Redis unavailable;
- Policy Administration unavailable;
- workflow-worker restart.

---

## 106. End-to-End Motor Scenario

1. Create Proposal.
2. Resolve and render motor application form.
3. Save partial data.
4. Complete applicant, vehicle, driver, and coverage data.
5. Create Proposal Version.
6. Validate product and coverage.
7. Enrich vehicle data through mock connector.
8. Request Rating.
9. Receive deterministic premium.
10. Request Underwriting.
11. Receive accept or referral.
12. Create Quote.
13. Generate Quote document.
14. Accept Quote.
15. Send issuance request.
16. Receive Policy-issued result or controlled pending outcome.
17. Verify evidence, events, logs, metrics, and traces.

---

## 107. Architecture Fitness Functions

Automated controls should verify:

1. Form Runtime cannot persist Proposal aggregate state directly.
2. Proposal Version is immutable.
3. Every Quote Version references one Proposal Version.
4. Quote acceptance validates content hash.
5. Expired or superseded Quote cannot be accepted.
6. Material Proposal change invalidates Rating and Underwriting references.
7. Proposal does not query Product Studio drafts.
8. Proposal does not create Policy tables.
9. Proposal does not store Rating algorithm internals as owned data.
10. Sensitive application data is absent from events and logs.
11. Cross-context persistence types are not imported.
12. State and outbox commit atomically.
13. Acceptance is idempotent.
14. One Proposal cannot create multiple successful Policies.
15. Workflow cannot mutate Proposal tables.
16. Every metadata-driven validation stores package evidence.
17. Broker access requires authority.
18. Business Party and Identity User remain separate.
19. External payloads remain behind mappings.
20. Generated Quote document preserves template evidence.

---

# Part XX — First Motor Insurance Slice

---

## 108. Slice Scope

The first implementation should support:

- one tenant;
- one broker channel;
- one motor Product Definition Version;
- one application form;
- one applicant;
- one vehicle;
- one primary driver;
- three coverages;
- one rating model;
- one simple underwriting model;
- one Quote document;
- one acceptance flow;
- issuance-ready payload.

---

## 109. Initial Proposal Fields

Suggested fields:

- applicant name;
- applicant date of birth;
- address;
- requested effective date;
- broker;
- vehicle make;
- model;
- model year;
- vehicle value;
- annual distance;
- use type;
- primary driver;
- claims count;
- selected coverages;
- deductible;
- declarations.

---

## 110. Initial Lifecycle

Pilot states:

```text
DRAFT
VALIDATED
RATED
REFERRED
QUOTED
ACCEPTED
ISSUANCE_PENDING
CONVERTED
WITHDRAWN
EXPIRED
DECLINED
```

---

## 111. Initial Quote Validity

Use a configurable validity duration.

The exact period is product and jurisdiction specific.

The pilot shall test:

- acceptance within validity;
- acceptance after validity;
- supersession;
- effective-date change;
- rerating.

---

## 112. Pilot Exclusions

Exclude:

- multiple vehicles;
- multiple drivers beyond a minimal structure;
- policy payment collection;
- complex discounts;
- multi-language documents;
- multi-country behavior;
- external production data providers;
- production signature provider;
- complex manual underwriting;
- AI-generated decisions.

---

## 113. Pilot Exit Criteria

- Proposal aggregate is stable;
- Proposal Versions are immutable;
- Form package renders;
- validation is reproducible;
- Rating and Underwriting bind to one version;
- Quote Versions are immutable;
- acceptance is secure and idempotent;
- issuance handoff is contract-tested;
- tenant isolation passes;
- Quote document evidence exists;
- operational dashboards and alerts work;
- Product Studio outage does not stop active flow;
- business owner accepts the result.

---

# Part XXI — Risks and Trade-Offs

---

## 114. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-PRQ-001 | Form submission is treated as Proposal truth | Weak lifecycle control | Proposal aggregate ownership |
| INS-PRQ-002 | Proposal changes overwrite history | Rating and dispute inconsistency | Immutable Proposal Versions |
| INS-PRQ-003 | Quote is not bound to Proposal Version | Incorrect acceptance | Version and hash binding |
| INS-PRQ-004 | Expired Quote is accepted | Financial and legal risk | Server-side validity checks |
| INS-PRQ-005 | Rating or Underwriting is not invalidated | Stale offer | Material-change policy |
| INS-PRQ-006 | Broker access is based only on tenant | Unauthorized access | Appointment and object authorization |
| INS-PRQ-007 | External enrichment overwrites declarations | Evidence loss | Preserve discrepancy |
| INS-PRQ-008 | Workflow owns Proposal state | Hidden business truth | Command-owned transitions |
| INS-PRQ-009 | Proposal directly creates Policy rows | Context coupling | Explicit issuance command |
| INS-PRQ-010 | Sensitive data enters events or logs | Privacy breach | Redaction and event minimization |
| INS-PRQ-011 | Multiple issuance retries create duplicate Policy | Duplicate contract | Idempotent issuance |
| INS-PRQ-012 | Pilot scope becomes full sales platform | Delivery delay | Narrow motor slice |

---

## 115. Trade-Offs

### 115.1 Rich Version History versus Storage

Proposal Versions increase storage.

They provide reproducible rating, underwriting, acceptance, and issuance evidence.

### 115.2 Partial Save versus Aggregate Simplicity

Draft saving introduces concurrency and incomplete data.

It is required for realistic customer and broker journeys.

### 115.3 Synchronous Coordination versus Resilience

Immediate validation and rating simplify user experience.

Long-running underwriting and document work may require durable workflows and asynchronous operations.

### 115.4 Child Quote versus Separate Aggregate

A child Quote simplifies the first implementation.

Independent scale, lifecycle, or ownership may justify later extraction.

### 115.5 External Enrichment versus Applicant Control

External data improves accuracy.

Applicant declarations remain preserved and discrepancies are explicit.

---

# Part XXII — Confirmed Decisions

---

## 116. Architecture Decisions

This document confirms:

1. Proposal and Quote owns pre-contract insurance state.
2. A form submission is not the Proposal aggregate.
3. Proposal Versions are immutable.
4. Every Rating Result and Underwriting Decision binds to one Proposal Version.
5. Every Quote Version binds to one Proposal Version.
6. Quote acceptance binds to one Quote Version and content hash.
7. Expired, withdrawn, or superseded Quotes cannot be accepted.
8. Material proposal changes invalidate stale decisions.
9. Proposal does not own Product Definition, Rating, Underwriting, or Policy state.
10. External enrichment preserves source and discrepancies.
11. Workflow Runtime coordinates but does not own Proposal state.
12. Policy issuance uses an explicit idempotent command.
13. One Proposal may produce multiple Quote Versions but only one successful conversion unless business rules explicitly support otherwise.
14. Sensitive application data is minimized in events and telemetry.
15. Broker access requires appointment and object-level authorization.
16. Quote documents preserve template and business evidence.
17. The first slice uses a narrow motor Proposal and Quote flow.
18. Proposal and Quote may begin as one module in a modular monolith.
19. Package evidence is mandatory for metadata-driven behavior.
20. The next document is Policy Administration Architecture.

---

# Part XXIII — Review and Approval

---

## 117. Review Questions

1. Is Proposal ownership clear?
2. Is the Proposal lifecycle complete?
3. Are Proposal Versions defined correctly?
4. Is form behavior sufficiently separated?
5. Are Party and insured-object snapshots appropriate?
6. Are coverage-selection rules complete?
7. Are validation and enrichment boundaries clear?
8. Is Rating binding sufficiently strict?
9. Is Underwriting binding sufficiently strict?
10. Is Quote versioning correct?
11. Are validity and supersession rules complete?
12. Is acceptance evidence sufficient?
13. Is issuance handoff appropriately separated?
14. Are APIs, events, and persistence aligned?
15. Is the motor pilot scope appropriate?

---

## 118. Approval Criteria

This document may move from `Draft` to `Review` when:

- context boundaries;
- Proposal aggregate;
- lifecycle;
- versioning;
- application capture;
- party and object association;
- coverage selection;
- validation;
- enrichment;
- rating coordination;
- underwriting coordination;
- Quote architecture;
- acceptance;
- issuance handoff;
- workflow;
- APIs;
- events;
- data;
- security;
- operations;
- testing;
- pilot;

are accepted.

This document may move from `Review` to `Approved` when:

- Proposal and Quote Architect approves;
- Insurance Domain Architect approves;
- Product and Coverage Owner approves;
- Rating Owner approves;
- Underwriting Owner approves;
- Policy Administration Owner approves;
- Party and Intermediary Owner approves;
- Product Studio Architect approves;
- Metadata Runtime Architect approves;
- Integration Hub Architect approves;
- Security Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Program Delivery Lead approves.

---

## 119. References

### 119.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 119.2 External Reference Areas

- insurance proposal management;
- quote lifecycle;
- digital insurance sales;
- application versioning;
- underwriting referral;
- policy issuance;
- effective dating;
- event-driven domain modeling;
- consent and evidence;
- broker distribution architecture.
