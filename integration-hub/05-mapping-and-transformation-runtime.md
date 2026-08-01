# Integration Hub Mapping and Transformation Runtime
Version: 1.0.0  
Status: Ready for Formal Architecture Approval  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INTHUB-MTR-005  
Owner: Integration Hub Mapping Architecture Lead  
Review Date: 2026-10-29  

---

Architecture Approval Note: This document is **Ready for Formal Architecture Approval** — **not Approved**. Integration Hub remains the external-system boundary SoR per **ADR-008**; this status update follows architecture-freeze cross-pack remediation.

## 1. Purpose

This document defines the Mapping and Transformation Runtime for the Integration Hub.

The Mapping Runtime translates between:

- canonical integration requests and provider-specific requests;
- provider-specific responses and canonical normalized results;
- provider-specific errors and canonical normalized errors;
- provider callback payloads and verified canonical callback results;
- external file records and canonical batch records;
- provider status codes and integration status semantics;
- provider reference data and governed internal reference values.

The Mapping Runtime exists because external systems rarely share the same:

- field names;
- nesting;
- required fields;
- code sets;
- date formats;
- currency representations;
- numeric precision;
- status semantics;
- error structures;
- identifiers;
- file layouts;
- optionality;
- validation behavior;
- schema evolution patterns.

The Mapping Runtime shall protect internal domains from this external variability without becoming a business-rules engine or a hidden source of business decisions.

The runtime shall provide:

- versioned Mapping Artifacts;
- immutable Mapping Versions;
- schema binding;
- deterministic execution;
- request mapping;
- response mapping;
- callback mapping;
- error mapping;
- status mapping;
- file mapping;
- reference-code mapping;
- validation;
- simulation;
- mapping evidence;
- compatibility checks;
- controlled promotion;
- rollback;
- observability;
- test certification.

This document prevents common failures such as:

- embedding transformations inside connector code;
- embedding provider fields inside domain models;
- silently inventing missing values;
- converting unknown provider states into success;
- losing currency or precision;
- changing mappings without version evidence;
- using free-form scripts without governance;
- allowing mappings to call external systems or domain repositories;
- hiding business decisions inside transformations;
- modifying active mappings in place;
- using one mapping for multiple incompatible provider versions;
- treating callback and file mappings as incidental;
- logging sensitive payloads during mapping failures;
- allowing different tenants to receive unapproved mapping variants;
- failing to preserve unmapped values and warnings;
- deploying a Connector Version without validating compatible mappings;
- allowing Product Studio drafts to alter active provider transformations.

---

## 2. Relationship to Other Documents

This document follows:

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`

It precedes:

1. `integration-hub/06-inbound-api-callback-and-file-ingestion.md`
2. `integration-hub/07-outbound-integration-orchestration.md`
3. `integration-hub/08-routing-resilience-and-idempotency.md`
4. `integration-hub/09-security-secrets-and-tenant-isolation.md`
5. `integration-hub/10-integration-api-and-event-catalogue.md`
6. `integration-hub/11-observability-reconciliation-and-operations.md`
7. `integration-hub/12-integration-test-strategy.md`
8. `integration-hub/13-integration-hub-delivery-roadmap.md`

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
- Mapping Platform Engineers;
- Connector Engineers;
- Backend Engineers;
- Data Architects;
- API Architects;
- Event Architects;
- Security Architects;
- Quality Engineers;
- Operations Engineers;
- Provider Onboarding Teams;
- Domain Architects;
- Architecture Review Boards.

---

## 4. Objectives

The Mapping Runtime shall:

1. keep canonical and provider schemas separate;
2. make mapping behavior versioned and immutable;
3. execute deterministically;
4. preserve tenant, currency, time, and identifier meaning;
5. classify mapping warnings and failures;
6. support request, response, callback, error, status, event, and file mappings;
7. preserve source and target hashes;
8. support simulation and test examples;
9. support controlled promotion and rollback;
10. preserve compatibility with Connector Versions and Canonical Operation Versions;
11. prohibit arbitrary business logic and external I/O;
12. support high-volume execution safely;
13. protect restricted data;
14. support observability and evidence;
15. implement the first `VerifyVehicle` mapping set.

---

# Part I — Mapping Principles

## 5. Mapping Is Translation, Not Business Ownership

Mapping may:

- rename fields;
- restructure payloads;
- convert date formats;
- normalize code values;
- normalize provider errors;
- calculate transport-level representations;
- validate schema;
- apply approved defaults;
- preserve warnings;
- redact prohibited fields;
- normalize provider status.

Mapping shall not:

- approve a Quote;
- decline a Claim;
- decide Coverage;
- authorize Payment;
- determine Commission;
- override Underwriting;
- create Policy state;
- decide whether a provider result is acceptable to the domain.

The owning domain applies business meaning after normalization.

---

## 6. Canonical Meaning Is Stable

Canonical schemas are defined by the Integration Catalogue and owning domain contracts.

Provider mappings adapt external schemas to canonical meaning.

Provider terminology shall not silently redefine canonical terminology.

---

## 7. Deterministic Execution

Given:

- the same Mapping Version;
- the same input;
- the same approved reference-data version;
- the same runtime version;

the output shall be the same.

Mapping execution shall not depend on:

- current system time unless explicitly supplied as input;
- random values;
- external service calls;
- mutable global state;
- domain database queries;
- unversioned reference data.

---

## 8. Immutability

An approved Mapping Version is immutable.

Changes create a new version.

Historical Integration Operations preserve the exact Mapping Version used.

---

## 9. Explicit Unknown Handling

Unknown values shall be handled through:

- mapping failure;
- warning;
- pass-through extension;
- manual review indicator;
- unmapped-value record.

Unknown values shall not silently become an approved default.

---

## 10. Currency Integrity

Mapping shall preserve:

- amount;
- currency;
- provider amount;
- provider currency;
- decimal precision;
- minor-unit interpretation;
- conversion evidence where conversion is explicitly approved.

Mapping shall not infer or convert currency silently.

---

## 11. Time Integrity

Mapping shall preserve:

- source timestamp;
- source timezone or offset;
- normalized timestamp;
- effective date;
- provider occurrence time;
- received time.

Ambiguous local times shall fail or require explicit policy.

---

## 12. Identifier Integrity

Mappings shall distinguish:

- canonical ID;
- provider reference;
- tenant-scoped identifier;
- business number;
- external account reference;
- correlation ID;
- idempotency key.

Provider identifiers shall not overwrite canonical identifiers.

---

## 13. Minimal Data

Request mappings shall send only the fields required by the provider and approved for the operation purpose.

Response mappings shall return only fields defined in the canonical result contract.

---

## 14. Evidence by Default

Every material mapping execution records:

- Mapping Artifact ID;
- Mapping Version;
- source schema version;
- target schema version;
- input hash;
- output hash;
- warning codes;
- unmapped codes;
- duration;
- runtime version;
- tenant;
- operation;
- attempt.

---

# Part II — Core Model

## 15. Mapping Artifact

A Mapping Artifact represents a logical transformation family.

Canonical fields:

```text
mappingArtifactId
mappingName
mappingType
sourceContractReference
targetContractReference
businessPurpose
owner
status
classification
```

---

## 16. Mapping Version

A Mapping Version is an immutable implementation of a Mapping Artifact.

Canonical fields:

```text
mappingVersionId
mappingArtifactId
semanticVersion
sourceSchemaVersion
targetSchemaVersion
transformationDefinition
referenceDataSetVersions
runtimeCompatibility
testSuiteReference
validationStatus
certificationStatus
effectiveInterval
releasedAt
status
```

---

## 17. Mapping Type

Recommended values:

```text
REQUEST
RESPONSE
CALLBACK
ERROR
STATUS
EVENT
FILE_RECORD
FILE_HEADER
FILE_TRAILER
REFERENCE_CODE
DOCUMENT_METADATA
```

---

## 18. Mapping Execution

A Mapping Execution records one runtime transformation.

Canonical fields:

```text
mappingExecutionId
tenantId
operationId
attemptId
mappingVersionId
mappingType
inputHash
outputHash
status
warningCodes
unmappedValues
startedAt
completedAt
runtimeVersion
evidenceReference
```

---

## 19. Mapping Test Case

Canonical fields:

```text
mappingTestCaseId
mappingVersionId
name
purpose
inputFixtureReference
expectedOutputReference
expectedWarnings
expectedFailure
classification
status
```

---

## 20. Reference Data Set

A Reference Data Set supplies governed code mappings.

Examples:

- provider vehicle-type code to canonical vehicle type;
- provider payment status to normalized payment-integration status;
- jurisdiction codes;
- currency codes;
- file-record codes;
- error classifications.

Canonical fields:

```text
referenceDataSetId
name
version
source
effectiveInterval
entries
owner
status
```

---

## 21. Mapping Binding

A Mapping Binding associates a Mapping Version with:

- Canonical Operation Version;
- Connector Version;
- provider API version;
- Connector Instance scope;
- tenant scope where approved;
- execution direction;
- effective interval.

Canonical fields:

```text
mappingBindingId
operationName
operationVersion
connectorVersionId
providerApiVersion
requestMappingVersionId
responseMappingVersionId
callbackMappingVersionId
errorMappingVersionId
statusMappingVersionId
effectiveInterval
status
```

---

# Part III — Mapping Lifecycle

## 22. Mapping Artifact Status

```text
DRAFT
REVIEW
APPROVED
ACTIVE
DEPRECATED
RETIRED
```

---

## 23. Mapping Version Status

```text
DRAFT
VALIDATION_PENDING
VALIDATED
TESTING
CERTIFICATION_PENDING
CERTIFIED
RELEASED
DEPRECATED
REVOKED
RETIRED
```

---

## 24. Mapping Binding Status

```text
DRAFT
VALIDATION_PENDING
READY
ACTIVE
SUSPENDED
EXPIRED
RETIRED
```

---

## 25. Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> VALIDATION_PENDING
    VALIDATION_PENDING --> VALIDATED
    VALIDATION_PENDING --> DRAFT
    VALIDATED --> TESTING
    TESTING --> CERTIFICATION_PENDING
    TESTING --> DRAFT
    CERTIFICATION_PENDING --> CERTIFIED
    CERTIFICATION_PENDING --> TESTING
    CERTIFIED --> RELEASED
    RELEASED --> DEPRECATED
    RELEASED --> REVOKED
    DEPRECATED --> RETIRED
    REVOKED --> RETIRED
```

---

## 26. Release Preconditions

A Mapping Version may be released only when:

- source schema exists;
- target schema exists;
- transformation validates;
- all required fields are covered;
- unknown handling is explicit;
- currency rules are approved;
- time rules are approved;
- sensitive-field policy passes;
- reference-data versions are active;
- test suite passes;
- Connector Version compatibility passes;
- Canonical Operation compatibility passes;
- performance threshold passes;
- evidence policy is defined;
- owner approval is recorded.

---

## 27. Revocation

A Mapping Version may be revoked for:

- security exposure;
- incorrect financial transformation;
- incorrect status normalization;
- data loss;
- tenant leakage;
- incompatible provider change;
- invalid defaulting;
- regulatory issue.

Revocation prevents new use and triggers impact analysis for active operations.

---

# Part IV — Mapping Definition Model

## 28. Initial Transformation Style

The initial implementation should support a constrained declarative mapping model.

Recommended capabilities:

- field selection;
- field rename;
- nested-object construction;
- array mapping;
- constant values;
- approved default values;
- conditional field inclusion;
- code lookup;
- date formatting;
- decimal formatting;
- string normalization;
- boolean normalization;
- null handling;
- redaction;
- warning creation;
- validation assertion.

The initial runtime shall not allow unrestricted script execution.

---

## 29. Mapping Expression

Illustrative declarative structure:

```yaml
mapping:
  sourceSchema: VerifyVehicleCanonicalRequest.v1
  targetSchema: VehicleProviderRequest.v2
  fields:
    - target: vin
      source: data.vehicleIdentificationNumber
      required: true
      transform: trimUpper
    - target: registration.region
      source: data.jurisdiction
      lookup: jurisdiction-to-provider-region.v1
    - target: requestPurpose
      constant: UNDERWRITING
```

This is illustrative and not a final syntax mandate.

---

## 30. Approved Functions

The runtime may support a limited function catalogue:

```text
trim
upper
lower
normalizeWhitespace
substring
concat
coalesce
formatDate
parseDate
formatDecimal
parseDecimal
toMinorUnits
fromMinorUnits
lookup
mapArray
filterArray
mask
hash
assert
```

Every function shall be deterministic and versioned.

---

## 31. Prohibited Functions

The runtime shall prohibit:

- network calls;
- file-system access;
- database queries;
- secret retrieval;
- current-time access unless supplied;
- random values;
- unbounded loops;
- dynamic class loading;
- process execution;
- unrestricted reflection;
- arbitrary code evaluation.

---

## 32. Defaults

A default value is allowed only when:

- canonical or provider contract permits it;
- business owner approves it;
- default meaning is explicit;
- evidence records its application;
- it does not invent a material business fact.

Examples of acceptable defaults may include:

- provider-required locale when operation policy fixes it;
- empty optional metadata block;
- provider API version header.

Examples of unacceptable defaults:

- currency;
- acceptance status;
- coverage indicator;
- identity match;
- payment success.

---

# Part V — Request Mapping

## 33. Request Mapping Responsibilities

Request mapping shall:

- validate canonical input shape;
- minimize data;
- transform canonical names;
- apply provider formatting;
- apply provider code mappings;
- construct provider headers and payload metadata excluding secrets;
- create mapping warnings where allowed;
- calculate request hash.

---

## 34. Required-Field Handling

When provider-required data is absent:

- fail mapping;
- classify missing field;
- return normalized Mapping Error;
- avoid provider call;
- preserve evidence.

Mapping shall not query the domain for missing fields.

---

## 35. Conditional Fields

Conditional provider fields may depend on canonical request data and approved operation policy.

They shall not implement domain approval logic.

---

## 36. Request Mapping Output

Representative output:

```text
providerRequest
contentType
providerSchemaVersion
mappingWarnings
requestHash
```

Authentication is applied later by connector execution.

---

# Part VI — Response Mapping

## 37. Response Mapping Responsibilities

Response mapping shall:

- validate provider response shape;
- extract provider reference;
- normalize provider fields;
- normalize dates and numbers;
- map provider codes;
- identify warnings;
- produce canonical result;
- preserve unmapped values;
- calculate response hash.

---

## 38. Partial Responses

Partial provider responses shall produce:

- canonical partial data;
- explicit warnings;
- confidence or completeness indicators;
- failure when required fields are missing.

The Mapping Version defines required canonical output fields.

---

## 39. Provider Success Is Not Domain Success

A provider HTTP or transport success may map to:

- canonical success;
- canonical rejection;
- canonical warning;
- canonical unknown;
- mapping failure.

The provider’s transport status alone shall not determine business meaning.

---

# Part VII — Error Mapping

## 40. Error Mapping Responsibilities

Error mapping converts:

- transport errors;
- provider error codes;
- provider validation errors;
- provider security errors;
- rate limits;
- timeout indications;
- unknown provider responses;

into normalized Integration Hub errors.

---

## 41. Normalized Error Categories

```text
VALIDATION
AUTHENTICATION
AUTHORIZATION
RATE_LIMIT
TIMEOUT
DEPENDENCY_UNAVAILABLE
PROVIDER_REJECTED
MAPPING
SECURITY
DUPLICATE
UNKNOWN
```

---

## 42. Retryability

Retryability shall be determined from:

- provider code;
- transport behavior;
- operation policy;
- connector evidence;
- provider retry hint;
- idempotency capability.

Error mapping may contribute retry hints but does not schedule retries directly.

---

## 43. Unknown Errors

Unknown provider errors shall map to:

```text
errorCategory = UNKNOWN
retryable = false or policy-dependent
manualReview = true where required
```

They shall not map to generic success.

---

# Part VIII — Status Mapping

## 44. Status Mapping Purpose

Status mappings normalize provider-specific lifecycle states into Integration Hub semantics.

Examples:

```text
provider PENDING_REVIEW → AWAITING_CALLBACK
provider SETTLED → COMPLETED
provider REJECTED → FAILED_PERMANENT
provider UNKNOWN → RECONCILIATION_REQUIRED
```

---

## 45. Status Mapping Rules

Status mapping shall:

- preserve provider status;
- produce normalized status;
- preserve mapping version;
- identify terminality;
- identify retryability;
- identify reconciliation need;
- never publish domain status directly.

---

## 46. State Transition Validation

A mapped status must be valid for the current Integration Operation state.

Invalid transitions are quarantined or rejected.

---

# Part IX — Callback Mapping

## 47. Callback Mapping Responsibilities

Callback mapping shall:

- consume only verified callback input;
- validate callback schema;
- extract provider event ID;
- extract provider reference;
- identify callback type;
- normalize callback status;
- produce canonical callback data;
- preserve warnings and errors.

Authentication and replay verification occur before mapping.

---

## 48. Callback Versioning

Callbacks may evolve independently from outbound provider APIs.

Connector Version and Mapping Binding shall declare supported callback contract versions.

---

## 49. Callback Unknown Fields

Unknown optional fields may be ignored under compatibility policy.

Unknown required semantics shall trigger quarantine.

---

# Part X — File Mapping

## 50. File Mapping Layers

File mapping may include:

- file-header mapping;
- record mapping;
- trailer mapping;
- acknowledgment mapping;
- reconciliation mapping.

---

## 51. File Schema Definition

Canonical fields:

```text
fileSchemaId
name
version
format
encoding
delimiter
quoteCharacter
lineEnding
headerDefinition
recordDefinition
trailerDefinition
validationRules
```

---

## 52. File Record Mapping

Each record mapping shall preserve:

- record number;
- source business key;
- payload hash;
- mapped canonical operation or canonical record;
- warnings;
- errors;
- status.

---

## 53. Batch Totals

File mappings may extract:

- record count;
- amount total;
- currency;
- checksum;
- business date;
- provider batch reference.

Extracted totals support reconciliation.

---

## 54. Invalid Records

Policy options:

- reject entire file;
- accept valid records and quarantine invalid records;
- require manual approval;
- retry after corrected mapping.

The choice is versioned per file-batch type.

---

# Part XI — Reference Data Mapping

## 55. Reference-Code Mapping

Reference-code mapping translates provider codes to canonical values.

Examples:

- vehicle type;
- payment status;
- reason code;
- country;
- province or region;
- document status;
- Claim service status.

---

## 56. Reference Data Versioning

Reference Data Set versions are immutable.

Mapping evidence preserves the exact version used.

---

## 57. Unknown Code Policy

Each reference mapping defines:

```text
FAIL
WARN_AND_PRESERVE
MAP_TO_OTHER
MANUAL_REVIEW
```

`MAP_TO_OTHER` is allowed only when canonical semantics explicitly include an `OTHER` value.

---

## 58. Reference Data Source

Reference data may originate from:

- platform reference-data capability;
- approved provider documentation;
- regulatory code list;
- Connector Version;
- tenant-approved configuration.

Unversioned runtime database lookups are prohibited.

---

# Part XII — Schema Management

## 59. Canonical Schema

Canonical request and result schemas are owned by the Integration Catalogue and domain contract owners.

They are:

- versioned;
- immutable after activation;
- documented;
- validated;
- compatibility-tested.

---

## 60. Provider Schema

Provider schemas may be:

- imported from provider documentation;
- manually modeled;
- generated from provider specifications;
- inferred and then approved for file formats.

They shall be versioned and retained with the Mapping Version.

---

## 61. Schema Compatibility

Compatibility checks include:

- removed required field;
- changed type;
- changed enum;
- changed precision;
- changed date format;
- changed array cardinality;
- changed status semantics;
- new optional field;
- new required field.

---

## 62. Schema Registry

The platform should maintain a governed schema catalogue for:

- canonical requests;
- canonical results;
- provider requests;
- provider responses;
- callbacks;
- files;
- errors;
- events.

---

# Part XIII — Mapping Resolution

## 63. Resolution Inputs

Mapping resolution may use:

- operation name;
- operation version;
- Connector Version;
- provider API version;
- direction;
- callback type;
- file type;
- tenant-specific approved override;
- effective time.

---

## 64. Resolution Output

The Mapping Runtime returns:

- Mapping Version ID;
- source schema version;
- target schema version;
- Reference Data Set versions;
- runtime compatibility;
- evidence policy.

---

## 65. Tenant-Specific Mappings

Tenant-specific mapping variants are allowed only when:

- canonical meaning remains unchanged;
- requirement is provider-account-specific;
- variant is reviewed;
- tenant scope is explicit;
- tests exist;
- evidence preserves the variant;
- no shared-tenant leakage is possible.

---

## 66. Mapping Resolution Failure

If no compatible active Mapping Version exists:

- provider call does not occur;
- Operation fails safely;
- error category is `MAPPING`;
- alert is emitted;
- evidence is recorded.

---

# Part XIV — Runtime Architecture

## 67. Runtime Components

Recommended components:

```text
Mapping Resolver
Schema Validator
Transformation Engine
Reference Data Resolver
Warning Collector
Error Normalizer
Evidence Recorder
Mapping Cache
Simulation API
```

---

## 68. Mapping Cache

The cache may store:

- released Mapping Version;
- parsed transformation plan;
- schema metadata;
- Reference Data Set version.

Cache requirements:

- key includes Mapping Version;
- immutable values;
- safe invalidation;
- tenant scope where needed;
- bounded memory;
- no raw secret data.

PostgreSQL remains the source of truth.

---

## 69. Execution Flow

```mermaid
sequenceDiagram
    autonumber
    participant Exec as Integration Execution
    participant Resolver as Mapping Resolver
    participant Validator as Schema Validator
    participant Engine as Transformation Engine
    participant Ref as Reference Data Resolver
    participant Evidence as Evidence Module

    Exec->>Resolver: Resolve Mapping Binding
    Resolver-->>Exec: Mapping Version
    Exec->>Validator: Validate source payload
    Validator-->>Exec: Valid
    Exec->>Engine: Execute transformation
    Engine->>Ref: Resolve versioned code mappings
    Ref-->>Engine: Reference values
    Engine-->>Exec: Output, warnings, unmapped values
    Exec->>Validator: Validate target payload
    Validator-->>Exec: Valid
    Exec->>Evidence: Record mapping evidence
```

---

## 70. Mapping Failure Flow

```mermaid
flowchart TD
    Input["Input Payload"]
    SourceValidation["Source Schema Validation"]
    Transform["Transformation"]
    TargetValidation["Target Schema Validation"]
    Error["Normalized Mapping Error"]
    Evidence["Mapping Evidence"]
    Stop["Stop Before Provider or Domain Apply"]

    Input --> SourceValidation
    SourceValidation -- Invalid --> Error
    SourceValidation -- Valid --> Transform
    Transform -- Failure --> Error
    Transform -- Success --> TargetValidation
    TargetValidation -- Invalid --> Error
    TargetValidation -- Valid --> Evidence
    Error --> Evidence
    Evidence --> Stop
```

---

## 71. Runtime Versioning

Mapping Runtime itself shall be versioned.

A Mapping Version declares compatible runtime versions.

Runtime upgrades require:

- regression suite;
- golden mapping tests;
- performance tests;
- historical replay where required;
- rollback.

---

# Part XV — Security and Privacy

## 72. Sensitive Field Policy

Mapping metadata shall classify fields that are:

- identifiers;
- payment-related;
- medical;
- financial;
- confidential;
- restricted;
- prohibited for logs;
- prohibited for evidence payload retention.

---

## 73. Redaction

Redaction may occur for:

- logs;
- operator previews;
- test evidence;
- support exports;
- lower-environment fixtures.

Redaction shall not modify provider payloads unless operation policy requires minimization before transmission.

---

## 74. Mapping Preview Security

Simulation and preview APIs shall:

- require authorization;
- enforce tenant;
- mask sensitive values;
- limit payload size;
- avoid storing raw inputs by default;
- audit use.

---

## 75. Secret Prohibition

Mapping definitions and Mapping Executions shall never contain raw credentials.

---

## 76. Data Residency

Mapping resolution may reject a binding when the target provider or evidence location violates tenant or jurisdiction residency policy.

---

# Part XVI — Evidence and Audit

## 77. Mapping Evidence Fields

```text
mappingExecutionId
tenantId
operationId
attemptId
mappingVersionId
mappingType
sourceSchemaVersion
targetSchemaVersion
referenceDataVersions
inputHash
outputHash
warningCodes
unmappedValues
runtimeVersion
startedAt
completedAt
status
```

---

## 78. Payload Retention

Full input or output payload retention depends on:

- classification;
- operation policy;
- legal need;
- provider contract;
- dispute need;
- retention class;
- data minimization.

Hashes and metadata are retained even when payloads are not.

---

## 79. Audit Events

Business Audit should record:

- mapping activation;
- mapping revocation;
- mapping binding change;
- tenant-specific override;
- simulation of restricted payload;
- emergency rollback.

Routine mapping execution is primarily operational evidence and technical telemetry.

---

# Part XVII — Persistence

## 80. Suggested PostgreSQL Tables

```text
integration_mapping.mapping_artifact
integration_mapping.mapping_version
integration_mapping.mapping_binding
integration_mapping.mapping_test_case
integration_mapping.reference_data_set
integration_mapping.reference_data_entry
integration_mapping.mapping_execution_evidence
integration_mapping.mapping_transition
integration_mapping.mapping_outbox
```

---

## 81. Mapping Version Columns

Recommended columns:

```text
mapping_version_id
mapping_artifact_id
semantic_version
mapping_type
source_schema_reference
source_schema_version
target_schema_reference
target_schema_version
transformation_definition_json
reference_data_versions_json
runtime_compatibility
validation_status
certification_status
status
effective_from
effective_to
released_at
created_at
```

---

## 82. Constraints

- released Mapping Version is immutable;
- semantic version is unique per Mapping Artifact;
- active Binding effective intervals do not overlap for the same operation, Connector Version, direction, and tenant scope;
- source and target schema references are mandatory;
- Reference Data Set versions are immutable;
- revoked Mapping Versions cannot be selected for new executions;
- tenant-specific Binding requires Tenant ID;
- Mapping Execution evidence is append-only.

---

## 83. Indexes

Important indexes:

- Mapping Artifact and semantic version;
- operation and Connector Version;
- binding status and effective interval;
- tenant-specific binding;
- schema reference;
- certification status;
- Reference Data Set and version;
- Mapping Execution by Operation ID;
- outbox status and age.

---

# Part XVIII — Transaction Boundaries

## 84. Mapping Publication Transaction

One local transaction may include:

- Mapping Version;
- validation status;
- Transition;
- Outbox event.

---

## 85. Binding Activation Transaction

One local transaction may include:

- prior Binding deactivation;
- new Binding activation;
- Transition;
- Outbox event.

---

## 86. Mapping Execution Transaction

Mapping execution itself should be CPU-bound and outside a long database transaction.

After execution, a local transaction records:

- execution evidence;
- Operation reference update where needed;
- Outbox event for material failure.

---

# Part XIX — APIs

## 87. Mapping Artifact APIs

```text
POST /api/integration-hub/v1/mappings
GET  /api/integration-hub/v1/mappings/{mappingArtifactId}
POST /api/integration-hub/v1/mappings/{mappingArtifactId}/versions
GET  /api/integration-hub/v1/mapping-versions/{mappingVersionId}
```

---

## 88. Mapping Lifecycle APIs

```text
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/validate
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/start-testing
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/certify
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/release
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/revoke
```

---

## 89. Mapping Binding APIs

```text
POST /api/integration-hub/v1/mapping-bindings
GET  /api/integration-hub/v1/mapping-bindings/{mappingBindingId}
POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/validate
POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/activate
POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/suspend
```

---

## 90. Simulation APIs

```text
POST /api/integration-hub/v1/mapping-versions/{mappingVersionId}/commands/simulate
POST /api/integration-hub/v1/mapping-bindings/{mappingBindingId}/commands/simulate
```

Simulation responses shall include:

- mapped output;
- warnings;
- unmapped values;
- validation failures;
- hashes;
- no raw secret values.

---

## 91. Reference Data APIs

```text
POST /api/integration-hub/v1/reference-data-sets
POST /api/integration-hub/v1/reference-data-sets/{referenceDataSetId}/versions
GET  /api/integration-hub/v1/reference-data-sets/{referenceDataSetId}/versions/{version}
POST /api/integration-hub/v1/reference-data-sets/{referenceDataSetId}/versions/{version}/commands/activate
```

---

## 92. API Requirements

All APIs require:

- authentication;
- authorization;
- tenant or platform scope;
- optimistic concurrency;
- idempotency for commands;
- standard errors;
- OpenAPI;
- audit;
- payload-size limits;
- sensitive-data masking.

---

# Part XX — Events

## 93. Mapping Artifact Events

```text
MappingArtifactCreated
MappingVersionCreated
MappingVersionValidated
MappingVersionCertified
MappingVersionReleased
MappingVersionDeprecated
MappingVersionRevoked
MappingVersionRetired
```

---

## 94. Binding Events

```text
MappingBindingCreated
MappingBindingValidated
MappingBindingActivated
MappingBindingSuspended
MappingBindingExpired
MappingBindingRetired
```

---

## 95. Runtime Events

```text
MappingExecutionFailed
MappingUnknownValueDetected
MappingCompatibilityFailed
ReferenceDataVersionActivated
ReferenceDataUnknownCodeDetected
```

Routine successful Mapping Executions need not publish public events unless required for evidence or operational monitoring.

---

## 96. Event Restrictions

Events shall not contain:

- raw payloads;
- provider credentials;
- restricted identifiers;
- full error messages containing sensitive data;
- unrestricted mapping definitions.

---

# Part XXI — Observability

## 97. Metrics

Recommended metrics:

```text
integration_mapping_executions_total
integration_mapping_failures_total
integration_mapping_duration_seconds
integration_mapping_warnings_total
integration_mapping_unknown_values_total
integration_mapping_schema_validation_failures_total
integration_mapping_cache_hits_total
integration_mapping_cache_misses_total
integration_mapping_binding_resolution_failures_total
```

---

## 98. Metric Dimensions

Allowed dimensions may include:

- Mapping Version;
- mapping type;
- operation;
- Connector Version;
- status;
- warning category;
- error category;
- environment.

Tenant may be included only under approved low-cardinality policy.

---

## 99. Logs

Logs may include:

- mapping execution ID;
- Mapping Version;
- source and target schema versions;
- status;
- duration;
- warning count;
- error code;
- Operation ID;
- correlation.

Logs shall exclude raw restricted payloads.

---

## 100. Tracing

Trace spans should include:

- mapping resolution;
- source validation;
- transformation;
- reference lookup;
- target validation;
- evidence write.

---

## 101. Alerts

Alert on:

- active binding missing;
- released mapping revoked while active;
- mapping failure spike;
- unknown provider code spike;
- target schema incompatibility;
- financial mapping mismatch;
- tenant-specific override anomaly;
- mapping cache corruption or stale resolution;
- Reference Data Set expiry.

---

# Part XXII — Testing

## 102. Unit Tests

Test:

- field mapping;
- nested mapping;
- arrays;
- null handling;
- defaults;
- lookups;
- date parsing;
- decimal precision;
- currency;
- warnings;
- assertions;
- redaction.

---

## 103. Golden Tests

Each Mapping Version shall include golden input and expected output fixtures.

Golden fixtures shall be:

- versioned;
- reviewed;
- classification-safe;
- deterministic;
- representative of success and failure.

---

## 104. Property-Based Tests

Useful properties include:

- same input produces same output;
- mapping does not change currency;
- amount round-trip preserves approved precision;
- unknown code never becomes success silently;
- no prohibited field appears in output;
- array order behavior is explicit;
- null handling follows policy.

---

## 105. Contract Tests

Test compatibility with:

- Canonical Operation schema;
- Connector Version provider schema;
- callback schema;
- file schema;
- error contract;
- Reference Data Set versions.

---

## 106. Security Tests

Attempt:

- secret inclusion in mapping;
- restricted-field logging;
- cross-tenant Binding resolution;
- unauthorized simulation;
- oversized payload;
- malicious transformation definition;
- path traversal in file mapping;
- dynamic-code injection;
- unsupported function;
- data-residency mismatch.

---

## 107. Performance Tests

Measure:

- mapping latency;
- throughput;
- large arrays;
- large files;
- cache behavior;
- Reference Data lookup;
- concurrent Mapping Versions;
- memory consumption;
- failure behavior.

---

## 108. Replay Tests

Historical Mapping Versions shall remain executable for approved replay and dispute scenarios where retention permits.

---

## 109. Architecture Fitness Functions

Automated checks shall verify:

1. released mappings are immutable.
2. mapping code performs no external I/O.
3. mapping code does not access domain repositories.
4. raw secrets cannot appear in mapping definitions.
5. every Binding references compatible operation and Connector Versions.
6. every active Binding has source and target schemas.
7. every financial mapping preserves amount and currency.
8. unknown codes have explicit handling.
9. Mapping Execution evidence records versions and hashes.
10. tenant-specific Bindings are tenant-scoped.
11. mappings do not publish domain events.
12. callback mapping occurs only after verification.
13. provider payload types do not leave the Integration Hub.
14. file mappings preserve record numbers and hashes.
15. simulation APIs enforce masking and authorization.
16. mapping runtime functions are deterministic.
17. arbitrary code execution is prohibited.
18. Reference Data Sets are versioned.
19. revoked Mapping Versions cannot resolve.
20. compatibility tests run before release.

---

# Part XXIII — First VerifyVehicle Mapping Set

## 110. Mapping Set

The first mapping set shall include:

```text
VerifyVehicleRequestMapping v1
VerifyVehicleResponseMapping v1
VerifyVehicleErrorMapping v1
VehicleVerificationStatusMapping v1
JurisdictionToSimulatorRegion Reference Data v1
```

---

## 111. Canonical Request Fields

```text
vehicleIdentificationNumber
registrationReference
make
model
modelYear
jurisdiction
verificationPurpose
```

---

## 112. Provider Request Fields

The simulator request may use:

```text
vin
registration
declaredMake
declaredModel
declaredYear
region
purposeCode
```

---

## 113. Request Mapping Example

```text
vehicleIdentificationNumber → vin
registrationReference → registration
make → declaredMake
model → declaredModel
modelYear → declaredYear
jurisdiction → region through Reference Data Set
verificationPurpose → purposeCode
```

---

## 114. Provider Response Fields

```text
caseId
status
vehicle.make
vehicle.model
vehicle.year
vehicle.typeCode
registrationStatus
theftFlag
confidence
warnings
```

---

## 115. Canonical Result Fields

```text
verificationOutcome
normalizedVehicleIdentity
registrationStatus
technicalAttributes
theftIndicator
confidence
discrepancies
dataAsOf
```

---

## 116. Status Mapping

Example:

```text
OK → MATCHED
OK_WITH_WARNINGS → MATCHED_WITH_WARNINGS
MISMATCH → DISCREPANCY
NO_RECORD → NOT_FOUND
REVIEW → MANUAL_REVIEW_REQUIRED
```

Unknown status results in:

```text
verificationOutcome = MANUAL_REVIEW_REQUIRED
warning = UNKNOWN_PROVIDER_STATUS
```

or a Mapping Error according to approved policy.

---

## 117. Discrepancy Mapping

The response mapping shall preserve:

- declared value;
- provider value;
- field name;
- confidence;
- severity.

It shall not overwrite the Proposal declaration.

---

## 118. Error Mapping

Examples:

```text
SIM_RATE_LIMIT → RATE_LIMIT
SIM_TIMEOUT → TIMEOUT
SIM_INVALID_VIN → VALIDATION
SIM_UNAVAILABLE → DEPENDENCY_UNAVAILABLE
SIM_UNKNOWN → UNKNOWN
```

---

## 119. First Mapping Acceptance Criteria

- all five mapping artifacts exist;
- released versions are immutable;
- source and target schemas validate;
- currency is not applicable and therefore absent rather than invented;
- jurisdiction lookup is versioned;
- unknown code behavior is explicit;
- provider DTO remains behind connector boundary;
- request and result hashes are recorded;
- discrepancy details are preserved;
- all simulator modes have golden tests;
- performance and security tests pass;
- Mapping Binding is active for the simulator Connector Version;
- Proposal receives only canonical result data.

---

# Part XXIV — Migration and Coexistence

## 120. Existing Mapping Inventory

Before migrating point-to-point integrations, inventory:

- source system;
- target provider;
- transformation code;
- owner;
- schemas;
- defaults;
- code mappings;
- date and currency behavior;
- known defects;
- tests;
- volume;
- effective period.

---

## 121. Migration Pattern

Recommended steps:

1. document current transformation;
2. define canonical operation schema;
3. define provider schema;
4. build Mapping Artifact;
5. create golden fixtures;
6. compare legacy and new outputs;
7. classify differences;
8. approve corrections;
9. run shadow traffic;
10. activate by tenant or channel;
11. monitor unknown values;
12. retire old transformation.

---

## 122. Coexistence

During coexistence:

- both mapping paths identify version;
- outputs are compared;
- discrepancies are recorded;
- no silent dual-write occurs;
- one route is authoritative;
- rollback remains possible.

---

# Part XXV — Risks and Trade-Offs

## 123. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INTHUB-MTR-001 | mapping contains business decisions | ownership corruption | explicit limits |
| INTHUB-MTR-002 | active mapping changes in place | historical inconsistency | immutable versions |
| INTHUB-MTR-003 | unknown code maps silently | incorrect business result | explicit unknown policy |
| INTHUB-MTR-004 | currency or precision is changed | financial loss | financial invariants |
| INTHUB-MTR-005 | connector embeds mapping | weak governance | separate Mapping Runtime |
| INTHUB-MTR-006 | arbitrary scripts are allowed | security and operability risk | constrained functions |
| INTHUB-MTR-007 | tenant-specific mapping leaks | cross-tenant error | scoped bindings |
| INTHUB-MTR-008 | callback mapping precedes verification | security breach | verified input only |
| INTHUB-MTR-009 | mapping evidence stores raw sensitive payloads | privacy breach | hashes and references |
| INTHUB-MTR-010 | provider schema changes unnoticed | runtime failure | compatibility monitoring |
| INTHUB-MTR-011 | Reference Data changes silently | inconsistent outputs | versioned sets |
| INTHUB-MTR-012 | mapping platform overbuilt before first slice | delivery delay | constrained initial runtime |

---

## 124. Trade-Offs

### 124.1 Declarative Mapping versus General-Purpose Code

Declarative mappings improve governance and safety.

Complex provider transformations may still require reviewed connector code or approved extension functions.

### 124.2 Central Mapping Runtime versus Connector Locality

A central runtime improves consistency and evidence.

Connector-local parsing remains necessary before canonical mapping for transport-specific concerns.

### 124.3 Full Payload Evidence versus Privacy

Full payloads improve dispute support.

Hashes, metadata, and restricted object references reduce exposure and cost.

### 124.4 Tenant Variants versus Standardization

Tenant-specific Bindings support legitimate provider-account differences.

They increase testing and operational complexity and therefore require approval.

### 124.5 Strict Failure versus Best-Effort Mapping

Strict failure protects correctness.

Best-effort mapping may be appropriate for non-material optional fields when warnings are explicit.

---

# Part XXVI — Confirmed Decisions

## 125. Architecture Decisions

This document confirms:

1. Mapping Artifact and Mapping Version are separate concepts.
2. released Mapping Versions are immutable.
3. Mapping Bindings associate operation, Connector Version, provider version, direction, and effective interval.
4. mapping performs translation, not domain business decisions.
5. deterministic constrained mapping is the initial runtime model.
6. arbitrary unreviewed code execution is prohibited.
7. request, response, callback, error, status, file, and reference mappings are first-class.
8. unknown values require explicit policy.
9. currency, precision, time, and identifiers are preserved explicitly.
10. Reference Data Sets are versioned.
11. Mapping Execution evidence records versions, hashes, warnings, and unknown values.
12. provider calls and domain repository access are prohibited in mapping execution.
13. callback mapping occurs only after source verification.
14. tenant-specific mapping variants require explicit scope and approval.
15. PostgreSQL is the source of truth and immutable versions may be cached.
16. OpenAPI governs management and simulation APIs.
17. mapping lifecycle events publish through outbox.
18. provider DTOs remain within the Integration Hub.
19. the first mapping set supports `VerifyVehicle`.
20. the next document is `integration-hub/06-inbound-api-callback-and-file-ingestion.md`.

---

# Part XXVII — Review and Approval

## 126. Review Questions

1. Are mapping responsibilities sufficiently bounded?
2. Is the canonical-provider separation clear?
3. Is the constrained runtime appropriate?
4. Are lifecycle and immutability rules sufficient?
5. Are request, response, error, status, callback, and file mappings covered?
6. Are Reference Data Sets governed correctly?
7. Are schema compatibility rules sufficient?
8. Are tenant-specific variants controlled?
9. Are security and privacy controls adequate?
10. Are evidence and observability complete?
11. Are persistence and transactions clear?
12. Are APIs and events sufficient?
13. Is the `VerifyVehicle` mapping set correct?
14. Are fitness functions enforceable?
15. Can inbound architecture proceed from this design?

---

## 127. Approval Criteria

This document may move from `Draft` to `Review` when:

- mapping principles;
- core model;
- lifecycle;
- definition model;
- request mapping;
- response mapping;
- error mapping;
- status mapping;
- callback mapping;
- file mapping;
- Reference Data;
- schema management;
- resolution;
- runtime;
- security;
- evidence;
- persistence;
- APIs;
- events;
- observability;
- testing;
- motor mapping set;
- migration;
- risks;

are accepted.

It may move from `Review` to `Approved` when:

- Enterprise Architect approves;
- Integration Hub Architect approves;
- Mapping Platform Lead approves;
- Connector Platform Lead approves;
- Security Architect approves;
- API and Event Architects approve;
- Data Architect approves;
- Quality Architect approves;
- Operations Architect approves;
- Insurance Domain Architect approves;
- Program Delivery Lead approves.

---

## 128. References

### 128.1 Project References

- `integration-hub/00-integration-hub-scope-and-coverage.md`
- `integration-hub/01-integration-hub-vision-and-principles.md`
- `integration-hub/02-capability-and-module-architecture.md`
- `integration-hub/03-canonical-integration-model.md`
- `integration-hub/04-connector-and-provider-architecture.md`
- Enterprise Architecture Pack;
- Foundation Pack;
- Product Studio Pack;
- Metadata Runtime Pack;
- Insurance Domain Pack.

### 128.2 Technology References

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

### 128.3 Architecture Reference Areas

- canonical data mapping;
- schema evolution;
- deterministic transformation;
- reference-data management;
- anti-corruption layers;
- file mapping;
- error normalization;
- mapping evidence;
- tenant-aware configuration;
- secure transformation runtimes.
