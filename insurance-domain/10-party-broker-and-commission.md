# Party, Broker, Intermediary, and Commission Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-PBC-010  
Owner: Party, Distribution, and Commission Domain Architect  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the architecture for Party, Broker, Intermediary, and Commission capabilities within the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

These capabilities govern:

- people and organizations participating in insurance business;
- business-party identities;
- contact points and addresses;
- business roles;
- customer relationships;
- policyholder, insured, claimant, payer, payee, and beneficiary roles;
- brokers, agents, managing general agents, affinity partners, and other intermediaries;
- appointments;
- authority;
- delegation;
- servicing relationships;
- consent and communication preferences;
- broker-channel access;
- commission agreements;
- commission schedules;
- accruals;
- adjustments;
- clawbacks;
- statements;
- settlements;
- disputes;
- commission evidence.

The architecture separates:

- Business Party from platform Identity User;
- current Party data from transactional Party Snapshots;
- Broker master data from Policy broker-role snapshots;
- appointment from authority;
- authority from access token;
- commission calculation from premium calculation;
- commission accrual from commission payment;
- commission settlement from Payment execution;
- broker servicing rights from tenant membership;
- communication preference from legal consent;
- external partner records from canonical insurance-party records.

The architecture shall prevent common implementation failures such as:

- using authentication users as customer or insured records;
- treating broker membership in a tenant as authority to access every customer;
- updating historical Policy, Claim, or Quote records when Party master data changes;
- storing broker authority in UI flags;
- placing commission calculation inside Billing or Policy Administration;
- paying commission without an approved Commission Settlement;
- recalculating historic commissions using current schedules;
- losing clawback evidence after cancellation or refund;
- allowing a broker to accept a Quote without customer authority;
- merging payer, policyholder, insured, claimant, and beneficiary into one generic role field;
- using external customer or broker payloads directly as domain entities;
- exposing confidential commission or Party data through broad search;
- embedding payment credentials or secret connector settings in Party or Commission records.

This document defines:

- Party and Intermediary context boundaries;
- Commission context boundaries;
- Party aggregates;
- Person and Organization;
- Party identifiers;
- addresses and contact points;
- Party roles and relationships;
- current data and transactional snapshots;
- consent and communication preferences;
- duplicate detection and matching;
- broker and intermediary types;
- appointment;
- authority;
- delegation;
- channel and servicing relationships;
- broker access control;
- commission agreements;
- schedules;
- calculation basis;
- accrual;
- adjustment;
- clawback;
- statements;
- settlements;
- disputes;
- Payment and Billing boundaries;
- APIs;
- events;
- persistence;
- security;
- privacy;
- observability;
- operations;
- testing;
- migration;
- first motor-insurance distribution slice;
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
- `insurance-domain/08-claims-architecture.md`
- `insurance-domain/09-billing-payments-and-collections.md`

It precedes:

1. `insurance-domain/11-insurance-api-and-event-catalogue.md`
2. `insurance-domain/12-insurance-integration-map.md`
3. `insurance-domain/13-regulatory-security-and-audit.md`
4. `insurance-domain/14-insurance-data-and-reporting.md`
5. `insurance-domain/15-insurance-test-strategy.md`
6. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on:

- Proposal and Quote;
- Policy Administration;
- Claims;
- Billing;
- Payment;
- Collections;
- Product and Coverage;
- Rating;
- Underwriting;
- Insurance Document;
- Notification Service;
- Integration Hub;
- Identity;
- Tenant Management;
- Audit;
- Search;
- Reporting;
- File Storage;
- Workflow Runtime;
- Rule Runtime;
- Decision Runtime;
- OpenTelemetry;
- PostgreSQL;
- Redis;
- Kafka.

---

## 3. Audience

Primary readers include:

- Party and Intermediary Domain Architects;
- Commission Domain Architects;
- distribution product owners;
- broker-channel leaders;
- customer-data leaders;
- policy operations teams;
- claims teams;
- billing and payment teams;
- commission operations teams;
- compliance teams;
- backend engineers;
- API architects;
- event architects;
- integration architects;
- workflow architects;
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

- Party;
- Person;
- Organization;
- business identifiers;
- addresses;
- contact points;
- roles;
- relationships;
- Party Snapshots;
- broker and intermediary records;
- appointments;
- authority;
- delegation;
- servicing relationships;
- consent;
- communication preferences;
- broker access;
- duplicate detection;
- matching;
- commission agreements;
- commission schedules;
- accruals;
- adjustments;
- clawbacks;
- statements;
- settlements;
- disputes;
- APIs;
- events;
- persistence;
- security;
- operations;
- testing;
- migration;
- first motor-distribution slice.

### 4.2 Out of Scope

- authentication credential management;
- workforce identity lifecycle;
- final customer-master vendor;
- final know-your-customer provider;
- final sanctions provider;
- final payment-provider implementation;
- detailed tax reporting for commission recipients;
- payroll;
- general ledger;
- reinsurance brokerage;
- final legal appointment requirements for every jurisdiction;
- final user-interface design;
- final production capacity targets.

---

## 5. Architectural Objectives

The architecture shall:

1. Make Party and Intermediary the authoritative owner of current business-party data.
2. Keep platform Identity User separate from Business Party.
3. Support Person and Organization without forcing them into one physical schema.
4. Support contextual and effective-dated Party roles.
5. Preserve transactional Party Snapshots in Proposal, Policy, Claims, Billing, and Commission.
6. Support duplicate detection without unsafe automatic merging.
7. Support brokers and intermediaries with explicit appointments, authority, and delegation.
8. Enforce broker object-level access server-side.
9. Support multiple tenants, brands, jurisdictions, products, and channels.
10. Keep Commission separate from Policy, Rating, Billing, and Payment.
11. Preserve the exact Commission Agreement and Schedule used for every accrual.
12. Support adjustments, cancellation clawbacks, and refunds.
13. Separate Commission Settlement from Payment execution.
14. Preserve statements, disputes, reason codes, and evidence.
15. Support strong privacy, purpose limitation, and consent.
16. Support migration and coexistence with legacy customer and broker masters.
17. Use workflows for coordination, not Party or Commission truth.
18. Support phased motor-insurance implementation.

---

# Part I — Context Boundaries

---

## 6. Party and Intermediary Context

Party and Intermediary owns:

- Party;
- Person;
- Organization;
- Party Identifier;
- Address;
- Contact Point;
- Business Party Role;
- Party Relationship;
- Broker;
- Agent;
- Managing General Agent;
- Affinity Partner;
- Adjuster;
- Service Provider;
- Appointment;
- Authority;
- Delegation;
- Servicing Relationship;
- Consent Reference;
- Communication Preference;
- Party Match Candidate;
- Merge Decision;
- Party Transition History.

It does not own:

- authenticated user credentials;
- Proposal;
- Policy;
- Claim;
- Invoice;
- Payment;
- Commission Accrual;
- workflow history;
- external partner configuration.

---

## 7. Commission Context

Commission owns:

- Commission Agreement;
- Commission Schedule;
- Commission Calculation;
- Commission Accrual;
- Commission Adjustment;
- Clawback;
- Commission Statement;
- Commission Settlement;
- Commission Dispute;
- Commission Evidence;
- Commission Transition History.

It does not own:

- Broker master;
- Policy;
- Written Premium;
- Invoice;
- Payment;
- general ledger;
- tax filing;
- external payment credentials.

---

## 8. System-of-Record Matrix

| Business Fact | Authoritative Owner |
|---|---|
| Current Person or Organization | Party and Intermediary |
| Authentication User | Identity Platform |
| Tenant | Tenant Management |
| Broker Appointment | Party and Intermediary |
| Broker Authority | Party and Intermediary |
| Proposal applicant snapshot | Proposal and Quote |
| Policyholder and broker snapshots | Policy Administration |
| Claimant snapshot | Claims |
| Payer reference | Billing |
| Payee reference | Payment |
| Commission Agreement | Commission |
| Commission Accrual | Commission |
| Commission Settlement | Commission |
| Commission Payment | Payment |
| Policy premium snapshot | Policy Administration |
| Invoice and receivable | Billing |
| External partner configuration | Integration Hub |

---

## 9. Context Interaction

```mermaid
flowchart LR
    Identity["Identity Platform"]
    Tenant["Tenant Management"]
    Party["Party and Intermediary"]
    Proposal["Proposal and Quote"]
    Policy["Policy Administration"]
    Claims["Claims"]
    Billing["Billing"]
    Payment["Payment"]
    Commission["Commission"]
    Product["Product and Coverage"]
    Integration["Integration Hub"]
    Docs["Insurance Document"]
    Reporting["Insurance Reporting"]

    Identity --> Party
    Tenant --> Party
    Party --> Proposal
    Party --> Policy
    Party --> Claims
    Party --> Billing
    Party --> Payment
    Party --> Commission

    Product --> Commission
    Policy --> Commission
    Payment --> Commission
    Commission --> Payment
    Commission --> Docs
    Commission --> Reporting

    Party --> Integration
```

---

# Part II — Party Model

---

## 10. Party Definition

A Party is a business participant represented as:

```text
Person
Organization
```

A Party may participate as:

- applicant;
- policyholder;
- insured;
- driver;
- beneficiary;
- claimant;
- payer;
- payee;
- broker;
- agent;
- adjuster;
- service provider;
- repairer;
- medical provider;
- legal representative;
- commission recipient.

Party identity is stable.

Business roles are contextual and time-aware.

---

## 11. Party Aggregate Root

Canonical fields:

```text
partyId
tenantScope
partyType
status
primaryName
identifiers
contactPoints
addresses
relationships
consentReferences
communicationPreferences
createdAt
updatedAt
aggregateVersion
```

---

## 12. Party Status

Recommended statuses:

```text
ACTIVE
INACTIVE
SUSPENDED
DECEASED
DISSOLVED
MERGED
RESTRICTED
ARCHIVED
```

Status does not delete historical transactional snapshots.

---

## 13. Party Invariants

The Party aggregate shall enforce:

1. Party ID is opaque and immutable.
2. Party Type is immutable after creation except through controlled correction.
3. Tenant scope is explicit.
4. A Person and Organization cannot share the same Party record.
5. Identifiers are classified and jurisdiction-scoped.
6. Address and Contact Point history is effective-dated where required.
7. Party status changes use owned commands.
8. Party merge preserves source references and audit.
9. Cross-tenant relationships require explicit authorization.
10. Sensitive identifiers are encrypted or tokenized as required.
11. Party data changes do not rewrite transactional snapshots.
12. State and outbox events commit atomically.

---

# Part III — Person

---

## 14. Person Definition

A Person represents a natural person participating in insurance business.

Canonical fields may include:

```text
partyId
legalName
preferredName
formerNames
dateOfBirth
dateOfDeath
genderReference
languagePreference
identifiers
addresses
contactPoints
consentReferences
status
```

Only data necessary for legitimate insurance purposes shall be collected.

---

## 15. Person Name

Canonical structure:

```text
PersonName
- title
- givenNames
- familyName
- middleNames
- suffix
- displayName
- nameType
- effectiveInterval
```

Names may require locale-specific representation.

---

## 16. Person Identifiers

Examples:

- government identifier;
- driver-license identifier;
- passport reference;
- customer number;
- external partner identifier.

Identifier fields include:

```text
identifierType
valueReference
issuingJurisdiction
effectiveInterval
verificationStatus
classification
```

Highly sensitive raw values should be minimized and protected.

---

## 17. Date of Birth

Date of Birth may be needed for:

- identity matching;
- rating;
- underwriting;
- eligibility;
- claims;
- fraud prevention.

Access is purpose-based.

It shall not be included in unrestricted events or logs.

---

# Part IV — Organization

---

## 18. Organization Definition

An Organization represents a legal or business entity.

Canonical fields:

```text
partyId
legalName
tradingName
formerNames
organizationType
registrationIdentifiers
taxReferences
addresses
contactPoints
parentOrganizationReference
status
```

---

## 19. Organization Types

Examples:

```text
INSURER
BROKERAGE
AGENCY
MANAGING_GENERAL_AGENT
AFFINITY_PARTNER
CORPORATE_CUSTOMER
SERVICE_PROVIDER
REPAIRER
MEDICAL_PROVIDER
LEGAL_PROVIDER
PAYMENT_PROVIDER
OTHER
```

---

## 20. Organization Relationships

Examples:

- parent and subsidiary;
- branch;
- franchise;
- broker network;
- delegated-authority relationship;
- service-provider network;
- affinity partnership.

Relationships are effective-dated and role-specific.

---

# Part V — Addresses and Contact Points

---

## 21. Address

Canonical fields:

```text
addressId
partyId
addressType
line1
line2
city
region
postalCode
countryCode
effectiveInterval
verificationStatus
source
```

---

## 22. Address Types

Examples:

```text
RESIDENTIAL
MAILING
BUSINESS
REGISTERED
GARAGING
RISK_LOCATION
PAYMENT
CLAIMS_CORRESPONDENCE
```

A risk location or garaging location may be a transaction-specific snapshot rather than current Party address.

---

## 23. Contact Point

Canonical fields:

```text
contactPointId
partyId
contactType
value
purpose
effectiveInterval
verified
preferred
classification
```

Contact types:

```text
EMAIL
PHONE
MOBILE
POSTAL
DIGITAL_CHANNEL
```

---

## 24. Contact Verification

Verification may include:

- email verification;
- phone verification;
- address verification;
- external identity check;
- manual verification.

Verification result and source are preserved.

---

# Part VI — Party Roles and Relationships

---

## 25. Business Party Role

A Party Role records how a Party participates in a business context.

Canonical fields:

```text
partyRoleId
partyId
roleType
contextType
contextId
effectiveInterval
status
source
authorityReference
```

---

## 26. Role Types

Examples:

```text
APPLICANT
POLICYHOLDER
NAMED_INSURED
ADDITIONAL_INSURED
DRIVER
BENEFICIARY
CLAIMANT
REPORTER
PAYER
PAYEE
BROKER
AGENT
ADJUSTER
SERVICE_PROVIDER
LIENHOLDER
LOSS_PAYEE
COMMISSION_RECIPIENT
```

---

## 27. Contextual Roles

A Party may be:

- Policyholder on one Policy;
- Driver on another Policy;
- Claimant on one Claim;
- Payee on one Claim Payment;
- Broker on many Policies.

Roles shall not be stored as one permanent Party type.

---

## 28. Party Relationship

Canonical fields:

```text
relationshipId
sourcePartyId
targetPartyId
relationshipType
effectiveInterval
status
evidenceReference
```

Examples:

- spouse;
- employer;
- employee;
- parent company;
- subsidiary;
- broker-client;
- agent-brokerage;
- service-provider network;
- legal representative.

---

## 29. Transactional Snapshots

Proposal, Policy, Claims, Billing, and Commission may preserve Party Snapshots.

A snapshot includes selected facts relevant at transaction time.

It is not automatically updated when Party changes.

---

## 30. Snapshot Rules

A Party Snapshot shall:

- reference Party ID where available;
- record role;
- preserve legal or operational name;
- preserve relevant address and contact;
- preserve effective time;
- preserve source;
- contain a content hash;
- exclude unnecessary sensitive data.

---

# Part VII — Identity User versus Business Party

---

## 31. Identity User

Identity User represents an authenticated digital identity.

It may belong to:

- employee;
- broker user;
- customer user;
- partner user;
- service account.

Identity User does not replace Business Party.

---

## 32. User-to-Party Link

Canonical link:

```text
IdentityPartyLink
- identityUserId
- partyId
- linkType
- effectiveInterval
- verificationStatus
- tenantScope
```

---

## 33. Link Types

Examples:

```text
SELF
EMPLOYEE_OF
REPRESENTATIVE_OF
BROKER_USER_FOR
AGENT_USER_FOR
SERVICE_USER_FOR
AUTHORIZED_CONTACT_FOR
```

---

## 34. Authorization Boundary

Authentication answers:

> Who or what authenticated?

Party and business authorization answer:

> On whose behalf may this user act, for which business objects, under which authority?

Both are required.

---

# Part VIII — Consent and Communication Preferences

---

## 35. Consent

Consent records legal or business permission for a defined purpose.

Canonical fields:

```text
consentId
partyId
purpose
consentVersion
status
grantedAt
withdrawnAt
channel
evidenceReference
jurisdiction
```

---

## 36. Consent Purposes

Examples:

- electronic communication;
- marketing;
- external data retrieval;
- claims-information sharing;
- broker representation;
- digital signature;
- automated decision support;
- payment mandate.

---

## 37. Communication Preference

Communication Preference describes preferred operational communication.

Canonical fields:

```text
partyId
purpose
preferredChannel
language
timeWindow
accessibilityRequirement
effectiveInterval
```

Preference is not the same as legal consent.

---

## 38. Consent Enforcement

Consent-sensitive operations shall verify:

- purpose;
- current status;
- jurisdiction;
- Party;
- channel;
- expiry where applicable;
- evidence.

---

# Part IX — Party Matching, Duplicate Detection, and Merge

---

## 39. Duplicate Detection

Duplicate detection may use:

- normalized name;
- date of birth;
- organization registration;
- address;
- contact point;
- external identifier;
- driver-license reference;
- policy relationships.

---

## 40. Match Result

Canonical fields:

```text
matchCandidateId
sourcePartyId
candidatePartyId
matchScore
matchedAttributes
conflictingAttributes
decision
reviewStatus
createdAt
```

---

## 41. Matching Restrictions

Automated matching may recommend:

- same Party;
- probable match;
- possible match;
- no match.

It shall not automatically merge high-risk records without an approved policy.

---

## 42. Party Merge

Merge requires:

- authority;
- evidence;
- surviving Party ID;
- merged Party IDs;
- conflict resolution;
- downstream reference strategy;
- audit;
- event publication;
- rollback or correction procedure.

---

## 43. Merge Effects

Existing transactional snapshots remain unchanged.

Current references may be redirected through:

- alias resolution;
- canonical Party ID mapping;
- projection update;
- explicit downstream command where needed.

---

# Part X — Broker and Intermediary Model

---

## 44. Intermediary Definition

An Intermediary is a Party authorized to participate in product distribution, servicing, or delegated insurance operations.

Types include:

```text
BROKER
AGENT
BROKERAGE
MANAGING_GENERAL_AGENT
AFFINITY_PARTNER
AGGREGATOR
DELEGATED_AUTHORITY_PARTNER
```

---

## 45. Broker

A Broker may be:

- an individual Person;
- an Organization;
- a Person acting under a Brokerage;
- a Brokerage organization.

The model shall support both individual and organization relationships.

---

## 46. Intermediary Record

Canonical fields:

```text
intermediaryId
partyId
intermediaryType
status
registrationReferences
jurisdictionScope
productScope
channelScope
parentIntermediaryId
effectiveInterval
```

---

## 47. Intermediary Status

Recommended values:

```text
PENDING
ACTIVE
SUSPENDED
TERMINATED
EXPIRED
RESTRICTED
```

---

# Part XI — Appointment

---

## 48. Appointment Definition

Appointment records a formal business relationship between an insurer and an intermediary.

Canonical fields:

```text
appointmentId
tenantId
intermediaryId
insurerPartyId
appointmentType
jurisdictionScope
productScope
channelScope
effectiveInterval
status
agreementReference
```

---

## 49. Appointment Types

Examples:

```text
BROKER_APPOINTMENT
AGENT_APPOINTMENT
MGA_APPOINTMENT
AFFINITY_APPOINTMENT
SERVICE_APPOINTMENT
```

---

## 50. Appointment Invariants

- intermediary exists;
- insurer Party exists;
- effective interval is valid;
- jurisdiction and product scopes are explicit;
- terminated appointment cannot authorize new business;
- overlapping appointments follow explicit policy;
- appointment changes are audited;
- tenant scope is mandatory.

---

# Part XII — Authority

---

## 51. Authority Definition

Authority specifies what actions an intermediary or user may perform.

Canonical fields:

```text
authorityId
appointmentId
authorityType
transactionScope
productScope
jurisdictionScope
monetaryLimit
coverageLimit
riskLimit
effectiveInterval
status
approvalLevel
```

---

## 52. Authority Types

Examples:

```text
QUOTE
ACCEPT_QUOTE
BIND
ISSUE
ENDORSE
RENEW
CANCEL_REQUEST
COLLECT_PAYMENT
VIEW_POLICY
VIEW_CLAIM
SUBMIT_CLAIM
SERVICE_POLICY
APPROVE_EXCEPTION
```

---

## 53. Authority Evaluation

Authority evaluation should consider:

- authenticated user;
- linked Party;
- intermediary;
- appointment;
- delegation;
- transaction;
- product;
- Policy;
- jurisdiction;
- amount;
- effective time;
- tenant;
- customer authorization.

---

## 54. Server-Side Enforcement

Authority is enforced server-side.

UI capability visibility is only a convenience.

No insurance command relies on UI flags for authorization.

---

# Part XIII — Delegation and Servicing Relationship

---

## 55. Delegation

Delegation allows one Party or user to act under another Party’s authority within explicit limits.

Canonical fields:

```text
delegationId
delegatorPartyId
delegatePartyId
appointmentId
authorityScope
effectiveInterval
status
reason
evidenceReference
```

---

## 56. Delegation Rules

- cannot exceed delegator authority;
- effective interval required;
- revocable;
- tenant-scoped;
- auditable;
- purpose-specific;
- cannot transfer prohibited decisions;
- must preserve actor and represented Party separately.

---

## 57. Servicing Relationship

Servicing Relationship links an intermediary to a customer, Proposal, Policy, or account.

Canonical fields:

```text
servicingRelationshipId
intermediaryId
partyId
contextType
contextId
serviceRole
effectiveInterval
status
source
```

---

## 58. Broker-of-Record Change

Broker-of-record change requires:

- Policy or customer request;
- effective date;
- authority;
- prior broker relationship;
- new broker appointment;
- commission impact;
- customer communication;
- audit.

It does not rewrite historical Policy or Commission snapshots.

---

# Part XIV — Broker Access Control

---

## 59. Broker Access Preconditions

Broker access may require:

- authenticated broker user;
- valid Identity-to-Party link;
- active intermediary status;
- active Appointment;
- required Authority;
- active Servicing Relationship;
- tenant match;
- object-level relationship;
- jurisdiction and product scope;
- effective time;
- customer consent where required.

---

## 60. Proposal Access

A broker may access a Proposal when:

- broker created it;
- servicing relationship exists;
- delegated access exists;
- internal assignment exists;
- tenant and authority checks pass.

---

## 61. Policy Access

A broker may access a Policy when:

- broker role exists on the Policy;
- broker-of-record is active;
- servicing authority remains valid;
- access is within product and jurisdiction scope.

---

## 62. Claim Access

Broker Claim access should be narrower.

It may allow:

- Claim existence;
- high-level status;
- permitted documents;
- customer communication.

It normally excludes:

- restricted fraud data;
- legal advice;
- medical details;
- internal Reserve;
- internal investigation notes.

---

## 63. Commission Access

Broker users may access:

- their own agreements where permitted;
- accrual summaries;
- statements;
- settlement status;
- disputes.

They cannot access other intermediaries’ commission data.

---

# Part XV — Commission Architecture

---

## 64. Commission Purpose

Commission compensates intermediaries for approved insurance distribution or servicing activity.

It may be based on:

- written premium;
- collected premium;
- earned premium;
- flat fee;
- policy count;
- transaction type;
- coverage;
- service milestone;
- tier;
- campaign;
- profitability metric where lawful.

The basis must be explicit.

---

## 65. Commission Aggregate Model

Primary aggregates:

- Commission Agreement;
- Commission Schedule;
- Commission Accrual;
- Commission Statement;
- Commission Settlement;
- Commission Dispute.

---

## 66. Commission Agreement

Canonical fields:

```text
commissionAgreementId
tenantId
intermediaryId
insurerPartyId
agreementNumber
productScope
jurisdictionScope
channelScope
effectiveInterval
settlementTerms
currencyRules
status
agreementDocumentReference
aggregateVersion
```

---

## 67. Agreement Status

Recommended values:

```text
DRAFT
IN_REVIEW
APPROVED
ACTIVE
SUSPENDED
TERMINATED
EXPIRED
```

---

## 68. Commission Schedule

Canonical fields:

```text
commissionScheduleId
commissionAgreementId
scheduleVersion
calculationBasis
rate
flatAmount
thresholds
tiers
transactionTypes
coverageScope
clawbackRules
effectiveInterval
status
contentHash
```

---

## 69. Calculation Basis

Recommended values:

```text
WRITTEN_PREMIUM
COLLECTED_PREMIUM
EARNED_PREMIUM
POLICY_COUNT
TRANSACTION_COUNT
FLAT_AMOUNT
SERVICE_MILESTONE
HYBRID
```

The initial slice should use Written Premium.

---

## 70. Commission Schedule Versioning

Commission Schedules are immutable after activation.

A new version is required when:

- rate changes;
- basis changes;
- thresholds change;
- clawback changes;
- product scope changes;
- settlement timing changes;
- jurisdiction changes.

---

# Part XVI — Commission Calculation and Accrual

---

## 71. Commission Trigger

Potential triggers:

- PolicyIssued;
- PolicyEndorsed;
- PolicyRenewed;
- PolicyCancelled;
- PaymentAllocated;
- RefundPaid;
- WriteOffApproved;
- broker-of-record change;
- service milestone completed.

---

## 72. Commission Calculation

Canonical inputs:

```text
intermediaryId
commissionAgreementId
commissionScheduleId
policyId
policyTermId
policyTransactionId
transactionType
basisAmount
currency
effectiveAt
productScope
channel
jurisdiction
```

---

## 73. Commission Accrual

Canonical fields:

```text
commissionAccrualId
tenantId
intermediaryId
commissionAgreementId
commissionScheduleId
policyId
policyTermId
policyTransactionId
transactionType
basisAmount
rate
accruedAmount
currency
status
effectiveAt
calculationEvidence
aggregateVersion
```

---

## 74. Accrual Status

Recommended values:

```text
CALCULATED
PENDING_APPROVAL
ACCRUED
HELD
ADJUSTED
CLAWED_BACK
IN_STATEMENT
SETTLED
CANCELLED
```

---

## 75. Accrual Invariants

1. Agreement and Schedule are active at effective time.
2. Intermediary has valid Appointment.
3. source Policy transaction exists.
4. basis amount and currency are explicit.
5. duplicate source transaction does not create duplicate Accrual.
6. calculation evidence is immutable.
7. Settlement cannot exceed approved unpaid Accruals.
8. adjustments and clawbacks reference original Accrual.
9. tenant is mandatory.
10. state and outbox commit atomically.

---

## 76. Commission Evidence

Commission calculation evidence includes:

```text
agreementId
scheduleId
scheduleVersion
basisType
basisAmount
rate
tier
adjustments
roundingPolicy
resultAmount
sourceTransactionHash
createdAt
contentHash
```

---

# Part XVII — Adjustments and Clawbacks

---

## 77. Commission Adjustment

Adjustment modifies an Accrual through a controlled record.

Canonical fields:

```text
commissionAdjustmentId
commissionAccrualId
adjustmentType
amount
currency
reasonCode
sourceTransactionId
approvedBy
createdAt
```

---

## 78. Adjustment Types

Examples:

```text
INCREASE
DECREASE
CORRECTION
TRANSFER
REVERSAL
CLAWBACK
```

---

## 79. Clawback

Clawback may occur because of:

- Policy cancellation;
- endorsement premium decrease;
- refund;
- payment reversal;
- broker-of-record change;
- early lapse;
- agreement rule.

---

## 80. Clawback Rules

Clawback rules define:

- triggering transaction;
- time window;
- percentage;
- basis;
- minimum amount;
- settlement offset;
- negative balance handling;
- evidence;
- jurisdiction restrictions.

---

## 81. Negative Commission Balance

A negative balance may be handled through:

- offset against future Accruals;
- direct receivable;
- manual settlement;
- write-off under authority.

Commission does not create a customer Billing Account.

Intermediary receivables may require a dedicated financial arrangement or external accounting integration.

---

# Part XVIII — Statements

---

## 82. Commission Statement

A Commission Statement groups Accruals and Adjustments for one intermediary and period.

Canonical fields:

```text
commissionStatementId
statementNumber
tenantId
intermediaryId
statementPeriodFrom
statementPeriodTo
currency
accruals
adjustments
openingBalance
totalEarned
totalAdjustments
totalPayable
status
documentReference
aggregateVersion
```

---

## 83. Statement Status

Recommended values:

```text
DRAFT
GENERATED
IN_REVIEW
APPROVED
ISSUED
DISPUTED
SUPERSEDED
CLOSED
```

---

## 84. Statement Generation

Statement generation shall:

- use approved Accruals;
- preserve included item IDs;
- prevent duplicate inclusion;
- group by currency;
- record period and cutoff;
- preserve calculation evidence;
- generate document evidence.

---

## 85. Statement Correction

An issued Statement is not overwritten.

Correction creates:

- adjustment;
- replacement Statement;
- supplemental Statement;
- dispute resolution record.

---

# Part XIX — Commission Settlement

---

## 86. Commission Settlement

Commission Settlement is an approved obligation to pay an intermediary.

Canonical fields:

```text
commissionSettlementId
tenantId
intermediaryId
statementIds
currency
grossAmount
adjustments
withholdingReferences
netAmount
status
approvedAt
paymentRequestId
aggregateVersion
```

---

## 87. Settlement Status

Recommended values:

```text
DRAFT
APPROVAL_PENDING
APPROVED
PAYMENT_REQUESTED
PARTIALLY_PAID
PAID
FAILED
CANCELLED
REVERSED
```

`PAID` requires Payment confirmation.

---

## 88. Settlement Approval

Approval may require:

- Statement approval;
- intermediary status;
- payment details;
- sanctions or compliance checks;
- dispute clearance;
- authority;
- separation of duties;
- currency validation;
- duplicate prevention.

---

## 89. Payment Boundary

Commission sends:

```text
ExecuteCommissionSettlement
- commissionSettlementId
- intermediaryId
- amount
- currency
- payeePartyId
- paymentMethodReference
- approvalEvidence
- idempotencyKey
```

Payment owns execution and reconciliation.

---

## 90. Payment Confirmation

Payment returns:

- Payment ID;
- confirmed amount;
- status;
- provider reference;
- paid time;
- failure reason;
- reversal reference.

Commission updates Settlement through an owned command or idempotent event consumer.

---

# Part XX — Commission Disputes

---

## 91. Dispute Definition

A Commission Dispute challenges:

- missing Accrual;
- incorrect rate;
- incorrect basis;
- incorrect clawback;
- incorrect statement;
- unpaid Settlement;
- broker-of-record allocation.

---

## 92. Dispute Record

Canonical fields:

```text
commissionDisputeId
tenantId
intermediaryId
statementId
accrualId
disputeType
description
evidenceReferences
status
assignedOwner
resolution
createdAt
resolvedAt
aggregateVersion
```

---

## 93. Dispute Status

Recommended values:

```text
OPEN
IN_REVIEW
INFORMATION_REQUIRED
RESOLVED_ACCEPTED
RESOLVED_REJECTED
WITHDRAWN
CLOSED
```

---

## 94. Dispute Resolution

Resolution may create:

- Commission Adjustment;
- replacement Statement;
- supplemental Settlement;
- rejection with reason;
- correction to Party or broker relationship;
- future process change.

---

# Part XXI — Workflow Architecture

---

## 95. Workflow Use Cases

Workflow Runtime may coordinate:

- Party verification;
- duplicate review;
- broker onboarding;
- appointment approval;
- authority approval;
- broker-of-record change;
- Commission Agreement review;
- statement approval;
- settlement approval;
- dispute handling;
- payment retry;
- document delivery.

---

## 96. Workflow Boundaries

Workflow Runtime shall not:

- own Party status;
- merge Parties directly;
- activate Appointment directly;
- grant Authority directly;
- calculate Commission;
- mark Settlement paid;
- alter Accruals;
- modify Party or Commission tables.

Every business transition occurs through owned commands.

---

## 97. Workflow Determinism

Temporal workflows shall:

- remain deterministic;
- perform I/O through Activities;
- use stable Party, Intermediary, and Commission identifiers;
- support replay;
- version long-running workflows;
- define retries and timeouts;
- preserve correlation;
- avoid duplicate financial side effects.

---

# Part XXII — Documents and Notifications

---

## 98. Party and Broker Documents

Possible documents:

- broker appointment agreement;
- authority certificate;
- delegation notice;
- broker-of-record confirmation;
- consent notice;
- privacy notice;
- onboarding checklist.

---

## 99. Commission Documents

Possible documents:

- Commission Agreement;
- Commission Schedule;
- Commission Statement;
- Settlement Advice;
- Clawback Notice;
- Dispute Resolution Notice.

---

## 100. Document Evidence

Every generated document references:

- source Party, Appointment, Agreement, Statement, or Settlement;
- template package;
- file hash;
- generation time;
- recipient snapshot;
- delivery record;
- signature reference where required.

---

## 101. Notifications

Possible notifications:

- appointment approved;
- authority changed;
- delegation expiring;
- broker-of-record changed;
- Statement available;
- Settlement initiated;
- Settlement failed;
- clawback applied;
- dispute updated.

---

# Part XXIII — APIs

---

## 102. Party APIs

Representative endpoints:

```text
POST /api/insurance-party/v1/parties
GET  /api/insurance-party/v1/parties/{partyId}
GET  /api/insurance-party/v1/parties
POST /api/insurance-party/v1/parties/{partyId}/commands/update-person
POST /api/insurance-party/v1/parties/{partyId}/commands/update-organization
POST /api/insurance-party/v1/parties/{partyId}/commands/add-address
POST /api/insurance-party/v1/parties/{partyId}/commands/add-contact
POST /api/insurance-party/v1/parties/{partyId}/commands/add-role
POST /api/insurance-party/v1/parties/{partyId}/commands/add-relationship
POST /api/insurance-party/v1/parties/{partyId}/commands/record-consent
POST /api/insurance-party/v1/parties/{partyId}/commands/withdraw-consent
POST /api/insurance-party/v1/parties/{partyId}/commands/suspend
GET  /api/insurance-party/v1/parties/{partyId}/history
GET  /api/insurance-party/v1/parties/{partyId}/evidence
```

---

## 103. Matching and Merge APIs

Representative endpoints:

```text
POST /api/insurance-party/v1/parties/queries/match
GET  /api/insurance-party/v1/match-candidates/{matchCandidateId}
POST /api/insurance-party/v1/match-candidates/{matchCandidateId}/commands/confirm-match
POST /api/insurance-party/v1/match-candidates/{matchCandidateId}/commands/reject-match
POST /api/insurance-party/v1/parties/commands/merge
GET  /api/insurance-party/v1/party-aliases/{partyId}
```

---

## 104. Intermediary APIs

Representative endpoints:

```text
POST /api/insurance-party/v1/intermediaries
GET  /api/insurance-party/v1/intermediaries/{intermediaryId}
GET  /api/insurance-party/v1/intermediaries
POST /api/insurance-party/v1/intermediaries/{intermediaryId}/commands/activate
POST /api/insurance-party/v1/intermediaries/{intermediaryId}/commands/suspend
POST /api/insurance-party/v1/intermediaries/{intermediaryId}/appointments
POST /api/insurance-party/v1/appointments/{appointmentId}/commands/approve
POST /api/insurance-party/v1/appointments/{appointmentId}/commands/terminate
POST /api/insurance-party/v1/appointments/{appointmentId}/authorities
POST /api/insurance-party/v1/authorities/{authorityId}/commands/revoke
POST /api/insurance-party/v1/delegations
POST /api/insurance-party/v1/servicing-relationships
POST /api/insurance-party/v1/servicing-relationships/{relationshipId}/commands/terminate
```

---

## 105. Authority Query API

Representative endpoint:

```text
POST /api/insurance-party/v1/authorities/queries/evaluate
```

Request:

```text
identityUserId
representedPartyId
intermediaryId
transactionType
productId
policyId
jurisdiction
amount
effectiveAt
```

---

## 106. Commission Agreement APIs

Representative endpoints:

```text
POST /api/insurance-commission/v1/agreements
GET  /api/insurance-commission/v1/agreements/{agreementId}
GET  /api/insurance-commission/v1/agreements
POST /api/insurance-commission/v1/agreements/{agreementId}/schedules
POST /api/insurance-commission/v1/agreements/{agreementId}/commands/approve
POST /api/insurance-commission/v1/agreements/{agreementId}/commands/activate
POST /api/insurance-commission/v1/agreements/{agreementId}/commands/suspend
POST /api/insurance-commission/v1/agreements/{agreementId}/commands/terminate
```

---

## 107. Commission Accrual APIs

Representative endpoints:

```text
POST /api/insurance-commission/v1/accruals/commands/calculate
GET  /api/insurance-commission/v1/accruals/{accrualId}
GET  /api/insurance-commission/v1/accruals
POST /api/insurance-commission/v1/accruals/{accrualId}/commands/approve
POST /api/insurance-commission/v1/accruals/{accrualId}/commands/adjust
POST /api/insurance-commission/v1/accruals/{accrualId}/commands/clawback
GET  /api/insurance-commission/v1/accruals/{accrualId}/evidence
```

---

## 108. Statement and Settlement APIs

Representative endpoints:

```text
POST /api/insurance-commission/v1/statements
GET  /api/insurance-commission/v1/statements/{statementId}
GET  /api/insurance-commission/v1/statements
POST /api/insurance-commission/v1/statements/{statementId}/commands/generate
POST /api/insurance-commission/v1/statements/{statementId}/commands/approve
POST /api/insurance-commission/v1/statements/{statementId}/commands/issue

POST /api/insurance-commission/v1/settlements
GET  /api/insurance-commission/v1/settlements/{settlementId}
POST /api/insurance-commission/v1/settlements/{settlementId}/commands/approve
POST /api/insurance-commission/v1/settlements/{settlementId}/commands/request-payment
POST /api/insurance-commission/v1/settlements/{settlementId}/commands/cancel
```

---

## 109. Dispute APIs

Representative endpoints:

```text
POST /api/insurance-commission/v1/disputes
GET  /api/insurance-commission/v1/disputes/{disputeId}
GET  /api/insurance-commission/v1/disputes
POST /api/insurance-commission/v1/disputes/{disputeId}/commands/request-information
POST /api/insurance-commission/v1/disputes/{disputeId}/commands/resolve
POST /api/insurance-commission/v1/disputes/{disputeId}/commands/withdraw
```

---

## 110. API Requirements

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
- field-level masking;
- consent and authority checks where required.

---

## 111. Error Codes

Representative error codes:

```text
PARTY_NOT_FOUND
PARTY_INVALID_STATE
PARTY_TYPE_CONFLICT
PARTY_DUPLICATE_SUSPECTED
PARTY_MERGE_NOT_PERMITTED
PARTY_IDENTIFIER_CONFLICT
CONSENT_REQUIRED
CONSENT_WITHDRAWN
INTERMEDIARY_NOT_FOUND
INTERMEDIARY_NOT_ACTIVE
APPOINTMENT_NOT_ACTIVE
AUTHORITY_NOT_GRANTED
AUTHORITY_LIMIT_EXCEEDED
DELEGATION_NOT_ACTIVE
SERVICING_RELATIONSHIP_NOT_FOUND
COMMISSION_AGREEMENT_NOT_FOUND
COMMISSION_SCHEDULE_NOT_ACTIVE
COMMISSION_ACCRUAL_DUPLICATE
COMMISSION_BASIS_INVALID
COMMISSION_SETTLEMENT_EXCEEDS_AVAILABLE
COMMISSION_DISPUTE_NOT_FOUND
TENANT_ACCESS_DENIED
```

---

# Part XXIV — Events

---

## 112. Party Events

Representative events:

```text
PartyCreated
PartyUpdated
PartyStatusChanged
PartyAddressAdded
PartyContactAdded
PartyRoleAdded
PartyRelationshipAdded
PartyConsentRecorded
PartyConsentWithdrawn
PartyDuplicateDetected
PartyMerged
```

---

## 113. Intermediary Events

Representative events:

```text
IntermediaryCreated
IntermediaryActivated
IntermediarySuspended
IntermediaryTerminated
AppointmentCreated
AppointmentApproved
AppointmentTerminated
AuthorityGranted
AuthorityChanged
AuthorityRevoked
DelegationCreated
DelegationRevoked
ServicingRelationshipCreated
ServicingRelationshipTerminated
BrokerOfRecordChanged
```

---

## 114. Commission Events

Representative events:

```text
CommissionAgreementCreated
CommissionAgreementApproved
CommissionAgreementActivated
CommissionScheduleCreated
CommissionAccrualCalculated
CommissionAccrualApproved
CommissionAdjustmentCreated
CommissionClawbackCreated
CommissionStatementGenerated
CommissionStatementIssued
CommissionSettlementCreated
CommissionSettlementApproved
CommissionPaymentRequested
CommissionPaymentConfirmed
CommissionPaymentFailed
CommissionDisputeOpened
CommissionDisputeResolved
```

---

## 115. Event Content

Events include:

- event ID;
- event type;
- version;
- tenant ID;
- Party or Commission aggregate ID;
- status;
- effective time;
- occurred time;
- correlation;
- causation;
- reason codes;
- limited references.

Events shall not contain:

- unrestricted personal identifiers;
- full addresses unless strictly required;
- raw government identifiers;
- payment credentials;
- full Commission Agreement documents;
- full Party records;
- unrestricted dispute notes;
- package bytes.

---

## 116. Event Ordering

Ordering should be preserved by:

- Party ID for Party events;
- Intermediary ID or Appointment ID for distribution events;
- Commission Accrual, Statement, or Settlement ID for Commission events.

Consumers shall be idempotent.

---

# Part XXV — Data Architecture

---

## 117. Persistence Ownership

Suggested PostgreSQL schemas:

```text
insurance_party
insurance_commission
```

---

## 118. Party Tables

Core tables:

- party;
- person;
- organization;
- party_identifier;
- party_name;
- party_address;
- party_contact_point;
- party_role;
- party_relationship;
- party_consent;
- communication_preference;
- identity_party_link;
- party_match_candidate;
- party_merge;
- party_alias;
- intermediary;
- appointment;
- authority;
- delegation;
- servicing_relationship;
- party_transition;
- party_idempotency;
- party_outbox.

---

## 119. Commission Tables

Core tables:

- commission_agreement;
- commission_schedule;
- commission_accrual;
- commission_calculation_evidence;
- commission_adjustment;
- commission_statement;
- commission_statement_item;
- commission_settlement;
- commission_settlement_item;
- commission_dispute;
- commission_transition;
- commission_idempotency;
- commission_outbox.

---

## 120. Party Table

Representative fields:

```text
party_id
tenant_scope
party_type
status
primary_name
aggregate_version
created_at
updated_at
```

---

## 121. Intermediary Table

Representative fields:

```text
intermediary_id
party_id
intermediary_type
status
jurisdiction_scope
product_scope
channel_scope
parent_intermediary_id
effective_from
effective_to
aggregate_version
```

---

## 122. Commission Accrual Table

Representative fields:

```text
commission_accrual_id
tenant_id
intermediary_id
agreement_id
schedule_id
policy_id
policy_term_id
policy_transaction_id
transaction_type
basis_amount
rate
accrued_amount
currency
status
effective_at
content_hash
aggregate_version
created_at
updated_at
```

---

## 123. JSON Use

JSON may be used for:

- line-specific Party extensions;
- immutable Commission calculation evidence;
- authority scope expressions;
- external normalized identity-check results;
- dispute evidence summaries.

JSON shall not replace:

- Party Type;
- status;
- tenant;
- identifiers;
- money;
- currency;
- effective intervals;
- primary relationships;
- authority limits;
- Accrual relationships;
- lifecycle transitions.

---

## 124. Constraints

Important constraints:

- Party Type is immutable.
- sensitive identifiers are unique within defined scope where applicable.
- Appointment effective intervals follow explicit overlap rules.
- Authority cannot exceed Appointment scope.
- Delegation cannot exceed delegator Authority.
- one active broker-of-record relationship per configured scope.
- Commission Agreement number unique by tenant.
- active Commission Schedule intervals do not overlap for same scope unless precedence is explicit.
- duplicate Policy transaction cannot create duplicate Commission Accrual.
- Statement item belongs to one issued Statement.
- Settlement cannot exceed approved unpaid amount.
- tenant is immutable.
- idempotency unique by tenant and command.
- historical Accruals and Agreements are immutable.

---

## 125. Indexes

Important indexes:

- Party primary name;
- Party identifier reference;
- normalized contact;
- duplicate-match attributes;
- Intermediary status;
- Appointment by insurer, product, and jurisdiction;
- Authority by transaction type and effective time;
- servicing relationship by Policy or customer;
- Commission Agreement by intermediary;
- active Schedule by effective interval;
- Accrual by Policy transaction;
- Statement by period;
- Settlement status;
- Dispute status;
- outbox status and age;
- idempotency key.

Sensitive search indexes require masking and access controls.

---

## 126. Transaction Boundaries

One Party transaction should include:

- Party or relationship state change;
- lifecycle transition;
- idempotency result;
- outbox event.

One Commission transaction should include:

- Accrual, Statement, Settlement, or Dispute state change;
- calculation evidence;
- transition;
- idempotency result;
- outbox event.

Cross-context calls occur outside the aggregate transaction through contracts and durable orchestration.

---

# Part XXVI — Security and Privacy

---

## 127. Authorization Permissions

Potential permissions:

```text
party:create
party:read
party:update
party:identifier-read
party:merge
party:consent-read
party:consent-write
party:support-read

intermediary:create
intermediary:read
intermediary:activate
intermediary:suspend
appointment:create
appointment:approve
appointment:terminate
authority:grant
authority:revoke
delegation:create
delegation:revoke
servicing:create
servicing:terminate

commission:agreement-create
commission:agreement-approve
commission:accrual-read
commission:accrual-adjust
commission:clawback
commission:statement-generate
commission:statement-approve
commission:settlement-create
commission:settlement-approve
commission:dispute-manage
commission:evidence-read
```

---

## 128. Object-Level Authorization

Access may depend on:

- tenant;
- Party relationship;
- broker relationship;
- Appointment;
- Authority;
- Delegation;
- Servicing Relationship;
- product;
- jurisdiction;
- transaction amount;
- support session;
- data classification;
- consent;
- dispute assignment.

---

## 129. Sensitive Party Data

Party data may include:

- legal name;
- date of birth;
- government identifiers;
- addresses;
- contact points;
- consent;
- relationship information;
- payment references;
- sensitive claims-related roles.

Controls include:

- encryption;
- masking;
- tokenization;
- purpose-based access;
- limited export;
- restricted logs;
- data-loss prevention;
- retention;
- legal hold;
- non-production sanitization.

---

## 130. Commission Confidentiality

Commission Agreements, rates, Accruals, Statements, and disputes are commercially sensitive.

Access shall be:

- intermediary-specific;
- role-restricted;
- tenant-scoped;
- audited;
- masked outside authorized finance and distribution teams.

---

## 131. Separation of Duties

Examples:

- Appointment creator cannot approve the same Appointment where policy requires separation.
- Authority grantor cannot approve a conflicting high-risk delegation.
- Commission Statement preparer cannot approve high-value Settlement.
- Payment executor cannot create Commission Accrual.
- support user cannot change Party or Commission records.
- broker cannot modify Commission Schedule.

---

## 132. Support Access

Support access shall be:

- time-bound;
- tenant-scoped;
- reason-based;
- read-only by default;
- masked;
- audited;
- revocable.

---

# Part XXVII — Observability and Operations

---

## 133. Party Metrics

Recommended metrics:

```text
insurance_parties_created_total
insurance_party_updates_total
insurance_party_duplicate_candidates_total
insurance_party_merges_total
insurance_party_match_review_duration_seconds
insurance_party_consent_withdrawals_total
insurance_party_outbox_backlog
```

---

## 134. Intermediary Metrics

Recommended metrics:

```text
insurance_intermediaries_active
insurance_appointments_active
insurance_appointments_expiring_total
insurance_authority_denials_total
insurance_delegations_active
insurance_broker_of_record_changes_total
insurance_broker_access_denials_total
```

---

## 135. Commission Metrics

Recommended metrics:

```text
insurance_commission_accruals_total
insurance_commission_accrued_amount
insurance_commission_adjustments_total
insurance_commission_clawbacks_total
insurance_commission_statements_issued_total
insurance_commission_settlements_total
insurance_commission_payment_failures_total
insurance_commission_disputes_open
insurance_commission_outbox_backlog
```

All monetary metrics are currency-scoped.

---

## 136. Business Metrics

Measure:

- active Parties;
- duplicate rate;
- broker onboarding time;
- Appointment expiry;
- authority denial reasons;
- policies by broker;
- written premium by broker;
- commission expense;
- average commission rate;
- clawback rate;
- Settlement cycle time;
- dispute rate;
- broker-of-record changes.

---

## 137. Dashboards

Recommended dashboards:

- Party Data Quality;
- Duplicate and Merge Review;
- Consent and Communication;
- Intermediary Onboarding;
- Appointment and Authority;
- Broker Access;
- Commission Accrual;
- Commission Statements;
- Commission Settlements;
- Clawbacks;
- Disputes;
- Tenant Impact;
- Security and Support Access.

---

## 138. Alerts

Alert on:

- Party duplicate spike;
- merge failure;
- Appointment expiry;
- Authority evaluation failure;
- unusual broker access denial spike;
- duplicate Commission Accrual;
- Settlement amount mismatch;
- Payment confirmation mismatch;
- clawback anomaly;
- Statement-generation failure;
- unresolved dispute backlog;
- outbox backlog;
- cross-tenant access attempt;
- sensitive-data logging detection.

---

## 139. Runbooks

Required runbooks:

- Party duplicate dispute;
- incorrect Party merge;
- missing Party identifier;
- broker Appointment expired;
- authority mismatch;
- broker-of-record dispute;
- Commission Accrual mismatch;
- duplicate Accrual;
- clawback dispute;
- Statement correction;
- Settlement Payment failure;
- Commission Payment reversal;
- cross-tenant access incident;
- outbox backlog;
- migration discrepancy.

---

# Part XXVIII — Testing Strategy

---

## 140. Party Unit Tests

Test:

- Person creation;
- Organization creation;
- identifier rules;
- address history;
- Contact Point;
- Party Role;
- relationship;
- consent;
- status;
- duplicate candidate;
- merge;
- alias resolution;
- reason-code requirements.

---

## 141. Intermediary Unit Tests

Test:

- intermediary lifecycle;
- Appointment;
- effective interval;
- Authority;
- Authority limits;
- Delegation;
- servicing relationship;
- broker-of-record change;
- access evaluation;
- tenant isolation.

---

## 142. Commission Unit Tests

Test:

- Agreement lifecycle;
- Schedule versioning;
- basis selection;
- rate and tier;
- Accrual;
- duplicate-source prevention;
- adjustment;
- clawback;
- Statement generation;
- Settlement;
- dispute;
- idempotency.

---

## 143. Repository Tests

Use PostgreSQL through Testcontainers to verify:

- tenant predicates;
- Party Type constraints;
- sensitive identifier uniqueness;
- effective intervals;
- Appointment and Authority constraints;
- one active broker-of-record relationship;
- Commission Schedule overlap controls;
- duplicate Accrual prevention;
- Statement item uniqueness;
- Settlement limits;
- optimistic locking;
- outbox atomicity;
- migrations;
- indexes.

---

## 144. Contract Tests

Cover:

- Identity-to-Party linking;
- Tenant validation;
- Proposal applicant reference;
- Policyholder and broker snapshots;
- Claims Party snapshots;
- Billing payer reference;
- Payment payee reference;
- Product commission scope;
- Policy commission triggers;
- Payment Settlement execution;
- Document generation;
- Notification;
- Search projection;
- Reporting events.

---

## 145. Security Tests

Attempt:

- cross-tenant Party access;
- raw identifier exposure;
- broker without Appointment;
- broker beyond Authority limit;
- expired Delegation;
- broker access without Servicing Relationship;
- unauthorized Party merge;
- unauthorized Commission rate access;
- Statement access by another intermediary;
- Settlement approval conflict;
- support-session abuse;
- sensitive event leakage.

---

## 146. Performance Tests

Measure:

- Party creation;
- Party search;
- duplicate matching;
- Authority evaluation;
- broker Policy access check;
- high-volume Appointment expiry scan;
- Accrual calculation;
- batch Statement generation;
- Settlement creation;
- dispute search;
- concurrent Party updates;
- event publishing.

---

## 147. Resilience Tests

Simulate:

- Identity unavailable;
- Tenant service unavailable;
- Integration Hub unavailable;
- Payment unavailable;
- Policy events delayed;
- Kafka unavailable;
- Redis unavailable;
- Search unavailable;
- workflow-worker restart;
- database failover;
- duplicate external partner callback.

Correctness shall not depend on Redis or Search.

---

## 148. End-to-End Motor Distribution Scenario

1. Create Brokerage Organization Party.
2. Create Broker Person Party.
3. Link Broker to Brokerage.
4. create Intermediary records.
5. create and approve Appointment for motor product.
6. grant Quote, Bind, and Service Policy authorities.
7. link broker Identity User to Broker Party.
8. create customer Person Party.
9. create Servicing Relationship.
10. create motor Proposal through broker channel.
11. evaluate broker Authority.
12. issue Policy with broker snapshot.
13. create Commission Agreement.
14. create active Commission Schedule based on Written Premium.
15. consume PolicyIssued.
16. calculate Commission Accrual.
17. generate Statement.
18. approve Settlement.
19. execute Settlement through Payment.
20. confirm Payment and close Settlement.
21. verify evidence, events, logs, metrics, traces, and tenant isolation.

---

## 149. End-to-End Cancellation Clawback Scenario

1. retrieve settled motor Commission Accrual;
2. apply Policy cancellation;
3. consume PolicyCancelled;
4. evaluate clawback rule;
5. create Commission Adjustment;
6. include adjustment in next Statement;
7. offset against future Accrual or create approved negative balance;
8. verify original Accrual remains unchanged;
9. verify reason, schedule version, and evidence.

---

## 150. Architecture Fitness Functions

Automated controls should verify:

1. Identity User and Business Party are separate types.
2. transactional Party Snapshots are immutable.
3. Party master updates do not rewrite Policy or Claim snapshots.
4. broker access requires Appointment, Authority, and object relationship.
5. UI flags are not used as authorization.
6. Delegation cannot exceed delegator Authority.
7. Commission is not calculated inside Policy, Rating, or Billing persistence.
8. Commission Accrual references one Agreement and Schedule version.
9. duplicate Policy transaction cannot create duplicate Accrual.
10. Commission Settlement and Payment are separate types.
11. Settlement is not paid without Payment confirmation.
12. clawback creates Adjustment and does not overwrite original Accrual.
13. state and outbox commit atomically.
14. every state-changing command is idempotent.
15. Money includes currency.
16. sensitive Party data is absent from unrestricted events and logs.
17. external provider DTOs remain outside domain packages.
18. workflow cannot mutate Party or Commission tables.
19. Support access cannot approve Commission or Authority changes.
20. cross-context persistence types are not imported.

---

# Part XXIX — Migration and Coexistence

---

## 151. Legacy Party Migration

Legacy sources may include:

- customer master;
- broker master;
- Policy records;
- Claims records;
- CRM;
- payment systems;
- commission systems;
- partner directories.

Migration shall map:

- Party identity;
- Party Type;
- identifiers;
- addresses;
- contacts;
- relationships;
- broker records;
- appointments;
- authority;
- source references;
- data-quality confidence.

---

## 152. Party Migration Strategy

Recommended stages:

1. source inventory;
2. canonical mapping;
3. normalization;
4. duplicate analysis;
5. match review;
6. Party ID assignment;
7. relationship reconstruction;
8. snapshot linkage;
9. reconciliation;
10. cutover.

---

## 153. Legacy Commission Migration

Commission migration may include:

- active Agreements;
- current Schedule versions;
- unpaid Accruals;
- Statements;
- unsettled balances;
- clawbacks;
- disputes;
- payment references.

---

## 154. Migration Constraints

Migration shall not:

- silently merge ambiguous Parties;
- invent missing Appointment authority;
- rewrite historical Policy broker snapshots;
- recalculate settled historical Commission using current Schedule;
- omit source references;
- mix currencies;
- mark unpaid Settlement as paid;
- expose sensitive identifiers in migration logs.

---

## 155. Coexistence Rules

During coexistence:

- one Party master is authoritative for each record class;
- alias mapping is explicit;
- one Commission system is authoritative per Agreement or period;
- duplicate Accrual is prevented;
- Settlement routing follows authority;
- reconciliation covers both systems;
- migration cutover is auditable.

---

# Part XXX — First Motor Insurance Distribution Slice

---

## 156. Slice Objective

The first slice should prove Party ownership, broker authority, Policy servicing, Commission Accrual, Statement, and Settlement for one motor product.

---

## 157. Slice Scope

Support:

- one tenant;
- one insurer Organization;
- one Brokerage Organization;
- one Broker Person;
- one customer Person;
- one broker Identity User;
- one Appointment;
- three Authorities;
- one Servicing Relationship;
- one motor Policy;
- one Commission Agreement;
- one Commission Schedule;
- one Written Premium Accrual;
- one Statement;
- one Settlement;
- one mock Settlement Payment;
- one cancellation clawback.

---

## 158. Initial Authority Types

Pilot Authorities:

```text
QUOTE
BIND
VIEW_POLICY
```

Optional:

```text
SUBMIT_CLAIM
```

---

## 159. Initial Commission Basis

Use:

```text
WRITTEN_PREMIUM
```

Example configuration:

- one fixed percentage;
- one currency;
- no tiers;
- one cancellation clawback rule;
- monthly Statement period.

No example monetary amount is mandated.

---

## 160. Pilot Exclusions

Exclude:

- multi-level broker hierarchies;
- delegated underwriting authority;
- multiple currencies;
- earned-premium basis;
- tax withholding;
- external payroll;
- complex tiering;
- profit commission;
- reinsurance brokerage;
- production KYC provider;
- autonomous AI merge or commission decisions.

---

## 161. Pilot Exit Criteria

- Person and Organization Parties are distinct.
- Identity User links to Broker Party.
- Appointment and Authority are effective-dated.
- broker cannot access Policy without Servicing Relationship.
- Policy preserves broker snapshot.
- Commission Agreement and Schedule are immutable after activation.
- PolicyIssued creates one Accrual.
- duplicate event does not create duplicate Accrual.
- Statement includes the correct Accrual.
- Settlement remains unpaid until Payment confirmation.
- cancellation creates clawback without overwriting original Accrual.
- Party and Commission events contain no restricted data.
- tenant isolation passes.
- observability and runbooks work.
- distribution and finance owners accept the result.

---

# Part XXXI — Risks and Trade-Offs

---

## 162. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-PBC-001 | Identity User treated as customer or broker Party | Security and semantic confusion | Separate identity link |
| INS-PBC-002 | Party master changes overwrite transaction history | Legal and audit inconsistency | immutable snapshots |
| INS-PBC-003 | broker tenant membership grants broad access | Unauthorized data access | Appointment, Authority, and servicing checks |
| INS-PBC-004 | automatic Party merge is too aggressive | Customer-data corruption | review and merge governance |
| INS-PBC-005 | Commission calculated inside Billing | Ownership and reconciliation errors | dedicated Commission context |
| INS-PBC-006 | historic Accrual recalculated with current Schedule | financial dispute | immutable schedule version evidence |
| INS-PBC-007 | clawback overwrites original Accrual | lost history | Adjustment record |
| INS-PBC-008 | Settlement marked paid before Payment confirmation | financial error | explicit Payment boundary |
| INS-PBC-009 | broker-of-record change rewrites history | commission and servicing dispute | effective-dated relationship |
| INS-PBC-010 | sensitive Commission data broadly searchable | confidentiality breach | role and object controls |
| INS-PBC-011 | Delegation exceeds Appointment authority | regulatory risk | scope validation |
| INS-PBC-012 | pilot becomes enterprise customer-master replacement | delivery delay | narrow insurance-party scope |

---

## 163. Trade-Offs

### 163.1 Central Party Context versus Transaction Autonomy

A shared current Party source improves data consistency.

Transactional contexts still require snapshots for legal and historical truth.

### 163.2 Duplicate Detection versus Merge Risk

Matching improves customer data quality.

Human review and strong evidence are required for ambiguous cases.

### 163.3 Fine-Grained Authority versus Operational Complexity

Detailed Authority improves security and regulatory control.

The first release should use a small governed authority catalogue.

### 163.4 Separate Commission Context versus Simplicity

Separation adds coordination.

It prevents premium, Billing, Payment, and broker remuneration from becoming one ambiguous financial model.

### 163.5 Immutable Accrual Evidence versus Storage

Preserving Agreement and Schedule versions increases storage.

It is necessary for disputes, clawbacks, audit, and reconciliation.

---

# Part XXXII — Confirmed Decisions

---

## 164. Architecture Decisions

This document confirms:

1. Party and Intermediary owns current business-party data.
2. Identity User and Business Party are separate.
3. Person and Organization are explicit Party types.
4. roles are contextual and effective-dated.
5. transactional Party Snapshots remain immutable.
6. Party master changes do not rewrite Proposal, Policy, Claim, Billing, or Commission history.
7. broker access requires Appointment, Authority, and object-level relationship.
8. Delegation cannot exceed original Authority.
9. broker-of-record changes are effective-dated.
10. Commission is a dedicated context.
11. Commission Agreement and Schedule versions are immutable after activation.
12. Accrual preserves exact basis, rate, and source transaction.
13. duplicate Policy events cannot create duplicate Accruals.
14. clawbacks use Adjustments and preserve original Accruals.
15. Statements and Settlements are distinct.
16. Commission Settlement is separate from Payment execution.
17. Settlement is paid only after Payment confirmation.
18. state changes and outbox events commit atomically.
19. the first slice uses one motor broker, one Agreement, one Accrual, one Statement, and one Settlement.
20. The next document is the Insurance API and Event Catalogue.

---

# Part XXXIII — Review and Approval

---

## 165. Review Questions

1. Are Party and Identity boundaries clear?
2. Are Person and Organization modeled correctly?
3. Are Party Roles and Relationships sufficiently contextual?
4. Are transactional snapshots governed correctly?
5. Are consent and communication preference separated?
6. Is Party matching and merge sufficiently controlled?
7. Are broker, Appointment, Authority, and Delegation distinct?
8. Is broker access enforcement complete?
9. Is Commission separated from Policy, Billing, and Payment?
10. Are Agreement and Schedule versioning correct?
11. Are Accrual, Adjustment, Statement, and Settlement distinct?
12. Are clawback and negative-balance rules sufficient?
13. Are APIs, events, and persistence aligned?
14. Are security and confidentiality controls adequate?
15. Is the motor-distribution slice narrow enough?

---

## 166. Approval Criteria

This document may move from `Draft` to `Review` when:

- context boundaries;
- Party model;
- Person;
- Organization;
- addresses;
- contact points;
- roles;
- relationships;
- identity link;
- consent;
- matching and merge;
- intermediary;
- Appointment;
- Authority;
- Delegation;
- servicing relationship;
- broker access;
- Commission Agreement;
- Schedule;
- Accrual;
- Adjustment;
- clawback;
- Statement;
- Settlement;
- dispute;
- workflows;
- documents;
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

- Party and Intermediary Architect approves;
- Commission Architect approves;
- Insurance Domain Architect approves;
- Identity Architect approves;
- Tenant Management Owner approves;
- Proposal and Quote Owner approves;
- Policy Administration Owner approves;
- Claims Owner approves;
- Billing Owner approves;
- Payment Owner approves;
- Product and Coverage Owner approves;
- Integration Hub Architect approves;
- Security Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Distribution Business Owner approves;
- Finance and Commission Owner approves;
- Program Delivery Lead approves.

---

## 167. References

### 167.1 Repository References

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
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 167.2 External Reference Areas

- insurance customer and Party management;
- broker and intermediary management;
- delegated authority;
- contextual authorization;
- commission management;
- commission accrual and clawback;
- statement and settlement processing;
- effective-dated relationships;
- privacy and consent;
- event-driven domain modeling.
