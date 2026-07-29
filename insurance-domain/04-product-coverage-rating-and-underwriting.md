# Product, Coverage, Rating, and Underwriting Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-28  
Author: Enterprise Platform Architecture Team  
Document ID: INS-PCRU-004  
Owner: Product, Rating, and Underwriting Architecture Lead  
Review Date: 2026-10-28  

---

## 1. Purpose

This document defines the architecture for Product and Coverage, Rating, and Underwriting within the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

These capabilities form the business-definition and risk-selection foundation for:

- proposal creation;
- quote generation;
- policy issuance;
- endorsement;
- renewal;
- cancellation;
- reporting;
- regulatory evidence;
- product analytics.

The architecture establishes how insurance products are modeled, governed, published, activated, rated, evaluated, and explained without allowing:

- Product Studio to become the insurance system of record;
- Rating to create invoices or policies;
- Underwriting logic to be hidden inside workflows;
- mutable production behavior;
- product variation through code forks;
- unexplained premium calculations;
- uncontrolled manual overrides;
- tenant-specific divergence without governance;
- current product metadata to rewrite historical transactions.

This document defines:

- Product and Coverage responsibilities;
- Rating responsibilities;
- Underwriting responsibilities;
- business and platform boundaries;
- product-definition lifecycle;
- coverage modeling;
- insured-object and risk-input modeling;
- rating-request and result contracts;
- premium component architecture;
- tax and fee boundaries;
- underwriting case and decision architecture;
- authority and referral;
- Product Studio usage;
- Metadata Runtime usage;
- Rule and Decision Runtime usage;
- effective dating;
- package evidence;
- APIs;
- events;
- persistence;
- security;
- audit;
- observability;
- testing;
- first motor-insurance slice;
- risks and governance.

The design is domain-neutral across insurance lines, while the first implementation target remains motor insurance.

---

## 2. Relationship to Other Documents

This document follows:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`

It precedes:

1. `insurance-domain/05-proposal-and-quote-architecture.md`
2. `insurance-domain/06-policy-administration-architecture.md`
3. `insurance-domain/07-endorsement-renewal-and-cancellation.md`
4. `insurance-domain/08-claims-architecture.md`
5. `insurance-domain/09-billing-payments-and-collections.md`
6. `insurance-domain/10-party-broker-and-commission.md`
7. `insurance-domain/11-insurance-api-and-event-catalogue.md`
8. `insurance-domain/12-insurance-integration-map.md`
9. `insurance-domain/13-regulatory-security-and-audit.md`
10. `insurance-domain/14-insurance-data-and-reporting.md`
11. `insurance-domain/15-insurance-test-strategy.md`
12. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on the shared platform architecture for:

- Product Studio;
- Metadata Runtime;
- Rule Runtime;
- Decision Runtime;
- Expression Runtime;
- Workflow Runtime;
- Integration Hub;
- Identity;
- Tenant Management;
- Audit;
- Document Service;
- Notification Service;
- Reporting;
- File Storage;
- Search;
- OpenTelemetry;
- Kafka;
- PostgreSQL;
- Redis;
- security and deployment standards.

---

## 3. Audience

Primary readers include:

- Product and Coverage Architects;
- Rating Architects;
- Underwriting Architects;
- insurance product managers;
- actuaries;
- underwriting leaders;
- backend engineers;
- Product Studio teams;
- Metadata Runtime teams;
- Rule and Decision Runtime teams;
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

- insurance product definition;
- product versioning;
- coverage definitions;
- coverage options;
- insured-object types;
- risk attributes;
- product availability;
- rating requests;
- rating results;
- premium components;
- discounts;
- loadings;
- taxes;
- fees;
- minimum premium;
- rating evidence;
- underwriting cases;
- referrals;
- automated decisions;
- manual decisions;
- authority levels;
- conditions;
- decline reasons;
- effective dating;
- APIs;
- events;
- data ownership;
- security;
- operations;
- testing.

### 4.2 Out of Scope

- proposal aggregate details;
- policy aggregate details;
- billing receivables;
- payment processing;
- claim adjudication;
- commission settlement;
- final actuarial algorithms;
- final legal wording;
- final tax-engine vendor;
- final UI implementation;
- final production scale targets;
- final jurisdiction-specific underwriting law.

---

## 5. Architectural Objectives

The architecture shall:

1. Define one governed source of insurance product semantics.
2. Keep product definition separate from policy transactions.
3. Make product versions immutable after publication.
4. Support multiple tenants, channels, and jurisdictions.
5. Support reusable coverage definitions.
6. Support line-specific insured-object models.
7. Support deterministic, explainable rating.
8. Distinguish rating results from financial obligations.
9. Support automatic and manual underwriting.
10. Preserve authority, conditions, and reason codes.
11. Preserve exact package and calculation evidence.
12. Support proposal, endorsement, and renewal use cases.
13. Support future product migration.
14. Prevent runtime dependence on Product Studio drafts.
15. Allow controlled extension without code forks.

---

# Part I — Domain Boundaries

---

## 6. Product and Coverage Context

Product and Coverage owns the business meaning of what may be offered.

It owns:

- Insurance Product;
- Product Definition Version;
- Coverage Definition;
- Coverage Option;
- Coverage Package;
- Insured Object Type;
- Risk Attribute Definition;
- Limit Definition;
- Deductible Definition;
- Exclusion Definition;
- Product Availability;
- Product Governance Status;
- Product Migration Reference;
- Product Publication Evidence.

It does not own:

- proposals;
- quotes;
- policies;
- rating calculations;
- underwriting cases;
- invoices;
- payments;
- claims.

---

## 7. Rating Context

Rating owns explainable premium calculation records.

It owns:

- Rating Request;
- Rating Result;
- Premium Component;
- Applied Factor;
- Discount Result;
- Loading Result;
- Tax Result;
- Fee Result;
- Minimum Premium Adjustment;
- Calculation Evidence;
- Rating Simulation.

It does not own:

- product definitions;
- proposal lifecycle;
- policy lifecycle;
- receivables;
- invoices;
- payments;
- accounting entries.

---

## 8. Underwriting Context

Underwriting owns risk-acceptance decisions and authority.

It owns:

- Underwriting Case;
- Referral;
- Underwriting Decision;
- Underwriting Condition;
- Information Request;
- Authority Level;
- Manual Review;
- Escalation;
- Decision Evidence;
- Underwriting Note;
- Approval and Decline records.

It does not own:

- proposal application state;
- product definition;
- policy state;
- billing state;
- claim state.

---

## 9. Context Interaction

```mermaid
flowchart LR
    Product["Product and Coverage"]
    Rating["Rating"]
    UW["Underwriting"]
    Proposal["Proposal and Quote"]
    Endorsement["Endorsement"]
    Renewal["Renewal"]
    Studio["Product Studio"]
    Runtime["Metadata Runtime"]
    Rule["Rule Runtime"]
    Decision["Decision Runtime"]
    Integration["Integration Hub"]

    Studio --> Product
    Product --> Runtime
    Product --> Rating
    Product --> UW

    Proposal --> Rating
    Proposal --> UW
    Endorsement --> Rating
    Endorsement --> UW
    Renewal --> Rating
    Renewal --> UW

    Rating --> Runtime
    Rating --> Rule
    UW --> Runtime
    UW --> Decision
    UW --> Integration
```

---

## 10. System-of-Record Decisions

| Business Fact | Owner |
|---|---|
| Product identity | Product and Coverage |
| Product Definition Version | Product and Coverage |
| Coverage Definition | Product and Coverage |
| Published metadata package | Metadata Runtime |
| Rating Request | Rating |
| Rating Result | Rating |
| Underwriting Case | Underwriting |
| Underwriting Decision | Underwriting |
| Proposal | Proposal and Quote |
| Policy | Policy Administration |
| Invoice | Billing |
| Payment | Payment |

---

# Part II — Product and Coverage Architecture

---

## 11. Insurance Product

An Insurance Product is a stable business identity.

Examples:

- Personal Motor;
- Commercial Motor;
- Homeowners;
- Travel;
- Small Commercial Property.

It contains stable identity and ownership, not runtime behavior.

Canonical attributes:

```text
productId
tenantScope
productCode
name
description
lineOfBusiness
productFamily
owner
lifecycleStatus
createdAt
updatedAt
version
```

---

## 12. Product Definition Version

A Product Definition Version represents one immutable governed version of an Insurance Product.

Canonical attributes:

```text
productVersionId
productId
version
effectiveInterval
jurisdictionScope
channelScope
tenantScope
governanceStatus
publicationStatus
packageEvidence
supersedesVersionId
createdAt
approvedAt
publishedAt
```

A new version is required when material behavior changes.

Examples:

- coverage structure;
- eligibility;
- rating model;
- underwriting model;
- wording;
- tax;
- fee;
- channel availability;
- jurisdiction;
- required documents.

---

## 13. Product Lifecycle

Recommended lifecycle:

```text
DRAFT
→ IN_REVIEW
→ APPROVED
→ PUBLISHED
→ ACTIVE
→ DEPRECATED
→ RETIRED
```

Important distinctions:

- `APPROVED` means business governance completed.
- `PUBLISHED` means immutable runtime package created.
- `ACTIVE` means eligible for business use through activation.
- `DEPRECATED` means existing transactions may continue but new use is restricted.
- `RETIRED` means no new business use.

Product lifecycle and Metadata Runtime package lifecycle remain separate but correlated.

---

## 14. Product Governance

Product governance should require:

- named product owner;
- actuarial approval where applicable;
- underwriting approval;
- legal or compliance approval;
- document approval;
- test evidence;
- migration impact analysis;
- rollback version;
- effective date;
- tenant and jurisdiction scope.

---

## 15. Product Definition Composition

A Product Definition Version may compose:

- coverage definitions;
- forms;
- validation rules;
- rating rules;
- rating tables;
- underwriting decisions;
- workflow definitions;
- document templates;
- notification templates;
- integration mappings;
- reference-data versions.

The definition should use explicit references rather than embedded copies where a shared artifact is governed independently.

---

## 16. Coverage Definition

A Coverage Definition describes one type of protection.

Canonical attributes:

```text
coverageDefinitionId
coverageCode
name
description
coverageCategory
insuredObjectType
perils
mandatory
optional
defaultSelection
effectiveInterval
jurisdictionScope
limitDefinition
deductibleDefinition
exclusions
wordingReferences
```

---

## 17. Coverage Types

Common categories:

- liability;
- property damage;
- bodily injury;
- collision;
- comprehensive;
- medical benefit;
- travel cancellation;
- baggage;
- business interruption;
- legal expense;
- assistance.

Coverage categories are governed but extensible.

---

## 18. Coverage Option

A Coverage Option defines one selectable configuration.

It may include:

- allowed limit values;
- allowed deductible values;
- default value;
- eligibility reference;
- dependency reference;
- exclusivity reference;
- premium basis;
- document requirement;
- display metadata.

---

## 19. Coverage Package

A Coverage Package groups coverage options for business convenience.

Examples:

- Basic;
- Standard;
- Premium;
- Statutory Minimum.

A Coverage Package is not the same as a Metadata Runtime Package.

To avoid confusion, code and APIs should use explicit names such as:

```text
coverageBundle
runtimePackage
```

where necessary.

---

## 20. Coverage Dependency Rules

Coverage dependencies may include:

- requires another coverage;
- excludes another coverage;
- limit constrained by another coverage;
- deductible constrained by risk class;
- mandatory for jurisdiction;
- prohibited for product variant;
- allowed only for specified insured-object type.

These rules may be authored in Product Studio and executed through Rule Runtime.

The Product and Coverage context owns their business meaning and approval.

---

## 21. Limit Definition

Limit types include:

- per occurrence;
- per person;
- per item;
- annual aggregate;
- policy aggregate;
- sublimit;
- statutory limit.

Canonical fields:

```text
limitDefinitionId
limitType
currency
minimum
maximum
increment
allowedValues
defaultValue
aggregationBasis
```

---

## 22. Deductible Definition

Deductible types include:

- fixed amount;
- percentage;
- waiting period;
- franchise;
- annual aggregate;
- per occurrence.

Canonical fields:

```text
deductibleDefinitionId
deductibleType
currency
minimum
maximum
allowedValues
defaultValue
basis
```

---

## 23. Exclusions and Conditions

Exclusions and conditions may exist at:

- product level;
- coverage level;
- insured-object level;
- jurisdiction level;
- policy-specific underwriting level.

The source and precedence must be explicit.

Issued policies preserve snapshots of applied exclusions and conditions.

---

## 24. Insured Object Type

Examples:

- Vehicle;
- Property;
- Person;
- Trip;
- Shipment;
- Business Operation;
- Equipment.

Canonical fields:

```text
insuredObjectTypeId
code
name
schemaReference
validationReference
riskAttributes
classification
version
```

---

## 25. Risk Attribute Definition

A Risk Attribute Definition describes one input used by Rating or Underwriting.

Canonical fields:

```text
riskAttributeId
code
name
dataType
required
classification
sourceType
allowedValues
validationReference
effectiveInterval
```

Source types may include:

- user input;
- external enrichment;
- derived value;
- reference data;
- prior transaction;
- manual underwriter input.

---

## 26. Motor Risk Attributes

Initial motor attributes may include:

- vehicle identification number;
- make;
- model;
- model year;
- vehicle value;
- use type;
- annual distance;
- garaging region;
- driver age;
- license history;
- claims history;
- convictions;
- prior insurance;
- financing status;
- anti-theft equipment.

Not all fields are required in the first slice.

---

## 27. Product Availability

Product Availability determines whether a Product Definition Version may be offered.

Possible dimensions:

- tenant;
- tenant group;
- jurisdiction;
- channel;
- broker;
- customer segment;
- effective time;
- campaign;
- risk class.

Product Availability is a business rule.

Metadata Runtime Activation determines which exact package is resolved.

Both must pass.

---

## 28. Product Migration

Product Migration defines how a transaction may move from one Product Definition Version to another.

Use cases:

- renewal;
- regulatory change;
- product consolidation;
- deprecated coverage replacement;
- tenant migration.

Migration should define:

- source version;
- target version;
- mapping;
- compatibility;
- mandatory changes;
- optional changes;
- customer notice;
- underwriting impact;
- rating impact;
- document impact.

---

# Part III — Product Studio and Publication

---

## 29. Product Studio Role

Product Studio provides authoring capabilities for:

- Product Definition Version;
- Coverage Definitions;
- risk schemas;
- forms;
- rules;
- decisions;
- rating artifacts;
- documents;
- workflows;
- mappings.

It does not own:

- business approval authority;
- active policy state;
- proposals;
- rating results;
- underwriting cases.

---

## 30. Product Authoring Flow

```mermaid
flowchart LR
    Draft["Draft Product Version"]
    Validate["Validate"]
    Review["Business Review"]
    Approve["Approve"]
    Publish["Publish Immutable Package"]
    Register["Register in Metadata Runtime"]
    Activate["Activate for Context"]

    Draft --> Validate --> Review --> Approve --> Publish --> Register --> Activate
```

---

## 31. Product Validation

Validation should include:

- schema validity;
- dependency closure;
- coverage dependency consistency;
- missing required artifact;
- unsupported provider version;
- jurisdiction completeness;
- rating-table completeness;
- underwriting-decision completeness;
- document requirement coverage;
- forbidden secrets;
- duplicate codes;
- invalid effective intervals;
- product migration compatibility.

---

## 32. Product Publication

Publication produces:

- immutable package;
- manifest;
- content hash;
- dependency locks;
- provider requirements;
- schema versions;
- product-version identity;
- approval evidence;
- publication evidence.

---

## 33. Runtime Independence

After publication:

- Product Studio may be unavailable;
- Metadata Runtime still resolves active packages;
- Rating and Underwriting still execute;
- proposals and policy transactions continue;
- historical evidence remains available.

---

# Part IV — Rating Architecture

---

## 34. Rating Purpose

Rating calculates premium-related outputs for:

- new business;
- endorsement;
- renewal;
- cancellation adjustment;
- simulation;
- product testing.

Rating must be:

- deterministic for identical governed inputs;
- effective-dated;
- explainable;
- tenant-aware;
- jurisdiction-aware;
- reproducible;
- versioned;
- auditable.

---

## 35. Rating Request

Canonical request:

```text
ratingRequestId
tenantId
purpose
productVersionId
proposalVersionId
policyVersionId
endorsementId
renewalId
effectiveAt
jurisdiction
channel
insuredObjects
coverageSelections
riskInputs
partyRiskInputs
priorInsuranceInputs
packageEvidence
clientRequestId
```

Only fields relevant to the purpose are required.

---

## 36. Rating Purposes

Supported purpose values:

```text
NEW_BUSINESS
ENDORSEMENT
RENEWAL
CANCELLATION
SIMULATION
MIGRATION
```

Purpose affects:

- input requirements;
- factor selection;
- proration;
- rounding;
- taxes;
- fees;
- output interpretation.

---

## 37. Rating Result

Canonical result:

```text
ratingResultId
ratingRequestId
status
currency
totalPremium
writtenPremium
components
discounts
loadings
taxes
fees
minimumPremiumAdjustment
warnings
referralIndicators
calculationEvidence
createdAt
validUntil
```

---

## 38. Rating Status

Recommended statuses:

```text
COMPLETED
COMPLETED_WITH_WARNINGS
REFERRED
INVALID_INPUT
INCOMPATIBLE_PRODUCT
FAILED
EXPIRED
```

`REFERRED` means rating completed but underwriting review is required.

---

## 39. Premium Components

Premium may be decomposed by:

- coverage;
- insured object;
- risk factor;
- base premium;
- discount;
- loading;
- tax;
- fee;
- minimum premium;
- rounding adjustment.

Example:

```text
Total Premium
  = Base Coverage Premiums
  - Discounts
  + Loadings
  + Taxes
  + Fees
  + Rounding Adjustment
```

The exact formula is product-specific.

---

## 40. Base Premium

Base Premium may be determined from:

- fixed amount;
- rate per exposure;
- table lookup;
- formula;
- external actuarial service;
- model output;
- combination of methods.

Every method requires:

- version;
- effective date;
- input evidence;
- output evidence;
- rounding policy.

---

## 41. Rating Factors

Examples:

- territory;
- vehicle class;
- driver age;
- claims history;
- usage;
- annual distance;
- coverage limit;
- deductible;
- policy duration;
- channel;
- affinity membership.

Applied factors must record:

```text
factorCode
factorVersion
inputValue
resolvedBand
factorValue
basisAmount
resultAmount
reasonCode
```

---

## 42. Discounts

Discounts may include:

- multi-policy;
- loyalty;
- safe driver;
- anti-theft;
- affinity;
- campaign;
- paid-in-full;
- multi-vehicle.

Discount architecture shall define:

- eligibility;
- stacking;
- maximum combined discount;
- ordering;
- jurisdiction restrictions;
- evidence;
- expiry.

---

## 43. Loadings

Loadings may include:

- adverse claims history;
- high-risk use;
- unusual territory;
- non-standard vehicle;
- manual underwriting loading;
- short-duration adjustment.

Loadings require reason codes and authority where manually applied.

---

## 44. Taxes and Fees

Taxes and Fees are distinct from Premium.

Tax and fee results should include:

```text
code
name
jurisdiction
basisAmount
rate
amount
effectiveAt
sourceReference
```

Tax ownership may be:

- Rating for quote calculation;
- Billing for final obligation construction;
- external Tax Service for authoritative tax determination.

The exact boundary must be defined per jurisdiction.

---

## 45. Minimum Premium

Minimum Premium may apply at:

- product level;
- policy level;
- coverage level;
- transaction level.

The result shall record:

- calculated amount before minimum;
- minimum threshold;
- adjustment amount;
- reason code;
- rule version.

---

## 46. Rounding

Rounding policy must define:

- scale;
- mode;
- stage;
- currency;
- whether components or total are rounded first;
- reconciliation adjustment.

Rounding policy is versioned and included in calculation evidence.

---

## 47. Proration

Proration applies to:

- mid-term endorsement;
- cancellation;
- short policy period;
- reinstatement;
- renewal transition.

Methods may include:

- daily pro rata;
- monthly pro rata;
- short rate;
- statutory method;
- table-based method.

The method and evidence are explicit.

---

## 48. Rating Evidence

Rating Evidence includes:

```text
ratingResultId
inputHash
packageEvidence
factorApplications
tableReferences
expressionReferences
intermediateResults
roundingPolicy
prorationPolicy
reasonCodes
resultHash
createdAt
```

---

## 49. Rating Simulation

Simulation supports:

- product design;
- actuarial testing;
- quote comparison;
- business analysis;
- migration impact;
- underwriter scenario analysis.

Simulation must:

- use explicit package;
- use synthetic or approved data;
- be marked non-binding;
- suppress downstream side effects;
- preserve evidence;
- not create invoice or policy state.

---

## 50. Rating Determinism

Given identical:

- product version;
- package;
- provider version;
- inputs;
- reference data;
- effective time;
- rounding policy;

the result shall be equivalent.

Non-deterministic external model use must be isolated and recorded explicitly.

---

# Part V — Underwriting Architecture

---

## 51. Underwriting Purpose

Underwriting determines whether a risk may be accepted and under what conditions.

Outcomes may include:

- accept;
- accept with conditions;
- refer;
- decline;
- request information;
- expire.

Underwriting must support both automated and manual decisions.

---

## 52. Underwriting Case

Canonical fields:

```text
underwritingCaseId
tenantId
purpose
proposalId
endorsementId
renewalId
productVersionId
effectiveAt
riskSummary
referralReasons
status
assignedTeam
assignedUnderwriter
authorityRequirement
evidenceReferences
createdAt
updatedAt
version
```

---

## 53. Underwriting Purpose

Purpose values:

```text
NEW_BUSINESS
ENDORSEMENT
RENEWAL
REINSTATEMENT
EXCEPTION_REVIEW
```

---

## 54. Automated Underwriting

Automated underwriting may evaluate:

- eligibility;
- prohibited risks;
- risk appetite;
- thresholds;
- required documents;
- referral criteria;
- authority routing;
- conditions;
- decline rules.

Decision Runtime may execute the decision model.

Underwriting Context records the authoritative decision.

---

## 55. Manual Underwriting

Manual underwriting supports:

- work queue;
- assignment;
- notes;
- information requests;
- evidence review;
- authority check;
- decision;
- condition entry;
- loading recommendation;
- escalation;
- second approval.

---

## 56. Referral

A Referral is created when:

- automated rule requires review;
- rating result contains referral indicator;
- risk attribute exceeds authority threshold;
- data is incomplete;
- external signal requires review;
- manual exception is requested.

Canonical fields:

```text
referralId
caseId
reasonCodes
severity
requiredAuthority
status
createdAt
resolvedAt
resolutionReference
```

---

## 57. Authority Model

Authority defines what a user or role may approve.

Dimensions may include:

- product;
- line of business;
- jurisdiction;
- premium amount;
- coverage limit;
- risk score;
- loading percentage;
- exception type;
- transaction type.

Authority checks are server-side and auditable.

---

## 58. Underwriting Decision

Canonical fields:

```text
underwritingDecisionId
caseId
outcome
conditions
exclusions
premiumAdjustmentRecommendation
authorityLevel
reasonCodes
decisionSource
decidedBy
decidedAt
validUntil
packageEvidence
humanReviewReference
```

---

## 59. Decision Source

Allowed sources:

```text
AUTOMATED
MANUAL
HYBRID
EXTERNAL_SPECIALIST
```

The source is recorded for regulatory and operational evidence.

---

## 60. Conditions

Conditions may include:

- required inspection;
- required documentation;
- higher deductible;
- reduced limit;
- exclusion;
- premium loading;
- payment requirement;
- restricted use;
- review before issuance.

Conditions must be machine-readable where they affect downstream processing.

---

## 61. Decline

A decline requires:

- reason code;
- product and rule version;
- authority or automated policy;
- decision time;
- evidence;
- jurisdiction-compliant explanation;
- appeal or review path where applicable.

---

## 62. Information Request

Information Request may ask for:

- additional document;
- risk clarification;
- inspection;
- prior insurance evidence;
- claims history;
- vehicle data;
- property data;
- identity evidence.

The request belongs to Underwriting Case, while document collection may be coordinated through Workflow Runtime.

---

## 63. Decision Validity

Underwriting decisions may expire when:

- quote validity expires;
- product version changes;
- risk information changes materially;
- effective date moves;
- jurisdiction changes;
- external data becomes stale;
- authority policy changes.

A material change requires re-evaluation.

---

## 64. Underwriting Evidence

Evidence includes:

```text
caseId
decisionId
inputHash
packageEvidence
decisionModelReference
ruleResults
externalDataReferences
manualNotes
authorityCheck
reasonCodes
conditions
createdAt
resultHash
```

---

## 65. Underwriting and Rating Interaction

Underwriting may:

- accept rating result;
- request rerating;
- recommend loading;
- require deductible change;
- restrict coverage;
- request additional data;
- decline.

Rating performs calculation.

Underwriting decides acceptability.

Proposal coordinates both.

---

# Part VI — Product, Rating, and Underwriting Flows

---

## 66. New Business Flow

```mermaid
sequenceDiagram
    autonumber
    participant Proposal
    participant Product
    participant Metadata
    participant Rating
    participant Underwriting
    participant Decision

    Proposal->>Product: Validate product availability
    Product-->>Proposal: Product version and coverage rules
    Proposal->>Rating: Calculate premium
    Rating->>Metadata: Resolve rating package
    Metadata-->>Rating: Exact package evidence
    Rating-->>Proposal: Rating result
    Proposal->>Underwriting: Evaluate risk
    Underwriting->>Decision: Execute decision model
    Decision-->>Underwriting: Decision result
    Underwriting-->>Proposal: Authoritative underwriting decision
```

---

## 67. Endorsement Flow

1. Endorsement captures proposed change.
2. Product validates whether change is allowed.
3. Rating calculates premium difference.
4. Underwriting evaluates material risk changes.
5. Endorsement records approvals.
6. Policy Administration creates a new Policy Version.
7. Billing creates financial adjustment.

---

## 68. Renewal Flow

1. Renewal identifies target Product Definition Version.
2. Product validates migration.
3. Rating calculates renewal premium.
4. Underwriting evaluates renewal eligibility.
5. Renewal creates offer.
6. Accepted offer creates next Policy Term.
7. Billing creates new schedule.

---

## 69. Product Migration Flow

1. identify source and target versions;
2. validate coverage mapping;
3. validate insured-object compatibility;
4. validate document changes;
5. simulate rating impact;
6. evaluate underwriting impact;
7. generate migration evidence;
8. approve migration;
9. activate target version for renewal context.

---

# Part VII — APIs

---

## 70. Product APIs

Representative endpoints:

```text
POST /api/insurance-product/v1/products
GET  /api/insurance-product/v1/products/{productId}
GET  /api/insurance-product/v1/products
POST /api/insurance-product/v1/products/{productId}/versions
GET  /api/insurance-product/v1/product-versions/{productVersionId}
POST /api/insurance-product/v1/product-versions/{productVersionId}/commands/submit-review
POST /api/insurance-product/v1/product-versions/{productVersionId}/commands/approve
POST /api/insurance-product/v1/product-versions/{productVersionId}/commands/publish
POST /api/insurance-product/v1/product-versions/{productVersionId}/commands/deprecate
GET  /api/insurance-product/v1/product-versions/{productVersionId}/availability
```

---

## 71. Coverage APIs

Representative endpoints:

```text
POST /api/insurance-product/v1/coverage-definitions
GET  /api/insurance-product/v1/coverage-definitions/{coverageDefinitionId}
GET  /api/insurance-product/v1/coverage-definitions
POST /api/insurance-product/v1/coverage-definitions/{coverageDefinitionId}/versions
GET  /api/insurance-product/v1/product-versions/{productVersionId}/coverages
POST /api/insurance-product/v1/product-versions/{productVersionId}/commands/validate
```

---

## 72. Rating APIs

Representative endpoints:

```text
POST /api/insurance-rating/v1/rating-requests
GET  /api/insurance-rating/v1/rating-results/{ratingResultId}
POST /api/insurance-rating/v1/rating-simulations
GET  /api/insurance-rating/v1/rating-results/{ratingResultId}/evidence
POST /api/insurance-rating/v1/rating-results/{ratingResultId}/commands/expire
```

---

## 73. Underwriting APIs

Representative endpoints:

```text
POST /api/insurance-underwriting/v1/cases
GET  /api/insurance-underwriting/v1/cases/{caseId}
GET  /api/insurance-underwriting/v1/cases
POST /api/insurance-underwriting/v1/cases/{caseId}/commands/evaluate
POST /api/insurance-underwriting/v1/cases/{caseId}/commands/assign
POST /api/insurance-underwriting/v1/cases/{caseId}/commands/request-information
POST /api/insurance-underwriting/v1/cases/{caseId}/commands/approve
POST /api/insurance-underwriting/v1/cases/{caseId}/commands/approve-with-conditions
POST /api/insurance-underwriting/v1/cases/{caseId}/commands/decline
POST /api/insurance-underwriting/v1/cases/{caseId}/commands/escalate
GET  /api/insurance-underwriting/v1/cases/{caseId}/evidence
```

---

## 74. API Requirements

All APIs require:

- authentication;
- tenant validation;
- permission;
- correlation;
- idempotency for commands;
- optimistic concurrency where mutable;
- standard errors;
- OpenAPI;
- audit;
- bounded pagination;
- secure evidence access.

---

# Part VIII — Events

---

## 75. Product Events

Representative events:

```text
ProductCreated
ProductVersionCreated
ProductVersionSubmittedForReview
ProductVersionApproved
ProductVersionPublished
ProductVersionActivated
ProductVersionDeprecated
ProductVersionRetired
CoverageDefinitionCreated
CoverageDefinitionChanged
ProductAvailabilityChanged
```

---

## 76. Rating Events

Representative events:

```text
RatingRequested
RatingCompleted
RatingCompletedWithWarnings
RatingReferred
RatingFailed
RatingExpired
RatingSimulationCompleted
```

---

## 77. Underwriting Events

Representative events:

```text
UnderwritingCaseCreated
UnderwritingReferralCreated
UnderwritingCaseAssigned
UnderwritingInformationRequested
UnderwritingDecisionRecorded
UnderwritingCaseEscalated
UnderwritingDecisionExpired
```

---

## 78. Event Requirements

Events include:

- event ID;
- event type;
- version;
- aggregate ID;
- tenant ID;
- occurred time;
- correlation ID;
- causation ID;
- actor or service;
- reason codes;
- source context.

Events shall not contain:

- secrets;
- full package bytes;
- unrestricted personal data;
- uncontrolled manual notes;
- provider credentials.

---

# Part IX — Data Architecture

---

## 79. Persistence Ownership

Suggested PostgreSQL schemas:

```text
insurance_product
insurance_rating
insurance_underwriting
```

Each context owns:

- tables;
- migrations;
- repositories;
- indexes;
- lifecycle history;
- outbox;
- reconciliation.

---

## 80. Product Data

Core entities:

- insurance_product;
- product_definition_version;
- coverage_definition;
- coverage_option;
- insured_object_type;
- risk_attribute_definition;
- limit_definition;
- deductible_definition;
- exclusion_definition;
- product_availability;
- product_migration;
- product_transition;
- product_outbox.

---

## 81. Rating Data

Core entities:

- rating_request;
- rating_result;
- premium_component;
- factor_application;
- discount_result;
- loading_result;
- tax_result;
- fee_result;
- calculation_evidence;
- rating_transition;
- rating_outbox.

---

## 82. Underwriting Data

Core entities:

- underwriting_case;
- referral;
- underwriting_decision;
- underwriting_condition;
- information_request;
- authority_check;
- underwriting_note;
- decision_evidence;
- underwriting_transition;
- underwriting_outbox.

---

## 83. JSON Use

JSON may be used for:

- immutable calculation inputs;
- calculation evidence;
- decision evidence;
- line-specific risk attributes;
- product-extension attributes.

JSON shall not replace:

- money;
- currency;
- status;
- tenant;
- identifiers;
- effective interval;
- lifecycle transitions;
- primary relationships.

---

## 84. Indexes

Important indexes may include:

- product code by tenant;
- active product version by effective interval;
- product availability by context;
- rating result by proposal or transaction;
- rating request idempotency;
- underwriting case by proposal;
- underwriting status and assignment;
- referral reason and severity;
- outbox status and age.

---

# Part X — Security and Regulatory Controls

---

## 85. Product Security

Controls include:

- product-author permissions;
- product-review permissions;
- independent approval;
- production publication permission;
- tenant scope;
- jurisdiction scope;
- document classification;
- package integrity;
- audit.

---

## 86. Rating Security

Controls include:

- service-only execution for production;
- tenant validation;
- package verification;
- input classification;
- result access;
- simulation restrictions;
- evidence protection;
- no arbitrary formula execution;
- resource limits.

---

## 87. Underwriting Security

Controls include:

- case assignment;
- authority checks;
- role-based decision permissions;
- step-up authentication for high-impact decisions;
- sensitive note restrictions;
- claims-history access control;
- external-data access control;
- dual approval where required;
- support-session controls.

---

## 88. Manual Override

A manual override requires:

- explicit permission;
- original automated result;
- override reason;
- authority level;
- changed terms;
- approver;
- timestamp;
- evidence;
- optional second approval.

---

## 89. Regulatory Explainability

Product, Rating, and Underwriting shall preserve:

- product version;
- package hash;
- rule and decision versions;
- factor applications;
- reason codes;
- authority;
- manual intervention;
- effective time;
- jurisdiction;
- outcome.

---

# Part XI — Observability and Operations

---

## 90. Product Metrics

Recommended metrics:

```text
insurance_product_versions_total
insurance_product_versions_pending_review
insurance_product_publication_failures_total
insurance_product_validation_failures_total
insurance_product_activation_readiness_failures_total
insurance_product_migration_failures_total
```

---

## 91. Rating Metrics

Recommended metrics:

```text
insurance_rating_requests_total
insurance_rating_duration_seconds
insurance_rating_failures_total
insurance_rating_referrals_total
insurance_rating_warning_total
insurance_rating_simulations_total
insurance_rating_factor_count
```

---

## 92. Underwriting Metrics

Recommended metrics:

```text
insurance_underwriting_cases_total
insurance_underwriting_referrals_total
insurance_underwriting_decision_duration_seconds
insurance_underwriting_manual_reviews_total
insurance_underwriting_declines_total
insurance_underwriting_information_requests_total
insurance_underwriting_authority_failures_total
```

---

## 93. Dashboards

Recommended dashboards:

- Product Governance;
- Product Publication;
- Rating Performance;
- Rating Error and Referral;
- Underwriting Work Queue;
- Underwriting Decision Outcomes;
- Authority and Override;
- Product Migration Readiness;
- First Pilot Health.

---

## 94. Alerts

Alert on:

- failed production product publication;
- product activation without readiness;
- rating failure spike;
- deterministic mismatch;
- unsupported package;
- underwriting backlog;
- authority violation;
- unusual override rate;
- evidence-generation failure;
- outbox backlog.

---

# Part XII — Testing Strategy

---

## 95. Product Tests

Test:

- product lifecycle;
- immutable published versions;
- coverage dependencies;
- limit and deductible validation;
- product availability;
- jurisdiction;
- channel;
- migration;
- package publication;
- tenant isolation;
- approval separation.

---

## 96. Rating Tests

Test:

- deterministic calculation;
- factor order;
- discounts;
- loadings;
- taxes;
- fees;
- minimum premium;
- rounding;
- proration;
- missing input;
- invalid package;
- simulation;
- concurrency;
- performance;
- evidence.

---

## 97. Underwriting Tests

Test:

- automated decision;
- referral;
- manual decision;
- authority;
- decline;
- conditions;
- information request;
- escalation;
- expiry;
- override;
- tenant isolation;
- sensitive access;
- evidence.

---

## 98. Contract Tests

Contract tests cover:

- Product Studio to Product and Coverage;
- Product and Coverage to Metadata Runtime;
- Proposal to Rating;
- Proposal to Underwriting;
- Endorsement to Rating and Underwriting;
- Renewal to Rating and Underwriting;
- Underwriting to Decision Runtime;
- Underwriting to Integration Hub.

---

## 99. End-to-End Test

First end-to-end scenario:

1. author motor product version;
2. define mandatory liability coverage;
3. define optional collision coverage;
4. publish package;
5. activate package;
6. create rating request;
7. calculate premium;
8. evaluate underwriting;
9. return accept or refer;
10. preserve evidence;
11. create quote-ready result.

---

## 100. Architecture Fitness Functions

Automated controls should verify:

1. Product definitions cannot contain live proposal or policy state.
2. Published product versions are immutable.
3. Rating cannot create Invoice or Policy records.
4. Underwriting cannot mutate Proposal persistence directly.
5. Every rating result contains package evidence.
6. Every underwriting decision contains reason codes.
7. Manual override contains authority evidence.
8. Money includes currency.
9. Product availability and Metadata Runtime activation are checked separately.
10. Rating simulations are non-binding.
11. External risk-provider DTOs do not enter domain packages.
12. Product Studio draft types do not enter runtime modules.
13. Product and Coverage tables are not queried directly by Rating outside owned contracts.
14. Underwriting notes are not published in unrestricted events.
15. Every context writes state and outbox in one transaction.

---

# Part XIII — First Motor Insurance Slice

---

## 101. First Slice Objective

Prove Product, Rating, and Underwriting with a narrow motor proposal flow.

---

## 102. Initial Product Scope

One Product Definition Version:

```text
Personal Motor — Pilot Version 1
```

One tenant, one jurisdiction, one broker channel, one locale.

---

## 103. Initial Coverages

Recommended initial coverages:

- mandatory third-party liability;
- optional collision;
- optional comprehensive.

Keep limit and deductible choices narrow.

---

## 104. Initial Risk Inputs

Recommended inputs:

- vehicle make;
- model;
- model year;
- vehicle value;
- annual distance;
- use type;
- primary driver age;
- claims count;
- garaging region.

---

## 105. Initial Rating Model

Recommended simplified structure:

- base premium by vehicle class;
- territory factor;
- driver-age factor;
- claims-history factor;
- coverage factor;
- deductible factor;
- one discount;
- one loading;
- one fee;
- one tax rule;
- deterministic rounding.

The model is a pilot architecture demonstration, not a production actuarial model.

---

## 106. Initial Underwriting Model

Recommended outcomes:

- accept;
- refer;
- decline.

Example referral criteria:

- driver below threshold age;
- claims count above threshold;
- vehicle value above authority threshold;
- unsupported use type.

---

## 107. Pilot Evidence

The pilot shall preserve:

- product version;
- package ID and hash;
- rating request;
- rating result;
- factor applications;
- underwriting case;
- decision;
- reason codes;
- provider versions;
- correlation;
- test result.

---

## 108. Pilot Exit Criteria

- product publishes successfully;
- package activates;
- rating is deterministic;
- underwriting is explainable;
- tenant isolation passes;
- manual referral works;
- authority is enforced;
- evidence is queryable;
- Product Studio outage does not stop execution;
- observability and alerts work;
- business owner accepts the result.

---

# Part XIV — Risks and Trade-Offs

---

## 109. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-PCRU-001 | Product Studio becomes the system of record | Runtime and governance confusion | Product context ownership |
| INS-PCRU-002 | Rating result treated as invoice | Financial inconsistency | Separate Billing context |
| INS-PCRU-003 | Underwriting logic hidden in workflow | Weak auditability | Underwriting Case and Decision |
| INS-PCRU-004 | Published product version mutates | Historical inconsistency | Immutable publication |
| INS-PCRU-005 | Product availability and activation are merged | Incorrect runtime behavior | Separate checks |
| INS-PCRU-006 | Manual overrides lack authority | Regulatory risk | Authority and evidence |
| INS-PCRU-007 | Rating formulas are not explainable | Dispute and compliance risk | Factor and calculation evidence |
| INS-PCRU-008 | Tenant variation becomes code forks | Maintenance cost | Baseline and activation |
| INS-PCRU-009 | External data becomes canonical | Vendor lock-in | Integration Hub translation |
| INS-PCRU-010 | Product migration is deferred too long | Renewal failure | Migration model before renewal |
| INS-PCRU-011 | Rating and underwriting are combined | Ownership ambiguity | Separate contexts and contracts |
| INS-PCRU-012 | First pilot uses production complexity | Delivery delay | Simplified motor scope |

---

## 110. Trade-Offs

### 110.1 Metadata Flexibility versus Domain Safety

Metadata supports rapid product change.

Core product invariants, approvals, and financial distinctions remain enforced in domain code.

### 110.2 Reusable Coverage Catalogue versus Product Autonomy

Shared coverage definitions improve consistency.

Product versions may extend or constrain them under explicit governance.

### 110.3 Automated Underwriting versus Human Review

Automation improves speed.

Human review remains first-class for exceptions and high-risk cases.

### 110.4 Explainability versus Calculation Performance

Detailed evidence increases storage and processing.

Evidence is required for regulated and disputed outcomes.

### 110.5 Separate Product, Rating, and Underwriting Contexts versus Simplicity

Separate contexts increase architecture detail.

They prevent product semantics, calculations, and business decisions from collapsing into one service.

---

# Part XV — Confirmed Decisions

---

## 111. Architecture Decisions

This document confirms:

1. Product and Coverage owns insurance product semantics.
2. Product Definition Versions are immutable after publication.
3. Product Studio provides authoring, not business ownership.
4. Metadata Runtime owns published runtime packages and activation.
5. Coverage Definitions are distinct from Policy Coverage Snapshots.
6. Product Availability and package activation are separate controls.
7. Rating owns calculation results and evidence.
8. Rating does not create invoices or policies.
9. Premium, Tax, Fee, Discount, and Loading are explicit concepts.
10. Underwriting owns referrals, authority, decisions, and evidence.
11. Decision Runtime evaluates; Underwriting records the authoritative decision.
12. Manual override requires authority and evidence.
13. Rating and Underwriting support new business, endorsement, and renewal.
14. Simulations are non-binding.
15. The first implementation is a simplified motor product, rating model, and underwriting model.
16. Product migration must be designed before renewal implementation.
17. All state changes use owned commands and outbox events.
18. Tenant isolation, package evidence, and explainability are mandatory.
19. Product, Rating, and Underwriting may begin as modules in one deployable application.
20. The next document is Proposal and Quote Architecture.

---

# Part XVI — Review and Approval

---

## 112. Review Questions

1. Are Product, Rating, and Underwriting responsibilities clear?
2. Is Product Studio correctly constrained?
3. Is product lifecycle sufficient?
4. Is coverage modeling complete?
5. Are Product Availability and Activation separated correctly?
6. Is Rating sufficiently explainable?
7. Are taxes, fees, discounts, and loadings separated?
8. Is proration handled appropriately?
9. Is Underwriting authority explicit?
10. Are manual and automated decisions supported?
11. Is product migration addressed early enough?
12. Are APIs and events aligned with ownership?
13. Are security and audit controls sufficient?
14. Is the motor pilot narrow enough?
15. Are architecture fitness functions enforceable?

---

## 113. Approval Criteria

This document may move from `Draft` to `Review` when:

- domain boundaries;
- product model;
- product lifecycle;
- coverage model;
- Product Studio boundary;
- publication;
- rating model;
- evidence;
- underwriting model;
- authority;
- APIs;
- events;
- data;
- security;
- operations;
- testing;
- pilot scope;

are accepted.

This document may move from `Review` to `Approved` when:

- Product and Coverage Architect approves;
- Rating Architect approves;
- Underwriting Architect approves;
- Insurance Domain Architect approves;
- Product Owner approves;
- Actuarial Owner approves;
- Underwriting Business Owner approves;
- Product Studio Architect approves;
- Metadata Runtime Architect approves;
- Decision Runtime Owner approves;
- Security Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Program Delivery Lead approves.

---

## 114. References

### 114.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 114.2 External Reference Areas

- insurance product management;
- coverage modeling;
- actuarial rating;
- underwriting governance;
- effective dating;
- decision management;
- explainable calculations;
- insurance product migration;
- regulatory pricing evidence.
