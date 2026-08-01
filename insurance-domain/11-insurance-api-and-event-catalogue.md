# Insurance API and Event Catalogue
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-AEC-011  
Owner: Insurance API and Event Architecture Lead  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the consolidated API and event catalogue for the Insurance Domain implemented on the Metadata-Driven Enterprise Digital Platform.

Its purpose is to establish a consistent, governed contract model across:

- Product and Coverage;
- Rating;
- Underwriting;
- Proposal and Quote;
- Policy Administration;
- Endorsement;
- Renewal;
- Cancellation and Reinstatement;
- Claims;
- Billing;
- Payment;
- Collections;
- Party and Intermediary;
- Commission;
- Insurance Documents;
- Insurance Reporting;
- Regulatory Evidence.

The catalogue defines:

- API ownership;
- command and query separation;
- REST resource conventions;
- command endpoint conventions;
- query endpoint conventions;
- identifiers;
- tenant propagation;
- authorization;
- idempotency;
- optimistic concurrency;
- correlation and causation;
- standard request and response envelopes;
- error structure;
- event taxonomy;
- event envelope;
- topic and key conventions;
- ordering;
- delivery semantics;
- compatibility;
- versioning;
- sensitive-data restrictions;
- event consumers;
- replay and recovery;
- OpenAPI requirements;
- contract testing;
- governance;
- deprecation;
- implementation priorities.

The catalogue is not intended to centralize all domain behavior into one shared API.

Each bounded context remains authoritative for its own contracts.

The catalogue ensures that those contracts remain:

- discoverable;
- consistent;
- secure;
- versioned;
- tenant-aware;
- auditable;
- interoperable;
- testable;
- independently evolvable.

This document prevents common failures such as:

- direct database integration;
- inconsistent endpoint naming;
- hidden command behavior in generic update endpoints;
- events without clear ownership;
- different meanings for the same event name;
- commands transmitted as events without explicit acceptance rules;
- full aggregate snapshots in every event;
- secrets or sensitive personal data in event payloads;
- duplicate side effects caused by retries;
- incompatible event changes;
- consumer dependence on event ordering across unrelated aggregates;
- using event streams as an authorization mechanism;
- allowing external provider payloads to become public domain contracts;
- undocumented APIs used by UI teams;
- versioning through URL changes alone without compatibility policy.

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
- `insurance-domain/10-party-broker-and-commission.md`

It precedes:

1. `insurance-domain/12-insurance-integration-map.md`
2. `insurance-domain/13-regulatory-security-and-audit.md`
3. `insurance-domain/14-insurance-data-and-reporting.md`
4. `insurance-domain/15-insurance-test-strategy.md`
5. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on shared platform contracts for:

- Identity;
- Tenant Management;
- Metadata Runtime;
- Runtime Providers;
- Integration Hub;
- Workflow Runtime;
- Audit;
- File Storage;
- Notification;
- Document Service;
- Search;
- Reporting;
- Kafka;
- OpenAPI;
- observability;
- API gateway;
- security controls.

Insurance API and event contracts shall also align to the freeze shared contracts under `architecture-freeze/contracts/`:

- [`shared-error-contract-v1`](../architecture-freeze/contracts/shared-error-contract-v1.md) — canonical synchronous API error shape (`errorCode`, Problem Details extensions);
- [`shared-event-envelope-v1`](../architecture-freeze/contracts/shared-event-envelope-v1.md) — canonical Kafka/domain event envelope fields and versioning rules.

Context-owned catalogues in this document remain authoritative for resources, commands, queries, and event *types*; shared contracts govern cross-cutting envelope and error shape.

---

## 3. Audience

Primary readers include:

- Insurance API Architects;
- Event Architects;
- Domain Architects;
- backend engineers;
- frontend engineers;
- Product Studio teams;
- Metadata Runtime teams;
- Integration Hub teams;
- workflow teams;
- data engineers;
- security architects;
- QA engineers;
- operations engineers;
- UI platform teams;
- external integration teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- domain REST APIs;
- command endpoints;
- query endpoints;
- API conventions;
- event catalogue;
- event envelopes;
- topic naming;
- event ownership;
- versioning;
- compatibility;
- idempotency;
- correlation;
- authorization;
- errors;
- sensitive-data handling;
- contract testing;
- deprecation;
- governance;
- first-release catalogue.

### 4.2 Out of Scope

- final field-level payload schemas for every operation;
- final API gateway product;
- final partner API design;
- final external webhook catalogue;
- detailed Integration Hub connector payloads;
- final event-retention periods;
- final schema-registry product;
- final UI implementation;
- final rate-limit values;
- final production topic partitions;
- final public developer portal.

---

## 5. Architectural Objectives

The catalogue shall:

1. Make context ownership explicit.
2. Separate commands from queries.
3. Use stable and predictable REST conventions.
4. Require OpenAPI for every UI-facing or service-facing REST contract.
5. Support idempotent retry for state-changing operations.
6. Support optimistic concurrency for mutable aggregates.
7. Standardize tenant, correlation, and actor propagation.
8. Standardize errors and reason codes.
9. Make domain events factual and past tense.
10. Prevent events from becoming hidden commands.
11. Support at-least-once delivery safely.
12. Preserve event ordering only where business-required.
13. Support additive compatibility by default.
14. Protect sensitive and regulated data.
15. Keep external vendor schemas behind Integration Hub.
16. Support replay, reconciliation, and operational recovery.
17. Support modular-monolith and later service extraction.
18. Enable contract-first UI and integration work.
19. Support multiple tenants and jurisdictions.
20. Establish architecture fitness functions.

---

# Part I — Contract Ownership

---

## 6. Ownership Principle

Every API and event belongs to exactly one bounded context.

Ownership includes:

- operation meaning;
- authorization;
- validation;
- lifecycle;
- payload schema;
- compatibility;
- documentation;
- support;
- deprecation;
- testing.

---

## 7. Context Contract Owners

| Context | API Prefix | Event Namespace |
|---|---|---|
| Product and Coverage | `/api/insurance-product/v1` | `insurance.product` |
| Rating | `/api/insurance-rating/v1` | `insurance.rating` |
| Underwriting | `/api/insurance-underwriting/v1` | `insurance.underwriting` |
| Proposal and Quote | `/api/insurance-proposal/v1` | `insurance.proposal` |
| Policy Administration | `/api/insurance-policy/v1` | `insurance.policy` |
| Endorsement | `/api/insurance-endorsement/v1` | `insurance.endorsement` |
| Renewal | `/api/insurance-renewal/v1` | `insurance.renewal` |
| Cancellation and Reinstatement | `/api/insurance-cancellation/v1` | `insurance.cancellation` |
| Claims | `/api/insurance-claims/v1` | `insurance.claims` |
| Billing | `/api/insurance-billing/v1` | `insurance.billing` |
| Payment | `/api/insurance-payment/v1` | `insurance.payment` |
| Collections | `/api/insurance-collections/v1` | `insurance.collections` |
| Party and Intermediary | `/api/insurance-party/v1` | `insurance.party` |
| Commission | `/api/insurance-commission/v1` | `insurance.commission` |
| Insurance Documents | `/api/insurance-documents/v1` | `insurance.documents` |
| Insurance Reporting | `/api/insurance-reporting/v1` | `insurance.reporting` |
| Regulatory Evidence | `/api/insurance-regulatory/v1` | `insurance.regulatory` |

---

## 8. Contract Boundary Rule

A context may expose:

- commands;
- queries;
- resource retrieval;
- evidence retrieval;
- administrative operations;
- health and readiness through platform conventions.

A context shall not expose another context’s persistence model.

---

## 9. Internal versus External Contracts

Contracts are classified as:

```text
INTERNAL_DOMAIN
INTERNAL_PLATFORM
PARTNER
PUBLIC_CUSTOMER
ADMINISTRATIVE
```

Classification determines:

- authentication;
- documentation visibility;
- rate limiting;
- support policy;
- data minimization;
- compatibility duration.

---

# Part II — API Style

---

## 10. REST Style

REST is the standard synchronous interface for:

- commands requiring immediate validation;
- resource retrieval;
- current-state queries;
- evidence queries;
- administrative actions;
- UI integration;
- service-to-service confirmation.

---

## 11. Resource Endpoints

Resource endpoints use plural nouns.

Examples:

```text
GET  /api/insurance-policy/v1/policies/{policyId}
GET  /api/insurance-claims/v1/claims/{claimId}
GET  /api/insurance-billing/v1/invoices/{invoiceId}
```

---

## 12. Command Endpoints

Commands use:

```text
POST /{resource}/{id}/commands/{command-name}
```

Examples:

```text
POST /api/insurance-proposal/v1/quotes/{quoteId}/commands/accept
POST /api/insurance-policy/v1/policies/{policyId}/commands/apply-endorsement
POST /api/insurance-claims/v1/claims/{claimId}/commands/close
POST /api/insurance-payment/v1/payments/{paymentId}/commands/reverse
```

Aggregate-creation commands may use:

```text
POST /{resources}
```

or:

```text
POST /{resources}/commands/{command-name}
```

when creation is a specialized domain action.

---

## 13. Query Endpoints

Complex queries use:

```text
POST /{resource}/{id}/queries/{query-name}
```

Example:

```text
POST /api/insurance-policy/v1/policies/{policyId}/queries/coverage-at-time
```

Simple filters use `GET` query parameters.

---

## 14. No Generic Domain Patch

Generic `PATCH` is discouraged for core aggregates.

Reason:

- domain intent becomes unclear;
- authorization becomes too broad;
- invariants become difficult to enforce;
- audit loses business meaning;
- event naming becomes generic.

Use named commands.

---

## 15. Administrative APIs

Administrative endpoints use explicit administrative prefixes or permissions.

Examples:

```text
POST /api/insurance-product/v1/product-versions/{id}/commands/deprecate
POST /api/insurance-party/v1/parties/commands/merge
POST /api/insurance-billing/v1/accounts/{id}/commands/write-off
```

---

# Part III — API Request Conventions

---

## 16. Required Headers

Representative headers:

```text
Authorization
X-Tenant-Id
X-Correlation-Id
X-Request-Id
Idempotency-Key
If-Match
Accept-Language
```

Not every header is required for every request.

---

## 17. Tenant Header

`X-Tenant-Id` identifies the requested tenant scope.

The service shall:

- validate token-to-tenant authority;
- reject mismatches;
- propagate tenant context;
- not trust client tenant input alone;
- include tenant in audit and events.

---

## 18. Correlation Header

`X-Correlation-Id` links related operations.

If absent, the platform generates one.

Correlation is preserved across:

- API calls;
- events;
- workflows;
- connector calls;
- logs;
- traces;
- audit.

---

## 19. Request ID

`X-Request-Id` identifies one HTTP request attempt.

It is distinct from correlation and idempotency.

---

## 20. Idempotency Header

`Idempotency-Key` is required for commands that may be retried and cause side effects.

Examples:

- accept Quote;
- issue Policy;
- apply Endorsement;
- execute Payment;
- allocate Payment;
- authorize Claim Payment;
- create Commission Settlement.

---

## 21. Optimistic Concurrency

`If-Match` may carry:

- aggregate version;
- ETag;
- content hash.

Mutable commands reject stale versions.

---

## 22. Actor Context

Actor context is derived from authenticated identity.

It may include:

```text
identityUserId
servicePrincipalId
representedPartyId
intermediaryId
supportSessionId
authorityContext
```

Clients shall not be allowed to invent actor identity.

---

# Part IV — API Response Conventions

---

## 23. Successful Response

Representative response metadata:

```json
{
  "data": {},
  "meta": {
    "requestId": "opaque-request-id",
    "correlationId": "opaque-correlation-id",
    "tenantId": "opaque-tenant-id",
    "resourceVersion": 7,
    "generatedAt": "2026-07-29T00:00:00Z"
  }
}
```

The exact wrapper may be omitted for simple internal services if platform standards approve a consistent alternative.

---

## 24. Creation Response

Creation returns:

- `201 Created`;
- resource representation or reference;
- `Location` header;
- aggregate version;
- correlation.

---

## 25. Accepted Response

Long-running work may return:

- `202 Accepted`;
- operation ID;
- status URL;
- correlation;
- expected next state.

No time promise is encoded unless the domain can guarantee it.

---

## 26. No-Content Response

Use `204 No Content` only when the client does not require the resulting aggregate state.

For domain commands, returning the resulting state or transition record is usually preferable.

---

## 27. Pagination

Collection queries use bounded pagination.

Recommended parameters:

```text
pageSize
pageToken
sort
```

Cursor-based pagination is preferred for high-volume changing datasets.

---

## 28. Filtering

Filters shall be:

- documented;
- bounded;
- indexed where necessary;
- tenant-scoped;
- access-controlled;
- protected from arbitrary query execution.

---

# Part V — Standard Error Model

---

## 29. Error Envelope

Representative error:

```json
{
  "error": {
    "code": "QUOTE_EXPIRED",
    "message": "The quote is no longer valid.",
    "category": "BUSINESS_RULE",
    "retryable": false,
    "details": [],
    "reasonCodes": ["QUOTE_VALIDITY_ENDED"],
    "resource": {
      "type": "Quote",
      "id": "opaque-quote-id"
    }
  },
  "meta": {
    "requestId": "opaque-request-id",
    "correlationId": "opaque-correlation-id",
    "tenantId": "opaque-tenant-id"
  }
}
```

---

## 30. Error Categories

Recommended categories:

```text
VALIDATION
BUSINESS_RULE
AUTHENTICATION
AUTHORIZATION
NOT_FOUND
CONFLICT
DEPENDENCY
RATE_LIMIT
SECURITY
TECHNICAL
```

---

## 31. Retryable Flag

`retryable` indicates whether repeating the same operation may succeed without changing business input.

Examples:

- dependency timeout: possibly retryable;
- invalid state: not retryable;
- stale aggregate version: retry after refresh;
- provider temporary outage: retryable;
- declined underwriting: not retryable without changed facts.

---

## 32. HTTP Status Mapping

Typical mappings:

| Status | Meaning |
|---|---|
| 200 | successful retrieval or command |
| 201 | resource created |
| 202 | accepted for long-running processing |
| 204 | successful with no response body |
| 400 | malformed or invalid request |
| 401 | unauthenticated |
| 403 | unauthorized |
| 404 | resource not found or hidden |
| 409 | state or idempotency conflict |
| 412 | optimistic concurrency failure |
| 422 | valid structure but failed business validation |
| 429 | rate limited |
| 500 | unexpected service failure |
| 502 | upstream dependency failure |
| 503 | temporarily unavailable |
| 504 | dependency timeout |

---

## 33. Sensitive Errors

Errors shall not expose:

- secrets;
- credentials;
- hidden rule logic;
- restricted fraud detail;
- government identifiers;
- stack traces;
- SQL details;
- internal network addresses.

---

# Part VI — Idempotency

---

## 34. Idempotency Record

Each context should persist:

```text
tenantId
commandType
idempotencyKey
requestHash
status
aggregateId
responseReference
createdAt
expiresAt
```

---

## 35. Idempotency Behavior

- same key and same request returns original result;
- same key and different request returns conflict;
- processing state may return accepted or current status;
- permanent validation failure may be stored where useful;
- tenant scope is mandatory;
- sensitive request content is represented by hash.

---

## 36. Event Consumer Idempotency

Consumers persist or derive:

```text
consumerName
eventId
processedAt
result
```

Duplicate event delivery shall not duplicate side effects.

---

# Part VII — API Catalogue by Context

---

## 37. Product and Coverage APIs

### Primary Resources

```text
products
product-versions
coverage-definitions
insured-object-types
product-availability
product-migrations
```

### Primary Commands

```text
CreateProduct
CreateProductVersion
SubmitProductVersionForReview
ApproveProductVersion
PublishProductVersion
DeprecateProductVersion
RetireProductVersion
ValidateProductVersion
ChangeProductAvailability
CreateProductMigration
ApproveProductMigration
```

### Primary Queries

```text
GetProduct
GetProductVersion
ListAvailableProducts
GetProductAvailability
ValidateCoverageSelection
GetProductMigration
```

---

## 38. Rating APIs

### Primary Resources

```text
rating-requests
rating-results
rating-simulations
```

### Primary Commands

```text
CalculatePremium
ExpireRatingResult
RunRatingSimulation
```

### Primary Queries

```text
GetRatingResult
GetRatingEvidence
CompareRatingScenarios
```

---

## 39. Underwriting APIs

### Primary Resources

```text
underwriting-cases
referrals
decisions
information-requests
```

### Primary Commands

```text
CreateUnderwritingCase
EvaluateUnderwritingCase
AssignUnderwritingCase
RequestUnderwritingInformation
ApproveRisk
ApproveRiskWithConditions
DeclineRisk
EscalateUnderwritingCase
ExpireUnderwritingDecision
```

### Primary Queries

```text
GetUnderwritingCase
ListUnderwritingQueue
GetUnderwritingDecision
GetUnderwritingEvidence
```

---

## 40. Proposal and Quote APIs

### Primary Resources

```text
proposals
proposal-versions
quotes
quote-versions
acceptances
issuance-requests
```

### Primary Commands

```text
CreateProposal
SaveProposalDraft
CompleteProposalData
ValidateProposal
RequestProposalRating
RequestProposalUnderwriting
GenerateQuote
AcceptQuote
WithdrawProposal
ExpireProposal
RequestPolicyIssuance
```

### Primary Queries

```text
GetProposal
GetProposalHistory
GetQuote
GetQuoteDocument
GetProposalEvidence
```

---

## 41. Policy Administration APIs

### Primary Resources

```text
policies
policy-terms
policy-versions
policy-documents
```

### Primary Commands

```text
IssuePolicy
ApplyEndorsement
CreateRenewalTerm
ApplyPolicyCancellation
ApplyPolicyReinstatement
SuspendPolicy
ResumePolicy
VoidPolicy
RequestPolicyDocument
```

### Primary Queries

```text
GetPolicy
GetCurrentPolicyVersion
GetPolicyVersionAtTime
GetPolicyCoverageAtTime
GetPolicyHistory
SearchPolicies
GetPolicyEvidence
```

---

## 42. Endorsement APIs

### Primary Resources

```text
endorsements
endorsement-change-sets
endorsement-evidence
```

### Primary Commands

```text
CreateEndorsement
SaveEndorsementDraft
ValidateEndorsement
RequestEndorsementRating
RequestEndorsementUnderwriting
ApproveEndorsement
ApplyApprovedEndorsement
WithdrawEndorsement
ReverseEndorsement
```

### Primary Queries

```text
GetEndorsement
ListPolicyEndorsements
GetEndorsementEvidence
```

---

## 43. Renewal APIs

### Primary Resources

```text
renewals
renewal-offers
non-renewal-decisions
```

### Primary Commands

```text
CreateRenewal
EvaluateRenewalEligibility
MigrateRenewalProduct
RequestRenewalRating
RequestRenewalUnderwriting
CreateRenewalOffer
AcceptRenewalOffer
DeclineRenewalOffer
DecideNonRenewal
CreateRenewalPolicyTerm
```

### Primary Queries

```text
GetRenewal
GetRenewalOffer
ListRenewalQueue
GetRenewalEvidence
```

---

## 44. Cancellation and Reinstatement APIs

### Primary Resources

```text
cancellations
reinstatements
cancellation-notices
```

### Primary Commands

```text
CreateCancellation
ValidateCancellation
CalculateCancellationAdjustment
ApproveCancellation
ApplyCancellation
WithdrawCancellation
ReverseCancellation
CreateReinstatement
ValidateReinstatement
RequestBillingClearance
RequestReinstatementUnderwriting
ApproveReinstatement
ApplyReinstatement
```

### Primary Queries

```text
GetCancellation
GetReinstatement
ListCancellationQueue
GetCancellationEvidence
GetReinstatementEvidence
```

---

## 45. Claims APIs

### Primary Resources

```text
fnol
claims
claim-exposures
coverage-assessments
reserves
investigations
service-assignments
payment-authorizations
settlements
recoveries
```

### Primary Commands

```text
SubmitFnol
RegisterClaim
TriageClaim
AssignClaim
AddClaimExposure
AssessClaimCoverage
CreateClaimInvestigation
ReferClaimFraud
AssignClaimService
SetClaimReserve
AuthorizeClaimPayment
RecordClaimSettlement
CreateClaimRecovery
CloseClaim
ReopenClaim
WithdrawClaim
VoidClaim
```

### Primary Queries

```text
GetClaim
GetClaimHistory
GetClaimExposure
GetClaimFinancialSummary
GetClaimEvidence
SearchClaims
```

---

## 46. Billing APIs

### Primary Resources

```text
billing-accounts
billing-plans
installments
invoices
receivables
refund-obligations
```

### Primary Commands

```text
CreateBillingAccount
CreatePolicyBillingObligation
CreateEndorsementBillingAdjustment
CreateRenewalBillingObligation
CreateCancellationBillingAdjustment
ChangeBillingPlan
CreateBillingCharge
CreateBillingCredit
CreateRefundObligation
ApproveRefundObligation
WriteOffReceivable
```

### Primary Queries

```text
GetBillingAccount
GetBillingBalance
GetInvoice
ListOpenReceivables
GetRefundObligation
GetBillingEvidence
```

---

## 47. Payment APIs

### Primary Resources

```text
payments
payment-attempts
payment-allocations
refund-payments
reconciliation-results
```

### Primary Commands

```text
CreatePayment
ExecutePayment
QueryPaymentStatus
AllocatePayment
ReversePayment
ExecuteRefund
ExecuteClaimPayment
ExecuteCommissionSettlement
ReconcilePayment
```

### Primary Queries

```text
GetPayment
GetPaymentAllocations
GetPaymentEvidence
ListUnallocatedPayments
GetPaymentReconciliation
```

---

## 48. Collections APIs

### Primary Resources

```text
delinquencies
collection-cases
promises-to-pay
write-off-recommendations
```

### Primary Commands

```text
OpenCollectionCase
SendCollectionReminder
RecordPromiseToPay
BreakPromiseToPay
EscalateCollectionCase
RequestNonPaymentCancellation
RecommendWriteOff
ResolveCollectionCase
CloseCollectionCase
```

### Primary Queries

```text
GetCollectionCase
ListCollectionQueue
GetDelinquency
GetCollectionEvidence
```

---

## 49. Party and Intermediary APIs

### Primary Resources

```text
parties
persons
organizations
intermediaries
appointments
authorities
delegations
servicing-relationships
consents
```

### Primary Commands

```text
CreatePerson
CreateOrganization
UpdateParty
AddPartyAddress
AddPartyContact
AddPartyRole
AddPartyRelationship
RecordConsent
WithdrawConsent
CreateIntermediary
ApproveAppointment
TerminateAppointment
GrantAuthority
RevokeAuthority
CreateDelegation
RevokeDelegation
CreateServicingRelationship
ChangeBrokerOfRecord
MergeParties
```

### Primary Queries

```text
GetParty
SearchParties
MatchParty
EvaluateIntermediaryAuthority
GetBrokerRelationships
GetPartyHistory
```

---

## 50. Commission APIs

### Primary Resources

```text
commission-agreements
commission-schedules
commission-accruals
commission-statements
commission-settlements
commission-disputes
```

### Primary Commands

```text
CreateCommissionAgreement
ApproveCommissionAgreement
ActivateCommissionAgreement
CreateCommissionSchedule
CalculateCommissionAccrual
ApproveCommissionAccrual
AdjustCommissionAccrual
CreateCommissionClawback
GenerateCommissionStatement
ApproveCommissionStatement
IssueCommissionStatement
CreateCommissionSettlement
ApproveCommissionSettlement
RequestCommissionPayment
OpenCommissionDispute
ResolveCommissionDispute
```

### Primary Queries

```text
GetCommissionAgreement
GetCommissionAccrual
GetCommissionStatement
GetCommissionSettlement
ListIntermediaryAccruals
GetCommissionEvidence
```

---

## 50A. Insurance Documents APIs

Design-level catalogue for path prefix `/api/insurance-documents/v1` (topic family `insurance.documents`). Ownership follows **ADR-032**: Insurance Document owns business evidence association; platform Document Service owns file/object mechanics; Integration Hub owns external document *transport* only.

### Primary Resources

```text
document-associations
document-requests
evidence-packages
render-requests
signature-requests
```

### Primary Commands

```text
AssociateDocument
RequestDocumentRender
RequestDocumentPackage
RequestExternalSignature
RecordSignatureCompleted
DetachDocument
MarkDocumentSuperseded
```

### Primary Queries

```text
GetDocumentAssociation
ListDocumentsForAggregate
GetDocumentEvidence
GetSignatureStatus
```

---

## 50B. Insurance Reporting APIs

Design-level catalogue for path prefix `/api/insurance-reporting/v1` (topic family `insurance.reporting`). Reporting exposes governed insurance data products and operational report requests; it does not become System of Record for Policy, Claim, Billing, or Payment aggregates.

### Primary Resources

```text
report-definitions
report-runs
data-product-subscriptions
export-jobs
```

### Primary Commands

```text
RequestReportRun
CancelReportRun
SubscribeDataProduct
RequestExportJob
AcknowledgeExportDelivery
```

### Primary Queries

```text
GetReportDefinition
GetReportRun
ListReportRuns
GetExportJob
GetDataProductSubscription
```

---

## 50C. Regulatory Evidence APIs

Design-level catalogue for path prefix `/api/insurance-regulatory/v1` (topic family `insurance.regulatory`). Regulatory Evidence packages are distinct from file blobs and from metadata packages (ADR-032).

### Primary Resources

```text
regulatory-evidence-packages
regulatory-submissions
evidence-holds
jurisdiction-requirements
```

### Primary Commands

```text
CreateRegulatoryEvidencePackage
CompleteRegulatoryEvidencePackage
PrepareRegulatorySubmission
SendRegulatorySubmission
RecordRegulatoryAcceptance
RecordRegulatoryRejection
ApplyRegulatoryEvidenceHold
ReleaseRegulatoryEvidenceHold
```

### Primary Queries

```text
GetRegulatoryEvidencePackage
GetRegulatorySubmission
ListEvidenceHolds
GetJurisdictionRequirement
```

---

# Part VIII — Event Model

---

## 51. Domain Event Definition

A Domain Event is an immutable statement that a business fact occurred.

Examples:

```text
PolicyIssued
ClaimRegistered
PaymentConfirmed
CommissionAccrualCalculated
```

---

## 52. Event Naming

Event names:

- use past tense;
- describe one business fact;
- avoid technical implementation names;
- avoid generic names such as `EntityUpdated`;
- remain owned by one context;
- use explicit version.

---

## 53. Event Envelope

Representative envelope:

```json
{
  "eventId": "opaque-event-id",
  "eventType": "PolicyIssued",
  "eventVersion": 1,
  "eventNamespace": "insurance.policy",
  "tenantId": "opaque-tenant-id",
  "aggregateType": "Policy",
  "aggregateId": "opaque-policy-id",
  "aggregateVersion": 1,
  "occurredAt": "2026-07-29T00:00:00Z",
  "effectiveAt": "2026-09-01T00:00:00Z",
  "correlationId": "opaque-correlation-id",
  "causationId": "opaque-causation-id",
  "actor": {
    "actorType": "SERVICE",
    "actorId": "opaque-actor-id"
  },
  "data": {}
}
```

---

## 54. Envelope Fields

Required fields:

```text
eventId
eventType
eventVersion
eventNamespace
tenantId
aggregateType
aggregateId
occurredAt
correlationId
data
```

Optional fields:

```text
aggregateVersion
effectiveAt
causationId
actor
traceContext
jurisdiction
classification
```

---

## 55. Event Data Principle

Event data contains enough information for intended consumers to react safely.

It does not contain the entire aggregate by default.

---

## 56. Fact Event versus Notification Event

Fact events:

```text
PolicyIssued
PaymentConfirmed
ClaimClosed
```

Notification events may be derived by Notification Service.

Domain contexts should not publish channel-specific messages such as:

```text
SendEmailNow
```

unless the context is explicitly commanding Notification through an API or workflow Activity.

---

# Part IX — Topic and Key Conventions

---

## 57. Topic Naming

Recommended logical topic pattern:

```text
{environment}.insurance.{context}.events.v{major}
```

Examples:

```text
prod.insurance.policy.events.v1
prod.insurance.claims.events.v1
prod.insurance.payment.events.v1
```

The physical topic strategy may group related events where operationally justified.

---

## 58. Event Key

Use the aggregate identifier as the event key when ordering is required.

Examples:

- Policy events keyed by Policy ID;
- Claim events keyed by Claim ID;
- Payment events keyed by Payment ID;
- Billing events keyed by Billing Account ID;
- Party events keyed by Party ID.

---

## 59. Ordering

Ordering is guaranteed only within the chosen key and topic partition.

Consumers shall not assume global ordering across:

- different Policies;
- different Claims;
- different Payments;
- different contexts.

---

## 60. Cross-Context Ordering

Cross-context business sequences use:

- correlation IDs;
- source references;
- aggregate versions;
- explicit state queries;
- reconciliation.

They shall not rely on global event arrival order.

---

# Part X — Delivery Semantics

---

## 61. Delivery Model

The event bus is treated as at-least-once delivery.

Consumers must be idempotent.

---

## 62. Outbox

Each context writes:

- business state;
- transition;
- outbox record;

in one database transaction.

---

## 63. Publisher

The outbox publisher:

- reads pending records;
- publishes event;
- records success;
- retries transient failure;
- preserves event ID;
- exposes backlog metrics;
- avoids generating a new event ID during retry.

---

## 64. Consumer Failure

Consumer failure handling includes:

- bounded retry;
- dead-letter handling;
- operational alert;
- replay;
- idempotency;
- poison-message quarantine;
- support runbook.

---

## 65. Dead-Letter Handling

Dead-letter records shall preserve:

- original event;
- failure reason;
- consumer name;
- attempt count;
- first and last failure time;
- tenant;
- correlation;
- security classification.

---

# Part XI — Event Catalogue by Context

---

## 66. Product and Coverage Events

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
ProductMigrationApproved
```

---

## 67. Rating Events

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

## 68. Underwriting Events

```text
UnderwritingCaseCreated
UnderwritingCaseAssigned
UnderwritingReferralCreated
UnderwritingInformationRequested
UnderwritingDecisionRecorded
UnderwritingCaseEscalated
UnderwritingDecisionExpired
```

---

## 69. Proposal and Quote Events

```text
ProposalCreated
ProposalVersionCreated
ProposalValidated
ProposalValidationFailed
ProposalRatingRequested
ProposalRated
ProposalUnderwritingRequested
ProposalReferred
ProposalDeclined
QuoteCreated
QuoteOffered
QuoteSuperseded
QuoteExpired
QuoteWithdrawn
QuoteAccepted
ProposalConverted
```

**Ownership (ADR-030):** Proposal/Quote owns `QuoteAccepted` and `ProposalConverted` (and equivalent proposal-side conversion facts). Proposal must **not** emit `PolicyIssuanceRequested`, `PolicyIssued`, or `PolicyIssuanceRejected`.

---

## 70. Policy Events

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
```

**Ownership (ADR-030):** Policy Administration alone owns `PolicyIssuanceRequested`, `PolicyIssued`, and `PolicyIssuanceRejected`. Typical flow: Proposal emits conversion/acceptance facts → Policy starts issuance → Policy emits the three issuance lifecycle events.

---

## 71. Endorsement Events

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

## 72. Renewal Events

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

## 73. Cancellation and Reinstatement Events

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
ReinstatementRequested
ReinstatementValidated
ReinstatementBillingClearanceRequested
ReinstatementBillingCleared
ReinstatementUnderwritingRequested
ReinstatementApproved
ReinstatementApplicationRequested
ReinstatementCompleted
ReinstatementRejected
```

---

## 74. Claims Events

```text
FnolCreated
FnolSubmitted
FnolValidated
ClaimRegistered
ClaimTriaged
ClaimAssigned
ClaimExposureCreated
CoverageAssessmentRecorded
CoverageAssessmentRevised
ClaimReserveEstablished
ClaimReserveChanged
ClaimInvestigationCreated
ClaimInvestigationCompleted
ClaimFraudReferralCreated
ClaimServiceAssigned
ClaimPaymentAuthorized
ClaimPaymentRequested
ClaimPaymentConfirmed
ClaimPaymentFailed
ClaimSettlementRecorded
ClaimRecoveryCreated
ClaimRecoveryReceived
ClaimClosed
ClaimReopened
ClaimDenied
ClaimVoided
```

---

## 75. Billing Events

```text
BillingAccountCreated
BillingPlanAssigned
PolicyBillingObligationCreated
InvoiceCreated
InvoiceIssued
InvoicePartiallyPaid
InvoicePaid
InvoiceOverdue
BillingChargeCreated
BillingCreditCreated
BillingAdjustmentCreated
RefundObligationCreated
RefundObligationApproved
BillingAccountBecameDelinquent
BillingAccountReturnedCurrent
WriteOffApproved
```

---

## 76. Payment Events

```text
PaymentCreated
PaymentExecutionRequested
PaymentAuthorized
PaymentConfirmed
PaymentFailed
PaymentCancelled
PaymentAllocationCreated
PaymentAllocationReversed
PaymentReversed
RefundPaymentRequested
RefundPaymentConfirmed
RefundPaymentFailed
PaymentReconciliationCompleted
```

---

## 77. Collections Events

```text
DelinquencyDetected
CollectionCaseOpened
CollectionReminderSent
PromiseToPayRecorded
PromiseToPayBroken
CollectionCaseEscalated
NonPaymentCancellationRequested
CollectionCaseResolved
CollectionWriteOffRecommended
CollectionCaseClosed
```

---

## 78. Party and Intermediary Events

```text
PartyCreated
PartyUpdated
PartyStatusChanged
PartyRoleAdded
PartyRelationshipAdded
PartyConsentRecorded
PartyConsentWithdrawn
PartyDuplicateDetected
PartyMerged
IntermediaryCreated
IntermediaryActivated
IntermediarySuspended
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

## 79. Commission Events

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

## 80. Insurance Document Events

```text
InsuranceDocumentRequested
InsuranceDocumentGenerated
InsuranceDocumentGenerationFailed
InsuranceDocumentDeliveryRequested
InsuranceDocumentDelivered
InsuranceDocumentDeliveryFailed
InsuranceDocumentSigned
InsuranceDocumentArchived
```

---

## 81. Regulatory Evidence Events

```text
RegulatoryEvidencePackageCreated
RegulatoryEvidencePackageCompleted
RegulatorySubmissionPrepared
RegulatorySubmissionSent
RegulatorySubmissionAccepted
RegulatorySubmissionRejected
RegulatoryEvidenceHoldApplied
```

---

# Part XII — Commands and Events

---

## 82. Commands Are Requests

Commands express intent.

Examples:

```text
IssuePolicy
SetClaimReserve
ExecutePayment
ApproveCommissionSettlement
```

They may succeed or fail.

---

## 83. Events Are Facts

Events describe successful or authoritative business outcomes.

Examples:

```text
PolicyIssued
ClaimReserveChanged
PaymentConfirmed
CommissionSettlementApproved
```

---

## 84. No Event-as-Command by Default

A context shall not assume that consuming an event is equivalent to accepting a command unless the contract explicitly defines that pattern.

Example:

- `PolicyIssued` may trigger Billing intake.
- Billing still applies idempotency, validation, and ownership rules.
- the event does not bypass Billing invariants.

---

## 85. Event-Driven Commands

When an event triggers an owned action, the consumer should create an internal command with:

- source event ID;
- source aggregate;
- correlation;
- idempotency key;
- business validation.

---

# Part XIII — Versioning and Compatibility

---

## 86. API Versioning

Major API version appears in the path:

```text
/v1
```

A new major version is required for incompatible contract changes.

---

## 87. Additive API Changes

Usually compatible:

- optional response fields;
- optional request fields with safe defaults;
- new endpoints;
- new enum values when clients handle unknown values;
- expanded error details.

---

## 88. Breaking API Changes

Breaking examples:

- required new request field;
- changed field meaning;
- removed field;
- changed identifier semantics;
- changed currency behavior;
- changed authorization assumptions;
- changed success-state meaning.

---

## 89. Event Versioning

Each event includes `eventVersion`.

Breaking event changes create a new version.

---

## 90. Additive Event Changes

Additive fields are allowed when:

- optional;
- consumers ignore unknown fields;
- meaning remains stable;
- classification does not become more sensitive without review.

---

## 91. Event Name Stability

Do not reuse one event name for a different business meaning.

Do not change ownership without migration.

---

## 92. Enum Evolution

Consumers shall:

- handle unknown enum values;
- avoid exhaustive failure unless safety requires it;
- log and monitor unknown values;
- support deprecation policy.

---

## 93. Compatibility Window

Every contract defines:

- supported versions;
- deprecation date;
- migration guidance;
- consumer inventory;
- support owner.

---

# Part XIV — Sensitive Data and Security

---

## 94. Data Minimization

API and event payloads include only data required for the operation.

---

## 95. Event Classification

Events may be classified:

```text
INTERNAL
CONFIDENTIAL
RESTRICTED
HIGHLY_RESTRICTED
```

---

## 96. Prohibited Event Data

Do not publish unrestricted:

- raw government identifiers;
- payment credentials;
- bank-account details;
- medical records;
- fraud investigation notes;
- legal advice;
- full application data;
- full Policy Snapshots;
- package bytes;
- connector secrets;
- digital-signature secrets.

---

## 97. API Field Security

Field-level filtering may depend on:

- role;
- object relationship;
- purpose;
- tenant;
- support session;
- data classification;
- jurisdiction.

---

## 98. Event Authorization

Events are not authorization tokens.

Consumers authenticate independently and operate within service permissions.

---

## 99. Support Access

Support APIs require:

- support session;
- reason;
- tenant scope;
- expiry;
- masking;
- audit;
- read-only default.

---

# Part XV — OpenAPI and Documentation

---

## 100. OpenAPI Requirement

Every REST API shall publish OpenAPI documentation.

---

## 101. Required OpenAPI Content

Include:

- endpoint summary;
- business purpose;
- authentication;
- permissions;
- tenant behavior;
- headers;
- request schema;
- response schema;
- errors;
- idempotency;
- concurrency;
- examples;
- deprecation;
- data classification.

---

## 102. UI Team Support

OpenAPI supports:

- generated clients;
- mock servers;
- contract validation;
- test fixtures;
- UI development before backend completion;
- standardized error handling.

---

## 103. API Documentation Environments

Recommended documentation stages:

```text
LOCAL
DEVELOPMENT
INTEGRATION
TEST
PRODUCTION_READ_ONLY
```

Production documentation exposure follows security policy.

---

## 104. Event Documentation

Each event document includes:

- owner;
- business meaning;
- trigger;
- payload;
- classification;
- topic;
- key;
- ordering;
- consumers;
- compatibility;
- sample;
- support contact;
- retention category.

---

# Part XVI — Consumer Catalogue

---

## 105. Consumer Registry

Maintain a registry:

```text
consumerName
team
contractType
contractName
version
environment
purpose
criticality
owner
migrationStatus
```

---

## 106. Event Consumer Examples

| Event | Primary Consumers |
|---|---|
| ProductVersionPublished | Metadata Runtime, Reporting |
| QuoteAccepted | Policy Administration, Reporting |
| PolicyIssued | Billing, Commission, Documents, Reporting |
| PolicyCancelled | Billing, Commission, Documents, Reporting |
| ClaimRegistered | Documents, Reporting, Integration |
| ClaimPaymentAuthorized | Payment |
| PaymentConfirmed | Billing, Claims, Commission, Reporting |
| InvoiceOverdue | Collections, Notification |
| CommissionStatementIssued | Documents, Notification |
| PartyMerged | Search, Reporting, affected read models |

---

## 107. Critical Consumers

Critical consumers require:

- high availability;
- replay support;
- reconciliation;
- alerting;
- runbook;
- recovery objective;
- owner.

Examples:

- Billing consumer of PolicyIssued;
- Payment consumer of Claim Payment request;
- Policy consumer of accepted Renewal;
- Commission consumer of Policy transaction events.

---

# Part XVII — Replay and Recovery

---

## 108. Replay Principle

Replay shall not duplicate side effects.

---

## 109. Replay Modes

Possible modes:

- single event;
- aggregate range;
- time range;
- tenant;
- topic partition;
- consumer-specific recovery.

---

## 110. Replay Controls

Replay requires:

- permission;
- reason;
- consumer isolation;
- dry run where possible;
- idempotency validation;
- monitoring;
- audit;
- stop condition.

---

## 111. Rebuild versus Reprocess

Read models may rebuild from events.

Transactional contexts shall not normally rebuild authoritative state solely from integration events unless designed as an event-sourced context and separately approved.

---

## 112. Reconciliation

Reconciliation confirms that intended cross-context outcomes occurred.

Examples:

- PolicyIssued has Billing Obligation;
- Claim Payment Authorization has Payment result;
- Refund Obligation has Refund Payment;
- Commission Settlement has Payment result;
- Party merge propagated to search projection.

---

# Part XVIII — Contract Testing

---

## 113. Provider Tests

Each provider tests:

- schema;
- business validation;
- errors;
- idempotency;
- tenant enforcement;
- authorization;
- concurrency;
- event publication;
- backward compatibility.

---

## 114. Consumer Contract Tests

Consumers test against:

- OpenAPI;
- event schema;
- examples;
- error contracts;
- version compatibility;
- unknown fields;
- unknown enum values.

---

## 115. Integration Contract Tests

Priority pairs:

- Proposal to Rating;
- Proposal to Underwriting;
- Proposal to Policy;
- Policy to Billing;
- Policy to Claims;
- Endorsement to Policy;
- Renewal to Policy;
- Cancellation to Policy;
- Claims to Payment;
- Billing to Payment;
- Collections to Cancellation;
- Policy and Payment to Commission;
- Party authority to broker channels.

---

## 116. Event Compatibility Tests

Automated checks verify:

- required fields remain;
- field meaning unchanged;
- type compatibility;
- optional additions;
- enum policy;
- classification;
- topic and key consistency.

---

## 117. Architecture Fitness Functions

Automated controls should verify:

1. Every API belongs to one context.
2. Every event belongs to one context.
3. Command endpoints use explicit command names.
4. Core aggregate updates do not use generic patch.
5. Every state-changing command supports idempotency where retry is possible.
6. Every mutable aggregate supports concurrency control.
7. Every event has tenant, event ID, type, version, aggregate ID, and correlation.
8. Events use past-tense business names.
9. events do not contain secrets or prohibited sensitive data.
10. outbox and business state commit atomically.
11. consumers are idempotent.
12. external provider DTOs are not public domain contracts.
13. OpenAPI exists for every REST API.
14. error responses use standard categories.
15. API clients cannot supply trusted actor identity.
16. events are not used as authorization.
17. topic key matches aggregate ordering need.
18. breaking changes create a new major version.
19. contract examples pass schema validation.
20. direct cross-context database access is prohibited.

---

# Part XIX — First-Release Contract Catalogue

---

## 118. Phase 1 Product Contracts

Required:

- Create Product Version;
- Validate Product Version;
- Publish Product Version;
- Get Product Version;
- ProductVersionPublished.

---

## 119. Phase 1 Proposal Contracts

Required for the canonical first vertical (ADR-031) — Proposal/Quote path:

- Create Proposal;
- Save Draft;
- Validate Proposal;
- Request Rating;
- Request Underwriting;
- Generate Quote;
- Accept Quote;
- QuoteAccepted;
- ProposalConverted.

Production Policy issuance commands/events are **not** Proposal-owned (ADR-030) and are gated outside the first vertical (ADR-031).

---

## 120. Phase 1 Policy Contracts

Required when Policy issuance workstream is unblocked after freeze sign-off and Priority gates (not first-vertical M1 success criteria per ADR-031):

- Issue Policy;
- Get Policy;
- Get Policy Version at Time;
- Get Coverage at Time;
- PolicyIssuanceRequested;
- PolicyIssued;
- PolicyIssuanceRejected.

---

## 121. Phase 1 Billing Contracts

Required:

- Create Policy Billing Obligation;
- Get Billing Account;
- Get Invoice;
- PolicyBillingObligationCreated;
- InvoiceIssued.

---

## 122. Phase 1 Payment Contracts

Required:

- Create Payment;
- Execute Payment;
- Allocate Payment;
- Get Payment;
- PaymentConfirmed;
- PaymentFailed;
- PaymentAllocationCreated.

---

## 123. Phase 1 Claims Contracts

Required:

- Submit FNOL;
- Register Claim;
- Add Exposure;
- Assess Coverage;
- Set Reserve;
- Authorize Payment;
- Close Claim;
- ClaimRegistered;
- CoverageAssessmentRecorded;
- ClaimReserveChanged;
- ClaimPaymentAuthorized;
- ClaimClosed.

---

## 124. Phase 1 Party and Commission Contracts

Required:

- Create Party;
- Create Intermediary;
- Approve Appointment;
- Grant Authority;
- Evaluate Authority;
- Create Commission Agreement;
- Calculate Commission Accrual;
- Generate Statement;
- Create Settlement;
- PartyCreated;
- AppointmentApproved;
- AuthorityGranted;
- CommissionAccrualCalculated;
- CommissionStatementIssued.

---

# Part XX — Governance

---

## 125. Contract Review

A new or changed contract requires review by:

- owning Domain Architect;
- API or Event Architect;
- Security Architect;
- Data Architect;
- affected consumers;
- QA owner;
- Operations owner.

---

## 126. Contract Admission Checklist

Every contract defines:

- owner;
- purpose;
- classification;
- tenant behavior;
- authorization;
- idempotency;
- concurrency;
- request schema;
- response schema;
- errors;
- event behavior;
- observability;
- compatibility;
- tests;
- deprecation;
- consumer list.

---

## 127. Deprecation

Deprecation requires:

- announcement;
- consumer inventory;
- migration guide;
- replacement contract;
- target date;
- telemetry;
- support owner;
- final removal approval.

---

## 128. Contract Catalogue Repository

Recommended repository structure:

```text
contracts/
  openapi/
    insurance-product/
    insurance-rating/
    insurance-underwriting/
    insurance-proposal/
    insurance-policy/
    insurance-claims/
    insurance-billing/
    insurance-payment/
    insurance-party/
    insurance-commission/
  events/
    insurance-product/
    insurance-policy/
    insurance-claims/
    insurance-payment/
  examples/
  compatibility/
  consumer-registry/
```

---

# Part XXI — Observability

---

## 129. API Metrics

Recommended metrics:

```text
insurance_api_requests_total
insurance_api_request_duration_seconds
insurance_api_errors_total
insurance_api_idempotency_replays_total
insurance_api_concurrency_conflicts_total
insurance_api_authorization_denials_total
insurance_api_rate_limit_total
```

---

## 130. Event Metrics

Recommended metrics:

```text
insurance_events_published_total
insurance_event_publish_failures_total
insurance_event_outbox_backlog
insurance_event_consumer_failures_total
insurance_event_consumer_lag
insurance_event_dead_letter_total
insurance_event_replay_total
insurance_event_duplicate_total
```

---

## 131. Dashboards

Recommended dashboards:

- API Availability;
- API Error and Latency;
- Idempotency and Conflict;
- Event Publication;
- Consumer Lag;
- Dead-Letter Queue;
- Contract Version Adoption;
- Deprecated Contract Usage;
- Tenant Impact;
- Security Denials.

---

## 132. Alerts

Alert on:

- critical API availability loss;
- error-rate spike;
- idempotency conflict anomaly;
- outbox backlog;
- consumer lag;
- dead-letter growth;
- unsupported event version;
- contract-schema failure;
- deprecated API usage beyond deadline;
- sensitive-data leakage detection.

---

# Part XXII — Risks and Trade-Offs

---

## 133. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-AEC-001 | Generic update endpoints hide business intent | Weak audit and invariants | named commands |
| INS-AEC-002 | Events contain full aggregates | privacy and coupling | minimized fact payloads |
| INS-AEC-003 | Event retries duplicate side effects | financial or contract duplication | idempotent consumers |
| INS-AEC-004 | Breaking changes are made silently | consumer failure | compatibility governance |
| INS-AEC-005 | Vendor schemas become domain contracts | lock-in | Integration Hub translation |
| INS-AEC-006 | UI calls undocumented endpoints | implementation drift | mandatory OpenAPI |
| INS-AEC-007 | Global event ordering is assumed | inconsistent state | aggregate-key ordering |
| INS-AEC-008 | Events are used as authorization | security failure | independent authorization |
| INS-AEC-009 | Error responses expose sensitive detail | security breach | standard safe errors |
| INS-AEC-010 | Idempotency is implemented inconsistently | duplicate business actions | shared policy and tests |
| INS-AEC-011 | Deprecated contracts remain indefinitely | support cost | telemetry and removal governance |
| INS-AEC-012 | Catalogue becomes documentation-only | architecture drift | automated fitness functions |

---

## 134. Trade-Offs

### 134.1 Explicit Commands versus Generic APIs

Explicit commands increase endpoint count.

They preserve business meaning, authorization, audit, and events.

### 134.2 Small Events versus Consumer Convenience

Small events reduce coupling and privacy risk.

Consumers may need authoritative API queries for more detail.

### 134.3 Compatibility versus Rapid Change

Compatibility slows some changes.

It protects UI teams, services, partners, and operations.

### 134.4 One Topic per Context versus Operational Simplicity

Context topics improve ownership and access control.

Physical topic consolidation may be justified where scale is low, provided logical namespaces remain stable.

### 134.5 Synchronous APIs versus Eventual Processing

Synchronous APIs provide immediate validation.

Events support decoupling and resilience.

The architecture uses both according to business need.

---

# Part XXIII — Confirmed Decisions

---

## 135. Architecture Decisions

This document confirms:

1. Every API and event belongs to one bounded context.
2. REST and OpenAPI are the standard synchronous contract model.
3. state-changing behavior uses explicit domain commands.
4. generic patch is not the default for core aggregates.
5. tenant, actor, correlation, and authorization are validated server-side.
6. retryable state-changing commands use idempotency keys.
7. mutable aggregates use optimistic concurrency.
8. errors use a standard safe structure.
9. domain events are immutable past-tense facts.
10. event delivery is treated as at least once.
11. consumers are idempotent.
12. outbox and business state commit atomically.
13. event ordering is scoped to aggregate keys where required.
14. external provider payloads remain behind Integration Hub.
15. events do not contain prohibited sensitive data.
16. major incompatible changes create new contract versions.
17. every API has OpenAPI documentation.
18. every event has schema, owner, classification, consumers, and compatibility policy.
19. consumer registry and deprecation telemetry are mandatory.
20. the next document is the Insurance Integration Map.

---

# Part XXIV — Review and Approval

---

## 136. Review Questions

1. Are API ownership boundaries clear?
2. Are endpoint conventions consistent?
3. Are commands and queries separated appropriately?
4. Are tenant, actor, idempotency, and concurrency rules sufficient?
5. Is the error model complete?
6. Is the event envelope sufficient?
7. Are topic and key conventions appropriate?
8. Is at-least-once delivery handled correctly?
9. Are event names factual and context-owned?
10. Are compatibility and versioning rules sufficient?
11. Are sensitive-data restrictions strong enough?
12. Is OpenAPI documentation complete enough for UI teams?
13. Is consumer and replay governance adequate?
14. Are the first-release contracts appropriately scoped?
15. Are architecture fitness functions enforceable?

---

## 137. Approval Criteria

This document may move from `Draft` to `Review` when:

- ownership;
- REST conventions;
- commands;
- queries;
- headers;
- responses;
- errors;
- idempotency;
- API catalogue;
- event model;
- topic conventions;
- delivery semantics;
- event catalogue;
- command-event distinction;
- versioning;
- security;
- OpenAPI;
- consumers;
- replay;
- testing;
- first-release catalogue;
- governance;
- observability;
- risks;

are accepted.

This document may move from `Review` to `Approved` when:

- Insurance API Architect approves;
- Insurance Event Architect approves;
- Insurance Domain Architect approves;
- all bounded-context architects approve their catalogued contracts;
- Integration Hub Architect approves;
- Security Architect approves;
- Data Architect approves;
- Workflow Architect approves;
- Platform API Owner approves;
- Kafka Platform Owner approves;
- Quality Architect approves;
- Operations Architect approves;
- UI Platform Lead approves;
- Program Delivery Lead approves.

---

## 138. References

### 138.1 Repository References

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
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 138.2 External Reference Areas

- REST API design;
- OpenAPI;
- domain event design;
- event versioning;
- transactional outbox;
- idempotency;
- optimistic concurrency;
- consumer-driven contract testing;
- event replay;
- distributed-system reconciliation.
