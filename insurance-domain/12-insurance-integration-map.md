# Insurance Integration Map
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-INT-012  
Owner: Insurance Integration Architecture Lead  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the Insurance Integration Map for the Metadata-Driven Enterprise Digital Platform.

It describes how Insurance Domain capabilities interact with:

- external insurers;
- brokers and partner portals;
- payment providers;
- banks;
- accounting and enterprise resource planning systems;
- identity and verification providers;
- vehicle and property data providers;
- sanctions and compliance providers;
- claims service providers;
- repair networks;
- medical providers;
- legal providers;
- document-signature providers;
- notification providers;
- government and regulatory systems;
- data warehouses;
- legacy policy, claims, billing, and commission systems.

The architecture establishes Integration Hub as the sole owner of:

- external connector configuration;
- credentials and secrets;
- provider-specific protocols;
- provider-specific payloads;
- canonical-to-external mappings;
- retries;
- circuit breaking;
- rate limiting;
- request signing;
- callbacks;
- provider reconciliation;
- connector observability;
- integration versioning;
- external error normalization.

Insurance bounded contexts own:

- business intent;
- business validation;
- business state;
- domain commands;
- domain events;
- evidence requirements;
- approval and authority;
- interpretation of normalized results.

The architecture shall prevent common implementation failures such as:

- domain services calling external providers directly;
- provider-specific data models entering domain aggregates;
- connectors changing Policy, Claim, Billing, or Payment state directly;
- credentials stored in insurance databases;
- provider outages becoming domain-wide outages;
- callbacks bypassing idempotency and authorization;
- external status values being treated as canonical lifecycle states;
- retry storms;
- unbounded synchronization jobs;
- hidden point-to-point integrations;
- partner-specific code forks;
- external data overwriting applicant or policy evidence without reconciliation;
- integration errors being exposed as raw provider responses;
- regulatory submissions being sent without preserved evidence;
- duplicate payment, document, repair, or partner actions;
- Integration Hub becoming the owner of insurance business truth.

This document defines:

- integration principles;
- Integration Hub boundaries;
- canonical integration operations;
- connector categories;
- partner and provider map;
- inbound and outbound flows;
- synchronous and asynchronous patterns;
- callback handling;
- external event ingestion;
- canonical mapping;
- anti-corruption layers;
- security and secret handling;
- tenant and jurisdiction behavior;
- resilience and retry;
- rate limits and backpressure;
- reconciliation;
- observability;
- operations;
- testing;
- migration and coexistence;
- first motor-insurance integration slice;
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
- `insurance-domain/10-party-broker-and-commission.md`
- `insurance-domain/11-insurance-api-and-event-catalogue.md`

It precedes:

1. `insurance-domain/13-regulatory-security-and-audit.md`
2. `insurance-domain/14-insurance-data-and-reporting.md`
3. `insurance-domain/15-insurance-test-strategy.md`
4. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on shared platform architecture for:

- Integration Hub;
- API gateway;
- Identity;
- Tenant Management;
- Metadata Runtime;
- Mapping Runtime;
- Workflow Runtime;
- Audit;
- File Storage;
- Notification Service;
- Document Service;
- Kafka;
- Redis;
- PostgreSQL;
- OpenTelemetry;
- secrets management;
- network security;
- service mesh or internal transport standards where applicable;
- deployment and operations standards.

---

## 3. Audience

Primary readers include:

- Insurance Integration Architects;
- Integration Hub teams;
- domain architects;
- backend engineers;
- partner integration teams;
- payment teams;
- claims integration teams;
- broker-channel teams;
- regulatory reporting teams;
- security architects;
- data architects;
- platform engineers;
- QA engineers;
- operations engineers;
- vendor-management teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- external-system interaction map;
- canonical integration operations;
- connector ownership;
- provider mappings;
- inbound callbacks;
- partner APIs;
- external event ingestion;
- payment-provider integration;
- bank and accounting integration;
- claims service providers;
- vehicle and property data;
- identity and compliance providers;
- document and signature providers;
- notification providers;
- regulatory submissions;
- legacy-system coexistence;
- retries;
- rate limiting;
- backpressure;
- reconciliation;
- observability;
- testing;
- migration;
- first motor-insurance integration slice.

### 4.2 Out of Scope

- final vendor selection;
- final provider credentials;
- final network addresses;
- final contractual service levels;
- final partner commercial terms;
- final jurisdiction-specific regulatory payloads;
- final external accounting chart of accounts;
- final production throughput values;
- final firewall rules;
- final user-interface design;
- detailed external provider schemas.

---

## 5. Architectural Objectives

The integration architecture shall:

1. Keep external provider concerns outside domain services.
2. Use canonical insurance operations rather than provider-specific calls.
3. Preserve domain ownership of business state.
4. Support multiple providers per capability.
5. Support tenant-specific provider selection without code forks.
6. Support jurisdiction-specific mappings and controls.
7. Normalize external errors.
8. Protect credentials and secrets.
9. support idempotent outbound and inbound operations.
10. support provider callbacks safely.
11. support retries without duplicate side effects.
12. support circuit breaking, timeout, and backpressure.
13. preserve integration evidence and correlation.
14. support reconciliation for financially or legally significant operations.
15. support migration from legacy point-to-point integrations.
16. support test doubles and provider simulators.
17. support operational observability by tenant, connector, and provider.
18. support gradual rollout and failover where appropriate.
19. avoid turning Integration Hub into the insurance system of record.
20. support phased motor-insurance implementation.

---

# Part I — Integration Principles

---

## 6. Domain Ownership Principle

Domain services own business decisions and state.

Integration Hub owns external communication.

Example:

- Claims decides that a repair assessment is required.
- Integration Hub sends the request to the selected repair network.
- the external provider returns an assessment result.
- Integration Hub normalizes the result.
- Claims decides how that result affects the Claim.

---

## 7. Canonical Operation Principle

Domain services invoke canonical operations such as:

```text
VerifyVehicle
ValidateAddress
RetrieveClaimsHistory
AuthorizePayment
CapturePayment
AssignRepairAssessment
GenerateDigitalSignatureRequest
SubmitRegulatoryReport
```

They shall not invoke provider-specific operations such as:

```text
VendorXLookupModelCode
ProviderYCreateCase
BankZPaymentTypeSeven
```

---

## 8. Anti-Corruption Layer

Integration Hub acts as an anti-corruption layer between:

- canonical insurance meaning;
- external provider meaning;
- legacy-system meaning;
- partner-specific meaning.

It prevents foreign lifecycle models and field semantics from entering domain aggregates.

---

## 9. Evidence Principle

Every material integration preserves:

- canonical request reference;
- connector ID;
- connector version;
- provider;
- mapping version;
- request hash;
- response hash;
- external reference;
- timestamp;
- status;
- correlation;
- retry history;
- normalized error;
- raw evidence reference where retention is permitted.

---

## 10. No Direct External Calls

Insurance domain modules shall not:

- store external credentials;
- create provider SDK clients;
- call external endpoints directly;
- parse provider-specific payloads;
- expose provider-specific errors to business APIs;
- implement provider callback endpoints.

---

## 11. Explicit Failure Semantics

Every canonical integration operation defines:

- timeout;
- retryability;
- idempotency;
- expected provider errors;
- permanent failure;
- partial success;
- reconciliation need;
- fallback policy;
- manual review path.

---

# Part II — Integration Hub Boundary

---

## 12. Integration Hub Responsibilities

Integration Hub owns:

- Connector Definition;
- Connector Instance;
- Provider Selection;
- External Endpoint;
- Secret Reference;
- Authentication Method;
- Request Mapping;
- Response Mapping;
- Error Mapping;
- Callback Mapping;
- Retry Policy;
- Timeout Policy;
- Rate-Limit Policy;
- Circuit-Breaker Policy;
- Reconciliation Adapter;
- Connector Health;
- Connector Audit;
- Integration Evidence.

---

## 13. Responsibilities Not Owned

Integration Hub does not own:

- Policy;
- Claim;
- Proposal;
- Quote;
- Billing Account;
- Invoice;
- Payment business state;
- Commission Accrual;
- Underwriting Decision;
- Product Definition;
- Party master;
- regulatory business approval.

---

## 14. System-of-Record Matrix

| Fact | Owner |
|---|---|
| Connector configuration | Integration Hub |
| Provider credentials | Secrets platform through Integration Hub |
| Canonical request | Calling domain context |
| Provider request evidence | Integration Hub |
| Provider response evidence | Integration Hub |
| Business interpretation | Calling domain context |
| Payment status | Payment |
| Claim service assignment status | Claims |
| Regulatory submission lifecycle | Regulatory Evidence |
| Partner servicing relationship | Party and Intermediary |
| Legacy migration authority | owning domain and migration governance |

---

## 15. Integration Hub Structure

```mermaid
flowchart TB
    Domain["Insurance Domain Services"]
    Canonical["Canonical Integration Operations"]
    Router["Provider and Connector Router"]
    Mapping["Mapping and Transformation"]
    Policy["Resilience and Security Policies"]
    Connectors["Connector Adapters"]
    Providers["External Providers and Legacy Systems"]

    Domain --> Canonical
    Canonical --> Router
    Router --> Mapping
    Router --> Policy
    Mapping --> Connectors
    Policy --> Connectors
    Connectors --> Providers
```

---

# Part III — Connector Model

---

## 16. Connector Definition

Canonical fields:

```text
connectorDefinitionId
capability
providerType
operationCatalogue
supportedAuthenticationMethods
supportedCallbackTypes
requiredProviderConfiguration
mappingRequirements
version
status
```

---

## 17. Connector Instance

Canonical fields:

```text
connectorInstanceId
tenantId
connectorDefinitionId
providerCode
environment
jurisdictionScope
productScope
channelScope
secretReferences
endpointConfiguration
policyConfiguration
status
effectiveInterval
```

---

## 18. Connector Status

Recommended statuses:

```text
DRAFT
VALIDATED
ACTIVE
DEGRADED
SUSPENDED
RETIRED
```

---

## 19. Connector Versioning

A new Connector version is required when:

- provider API changes incompatibly;
- authentication changes;
- mapping changes materially;
- callback contract changes;
- error semantics change;
- security policy changes;
- evidence requirements change.

---

## 20. Provider Routing

Provider routing may depend on:

- tenant;
- jurisdiction;
- product;
- channel;
- operation;
- currency;
- claim type;
- payment method;
- availability;
- cost;
- risk tier;
- data residency;
- fallback policy.

Routing is governed metadata, not hard-coded branching.

---

# Part IV — Canonical Integration Operation Model

---

## 21. Canonical Operation

Canonical fields:

```text
operationName
operationVersion
businessPurpose
requestSchema
responseSchema
errorCatalogue
idempotencyPolicy
timeoutPolicy
retryPolicy
classification
evidencePolicy
```

---

## 22. Canonical Request Envelope

Representative structure:

```json
{
  "operationId": "opaque-operation-id",
  "operationName": "VerifyVehicle",
  "operationVersion": 1,
  "tenantId": "opaque-tenant-id",
  "correlationId": "opaque-correlation-id",
  "idempotencyKey": "opaque-idempotency-key",
  "effectiveAt": "2026-07-29T00:00:00Z",
  "context": {
    "productId": "opaque-product-id",
    "jurisdiction": "CA-BC",
    "channel": "BROKER"
  },
  "data": {}
}
```

---

## 23. Canonical Response Envelope

Representative structure:

```json
{
  "operationId": "opaque-operation-id",
  "status": "COMPLETED",
  "providerReference": "opaque-provider-reference",
  "connectorInstanceId": "opaque-connector-instance-id",
  "mappingVersion": 1,
  "data": {},
  "warnings": [],
  "evidenceReference": "opaque-evidence-reference",
  "completedAt": "2026-07-29T00:00:01Z"
}
```

---

## 24. Canonical Status

Recommended **simplified** consumer-facing values (projection layer):

```text
ACCEPTED
IN_PROGRESS
COMPLETED
COMPLETED_WITH_WARNINGS
FAILED_RETRYABLE
FAILED_PERMANENT
CANCELLED
UNKNOWN
```

These are integration-operation status *projections* for insurance consumers and UI.

Hub SoR (`integration-hub/03` / `10`, ADR-008) uses a richer lifecycle including `CREATED`, `VALIDATING`, `QUEUED`, routing/submission/callback states, and terminal outcomes. Map Hub → simplified statuses explicitly (for example `CREATED`/`VALIDATING` → `ACCEPTED` projection). Do not treat simplified statuses as a parallel Hub truth, and do not replace business aggregate statuses.

---

## 25. Canonical Error

Fields:

```text
errorCode
errorCategory
message
retryable
providerCode
providerMessageReference
details
```

Provider raw messages are not exposed by default.

---

# Part V — Integration Categories

---

## 26. Distribution and Partner Integrations

Includes:

- broker portals;
- agency platforms;
- comparison sites;
- affinity partners;
- aggregators;
- managing general agents;
- delegated authority partners;
- partner policy administration systems.

---

## 27. Identity and Compliance Integrations

Includes:

- identity verification;
- address verification;
- sanctions screening;
- watch-list screening;
- company registry;
- driver-license validation;
- consent verification;
- document verification.

---

## 28. Risk Data Integrations

Includes:

- vehicle data;
- property data;
- geocoding;
- claims history;
- prior insurance;
- weather;
- catastrophe zones;
- credit-related data where lawful;
- telematics;
- inspection providers.

---

## 29. Payment and Financial Integrations

Includes:

- card processors;
- bank-transfer providers;
- direct-debit providers;
- digital wallets;
- banking settlement files;
- accounting systems;
- enterprise resource planning systems;
- tax providers;
- commission-payment channels.

---

## 30. Claims Service Integrations

Includes:

- towing;
- roadside assistance;
- repair networks;
- appraisers;
- adjusters;
- medical providers;
- legal providers;
- salvage providers;
- rental vehicles;
- accommodation;
- fraud data providers.

---

## 31. Document and Communication Integrations

Includes:

- digital signature;
- email;
- SMS;
- postal mail;
- document archive;
- document verification;
- secure customer messaging.

---

## 32. Regulatory Integrations

Includes:

- regulatory submissions;
- statutory reporting;
- government insurance databases;
- motor insurance registries;
- tax authorities;
- data-retention or legal-hold systems.

---

## 33. Legacy Integrations

Includes:

- legacy Product systems;
- legacy Policy Administration;
- legacy Claims;
- legacy Billing;
- legacy Commission;
- customer-master systems;
- reporting warehouses;
- file-based batch interfaces.

---

# Part VI — Distribution and Partner Integration Map

---

## 34. Broker Portal Integration

Broker portals may use:

- Party and Intermediary APIs;
- authority queries;
- Proposal and Quote APIs;
- Policy APIs;
- limited Claims APIs;
- Commission APIs.

Broker portals shall not receive broad internal-domain access.

---

## 35. Partner Submission

Canonical operations:

```text
SubmitPartnerProposal
RetrievePartnerQuote
AcceptPartnerQuote
RequestPartnerPolicyIssuance
SubmitPartnerFnol
RetrievePartnerPolicySummary
```

---

## 36. Partner Identity

Partner requests require:

- authenticated partner identity;
- tenant;
- intermediary;
- Appointment;
- Authority;
- channel;
- correlation;
- partner request ID;
- idempotency.

---

## 37. Partner Payload Mapping

Partner-specific forms map into canonical:

- Party references;
- applicant data;
- insured objects;
- coverage selections;
- declarations;
- requested effective date;
- channel metadata.

The original payload may be retained as integration evidence.

---

## 38. Partner Status Mapping

Partner statuses such as:

```text
SUBMITTED
PENDING
BOUND
DECLINED
```

shall map to domain-specific states.

The partner status model shall not replace Proposal, Quote, Underwriting, or Policy states.

---

# Part VII — Identity and Compliance Map

---

## 39. Identity Verification

Canonical operation:

```text
VerifyIdentity
```

Request may include:

- Party reference;
- verification purpose;
- permitted identifiers;
- document references;
- jurisdiction;
- consent reference.

Response may include:

- verified;
- partially verified;
- failed;
- manual review;
- confidence;
- reason codes;
- evidence reference.

---

## 40. Address Verification

Canonical operation:

```text
ValidateAddress
```

The result may provide:

- normalized address;
- deliverability;
- geocode;
- confidence;
- discrepancy;
- jurisdiction classification.

The domain decides whether to accept or review the result.

---

## 41. Sanctions Screening

Canonical operation:

```text
ScreenParty
```

Detailed provider result is restricted.

Domain services receive only authorized normalized outcomes.

---

## 42. Company Registry

Canonical operation:

```text
VerifyOrganization
```

May return:

- registration status;
- legal name;
- registration reference;
- registered address;
- status date;
- evidence.

---

## 43. Consent and Legal Basis

Integration calls using personal data require:

- purpose;
- legal basis or consent;
- Party reference;
- jurisdiction;
- data minimization;
- retention policy;
- evidence.

---

# Part VIII — Risk Data Map

---

## 44. Vehicle Verification

Canonical operation:

```text
VerifyVehicle
```

Request may include:

- vehicle identification number;
- registration reference;
- make;
- model;
- model year;
- jurisdiction.

Response may include:

- normalized vehicle identity;
- technical attributes;
- registration status;
- theft indicator;
- value reference;
- confidence;
- discrepancy;
- evidence.

---

## 45. Claims History

Canonical operation:

```text
RetrieveClaimsHistory
```

Request includes:

- Party or object reference;
- permitted identifiers;
- lookback period;
- jurisdiction;
- purpose;
- consent or legal basis.

---

## 46. Prior Insurance Verification

Canonical operation:

```text
VerifyPriorInsurance
```

Response may include:

- coverage period;
- policy status;
- lapse indicators;
- insurer reference;
- evidence;
- confidence.

---

## 47. Property Data

Canonical operation:

```text
RetrievePropertyRiskData
```

Potential outputs:

- construction;
- age;
- occupancy;
- area;
- hazard;
- geocode;
- catastrophe zone;
- rebuilding-cost reference.

---

## 48. Data Conflict

External data never silently overwrites:

- applicant declarations;
- Proposal Version;
- Policy Snapshot;
- Claim evidence.

Conflicts produce:

- discrepancy;
- source evidence;
- resolution requirement;
- potential Underwriting referral.

---

# Part IX — Payment and Financial Integration Map

---

## 49. Payment Operations

Canonical operations:

```text
AuthorizePayment
CapturePayment
QueryPaymentStatus
CancelPayment
ReversePayment
ExecuteRefund
RetrieveSettlementReport
ValidatePaymentMethod
```

---

## 50. Payment Provider Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Payment Context
    participant Hub as Integration Hub
    participant Provider as Payment Provider
    participant Recon as Reconciliation

    Domain->>Hub: Execute canonical payment operation
    Hub->>Hub: Resolve connector and map request
    Hub->>Provider: Provider-specific request
    Provider-->>Hub: Provider response or callback
    Hub-->>Domain: Normalized result
    Provider-->>Hub: Settlement report
    Hub-->>Recon: Normalized settlement evidence
```

---

## 51. Payment Idempotency

Outbound payment calls require:

- Payment ID;
- Payment Attempt ID;
- provider idempotency reference where supported;
- canonical idempotency key;
- request hash;
- retry policy.

---

## 52. Payment Callback

Inbound callback handling:

1. authenticate provider;
2. verify signature;
3. resolve connector;
4. validate timestamp and replay window;
5. map provider reference to Payment Attempt;
6. persist callback evidence;
7. normalize status;
8. publish internal result;
9. allow Payment Context to apply business transition;
10. reconcile later.

---

## 53. Bank Settlement

Canonical operation:

```text
RetrieveSettlementReport
```

Outputs:

- provider transaction;
- settlement batch;
- settled amount;
- fee;
- currency;
- settlement date;
- exception.

Payment and reconciliation interpret the result.

---

## 54. Accounting Export

Canonical operations:

```text
ExportBillingFacts
ExportPaymentFacts
ExportClaimsPaymentFacts
ExportCommissionFacts
RetrieveAccountingAcknowledgment
```

The external accounting system owns final journals.

---

# Part X — Claims Service Integration Map

---

## 55. Repair Assessment

Canonical operation:

```text
AssignRepairAssessment
```

Request includes:

- Claim ID;
- Exposure ID;
- insured object;
- damage evidence;
- service location;
- urgency;
- authorization scope.

---

## 56. Repair Assessment Result

Normalized response may include:

- external assignment reference;
- accepted or declined;
- estimated amount;
- currency;
- repairability;
- total-loss indicator;
- completion status;
- report reference;
- evidence.

Claims decides Reserve, Settlement, and payment implications.

---

## 57. Towing and Roadside Assistance

Canonical operations:

```text
RequestTowing
RequestRoadsideAssistance
QueryServiceStatus
CancelServiceRequest
```

---

## 58. Medical Provider

Canonical operations may include:

```text
RequestMedicalAssessment
RetrieveMedicalAssessmentStatus
```

Medical data classification is highly restricted.

---

## 59. Legal Provider

Canonical operations:

```text
AssignLegalService
QueryLegalServiceStatus
```

Detailed legal advice remains restricted and may not be published in ordinary events.

---

## 60. Salvage Provider

Canonical operations:

```text
RequestSalvageAssessment
AssignSalvageDisposal
RetrieveSalvageProceeds
```

Full salvage implementation is deferred from the first release.

---

## 61. External Adjuster

Canonical operation:

```text
AssignExternalAdjuster
```

The adjuster may provide recommendations.

Claims retains business ownership.

---

# Part XI — Document and Communication Map

---

## 62. Digital Signature

Canonical operations:

```text
CreateSignatureRequest
QuerySignatureStatus
CancelSignatureRequest
RetrieveSignedDocument
```

---

## 63. Signature Evidence

Preserve:

- signer Party;
- authenticated identity;
- document hash;
- signature-provider reference;
- signed time;
- method;
- certificate reference;
- signed file reference;
- connector and mapping versions.

---

## 64. Email and SMS

Notification Service invokes canonical provider operations through Integration Hub:

```text
SendEmail
SendSms
QueryDeliveryStatus
```

Insurance contexts express business notification intent.

---

## 65. Postal Mail

Canonical operations:

```text
SubmitPostalDocument
QueryPostalDelivery
```

Useful for legally required notices.

---

## 66. Document Archive

Canonical operation:

```text
ArchiveDocument
```

The archive response includes:

- archive reference;
- retention class;
- hash;
- accepted time;
- storage jurisdiction.

---

# Part XII — Regulatory Integration Map

---

## 67. Regulatory Submission

Canonical operations:

```text
PrepareRegulatorySubmission
SubmitRegulatoryReport
QueryRegulatorySubmission
RetrieveRegulatoryAcknowledgment
CorrectRegulatorySubmission
```

---

## 68. Submission Ownership

Regulatory Evidence context owns:

- submission case;
- approval;
- evidence package;
- status;
- correction;
- response interpretation.

Integration Hub owns transport and provider mapping.

---

## 69. Submission Evidence

Preserve:

- regulatory authority;
- submission type;
- reporting period;
- payload hash;
- mapping version;
- connector version;
- submitted time;
- external submission reference;
- acknowledgment;
- response hash;
- correction history.

---

## 70. Motor Registry Example

Potential canonical operations:

```text
RegisterMotorPolicy
UpdateMotorPolicyRegistration
CancelMotorPolicyRegistration
QueryMotorPolicyRegistration
```

Actual jurisdictional operations are defined later.

---

# Part XIII — Legacy System Integration Map

---

## 71. Legacy Policy System

Canonical operations:

```text
RetrieveLegacyPolicy
RetrieveLegacyPolicyHistory
CreateLegacyPolicyChange
SynchronizePolicyReference
```

During coexistence, authority must be explicit.

---

## 72. Legacy Claims System

Canonical operations:

```text
RetrieveLegacyClaim
RetrieveLegacyClaimHistory
CreateLegacyClaimReference
SynchronizeClaimStatus
```

No bidirectional mutation is allowed without explicit ownership rules.

---

## 73. Legacy Billing System

Canonical operations:

```text
RetrieveLegacyBalance
RetrieveLegacyReceivables
RetrieveLegacyPayments
SynchronizeBillingReference
```

Financial reconciliation is mandatory.

---

## 74. Legacy Commission System

Canonical operations:

```text
RetrieveLegacyCommissionAgreement
RetrieveLegacyAccruals
RetrieveLegacyStatement
SynchronizeCommissionReference
```

Historical settled commission shall not be recalculated silently.

---

## 75. File-Based Integration

File-based interfaces may use:

- CSV;
- fixed-width;
- XML;
- signed archives;
- encrypted transfer.

The Integration Hub shall:

- validate schema;
- validate hash;
- scan files;
- track batch ID;
- prevent duplicate ingestion;
- preserve source file;
- normalize records;
- reconcile counts and amounts.

---

# Part XIV — Inbound Integration Patterns

---

## 76. Partner-Initiated API

Used when external partner calls platform APIs.

Requirements:

- partner authentication;
- tenant mapping;
- Appointment and Authority;
- rate limit;
- idempotency;
- partner request ID;
- canonical validation;
- safe errors;
- audit.

---

## 77. Provider Callback

Used when provider reports asynchronous status.

Requirements:

- signature verification;
- timestamp validation;
- replay protection;
- connector resolution;
- provider-reference lookup;
- idempotency;
- evidence;
- normalized event;
- business-context command.

---

## 78. Scheduled Polling

Polling may be used when provider lacks callbacks.

Controls:

- bounded interval;
- jitter;
- per-provider rate limit;
- cursor or checkpoint;
- stale-operation criteria;
- idempotency;
- alerting;
- stop condition.

---

## 79. File Intake

Requirements:

- approved source;
- secure transfer;
- file hash;
- batch ID;
- malware scan;
- schema validation;
- duplicate detection;
- row-level error handling;
- reconciliation;
- archive;
- audit.

---

## 80. External Event Intake

External events are mapped to canonical integration facts.

They are not published directly as domain events until the owning context validates and applies them.

---

# Part XV — Outbound Integration Patterns

---

## 81. Synchronous Request

Use for:

- immediate verification;
- immediate authorization;
- low-latency status;
- user-facing validation.

Requirements:

- strict timeout;
- bounded retry;
- circuit breaker;
- fallback policy;
- normalized error.

---

## 82. Asynchronous Request

Use for:

- long-running claims services;
- regulatory submission;
- document signature;
- bank settlement;
- external investigation;
- bulk data exchange.

---

## 83. Event-Triggered Integration

A domain event may trigger Integration Hub work.

Example:

```text
PolicyIssued
→ Regulatory Evidence creates submission intent
→ Integration Hub sends motor registry operation
```

The domain event does not bypass owning-context validation.

---

## 84. Batch Export

Use for:

- accounting;
- regulatory reporting;
- partner statements;
- historical migration;
- warehouse transfer.

Batch exports require:

- batch ID;
- scope;
- counts;
- amounts where relevant;
- hash;
- acknowledgment;
- reconciliation.

---

# Part XVI — Mapping Architecture

---

## 85. Mapping Ownership

Integration Hub owns mapping artifacts.

Domain architects approve canonical meaning.

---

## 86. Mapping Types

- request mapping;
- response mapping;
- error mapping;
- callback mapping;
- status mapping;
- reference-data mapping;
- code mapping;
- currency mapping;
- date and time mapping;
- file mapping.

---

## 87. Mapping Version

Every integration evidence record includes Mapping Version.

A new mapping version is required for material semantic change.

---

## 88. Mapping Validation

Validation includes:

- required canonical fields;
- provider field limits;
- type compatibility;
- code mapping completeness;
- timezone;
- currency;
- precision;
- encoding;
- restricted-data policy;
- unknown enum handling;
- default behavior.

---

## 89. Mapping Test Cases

Every mapping requires:

- valid example;
- minimum example;
- maximum example;
- unknown code;
- missing optional field;
- invalid required field;
- provider error;
- backward-compatibility test.

---

# Part XVII — Security and Secret Management

---

## 90. Secret Storage

Secrets are stored in an approved secrets platform.

Domain and Integration Hub databases contain only references.

---

## 91. Authentication Methods

Possible methods:

- mutual TLS;
- signed token;
- API key;
- OAuth client credentials;
- signed message;
- private-key signature;
- secure file-transfer credential.

The exact method is connector-specific.

---

## 92. Credential Rotation

Connector configuration supports:

- current secret;
- next secret;
- activation time;
- rollback;
- rotation audit;
- health validation.

---

## 93. Network Controls

Controls may include:

- allowlists;
- outbound gateway;
- private connectivity;
- DNS control;
- certificate pinning where justified;
- egress policy;
- inbound gateway;
- denial by default.

---

## 94. Callback Security

Callbacks require:

- provider identity verification;
- signature or certificate;
- replay protection;
- request-size limits;
- schema validation;
- rate limiting;
- payload classification;
- audit;
- no direct domain-table writes.

---

## 95. Data Residency

Provider routing shall consider:

- tenant policy;
- jurisdiction;
- data classification;
- storage location;
- processing location;
- subprocessors;
- retention.

---

## 96. Sensitive Data Minimization

Only required fields are sent externally.

Full Proposal, Policy, Claim, or Party records shall not be transmitted when a smaller canonical request is sufficient.

---

# Part XVIII — Resilience

---

## 97. Timeout

Every operation defines:

- connection timeout;
- response timeout;
- overall operation timeout;
- asynchronous expiry;
- business deadline.

---

## 98. Retry

Retry applies only when:

- operation is idempotent or provider supports idempotency;
- failure is classified as retryable;
- retry count is bounded;
- backoff and jitter are configured;
- business deadline remains valid.

---

## 99. Circuit Breaker

Circuit breaker protects:

- domain services;
- Integration Hub;
- provider;
- thread and connection pools.

Circuit state is observable.

---

## 100. Bulkhead

Separate resource pools may be used by:

- provider;
- tenant;
- capability;
- priority;
- synchronous versus batch work.

---

## 101. Rate Limiting

Rate limits may be applied by:

- connector;
- provider;
- tenant;
- operation;
- partner;
- time window.

---

## 102. Backpressure

Asynchronous work uses:

- bounded queues;
- consumer scaling;
- pause and resume;
- provider-specific throughput limits;
- prioritization;
- age monitoring;
- dead-letter handling.

---

## 103. Fallback

Fallback may include:

- alternate provider;
- manual review;
- deferred processing;
- cached non-binding data;
- user notification;
- controlled rejection.

Fallback shall not silently lower regulatory or business controls.

---

# Part XIX — Idempotency and Duplicate Control

---

## 104. Outbound Idempotency

Integration Hub preserves:

```text
tenantId
operationName
canonicalIdempotencyKey
requestHash
providerIdempotencyReference
status
providerReference
resultReference
```

---

## 105. Callback Idempotency

Callback duplicate detection may use:

- provider event ID;
- provider transaction ID;
- connector instance;
- callback type;
- payload hash;
- timestamp window.

---

## 106. File Duplicate Detection

File ingestion uses:

- source;
- file name;
- file hash;
- batch ID;
- business date;
- record count.

---

## 107. Duplicate Side-Effect Protection

Financial, legal, and document operations require stronger duplicate protection.

Examples:

- Payment;
- Refund;
- Policy registration;
- regulatory submission;
- digital-signature request;
- repair assignment;
- Commission Settlement.

---

# Part XX — Reconciliation

---

## 108. Reconciliation Principle

Integration completion is not assumed solely from an immediate response.

Material integrations require independent reconciliation.

---

## 109. Reconciliation Categories

- payment;
- bank settlement;
- refund;
- accounting;
- regulatory submission;
- policy registry;
- claims service;
- document delivery;
- digital signature;
- file batch;
- legacy migration.

---

## 110. Reconciliation Record

Canonical fields:

```text
reconciliationId
tenantId
connectorInstanceId
reconciliationType
businessDate
sourceCount
providerCount
sourceAmount
providerAmount
currency
status
exceptions
createdAt
completedAt
```

---

## 111. Reconciliation Rules

- repeatable;
- evidence-preserving;
- tenant-scoped;
- connector-scoped;
- currency-scoped where relevant;
- no silent business-state correction;
- exceptions create owned commands or manual tasks;
- operational thresholds and alerts exist.

---

# Part XXI — Observability

---

## 112. Connector Metrics

Recommended metrics:

```text
insurance_integration_requests_total
insurance_integration_duration_seconds
insurance_integration_failures_total
insurance_integration_retries_total
insurance_integration_timeouts_total
insurance_integration_circuit_open_total
insurance_integration_rate_limited_total
insurance_integration_callbacks_total
insurance_integration_callback_failures_total
insurance_integration_reconciliation_exceptions_total
```

---

## 113. Dimensions

Metrics may be labeled by:

- environment;
- connector;
- provider;
- operation;
- tenant where allowed;
- jurisdiction;
- status;
- error category.

High-cardinality identifiers shall not be labels.

---

## 114. Tracing

Traces preserve:

- domain correlation;
- Integration Hub operation;
- connector;
- provider call;
- callback;
- reconciliation.

Sensitive payloads are excluded.

---

## 115. Logging

Logs include:

- operation ID;
- connector;
- provider;
- status;
- duration;
- retry count;
- error category;
- correlation.

Logs exclude:

- credentials;
- raw payment data;
- government identifiers;
- medical data;
- full provider payloads.

---

## 116. Dashboards

Recommended dashboards:

- Connector Health;
- Provider Availability;
- Integration Volume;
- Error and Retry;
- Payment Integration;
- Claims Provider Activity;
- Partner API Activity;
- Regulatory Submission;
- Callback Health;
- Reconciliation;
- Tenant Impact;
- Security Events.

---

## 117. Alerts

Alert on:

- connector unavailable;
- circuit open;
- timeout spike;
- callback authentication failure;
- duplicate callback anomaly;
- payment-provider mismatch;
- regulatory-submission backlog;
- file-ingestion failure;
- reconciliation difference;
- credential expiry;
- mapping failure;
- provider-rate-limit exhaustion;
- restricted-data logging detection.

---

# Part XXII — Operations and Runbooks

---

## 118. Required Runbooks

- provider outage;
- connector authentication failure;
- credential rotation failure;
- callback verification failure;
- payment duplicate;
- refund duplicate;
- repair assignment failure;
- signature request failure;
- regulatory submission rejection;
- file batch rejection;
- mapping error;
- rate-limit exhaustion;
- reconciliation exception;
- dead-letter backlog;
- legacy-system outage;
- data-residency incident.

---

## 119. Manual Intervention

Manual intervention may:

- retry operation;
- switch provider;
- correct mapping reference;
- resolve external reference;
- approve reconciliation adjustment;
- trigger domain command;
- quarantine payload.

Manual intervention shall not edit domain business state outside owned commands.

---

## 120. Provider Maintenance

Provider maintenance should support:

- scheduled degradation;
- routing suspension;
- alternate provider;
- queueing;
- business notice;
- controlled recovery;
- reconciliation after recovery.

---

# Part XXIII — APIs and Events

---

## 121. Integration Hub APIs

Representative endpoints (aligned to Integration Hub catalogue SoR in `integration-hub/10-integration-api-and-event-catalogue.md` and **ADR-008** / **ADR-016**). Insurance must not invent a parallel `/connectors` resource tree.

```text
POST /api/integration-hub/v1/operations
GET  /api/integration-hub/v1/operations/{operationId}
POST /api/integration-hub/v1/operations/{operationId}/commands/retry
POST /api/integration-hub/v1/operations/{operationId}/commands/cancel
GET  /api/integration-hub/v1/operations/{operationId}/evidence
GET  /api/integration-hub/v1/connector-definitions
GET  /api/integration-hub/v1/connector-definitions/{connectorDefinitionId}
GET  /api/integration-hub/v1/connector-versions/{connectorVersionId}
POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/validate
GET  /api/integration-hub/v1/connector-instances
GET  /api/integration-hub/v1/connector-instances/{connectorInstanceId}
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/validate
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/activate
POST /api/integration-hub/v1/reconciliations
GET  /api/integration-hub/v1/reconciliations/{reconciliationId}
```

Domain teams normally use capability-specific internal clients rather than generic UI exposure.

---

## 122. Callback Endpoints

Callback endpoints are connector-specific behind the Integration Hub gateway.

They are not exposed as insurance domain APIs.

---

## 123. Integration Events

Representative Hub-owned events (Hub `10` is SoR; see also `architecture-freeze/event-name-map.md`):

```text
IntegrationOperationCreated
IntegrationOperationQueued
IntegrationOperationCompleted
IntegrationOperationFailed
IntegrationOperationCancelled
IntegrationCallbackReceived
IntegrationCallbackRejected
ConnectorInstanceActivated
ConnectorInstanceDegraded
ConnectorInstanceSuspended
IntegrationReconciliationCompleted
IntegrationReconciliationExceptionDetected
```

**Projection note:** Insurance docs historically listed `IntegrationOperationAccepted` as a primary Hub emit. Hub SoR uses `IntegrationOperationCreated` / `IntegrationOperationQueued` (and the richer lifecycle). `IntegrationOperationAccepted` may exist only as a **consumer/UI projection** of create/queue acceptance—not a second lifecycle truth. Prefer consuming Hub canonical names.

**Status projection note:** Insurance simplified operation statuses (for example `ACCEPTED`, `IN_PROGRESS`, `COMPLETED`, …) map from the Hub rich lifecycle (`CREATED` / `VALIDATING` → ACCEPTED projection; `QUEUED` / submission / polling → `IN_PROGRESS`; terminal Hub outcomes → `COMPLETED` / failure / `CANCELLED`). Simplified statuses must not replace Hub SoR status fields.

---

## 124. Domain Result Events

Integration Hub events describe integration facts.

Domain contexts publish business facts only after applying normalized results.

Example:

```text
IntegrationOperationCompleted
→ Payment applies provider confirmation
→ PaymentConfirmed
```

---

# Part XXIV — Testing Strategy

---

## 125. Connector Unit Tests

Test:

- authentication;
- request mapping;
- response mapping;
- error mapping;
- timeout;
- retry;
- signature;
- callback validation;
- rate limit;
- evidence;
- secret-reference handling.

---

## 126. Mapping Tests

Test:

- valid request;
- optional fields;
- unknown code;
- date and timezone;
- currency and precision;
- error payload;
- callback payload;
- backwards compatibility;
- restricted-field exclusion.

---

## 127. Contract Tests

Cover:

- domain to canonical operation;
- canonical operation to connector;
- connector to provider simulator;
- callback to normalized result;
- Integration Hub result to domain command.

---

## 128. Provider Simulators

Simulators should support:

- success;
- delayed success;
- retryable failure;
- permanent failure;
- timeout;
- malformed response;
- duplicate callback;
- out-of-order callback;
- rate limit;
- signature failure;
- partial success.

---

## 129. Security Tests

Attempt:

- direct domain external call;
- callback without valid signature;
- replayed callback;
- cross-tenant connector use;
- secret exposure;
- raw payment credential submission;
- restricted payload logging;
- unauthorized connector activation;
- partner request beyond Authority;
- data-residency violation.

---

## 130. Resilience Tests

Simulate:

- provider outage;
- slow provider;
- connector crash;
- Integration Hub restart;
- Kafka unavailable;
- Redis unavailable;
- database failover;
- callback burst;
- rate-limit exhaustion;
- alternate-provider failover;
- file-transfer delay.

---

## 131. Reconciliation Tests

Verify:

- matching success;
- missing provider transaction;
- duplicate provider transaction;
- amount mismatch;
- currency mismatch;
- status mismatch;
- late callback;
- corrected provider record;
- manual resolution.

---

## 132. End-to-End Motor Integration Scenario

1. broker user creates Proposal through partner channel;
2. authority is evaluated;
3. vehicle verification is requested;
4. external vehicle provider returns normalized data;
5. Proposal records discrepancy or match;
6. Quote is accepted;
7. Policy is issued;
8. motor registry operation is simulated;
9. Billing creates Invoice;
10. Payment is executed through mock provider;
11. callback confirms payment;
12. Payment allocates amount;
13. FNOL is submitted;
14. repair assessment is assigned through mock connector;
15. assessment result returns;
16. Claims updates Reserve;
17. Claim Payment is executed through mock provider;
18. reconciliation validates payment and claim service;
19. all evidence, events, logs, metrics, and traces are verified.

---

## 133. Architecture Fitness Functions

Automated controls should verify:

1. insurance domain modules do not contain external-provider clients.
2. provider DTOs do not enter domain packages.
3. secrets are referenced, not stored in domain databases.
4. every connector operation has timeout, retry, and idempotency policy.
5. callbacks require authentication and replay protection.
6. Integration Hub cannot write domain tables.
7. integration statuses do not replace domain statuses.
8. every material operation preserves connector and mapping version.
9. retries do not create duplicate financial or legal side effects.
10. external errors are normalized.
11. restricted data is absent from logs and unrestricted events.
12. provider routing is tenant- and jurisdiction-aware.
13. direct cross-context database access is prohibited.
14. reconciliation cannot silently modify domain state.
15. manual intervention uses domain commands.
16. file imports preserve hash and batch evidence.
17. mapping artifacts have automated test cases.
18. external events are validated before becoming domain facts.
19. OpenAPI exists for Integration Hub management APIs.
20. connector health and failure metrics are exposed.

---

# Part XXV — Migration and Coexistence

---

## 134. Existing Integration Inventory

Migration begins with an inventory of:

- endpoint;
- owner;
- provider;
- credentials;
- payload;
- purpose;
- frequency;
- volume;
- retry behavior;
- failure handling;
- data classification;
- downstream consumers;
- business criticality.

---

## 135. Migration Strategy

Recommended sequence:

1. identify point-to-point integration;
2. define canonical operation;
3. build connector adapter;
4. build mapping;
5. test with shadow traffic;
6. compare outcomes;
7. move one tenant or channel;
8. reconcile;
9. retire direct integration;
10. monitor.

---

## 136. Strangler Pattern

Existing integrations may be migrated gradually.

Integration Hub may route:

- legacy traffic;
- new platform traffic;
- dual-write evidence;
- shadow comparison;
- provider failover.

---

## 137. Legacy Callback Coexistence

During transition:

- old callback endpoint may forward to Integration Hub;
- Integration Hub preserves original provider reference;
- duplicate callbacks are detected;
- one business owner applies the result;
- cutover is audited.

---

## 138. Migration Constraints

Migration shall not:

- change provider semantics silently;
- lose provider references;
- duplicate payments or submissions;
- expose secrets in configuration migration;
- mix tenant credentials;
- bypass reconciliation;
- retire old integration before consumer cutover is verified.

---

# Part XXVI — First Motor Insurance Integration Slice

---

## 139. Slice Objective

The first integration slice should prove canonical operations, provider mapping, callbacks, reconciliation, and evidence for one motor-insurance journey.

Per **ADR-031** / **ADR-019**, the first vertical emphasizes **VerifyVehicle via Hub simulator** as the primary proving path. Broader multi-provider simulators below are aspirational catalogue coverage, not M1 mandatory scope.

---

## 140. Slice Scope

Support (catalogue aspirational; **M1 mandatory** subset in bold):

- **one tenant**;
- **one broker partner**;
- **one vehicle data provider simulator (VerifyVehicle)**;
- one payment provider simulator (later verticals);
- one repair assessment provider simulator (later);
- one notification provider (as needed for quote UX);
- one document-signature provider simulator (later);
- one regulatory registry simulator (later);
- one accounting export stub (later);
- one reconciliation process (as required for the VerifyVehicle path).

---

## 141. Initial Canonical Operations

**First-vertical (M1) priority:**

```text
VerifyVehicle
```

**Later / expanded catalogue** (not first-vertical success criteria; `QueryServiceStatus` and payment/claims ops may follow after freeze gates):

```text
AuthorizePayment
CapturePayment
QueryPaymentStatus
ExecuteRefund
AssignRepairAssessment
QueryServiceStatus
CreateSignatureRequest
QuerySignatureStatus
SendEmail
RegisterMotorPolicy
ExportBillingFacts
```

---

## 142. Initial Connector Policies

Each connector defines:

- timeout;
- retry count;
- backoff;
- circuit breaker;
- rate limit;
- idempotency;
- callback verification;
- evidence retention;
- alert threshold.

---

## 143. Pilot Exclusions

Exclude:

- production provider credentials;
- multiple payment providers;
- production sanctions screening;
- production bank files;
- production regulatory submission;
- production medical providers;
- production legal providers;
- multiple jurisdictions;
- complex data residency;
- autonomous provider selection by AI.

---

## 144. Pilot Exit Criteria

- domain modules contain no provider-specific client code;
- canonical operations are stable;
- vehicle data maps correctly;
- payment callback is verified and idempotent;
- duplicate callback does not duplicate Payment state;
- repair assignment returns normalized result;
- provider error maps safely;
- connector evidence is queryable;
- reconciliation detects mismatch;
- tenant isolation passes;
- secrets are not stored in domain databases;
- resilience tests pass;
- observability and runbooks work;
- architecture and business owners accept the slice.

---

# Part XXVII — Risks and Trade-Offs

---

## 145. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-INT-001 | Domain services call providers directly | tight coupling and security risk | Integration Hub ownership |
| INS-INT-002 | provider schemas become canonical | vendor lock-in | anti-corruption mappings |
| INS-INT-003 | callbacks bypass domain validation | incorrect state | normalized result and owned command |
| INS-INT-004 | retries duplicate payments or submissions | financial and legal loss | idempotency |
| INS-INT-005 | connector outage spreads across domain | reduced availability | circuit breaker and bulkhead |
| INS-INT-006 | partner status replaces domain status | semantic corruption | explicit status mapping |
| INS-INT-007 | secrets leak into domain configuration | security breach | secrets references |
| INS-INT-008 | reconciliation omitted | undetected drift | first-class reconciliation |
| INS-INT-009 | tenant credentials are mixed | cross-tenant incident | tenant-scoped connector instances |
| INS-INT-010 | mapping changes silently | data corruption | versioned mappings |
| INS-INT-011 | manual intervention edits domain tables | audit failure | owned commands only |
| INS-INT-012 | first slice integrates too many real vendors | delivery delay | provider simulators |

---

## 146. Trade-Offs

### 146.1 Central Integration Hub versus Local Simplicity

A central Integration Hub adds an architectural layer.

It prevents duplicated credentials, mappings, and resilience logic across insurance services.

### 146.2 Canonical Operations versus Provider Feature Access

Canonical operations improve portability.

Provider-specific advanced features may require governed extensions.

### 146.3 Synchronous Calls versus Resilience

Synchronous verification improves user experience.

Long-running or high-risk operations should use asynchronous processing and reconciliation.

### 146.4 Alternate Providers versus Operational Complexity

Multiple providers improve resilience and negotiation power.

Routing and semantic equivalence require strong governance.

### 146.5 Evidence Retention versus Storage and Privacy

Integration evidence supports disputes and reconciliation.

Raw provider payload retention must remain classified, minimized, and time-bound.

---

# Part XXVIII — Confirmed Decisions

---

## 147. Architecture Decisions

This document confirms:

1. Integration Hub owns all external connector concerns.
2. Insurance domain contexts own business intent and business state.
3. External providers are accessed through canonical operations.
4. provider DTOs remain outside domain packages.
5. connector instances are tenant- and jurisdiction-aware.
6. secrets are stored only in the approved secrets platform.
7. callbacks are authenticated, replay-protected, and idempotent.
8. integration statuses do not replace domain statuses.
9. external errors are normalized.
10. retries are bounded and safe.
11. circuit breakers, bulkheads, and rate limits are mandatory for material connectors.
12. mapping artifacts are versioned and tested.
13. material integrations preserve evidence.
14. financial, legal, and regulatory integrations require reconciliation.
15. external events become domain facts only after owning-context validation.
16. manual intervention uses owned domain commands.
17. legacy point-to-point integrations are migrated incrementally.
18. provider simulators are used for the first implementation slice.
19. the first slice covers vehicle, payment, repair, document, notification, registry, and accounting stubs.
20. the next document is Regulatory, Security, and Audit Architecture.

---

# Part XXIX — Review and Approval

---

## 148. Review Questions

1. Is Integration Hub ownership clear?
2. Are canonical operations sufficiently provider-neutral?
3. Are connector and mapping models complete?
4. Are inbound and outbound patterns appropriate?
5. Are callback controls sufficient?
6. Is payment-provider integration safe?
7. Are claims service boundaries clear?
8. Are partner and broker integration controls adequate?
9. Are regulatory submissions sufficiently evidence-driven?
10. Are legacy coexistence rules practical?
11. Are resilience and retry controls complete?
12. Is reconciliation sufficiently first-class?
13. Are security and secret controls adequate?
14. Are testing and simulators sufficient?
15. Is the motor integration slice narrow enough?

---

## 149. Approval Criteria

This document may move from `Draft` to `Review` when:

- principles;
- Integration Hub boundary;
- connector model;
- canonical operations;
- integration categories;
- partner map;
- identity and compliance map;
- risk data map;
- payment map;
- claims service map;
- documents and communication;
- regulatory map;
- legacy map;
- inbound patterns;
- outbound patterns;
- mappings;
- security;
- resilience;
- idempotency;
- reconciliation;
- observability;
- operations;
- APIs and events;
- testing;
- migration;
- pilot;

are accepted.

This document may move from `Review` to `Approved` when:

- Insurance Integration Architect approves;
- Integration Hub Architect approves;
- Insurance Domain Architect approves;
- Proposal and Quote Owner approves;
- Policy Administration Owner approves;
- Claims Owner approves;
- Billing Owner approves;
- Payment Owner approves;
- Party and Intermediary Owner approves;
- Commission Owner approves;
- Regulatory Evidence Owner approves;
- Security Architect approves;
- Data Architect approves;
- Operations Architect approves;
- Quality Architect approves;
- Program Delivery Lead approves.

---

## 150. References

### 150.1 Repository References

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
- `insurance-domain/11-insurance-api-and-event-catalogue.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 150.2 External Reference Areas

- enterprise integration patterns;
- anti-corruption layers;
- canonical data contracts;
- payment integration;
- callback security;
- provider reconciliation;
- file-based integration;
- partner API security;
- connector resilience;
- legacy-system migration.
