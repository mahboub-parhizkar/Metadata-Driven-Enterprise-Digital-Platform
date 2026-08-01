# Integration Hub Scope and Coverage
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-SCP-000  
Owner: Integration Hub Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the scope, architectural coverage, ownership boundaries, implementation expectations, and completion criteria for the Integration Hub Architecture Pack.

The Integration Hub is a reusable enterprise-platform capability that separates internal business domains from external systems, providers, partners, protocols, payloads, credentials, availability characteristics, and operational constraints.

The Integration Hub is required because external integrations vary independently from internal domain models.

External parties may expose:

- different payload structures;
- different authentication methods;
- different transport conventions;
- different status models;
- different error formats;
- different retry expectations;
- different callback mechanisms;
- different file formats;
- different service-level behavior;
- different data-retention requirements;
- different jurisdictional restrictions;
- different versioning strategies.

Internal business domains require stable, canonical, secure, and testable interfaces that do not change every time an external provider changes.

The Integration Hub therefore acts as:

- an external-system boundary;
- an anti-corruption layer;
- a connector framework;
- a canonical integration-operation runtime;
- a provider-routing capability;
- a mapping and transformation runtime;
- an inbound callback and file-ingestion gateway;
- an outbound integration-execution capability;
- a resilience and traffic-control layer;
- an integration-evidence store;
- a reconciliation-support capability;
- an integration-observability capability;
- a tenant-aware and jurisdiction-aware integration platform.

The Integration Hub does not replace domain services.

It does not own:

- Policy state;
- Claim state;
- Payment business state;
- Proposal state;
- Party state;
- Billing state;
- Commission state;
- Product definitions;
- business decisions;
- business approvals;
- domain workflows;
- external systems as business systems of record.

Its primary responsibility is to translate, protect, execute, observe, and reconcile communication between internal platform capabilities and external systems while preserving domain ownership.

This document establishes the required coverage for the Integration Hub Architecture Pack before the overall platform architecture can be frozen as an implementation baseline.

---

## 2. Architecture Pack Position

The current project contains the following architecture packs:

```text
architecture/
foundation/
product-studio/
metadata-runtime/
insurance-domain/
integration-hub/
```

The Integration Hub pack is the sixth required pack.

It closes the architectural gap between:

- internal platform services;
- insurance bounded contexts;
- external providers;
- partner systems;
- legacy applications;
- regulatory endpoints;
- financial institutions;
- communication channels;
- document services;
- operational service networks.

Without this pack, the platform architecture remains incomplete because external interaction boundaries, connector ownership, integration runtime behavior, and provider-isolation rules are not fully defined.

---

## 3. Relationship to Existing Packs

### 3.1 Enterprise Architecture Pack

The Integration Hub must align with enterprise decisions for:

- modularity;
- tenancy;
- security;
- deployment;
- API standards;
- event standards;
- data governance;
- observability;
- operations;
- resilience;
- software delivery.

The Enterprise Architecture Pack defines the broad platform structure.

The Integration Hub pack defines the detailed external-integration capability within that structure.

### 3.2 Foundation Pack

The Integration Hub depends on Foundation capabilities for:

- Identity;
- Tenant Context;
- Authorization;
- Audit;
- Secrets Management;
- Key Management;
- Configuration;
- PostgreSQL;
- Kafka;
- Redis;
- Temporal;
- OpenTelemetry;
- API Gateway;
- File Storage;
- deployment;
- health checks;
- error standards;
- correlation.

The Integration Hub shall consume Foundation capabilities rather than reimplement them.

### 3.3 Product Studio Pack

Product Studio may author references to integration requirements such as:

- vehicle verification;
- address validation;
- document signature;
- external risk-data retrieval;
- payment method validation;
- notification delivery;
- regulatory registration.

Product Studio does not configure provider credentials or provider-specific payload mappings.

Product Studio may reference canonical integration capabilities.

The Integration Hub owns the provider-specific execution of those capabilities.

### 3.4 Metadata Runtime Pack

Metadata Runtime may resolve:

- canonical operation definitions;
- approved routing metadata;
- mapping references;
- provider-policy references;
- integration requirements associated with published packages.

Metadata Runtime does not execute arbitrary external integrations directly.

The Integration Hub executes canonical integration operations through governed connectors.

### 3.5 Insurance Domain Pack

Insurance bounded contexts use the Integration Hub for:

- vehicle verification;
- identity verification;
- address validation;
- prior-insurance checks;
- claims-history retrieval;
- payment execution;
- refunds;
- repair assessment;
- towing;
- roadside assistance;
- digital signature;
- email and SMS;
- regulatory registration;
- accounting export;
- provider reconciliation.

Insurance contexts own the business interpretation of normalized results.

The Integration Hub owns transport, provider mapping, credentials, resilience, and integration evidence.

---

## 4. Audience

Primary readers include:

- Enterprise Architects;
- Integration Hub Architects;
- Platform Architects;
- Domain Architects;
- Insurance Architects;
- Product Studio Architects;
- Metadata Runtime Architects;
- Integration Engineers;
- Backend Engineers;
- Security Architects;
- Data Architects;
- Workflow Architects;
- API Architects;
- Event Architects;
- Operations Engineers;
- Quality Engineers;
- Vendor Integration Teams;
- Partner Integration Teams;
- Architecture Review Boards;
- Program Delivery Leaders.

---

## 5. Scope of the Integration Hub Pack

The Integration Hub Architecture Pack shall define the complete architecture required to design, implement, operate, secure, test, and evolve the Integration Hub.

The pack shall cover:

1. vision and principles;
2. capability architecture;
3. module boundaries;
4. canonical integration model;
5. connector and provider architecture;
6. mapping and transformation;
7. inbound API, callback, event, and file ingestion;
8. outbound integration orchestration;
9. routing;
10. resilience;
11. idempotency;
12. security;
13. secrets;
14. tenant isolation;
15. APIs;
16. events;
17. persistence;
18. observability;
19. operations;
20. reconciliation;
21. testing;
22. migration;
23. delivery roadmap.

---

## 6. Proposed Pack Structure

The Integration Hub Architecture Pack shall contain:

```text
integration-hub/
├── 00-integration-hub-scope-and-coverage.md
├── 01-integration-hub-vision-and-principles.md
├── 02-capability-and-module-architecture.md
├── 03-canonical-integration-model.md
├── 04-connector-and-provider-architecture.md
├── 05-mapping-and-transformation-runtime.md
├── 06-inbound-api-callback-and-file-ingestion.md
├── 07-outbound-integration-orchestration.md
├── 08-routing-resilience-and-idempotency.md
├── 09-security-secrets-and-tenant-isolation.md
├── 10-integration-api-and-event-catalogue.md
├── 11-observability-reconciliation-and-operations.md
├── 12-integration-test-strategy.md
└── 13-integration-hub-delivery-roadmap.md
```

Each document shall remain independently readable while preserving consistent terminology, ownership, and implementation guidance across the pack.

---

# Part I — Architectural Boundary

## 7. Core Boundary

The Integration Hub sits between internal domain capabilities and external systems.

```mermaid
flowchart LR
    Internal["Internal Platform and Domain Services"]
    Canonical["Canonical Integration Operations"]
    Hub["Integration Hub"]
    Connector["Provider-Specific Connector"]
    External["External Provider or Partner"]

    Internal --> Canonical
    Canonical --> Hub
    Hub --> Connector
    Connector --> External
    External --> Connector
    Connector --> Hub
    Hub --> Internal
```

The Integration Hub shall expose stable canonical contracts to internal consumers.

Provider-specific contracts remain behind connector boundaries.

---

## 8. Responsibilities Owned by the Integration Hub

The Integration Hub owns:

- Canonical Integration Operation Definition;
- Integration Request;
- Integration Execution;
- Integration Attempt;
- Connector Definition;
- Connector Version;
- Connector Instance;
- Provider Configuration Reference;
- Provider Routing;
- Request Mapping;
- Response Mapping;
- Callback Mapping;
- Error Mapping;
- Status Mapping;
- File Mapping;
- Authentication Configuration;
- Secret References;
- Timeout Policy;
- Retry Policy;
- Circuit-Breaker Policy;
- Rate-Limit Policy;
- Bulkhead Policy;
- Idempotency Record;
- Provider Reference;
- Callback Receipt;
- File Intake Batch;
- Integration Evidence;
- Connector Health;
- Provider Health;
- Reconciliation Adapter;
- Reconciliation Result;
- Integration Transition History;
- Integration Outbox.

---

## 9. Responsibilities Not Owned

The Integration Hub shall not own:

- Product Definition;
- Product Version;
- Proposal;
- Quote;
- Policy;
- Policy Version;
- Endorsement;
- Renewal;
- Cancellation;
- Reinstatement;
- Claim;
- Claim Exposure;
- Claim Reserve;
- Billing Account;
- Invoice;
- Receivable;
- Payment business authorization;
- Collection Case;
- Party;
- Broker Appointment;
- Commission Agreement;
- Commission Accrual;
- regulatory business approval;
- business workflow state;
- enterprise accounting journals.

---

## 10. Domain Ownership Rule

A domain context determines:

- whether an external call is required;
- whether the caller is authorized;
- which business object is affected;
- what business input is valid;
- whether a normalized result is acceptable;
- what business transition follows;
- whether manual review is required;
- what domain event is published.

The Integration Hub determines:

- which connector is selected;
- how the canonical request maps to provider format;
- how authentication is applied;
- how the request is transmitted;
- how the provider response is normalized;
- whether the error is retryable;
- how callbacks are verified;
- how integration evidence is stored;
- how connector-level reconciliation is performed.

---

## 11. Interaction Principle

The standard interaction shall be:

```text
Owning Domain
→ creates canonical integration request
→ Integration Hub validates execution contract
→ provider routing selects Connector Instance
→ connector maps canonical request
→ connector communicates with external provider
→ provider response is normalized
→ Integration Hub stores evidence
→ owning domain applies business result through an owned command
```

The Integration Hub must never write directly into another bounded context’s business tables.

---

# Part II — Integration Categories

## 12. Partner and Distribution Integrations

Coverage includes:

- broker portals;
- agency platforms;
- aggregators;
- comparison sites;
- affinity partners;
- managing general agents;
- delegated-authority partners;
- customer portals;
- mobile applications;
- partner policy systems.

Required architecture topics:

- partner authentication;
- partner tenant mapping;
- Appointment and Authority checks;
- partner request identifiers;
- rate limits;
- idempotency;
- partner-specific mapping;
- safe error contracts;
- partner versioning;
- partner onboarding;
- partner offboarding;
- partner observability.

---

## 13. Identity and Verification Integrations

Coverage includes:

- identity verification;
- document verification;
- address verification;
- organization registry;
- driver-license validation;
- sanctions screening;
- watch-list screening;
- consent verification;
- digital identity providers.

Required architecture topics:

- purpose limitation;
- legal basis or consent;
- sensitive-data minimization;
- confidence and discrepancy;
- restricted results;
- evidence retention;
- manual-review handoff;
- provider failover;
- data residency.

---

## 14. Insurance Risk Data Integrations

Coverage includes:

- vehicle data;
- property data;
- claims history;
- prior insurance;
- geocoding;
- hazard data;
- catastrophe data;
- weather;
- telematics;
- inspection;
- valuation;
- fraud-data providers.

Required architecture topics:

- canonical risk-data operations;
- source confidence;
- declaration-versus-provider discrepancy;
- effective time;
- provider evidence;
- Underwriting referral;
- normalization;
- cache policy;
- jurisdiction restrictions.

---

## 15. Financial Integrations

Coverage includes:

- card processors;
- bank-transfer providers;
- direct-debit providers;
- digital wallets;
- refund channels;
- bank settlement;
- payment reconciliation;
- accounting export;
- tax providers;
- commission-payment channels.

Required architecture topics:

- tokenized payment references;
- provider idempotency;
- callback verification;
- amount and currency integrity;
- payment status normalization;
- duplicate prevention;
- refund evidence;
- settlement files;
- financial reconciliation;
- separation of Payment business state and provider state.

---

## 16. Claims Service Integrations

Coverage includes:

- repair networks;
- damage assessment;
- towing;
- roadside assistance;
- rental vehicles;
- accommodation;
- medical providers;
- legal providers;
- salvage providers;
- external adjusters;
- fraud-data services.

Required architecture topics:

- service assignment;
- provider acceptance;
- status tracking;
- estimates;
- documents;
- restricted information;
- service cancellation;
- provider reconciliation;
- Claim ownership;
- manual escalation.

---

## 17. Document and Communication Integrations

Coverage includes:

- email;
- SMS;
- postal mail;
- secure messaging;
- digital signature;
- document archive;
- document verification;
- document delivery tracking.

Required architecture topics:

- templates versus transport;
- recipient snapshot;
- delivery status;
- signature evidence;
- file hash;
- callback;
- retry;
- legal notice;
- provider routing;
- retention.

---

## 18. Regulatory and Government Integrations

Coverage includes:

- regulatory submissions;
- government registries;
- motor-policy registration;
- tax authorities;
- statutory reports;
- legal-hold systems;
- official acknowledgments.

Required architecture topics:

- submission approval;
- evidence package;
- mapping version;
- submission reference;
- acknowledgment;
- rejection;
- correction;
- deadline;
- reconciliation;
- immutable evidence.

---

## 19. Legacy-System Integrations

Coverage includes:

- legacy Product;
- legacy Policy Administration;
- legacy Claims;
- legacy Billing;
- legacy Payment;
- legacy Commission;
- CRM;
- customer master;
- reporting warehouse;
- document archive;
- file-based batch systems.

Required architecture topics:

- source authority;
- coexistence;
- synchronization;
- duplicate prevention;
- migration;
- reconciliation;
- read-only archive;
- cutover;
- rollback;
- source references.

---

# Part III — Canonical Integration Capabilities

## 20. Canonical Operation Catalogue

The Integration Hub shall support canonical operations that express provider-neutral business integration intent.

Examples:

```text
VerifyIdentity
ValidateAddress
VerifyOrganization
ScreenParty
VerifyVehicle
RetrieveClaimsHistory
VerifyPriorInsurance
RetrievePropertyRiskData
AuthorizePayment
CapturePayment
QueryPaymentStatus
ReversePayment
ExecuteRefund
RetrieveSettlementReport
AssignRepairAssessment
RequestTowing
RequestRoadsideAssistance
AssignExternalAdjuster
RequestMedicalAssessment
AssignLegalService
RequestSalvageAssessment
CreateSignatureRequest
QuerySignatureStatus
SendEmail
SendSms
SubmitPostalDocument
ArchiveDocument
RegisterMotorPolicy
SubmitRegulatoryReport
ExportBillingFacts
RetrieveAccountingAcknowledgment
```

The pack shall define how canonical operations are:

- named;
- versioned;
- validated;
- authorized;
- executed;
- routed;
- observed;
- reconciled;
- deprecated.

---

## 21. Canonical Request

A canonical request shall contain:

```text
operationId
operationName
operationVersion
tenantId
correlationId
causationId
idempotencyKey
requestedAt
effectiveAt
businessContext
classification
data
```

The exact payload depends on the operation.

---

## 22. Canonical Result

A canonical result shall contain:

```text
operationId
status
connectorInstanceId
connectorVersion
mappingVersion
providerReference
normalizedData
warnings
normalizedErrors
evidenceReference
completedAt
```

The result represents integration execution.

It does not automatically represent a domain-state transition.

---

## 23. Integration Execution Lifecycle

Recommended lifecycle:

```text
CREATED
VALIDATED
ROUTING
QUEUED
SUBMITTED
AWAITING_RESPONSE
AWAITING_CALLBACK
COMPLETED
COMPLETED_WITH_WARNINGS
FAILED_RETRYABLE
FAILED_PERMANENT
CANCELLED
RECONCILIATION_REQUIRED
RECONCILED
```

These statuses belong to integration execution.

They shall not replace domain statuses.

---

# Part IV — Connector Coverage

## 24. Connector Definition

A Connector Definition describes a reusable adapter implementation.

It shall define:

- provider family;
- supported operations;
- supported authentication;
- supported callbacks;
- supported files;
- required configuration;
- mapping capabilities;
- version;
- compatibility;
- test certification;
- operational owner.

---

## 25. Connector Instance

A Connector Instance applies a Connector Definition to:

- tenant;
- environment;
- provider account;
- jurisdiction;
- product scope;
- channel scope;
- endpoint;
- secret references;
- resilience policy;
- rate-limit policy;
- effective interval.

---

## 26. Connector Types

The architecture shall cover:

```text
HTTP_API_CONNECTOR
WEBHOOK_CONNECTOR
EVENT_CONNECTOR
FILE_CONNECTOR
SFTP_CONNECTOR
EMAIL_GATEWAY_CONNECTOR
SMS_GATEWAY_CONNECTOR
PAYMENT_CONNECTOR
DOCUMENT_SIGNATURE_CONNECTOR
REGULATORY_CONNECTOR
LEGACY_SYSTEM_CONNECTOR
```

Connector categories are implementation classifications.

Internal consumers continue to invoke canonical operations.

---

## 27. Connector Lifecycle

Recommended statuses:

```text
DRAFT
VALIDATION_PENDING
VALIDATED
CERTIFIED
ACTIVE
DEGRADED
SUSPENDED
RETIRED
```

Activation requires:

- configuration validation;
- credential validation;
- mapping validation;
- connectivity test;
- contract test;
- security approval;
- operational readiness.

---

## 28. Connector Certification

Certification evidence shall include:

- supported operations;
- provider environment;
- authentication success;
- success-path tests;
- error-path tests;
- retry tests;
- timeout tests;
- callback tests;
- idempotency tests;
- mapping tests;
- data-classification review;
- rate-limit tests;
- reconciliation tests;
- runbook.

---

# Part V — Mapping and Transformation Coverage

## 29. Mapping Ownership

Integration Hub owns mapping artifacts.

Domain owners approve canonical meaning.

Provider-specific mapping shall not be embedded in domain services.

---

## 30. Mapping Types

The pack shall cover:

- request mapping;
- response mapping;
- error mapping;
- status mapping;
- callback mapping;
- event mapping;
- file mapping;
- reference-data mapping;
- code mapping;
- currency mapping;
- date and time mapping;
- document metadata mapping.

---

## 31. Mapping Runtime

The mapping runtime shall support:

- versioned mapping artifacts;
- validation;
- deterministic transformation;
- test examples;
- optional fields;
- unknown codes;
- defaults;
- warnings;
- restricted-data policies;
- backward compatibility;
- rollback.

---

## 32. Mapping Evidence

Each execution shall preserve:

- mapping ID;
- mapping version;
- input hash;
- output hash;
- warnings;
- unmapped values;
- transformation time;
- connector version;
- evidence reference.

---

## 33. Mapping Safety

Mapping shall not silently:

- change currency;
- truncate material identifiers;
- invent missing data;
- convert unknown status to success;
- remove warnings;
- overwrite domain declarations;
- expose restricted data;
- use unapproved defaults.

---

# Part VI — Inbound Coverage

## 34. Inbound APIs

Inbound partner APIs shall support:

- authentication;
- tenant resolution;
- partner identity;
- authority;
- rate limits;
- request validation;
- idempotency;
- safe errors;
- mapping;
- audit;
- correlation.

---

## 35. Callback Gateway

The callback gateway shall:

1. authenticate the provider;
2. verify signature or certificate;
3. validate timestamp;
4. prevent replay;
5. resolve Connector Instance;
6. validate schema;
7. identify the original operation;
8. record callback evidence;
9. normalize provider status;
10. publish an internal integration result;
11. support reconciliation.

Callbacks shall never write domain tables directly.

---

## 36. External Event Ingestion

External events shall be treated as untrusted integration input.

They require:

- source verification;
- schema validation;
- tenant resolution;
- provider-reference mapping;
- idempotency;
- normalization;
- classification;
- evidence;
- owning-domain validation.

---

## 37. File Ingestion

The pack shall define file ingestion for:

- batch payments;
- bank settlement;
- regulatory submission;
- legacy migration;
- partner statements;
- claims service files;
- accounting acknowledgments.

File ingestion controls include:

- secure source;
- file hash;
- malware scan;
- batch ID;
- schema validation;
- duplicate detection;
- row-level errors;
- reconciliation;
- archive;
- audit.

---

## 38. Polling

Polling is permitted where a provider does not support callbacks.

It must define:

- interval;
- jitter;
- checkpoint;
- stale-operation criteria;
- rate limit;
- stop condition;
- retry;
- timeout;
- alerting;
- reconciliation.

---

# Part VII — Outbound Coverage

## 39. Synchronous Execution

Use synchronous execution when:

- immediate validation is required;
- provider latency is bounded;
- failure can be returned safely;
- user interaction depends on the result.

Examples:

- address validation;
- vehicle verification;
- payment-method validation.

---

## 40. Asynchronous Execution

Use asynchronous execution when:

- operation is long-running;
- provider completion is delayed;
- callback is expected;
- external service may require manual processing;
- business deadline exceeds request timeout.

Examples:

- repair assessment;
- digital signature;
- regulatory submission;
- external investigation;
- settlement reporting.

---

## 41. Event-Triggered Execution

A domain event may cause an owning application service or workflow to submit a canonical integration request.

The event itself shall not bypass:

- authorization;
- business validation;
- idempotency;
- routing policy;
- connector validation.

---

## 42. Batch Export

Batch export coverage includes:

- accounting facts;
- regulatory data;
- partner statements;
- migration extracts;
- provider reconciliation.

Every export shall preserve:

- batch ID;
- scope;
- count;
- amount where relevant;
- currency;
- hash;
- schema version;
- acknowledgment;
- reconciliation.

---

# Part VIII — Routing Coverage

## 43. Routing Dimensions

Provider routing may use:

- tenant;
- environment;
- jurisdiction;
- product;
- line of business;
- channel;
- operation;
- currency;
- payment method;
- Claim type;
- data residency;
- provider availability;
- cost tier;
- fallback policy;
- effective date.

---

## 44. Routing Policy

Routing policy shall be:

- explicit;
- versioned;
- auditable;
- testable;
- tenant-aware;
- effective-dated;
- approved;
- reversible.

---

## 45. Primary and Alternate Providers

Where alternate providers are supported, the architecture shall define:

- provider equivalence;
- failover eligibility;
- duplicate prevention;
- data differences;
- evidence;
- customer impact;
- reconciliation;
- recovery to primary.

---

## 46. No Hidden Routing

Connector selection shall be observable.

Every execution records:

- routing decision;
- routing-policy version;
- selected connector;
- excluded connectors;
- fallback reason;
- decision time.

---

# Part IX — Resilience Coverage

## 47. Timeout

Every canonical operation defines:

- connection timeout;
- response timeout;
- overall operation timeout;
- callback expiry;
- business deadline.

---

## 48. Retry

Retry requires:

- retryable failure;
- safe idempotency;
- bounded attempts;
- backoff;
- jitter;
- deadline check;
- provider-rate awareness;
- evidence.

---

## 49. Circuit Breaker

Circuit breakers shall be configurable by:

- Connector Instance;
- operation;
- provider;
- tenant where justified.

Circuit state shall be observable.

---

## 50. Bulkhead

Resource isolation may be applied by:

- provider;
- capability;
- tenant;
- synchronous traffic;
- asynchronous traffic;
- batch traffic;
- criticality.

---

## 51. Rate Limiting

Rate limiting may apply to:

- partner;
- connector;
- provider;
- tenant;
- operation;
- callback source;
- file source.

---

## 52. Backpressure

Asynchronous work shall use:

- bounded queues;
- consumer scaling;
- pause and resume;
- age monitoring;
- priority;
- dead-letter handling;
- operator controls.

---

## 53. Safe Degradation

The pack shall define safe-degradation behavior.

Examples:

- vehicle verification unavailable → manual review;
- email unavailable → queue;
- payment provider unavailable → fail Payment safely;
- regulatory endpoint unavailable → preserve approved submission and retry;
- non-binding enrichment unavailable → continue with warning if business policy permits.

---

# Part X — Idempotency Coverage

## 54. Canonical Idempotency

Idempotency records shall include:

```text
tenantId
operationName
idempotencyKey
requestHash
status
providerIdempotencyReference
providerReference
resultReference
createdAt
expiresAt
```

---

## 55. Duplicate Request Behavior

- same key and same request returns original result;
- same key and different request returns conflict;
- in-progress operation returns status;
- timeout retry does not duplicate external side effects;
- tenant scope is mandatory.

---

## 56. Callback Idempotency

Callback duplicate detection may use:

- provider event ID;
- provider transaction ID;
- connector instance;
- callback type;
- payload hash;
- timestamp window.

---

## 57. File Idempotency

File duplicate detection shall use:

- source;
- file hash;
- batch ID;
- business date;
- record count;
- external reference.

---

# Part XI — Security Coverage

## 58. Secret Management

Secrets shall be stored only in the approved secrets platform.

Integration Hub persistence stores references, not secret values.

---

## 59. Authentication Methods

The architecture shall support controlled use of:

- mutual certificate authentication;
- signed tokens;
- client credentials;
- API keys;
- signed messages;
- private-key signatures;
- secure file-transfer credentials.

---

## 60. Credential Rotation

Rotation shall support:

- current and next secret;
- activation time;
- validation;
- rollback;
- expiry alert;
- audit;
- provider coordination.

---

## 61. Network Security

The pack shall cover:

- inbound gateway;
- outbound gateway;
- egress restrictions;
- allowlists;
- private connectivity;
- certificate validation;
- DNS control;
- request-size limits;
- denial by default.

---

## 62. Data Minimization

Canonical operations shall send only required data.

The Integration Hub shall not transmit full Party, Policy, Proposal, or Claim records when a minimized request is sufficient.

---

## 63. Data Residency

Connector routing and execution shall consider:

- processing location;
- storage location;
- tenant policy;
- jurisdiction;
- classification;
- retention;
- subprocessors.

---

## 64. Tenant Isolation

Tenant isolation applies to:

- Connector Instances;
- credentials;
- routing;
- integration requests;
- callbacks;
- files;
- evidence;
- reconciliation;
- metrics;
- support access.

---

## 65. Support Access

Support access shall be:

- temporary;
- reason-based;
- tenant-scoped;
- read-only by default;
- masked;
- audited;
- revocable.

---

# Part XII — API and Event Coverage

## 66. Integration Hub APIs

The pack shall define APIs for:

- canonical operation submission;
- operation status;
- retry;
- cancellation;
- evidence;
- Connector Definitions;
- Connector Instances;
- validation;
- certification;
- activation;
- suspension;
- routing policies;
- mappings;
- callbacks;
- file batches;
- reconciliation;
- health.

---

## 67. API Standards

APIs shall use:

- REST;
- OpenAPI;
- standard errors;
- tenant validation;
- authentication;
- authorization;
- idempotency;
- optimistic concurrency where required;
- bounded pagination;
- correlation;
- audit.

---

## 68. Integration Events

The pack shall define events such as:

```text
IntegrationOperationCreated
IntegrationOperationSubmitted
IntegrationOperationCompleted
IntegrationOperationFailed
IntegrationOperationCancelled
IntegrationCallbackReceived
IntegrationCallbackRejected
IntegrationFileBatchReceived
IntegrationFileBatchCompleted
ConnectorValidated
ConnectorCertified
ConnectorActivated
ConnectorDegraded
ConnectorSuspended
RoutingPolicyChanged
IntegrationReconciliationCompleted
IntegrationReconciliationExceptionDetected
```

---

## 69. Domain Event Separation

Integration events describe integration facts.

Domain events describe business facts.

Example:

```text
IntegrationOperationCompleted
→ Payment Context validates normalized result
→ PaymentConfirmed
```

The Integration Hub shall not publish `PaymentConfirmed` because it does not own Payment business state.

---

# Part XIII — Persistence Coverage

## 70. Suggested Schema

Recommended PostgreSQL schema:

```text
integration_hub
```

If deployment or scale later requires separation, modules may move to distinct schemas or services while preserving ownership.

---

## 71. Core Tables

The pack shall define persistence for:

- canonical_operation_definition;
- integration_operation;
- integration_attempt;
- connector_definition;
- connector_version;
- connector_instance;
- routing_policy;
- routing_decision;
- mapping_artifact;
- mapping_version;
- callback_receipt;
- file_batch;
- file_batch_item;
- integration_evidence;
- provider_reference;
- reconciliation_run;
- reconciliation_item;
- connector_health;
- integration_transition;
- integration_idempotency;
- integration_outbox.

---

## 72. Relational versus JSON

Relational fields shall be used for:

- identifiers;
- Tenant ID;
- operation name;
- status;
- provider;
- connector;
- mapping version;
- timestamps;
- correlation;
- retry count;
- classification;
- reconciliation state.

JSON may be used for:

- versioned canonical request payload;
- versioned normalized result;
- provider evidence reference metadata;
- mapping warnings;
- connector-specific non-secret configuration.

JSON shall not hide lifecycle, tenant, provider, status, or critical references.

---

## 73. Transaction Boundaries

A local Integration Hub transaction may include:

- operation state change;
- attempt state change;
- transition record;
- idempotency result;
- evidence reference;
- outbox event.

External provider calls shall not occur inside a long-held database transaction.

---

# Part XIV — Observability Coverage

## 74. Metrics

Required metric categories:

- operation count;
- success;
- failure;
- latency;
- retry;
- timeout;
- circuit state;
- callback count;
- callback rejection;
- file batch;
- queue age;
- rate limiting;
- reconciliation exceptions;
- connector health;
- provider availability.

---

## 75. Dimensions

Metrics may be grouped by:

- environment;
- connector;
- provider;
- operation;
- status;
- error category;
- jurisdiction;
- tenant where allowed.

High-cardinality business identifiers shall not be metric labels.

---

## 76. Logging

Logs shall include:

- operation ID;
- connector;
- provider;
- duration;
- status;
- retry count;
- normalized error;
- correlation;
- tenant-safe reference.

Logs shall exclude:

- credentials;
- payment data;
- government identifiers;
- medical data;
- full provider payloads;
- unrestricted files.

---

## 77. Tracing

Tracing shall connect:

- domain request;
- Integration Hub operation;
- routing;
- mapping;
- provider call;
- callback;
- owning-domain result;
- reconciliation.

---

## 78. Dashboards

Required dashboards:

- Integration Overview;
- Connector Health;
- Provider Health;
- Operation Latency;
- Error and Retry;
- Callback Security;
- File Ingestion;
- Payment Integrations;
- Claims Service Integrations;
- Regulatory Integrations;
- Reconciliation;
- Tenant Impact.

---

# Part XV — Reconciliation Coverage

## 79. Reconciliation Principle

Material integrations shall not rely only on immediate provider responses.

Independent reconciliation is required for:

- payments;
- refunds;
- bank settlement;
- accounting export;
- regulatory submission;
- policy registry;
- claims service assignment;
- digital signature;
- document delivery;
- file batches;
- legacy synchronization.

---

## 80. Reconciliation Record

A reconciliation record shall preserve:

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

## 81. Reconciliation Outcome

Recommended outcomes:

```text
MATCHED
MATCHED_WITH_TOLERANCE
EXCEPTION
FAILED
RESOLVED
```

---

## 82. No Silent Correction

Reconciliation shall not directly mutate owning-domain state.

A mismatch shall create:

- exception;
- alert;
- evidence;
- manual task or owned-domain command;
- resolution audit.

---

# Part XVI — Testing Coverage

## 83. Test Levels

The Integration Hub pack shall define:

- unit tests;
- mapping tests;
- connector tests;
- repository tests;
- API contract tests;
- event contract tests;
- component tests;
- provider-simulator tests;
- callback-security tests;
- file-ingestion tests;
- resilience tests;
- performance tests;
- reconciliation tests;
- migration tests;
- end-to-end tests.

---

## 84. Provider Simulators

Provider simulators shall support:

- success;
- delayed success;
- retryable failure;
- permanent failure;
- timeout;
- malformed response;
- duplicate callback;
- out-of-order callback;
- invalid signature;
- rate limit;
- partial result;
- settlement mismatch.

---

## 85. Architecture Fitness Functions

Automated controls shall verify:

1. domain modules contain no external-provider clients.
2. provider-specific data types remain outside domain packages.
3. secrets are referenced and never stored in domain persistence.
4. Integration Hub cannot write other contexts’ business tables.
5. every operation defines timeout, retry, idempotency, classification, and evidence policy.
6. callbacks require authentication and replay protection.
7. connector and mapping versions are preserved.
8. integration status does not replace domain status.
9. external errors are normalized.
10. financial and regulatory operations support reconciliation.
11. manual intervention uses owned commands.
12. tenant context is mandatory.
13. provider routing is versioned and auditable.
14. file ingestion preserves hash and batch ID.
15. outbox and local state commit atomically.
16. OpenAPI exists for management and execution APIs.
17. events use the standard envelope.
18. sensitive data is excluded from logs and unrestricted events.
19. connector health is observable.
20. retry does not create duplicate external side effects.

---

# Part XVII — Operations Coverage

## 86. Runbooks

The pack shall require runbooks for:

- provider outage;
- authentication failure;
- credential rotation failure;
- callback verification failure;
- duplicate callback;
- retry storm;
- circuit breaker open;
- queue backlog;
- rate-limit exhaustion;
- mapping error;
- file batch rejection;
- reconciliation exception;
- regulatory rejection;
- payment mismatch;
- legacy-system outage;
- tenant credential incident.

---

## 87. Operational Controls

Operations shall be able to:

- inspect operation state;
- inspect evidence;
- retry eligible operation;
- cancel eligible operation;
- suspend Connector Instance;
- change routing under approval;
- quarantine callback;
- quarantine file;
- resolve reconciliation exception;
- view health;
- apply support-session controls.

Operations shall not edit domain business tables.

---

## 88. Service-Level Categories

Operations may classify integrations as:

```text
CRITICAL_SYNCHRONOUS
CRITICAL_ASYNCHRONOUS
IMPORTANT
BEST_EFFORT
BATCH
```

Each category defines:

- availability objective;
- latency objective;
- alerting;
- retry;
- recovery;
- support;
- reconciliation.

---

# Part XVIII — Migration and Coexistence Coverage

## 89. Existing Integration Inventory

Before implementation, inventory:

- provider;
- endpoint;
- protocol;
- owner;
- purpose;
- payload;
- authentication;
- credentials;
- volume;
- frequency;
- timeout;
- retry;
- failure handling;
- data classification;
- consumers;
- criticality;
- contract expiry.

---

## 90. Migration Pattern

Recommended migration steps:

1. identify point-to-point integration;
2. define canonical operation;
3. implement connector;
4. implement mapping;
5. create simulator and tests;
6. run shadow comparison;
7. move one tenant or channel;
8. reconcile;
9. retire direct connection;
10. monitor.

---

## 91. Coexistence

During coexistence:

- one business owner remains authoritative;
- provider references are preserved;
- duplicate requests are prevented;
- callbacks are deduplicated;
- routing is explicit;
- reporting identifies source;
- reconciliation covers old and new paths;
- rollback is possible.

---

# Part XIX — Delivery Coverage

## 92. Initial Delivery Sequence

Recommended sequence:

```text
Phase 0 — Foundation Alignment
Phase 1 — Canonical Operation and Connector Framework
Phase 2 — Mapping and Provider Simulators
Phase 3 — Inbound Callback and File Intake
Phase 4 — Routing, Resilience, and Idempotency
Phase 5 — Security and Tenant Controls
Phase 6 — Insurance Motor Integrations
Phase 7 — Reconciliation and Operations
Phase 8 — Production Provider Certification
```

---

## 93. First Proving Slice

The first proving slice should implement:

```text
Insurance Proposal
→ VerifyVehicle canonical operation
→ Integration Hub routing
→ vehicle-provider simulator
→ normalized result
→ Proposal records match or discrepancy
```

This slice proves:

- domain ownership;
- canonical contract;
- connector;
- mapping;
- routing;
- timeout;
- retry;
- evidence;
- audit;
- tracing;
- testing.

---

## 94. Initial Motor Connector Set

Recommended first connector simulators:

- vehicle verification;
- Payment provider;
- repair assessment;
- email;
- digital signature;
- motor registry;
- accounting export.

---

## 95. Delivery Exit Criteria

The initial Integration Hub implementation is ready for insurance development when:

- one canonical operation is versioned;
- one Connector Definition is implemented;
- one Connector Instance is tenant-scoped;
- one mapping is versioned;
- provider simulator works;
- timeout and retry work;
- idempotency works;
- callback verification works;
- integration evidence is queryable;
- OpenAPI is published;
- events are published through outbox;
- metrics and traces exist;
- architecture fitness functions pass;
- provider-specific code is absent from insurance domain modules.

---

# Part XX — Non-Goals

## 96. Business Orchestration

The Integration Hub is not a replacement for business workflows.

Temporal or domain application services coordinate business processes.

The Integration Hub coordinates connector-level execution only.

---

## 97. Enterprise Service Bus Recreation

The Integration Hub shall not become:

- a central owner of all business logic;
- a universal database;
- a generic message broker abstraction;
- a place for cross-domain state;
- a hidden monolith of transformations.

---

## 98. Master Data Ownership

The Integration Hub does not own:

- customer master;
- Party;
- Product;
- Policy;
- Claim;
- provider business records as canonical enterprise records.

It stores integration references and evidence.

---

## 99. General Ledger

The Integration Hub may transport accounting facts.

It does not own enterprise accounting journals.

---

## 100. Product Authoring

The Integration Hub does not author Product or Coverage definitions.

It may expose canonical capability references used by Product Studio.

---

## 101. Uncontrolled Dynamic Code

Mapping and routing extensibility shall be governed.

The initial implementation shall not allow arbitrary unreviewed code execution from metadata.

---

# Part XXI — Cross-Pack Consistency Requirements

## 102. Foundation Consistency

The Integration Hub shall reuse:

- Foundation tenant context;
- Identity;
- authorization;
- error structure;
- audit;
- secrets;
- OpenTelemetry;
- PostgreSQL;
- Kafka;
- Temporal;
- file storage.

---

## 103. Product Studio Consistency

Product Studio may reference canonical operation IDs.

It shall not contain:

- provider endpoints;
- credentials;
- provider payload fields;
- connector-specific retry rules.

---

## 104. Metadata Runtime Consistency

Metadata Runtime may resolve approved integration-policy metadata.

It shall not bypass Integration Hub execution or secrets controls.

---

## 105. Insurance Domain Consistency

Insurance domains:

- create canonical integration intent;
- validate business authority;
- apply normalized results;
- own business transitions;
- publish domain events.

The Integration Hub:

- selects provider;
- executes connector;
- normalizes response;
- preserves evidence;
- publishes integration events.

---

## 106. API and Event Consistency

The Integration Hub shall follow the platform-wide:

- REST conventions;
- OpenAPI standards;
- standard error model;
- event envelope;
- Tenant ID rules;
- correlation rules;
- idempotency rules;
- compatibility rules.

---

## 107. Security Consistency

The Integration Hub shall follow the platform-wide:

- data classification;
- support-session controls;
- secret management;
- encryption;
- Legal Hold;
- retention;
- logging restrictions;
- incident response.

---

# Part XXII — Coverage Matrix

## 108. Architecture Coverage Matrix

| Area | Required Document |
|---|---|
| Scope, dependencies, gaps, and pack structure | 00 |
| Vision, principles, and non-goals | 01 |
| Capabilities, modules, deployment, persistence ownership | 02 |
| Canonical requests, results, executions, attempts, evidence | 03 |
| Connector definitions, instances, versions, certification | 04 |
| Mapping artifacts, runtime, validation, versioning | 05 |
| Partner APIs, callbacks, events, polling, file intake | 06 |
| Synchronous, asynchronous, batch, workflow coordination | 07 |
| Routing, timeout, retry, circuit breaker, rate limit, idempotency | 08 |
| Authentication, secrets, tenant isolation, data residency | 09 |
| REST APIs, OpenAPI, events, errors, compatibility | 10 |
| Metrics, tracing, support, reconciliation, runbooks | 11 |
| Unit, contract, simulator, security, resilience, performance tests | 12 |
| Implementation phases, backlog, milestones, production rollout | 13 |

---

## 109. Implementation Coverage Matrix

| Capability | Initial Release | Later Expansion |
|---|---|---|
| Canonical operations | Yes | expanded catalogue |
| REST connector | Yes | advanced variants |
| Callback gateway | Yes | multi-provider scale |
| File intake | Basic | complex batch ecosystems |
| Mapping runtime | Versioned deterministic mappings | visual authoring |
| Provider routing | tenant and operation | cost and advanced failover |
| Retry and circuit breaker | Yes | adaptive operations |
| Rate limiting | Yes | multi-level policy |
| Secret references | Yes | advanced rotation automation |
| Reconciliation | critical operations | broader provider coverage |
| Provider simulator | Yes | certification library |
| Support console | basic operational APIs | dedicated UI |
| Dynamic connector marketplace | No | possible future capability |
| Autonomous AI routing | No | governed future evaluation |

---

# Part XXIII — Risks

## 110. Architecture Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-SCP-001 | Domain services call providers directly | tight coupling and credential spread | architecture checks |
| INTHUB-SCP-002 | Hub owns business state | ownership corruption | explicit system-of-record matrix |
| INTHUB-SCP-003 | Provider payloads become canonical | vendor lock-in | anti-corruption mappings |
| INTHUB-SCP-004 | Retry duplicates side effects | financial or legal loss | idempotency |
| INTHUB-SCP-005 | Callback bypasses validation | incorrect domain state | verified callback and owned command |
| INTHUB-SCP-006 | Tenant credentials are mixed | cross-tenant breach | tenant-scoped Connector Instances |
| INTHUB-SCP-007 | Mapping changes silently | data corruption | versioning and evidence |
| INTHUB-SCP-008 | Hub becomes transformation monolith | delivery and ownership risk | modular capability architecture |
| INTHUB-SCP-009 | Reconciliation is deferred | undetected drift | first-class coverage |
| INTHUB-SCP-010 | Secrets enter metadata | security incident | secret references only |
| INTHUB-SCP-011 | Provider outage spreads internally | platform degradation | resilience controls |
| INTHUB-SCP-012 | Initial scope includes too many real vendors | delayed implementation | simulators first |

---

## 111. Delivery Risks

- connector framework built without a proving domain use case;
- Product Studio references unstable integration capabilities;
- canonical operation catalogue becomes too generic;
- partner and provider requirements are mixed;
- provider certification is treated as manual documentation only;
- operations tooling is delayed;
- mapping test coverage is insufficient;
- file ingestion is underestimated;
- Callback Gateway becomes a public attack surface without dedicated controls;
- direct legacy synchronization creates conflicting authority;
- support teams lack evidence and retry tooling;
- provider-specific exceptions leak into internal APIs.

---

# Part XXIV — Decisions

## 112. Confirmed Scope Decisions

This document confirms:

1. Integration Hub is a separate architecture pack.
2. Integration Hub is a reusable enterprise-platform capability.
3. Internal domains use canonical integration operations.
4. Provider-specific code remains inside connectors.
5. Integration Hub owns connectors, mappings, routing, resilience, callbacks, files, evidence, and reconciliation support.
6. Domains own business authorization, interpretation, state, and events.
7. Integration Hub cannot write domain business tables.
8. Connector Instances are tenant-, environment-, and jurisdiction-aware.
9. Secrets are references to an approved secrets platform.
10. Integration statuses are separate from domain statuses.
11. Callbacks are authenticated, replay-protected, and idempotent.
12. Financial and regulatory operations require reconciliation.
13. Mapping and connector versions are preserved for every material execution.
14. REST and OpenAPI are the synchronous contract standard.
15. Kafka and transactional outbox are used for Integration Hub events.
16. Temporal may coordinate durable connector activity but does not own domain state.
17. PostgreSQL is the default persistence technology.
18. Provider simulators are required before production provider certification.
19. the first proving operation is motor vehicle verification.
20. the next document is `integration-hub/01-integration-hub-vision-and-principles.md`.

---

# Part XXV — Review and Approval

## 113. Review Questions

1. Is the Integration Hub boundary clear?
2. Are domain and connector responsibilities separated?
3. Does the proposed pack cover all required architecture areas?
4. Are partner, provider, financial, claims, regulatory, and legacy integrations included?
5. Are canonical operations sufficiently provider-neutral?
6. Are inbound and outbound patterns covered?
7. Are mapping and routing covered independently?
8. Are resilience and idempotency first-class?
9. Are secrets and tenant isolation sufficiently scoped?
10. Are APIs and events included?
11. Are reconciliation and operations included?
12. Are testing and provider simulators included?
13. Are migration and coexistence included?
14. Is the first motor proving slice appropriate?
15. Can the overall architecture freeze proceed after this pack is completed?

---

## 114. Approval Criteria

This document may move from `Draft` to `Review` when:

- pack structure;
- ownership;
- boundaries;
- integration categories;
- canonical operations;
- connectors;
- mappings;
- inbound;
- outbound;
- routing;
- resilience;
- idempotency;
- security;
- APIs;
- events;
- persistence;
- observability;
- reconciliation;
- testing;
- operations;
- migration;
- delivery;
- non-goals;
- cross-pack consistency;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Foundation Architect approves;
- Product Studio Architect approves;
- Metadata Runtime Architect approves;
- Insurance Domain Architect approves;
- Security Architect approves;
- Data Architect approves;
- API and Event Architects approve;
- Workflow Architect approves;
- Quality Architect approves;
- Operations Architect approves;
- Program Delivery Lead approves.

---

## 115. Completion Criteria for the Full Pack

The Integration Hub Architecture Pack is complete when:

1. all fourteen documents exist;
2. terminology is consistent;
3. ownership is unambiguous;
4. canonical model is defined;
5. connector and mapping models are implementation-ready;
6. inbound and outbound flows are documented;
7. routing, resilience, and idempotency are specified;
8. security, secrets, and tenant controls are specified;
9. APIs and events are catalogued;
10. persistence and transaction boundaries are defined;
11. observability and reconciliation are defined;
12. testing and provider simulators are defined;
13. delivery roadmap and first motor slice are defined;
14. cross-pack consistency audit passes;
15. forbidden direct-provider dependencies are covered by automated architecture checks;
16. architecture-review approval is recorded.

---

## 116. References

### 116.1 Project Architecture References

- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack;
- Insurance API and Event Catalogue;
- Insurance Integration Map;
- Regulatory, Security, and Audit Architecture;
- Insurance Test Strategy;
- Insurance Delivery Roadmap.

### 116.2 Technology References

- Java 21;
- Spring Boot;
- Spring Security;
- Spring Data;
- Spring Kafka;
- PostgreSQL;
- Redis;
- Kafka;
- Temporal Java SDK;
- OpenTelemetry;
- Flyway or Liquibase;
- Testcontainers;
- Resilience4j;
- Docker Compose;
- React;
- TypeScript;
- Mantine;
- OpenAPI and Swagger.

### 116.3 Architecture Reference Areas

- anti-corruption layers;
- enterprise integration patterns;
- connector architecture;
- canonical data models;
- resilient integration;
- callback security;
- idempotency;
- transactional outbox;
- reconciliation;
- tenant-aware integration;
- contract-first development.
