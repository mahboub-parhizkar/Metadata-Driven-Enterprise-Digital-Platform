# Integration Hub Connector and Provider Architecture
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-CPA-004  
Owner: Integration Hub Connector Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the Connector and Provider architecture for the Integration Hub.

It specifies how the platform shall:

- represent reusable connector implementations;
- configure tenant-scoped provider connections;
- isolate provider-specific libraries and payloads;
- manage connector versions;
- manage Connector Instances;
- validate and certify connectors;
- apply authentication and secret references;
- expose provider capabilities;
- handle callbacks;
- report connector and provider health;
- support routing;
- manage deployment isolation;
- support provider onboarding and retirement;
- preserve execution evidence;
- test connector behavior;
- support the first motor vehicle-verification provider simulator.

The architecture distinguishes clearly between:

1. **Connector Definition** — the reusable adapter capability;
2. **Connector Version** — a versioned implementation of the adapter;
3. **Connector Instance** — tenant-, environment-, jurisdiction-, and provider-account-specific configuration;
4. **Provider** — the external organization or system;
5. **Provider Endpoint** — one concrete endpoint or transfer location;
6. **Provider Account** — the commercial or technical account used by a tenant;
7. **Connector Certification** — evidence that a Connector Version and configuration are safe for use;
8. **Provider Health** — the observed external service condition;
9. **Connector Health** — the observed health of the adapter and its configuration.

This separation is required to prevent:

- one connector implementation per tenant;
- provider credentials in source code;
- provider DTO leakage into domain services;
- connector configuration becoming unversioned application properties;
- routing decisions being hidden inside adapter code;
- one provider outage affecting unrelated providers;
- callback verification being implemented inconsistently;
- connector releases bypassing certification;
- provider SDK dependencies spreading through the repository;
- tenant credentials being shared accidentally;
- provider account changes modifying historical evidence;
- connector health being confused with domain business status;
- connector adapters writing Integration Hub or domain tables directly;
- secret values being copied into Product Studio or Metadata Runtime;
- production endpoints being used in lower environments;
- unsupported provider behavior being treated as generic success.

---

## 2. Relationship to Other Documents

This document follows:

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`

It precedes:

1. `integration-hub/05-mapping-and-transformation-runtime.md`
2. `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
3. `integration-hub/07-outbound-integration-orchestration.md`
4. `integration-hub/08-routing-resilience-and-idempotency.md`
5. `integration-hub/09-security-secrets-and-tenant-isolation.md`
6. `integration-hub/10-integration-api-and-event-catalogue.md`
7. `integration-hub/11-observability-reconciliation-and-operations.md`
8. `integration-hub/12-integration-test-strategy.md`
9. `integration-hub/13-integration-hub-delivery-roadmap.md`

It aligns with:

- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

---

## 3. Audience

Primary readers include:

- Integration Hub Architects;
- Connector Platform Engineers;
- Provider Integration Engineers;
- Security Architects;
- API Architects;
- Event Architects;
- Operations Engineers;
- Platform Engineers;
- Domain Architects;
- Vendor Onboarding Teams;
- Quality Engineers;
- Delivery Managers;
- Architecture Review Boards.

---

## 4. Objectives

The connector architecture shall:

1. keep provider-specific code behind stable interfaces;
2. make connector implementations reusable;
3. make provider account configuration tenant-scoped;
4. keep raw secrets outside application persistence;
5. support versioning and certification;
6. support synchronous, callback, polling, event, and file capabilities;
7. support explicit health and degradation states;
8. support routing without embedding routing inside adapters;
9. support controlled deployment and rollback;
10. support provider simulators;
11. support independent testing;
12. preserve evidence and historical version references;
13. support future connector extraction;
14. support multiple providers per canonical operation;
15. support the first `VerifyVehicle` implementation.

---

# Part I — Core Concepts

## 5. Provider

A Provider represents an external organization, institution, network, or system that exposes one or more integration capabilities.

Examples:

- payment processor;
- vehicle registry;
- repair network;
- digital-signature provider;
- identity-verification service;
- notification provider;
- accounting platform;
- regulatory authority;
- legacy policy system.

Canonical fields:

```text
providerId
providerCode
displayName
providerType
jurisdictions
dataProcessingLocations
supportContacts
commercialOwner
technicalOwner
status
```

---

## 6. Provider Status

Recommended values:

```text
PROSPECTIVE
ONBOARDING
ACTIVE
DEGRADED
SUSPENDED
OFFBOARDING
RETIRED
```

Provider status is an enterprise relationship status.

It does not replace Connector Instance health or execution status.

---

## 7. Connector Definition

A Connector Definition describes a reusable adapter family.

Canonical fields:

```text
connectorDefinitionId
connectorCode
displayName
providerType
connectorCategory
supportedCanonicalOperations
supportedExecutionModes
supportedAuthenticationMethods
supportedCallbackTypes
supportedFileModes
configurationSchemaReference
implementationOwner
status
```

---

## 8. Connector Version

A Connector Version is an immutable released implementation.

Canonical fields:

```text
connectorVersionId
connectorDefinitionId
semanticVersion
artifactReference
sourceCommit
buildReference
supportedOperationVersions
supportedProviderApiVersions
configurationSchemaVersion
callbackContractVersions
releasedAt
status
certificationStatus
```

---

## 9. Connector Instance

A Connector Instance applies one Connector Version to a tenant and provider account.

Canonical fields:

```text
connectorInstanceId
tenantId
connectorVersionId
providerId
providerAccountReference
environment
jurisdictionScope
productScope
channelScope
operationScope
endpointConfiguration
secretReferences
resiliencePolicyReferences
rateLimitPolicyReference
dataResidencyPolicyReference
effectiveInterval
status
aggregateVersion
```

---

## 10. Provider Endpoint

A Provider Endpoint describes one concrete external interaction target.

Examples:

- API base URL;
- callback target alias;
- secure transfer location;
- event subscription;
- regional endpoint;
- sandbox endpoint.

Canonical fields:

```text
providerEndpointId
providerId
environment
region
endpointType
addressReference
certificateReference
supportedOperations
status
effectiveInterval
```

The endpoint address may be encrypted or stored as approved configuration metadata.

Secret values remain in the secrets platform.

---

## 11. Provider Account Reference

A Provider Account Reference identifies the account or merchant relationship used by a tenant.

Canonical fields:

```text
providerAccountReferenceId
tenantId
providerId
accountAlias
accountType
externalAccountReference
currencyScope
jurisdictionScope
secretReferenceIds
status
effectiveInterval
```

The account reference does not contain raw credentials.

---

## 12. Connector Capability

A Connector Capability describes what a Connector Version can do.

Canonical fields:

```text
capabilityId
connectorVersionId
operationName
operationVersionRange
executionModes
callbackTypes
fileFormats
maximumPayloadSize
supportedCurrencies
supportedJurisdictions
knownLimitations
```

---

# Part II — Connector Type Model

## 13. Connector Categories

Recommended categories:

```text
HTTP_API
WEBHOOK
EVENT_FEED
FILE_TRANSFER
PAYMENT
DOCUMENT_SIGNATURE
NOTIFICATION
REGULATORY
LEGACY_SYSTEM
SIMULATOR
```

A connector may support more than one execution mode.

---

## 14. HTTP API Connector

Responsibilities:

- build provider request;
- apply authentication;
- invoke endpoint;
- parse response;
- extract provider reference;
- classify provider errors;
- report health.

It shall not:

- own routing;
- own canonical mapping definitions;
- own domain state;
- store secrets.

---

## 15. Webhook Connector

Responsibilities:

- define callback verification;
- define event identifiers;
- define replay window;
- parse callback;
- extract provider reference;
- classify callback type;
- report callback capability.

Inbound processing remains in the Inbound Gateway.

---

## 16. Event Feed Connector

Responsibilities:

- subscribe to approved external event source;
- verify source identity;
- decode provider event;
- extract event identity;
- map external event categories;
- expose checkpoint behavior.

External events remain untrusted until normalized and validated.

---

## 17. File Transfer Connector

Responsibilities:

- establish secure file transfer;
- list or receive files;
- verify source;
- preserve transfer metadata;
- hand off files to File and Batch Processing;
- expose acknowledgment behavior.

It does not parse business records directly unless the connector contract explicitly delegates to the Mapping module.

---

## 18. Payment Connector

Responsibilities may include:

- tokenized payment-method use;
- authorization;
- capture;
- reversal;
- refund;
- status query;
- settlement report retrieval;
- callback verification.

Payment Connector code shall not own Payment business state.

---

## 19. Document Signature Connector

Responsibilities may include:

- create signature request;
- add signer references;
- retrieve status;
- cancel request;
- verify callback;
- retrieve signed artifact;
- retrieve provider evidence.

Signed business documents remain owned by the Document capability.

---

## 20. Notification Connector

Responsibilities may include:

- send email;
- send SMS;
- query delivery status;
- receive provider delivery callback;
- expose provider throttling.

Notification intent and template ownership remain outside the connector.

---

## 21. Regulatory Connector

Responsibilities may include:

- submit report;
- query submission;
- retrieve acknowledgment;
- submit correction;
- transfer signed file;
- preserve external submission reference.

Regulatory approval remains outside the connector.

---

## 22. Legacy-System Connector

Responsibilities may include:

- read historical record;
- submit controlled synchronization;
- receive legacy status;
- export batch;
- support cutover and rollback.

Authority between legacy and target systems must remain explicit.

---

## 23. Simulator Connector

A Simulator Connector reproduces provider behavior under test.

It shall support configurable:

- success;
- delayed success;
- failure;
- timeout;
- malformed response;
- duplicate callback;
- invalid signature;
- rate limit;
- partial result;
- reconciliation mismatch.

Simulators are first-class test assets, not temporary mocks.

---

# Part III — Connector Contract

## 24. Connector Execution Contract

The connector contract shall expose provider-neutral adapter methods.

Illustrative interface:

```java
public interface ConnectorExecutor {
    ConnectorExecutionResult execute(
        ConnectorExecutionContext context,
        ProviderRequest request
    );
}
```

The actual implementation may separate synchronous, asynchronous, callback, and file capabilities.

---

## 25. Connector Execution Context

Representative fields:

```text
tenantId
operationId
attemptId
connectorInstanceId
connectorVersion
providerId
endpointReference
authenticationContext
timeoutBudget
correlationId
classification
```

The context does not include raw domain aggregates.

---

## 26. Provider Request

A Provider Request is the provider-targeted output of request mapping.

It may include:

```text
headers
queryParameters
pathParameters
body
fileReferences
contentType
requestSignatureMetadata
```

Provider Request is internal to the Integration Hub.

---

## 27. Connector Execution Result

Canonical fields:

```text
transportStatus
providerStatus
providerReference
providerResponse
providerOccurredAt
retryHints
rateLimitHints
healthHints
```

The Mapping module transforms provider response into the Canonical Result.

---

## 28. Connector Error Contract

A connector shall return structured provider error data.

Canonical fields:

```text
providerErrorCode
providerCategory
providerMessageReference
transportStatus
retryAfter
authenticationFailure
rateLimited
timeout
unknownOutcome
```

The connector shall not throw unclassified provider exceptions across the adapter boundary.

---

## 29. Callback Verification Contract

Illustrative interface:

```java
public interface CallbackVerifier {
    CallbackVerificationResult verify(
        ConnectorInstanceReference connectorInstance,
        CallbackRequest callback
    );
}
```

The result may contain:

```text
authenticated
signatureValid
timestampValid
replayToken
providerEventId
providerReference
callbackType
failureReason
```

---

## 30. Connector Health Contract

Illustrative interface:

```java
public interface ConnectorHealthProbe {
    ConnectorHealthResult probe(ConnectorInstanceReference connectorInstance);
}
```

Health probes must avoid material side effects.

---

# Part IV — Connector Lifecycle

## 31. Connector Definition Lifecycle

Recommended statuses:

```text
DRAFT
REVIEW
APPROVED
ACTIVE
DEPRECATED
RETIRED
```

---

## 32. Connector Version Lifecycle

Recommended statuses:

```text
BUILDING
VALIDATION_PENDING
VALIDATED
CERTIFICATION_PENDING
CERTIFIED
RELEASED
DEPRECATED
REVOKED
RETIRED
```

---

## 33. Connector Instance Lifecycle

Recommended statuses:

```text
DRAFT
CONFIGURATION_PENDING
VALIDATION_PENDING
READY
ACTIVE
DEGRADED
SUSPENDED
EXPIRED
RETIRED
```

---

## 34. Connector Instance State Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> CONFIGURATION_PENDING
    CONFIGURATION_PENDING --> VALIDATION_PENDING
    VALIDATION_PENDING --> READY
    VALIDATION_PENDING --> CONFIGURATION_PENDING
    READY --> ACTIVE
    ACTIVE --> DEGRADED
    DEGRADED --> ACTIVE
    ACTIVE --> SUSPENDED
    DEGRADED --> SUSPENDED
    SUSPENDED --> ACTIVE
    ACTIVE --> EXPIRED
    SUSPENDED --> RETIRED
    EXPIRED --> RETIRED
```

---

## 35. Activation Preconditions

A Connector Instance may be activated only when:

- Connector Version is released and certified;
- configuration schema validates;
- provider account is active;
- endpoint is valid;
- secret references resolve;
- credential validation succeeds;
- connectivity test succeeds;
- mapping versions are active;
- routing eligibility is configured;
- resilience policies exist;
- data-residency rules pass;
- callback or file setup is validated where required;
- operations runbook exists;
- support ownership exists.

---

## 36. Suspension

Suspension may be triggered by:

- security incident;
- credential compromise;
- repeated authentication failure;
- provider outage;
- contract termination;
- data-residency breach;
- mapping defect;
- callback verification failure;
- operational approval.

Suspension shall be auditable and reversible only through an authorized command.

---

## 37. Retirement

Retirement requires:

- no new routing;
- active operations reviewed;
- callback path disabled safely;
- files and acknowledgments reconciled;
- evidence retention preserved;
- secrets revoked;
- provider account offboarded;
- historical references preserved.

---

# Part V — Versioning

## 38. Semantic Versioning

Connector Versions should use:

```text
MAJOR.MINOR.PATCH
```

Suggested meaning:

- MAJOR — incompatible connector contract or provider behavior change;
- MINOR — backward-compatible capability addition;
- PATCH — compatible defect or security fix.

---

## 39. Version Compatibility

A Connector Version shall declare compatibility with:

- Canonical Operation Versions;
- Mapping Runtime version;
- callback contract versions;
- provider API versions;
- configuration schema version;
- Java runtime and platform baseline.

---

## 40. Historical Evidence

Every Integration Attempt preserves the exact Connector Version used.

Upgrading a Connector Instance affects only new eligible attempts unless an explicit retry policy allows a newer version.

---

## 41. Version Upgrade

Upgrade steps:

1. validate new Connector Version;
2. certify supported operations;
3. validate mappings;
4. create or update Connector Instance version;
5. run shadow or test traffic;
6. activate for selected tenant scope;
7. monitor;
8. expand rollout;
9. retire old version when safe.

---

## 42. Emergency Patch

An emergency patch still requires:

- build provenance;
- targeted tests;
- security review;
- release evidence;
- rollback;
- post-release full certification.

---

# Part VI — Provider Onboarding

## 43. Onboarding Stages

Recommended stages:

```text
DISCOVERY
DUE_DILIGENCE
CONTRACTING
TECHNICAL_DESIGN
CONNECTOR_BUILD
MAPPING_BUILD
SANDBOX_TEST
SECURITY_REVIEW
CERTIFICATION
PRODUCTION_CONFIGURATION
CONTROLLED_ACTIVATION
```

---

## 44. Discovery

Discovery captures:

- business capability;
- provider owner;
- supported operations;
- environments;
- API or file documentation;
- authentication;
- callback behavior;
- rate limits;
- data processing locations;
- support model;
- service objectives;
- versioning policy;
- reconciliation capability.

---

## 45. Technical Design

Technical design defines:

- Connector Definition;
- canonical operation compatibility;
- provider API version;
- request and response mappings;
- error mapping;
- callback mapping;
- evidence policy;
- timeout and retry policy;
- idempotency;
- health probe;
- certification tests.

---

## 46. Security Review

Security review includes:

- provider identity;
- credential method;
- certificate management;
- secret rotation;
- encryption;
- callback verification;
- replay protection;
- data classification;
- data minimization;
- processing location;
- retention;
- incident contacts.

---

## 47. Production Configuration

Production setup creates:

- Provider;
- Provider Endpoint;
- Provider Account Reference;
- Connector Instance;
- secret references;
- routing eligibility;
- rate limits;
- resilience policies;
- monitoring;
- support contacts.

---

# Part VII — Provider Capability Catalogue

## 48. Capability Registration

Provider capabilities shall be registered explicitly.

Example:

```text
Provider: VehicleDataProviderA
Capability: VerifyVehicle
Canonical Operation Versions: 1
Execution Mode: SYNCHRONOUS
Jurisdictions: CA-BC
Maximum Payload: 64 KB
Authentication: SIGNED_TOKEN
Callback: NONE
Reconciliation: OPTIONAL
```

---

## 49. Known Limitations

Known limitations shall be recorded.

Examples:

- does not support older vehicle years;
- no callback in sandbox;
- status query available only after five minutes;
- one currency per provider account;
- regional endpoint required;
- maximum file size;
- no idempotency support;
- provider reference changes after correction.

---

## 50. Capability Changes

A capability change requires review when it affects:

- canonical operation compatibility;
- mapping;
- security;
- timeout;
- retry;
- rate limit;
- evidence;
- reconciliation;
- provider account.

---

# Part VIII — Authentication and Secrets

## 51. Authentication Configuration

Supported categories may include:

```text
API_KEY
SIGNED_TOKEN
CLIENT_CREDENTIALS
MUTUAL_CERTIFICATE
PRIVATE_KEY_SIGNATURE
SIGNED_MESSAGE
SECURE_FILE_CREDENTIAL
```

---

## 52. Secret Reference Model

A Connector Instance stores:

```text
secretReferenceId
secretPurpose
secretVersionReference
activationTime
expiryTime
rotationState
```

It never stores raw values.

---

## 53. Secret Resolution Boundary

Only approved connector-execution infrastructure may resolve secret values.

Routing and Mapping modules receive no raw secret values.

---

## 54. Rotation

Rotation flow:

```mermaid
sequenceDiagram
    autonumber
    participant Ops as Operations
    participant Secrets as Secrets Platform
    participant Hub as Connector Management
    participant Connector as Connector Runtime
    participant Provider as Provider

    Ops->>Secrets: Create next secret version
    Ops->>Hub: Register next reference
    Hub->>Connector: Validate next credential
    Connector->>Provider: Non-material validation
    Provider-->>Connector: Validation result
    Connector-->>Hub: Credential valid
    Hub->>Hub: Schedule activation
    Hub->>Secrets: Resolve new version at activation
    Hub->>Hub: Retire previous reference after overlap
```

---

## 55. Authentication Failure

Authentication failures shall:

- classify as security or configuration error;
- avoid uncontrolled retries;
- update Connector Health;
- trigger alert;
- preserve evidence;
- potentially suspend Connector Instance after threshold.

---

# Part IX — Endpoint and Environment Isolation

## 56. Environment Separation

Connector Instances are environment-specific.

Production credentials and endpoints shall not be used in:

- local;
- development;
- test;
- performance;
- migration;

unless explicitly approved for a provider sandbox or certification environment.

---

## 57. Regional Endpoints

A provider may expose regional endpoints.

Routing and Connector Instance configuration must preserve:

- region;
- data-processing location;
- jurisdiction;
- tenant policy;
- failover eligibility.

---

## 58. Endpoint Validation

Validation includes:

- allowed protocol;
- hostname policy;
- certificate;
- DNS;
- allowlist;
- timeout;
- health probe;
- environment match;
- data-residency policy.

---

## 59. Dynamic Endpoint Restrictions

Arbitrary user-supplied endpoints are prohibited.

Endpoints are approved configuration owned by Connector Management.

---

# Part X — Connector Health

## 60. Connector Health versus Provider Health

Connector Health measures:

- configuration validity;
- credential validity;
- mapping compatibility;
- adapter availability;
- internal error rate.

Provider Health measures:

- external service availability;
- latency;
- throttling;
- provider errors;
- callback behavior.

They may differ.

---

## 61. Connector Health Status

Recommended values:

```text
HEALTHY
DEGRADED
AUTHENTICATION_FAILURE
CONFIGURATION_INVALID
MAPPING_INCOMPATIBLE
RATE_LIMITED
UNAVAILABLE
SUSPENDED
UNKNOWN
```

---

## 62. Health Evidence

Health evaluation may use:

- passive operation metrics;
- active non-material probes;
- provider status feed;
- authentication validation;
- callback failure rate;
- error rate;
- latency;
- rate-limit headers;
- reconciliation exceptions.

---

## 63. Health State Diagram

```mermaid
stateDiagram-v2
    [*] --> UNKNOWN
    UNKNOWN --> HEALTHY
    HEALTHY --> DEGRADED
    DEGRADED --> HEALTHY
    DEGRADED --> RATE_LIMITED
    DEGRADED --> UNAVAILABLE
    HEALTHY --> AUTHENTICATION_FAILURE
    AUTHENTICATION_FAILURE --> HEALTHY
    AUTHENTICATION_FAILURE --> SUSPENDED
    UNAVAILABLE --> HEALTHY
    RATE_LIMITED --> HEALTHY
    UNAVAILABLE --> SUSPENDED
    SUSPENDED --> HEALTHY
```

---

## 64. Health and Routing

Routing may exclude Connector Instances when:

- suspended;
- expired;
- configuration invalid;
- authentication failure;
- data-residency mismatch;
- unsupported operation;
- circuit open;
- provider unavailable.

Degraded connectors may remain eligible according to policy.

---

# Part XI — Callback Capability

## 65. Callback Registration

A Connector Version declares callback capabilities:

```text
callbackType
callbackContractVersion
verificationMethod
providerEventIdLocation
providerReferenceLocation
timestampLocation
signatureLocation
replayWindow
maximumPayloadSize
```

---

## 66. Callback Endpoint Strategy

Callback endpoints may be:

- shared by connector family;
- dedicated by provider;
- dedicated by Connector Instance;
- tokenized by callback registration.

The endpoint strategy must not reveal secrets or tenant-sensitive information.

---

## 67. Callback Secret Separation

Callback verification secrets may differ from outbound credentials.

They require independent references and rotation.

---

## 68. Callback Compatibility

Connector upgrades must preserve active callback compatibility or provide dual callback support during transition.

---

# Part XII — File Capability

## 69. File Connector Capability

A Connector Version may declare:

```text
direction
fileFormat
encoding
compression
encryption
namingConvention
schemaVersion
maximumFileSize
acknowledgmentPattern
duplicateDetectionPattern
```

---

## 70. File Transfer Evidence

Preserve:

- source;
- destination;
- transfer time;
- file name;
- file hash;
- transfer reference;
- connector version;
- account reference;
- acknowledgment;
- retry history.

---

## 71. File Security

File connectors require:

- secure transport;
- malware scan;
- encryption;
- sender verification;
- naming validation;
- size limits;
- quarantine;
- retention;
- Legal Hold support.

---

# Part XIII — Connector Deployment

## 72. In-Process Connector

An in-process connector runs in the Integration Hub deployable.

Suitable when:

- dependency footprint is small;
- scale is moderate;
- security boundary is acceptable;
- release cadence aligns;
- provider SDK is stable.

---

## 73. Isolated Connector Worker

A connector may run in an isolated worker when:

- provider SDK conflicts;
- high throughput;
- high memory or CPU;
- enhanced network isolation;
- regional deployment;
- separate certification;
- separate release cadence.

The connector contract remains stable.

---

## 74. Dedicated Security Zone

Some connectors may require:

- dedicated egress;
- dedicated certificates;
- separate subnet;
- restricted operator access;
- separate audit stream;
- regional deployment.

---

## 75. Deployment Selection

```mermaid
flowchart TD
    Start["Assess Connector"]
    SDK["Provider SDK conflict?"]
    Security["Special security or residency?"]
    Scale["Independent scale?"]
    InProcess["In-process Connector"]
    Worker["Isolated Connector Worker"]
    Zone["Dedicated Security Zone"]

    Start --> SDK
    SDK -- Yes --> Worker
    SDK -- No --> Security
    Security -- Yes --> Zone
    Security -- No --> Scale
    Scale -- Yes --> Worker
    Scale -- No --> InProcess
```

---

# Part XIV — Provider Routing Inputs

## 76. Routing Inputs Exposed by Connector Management

Connector Management exposes:

- active status;
- supported operations;
- tenant scope;
- jurisdiction;
- product and channel scope;
- currency;
- execution mode;
- health;
- rate-limit state;
- effective interval;
- data residency;
- cost category;
- priority;
- fallback eligibility.

Routing owns the final decision.

---

## 77. No Routing Inside Connector

Connector adapters shall not choose:

- tenant;
- provider;
- alternate provider;
- account;
- region;
- mapping version.

They execute the Connector Instance selected by Routing and Execution.

---

# Part XV — Provider Offboarding

## 78. Offboarding Triggers

- contract termination;
- security concern;
- provider replacement;
- capability retirement;
- repeated service failure;
- jurisdiction exit;
- provider acquisition or shutdown.

---

## 79. Offboarding Steps

1. stop new routing;
2. identify in-flight Operations;
3. maintain callbacks for active references;
4. reconcile open items;
5. migrate or complete active requests;
6. revoke credentials;
7. archive evidence;
8. retire Connector Instances;
9. retire Connector Versions where applicable;
10. update operation capability catalogue;
11. communicate to consumers.

---

## 80. Historical Access

Historical operations remain queryable with:

- Provider;
- Connector Version;
- Mapping Version;
- Provider Reference;
- evidence.

Retirement does not remove historical traceability.

---

# Part XVI — Certification Architecture

## 81. Certification Case

Canonical fields:

```text
certificationCaseId
connectorVersionId
providerId
providerEnvironment
operationScope
status
testPlanReference
securityReviewReference
performanceReference
reconciliationReference
knownLimitations
expiresAt
approvedAt
```

---

## 82. Certification Status

```text
DRAFT
TESTING
SECURITY_REVIEW
OPERATIONAL_REVIEW
APPROVAL_PENDING
CERTIFIED
CERTIFIED_WITH_LIMITATIONS
REJECTED
EXPIRED
REVOKED
```

---

## 83. Required Certification Evidence

- connector contract tests;
- mapping tests;
- authentication tests;
- timeout and retry tests;
- rate-limit tests;
- callback tests;
- idempotency tests;
- security review;
- data-residency review;
- performance evidence;
- reconciliation evidence;
- runbook;
- rollback evidence;
- known limitations.

---

## 84. Certification Scope

Certification is scoped by:

- Connector Version;
- Provider;
- provider environment;
- canonical operation versions;
- callback contract;
- mapping versions;
- authentication method.

A Connector Version may be certified for one operation and not another.

---

## 85. Recertification

Recertification is required when:

- major Connector Version changes;
- provider API changes materially;
- authentication changes;
- callback contract changes;
- mapping changes materially;
- data-processing location changes;
- known limitation changes;
- certification expires;
- significant incident occurs.

---

# Part XVII — Persistence

## 86. Suggested PostgreSQL Tables

```text
integration_connectors.provider
integration_connectors.provider_endpoint
integration_connectors.provider_account_reference
integration_connectors.connector_definition
integration_connectors.connector_version
integration_connectors.connector_capability
integration_connectors.connector_instance
integration_connectors.connector_instance_secret_reference
integration_connectors.connector_health
integration_connectors.provider_health
integration_certification.connector_certification
integration_certification.connector_certification_item
integration_certification.connector_certification_evidence
integration_connectors.connector_transition
integration_connectors.connector_outbox
```

---

## 87. Connector Instance Constraints

- Tenant ID is immutable.
- Connector Version is immutable after activation.
- secret references are versioned.
- active effective intervals cannot overlap for the same tenant, provider account, operation scope, and environment unless explicitly allowed.
- production Connector Instance cannot reference non-production endpoint.
- retired Connector Instance cannot receive new routing.
- suspended Connector Instance cannot execute new attempts.

---

## 88. Indexes

Important indexes:

- tenant and Connector Instance;
- provider and environment;
- Connector Definition and version;
- status and effective interval;
- operation capability;
- provider account;
- health state;
- certification expiry;
- outbox status and age.

---

# Part XVIII — APIs

## 89. Provider APIs

Representative endpoints:

```text
POST /api/integration-hub/v1/providers
GET  /api/integration-hub/v1/providers/{providerId}
POST /api/integration-hub/v1/providers/{providerId}/commands/activate
POST /api/integration-hub/v1/providers/{providerId}/commands/suspend
POST /api/integration-hub/v1/providers/{providerId}/commands/retire
```

---

## 90. Connector Definition APIs

```text
POST /api/integration-hub/v1/connector-definitions
GET  /api/integration-hub/v1/connector-definitions/{connectorDefinitionId}
POST /api/integration-hub/v1/connector-definitions/{connectorDefinitionId}/versions
GET  /api/integration-hub/v1/connector-versions/{connectorVersionId}
POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/validate
POST /api/integration-hub/v1/connector-versions/{connectorVersionId}/commands/release
```

---

## 91. Connector Instance APIs

```text
POST /api/integration-hub/v1/connector-instances
GET  /api/integration-hub/v1/connector-instances/{connectorInstanceId}
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/validate
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/activate
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/suspend
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/rotate-secret
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/commands/probe-health
```

---

## 92. Certification APIs

```text
POST /api/integration-hub/v1/certifications
GET  /api/integration-hub/v1/certifications/{certificationCaseId}
POST /api/integration-hub/v1/certifications/{certificationCaseId}/commands/start-testing
POST /api/integration-hub/v1/certifications/{certificationCaseId}/commands/approve
POST /api/integration-hub/v1/certifications/{certificationCaseId}/commands/revoke
```

---

## 93. API Requirements

All management APIs require:

- authentication;
- tenant or platform scope;
- authorization;
- optimistic concurrency;
- audit;
- standard errors;
- OpenAPI;
- idempotency for commands;
- masking of secret references where required;
- no raw secret values.

---

# Part XIX — Events

## 94. Provider Events

```text
ProviderOnboardingStarted
ProviderActivated
ProviderDegraded
ProviderSuspended
ProviderRetired
```

---

## 95. Connector Definition and Version Events

```text
ConnectorDefinitionCreated
ConnectorVersionCreated
ConnectorVersionValidated
ConnectorVersionCertified
ConnectorVersionReleased
ConnectorVersionDeprecated
ConnectorVersionRevoked
```

---

## 96. Connector Instance Events

```text
ConnectorInstanceCreated
ConnectorInstanceValidated
ConnectorInstanceActivated
ConnectorInstanceDegraded
ConnectorInstanceSuspended
ConnectorInstanceSecretRotationScheduled
ConnectorInstanceSecretRotated
ConnectorInstanceRetired
```

---

## 97. Certification Events

```text
ConnectorCertificationStarted
ConnectorCertificationPassed
ConnectorCertificationPassedWithLimitations
ConnectorCertificationFailed
ConnectorCertificationExpired
ConnectorCertificationRevoked
```

---

## 98. Event Content Restrictions

Events shall not contain:

- raw secrets;
- endpoint credentials;
- full provider configuration;
- certificates;
- provider payloads;
- unrestricted account identifiers.

---

# Part XX — Observability

## 99. Connector Metrics

Recommended metrics:

```text
integration_connector_executions_total
integration_connector_failures_total
integration_connector_duration_seconds
integration_connector_authentication_failures_total
integration_connector_rate_limited_total
integration_connector_health_state
integration_connector_secret_expiry_seconds
integration_connector_certification_expiry_seconds
```

---

## 100. Provider Metrics

```text
integration_provider_requests_total
integration_provider_errors_total
integration_provider_latency_seconds
integration_provider_callbacks_total
integration_provider_callback_failures_total
integration_provider_health_state
```

---

## 101. Dashboards

Required dashboards:

- Connector Inventory;
- Connector Version Adoption;
- Connector Instance Health;
- Provider Health;
- Authentication Failures;
- Secret Rotation;
- Certification Status;
- Provider Latency;
- Rate Limits;
- Tenant Connector Coverage.

---

## 102. Alerts

Alert on:

- production Connector Instance invalid;
- credential expiry;
- authentication failure spike;
- callback verification spike;
- provider unavailable;
- certification expiry;
- connector version revoked while active;
- environment mismatch;
- mapping incompatibility;
- data-residency violation;
- unsupported operation routed.

---

# Part XXI — Testing

## 103. Connector Unit Tests

Test:

- provider request construction;
- response parsing;
- error extraction;
- provider reference extraction;
- health hints;
- rate-limit hints;
- callback parsing;
- authentication headers without exposing secrets.

---

## 104. Contract Tests

Test Connector Version against:

- connector execution contract;
- callback verification contract;
- health contract;
- supported canonical operation versions;
- configuration schema;
- error contract.

---

## 105. Provider Simulator Tests

Simulators shall be deterministic and configurable.

Test:

- success;
- slow response;
- timeout;
- rate limit;
- retryable failure;
- permanent failure;
- malformed payload;
- partial result;
- duplicate callback;
- invalid callback;
- unknown provider status;
- uncertain outcome.

---

## 106. Security Tests

Attempt:

- wrong tenant;
- wrong provider account;
- expired credential;
- revoked secret;
- production credential in test;
- callback forgery;
- replay;
- endpoint substitution;
- data-residency mismatch;
- secret logging;
- unauthorized activation.

---

## 107. Certification Tests

Certification automation shall produce repeatable evidence.

A connector cannot be marked certified solely through manual declaration.

---

## 108. Architecture Fitness Functions

Automated controls shall verify:

1. provider SDKs exist only in connector adapter modules.
2. connector adapters implement approved contracts.
3. Connector Instances contain secret references only.
4. routing is not implemented inside connector adapters.
5. connector adapters do not import domain repositories.
6. connector versions are immutable after release.
7. active Connector Instances reference certified Connector Versions.
8. production instances reference production endpoints.
9. callback capabilities declare verification rules.
10. health probes have no material side effects.
11. provider DTOs do not cross connector boundary.
12. every Connector Version declares supported operation versions.
13. every active instance has resilience policies.
14. every material connector has a runbook.
15. every released connector has certification evidence.

---

# Part XXII — First Motor Vehicle Provider Simulator

## 109. Connector Definition

```text
Connector Code: VEHICLE_VERIFICATION_SIMULATOR
Category: SIMULATOR
Canonical Operation: VerifyVehicle v1
Execution Mode: SYNCHRONOUS
Authentication: TEST_TOKEN_REFERENCE
Callback: NONE
Reconciliation: OPTIONAL
```

---

## 110. Simulator Modes

Supported modes:

```text
MATCHED
MATCHED_WITH_WARNINGS
DISCREPANCY
NOT_FOUND
TIMEOUT
RATE_LIMIT
MALFORMED_RESPONSE
RETRYABLE_FAILURE
PERMANENT_FAILURE
```

---

## 111. Connector Instance

The first Connector Instance shall be:

- tenant-scoped;
- local or test environment;
- simulator Provider;
- one endpoint configuration;
- one secret reference;
- one timeout policy;
- one retry policy;
- one mapping set;
- one active routing policy.

---

## 112. Provider Request Example

Provider-specific simulator request may include:

```json
{
  "vin": "MASKED-VIN",
  "registration": "REG-123",
  "region": "CA-BC",
  "mode": "MATCHED"
}
```

This provider payload remains behind the connector boundary.

---

## 113. Provider Response Example

```json
{
  "caseId": "sim-case-001",
  "status": "OK",
  "vehicle": {
    "make": "Example",
    "model": "Model",
    "year": 2025
  },
  "confidence": 0.98
}
```

The Mapping module converts this to the canonical `VerifyVehicle` result.

---

## 114. First Connector Acceptance Criteria

- Connector Definition exists;
- Connector Version is released;
- Simulator Provider exists;
- tenant-scoped Connector Instance is active;
- configuration schema validates;
- secret reference resolves;
- health probe succeeds;
- all simulator modes pass;
- provider DTO remains isolated;
- operation and mapping compatibility are declared;
- execution evidence records Connector Version;
- architecture fitness functions pass.

---

# Part XXIII — Risks and Trade-Offs

## 115. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-CPA-001 | one connector per tenant | duplication and drift | reusable Definition and scoped Instance |
| INTHUB-CPA-002 | provider DTO leaks outward | vendor coupling | contract boundary |
| INTHUB-CPA-003 | raw secrets stored in configuration | security breach | secret references only |
| INTHUB-CPA-004 | uncertified connector becomes active | production failure | activation preconditions |
| INTHUB-CPA-005 | health probe causes side effects | business corruption | non-material probes |
| INTHUB-CPA-006 | routing hidden in connector | poor observability | routing module ownership |
| INTHUB-CPA-007 | provider account reused across tenants | cross-tenant breach | explicit scope |
| INTHUB-CPA-008 | connector upgrade changes active operations | inconsistent evidence | version pinning |
| INTHUB-CPA-009 | callback compatibility breaks | lost completion | dual support and certification |
| INTHUB-CPA-010 | production endpoint used in lower environment | data or financial incident | environment constraints |
| INTHUB-CPA-011 | provider offboarding loses callbacks | incomplete operations | controlled offboarding |
| INTHUB-CPA-012 | first connector framework overgeneralizes | delivery delay | simulator-first implementation |

---

## 116. Trade-Offs

### 116.1 Reusable Connector Definition versus Tenant Simplicity

Reusable Definitions reduce duplication.

Connector Instances add configuration complexity but preserve tenant isolation.

### 116.2 In-Process versus Isolated Worker

In-process connectors simplify deployment.

Isolated workers improve security and scaling when justified.

### 116.3 Certification Depth versus Delivery Speed

Certification adds time.

It reduces production integration risk and provides repeatable evidence.

### 116.4 Provider SDK versus Direct HTTP Client

Provider SDKs may accelerate development.

They can introduce dependency, release, and security constraints; adapters isolate them.

### 116.5 Rich Health Probes versus Provider Cost

Active probes improve visibility.

They must avoid cost, side effects, and provider-rate exhaustion.

---

# Part XXIV — Confirmed Decisions

## 117. Architecture Decisions

This document confirms:

1. Provider, Connector Definition, Connector Version, and Connector Instance are separate concepts.
2. Connector Definitions are reusable across tenants.
3. Connector Instances are tenant-, environment-, and provider-account-scoped.
4. provider-specific code and DTOs remain in connector adapters.
5. connector adapters implement stable connector contracts.
6. raw secrets remain in the approved secrets platform.
7. connector versions are immutable after release.
8. active instances require certified connector versions.
9. routing remains outside connector adapters.
10. callback capability and verification are declared by connector version.
11. connector and provider health are separate.
12. production and non-production connector configuration are isolated.
13. connectors may begin in-process and later move to isolated workers.
14. provider onboarding and offboarding are governed lifecycles.
15. certification is version-, provider-, environment-, and operation-scoped.
16. connector evidence is preserved for every attempt.
17. provider simulators are first-class assets.
18. the first connector is the Vehicle Verification Simulator.
19. OpenAPI and events govern connector-management contracts.
20. the next document is `integration-hub/05-mapping-and-transformation-runtime.md`.

---

# Part XXV — Review and Approval

## 118. Review Questions

1. Are Provider, Connector Definition, Version, and Instance separated correctly?
2. Are connector categories complete?
3. Is the connector contract stable and provider-neutral?
4. Are lifecycle and activation rules sufficient?
5. Is versioning and certification complete?
6. Are authentication and secret boundaries safe?
7. Are endpoint and environment controls sufficient?
8. Are health states and routing inputs clear?
9. Are callbacks and file capabilities modeled correctly?
10. Is deployment isolation practical?
11. Is provider onboarding and offboarding complete?
12. Are persistence, APIs, and events sufficient?
13. Is the simulator design appropriate?
14. Are fitness functions enforceable?
15. Can mapping architecture proceed from this model?

---

## 119. Approval Criteria

This document may move from `Draft` to `Review` when:

- Provider model;
- Connector Definition;
- Connector Version;
- Connector Instance;
- connector categories;
- connector contracts;
- lifecycle;
- versioning;
- onboarding;
- capabilities;
- authentication;
- endpoint controls;
- health;
- callbacks;
- files;
- deployment;
- routing inputs;
- offboarding;
- certification;
- persistence;
- APIs;
- events;
- observability;
- testing;
- simulator;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Connector Platform Lead approves;
- Foundation Architect approves;
- Security Architect approves;
- API and Event Architects approve;
- Operations Architect approves;
- Quality Architect approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 120. References

### 120.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 120.2 Technology References

- Java 21;
- Spring Boot;
- Spring Security;
- Spring Data;
- Spring Kafka;
- PostgreSQL;
- Kafka;
- Redis;
- Temporal Java SDK;
- OpenTelemetry;
- Flyway or Liquibase;
- Testcontainers;
- Resilience4j;
- Docker Compose;
- OpenAPI and Swagger.

### 120.3 Architecture Reference Areas

- connector architecture;
- provider adapters;
- tenant-scoped configuration;
- secret references;
- connector certification;
- provider onboarding;
- callback verification;
- health and degradation;
- connector isolation;
- provider simulators.
