# Integration Hub Capability and Module Architecture
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-CMA-002  
Owner: Integration Hub Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the capability architecture, module decomposition, dependency rules, deployment boundaries, persistence ownership, runtime responsibilities, and extraction strategy for the Integration Hub.

It translates the vision and principles into an implementation-oriented architecture that can be used to:

- structure the repository;
- define Java modules and package boundaries;
- assign team ownership;
- define data ownership;
- design deployment units;
- create architecture fitness functions;
- control dependencies;
- plan phased delivery;
- prevent provider-specific leakage;
- preserve tenant and security controls;
- support future service extraction;
- align Product Studio, Metadata Runtime, Insurance Domain, and Foundation capabilities.

The Integration Hub shall begin as a strongly modular platform capability.

A modular-monolith deployment is acceptable initially when it preserves:

- strict module ownership;
- separate schemas or clearly owned tables;
- explicit API and event contracts;
- no direct cross-module persistence access;
- no provider-specific imports outside connector modules;
- independent test suites;
- extraction-ready boundaries.

The architecture shall support future extraction of high-scale or independently operated capabilities without requiring business-contract redesign.

This document prevents common implementation failures such as:

- creating one large integration package with no ownership;
- mixing connector adapters with canonical models;
- allowing mappings to call domain repositories;
- allowing routing logic to read provider secrets;
- allowing callback endpoints to write domain state;
- allowing reconciliation to mutate business tables;
- putting all provider DTOs into a shared common library;
- using one shared database model for every integration concern;
- coupling connector health to business status;
- creating workflow code that owns integration state;
- creating deployment boundaries before capability boundaries;
- using shared utility modules as hidden dependency shortcuts;
- placing security, idempotency, and observability as optional wrappers;
- exposing generic internal tables as public APIs;
- creating one connector per customer instead of reusable Connector Definitions and tenant-scoped Connector Instances.

---

## 2. Relationship to Other Documents

This document follows:

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`

It precedes:

1. `integration-hub/03-canonical-integration-model.md`
2. `integration-hub/04-connector-and-provider-architecture.md`
3. `integration-hub/05-mapping-and-transformation-runtime.md`
4. `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
5. `integration-hub/07-outbound-integration-orchestration.md`
6. `integration-hub/08-routing-resilience-and-idempotency.md`
7. `integration-hub/09-security-secrets-and-tenant-isolation.md`
8. `integration-hub/10-integration-api-and-event-catalogue.md`
9. `integration-hub/11-observability-reconciliation-and-operations.md`
10. `integration-hub/12-integration-test-strategy.md`
11. `integration-hub/13-integration-hub-delivery-roadmap.md`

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
- Enterprise Architects;
- Platform Architects;
- Engineering Leads;
- Backend Engineers;
- Integration Engineers;
- Security Architects;
- API and Event Architects;
- Workflow Architects;
- Data Architects;
- Operations Engineers;
- Quality Engineers;
- Delivery Managers;
- Architecture Review Boards.

---

## 4. Architectural Objectives

The module architecture shall:

1. preserve canonical-provider separation;
2. preserve domain ownership;
3. separate execution, routing, mapping, connector, evidence, and reconciliation concerns;
4. make tenant isolation explicit;
5. support a modular-monolith starting point;
6. support future service extraction;
7. centralize cross-cutting platform controls without creating a shared-business module;
8. define one owner for each table and event;
9. isolate provider libraries;
10. make architecture rules executable;
11. align repository and deployment structure;
12. support provider simulators;
13. support independent connector certification;
14. support operational management;
15. support the first motor vehicle-verification slice.

---

# Part I — Capability Map

## 5. Integration Hub Capability Domains

The Integration Hub consists of the following major capabilities:

```text
Integration Catalogue
Canonical Operation Management
Execution Management
Routing
Connector Management
Mapping and Transformation
Inbound Gateway
Outbound Execution
File and Batch Processing
Resilience and Traffic Control
Idempotency and Duplicate Control
Integration Evidence
Reconciliation
Operational Management
Security and Tenant Enforcement
Observability
Provider Simulation and Certification
```

---

## 6. Capability Context Diagram

```mermaid
flowchart TB
    Consumers["Internal Domains and Platform Capabilities"]
    Catalogue["Integration Catalogue"]
    Execution["Execution Management"]
    Routing["Routing"]
    Mapping["Mapping and Transformation"]
    Connector["Connector Runtime"]
    Inbound["Inbound Gateway"]
    File["File and Batch"]
    Resilience["Resilience and Traffic Control"]
    Evidence["Integration Evidence"]
    Reconciliation["Reconciliation"]
    Operations["Operational Management"]
    Security["Security and Tenant Enforcement"]
    External["External Providers, Partners, and Legacy Systems"]

    Consumers --> Catalogue
    Consumers --> Execution
    Execution --> Routing
    Routing --> Connector
    Execution --> Mapping
    Connector --> Mapping
    Connector --> Resilience
    Connector --> External
    External --> Inbound
    External --> File
    Inbound --> Execution
    File --> Execution
    Execution --> Evidence
    Connector --> Evidence
    Evidence --> Reconciliation
    Reconciliation --> Operations
    Security --> Catalogue
    Security --> Execution
    Security --> Connector
    Security --> Inbound
    Operations --> Connector
```

---

## 7. Capability Ownership Summary

| Capability | Owns | Does Not Own |
|---|---|---|
| Integration Catalogue | canonical operation metadata | domain business rules |
| Execution Management | operation lifecycle and attempts | domain lifecycle |
| Routing | provider and connector selection | business authorization |
| Connector Management | definitions, versions, instances | provider business state |
| Mapping Runtime | canonical-provider transformations | domain data model |
| Inbound Gateway | verified external intake | domain commands |
| Outbound Execution | provider submission | domain orchestration |
| File and Batch | file lifecycle and record validation | financial or policy state |
| Resilience | timeout, retry, circuit, rate controls | business recovery decisions |
| Idempotency | duplicate side-effect prevention | domain aggregate identity |
| Evidence | execution and provider evidence | business audit ownership |
| Reconciliation | mismatch detection | silent business correction |
| Operational Management | safe inspection and control | direct domain editing |
| Security | tenant and secret enforcement | enterprise identity ownership |
| Observability | metrics, traces, connector health | business reporting |
| Certification | connector test evidence | commercial provider approval |

---

# Part II — Module Decomposition

## 8. Recommended Module Set

A recommended initial Java module decomposition is:

```text
integration-hub/
  integration-catalogue/
  integration-execution/
  integration-routing/
  integration-mapping/
  integration-connectors-api/
  integration-connectors/
  integration-inbound/
  integration-file/
  integration-resilience/
  integration-idempotency/
  integration-evidence/
  integration-reconciliation/
  integration-operations/
  integration-security/
  integration-observability/
  integration-certification/
  integration-application/
```

The exact build structure may use Maven or Gradle modules, but ownership boundaries shall remain equivalent.

---

## 9. Integration Catalogue Module

### Responsibilities

- Canonical Operation Definition;
- operation version;
- request schema reference;
- result schema reference;
- error catalogue;
- classification;
- timeout-policy reference;
- idempotency-policy reference;
- evidence-policy reference;
- supported connector capability;
- lifecycle and deprecation.

### Owns

```text
canonical_operation_definition
canonical_operation_version
canonical_error_definition
operation_policy_reference
```

### Exposes

- query canonical operation;
- validate operation version;
- list supported connectors;
- resolve active definition.

### Does Not Own

- Integration Operation instance;
- provider routing;
- mapping execution;
- domain business logic.

---

## 10. Integration Execution Module

### Responsibilities

- Integration Operation;
- Integration Attempt;
- execution lifecycle;
- transition history;
- operation status;
- operation correlation;
- cancellation eligibility;
- retry eligibility;
- local orchestration state;
- outbox.

### Owns

```text
integration_operation
integration_attempt
integration_transition
integration_outbox
```

### Exposes

- create operation;
- validate operation;
- submit operation;
- record attempt;
- complete operation;
- fail operation;
- cancel operation;
- query operation status.

### Does Not Own

- provider selection policy;
- provider adapter implementation;
- domain business transition;
- mapping definitions.

---

## 11. Integration Routing Module

### Responsibilities

- Routing Policy;
- Routing Policy Version;
- routing criteria;
- connector candidate evaluation;
- provider health input;
- fallback policy;
- routing decision evidence;
- effective dating.

### Owns

```text
routing_policy
routing_policy_version
routing_rule
routing_decision
```

### Exposes

- resolve Connector Instance;
- explain routing decision;
- validate routing policy;
- simulate routing;
- list eligible connectors.

### Does Not Own

- connector credentials;
- connector execution;
- domain authorization;
- provider health measurement.

---

## 12. Integration Mapping Module

### Responsibilities

- Mapping Artifact;
- Mapping Version;
- request transformation;
- response transformation;
- callback transformation;
- error transformation;
- status transformation;
- file record transformation;
- mapping validation;
- mapping test examples;
- mapping evidence.

### Owns

```text
mapping_artifact
mapping_version
mapping_test_case
mapping_execution_evidence
reference_code_mapping
```

### Exposes

- validate mapping;
- execute request mapping;
- execute response mapping;
- execute callback mapping;
- execute error mapping;
- simulate mapping;
- retrieve Mapping Version.

### Does Not Own

- provider transport;
- domain business interpretation;
- secret access;
- routing decision.

---

## 13. Connector Contract Module

The `integration-connectors-api` module defines stable connector interfaces.

### Responsibilities

- connector execution interface;
- request and response abstractions;
- callback-verification interface;
- connector health interface;
- certification hooks;
- capability metadata;
- provider-reference abstraction.

### Constraints

- no provider libraries;
- no provider-specific DTOs;
- no database repositories;
- no domain imports;
- stable and versioned.

---

## 14. Connector Adapter Modules

Provider adapters reside under `integration-connectors/`.

Recommended structure:

```text
integration-connectors/
  connector-payment-simulator/
  connector-vehicle-simulator/
  connector-email-simulator/
  connector-signature-simulator/
  connector-registry-simulator/
  connector-accounting-simulator/
  connector-provider-x/
  connector-provider-y/
```

### Responsibilities

- provider client;
- provider DTOs;
- provider authentication;
- provider request construction;
- provider response parsing;
- provider-specific error extraction;
- provider-specific callback verification;
- provider health probe.

### Constraints

- adapters implement connector interfaces;
- adapters do not import insurance domain modules;
- adapters do not own operation lifecycle;
- adapters do not write shared Integration Hub tables directly except through approved ports;
- adapters do not store raw secrets.

---

## 15. Inbound Gateway Module

### Responsibilities

- partner inbound APIs;
- provider callback entry;
- external event entry;
- source authentication;
- signature verification;
- replay protection;
- schema validation;
- Connector Instance resolution;
- callback receipt;
- canonical normalization handoff;
- quarantine.

### Owns

```text
callback_receipt
callback_replay_record
inbound_request_record
inbound_quarantine
```

### Does Not Own

- domain state;
- provider outbound execution;
- file-batch processing;
- business authorization decisions beyond connector and partner access.

---

## 16. File and Batch Module

### Responsibilities

- file-batch lifecycle;
- secure intake;
- file hash;
- malware-scan result reference;
- schema validation;
- duplicate-file detection;
- row parsing;
- row-level error;
- record normalization;
- batch reconciliation;
- archive reference.

### Owns

```text
file_batch
file_batch_item
file_schema_definition
file_quarantine
file_batch_transition
```

### Exposes

- register batch;
- validate batch;
- process batch;
- query errors;
- retry eligible records;
- close batch;
- retrieve batch evidence.

---

## 17. Resilience Module

### Responsibilities

- timeout policy;
- retry policy;
- backoff;
- jitter;
- circuit breaker;
- bulkhead;
- rate limit;
- queue policy;
- provider degradation behavior;
- execution-policy resolution.

### Owns

```text
resilience_policy
resilience_policy_version
rate_limit_policy
bulkhead_policy
```

Runtime state for circuit breakers and rate limits may use Redis or in-memory technology according to scale and safety.

### Does Not Own

- business fallback approval;
- routing rules;
- idempotency records;
- provider-health ownership.

---

## 18. Idempotency Module

### Responsibilities

- canonical idempotency record;
- request fingerprint;
- duplicate detection;
- replay response;
- key conflict;
- callback duplicate detection;
- file duplicate detection;
- provider-idempotency reference.

### Owns

```text
integration_idempotency
callback_idempotency
file_idempotency
```

### Exposes

- reserve idempotency key;
- verify fingerprint;
- return existing result;
- record provider reference;
- complete idempotency record;
- expire record.

---

## 19. Evidence Module

### Responsibilities

- Integration Evidence;
- request hash;
- response hash;
- Connector Version;
- Mapping Version;
- routing evidence;
- external reference;
- retry history reference;
- callback evidence;
- file evidence;
- retention classification;
- evidence query.

### Owns

```text
integration_evidence
integration_evidence_item
provider_reference
evidence_access_audit
```

### Does Not Own

- enterprise business audit;
- domain decision evidence;
- raw secret data;
- unrestricted provider payload exposure.

---

## 20. Reconciliation Module

### Responsibilities

- Reconciliation Run;
- Reconciliation Item;
- source-provider comparison;
- count comparison;
- amount comparison;
- status comparison;
- tolerance;
- exception;
- resolution evidence;
- scheduled reconciliation.

### Owns

```text
reconciliation_run
reconciliation_item
reconciliation_exception
reconciliation_resolution
```

### Does Not Own

- direct domain correction;
- financial ledger;
- provider settlement state;
- business approval.

---

## 21. Operations Module

### Responsibilities

- operational query facade;
- retry command;
- cancel command;
- connector suspension;
- connector activation;
- quarantine management;
- routing override under approval;
- support-session enforcement;
- operational dashboards API;
- runbook links.

### Constraints

Operations actions must call owning module APIs.

The Operations module shall not bypass:

- idempotency;
- lifecycle;
- authorization;
- audit;
- evidence.

---

## 22. Security Module

### Responsibilities

- tenant enforcement;
- Connector Instance access;
- secret-reference resolution port;
- partner authentication integration;
- callback-authentication policy;
- data-classification enforcement;
- support-session validation;
- data-residency checks;
- security-audit hooks.

### Does Not Own

- enterprise Identity;
- secrets storage;
- key-management infrastructure;
- domain authority.

It consumes Foundation capabilities.

---

## 23. Observability Module

### Responsibilities

- standard metrics;
- tracing attributes;
- connector health aggregation;
- provider health status;
- logging policy;
- operation timeline projection;
- alert signals.

### Owns

Operational projections may be stored where necessary, but authoritative operation state remains in the Execution module.

---

## 24. Certification Module

### Responsibilities

- connector certification case;
- supported operations;
- test evidence;
- security approval;
- performance evidence;
- callback certification;
- reconciliation certification;
- known limitations;
- expiry;
- recertification.

### Owns

```text
connector_certification
connector_certification_item
connector_certification_evidence
```

---

## 25. Application Assembly Module

The `integration-application` module:

- assembles modules;
- provides Spring Boot entry points;
- configures adapters;
- exposes REST APIs;
- configures Kafka consumers and producers;
- configures Temporal workers;
- wires security;
- exposes health endpoints.

It shall not contain business logic.

---

# Part III — Dependency Rules

## 26. Allowed Dependency Direction

```mermaid
flowchart TB
    App["Application Assembly"]
    Ops["Operations and API Adapters"]
    Exec["Execution"]
    Route["Routing"]
    Map["Mapping"]
    ConnAPI["Connector Contracts"]
    Conn["Connector Adapters"]
    Evidence["Evidence"]
    Recon["Reconciliation"]
    Security["Security"]
    Foundation["Foundation Ports"]

    App --> Ops
    Ops --> Exec
    Exec --> Route
    Exec --> Map
    Exec --> ConnAPI
    Conn --> ConnAPI
    Exec --> Evidence
    Recon --> Evidence
    Ops --> Recon
    Security --> Foundation
    Exec --> Security
    Conn --> Foundation
```

---

## 27. Dependency Constraints

### Canonical Core

Canonical operation and execution modules may depend on:

- shared Foundation value types;
- tenant context abstractions;
- audit ports;
- time and identifier abstractions.

They shall not depend on:

- provider modules;
- insurance modules;
- UI modules;
- external SDKs.

### Connector Adapters

Connector adapters may depend on:

- connector contract module;
- Foundation HTTP and secret ports;
- provider SDK;
- mapping ports where approved;
- resilience ports.

They shall not depend on:

- domain repositories;
- Product Studio;
- Metadata Runtime persistence;
- operations UI.

### Operations

Operations may depend on module application services.

It shall not depend directly on repositories from multiple modules.

---

## 28. Shared Kernel Rules

A small shared kernel may contain:

```text
TenantId
CorrelationId
OperationId
ConnectorId
MappingId
Money
TimeInterval
DataClassification
ProblemCode
```

The shared kernel shall not contain:

- provider DTOs;
- domain aggregates;
- persistence entities;
- generic mutable maps used as business models;
- broad utility classes that bypass ownership.

---

## 29. Forbidden Dependencies

Automated architecture tests shall reject:

- insurance domain → provider adapter;
- Product Studio → provider SDK;
- Metadata Runtime → provider SDK;
- connector adapter → insurance repository;
- routing → secret store implementation;
- mapping → domain repository;
- operations API → direct table access;
- reconciliation → domain database;
- callback gateway → domain table;
- any module → another module’s persistence entity.

---

# Part IV — Ports and Adapters Architecture

## 30. Core Ports

The Integration Hub should expose ports such as:

```text
CanonicalOperationCatalogue
IntegrationOperationCommandPort
IntegrationOperationQueryPort
ConnectorRegistryPort
ConnectorExecutionPort
RoutingDecisionPort
MappingExecutionPort
IdempotencyPort
EvidencePort
ReconciliationPort
SecretReferencePort
AuditPort
ClockPort
EventPublicationPort
```

---

## 31. Inbound Adapters

Inbound adapters include:

- REST controllers;
- Kafka consumers;
- callback controllers;
- file listeners;
- scheduled jobs;
- Temporal workflow starters;
- operations console APIs.

---

## 32. Outbound Adapters

Outbound adapters include:

- PostgreSQL repositories;
- Kafka publisher;
- Redis rate-limit store;
- Temporal Activities;
- secrets provider;
- object storage;
- provider HTTP clients;
- file-transfer clients;
- observability exporters.

---

## 33. Domain Independence

The core Integration Hub modules shall compile and test without importing insurance-specific aggregates.

Insurance-specific canonical operation schemas may live in:

- versioned contract modules;
- operation catalogue artifacts;
- domain-owned contract packages;

but provider execution remains generic.

---

# Part V — Runtime Interaction Model

## 34. Synchronous Operation Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Domain Service
    participant Exec as Execution Module
    participant Route as Routing Module
    participant Map as Mapping Module
    participant Conn as Connector Adapter
    participant Provider as External Provider
    participant Evidence as Evidence Module

    Domain->>Exec: Create canonical operation
    Exec->>Route: Resolve connector
    Route-->>Exec: Routing decision
    Exec->>Map: Map canonical request
    Map-->>Exec: Provider request
    Exec->>Conn: Execute
    Conn->>Provider: Provider call
    Provider-->>Conn: Provider response
    Conn-->>Exec: Provider result
    Exec->>Map: Normalize response
    Map-->>Exec: Canonical result
    Exec->>Evidence: Store execution evidence
    Exec-->>Domain: Normalized result
```

---

## 35. Asynchronous Callback Flow

```mermaid
sequenceDiagram
    autonumber
    participant Domain as Domain Service
    participant Exec as Execution Module
    participant Conn as Connector Adapter
    participant Provider as External Provider
    participant Inbound as Inbound Gateway
    participant Evidence as Evidence Module

    Domain->>Exec: Create asynchronous operation
    Exec->>Conn: Submit provider request
    Conn->>Provider: Submit
    Provider-->>Conn: Accepted with reference
    Conn-->>Exec: Awaiting callback
    Provider->>Inbound: Callback
    Inbound->>Inbound: Verify and deduplicate
    Inbound->>Exec: Apply normalized callback
    Exec->>Evidence: Store callback and result evidence
    Exec-->>Domain: Integration result event
```

---

## 36. File Batch Flow

```mermaid
flowchart LR
    Source["External File Source"]
    Gateway["Secure File Intake"]
    Batch["File and Batch Module"]
    Validate["Schema and Malware Validation"]
    Map["Record Mapping"]
    Operation["Canonical Operations"]
    Recon["Batch Reconciliation"]
    Archive["Evidence Archive"]

    Source --> Gateway
    Gateway --> Batch
    Batch --> Validate
    Validate --> Map
    Map --> Operation
    Operation --> Recon
    Recon --> Archive
```

---

# Part VI — Persistence Architecture

## 37. Schema Ownership

Initial implementation may use one PostgreSQL database with module-owned schemas:

```text
integration_catalogue
integration_execution
integration_routing
integration_mapping
integration_inbound
integration_file
integration_evidence
integration_reconciliation
integration_certification
```

A simpler initial approach may use one `integration_hub` schema if table ownership remains explicit and architecture tests prohibit cross-module repository access.

The preferred long-term model is schema-per-capability where operationally practical.

---

## 38. Table Ownership Matrix

| Table Group | Owning Module |
|---|---|
| canonical operation definitions | Catalogue |
| operations, attempts, transitions | Execution |
| routing policies and decisions | Routing |
| mapping artifacts and versions | Mapping |
| callback receipts and quarantine | Inbound |
| file batches and items | File |
| idempotency records | Idempotency |
| evidence and provider references | Evidence |
| reconciliation runs and exceptions | Reconciliation |
| connector certification | Certification |
| outbox | owning transactional module |

---

## 39. Transaction Boundaries

Local transactions shall be short and module-owned.

A typical outbound operation uses:

1. create Integration Operation and idempotency reservation;
2. commit;
3. resolve routing and mapping;
4. invoke provider;
5. commit result and evidence;
6. publish event through outbox.

Provider calls shall not run inside a long database transaction.

---

## 40. Cross-Module Transactions

Cross-module distributed database transactions are prohibited.

Coordination uses:

- application services;
- local transactions;
- events;
- idempotency;
- reconciliation.

Modules within one deployable may coordinate synchronously while preserving ownership.

---

## 41. JSON Usage

JSON may store:

- versioned canonical request;
- versioned normalized result;
- mapping warnings;
- connector non-secret configuration;
- provider evidence metadata.

Relational columns shall store:

- Tenant ID;
- Operation ID;
- operation name;
- status;
- connector;
- mapping version;
- provider reference;
- timestamps;
- correlation;
- classification;
- reconciliation state.

---

# Part VII — Deployment Architecture

## 42. Initial Deployment Model

The recommended first deployment is a modular-monolith Integration Hub application.

Benefits:

- simpler operations;
- easier local development;
- simpler transaction handling;
- lower deployment overhead;
- faster first vertical slice.

Required safeguards:

- module dependency tests;
- schema ownership;
- internal APIs;
- no shared repositories;
- separate connector packages;
- independent contract tests;
- explicit events.

---

## 43. Initial Runtime Components

The deployment may contain:

- Integration Hub REST API;
- callback gateway;
- Kafka consumers and producers;
- Temporal workers;
- provider connector workers;
- file-processing workers;
- reconciliation workers;
- operations API.

These may begin in one deployable and later scale independently.

---

## 44. Horizontal Scaling

Stateless application nodes may scale horizontally.

State coordination relies on:

- PostgreSQL;
- Kafka;
- Redis for safe runtime controls;
- Temporal;
- object storage.

Idempotency and routing must remain correct under concurrent nodes.

---

## 45. Connector Isolation

High-risk or high-volume connectors may later run in separate deployables when justified by:

- provider SDK conflicts;
- security isolation;
- data residency;
- independent scale;
- independent release cadence;
- resource consumption;
- certification constraints.

The connector contract shall remain unchanged.

---

## 46. Callback Gateway Isolation

The callback gateway may later be isolated because it is:

- internet-facing;
- security-sensitive;
- burst-prone;
- provider-specific in traffic behavior.

It still uses the same Inbound Gateway module contracts.

---

## 47. File Worker Isolation

File processing may later be isolated for:

- large batches;
- CPU or memory intensity;
- malware-scan integration;
- separate operational scaling;
- long-running ingestion.

---

# Part VIII — Extraction Strategy

## 48. Extraction Criteria

A module may be extracted when one or more conditions apply:

- independently owned team;
- independent release cadence;
- independent scale;
- independent availability;
- data residency;
- security isolation;
- provider SDK incompatibility;
- operational bottleneck;
- regulatory boundary.

---

## 49. Likely Extraction Candidates

Potential early candidates:

```text
Callback Gateway
File and Batch Processing
Payment Connectors
Provider Connector Workers
Reconciliation Workers
Operations Console Backend
```

---

## 50. Extraction Preconditions

Before extraction:

- stable REST or event contract exists;
- module persistence ownership is clear;
- no direct repository dependency exists;
- idempotency works across process boundaries;
- observability spans the boundary;
- deployment and rollback are defined;
- performance benefit is demonstrated.

---

## 51. Extraction Is Not a Goal by Itself

The architecture shall not split modules merely to increase service count.

A well-structured modular monolith is preferable to an operationally expensive distributed system with weak boundaries.

---

# Part IX — Security and Tenant Architecture

## 52. Tenant Enforcement Points

Tenant checks occur at:

- inbound API;
- callback resolution;
- file source resolution;
- operation creation;
- routing;
- Connector Instance lookup;
- secret-reference resolution;
- evidence query;
- reconciliation query;
- operations command;
- event consumption.

---

## 53. Secret Boundary

Only connector execution infrastructure may resolve secret references.

Routing, mapping, and domain callers shall not receive raw secret values.

---

## 54. Connector Instance Isolation

A Connector Instance is scoped by:

- Tenant ID;
- environment;
- provider account;
- jurisdiction;
- product or channel where required;
- effective interval.

Cross-tenant Connector Instance reuse is prohibited unless the credential and commercial model are explicitly shared and approved.

---

## 55. Data Residency Boundary

The routing decision must reject connectors that violate:

- tenant residency policy;
- jurisdiction;
- data classification;
- provider processing location;
- storage policy.

---

# Part X — Workflow Architecture

## 56. Workflow Responsibilities

Temporal workflows may coordinate:

- asynchronous submission;
- callback waiting;
- polling;
- retry timing;
- operation expiry;
- batch progress;
- reconciliation schedules;
- certification workflows.

---

## 57. Workflow-to-Module Boundary

Workflows call module application services through Activities.

They do not:

- write repositories directly;
- own Connector state;
- own Integration Operation state;
- own domain state.

---

## 58. Workflow Identifiers

Recommended deterministic IDs:

```text
integration-operation:{tenantId}:{operationId}
file-batch:{tenantId}:{batchId}
reconciliation:{tenantId}:{reconciliationId}
connector-certification:{connectorVersionId}
```

---

## 59. Workflow Versioning

Workflow changes require:

- replay tests;
- version markers;
- backward-compatible Activities;
- migration or completion strategy for active histories.

---

# Part XI — Event Architecture

## 60. Module Events

Each module may publish owned events.

Examples:

### Catalogue

```text
CanonicalOperationVersionPublished
CanonicalOperationDeprecated
```

### Execution

```text
IntegrationOperationCreated
IntegrationOperationSubmitted
IntegrationOperationCompleted
IntegrationOperationFailed
```

### Routing

```text
RoutingPolicyActivated
RoutingDecisionRecorded
```

### Connector

```text
ConnectorActivated
ConnectorDegraded
ConnectorSuspended
```

### Inbound

```text
IntegrationCallbackReceived
IntegrationCallbackRejected
IntegrationFileBatchReceived
```

### Reconciliation

```text
IntegrationReconciliationCompleted
IntegrationReconciliationExceptionDetected
```

---

## 61. Internal Module Events versus External Events

Some events may remain internal implementation events.

Public Integration Hub events must be:

- stable;
- versioned;
- documented;
- minimized;
- owner-assigned.

---

## 62. Event Keying

Recommended keys:

- Operation ID for Integration Operation events;
- Connector Instance ID for connector lifecycle events;
- Batch ID for file events;
- Reconciliation ID for reconciliation events.

---

# Part XII — API Architecture

## 63. API Groups

Recommended API groups:

```text
/api/integration-hub/v1/operations
/api/integration-hub/v1/catalogue
/api/integration-hub/v1/connectors
/api/integration-hub/v1/routing-policies
/api/integration-hub/v1/mappings
/api/integration-hub/v1/file-batches
/api/integration-hub/v1/reconciliations
/api/integration-hub/v1/certifications
/api/integration-hub/v1/operations-admin
```

---

## 64. Internal and Administrative APIs

APIs shall be classified:

```text
INTERNAL_EXECUTION
INTERNAL_QUERY
PARTNER
PROVIDER_CALLBACK
ADMINISTRATIVE
OPERATIONS
```

Administrative and operations APIs require stronger authorization and audit.

---

## 65. No Repository-Shaped APIs

APIs shall expose business and operational intent.

They shall not expose generic table CRUD.

Examples:

```text
POST /connectors/{id}/commands/validate
POST /connectors/{id}/commands/activate
POST /operations/{id}/commands/retry
POST /reconciliations/{id}/commands/resolve
```

---

# Part XIII — Team Ownership

## 66. Suggested Team Topology

### Integration Core Team

Owns:

- Catalogue;
- Execution;
- Routing;
- Idempotency;
- Evidence;
- API contracts.

### Connector Platform Team

Owns:

- connector contract;
- connector framework;
- provider adapters;
- certification.

### Inbound and File Team

Owns:

- callback gateway;
- partner intake;
- file and batch processing.

### Operations and Reconciliation Team

Owns:

- operational management;
- reconciliation;
- health;
- dashboards;
- runbooks.

### Security Enabling Team

Supports:

- tenant enforcement;
- secrets;
- callback security;
- data residency;
- threat modeling.

An initial smaller program may combine teams while preserving ownership.

---

## 67. Ownership Continuity

The team that builds a module should initially support it in production.

Connector ownership shall remain explicit after certification.

---

# Part XIV — First Motor Implementation Map

## 68. First Module Slice

The first vehicle-verification slice requires:

```text
Integration Catalogue
Integration Execution
Integration Routing
Integration Mapping
Connector Contract
Vehicle Provider Simulator Connector
Integration Evidence
Integration Security
Integration Observability
Integration Application
```

---

## 69. Deferred Modules in First Slice

The first synchronous slice may defer full implementation of:

- File and Batch;
- Reconciliation beyond basic evidence;
- callback gateway;
- certification UI;
- advanced routing;
- alternate provider failover;
- operations UI.

Interfaces and module boundaries should still exist.

---

## 70. First Slice Flow

```mermaid
flowchart LR
    Proposal["Proposal and Quote"]
    Catalogue["Operation Catalogue"]
    Exec["Execution"]
    Route["Routing"]
    Map["Mapping"]
    Simulator["Vehicle Simulator Connector"]
    Evidence["Evidence"]
    ProposalResult["Proposal Verification Command"]

    Proposal --> Catalogue
    Catalogue --> Exec
    Exec --> Route
    Route --> Map
    Map --> Simulator
    Simulator --> Map
    Map --> Evidence
    Evidence --> Exec
    Exec --> ProposalResult
```

---

## 71. First Slice Acceptance Criteria

- `VerifyVehicle` operation version exists;
- operation creation is tenant-scoped;
- one routing policy resolves one Connector Instance;
- request and response mappings are versioned;
- vehicle simulator connector implements connector contract;
- timeout and retry policies are resolved;
- idempotency prevents duplicate provider execution;
- operation and attempt states are persisted;
- evidence records connector and mapping versions;
- normalized result contains no provider DTO;
- Proposal applies the result through its own command;
- traces span domain, Hub, and simulator;
- architecture tests reject provider imports in domain modules.

---

# Part XV — Architecture Fitness Functions

## 72. Module Boundary Checks

Automated checks shall verify:

1. provider adapters implement connector interfaces.
2. canonical modules do not import provider packages.
3. domain modules do not import connector adapters.
4. repositories are accessed only by owning modules.
5. application assembly contains no business logic.
6. operations APIs call application services, not repositories.
7. mapping does not import domain repositories.
8. reconciliation does not write domain persistence.
9. inbound gateway does not write domain persistence.
10. secrets are resolved only through security-approved ports.

---

## 73. Persistence Checks

Automated checks shall verify:

- table ownership;
- no cross-schema query from module repositories;
- Tenant ID constraints;
- optimistic locking;
- outbox presence;
- migration ownership;
- JSON usage restrictions;
- idempotency unique constraints.

---

## 74. API and Event Checks

Automated checks shall verify:

- OpenAPI exists;
- explicit command endpoints;
- standard error model;
- tenant context;
- event envelope;
- event version;
- no sensitive payload;
- compatibility tests.

---

# Part XVI — Risks and Trade-Offs

## 75. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-CMA-001 | one monolithic module emerges | weak ownership | explicit module map |
| INTHUB-CMA-002 | connector adapters import domain models | provider leakage | contract module and tests |
| INTHUB-CMA-003 | shared utilities bypass boundaries | hidden coupling | small shared kernel |
| INTHUB-CMA-004 | one schema permits cross-module access | ownership erosion | repository and schema checks |
| INTHUB-CMA-005 | premature extraction increases complexity | slower delivery | evidence-based extraction |
| INTHUB-CMA-006 | mapping becomes embedded in connectors | poor reuse and governance | mapping module |
| INTHUB-CMA-007 | operations bypass lifecycle | unsafe intervention | application-service commands |
| INTHUB-CMA-008 | reconciliation mutates domain state | business corruption | exception-only boundary |
| INTHUB-CMA-009 | workflow owns operation state | duplicated truth | execution ownership |
| INTHUB-CMA-010 | callback gateway becomes direct domain path | security and ownership failure | inbound normalization |
| INTHUB-CMA-011 | connector instance scope is unclear | tenant credential risk | explicit tenant scope |
| INTHUB-CMA-012 | module count slows first slice | delivery delay | phased module implementation |

---

## 76. Trade-Offs

### 76.1 Modular Monolith versus Independent Services

A modular monolith reduces deployment complexity and accelerates the first slice.

It requires strong automated boundary enforcement.

### 76.2 Separate Mapping Module versus Connector Simplicity

A separate mapping module adds architecture.

It improves versioning, testability, and provider replacement.

### 76.3 Schema per Capability versus Operational Simplicity

Schema separation strengthens ownership.

A single schema may be acceptable initially if table ownership and repository restrictions are enforced.

### 76.4 Central Operations Module versus Direct Module APIs

A central operational facade improves usability.

It must not become a bypass around module lifecycle rules.

### 76.5 Reusable Connector Contracts versus Provider Feature Depth

Stable contracts improve reuse.

Provider-specific advanced features may require governed extension points.

---

# Part XVII — Confirmed Decisions

## 77. Architecture Decisions

This document confirms:

1. Integration Hub begins as a strongly modular platform capability.
2. a modular-monolith deployment is acceptable initially.
3. module boundaries precede deployment boundaries.
4. Integration Catalogue owns canonical operation definitions.
5. Integration Execution owns operation and attempt lifecycle.
6. Routing owns provider and Connector Instance selection.
7. Mapping owns canonical-provider transformations.
8. connector adapters own provider-specific clients and DTOs.
9. Inbound Gateway owns callback and external intake verification.
10. File and Batch owns file lifecycle.
11. Idempotency owns duplicate-control records.
12. Evidence owns integration evidence references and hashes.
13. Reconciliation detects mismatches but does not alter domain state.
14. Operations uses module application services.
15. Security consumes Foundation identity, tenant, secrets, and key capabilities.
16. PostgreSQL is the default persistent store.
17. Kafka and transactional outbox publish integration events.
18. Temporal coordinates durable connector work without owning state.
19. the first module slice proves `VerifyVehicle`.
20. the next document is `integration-hub/03-canonical-integration-model.md`.

---

# Part XVIII — Review and Approval

## 78. Review Questions

1. Are capability boundaries complete?
2. Is module ownership unambiguous?
3. Are dependency rules enforceable?
4. Is provider code sufficiently isolated?
5. Is the modular-monolith starting model appropriate?
6. Are persistence ownership and transactions clear?
7. Are ports and adapters suitable?
8. Are workflow boundaries correct?
9. Are events and APIs properly owned?
10. Are security and tenant enforcement points complete?
11. Are extraction candidates reasonable?
12. Is team ownership practical?
13. Is the first motor module slice sufficiently narrow?
14. Are fitness functions implementable?
15. Can the canonical model be designed on this foundation?

---

## 79. Approval Criteria

This document may move from `Draft` to `Review` when:

- capability map;
- module decomposition;
- dependency rules;
- ports and adapters;
- runtime flows;
- persistence;
- deployment;
- extraction;
- security;
- workflow;
- events;
- APIs;
- team ownership;
- first slice;
- fitness functions;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Foundation Architect approves;
- Security Architect approves;
- API and Event Architects approve;
- Workflow Architect approves;
- Data Architect approves;
- Operations Architect approves;
- Quality Architect approves;
- Engineering Lead approves;
- Program Delivery Lead approves.

---

## 80. References

### 80.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 80.2 Technology References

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

### 80.3 Architecture Reference Areas

- modular monoliths;
- ports and adapters;
- anti-corruption layers;
- capability architecture;
- connector architecture;
- transactional outbox;
- multi-tenant persistence;
- resilient integration;
- service extraction criteria;
- architecture fitness functions.
