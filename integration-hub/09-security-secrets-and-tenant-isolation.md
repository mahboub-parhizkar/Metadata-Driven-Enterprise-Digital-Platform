# Integration Hub Security, Secrets, and Tenant Isolation
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-SST-009  
Owner: Integration Hub Security Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the security, secrets-management, tenant-isolation, data-protection, and support-access architecture for the Integration Hub.

The Integration Hub is a high-risk enterprise boundary because it:

- communicates with external providers and partners;
- receives internet-facing callbacks;
- manages tenant-specific provider accounts;
- resolves credentials and certificates;
- processes financial, identity, insurance, regulatory, and document data;
- stores provider references and integration evidence;
- routes traffic across jurisdictions and processing locations;
- supports operational retry, cancellation, suspension, and reconciliation;
- may connect legacy systems with weaker security controls.

The architecture shall ensure that:

- every actor and service is authenticated;
- every action is authorized;
- tenant context is trusted and consistently enforced;
- provider credentials remain outside normal application persistence;
- secret values are resolved only at controlled execution boundaries;
- credentials and certificates are rotated safely;
- callbacks and files are source-verified;
- external input is treated as untrusted;
- data is minimized;
- restricted data is not exposed in logs, events, metrics, or support views;
- data-residency and jurisdictional constraints influence routing;
- support access is temporary, scoped, masked, and audited;
- security incidents can suspend connectors without corrupting domain state;
- cross-tenant data access is prevented by multiple independent controls;
- historical evidence remains protected and traceable.

This document prevents common failures such as:

- trusting Tenant ID from a request body;
- sharing one credential across tenants without explicit approval;
- storing raw secrets in PostgreSQL;
- placing credentials in Product Studio or Metadata Runtime packages;
- exposing provider tokens to Mapping or Routing modules;
- logging authorization headers;
- accepting callbacks based only on source IP;
- reusing production certificates in lower environments;
- allowing support users unrestricted evidence access;
- storing full provider payloads indefinitely;
- routing restricted data to an ineligible region;
- using one shared callback secret for unrelated tenants;
- allowing operations staff to override data-residency controls;
- rotating credentials without overlap and validation;
- failing to detect secret expiry;
- keeping revoked Connector Instances active;
- copying provider credentials into local developer configuration;
- using public file-transfer locations without source verification;
- publishing confidential payloads on Kafka;
- allowing one tenant to infer another tenant’s provider configuration;
- using application logs as an evidence archive;
- treating encryption as a substitute for authorization;
- failing to separate platform administration from tenant administration;
- allowing connector adapters to access every tenant’s secrets;
- preserving unrestricted test fixtures containing production data.

---

## 2. Relationship to Other Documents

This document follows:

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`
- `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
- `integration-hub/07-outbound-integration-orchestration.md`
- `integration-hub/08-routing-resilience-and-idempotency.md`

It precedes:

1. `integration-hub/10-integration-api-and-event-catalogue.md`
2. `integration-hub/11-observability-reconciliation-and-operations.md`
3. `integration-hub/12-integration-test-strategy.md`
4. `integration-hub/13-integration-hub-delivery-roadmap.md`

It aligns with:

- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

---

## 3. Audience

Primary readers include:

- Enterprise Security Architects;
- Integration Hub Architects;
- Identity and Access Engineers;
- Connector Engineers;
- Platform Engineers;
- API Engineers;
- Security Operations Engineers;
- Data Protection Officers;
- Privacy Engineers;
- Operations Engineers;
- Quality Engineers;
- Domain Architects;
- Vendor Onboarding Teams;
- Architecture Review Boards;
- Program Delivery Leaders.

---

## 4. Security Objectives

The Integration Hub shall:

1. enforce zero-trust assumptions at every external boundary;
2. derive tenant context from trusted identity or connector configuration;
3. enforce least privilege;
4. isolate tenant configuration, credentials, evidence, and operations;
5. keep raw secrets outside normal application persistence;
6. minimize data transmitted to providers;
7. support classification-aware routing and evidence;
8. enforce environment and jurisdiction isolation;
9. protect callbacks, files, and partner APIs;
10. preserve tamper-evident security evidence;
11. constrain support and administrative access;
12. support safe credential and certificate rotation;
13. support incident response and Connector Instance suspension;
14. maintain auditability without exposing sensitive content;
15. implement automated security fitness functions.

---

# Part I — Trust Model

## 5. Trust Zones

The Integration Hub shall recognize distinct trust zones:

```text
External Partner Zone
External Provider Zone
Public Inbound Gateway Zone
Integration Hub Application Zone
Connector Execution Zone
Secrets and Key Management Zone
Data Persistence Zone
Operations and Support Zone
Domain and Platform Zone
```

Trust is not inherited automatically between zones.

---

## 6. Trust-Zone Diagram

```mermaid
flowchart LR
    Partner["External Partner"]
    Provider["External Provider"]
    Gateway["Public Inbound Gateway"]
    Hub["Integration Hub Core"]
    Connector["Connector Execution Zone"]
    Secrets["Secrets and Key Management"]
    DB["PostgreSQL and Evidence Storage"]
    Ops["Operations and Support"]
    Domain["Internal Domains"]

    Partner --> Gateway
    Provider --> Gateway
    Gateway --> Hub
    Domain --> Hub
    Hub --> Connector
    Connector --> Provider
    Connector --> Secrets
    Hub --> DB
    Ops --> Hub
```

---

## 7. Zero-Trust Assumption

The platform shall assume:

- networks may be hostile;
- external payloads may be malformed;
- provider references may collide;
- callbacks may be replayed;
- credentials may expire or be compromised;
- support identities may be abused;
- internal services may be misconfigured;
- tenant information in payloads may be false;
- logs and metrics may be viewed by broader audiences than primary data stores;
- lower environments may be less controlled.

Every trust decision must be established explicitly.

---

## 8. Defense in Depth

Tenant and security enforcement shall not rely on one mechanism.

Controls include:

- authenticated principal;
- trusted Tenant Context;
- authorization policy;
- tenant-scoped repository access;
- tenant constraints in tables;
- Connector Instance scope;
- secret-path scope;
- environment scope;
- data-residency validation;
- audit;
- architecture tests;
- runtime monitoring.

---

# Part II — Identity Model

## 9. Actor Types

Recommended actor types:

```text
END_USER
PARTNER_APPLICATION
INTERNAL_SERVICE
PROVIDER_CALLBACK
OPERATIONS_USER
PLATFORM_ADMINISTRATOR
SCHEDULED_WORKER
TEMPORAL_WORKER
MIGRATION_PROCESS
```

---

## 10. Trusted Actor Context

Canonical fields:

```text
actorType
actorId
servicePrincipalId
tenantId
partnerApplicationId
supportSessionId
authenticationMethod
authenticationStrength
scopes
roles
issuedAt
expiresAt
correlationId
```

The trusted context is created by Foundation Identity and security middleware.

---

## 11. Service Identity

Every internal service or worker shall use a distinct service identity.

Service identities shall be:

- non-human;
- environment-scoped;
- least-privileged;
- rotated;
- auditable;
- prohibited from interactive use;
- restricted to approved APIs or queues.

---

## 12. Partner Identity

Partner authentication establishes:

- Partner Application;
- partner organization;
- tenant;
- allowed API products;
- scopes;
- environment;
- credential status.

The owning domain still validates business authority.

---

## 13. Provider Callback Identity

Provider callback identity may be established through:

- mutual certificate;
- signed payload;
- signed token;
- callback-specific secret;
- provider certificate chain;
- secure event subscription identity.

Source IP may be supplementary but not sufficient for material operations.

---

# Part III — Authorization

## 14. Authorization Layers

Authorization occurs at:

1. API gateway;
2. application endpoint;
3. application service;
4. resource and tenant scope;
5. command-specific policy;
6. evidence-access policy;
7. secret-resolution policy;
8. support-session policy.

---

## 15. Role Categories

Illustrative roles:

```text
INTEGRATION_VIEWER
INTEGRATION_OPERATOR
CONNECTOR_ADMINISTRATOR
ROUTING_ADMINISTRATOR
MAPPING_ADMINISTRATOR
SECURITY_REVIEWER
CERTIFICATION_APPROVER
TENANT_INTEGRATION_ADMIN
PLATFORM_INTEGRATION_ADMIN
SUPPORT_ANALYST
AUDITOR
```

Roles do not replace resource-level authorization.

---

## 16. Separation of Duties

Sensitive lifecycle actions should separate:

- creator;
- reviewer;
- approver;
- operator.

Examples:

- Connector Instance creation and activation;
- Mapping Version release;
- Routing Policy activation;
- secret rotation approval;
- certification approval;
- security override;
- evidence export;
- support-access approval.

---

## 17. Explicit Command Authorization

Commands require distinct permissions.

Examples:

```text
connector.validate
connector.activate
connector.suspend
connector.rotate-secret
mapping.release
routing.activate
operation.retry
operation.cancel
operation.compensate
reconciliation.resolve
evidence.view-restricted
support-session.start
```

Generic administrator permission is discouraged.

---

## 18. Resource-Level Authorization

A principal may be authorized by role but still denied because:

- Tenant ID differs;
- Connector Instance belongs to another tenant;
- jurisdiction is outside scope;
- evidence classification exceeds permission;
- environment is production;
- support session is absent;
- resource is under Legal Hold;
- command requires dual approval.

---

# Part IV — Tenant Isolation

## 19. Tenant Context Source

Trusted Tenant Context may derive from:

- authenticated end-user session;
- internal service token;
- Partner Application registration;
- Connector Instance callback configuration;
- secure file-transfer account;
- provider-account mapping;
- scheduled task configuration;
- event subscription.

---

## 20. Tenant Context Propagation

Tenant Context shall propagate through:

- REST request;
- application service;
- Integration Operation;
- Routing Decision;
- Mapping Execution;
- Connector Execution Context;
- callback processing;
- Kafka event envelope;
- Temporal workflow inputs;
- evidence;
- reconciliation;
- logs and traces using safe identifiers.

---

## 21. Tenant Context Validation

Every entry point validates:

- Tenant ID exists;
- tenant is active;
- principal is authorized;
- environment matches;
- operation is permitted;
- Connector Instance belongs to tenant;
- resource Tenant ID matches context.

---

## 22. Tenant Persistence Rules

All tenant-scoped tables include:

```text
tenant_id NOT NULL
```

Tenant ID is:

- immutable;
- indexed;
- included in unique constraints;
- included in repository predicates;
- included in event envelopes;
- validated before updates.

---

## 23. Repository Isolation

Repositories shall require Tenant ID in method signatures or derive it from a trusted scoped context.

Prohibited patterns:

- unrestricted `findById`;
- cross-tenant joins from application code;
- query filters added manually by callers;
- global searches without platform authorization;
- tenant selection from request payload.

---

## 24. Database Controls

Recommended controls include:

- tenant-aware unique constraints;
- schema ownership;
- optional row-level policy where appropriate;
- separate production credentials per application role;
- migration roles separate from runtime roles;
- no broad table access for connector adapters;
- read-only reporting roles;
- audited administrative access.

---

## 25. Tenant Isolation in Redis

Redis keys shall include:

- environment;
- tenant;
- capability;
- resource identity.

Example:

```text
prod:tenant-123:integration:idempotency:VerifyVehicle:key-456
```

Redis is not the sole material authorization boundary.

---

## 26. Tenant Isolation in Kafka

Every tenant-scoped event includes Tenant ID in the standard envelope.

Consumers validate:

- Tenant ID;
- topic or subscription scope;
- resource ownership;
- authorization to process the event.

Topic separation may be used for high-isolation cases but is not a substitute for envelope validation.

---

## 27. Tenant Isolation in Temporal

Workflow IDs include Tenant ID:

```text
integration-operation:{tenantId}:{operationId}
```

Workflow inputs and Activities validate Tenant ID against persisted resources.

---

## 28. Shared Provider Accounts

A provider account shared across tenants is allowed only when:

- commercial and legal approval exists;
- provider contract permits it;
- tenant discrimination is reliable;
- reconciliation remains tenant-separated;
- secret access is controlled;
- support views remain tenant-isolated;
- failure impact is understood.

Shared accounts are exceptions, not defaults.

---

## 29. Cross-Tenant Administration

Platform administrators may require cross-tenant visibility for:

- incident response;
- connector health;
- certification;
- aggregate operations.

Cross-tenant access must be:

- explicitly authorized;
- purpose-bound;
- masked by default;
- audited;
- restricted from arbitrary payload access.

---

# Part V — Secret Management

## 30. Secret Categories

Integration secrets may include:

```text
API_KEY
CLIENT_SECRET
PRIVATE_KEY
CERTIFICATE_PRIVATE_KEY
CALLBACK_SIGNING_SECRET
FILE_TRANSFER_PASSWORD
FILE_TRANSFER_PRIVATE_KEY
TOKEN_REFRESH_SECRET
PROVIDER_ENCRYPTION_KEY
```

---

## 31. Secret Source of Truth

The approved secrets platform is the source of truth.

Integration Hub persistence stores:

- secret reference;
- purpose;
- provider;
- tenant;
- version reference;
- activation time;
- expiry time;
- rotation state.

It never stores raw secret values.

---

## 32. Secret Reference Model

Canonical fields:

```text
secretReferenceId
tenantId
connectorInstanceId
secretPurpose
secretProvider
secretPathReference
secretVersionReference
activationTime
expiryTime
rotationState
status
```

---

## 33. Secret Resolution Boundary

Only the Connector Execution Zone or an approved verification component may resolve secret values.

Modules that shall not resolve raw secrets:

- Routing;
- Mapping;
- Product Studio;
- Metadata Runtime;
- Insurance domains;
- Operations UI;
- reporting;
- general evidence query.

---

## 34. Secret Resolution Flow

```mermaid
sequenceDiagram
    autonumber
    participant Exec as Connector Execution
    participant Policy as Security Policy
    participant Secrets as Secrets Platform
    participant Provider as External Provider

    Exec->>Policy: Authorize secret reference use
    Policy-->>Exec: Approved for tenant and connector
    Exec->>Secrets: Resolve active secret version
    Secrets-->>Exec: Secret in memory
    Exec->>Provider: Authenticated request
    Exec->>Exec: Clear sensitive material after use
```

---

## 35. Secret Access Controls

Secret resolution requires:

- approved service identity;
- environment match;
- Tenant ID;
- Connector Instance;
- secret purpose;
- active version;
- allowed operation;
- audit metadata.

---

## 36. Secret Caching

Secret values should not be cached beyond necessary execution windows.

If caching is required:

- memory only;
- bounded lifetime;
- encrypted process memory where supported;
- no serialization;
- no logs;
- immediate invalidation on revocation signal where possible.

---

## 37. Secret Rotation States

Recommended states:

```text
CURRENT
NEXT
ACTIVATION_SCHEDULED
OVERLAP
RETIRING
REVOKED
EXPIRED
```

---

## 38. Rotation Process

1. create new secret version;
2. register next reference;
3. validate without material side effects;
4. schedule activation;
5. allow approved overlap;
6. switch active reference;
7. monitor authentication;
8. retire previous version;
9. confirm provider-side revocation;
10. preserve audit evidence.

---

## 39. Emergency Revocation

Emergency revocation may:

- suspend Connector Instance;
- force circuit open;
- reject callbacks signed by compromised key;
- stop file transfer;
- revoke secret;
- alert affected tenants;
- start incident workflow;
- require credential replacement and recertification.

---

## 40. Secret Expiry Monitoring

Alert thresholds should cover:

- 90 days;
- 60 days;
- 30 days;
- 14 days;
- 7 days;
- expired.

Thresholds vary by credential type and provider process.

---

## 41. Developer Access

Developers shall not receive production secret values.

Local and test environments use:

- simulator credentials;
- local secret store;
- ephemeral test secrets;
- environment-specific certificates.

---

# Part VI — Key and Certificate Management

## 42. Certificate Categories

Certificates may support:

- mutual provider authentication;
- inbound client authentication;
- callback signature verification;
- outbound request signing;
- file encryption;
- document signing.

---

## 43. Certificate Metadata

Canonical metadata:

```text
certificateReferenceId
tenantId
connectorInstanceId
purpose
subject
issuer
serialNumber
thumbprint
notBefore
notAfter
keyReference
status
```

Private key material remains in the approved key or secrets platform.

---

## 44. Certificate Validation

Validation includes:

- trust chain;
- hostname or identity;
- validity period;
- revocation;
- key usage;
- signature algorithm;
- environment;
- tenant and Connector Instance scope.

---

## 45. Certificate Rotation

Rotation may require overlap because external providers update certificates asynchronously.

The platform shall support:

- current and next certificates;
- activation windows;
- dual trust where approved;
- validation;
- rollback;
- provider coordination.

---

## 46. Certificate Pinning

Certificate pinning may be used where provider contracts and operational maturity support it.

Pinning requires a rotation runbook to prevent avoidable outages.

---

# Part VII — Callback Security

## 47. Callback Verification Requirements

Material callbacks require:

- transport encryption;
- provider identity;
- signature or certificate;
- timestamp;
- replay protection;
- Connector Instance resolution;
- payload hash;
- schema validation;
- maximum payload size;
- environment validation.

---

## 48. Callback Key Scope

Callback keys should be scoped by:

- provider;
- provider account;
- Connector Instance;
- environment;
- callback type.

One global callback secret is prohibited for unrelated providers or tenants.

---

## 49. Replay Protection

Replay protection shall preserve:

- provider Event ID;
- nonce;
- timestamp;
- payload hash;
- Connector Instance;
- verification key version;
- receipt time.

---

## 50. Callback Failure Handling

Authentication or signature failure results in:

- rejection;
- security evidence;
- safe provider response;
- no mapping;
- no Operation update;
- alert according to threshold;
- possible Connector Instance suspension.

---

## 51. Callback Endpoint Enumeration

Endpoints should avoid exposing:

- Tenant ID;
- internal Operation ID;
- provider account;
- secret version.

Tokenized endpoint identifiers must be unguessable and revocable.

---

# Part VIII — File Security

## 52. Secure Transfer

Approved transfer mechanisms require:

- authenticated source;
- encrypted transport;
- environment separation;
- source-account mapping;
- transfer evidence;
- file hash;
- access logging.

---

## 53. File Encryption

Files containing restricted data may require:

- provider-to-platform encryption;
- platform-managed decryption key;
- encrypted storage;
- encrypted archive;
- controlled key rotation.

---

## 54. Malware and Content Security

Before parsing:

- malware scan;
- decompression limits;
- file-type verification;
- macro policy;
- archive-depth limits;
- size limits;
- content sanitization where applicable.

---

## 55. File Quarantine

Security-quarantined files shall be:

- isolated;
- inaccessible to ordinary operations users;
- retained according to incident policy;
- linked to evidence;
- prevented from reprocessing without approval.

---

## 56. Manual Upload

Manual production upload requires:

- strong authorization;
- support session;
- Tenant ID;
- source justification;
- file hash;
- scan;
- audit;
- dual approval for material financial or regulatory files where required.

---

# Part IX — Data Classification

## 57. Classification Levels

Recommended levels:

```text
PUBLIC
INTERNAL
CONFIDENTIAL
RESTRICTED
HIGHLY_RESTRICTED
```

---

## 58. Classification Ownership

Canonical Operation Definitions classify:

- request;
- result;
- individual fields;
- evidence;
- files;
- events.

Provider mapping cannot lower classification.

---

## 59. Classification Effects

Classification controls:

- provider eligibility;
- routing;
- data residency;
- encryption;
- evidence retention;
- logging;
- event content;
- support access;
- test fixture handling;
- export approval.

---

## 60. Restricted Data Examples

Potential restricted data includes:

- government identifiers;
- payment tokens;
- bank details;
- medical information;
- legal documents;
- identity-verification evidence;
- signed documents;
- detailed claims evidence;
- credentials;
- private keys.

---

## 61. Highly Restricted Data

Highly restricted data should not be stored in normal Integration Hub payload columns unless explicitly required.

Use:

- tokenization;
- dedicated secure storage;
- evidence reference;
- field-level encryption;
- strict access policy.

---

# Part X — Data Minimization and Purpose Limitation

## 62. Data Minimization

Each Canonical Operation Version shall define:

- required fields;
- optional fields;
- prohibited fields;
- provider-specific minimum;
- evidence retention.

---

## 63. Purpose Limitation

Data may be transmitted only for the declared business purpose.

Examples:

```text
UNDERWRITING_INPUT
PAYMENT_EXECUTION
CLAIM_SERVICE_ASSIGNMENT
REGULATORY_SUBMISSION
DOCUMENT_SIGNATURE
CUSTOMER_NOTIFICATION
```

---

## 64. Provider Subprocessors

Provider onboarding shall record:

- processing locations;
- subprocessors;
- data categories;
- retention;
- incident contact;
- deletion process;
- data-export behavior.

---

## 65. Provider Response Minimization

The Hub shall not return all provider data automatically.

Response Mapping emits only canonical fields approved for the operation.

---

# Part XI — Data Residency and Jurisdiction

## 66. Residency Policy

A Data Residency Policy may specify:

```text
allowedProcessingRegions
allowedStorageRegions
prohibitedRegions
crossBorderApprovalReference
classificationScope
tenantScope
jurisdictionScope
effectiveInterval
```

---

## 67. Routing Enforcement

Routing shall exclude Connector Instances that violate:

- processing region;
- storage region;
- tenant policy;
- regulatory jurisdiction;
- classification requirement;
- provider subprocessor rule.

---

## 68. Evidence Residency

Evidence storage location must comply independently from provider processing location.

A provider may be eligible while a default evidence region is not.

---

## 69. Cross-Border Exception

A cross-border exception requires:

- legal approval;
- tenant approval where applicable;
- documented purpose;
- expiration;
- affected data categories;
- audit;
- routing-policy reference.

---

## 70. Residency Override Prohibition

Operations staff cannot bypass residency rules through a temporary routing override.

A policy change requires approved governance.

---

# Part XII — Encryption

## 71. Encryption in Transit

All external and internal material communications require encrypted transport.

Certificate validation is mandatory.

---

## 72. Encryption at Rest

PostgreSQL, Kafka storage, object storage, backups, and secret stores shall use approved encryption at rest.

---

## 73. Field-Level Encryption

Field-level encryption may be required for:

- external account references;
- provider references with sensitive meaning;
- restricted evidence metadata;
- government identifiers;
- bank details.

---

## 74. Key Separation

Key separation should distinguish:

- database encryption;
- object-storage encryption;
- provider request signing;
- callback verification;
- file encryption;
- document signing.

---

# Part XIII — Logging, Events, and Telemetry Security

## 75. Prohibited Log Content

Logs shall not contain:

- authorization headers;
- API keys;
- private keys;
- client secrets;
- full certificates;
- payment tokens;
- bank account numbers;
- government identifiers;
- full provider payloads;
- unrestricted file content;
- medical records.

---

## 76. Safe Log Fields

Logs may include:

- Operation ID;
- Attempt ID;
- Connector Instance ID;
- provider code;
- normalized error code;
- duration;
- status;
- correlation;
- masked external reference;
- safe Tenant ID.

---

## 77. Event Minimization

Kafka events shall contain:

- references;
- lifecycle facts;
- safe normalized summaries.

Events shall not serve as unrestricted payload transport.

---

## 78. Metric Safety

High-cardinality or sensitive values shall not be metric labels.

Prohibited examples:

- Policy ID;
- Claim ID;
- provider transaction ID;
- email address;
- vehicle identifier;
- account number.

---

## 79. Trace Safety

Trace attributes follow the same restrictions as logs.

Payload capture is disabled by default.

---

# Part XIV — Evidence Security

## 80. Evidence Access Classes

Evidence may be classified as:

```text
STANDARD_OPERATIONAL
CONFIDENTIAL
RESTRICTED
SECURITY_ONLY
LEGAL_HOLD
```

---

## 81. Evidence Storage Pattern

Evidence metadata remains in PostgreSQL.

Restricted payloads may be stored in object storage with:

- encryption;
- tenant scope;
- classification;
- hash;
- retention;
- access policy;
- Legal Hold.

---

## 82. Evidence Export

Evidence export requires:

- purpose;
- authorization;
- tenant scope;
- classification permission;
- masking policy;
- expiration;
- audit;
- secure delivery.

---

## 83. Tamper Evidence

Evidence integrity may use:

- immutable object version;
- hash;
- append-only metadata;
- access audit;
- signed export manifest.

---

# Part XV — Support and Administrative Access

## 84. Support Session

A Support Session is required for privileged tenant-specific operational access.

Canonical fields:

```text
supportSessionId
supportUserId
tenantId
purpose
ticketReference
approvedBy
startedAt
expiresAt
status
permissions
```

---

## 85. Support Session Rules

Support sessions shall be:

- time-limited;
- tenant-scoped;
- reason-based;
- approved;
- read-only by default;
- masked;
- auditable;
- revocable.

---

## 86. Break-Glass Access

Break-glass access is reserved for severe incidents.

Requirements:

- strong authentication;
- explicit reason;
- immediate alert;
- short expiration;
- full audit;
- post-incident review.

---

## 87. Administrative Separation

Platform administration may manage:

- Connector Definitions;
- certifications;
- platform policies;
- provider catalogue.

Tenant administration may manage:

- tenant Connector Instances;
- tenant routing preferences within approved limits;
- provider account references;
- operational contacts.

---

## 88. Production Access

Direct production database access is prohibited for routine support.

Emergency database access requires:

- incident approval;
- least-privileged role;
- time-limited credential;
- recorded query activity;
- post-access review.

---

# Part XVI — Audit

## 89. Security Audit Events

Audit shall record:

- Connector Instance creation and activation;
- secret-reference creation;
- secret rotation;
- certificate rotation;
- provider account change;
- callback authentication failure;
- support-session start and end;
- restricted evidence view;
- evidence export;
- Connector suspension;
- routing-policy activation;
- security override;
- cross-border exception;
- break-glass access.

---

## 90. Audit Event Fields

```text
auditEventId
tenantId
actor
action
resourceType
resourceId
purpose
timestamp
correlationId
result
reason
supportSessionId
beforeReference
afterReference
```

Sensitive values are referenced, not copied.

---

## 91. Audit Immutability

Audit records are append-only and protected from normal operational modification.

---

## 92. Operational Evidence versus Business Audit

Routine Integration Attempts create operational evidence.

Security-relevant lifecycle or access changes create Business Audit events.

The two are linked through correlation and resource references.

---

# Part XVII — Threat Model

## 93. Threat Categories

The architecture shall consider:

- credential theft;
- callback forgery;
- replay;
- tenant spoofing;
- cross-tenant data access;
- endpoint substitution;
- malicious file;
- mapping injection;
- secret logging;
- support abuse;
- provider compromise;
- supply-chain compromise;
- certificate expiry;
- data-residency breach;
- event payload leakage;
- denial of service;
- rate-limit exhaustion;
- evidence tampering.

---

## 94. Callback Forgery Threat

Controls:

- signature;
- timestamp;
- replay cache;
- Connector Instance resolution;
- provider-account scope;
- schema validation;
- quarantine;
- alerts.

---

## 95. Credential Theft Threat

Controls:

- secrets platform;
- least privilege;
- no developer access;
- rotation;
- short-lived tokens where possible;
- egress restrictions;
- audit;
- Connector suspension.

---

## 96. Cross-Tenant Threat

Controls:

- trusted Tenant Context;
- tenant-aware repositories;
- unique constraints;
- scoped caches;
- Connector Instance ownership;
- test automation;
- masked support access;
- penetration testing.

---

## 97. Malicious File Threat

Controls:

- source authentication;
- scan;
- size limits;
- archive protection;
- safe file names;
- quarantine;
- isolated processing;
- no executable macros;
- content validation.

---

## 98. Supply-Chain Threat

Controls:

- dependency scanning;
- signed builds;
- source provenance;
- connector certification;
- restricted artifact repository;
- software bill of materials;
- emergency Connector Version revocation.

---

# Part XVIII — Incident Response

## 99. Incident Categories

```text
SECRET_COMPROMISE
CERTIFICATE_COMPROMISE
CALLBACK_FORGERY
TENANT_ISOLATION_BREACH
PROVIDER_BREACH
MALICIOUS_FILE
DATA_RESIDENCY_BREACH
UNAUTHORIZED_SUPPORT_ACCESS
EVIDENCE_EXPOSURE
SUPPLY_CHAIN_INCIDENT
```

---

## 100. Incident Actions

Possible actions:

- suspend Connector Instance;
- force circuit open;
- revoke secret;
- revoke certificate;
- reject callbacks;
- stop file intake;
- quarantine evidence;
- disable support session;
- preserve forensic evidence;
- notify Security Operations;
- notify affected tenant;
- start regulatory assessment.

---

## 101. Incident Workflow

```mermaid
flowchart TD
    Detect["Detect Security Signal"]
    Contain["Contain Connector or Access"]
    Preserve["Preserve Evidence"]
    Assess["Assess Tenant and Data Impact"]
    Rotate["Rotate or Revoke Credentials"]
    Recover["Validate and Recover"]
    Review["Post-Incident Review"]
    Improve["Update Controls and Certification"]

    Detect --> Contain
    Contain --> Preserve
    Preserve --> Assess
    Assess --> Rotate
    Rotate --> Recover
    Recover --> Review
    Review --> Improve
```

---

## 102. Recovery Preconditions

A suspended connector may return to service only when:

- root cause is understood;
- credentials are replaced;
- configuration validates;
- callback and endpoint security validate;
- Mapping and Connector Versions remain trusted;
- certification impact is reviewed;
- monitoring is active;
- approval is recorded.

---

# Part XIX — Persistence

## 103. Suggested PostgreSQL Tables

```text
integration_security.partner_security_profile
integration_security.connector_secret_reference
integration_security.connector_certificate_reference
integration_security.data_residency_policy
integration_security.cross_border_exception
integration_security.support_session
integration_security.security_incident_reference
integration_security.evidence_access_audit
integration_security.security_transition
integration_security.security_outbox
```

---

## 104. Secret Reference Columns

Recommended columns:

```text
secret_reference_id
tenant_id
connector_instance_id
secret_purpose
secret_provider
secret_path_reference
secret_version_reference
activation_time
expiry_time
rotation_state
status
aggregate_version
created_at
updated_at
```

---

## 105. Support Session Columns

```text
support_session_id
support_user_id
tenant_id
purpose
ticket_reference
approved_by
started_at
expires_at
status
permissions_json
created_at
updated_at
```

---

## 106. Constraints

- raw secret values are prohibited;
- secret reference Tenant ID must match Connector Instance Tenant ID;
- active secret purpose must be unique for Connector Instance unless overlap is approved;
- support session requires expiration;
- support session tenant cannot change;
- cross-border exception requires approval and expiration;
- production certificate reference cannot be used by non-production Connector Instance;
- revoked secret or certificate cannot be selected;
- security events and outbox commit atomically.

---

## 107. Indexes

Important indexes:

- Connector Instance and secret purpose;
- secret expiry;
- certificate expiry;
- support session tenant and status;
- support session expiry;
- residency policy scope and effective interval;
- cross-border exception expiry;
- evidence access by user and tenant;
- outbox status and age.

---

# Part XX — APIs

## 108. Secret Reference APIs

```text
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/secret-references
GET  /api/integration-hub/v1/connector-instances/{connectorInstanceId}/secret-references
POST /api/integration-hub/v1/secret-references/{secretReferenceId}/commands/validate
POST /api/integration-hub/v1/secret-references/{secretReferenceId}/commands/schedule-rotation
POST /api/integration-hub/v1/secret-references/{secretReferenceId}/commands/revoke
```

Responses never expose secret values.

---

## 109. Certificate APIs

```text
POST /api/integration-hub/v1/connector-instances/{connectorInstanceId}/certificate-references
GET  /api/integration-hub/v1/certificate-references/{certificateReferenceId}
POST /api/integration-hub/v1/certificate-references/{certificateReferenceId}/commands/validate
POST /api/integration-hub/v1/certificate-references/{certificateReferenceId}/commands/schedule-rotation
POST /api/integration-hub/v1/certificate-references/{certificateReferenceId}/commands/revoke
```

---

## 110. Support Session APIs

```text
POST /api/integration-hub/v1/support-sessions
GET  /api/integration-hub/v1/support-sessions/{supportSessionId}
POST /api/integration-hub/v1/support-sessions/{supportSessionId}/commands/approve
POST /api/integration-hub/v1/support-sessions/{supportSessionId}/commands/revoke
POST /api/integration-hub/v1/support-sessions/{supportSessionId}/commands/close
```

---

## 111. Residency APIs

```text
POST /api/integration-hub/v1/data-residency-policies
GET  /api/integration-hub/v1/data-residency-policies/{policyId}
POST /api/integration-hub/v1/data-residency-policies/{policyId}/commands/activate
POST /api/integration-hub/v1/cross-border-exceptions
POST /api/integration-hub/v1/cross-border-exceptions/{exceptionId}/commands/revoke
```

---

## 112. Evidence Access APIs

```text
GET  /api/integration-hub/v1/evidence/{evidenceId}
POST /api/integration-hub/v1/evidence/{evidenceId}/commands/export
```

Restricted access requires classification permission and support-session or audit purpose as applicable.

---

## 113. API Requirements

All security APIs require:

- OpenAPI;
- strong authentication;
- explicit authorization;
- tenant or platform scope;
- optimistic concurrency;
- idempotency for commands;
- audit;
- masking;
- no raw secret values;
- safe errors;
- correlation.

---

# Part XXI — Events

## 114. Secret Events

```text
ConnectorSecretReferenceCreated
ConnectorSecretValidated
ConnectorSecretRotationScheduled
ConnectorSecretActivated
ConnectorSecretRetired
ConnectorSecretRevoked
ConnectorSecretExpired
```

---

## 115. Certificate Events

```text
ConnectorCertificateReferenceCreated
ConnectorCertificateValidated
ConnectorCertificateRotationScheduled
ConnectorCertificateActivated
ConnectorCertificateRevoked
ConnectorCertificateExpired
```

---

## 116. Support Events

```text
SupportSessionRequested
SupportSessionApproved
SupportSessionStarted
SupportSessionExpired
SupportSessionRevoked
SupportSessionClosed
RestrictedEvidenceAccessed
EvidenceExportCreated
```

---

## 117. Residency and Security Events

```text
DataResidencyPolicyActivated
CrossBorderExceptionApproved
CrossBorderExceptionExpired
ConnectorSecuritySuspensionApplied
CallbackAuthenticationFailureDetected
TenantIsolationViolationDetected
IntegrationSecurityIncidentOpened
IntegrationSecurityIncidentResolved
```

---

## 118. Event Restrictions

Events shall not include:

- secret paths where sensitive;
- secret versions beyond safe references;
- certificate private material;
- restricted payloads;
- unrestricted evidence;
- personal data not required for the event.

---

# Part XXII — Observability

## 119. Security Metrics

Recommended metrics:

```text
integration_security_authentication_failures_total
integration_security_authorization_failures_total
integration_security_callback_signature_failures_total
integration_security_replay_rejections_total
integration_security_secret_expiry_seconds
integration_security_certificate_expiry_seconds
integration_security_secret_rotation_failures_total
integration_security_support_sessions_active
integration_security_restricted_evidence_access_total
integration_security_tenant_isolation_violations_total
integration_security_residency_rejections_total
```

---

## 120. Logs

Security logs may include:

- actor;
- action;
- resource reference;
- tenant;
- result;
- reason;
- support-session reference;
- correlation;
- source identity.

They shall not contain credentials or restricted payloads.

---

## 121. Tracing

Security trace spans may include:

- authentication;
- tenant resolution;
- authorization;
- secret-reference authorization;
- callback verification;
- residency check;
- evidence-access decision.

---

## 122. Alerts

Alert on:

- secret near expiry;
- certificate near expiry;
- rotation failure;
- repeated authentication failure;
- callback forgery spike;
- replay spike;
- tenant mismatch;
- evidence-access anomaly;
- support session beyond expected duration;
- residency rejection spike;
- production secret used in non-production;
- revoked credential still referenced;
- Connector Instance active without valid credential.

---

# Part XXIII — Testing

## 123. Authentication Tests

Test:

- valid service identity;
- expired token;
- wrong audience;
- wrong environment;
- inactive Partner Application;
- invalid callback signature;
- invalid certificate;
- revoked key;
- missing authentication;
- authentication downgrade.

---

## 124. Authorization Tests

Test:

- allowed command;
- wrong role;
- correct role but wrong tenant;
- resource outside scope;
- production restriction;
- missing support session;
- expired support session;
- restricted evidence without permission;
- dual-approval command.

---

## 125. Tenant Isolation Tests

Test:

- cross-tenant Operation query;
- cross-tenant Connector Instance access;
- cross-tenant secret reference;
- cross-tenant Routing Policy;
- cross-tenant callback;
- cross-tenant file;
- cross-tenant Redis key;
- cross-tenant event;
- cross-tenant Temporal workflow signal;
- administrative masked view.

---

## 126. Secret Tests

Test:

- raw secret persistence rejection;
- secret resolution by unauthorized module;
- expired secret;
- revoked secret;
- rotation overlap;
- rollback;
- secret cache expiry;
- secret logging scan;
- developer environment separation;
- provider authentication after rotation.

---

## 127. Certificate Tests

Test:

- valid chain;
- expired certificate;
- revoked certificate;
- wrong hostname;
- wrong tenant;
- wrong environment;
- rotation overlap;
- certificate-pinning update;
- callback verification with current and next key.

---

## 128. Callback Security Tests

Test:

- forged signature;
- changed payload;
- replay;
- future timestamp;
- old timestamp;
- wrong provider account;
- endpoint enumeration;
- oversized payload;
- invalid schema after valid signature;
- repeated failures causing suspension.

---

## 129. File Security Tests

Test:

- unauthenticated source;
- malware;
- decompression bomb;
- path traversal;
- content-type mismatch;
- encrypted file with wrong key;
- oversized file;
- manual upload without support session;
- wrong tenant;
- quarantine access.

---

## 130. Data Protection Tests

Test:

- restricted field in logs;
- restricted field in Kafka event;
- provider request contains unnecessary data;
- provider response exposes unapproved fields;
- evidence export masking;
- data-residency route rejection;
- cross-border exception expiry;
- field-level encryption.

---

## 131. Support Access Tests

Test:

- session creation;
- approval;
- tenant scope;
- read-only default;
- expiration;
- revocation;
- break-glass alert;
- restricted evidence access;
- export audit;
- direct database denial.

---

## 132. Penetration Tests

Focus areas:

- public callbacks;
- partner APIs;
- file intake;
- support APIs;
- endpoint substitution;
- tenant enumeration;
- secret-reference enumeration;
- authorization bypass;
- denial of service;
- unsafe errors.

---

## 133. Architecture Fitness Functions

Automated checks shall verify:

1. raw secret types are never persistence fields.
2. Product Studio and Metadata Runtime contain no provider credentials.
3. Routing and Mapping cannot resolve raw secrets.
4. connector adapters resolve only Connector Instance-scoped secrets.
5. every tenant-scoped table contains Tenant ID.
6. repository methods enforce Tenant ID.
7. events include Tenant ID and exclude restricted payloads.
8. callbacks use verification and replay protection.
9. file processing occurs only after security scan.
10. production and non-production credentials are separated.
11. active Connector Instances require valid secret or certificate references.
12. support sessions require expiration and purpose.
13. restricted evidence access is audited.
14. data-residency policy is a mandatory routing filter.
15. operations overrides cannot bypass residency or tenant isolation.
16. logs and traces exclude credential and restricted fields.
17. secret and certificate expiry metrics exist.
18. security lifecycle events publish through outbox.
19. all management APIs have OpenAPI definitions.
20. cross-tenant negative tests run in continuous integration.

---

# Part XXIV — First Insurance Security Controls

## 134. VerifyVehicle

Controls:

- tenant-scoped Connector Instance;
- simulator-only credential in local and test;
- vehicle data minimization;
- masked vehicle identifier in logs;
- no production endpoint in development;
- restricted evidence access;
- route constrained by jurisdiction;
- Mapping cannot add unrelated Proposal data.

---

## 135. Payment

Controls:

- Payment provider secret scoped by tenant and account;
- tokenized payment method only;
- amount and currency integrity;
- callback signature and replay protection;
- no payment token in events or logs;
- unknown outcome enters reconciliation;
- support cannot clear idempotency manually;
- provider failover remains prohibited while outcome is uncertain.

---

## 136. Digital Signature

Controls:

- signer data minimized;
- signature-provider credentials tenant-scoped;
- callback verification;
- signed artifact in secure document storage;
- evidence export restricted;
- cancellation command authorized;
- retention and Legal Hold integrated.

---

## 137. Motor Registration

Controls:

- regulatory Connector Instance jurisdiction-scoped;
- submission evidence immutable;
- provider acknowledgment verified;
- correction requires domain-owned approval;
- regulatory files encrypted where required;
- deadline and incident alerts.

---

## 138. Bank Settlement File

Controls:

- authenticated secure file source;
- encrypted transfer;
- malware scan;
- file hash;
- tenant resolution from source account;
- amount and currency reconciliation;
- restricted access;
- duplicate file protection;
- archive retention.

---

## 139. First Security Acceptance Criteria

- tenant context is trusted and propagated;
- cross-tenant negative tests pass;
- raw secrets are absent from PostgreSQL and source;
- Connector Execution alone resolves secrets;
- rotation works with overlap;
- callback verification and replay protection work;
- file scan and quarantine work;
- restricted data is absent from logs and events;
- residency filters affect routing;
- support sessions expire and audit correctly;
- security incident can suspend Connector Instance;
- architecture fitness functions pass.

---

# Part XXV — Migration and Coexistence

## 140. Existing Security Inventory

Inventory:

- credentials;
- owners;
- storage locations;
- certificate expiry;
- shared accounts;
- callback authentication;
- file-transfer accounts;
- tenant mapping;
- provider regions;
- support access;
- known secrets in source or configuration;
- logging exposure;
- test-data sources.

---

## 141. Secret Migration

Recommended steps:

1. identify secret owner and purpose;
2. create secret in approved platform;
3. create Connector Instance reference;
4. validate lower environment;
5. rotate provider credential where possible;
6. activate new reference;
7. remove old application configuration;
8. scan source and history for exposure;
9. revoke old value;
10. record evidence.

---

## 142. Callback Security Migration

1. inventory current endpoint;
2. identify verification capability;
3. register Connector Instance;
4. introduce signature validation;
5. add replay protection;
6. run dual endpoint if necessary;
7. compare receipts;
8. retire old endpoint;
9. revoke old secret;
10. monitor.

---

## 143. Tenant Isolation Migration

Where legacy integrations are not tenant-aware:

- create explicit tenant mapping;
- import provider-account references;
- prevent shared global queries;
- partition idempotency;
- add Tenant ID constraints;
- migrate evidence;
- test negative access;
- reconcile active operations.

---

## 144. Coexistence

During coexistence:

- old and new credential paths are explicit;
- one active path is authoritative;
- callbacks deduplicate;
- evidence identifies path;
- no production secret is copied into the new system manually;
- rollback uses approved prior reference only.

---

# Part XXVI — Risks and Trade-Offs

## 145. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-SST-001 | Tenant ID trusted from payload | cross-tenant breach | trusted identity context |
| INTHUB-SST-002 | raw secrets stored in database | credential compromise | references only |
| INTHUB-SST-003 | connector resolves another tenant’s secret | cross-tenant provider access | scoped authorization |
| INTHUB-SST-004 | callback authentication relies on source IP | forgery risk | signature or certificate |
| INTHUB-SST-005 | support has unrestricted evidence access | privacy breach | support sessions and masking |
| INTHUB-SST-006 | production credential used in test | financial or data incident | environment constraints |
| INTHUB-SST-007 | residency check omitted from routing | regulatory breach | mandatory filter |
| INTHUB-SST-008 | secret rotation causes outage | service disruption | overlap and validation |
| INTHUB-SST-009 | restricted payload appears in telemetry | privacy breach | automated scanning |
| INTHUB-SST-010 | shared provider account hides tenant | reconciliation and access risk | explicit exception controls |
| INTHUB-SST-011 | revoked connector remains active | continued exposure | suspension and health checks |
| INTHUB-SST-012 | security controls delay first slice | delivery delay | simulator-first phased controls |

---

## 146. Trade-Offs

### 146.1 Shared Provider Accounts versus Isolation

Shared accounts may reduce commercial or operational cost.

They increase tenant-discrimination, reconciliation, and incident complexity.

### 146.2 Secret Caching versus Security

Short-lived memory caching may reduce latency.

It increases exposure and invalidation complexity.

### 146.3 Full Evidence versus Data Minimization

Detailed evidence improves support and audit.

Restricted object references and hashes reduce exposure.

### 146.4 Strict Residency versus Provider Availability

Residency filters may reduce provider choice.

They remain mandatory where legal or tenant policy requires them.

### 146.5 Support Usability versus Least Privilege

Broad support access is convenient.

Scoped support sessions protect tenant privacy and auditability.

---

# Part XXVII — Confirmed Decisions

## 147. Architecture Decisions

This document confirms:

1. Integration Hub uses zero-trust assumptions at external boundaries.
2. Tenant Context is derived from trusted identity or Connector configuration.
3. tenant isolation is enforced across APIs, persistence, Kafka, Redis, Temporal, evidence, and operations.
4. raw secrets remain in the approved secrets platform.
5. Connector Execution is the primary secret-resolution boundary.
6. Connector Instances store secret and certificate references only.
7. credentials and certificates are environment-, tenant-, provider-account-, and purpose-scoped.
8. controlled overlap is supported for rotation.
9. material callbacks require cryptographic verification and replay protection.
10. secure file intake requires authenticated source, scanning, hashing, and quarantine.
11. data classification affects routing, logging, evidence, and support access.
12. data residency is a mandatory routing constraint.
13. operations overrides cannot bypass tenant or residency controls.
14. support access requires temporary scoped sessions.
15. restricted evidence access and export are audited.
16. PostgreSQL stores security metadata and references, not raw secrets.
17. security lifecycle events publish through transactional outbox.
18. OpenAPI governs security-management APIs.
19. first controls cover VerifyVehicle, Payment, signature, motor registration, and bank settlement.
20. the next document is `integration-hub/10-integration-api-and-event-catalogue.md`.

---

# Part XXVIII — Review and Approval

## 148. Review Questions

1. Is the trust model complete?
2. Are identity and authorization layers clear?
3. Is Tenant Context derived and propagated safely?
4. Are persistence and cache isolation sufficient?
5. Is the secret-resolution boundary correct?
6. Are rotation and revocation processes complete?
7. Are certificate controls sufficient?
8. Are callback and file-security controls strong enough?
9. Are classification and minimization rules clear?
10. Is data-residency enforcement complete?
11. Are logging, events, traces, and evidence protected?
12. Is support access sufficiently constrained?
13. Are audit and incident-response controls practical?
14. Are first insurance controls appropriate?
15. Can the API and event catalogue proceed from this design?

---

## 149. Approval Criteria

This document may move from `Draft` to `Review` when:

- trust model;
- identity;
- authorization;
- tenant isolation;
- secret management;
- key and certificate management;
- callback security;
- file security;
- classification;
- minimization;
- residency;
- encryption;
- telemetry;
- evidence;
- support;
- audit;
- threat model;
- incident response;
- persistence;
- APIs;
- events;
- observability;
- testing;
- first insurance controls;
- migration;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Security Architect approves;
- Foundation Identity Architect approves;
- Connector Platform Lead approves;
- Data Protection Officer approves;
- API and Event Architects approve;
- Operations Architect approves;
- Quality Architect approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 150. References

### 150.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- `integration-hub/05-mapping-and-transformation-runtime.md`
- `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
- `integration-hub/07-outbound-integration-orchestration.md`
- `integration-hub/08-routing-resilience-and-idempotency.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 150.2 Technology References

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

### 150.3 Architecture Reference Areas

- zero-trust integration;
- multi-tenant isolation;
- secrets management;
- certificate lifecycle;
- callback security;
- data classification;
- data residency;
- least privilege;
- support access;
- security incident response.
