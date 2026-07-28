# Metadata Runtime Data Model
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-DAT-009  
Owner: Metadata Runtime Data Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the authoritative data model for Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

Metadata Runtime is the production control plane responsible for:

- registering immutable metadata packages;
- preserving package identity and integrity;
- managing environment promotion;
- managing effective-dated activation;
- resolving exact runtime packages;
- preserving tenant isolation;
- tracking runtime-provider compatibility;
- supporting rollback and revocation;
- retaining historical evidence;
- publishing lifecycle events;
- supporting recovery and reconciliation.

The data model shall provide a durable and governable foundation for these responsibilities.

This document defines:

- data ownership;
- aggregate boundaries;
- relational entities;
- relationships;
- immutable and mutable records;
- tenant scope;
- effective dating;
- lifecycle history;
- package lineage;
- provider compatibility;
- resolution evidence;
- cache generations;
- idempotency;
- transactional outbox;
- reconciliation;
- audit references;
- object-storage references;
- JSONB usage;
- indexes;
- constraints;
- partitioning direction;
- retention;
- archival;
- migrations;
- backup and restore;
- testing;
- governance.

PostgreSQL is the default authoritative database.

Redis is a derived cache.

Kafka carries lifecycle events.

Object storage holds immutable package bytes and manifests.

MongoDB is not part of the baseline. It may be introduced only through ADR when a specific document-oriented workload demonstrates measurable benefit that PostgreSQL JSONB and object storage cannot provide adequately.

The model is domain-neutral and supports insurance-first implementation.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- [`06-runtime-provider-contract.md`](./06-runtime-provider-contract.md)
- [`07-cache-architecture.md`](./07-cache-architecture.md)
- [`08-security-model.md`](./08-security-model.md)

It depends on Product Studio documents governing:

- artifact identity;
- immutable revision publication;
- package construction;
- provider registration;
- tenant security;
- audit;
- API contracts;
- test strategy.

It is governed by platform documents for:

- data principles;
- tenancy;
- security;
- runtime separation;
- disaster recovery;
- observability;
- governance;
- cloud-native operation.

---

## 3. Audience

Primary readers include:

- Metadata Runtime Data Architects;
- Metadata Runtime architects;
- backend engineers;
- database engineers;
- security architects;
- operations engineers;
- runtime-provider owners;
- Product Studio architects;
- QA engineers;
- release engineers;
- data-governance teams;
- audit and compliance stakeholders;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- authoritative relational model;
- aggregate ownership;
- package registry data;
- package verification data;
- promotion data;
- activation data;
- provider registry data;
- compatibility data;
- resolution-policy data;
- optional resolution evidence;
- cache-generation metadata;
- idempotency;
- outbox;
- reconciliation;
- object references;
- tenant scope;
- indexes;
- constraints;
- partitioning;
- retention;
- archival;
- migrations;
- backup;
- restore;
- security;
- testing;
- governance.

### 4.2 Out of Scope

- final database DDL;
- exact physical storage sizing;
- exact PostgreSQL version;
- final database-hosting product;
- final encryption-key implementation;
- complete object-storage schema;
- complete Redis key implementation;
- detailed analytics warehouse model;
- runtime-domain business data;
- Product Studio draft and review data.

---

## 5. Data Model Objectives

The Metadata Runtime data model shall:

1. Preserve immutable package identity.
2. Preserve package integrity and lineage.
3. Support effective-dated activation.
4. Support deterministic tenant-aware resolution.
5. Preserve append-only history.
6. support rollback and revocation.
7. enforce provider compatibility.
8. support object-storage indirection.
9. support transactional event publication.
10. support idempotent commands.
11. support operational reconciliation.
12. preserve tenant isolation.
13. support historical interpretation.
14. support high-volume read paths.
15. support safe migrations.
16. support tested backup and restore.
17. remain extensible without storing arbitrary ungoverned documents.

---

# Part I — Data Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| Service Owns Its Data | Metadata Runtime owns package, activation, compatibility, and resolution-policy state |
| PostgreSQL Is Authoritative | Relational state is the source of truth |
| Redis Is Derived | Cache loss affects performance, not correctness |
| Package Bytes Are Externalized | Large immutable content resides in object storage |
| Published Content Is Immutable | Corrections create new package identities |
| History Is Append-Only | State transitions and supersession are preserved |
| Tenant Scope Is Explicit | Tenant or baseline scope is stored on every scoped aggregate |
| Effective Time Is First-Class | Activation intervals are modeled explicitly |
| Constraints Support Invariants | Database constraints protect structural correctness |
| Application Services Own Business Rules | Complex multidimensional conflict rules remain in owning modules |
| JSONB Is Governed | JSONB stores bounded extensible metadata, not unowned domain state |
| Events Follow Commit | Transactional outbox is part of the write model |
| Retention Is Intentional | Historical and rollback packages are retained by policy |
| Migrations Are Forward-Controlled | Schema evolution is automated, tested, and reversible through forward correction |
| Sensitive Data Is Minimized | Runtime metadata stores identifiers and configuration, not unnecessary personal data |

---

## 7. Authoritative Data Boundaries

Metadata Runtime owns:

- package registry;
- package verification;
- package promotion;
- activation registry;
- activation approval and history;
- provider registry;
- provider compatibility;
- resolution policy;
- cache-generation metadata where persisted;
- idempotency records;
- outbox records;
- reconciliation findings;
- selected operational evidence.

Metadata Runtime does not own:

- Product Studio drafts;
- artifact review comments;
- runtime-domain aggregates;
- business person records;
- secrets;
- tenant master data;
- identity master data;
- external-provider operational data;
- full audit history.

---

# Part II — Logical Data Architecture

---

## 8. Storage Components

```mermaid
flowchart LR
    Runtime["Metadata Runtime"]
    PG["PostgreSQL\nAuthoritative State"]
    Obj["Object Storage\nImmutable Package Content"]
    Redis["Redis\nDerived Cache"]
    Kafka["Kafka\nLifecycle Events"]
    Audit["Audit Service\nIndependent Audit"]
    Tenant["Tenant Management"]
    Identity["Identity Platform"]

    Runtime --> PG
    Runtime --> Obj
    Runtime --> Redis
    Runtime --> Kafka
    Runtime --> Audit
    Runtime --> Tenant
    Runtime --> Identity
```

---

## 9. PostgreSQL Responsibilities

PostgreSQL stores:

- package identity and lifecycle;
- package object references;
- package verification;
- environment promotion;
- activation definitions;
- activation transitions;
- activation approvals;
- conflicts;
- rollback relationships;
- provider identity and versions;
- compatibility results;
- resolution policies;
- generation metadata;
- idempotency records;
- outbox;
- reconciliation;
- optional resolution evidence;
- archive metadata.

---

## 10. Object Storage Responsibilities

Object storage stores immutable:

- package archives;
- package manifests;
- artifact content;
- generated runtime plans;
- embedded schemas;
- package documentation;
- integrity evidence;
- package-signature objects where approved.

PostgreSQL stores references and hashes, not large package bytes.

---

## 11. Redis Responsibilities

Redis may store:

- resolution results;
- package metadata cache;
- provider compatibility cache;
- generation values;
- negative resolution results;
- preload status;
- short-lived coordination.

Redis data remains rebuildable.

---

## 12. Kafka Responsibilities

Kafka distributes:

- package lifecycle events;
- activation lifecycle events;
- compatibility events;
- cache invalidation events;
- operational exception events.

Kafka is not the source of truth for package or activation state.

---

# Part III — Aggregate Ownership

---

## 13. Aggregate List

Primary aggregates include:

1. MetadataPackage;
2. PackageVerification;
3. PackagePromotion;
4. Activation;
5. ProviderDefinition;
6. ProviderVersion;
7. CompatibilityEvaluation;
8. ResolutionPolicy;
9. OverlaySet;
10. CacheGeneration;
11. ReconciliationRun.

Supporting entities include:

- transitions;
- approvals;
- outbox events;
- idempotency records;
- evidence references;
- archive records.

---

## 14. Aggregate Ownership Matrix

| Aggregate | Owning Module | Primary Identifier |
|---|---|---|
| MetadataPackage | Package Registry | package_id |
| PackageVerification | Package Verification | verification_id |
| PackagePromotion | Promotion Management | promotion_id |
| Activation | Activation Administration | activation_id |
| ProviderDefinition | Provider Registry | provider_id |
| ProviderVersion | Provider Registry | provider_version_id |
| CompatibilityEvaluation | Provider Compatibility | evaluation_id |
| ResolutionPolicy | Resolution Engine Governance | policy_id and version |
| OverlaySet | Overlay Composition | overlay_set_id |
| CacheGeneration | Cache Coordination | generation_scope_id |
| ReconciliationRun | Reconciliation | reconciliation_run_id |

---

## 15. Cross-Aggregate Rules

Cross-aggregate state changes occur through owning application services.

Examples:

- Activation validates MetadataPackage but does not update its table.
- Package revocation discovers dependent Activations through query interfaces, then issues owned suspension commands.
- Provider compatibility changes do not directly edit Package records.
- Cache generations are incremented after authoritative aggregate change.
- Reconciliation findings do not mutate aggregates directly without repair commands.

---

# Part IV — High-Level Entity Relationship Model

---

## 16. Core Entity Relationship Diagram

```mermaid
erDiagram
    METADATA_PACKAGE ||--o{ PACKAGE_ARTIFACT : contains
    METADATA_PACKAGE ||--o{ PACKAGE_DEPENDENCY : locks
    METADATA_PACKAGE ||--o{ PACKAGE_PROVIDER_REQUIREMENT : requires
    METADATA_PACKAGE ||--o{ PACKAGE_VERIFICATION : verified_by
    METADATA_PACKAGE ||--o{ PACKAGE_PROMOTION : promoted_by
    METADATA_PACKAGE ||--o{ ACTIVATION : activated_by
    METADATA_PACKAGE ||--o{ PACKAGE_LIFECYCLE_TRANSITION : transitions
    METADATA_PACKAGE ||--o{ PACKAGE_LINEAGE : relates

    ACTIVATION ||--o{ ACTIVATION_SCOPE_DIMENSION : scoped_by
    ACTIVATION ||--o{ ACTIVATION_APPROVAL : approved_by
    ACTIVATION ||--o{ ACTIVATION_TRANSITION : transitions
    ACTIVATION ||--o{ ACTIVATION_CONFLICT : conflicts
    ACTIVATION }o--|| OVERLAY_SET : uses

    PROVIDER_DEFINITION ||--o{ PROVIDER_VERSION : versions
    PROVIDER_VERSION ||--o{ PROVIDER_ARTIFACT_SUPPORT : supports
    PROVIDER_VERSION ||--o{ PROVIDER_COMPONENT_SUPPORT : supports
    PROVIDER_VERSION ||--o{ COMPATIBILITY_EVALUATION : evaluated_by

    RESOLUTION_POLICY ||--o{ RESOLUTION_POLICY_DIMENSION : defines
    RECONCILIATION_RUN ||--o{ RECONCILIATION_FINDING : produces
```

---

# Part V — Metadata Package Model

---

## 17. `metadata_package`

Purpose:

- authoritative package identity;
- lifecycle;
- tenant scope;
- object references;
- integrity;
- root artifact;
- promotion summary.

Suggested columns:

```text
package_id
package_version
package_type
namespace
root_artifact_id
root_artifact_version
root_artifact_type
tenant_scope_type
tenant_id
tenant_group_id
manifest_version
package_hash
manifest_hash
package_object_ref
manifest_object_ref
status
classification
retention_class
supersedes_package_id
created_at
created_by
registered_at
verified_at
deprecated_at
suspended_at
revoked_at
archived_at
aggregate_version
```

---

## 18. Package Immutability

After successful verification, immutable columns include:

- package identity;
- package version;
- root artifact;
- package and manifest hashes;
- object references;
- tenant scope;
- package type;
- manifest version;
- content-derived metadata.

Mutable lifecycle columns include:

- status;
- deprecation time;
- suspension time;
- revocation time;
- archival time;
- aggregate version.

Application and database controls shall prevent mutation of immutable fields.

---

## 19. Package Scope Constraints

Rules include:

- tenant scope `TENANT` requires `tenant_id`;
- tenant scope `TENANT_GROUP` requires `tenant_group_id`;
- platform and domain baseline scopes shall not contain tenant ID unless policy explicitly permits;
- dedicated deployment scope requires deployment reference where modeled;
- package hash is unique within the integrity policy.

---

## 20. Package Status

Suggested statuses:

```text
REGISTERED
VERIFIED
PROMOTED
AVAILABLE
DEPRECATED
SUSPENDED
REVOKED
ARCHIVED
```

Status transitions are recorded separately.

---

## 21. `package_artifact`

Purpose:

- list every artifact contained in the package;
- preserve exact versions and hashes;
- identify root and dependency artifacts.

Suggested columns:

```text
package_artifact_id
package_id
artifact_id
artifact_version
artifact_type
schema_id
schema_version
content_path
content_hash
classification
is_root
ordinal
```

Constraints:

- exactly one root artifact per package;
- unique artifact identity and version within package;
- every content path unique within package;
- every content hash non-null.

---

## 22. `package_dependency`

Purpose:

- preserve exact dependency lock;
- record source-to-target relationship;
- preserve resolution reason.

Suggested columns:

```text
package_dependency_id
package_id
source_artifact_id
target_artifact_id
target_artifact_version
target_content_hash
dependency_type
required
resolution_reason
ordinal
```

---

## 23. `package_component_lock`

Purpose:

- preserve exact component versions used by component-based artifacts.

Suggested columns:

```text
package_component_lock_id
package_id
component_id
component_version
component_manifest_hash
runtime_provider_id
runtime_provider_version
side_effect_class
```

---

## 24. `package_provider_requirement`

Purpose:

- declare runtime-provider requirements.

Suggested columns:

```text
package_provider_requirement_id
package_id
provider_id
provider_version
contract_version
required
fallback_allowed
capability_requirements_json
```

`capability_requirements_json` may use JSONB because the capability set is bounded, versioned, and validated by schema.

---

## 25. `package_lineage`

Purpose:

- record supersession, composition, migration, and equivalence.

Suggested columns:

```text
package_lineage_id
package_id
related_package_id
relationship_type
relationship_reason
created_at
```

Relationship types may include:

- SUPERSEDES;
- COMPOSED_FROM;
- MIGRATED_FROM;
- EQUIVALENT_BUILD;
- ROLLBACK_CANDIDATE;
- BASELINE_OF;
- OVERLAY_OF.

---

## 26. `package_lifecycle_transition`

Purpose:

- append-only package state history.

Suggested columns:

```text
transition_id
package_id
from_status
to_status
reason_code
reason_text
actor_id
actor_type
incident_ref
approval_ref
occurred_at
correlation_id
```

---

# Part VI — Package Verification Model

---

## 27. `package_verification`

Purpose:

- preserve one verification run and its policy context.

Suggested columns:

```text
verification_id
package_id
verification_policy_id
verification_policy_version
status
verifier_version
started_at
completed_at
evidence_object_ref
blocking_failure_count
warning_count
correlation_id
```

Statuses:

```text
REQUESTED
RUNNING
PASSED
PASSED_WITH_WARNINGS
FAILED
SYSTEM_FAILURE
```

---

## 28. `package_verification_check`

Purpose:

- preserve individual check outcomes.

Suggested columns:

```text
verification_check_id
verification_id
check_code
check_version
status
severity
message_code
evidence_json
started_at
completed_at
```

`evidence_json` may use JSONB for bounded check-specific evidence.

Sensitive content shall not be stored.

---

## 29. Verification Immutability

Completed verification records are append-only.

Reverification creates a new `package_verification`.

---

# Part VII — Promotion Model

---

## 30. `package_promotion`

Purpose:

- record promotion of an immutable package into a target environment.

Suggested columns:

```text
promotion_id
package_id
source_environment
target_environment
status
requested_by
approved_by
requested_at
approved_at
completed_at
security_evidence_ref
test_evidence_ref
compatibility_evidence_ref
release_ref
reason
aggregate_version
```

---

## 31. `package_promotion_transition`

Purpose:

- preserve promotion lifecycle history.

Suggested columns:

```text
promotion_transition_id
promotion_id
from_status
to_status
actor_id
reason_code
occurred_at
correlation_id
```

---

## 32. Environment Eligibility

A unique active promotion should exist for:

```text
package_id + target_environment
```

Historical promotion attempts remain retained.

---

# Part VIII — Activation Model

---

## 33. `activation`

Purpose:

- authoritative effective-dated package eligibility.

Suggested columns:

```text
activation_id
activation_version
package_id
tenant_scope_type
tenant_id
tenant_group_id
environment
artifact_type
artifact_key
product_family
business_line
effective_from
effective_to
channel
locale
jurisdiction
rollout_group
customer_segment
priority
overlay_set_id
rollback_package_id
status
policy_id
policy_version
supersedes_activation_id
change_request_ref
release_ref
incident_ref
created_at
created_by
approved_at
approved_by
aggregate_version
```

---

## 34. Effective Interval

Use:

```text
[effective_from, effective_to)
```

Rules:

- `effective_from` is required;
- `effective_to` is nullable;
- when present, `effective_to > effective_from`;
- timezone is represented by instant plus optional business-timezone field;
- retroactive changes require exceptional policy.

---

## 35. Activation Scope Columns versus Child Table

Common high-selectivity dimensions should remain columns:

- tenant;
- environment;
- artifact type;
- artifact key;
- effective dates;
- channel;
- locale;
- jurisdiction;
- rollout group;
- customer segment.

Rare future dimensions may use a governed child table.

This balances query performance and extensibility.

---

## 36. `activation_scope_dimension`

Purpose:

- support approved extension dimensions without altering the core table immediately.

Suggested columns:

```text
activation_scope_dimension_id
activation_id
dimension_name
dimension_value
dimension_value_hash
dimension_schema_version
```

Only registered dimensions may be stored.

This table shall not become an arbitrary key-value escape hatch.

---

## 37. `activation_transition`

Purpose:

- append-only lifecycle history.

Suggested columns:

```text
activation_transition_id
activation_id
from_status
to_status
reason_code
reason_text
actor_id
actor_type
occurred_at
effective_at
correlation_id
```

---

## 38. `activation_approval`

Purpose:

- preserve approval bound to exact activation content.

Suggested columns:

```text
activation_approval_id
activation_id
activation_content_hash
package_id
scope_hash
policy_id
policy_version
approver_id
approval_role
decision
decision_reason
approved_at
expires_at
authentication_assurance
```

A material activation change creates a new content hash and invalidates prior approval.

---

## 39. `activation_conflict`

Purpose:

- preserve detected overlap and ambiguity evidence.

Suggested columns:

```text
activation_conflict_id
activation_id
conflicting_activation_id
conflict_type
conflict_dimensions_json
effective_overlap_start
effective_overlap_end
blocking
detected_at
resolved_at
resolution_action
```

---

## 40. `activation_validation`

Purpose:

- preserve validation runs for activation readiness.

Suggested columns:

```text
activation_validation_id
activation_id
policy_id
policy_version
status
started_at
completed_at
blocking_failure_count
warning_count
evidence_ref
```

---

## 41. `activation_idempotency`

Purpose:

- preserve command idempotency.

Suggested columns:

```text
idempotency_record_id
tenant_id
operation_name
idempotency_key
request_hash
resource_id
response_status
response_body_hash
created_at
expires_at
```

Unique constraint:

```text
tenant_id + operation_name + idempotency_key
```

---

# Part IX — Overlay Model

---

## 42. `overlay_set`

Purpose:

- identify one immutable approved composition set.

Suggested columns:

```text
overlay_set_id
tenant_id
baseline_package_id
composition_policy_id
composition_policy_version
composed_hash
status
created_at
created_by
verified_at
aggregate_version
```

---

## 43. `overlay_set_package`

Purpose:

- list overlay packages and composition order.

Suggested columns:

```text
overlay_set_package_id
overlay_set_id
overlay_package_id
composition_order
overlay_role
```

---

## 44. Overlay Immutability

An approved overlay set is immutable.

A change creates a new overlay set and new activation.

---

# Part X — Provider Registry Model

---

## 45. `provider_definition`

Purpose:

- stable logical provider identity.

Suggested columns:

```text
provider_id
provider_name
owner_team
description
status
created_at
created_by
```

---

## 46. `provider_version`

Purpose:

- immutable provider release and contract declaration.

Suggested columns:

```text
provider_version_id
provider_id
provider_version
contract_version
status
deployment_mode
health_endpoint
documentation_ref
build_ref
security_evidence_ref
certification_evidence_ref
created_at
certified_at
activated_at
deprecated_at
suspended_at
retired_at
aggregate_version
```

Unique constraint:

```text
provider_id + provider_version
```

---

## 47. `provider_artifact_support`

Purpose:

- declare artifact and schema compatibility.

Suggested columns:

```text
provider_artifact_support_id
provider_version_id
artifact_type
minimum_schema_version
maximum_schema_version
execution_mode
maximum_package_size
maximum_artifact_size
capabilities_json
```

---

## 48. `provider_component_support`

Purpose:

- declare component compatibility.

Suggested columns:

```text
provider_component_support_id
provider_version_id
component_id
minimum_component_version
maximum_component_version
capabilities_json
unsupported_properties_json
```

---

## 49. `provider_environment_support`

Purpose:

- declare where a provider version is available.

Suggested columns:

```text
provider_environment_support_id
provider_version_id
environment
tenant_mode
region
status
available_from
available_to
```

---

## 50. `provider_lifecycle_transition`

Purpose:

- append-only provider version state history.

Suggested columns:

```text
provider_transition_id
provider_version_id
from_status
to_status
reason_code
actor_id
occurred_at
correlation_id
```

---

# Part XI — Compatibility Model

---

## 51. `compatibility_evaluation`

Purpose:

- preserve evaluation of one package against one provider environment.

Suggested columns:

```text
evaluation_id
package_id
provider_version_id
environment
tenant_mode
status
policy_id
policy_version
started_at
completed_at
failure_count
warning_count
evidence_ref
correlation_id
```

---

## 52. `compatibility_finding`

Purpose:

- preserve detailed compatibility result.

Suggested columns:

```text
compatibility_finding_id
evaluation_id
finding_code
severity
artifact_id
component_id
required_version
supported_version
message_code
details_json
```

---

## 53. Compatibility Caching

Compatibility evaluations may be reused when all relevant inputs match:

- package hash;
- provider version;
- environment;
- tenant mode;
- compatibility-policy version.

---

# Part XII — Resolution Policy Model

---

## 54. `resolution_policy`

Purpose:

- preserve versioned selection behavior.

Suggested columns:

```text
policy_id
policy_version
name
status
effective_from
effective_to
fallback_mode
ambiguity_mode
locale_fallback_policy_id
jurisdiction_hierarchy_id
created_at
created_by
approved_at
approved_by
policy_hash
```

---

## 55. `resolution_policy_dimension`

Purpose:

- define dimensions and precedence.

Suggested columns:

```text
resolution_policy_dimension_id
policy_id
policy_version
dimension_name
precedence_order
wildcard_allowed
required
normalization_rule
conflict_rule
cache_key_required
```

---

## 56. `resolution_policy_fallback`

Purpose:

- define explicit fallback sequence.

Suggested columns:

```text
resolution_policy_fallback_id
policy_id
policy_version
fallback_order
fallback_type
conditions_json
risk_classes_json
```

---

## 57. Policy Immutability

An approved policy version is immutable.

A change creates a new version.

---

# Part XIII — Optional Resolution Evidence Model

---

## 58. Evidence Strategy

Not every successful resolution requires permanent persistence.

Persistence depends on:

- regulatory requirements;
- artifact risk;
- incident policy;
- support sampling;
- domain need.

The owning domain service should persist exact package evidence for important transactions.

---

## 59. `resolution_evidence`

Suggested columns:

```text
resolution_id
tenant_id
environment
artifact_type
artifact_key
effective_at
activation_id
package_id
package_version
package_hash
overlay_set_id
provider_binding_hash
policy_id
policy_version
fallback_used
cache_status
resolution_mode
confidence
resolved_at
correlation_id
retention_class
expires_at
```

---

## 60. `resolution_candidate_evidence`

Detailed candidate evidence should be retained only when required.

Suggested columns:

```text
resolution_candidate_evidence_id
resolution_id
activation_id
candidate_status
specificity_rank
rejection_reason_code
details_json
```

This table may be partitioned or omitted from ordinary production success paths.

---

## 61. Evidence Privacy

Resolution evidence shall not store:

- personal names;
- customer payloads;
- secret values;
- raw access tokens;
- unnecessary business input.

---

# Part XIV — Cache Generation Model

---

## 62. `cache_generation`

Purpose:

- persist current authoritative generation values.

Suggested columns:

```text
generation_scope_id
generation_type
tenant_id
environment
artifact_type
artifact_key
provider_id
overlay_set_id
generation_value
updated_at
updated_by
reason_code
aggregate_version
```

---

## 63. Generation Types

Examples:

```text
ACTIVATION
PACKAGE
PROVIDER_COMPATIBILITY
TENANT_ENTITLEMENT
OVERLAY
RESOLUTION_POLICY
REVOCATION
```

---

## 64. Generation Granularity

Generation scope should be as narrow as practical.

Possible granularity:

- global;
- environment;
- tenant;
- tenant and artifact;
- provider;
- package;
- overlay set.

---

## 65. Generation Consistency

Generation updates occur in the same local transaction as authoritative state where ownership permits, or through reliable follow-up event processing with reconciliation.

---

# Part XV — Idempotency Model

---

## 66. `idempotency_record`

A shared logical idempotency table may support package, activation, promotion, provider, and cache commands.

Suggested columns:

```text
idempotency_record_id
tenant_id
actor_id
operation_name
idempotency_key
request_hash
resource_type
resource_id
response_status
response_hash
created_at
expires_at
```

---

## 67. Idempotency Rules

- same key and same request returns original outcome;
- same key and different request fails;
- retention reflects retry windows;
- sensitive response bodies need not be stored;
- tenant and operation are part of uniqueness.

---

# Part XVI — Transactional Outbox

---

## 68. `outbox_event`

Purpose:

- commit state and lifecycle event atomically.

Suggested columns:

```text
outbox_event_id
aggregate_type
aggregate_id
tenant_id
event_type
event_version
payload_json
headers_json
occurred_at
available_at
published_at
publish_attempts
last_error_code
correlation_id
causation_id
status
```

---

## 69. Outbox Status

Suggested statuses:

```text
PENDING
PUBLISHING
PUBLISHED
FAILED
DEAD_LETTERED
```

---

## 70. Outbox Payload

Payload shall contain identifiers and lifecycle facts.

It shall not contain:

- package bytes;
- secret values;
- unnecessary sensitive content.

---

## 71. Outbox Cleanup

Published outbox records may be archived or deleted after retention policy.

Unpublished records shall never be removed by ordinary cleanup.

---

# Part XVII — Reconciliation Model

---

## 72. `reconciliation_run`

Purpose:

- record one reconciliation execution.

Suggested columns:

```text
reconciliation_run_id
reconciliation_type
scope_type
tenant_id
environment
status
started_at
completed_at
initiated_by
finding_count
repair_count
correlation_id
```

---

## 73. `reconciliation_finding`

Purpose:

- record drift or integrity problem.

Suggested columns:

```text
finding_id
reconciliation_run_id
finding_type
severity
package_id
activation_id
provider_id
object_ref
expected_hash
actual_hash
status
detected_at
resolved_at
resolution_command_ref
details_json
```

---

## 74. Finding Types

Examples:

- MISSING_PACKAGE_OBJECT;
- ORPHAN_PACKAGE_OBJECT;
- PACKAGE_HASH_MISMATCH;
- ACTIVATION_REFERENCES_INVALID_PACKAGE;
- ACTIVE_PACKAGE_NOT_PROMOTED;
- PROVIDER_INCOMPATIBLE;
- REVOKED_PACKAGE_CACHE_PRESENT;
- OUTBOX_BACKLOG;
- MISSING_AUDIT_REFERENCE;
- ARCHIVED_PACKAGE_REQUIRED_BY_HISTORY.

---

## 75. Repair Model

Repairs use owned commands.

The reconciliation table records references to those commands.

Direct silent database repair is prohibited.

---

# Part XVIII — Audit References

---

## 76. Independent Audit

The authoritative audit record belongs to Audit Service.

Metadata Runtime may store only:

- audit record ID;
- action correlation;
- status;
- delivery time.

---

## 77. `audit_delivery_reference`

Suggested columns:

```text
audit_delivery_reference_id
resource_type
resource_id
action
audit_record_id
delivery_status
delivered_at
correlation_id
```

---

## 78. Audit Failure

High-impact commands may fail or enter pending state if required audit delivery cannot be guaranteed according to policy.

---

# Part XIX — Object Storage Reference Model

---

## 79. `package_object_reference`

Purpose:

- preserve immutable object metadata separately where useful.

Suggested columns:

```text
package_object_reference_id
package_id
object_role
object_uri
object_version
content_hash
content_length
encryption_key_ref
storage_class
created_at
archived_at
retention_until
legal_hold
```

Object roles:

- PACKAGE_ARCHIVE;
- MANIFEST;
- ARTIFACT_CONTENT;
- GENERATED_PLAN;
- SCHEMA;
- DOCUMENTATION;
- EVIDENCE;
- SIGNATURE.

---

## 80. Object URI Security

The database stores a stable internal object reference.

It shall not store short-lived signed URLs.

---

## 81. Object Immutability

Object version and content hash shall be retained.

Changing physical storage class shall not change logical package identity.

---

# Part XX — JSONB Usage

---

## 82. Appropriate JSONB Uses

JSONB is appropriate for:

- versioned capability declarations;
- validation evidence;
- compatibility details;
- bounded extension metadata;
- outbox payload;
- conflict dimensions;
- policy conditions;
- non-authoritative support diagnostics.

---

## 83. Inappropriate JSONB Uses

JSONB shall not replace structured columns for:

- tenant ID;
- environment;
- package ID;
- activation ID;
- lifecycle status;
- effective dates;
- artifact type;
- provider ID;
- package hash;
- approval identity;
- aggregate version.

These fields require constraints, indexes, and stable query semantics.

---

## 84. JSONB Governance

Every JSONB field shall have:

- schema;
- schema version;
- owner;
- size limit;
- validation;
- retention;
- security classification.

---

## 85. MongoDB Decision

MongoDB is not required for the baseline because:

- PostgreSQL handles authoritative relational state;
- JSONB supports bounded extensibility;
- object storage handles large immutable documents;
- adding another authoritative database increases consistency, backup, security, and operational complexity.

MongoDB may be considered only when a future workload demonstrates:

- sustained document-query patterns;
- schema flexibility beyond governed JSONB;
- independent scaling need;
- clear ownership;
- measurable performance advantage;
- approved ADR.

---

# Part XXI — Indexing Strategy

---

## 86. Package Indexes

Recommended indexes:

```text
package_id primary key
package_hash unique
root_artifact_id + root_artifact_version
tenant_id + status
package_type + status
supersedes_package_id
registered_at
revoked_at
```

---

## 87. Activation Indexes

Recommended indexes:

```text
activation_id primary key
tenant_id + environment + artifact_type + artifact_key + status
package_id
effective_from
effective_to
scheduled active interval
channel
locale
jurisdiction
rollout_group
customer_segment
supersedes_activation_id
rollback_package_id
```

---

## 88. Effective-Date Query Support

The database should support efficient queries for:

```text
effective_from <= requested_time
AND
(effective_to IS NULL OR requested_time < effective_to)
```

Possible techniques:

- composite indexes;
- partial indexes for eligible statuses;
- range types;
- exclusion constraints for simple overlap cases;
- read projections.

Final implementation requires performance testing.

---

## 89. Partial Indexes

Partial indexes may target:

- active and scheduled activations;
- available packages;
- pending outbox records;
- unresolved reconciliation findings;
- active provider versions.

---

## 90. JSONB Indexes

JSONB indexes are introduced only for demonstrated query needs.

They shall not be added broadly by default.

---

## 91. Index Governance

Every index shall have:

- query justification;
- owner;
- measured benefit;
- write-cost assessment;
- review date.

---

# Part XXII — Constraints and Invariants

---

## 92. Database Constraints

Recommended database-enforced constraints include:

- non-null primary identifiers;
- valid status enumeration;
- valid effective interval;
- required tenant fields by scope;
- unique package version within chosen namespace;
- unique package hash according to deduplication policy;
- one root artifact per package;
- unique provider version;
- unique idempotency key scope;
- valid foreign-key references;
- positive content lengths;
- non-negative priority within allowed range.

---

## 93. Application-Level Invariants

Application services enforce:

- multidimensional activation conflicts;
- precedence ambiguity;
- provider compatibility;
- tenant entitlement;
- overlay protected paths;
- approval separation;
- package lifecycle transitions;
- rollback eligibility;
- historical reconstruction policy.

---

## 94. Foreign Keys

Use foreign keys within Metadata Runtime ownership boundaries.

External service identities such as tenant or user IDs are stored as opaque references without cross-database foreign keys.

---

## 95. Soft Delete

Soft delete is not a generic default.

Lifecycle status, archival, and retention states provide explicit semantics.

---

# Part XXIII — Concurrency

---

## 96. Aggregate Versioning

Mutable aggregates use:

```text
aggregate_version
```

Commands supply expected version through ETag or request field.

---

## 97. Optimistic Concurrency

Optimistic concurrency applies to:

- package lifecycle;
- promotion;
- activation;
- provider lifecycle;
- overlay-set lifecycle;
- policy lifecycle;
- reconciliation repair.

---

## 98. Activation Conflict Concurrency

Conflict validation and activation commit shall occur in one controlled transaction or through serializable coordination sufficient to prevent concurrent ambiguous activations.

---

## 99. Idempotency and Concurrency

Idempotency prevents duplicate commands.

Optimistic concurrency prevents stale updates.

Both are required.

---

# Part XXIV — Tenancy Model

---

## 100. Tenant Columns

Tenant-scoped tables shall include tenant ID directly where practical.

This supports:

- mandatory predicates;
- indexes;
- audit;
- partitioning;
- security tests.

---

## 101. Baseline Scope

Platform and domain baseline records use explicit scope type rather than a null tenant with ambiguous meaning.

---

## 102. Tenant-Group Scope

Tenant-group ID is an opaque reference to Tenant Management.

Membership is not duplicated as authoritative state.

---

## 103. Row-Level Security

PostgreSQL row-level security may be considered as defense-in-depth.

It does not replace application authorization.

Use requires:

- controlled connection context;
- migration support;
- operations understanding;
- performance testing;
- dedicated ADR.

---

## 104. Dedicated Tenancy

Dedicated tenants may use separate schema or database.

The logical model remains consistent.

---

# Part XXV — Partitioning Direction

---

## 105. Partition Candidates

Potential partition candidates include:

- resolution evidence;
- outbox events;
- lifecycle transitions;
- reconciliation findings;
- large audit-reference tables.

---

## 106. Partition Keys

Possible keys:

- time;
- tenant;
- environment;
- hash partition by tenant;
- hybrid time and tenant.

---

## 107. Do Not Partition Prematurely

Core package and activation tables should remain simple until volume demonstrates a need.

Partitioning increases:

- migration complexity;
- index complexity;
- operations complexity;
- foreign-key limitations.

---

# Part XXVI — Retention and Archival

---

## 108. Retention Classes

Suggested classes:

- ACTIVE_RUNTIME;
- ROLLBACK_REQUIRED;
- HISTORICAL_DOMAIN;
- REGULATORY;
- LEGAL_HOLD;
- OPERATIONAL_SHORT;
- ARCHIVAL;
- DISPOSABLE_CACHE_EVIDENCE.

---

## 109. Package Retention

Retain packages needed for:

- active activation;
- scheduled activation;
- rollback;
- policy or claim history;
- document regeneration;
- legal hold;
- audit;
- disaster recovery.

---

## 110. Activation Retention

Activation and transition history should generally be retained longer than ordinary operational logs.

---

## 111. Resolution Evidence Retention

Retention varies by:

- artifact risk;
- regulatory requirement;
- domain persistence;
- incident policy;
- sampling policy.

---

## 112. Outbox Retention

Published outbox events may be removed after replay and audit policy.

Pending or failed events remain.

---

## 113. Archival Metadata

Archival shall preserve:

- package ID;
- manifest;
- hashes;
- object location;
- lifecycle;
- retention deadline;
- restore method.

---

## 114. Deletion Controls

Deletion requires evidence that:

- no active or scheduled activation references the package;
- no rollback reference exists;
- no historical domain reference requires it;
- no legal hold exists;
- retention expired;
- approval exists;
- audit is recorded.

---

# Part XXVII — Schema Migration

---

## 115. Migration Tool

Use Flyway or Liquibase.

The final tool choice shall be recorded by ADR.

---

## 116. Migration Principles

Migrations shall be:

- versioned;
- reviewed;
- automated;
- tested on empty and upgraded databases;
- backward-compatible during rolling deployment where required;
- observable;
- recoverable through forward correction.

---

## 117. Expand-and-Contract

For high-availability changes:

1. add new nullable structure;
2. deploy compatible code;
3. backfill;
4. validate;
5. switch reads and writes;
6. enforce constraints;
7. remove old structure later.

---

## 118. Data Backfill

Backfills shall be:

- idempotent;
- resumable;
- batched;
- observable;
- tenant-aware;
- bounded;
- tested with production-like volume.

---

## 119. Migration Locking

Migrations shall avoid long blocking operations during critical production windows.

---

## 120. Manifest and Policy Migration

Database schema migration is separate from:

- package manifest migration;
- resolution-policy migration;
- provider compatibility migration;
- artifact migration.

Each has independent governance.

---

# Part XXVIII — Backup and Restore

---

## 121. Backup Scope

Backups shall include:

- PostgreSQL authoritative state;
- object-storage package content;
- manifests;
- provider registry;
- resolution policies;
- outbox;
- reconciliation state;
- archive metadata.

Redis backup is optional because it is derived.

---

## 122. Backup Consistency

Recovery procedures shall reconcile:

- PostgreSQL package record;
- object-store package bytes;
- package hashes;
- activation history;
- provider registry;
- outbox publication;
- audit references.

---

## 123. Restore Validation

After restore, verify:

- package and manifest hashes;
- foreign-key integrity;
- tenant scope;
- activation effective intervals;
- revoked status;
- provider compatibility;
- outbox state;
- archive references;
- legal hold;
- cache generations.

---

## 124. Recovery Point and Time

Recovery objectives shall be defined by business impact.

Metadata Runtime requires stronger objectives than Product Studio authoring because runtime behavior depends on it.

---

## 125. Restore Exercises

Restore shall be exercised periodically.

Evidence shall include:

- duration;
- data loss;
- integrity checks;
- package retrieval;
- activation resolution;
- tenant-isolation verification;
- corrective actions.

---

# Part XXIX — Security and Privacy

---

## 126. Encryption

Use encryption:

- in transit;
- at rest;
- for backups;
- for object storage;
- for sensitive temporary exports.

---

## 127. Database Access

Database access shall use:

- service-specific identities;
- least privilege;
- no shared developer credentials in production;
- controlled migration identity;
- audited administrative access.

---

## 128. Sensitive Data Minimization

Metadata Runtime should not store personal data except where operationally unavoidable.

Identifiers such as actor IDs remain opaque references.

---

## 129. Secret Values

Secret values are prohibited in:

- package records;
- manifests;
- JSONB evidence;
- outbox payloads;
- reconciliation details;
- logs.

---

## 130. Data Export

Database and package exports require:

- permission;
- tenant scope;
- reason;
- classification;
- time limit;
- audit;
- secure deletion after use.

---

# Part XXX — Query Patterns

---

## 131. Primary Package Queries

- get package by ID;
- get package by hash;
- list packages by root artifact;
- list packages by tenant and status;
- verify environment promotion;
- identify active activations referencing package;
- identify supersession lineage;
- identify provider requirements.

---

## 132. Primary Activation Queries

- find eligible activations for normalized context;
- list scheduled activations;
- identify effective boundary;
- detect overlapping scope;
- list activation history;
- identify rollback package;
- find activations affected by package revocation;
- find activations affected by provider change.

---

## 133. Provider Queries

- get active provider versions;
- evaluate schema support;
- evaluate component support;
- list affected packages;
- list environment availability;
- identify deprecated provider inventory.

---

## 134. Operational Queries

- pending outbox;
- failed verification;
- unresolved reconciliation findings;
- upcoming activation;
- package without object;
- revoked package with active activation;
- provider incompatibility;
- retention expiry.

---

# Part XXXI — Reporting and Analytics

---

## 135. Operational Reporting

Operational reports may use read replicas or derived views.

They shall not run expensive ad hoc queries on the primary runtime path.

---

## 136. Analytics Export

Analytics may consume:

- lifecycle events;
- sanitized operational extracts;
- aggregated resolution metrics.

The runtime database is not an analytics warehouse.

---

## 137. Materialized Views

Materialized views may support:

- active package inventory;
- scheduled activation calendar;
- provider compatibility inventory;
- tenant package usage;
- retention candidates.

Refresh policy shall be explicit.

---

# Part XXXII — Testing

---

## 138. Test Categories

- aggregate repository tests;
- constraint tests;
- tenant-isolation tests;
- effective-date tests;
- package immutability tests;
- lifecycle-transition tests;
- idempotency tests;
- outbox tests;
- JSONB schema tests;
- index-performance tests;
- migration tests;
- backfill tests;
- archival tests;
- restore tests;
- reconciliation tests;
- security tests;
- concurrency tests.

---

## 139. Testcontainers

Repository and migration tests shall use PostgreSQL through Testcontainers.

Redis and Kafka integration tests may also use Testcontainers.

---

## 140. Package Tests

Verify:

- one root artifact;
- immutable hashes;
- exact dependencies;
- provider requirements;
- tenant-scope constraints;
- lifecycle history;
- object reference integrity;
- package lineage.

---

## 141. Activation Tests

Verify:

- effective interval;
- tenant scope;
- package reference;
- approval binding;
- append-only transitions;
- conflict records;
- rollback relationships;
- optimistic concurrency.

---

## 142. Outbox Tests

Verify:

- state and event commit together;
- duplicate publication handling;
- retry;
- failure retention;
- tenant and correlation preservation;
- cleanup safety.

---

## 143. Migration Tests

Every migration shall run against:

- empty database;
- previous supported schema;
- representative large data;
- tenant-isolated data;
- active activation data;
- pending outbox;
- archived package metadata.

---

## 144. Restore Tests

Verify:

- database restore;
- object-store restore;
- package hashes;
- activation resolution;
- provider compatibility;
- revoked status;
- tenant isolation;
- outbox reconciliation.

---

## 145. Architecture Fitness Functions

Automated controls should verify:

- PostgreSQL is authoritative;
- Redis is not the sole store;
- package hashes and object references are immutable after verification;
- every package has exactly one root artifact;
- every activation references a package;
- tenant-scoped tables include tenant or explicit baseline scope;
- activation history is append-only;
- approval binds activation content hash;
- policy versions are immutable;
- every lifecycle mutation writes transition and outbox records;
- every JSONB field has a schema owner;
- secret values are absent;
- every migration has automated tests;
- restore validates hashes and tenant scope.

---

# Part XXXIII — Governance

---

## 146. Data Ownership

Named owners are required for:

- package tables;
- activation tables;
- provider tables;
- policy tables;
- outbox;
- reconciliation;
- object references;
- retention;
- migration;
- backup and restore.

---

## 147. Schema Change Governance

A schema change requires:

- owner;
- business reason;
- compatibility analysis;
- migration plan;
- rollback or forward-correction plan;
- index impact;
- security review;
- test evidence;
- approval.

---

## 148. JSONB Governance

A new JSONB field requires:

- schema;
- owner;
- size limit;
- query need;
- retention;
- security classification;
- migration strategy.

---

## 149. New Persistence Technology

A new database technology requires:

- demonstrated need;
- ownership boundary;
- consistency model;
- tenant model;
- backup;
- restore;
- security;
- operations;
- migration;
- ADR.

---

## 150. Data Exception

Exceptions require:

- documented risk;
- compensating control;
- owner;
- expiry;
- approval;
- audit.

---

# Part XXXIV — Risks and Trade-Offs

---

## 151. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| DAT-001 | Package mutable fields are not separated | Runtime tampering | Immutable-column controls |
| DAT-002 | Tenant scope is hidden in JSONB | Cross-tenant risk | First-class tenant columns |
| DAT-003 | Activation query lacks effective indexes | High latency | Query-driven index design |
| DAT-004 | JSONB becomes an ungoverned data lake | Weak constraints | Schema and ownership |
| DAT-005 | Outbox cleanup removes pending events | Event loss | Status-aware retention |
| DAT-006 | Historical transitions are overwritten | Audit failure | Append-only tables |
| DAT-007 | Object record and bytes drift | Runtime failure | Reconciliation and hashes |
| DAT-008 | Provider compatibility is recomputed inconsistently | Activation failure | Persisted evaluation evidence |
| DAT-009 | Resolution evidence grows without policy | Storage pressure | Risk-based retention |
| DAT-010 | Partitioning is introduced prematurely | Operational complexity | Measured threshold and ADR |
| DAT-011 | Database migration blocks runtime | Availability incident | Expand-and-contract |
| DAT-012 | Restore omits revoked state | Unsafe package use | Restore validation |

---

## 152. Trade-Offs

### 152.1 Normalized Tables versus JSONB

Normalized tables improve integrity and query performance.

JSONB supports bounded extensibility.

The architecture uses relational columns for authoritative selection fields and JSONB for governed variable evidence.

### 152.2 Persist Every Resolution versus Sampled Evidence

Full persistence improves audit.

It may create excessive write volume.

High-value domain services should persist exact package evidence, while Metadata Runtime uses policy-based evidence retention.

### 152.3 Foreign Keys versus Service Independence

Foreign keys are valuable within Metadata Runtime ownership.

External service references remain opaque IDs.

### 152.4 One Database versus Module Databases

One PostgreSQL database simplifies initial operations.

Strict logical ownership preserves future extraction.

### 152.5 Range Types versus Portable Columns

PostgreSQL range types can improve effective-date logic.

Simple timestamp columns are easier to understand and integrate.

The final choice shall be performance-tested and documented by ADR.

---

# Part XXXV — Decisions Confirmed

---

## 153. Data Model Decisions

This document confirms:

1. PostgreSQL is the Metadata Runtime authoritative database.
2. Object storage holds immutable package bytes and manifests.
3. Redis is a derived cache.
4. Kafka carries lifecycle events through transactional outbox.
5. Package content-derived fields are immutable after verification.
6. Package, activation, provider, and policy histories are append-only.
7. Tenant scope is stored as first-class structured data.
8. Effective dates are first-class activation columns.
9. JSONB is limited to governed extensible metadata and evidence.
10. MongoDB is not part of the baseline.
11. Optimistic concurrency and idempotency are both required.
12. Reconciliation records drift and repairs through owned commands.
13. Resolution evidence persistence is risk-based.
14. Schema migrations use Flyway or Liquibase and automated tests.
15. Backup and restore validate package integrity, activation state, tenant scope, and revocation.

---

# Part XXXVI — Follow-On Documents

---

## 154. Planned Documents

The next Metadata Runtime documents are:

1. `metadata-runtime/10-api-contracts.md`
2. `metadata-runtime/11-observability-and-operations.md`
3. `metadata-runtime/12-test-strategy.md`
4. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXXVII — Review and Approval

---

## 155. Review Questions

1. Are authoritative stores correctly assigned?
2. Are aggregate boundaries clear?
3. Is package immutability enforceable?
4. Is package lineage complete?
5. Are verification and promotion data sufficient?
6. Is activation scope modeled correctly?
7. Are effective dates unambiguous?
8. Is approval binding preserved?
9. Is provider compatibility complete?
10. Are resolution policies versioned?
11. Is optional resolution evidence appropriately bounded?
12. Are cache generations modeled correctly?
13. Are idempotency and outbox complete?
14. Is reconciliation sufficient?
15. Is JSONB appropriately constrained?
16. Are indexes and constraints practical?
17. Are tenancy and security complete?
18. Are migration, retention, and restore models sufficient?
19. Are tests and fitness functions enforceable?
20. Is the next document sequence correct?

---

## 156. Approval Criteria

This document may move from `Draft` to `Review` when:

- storage assignments;
- principles;
- ownership;
- package model;
- verification;
- promotion;
- activation;
- overlays;
- providers;
- compatibility;
- policies;
- resolution evidence;
- generations;
- idempotency;
- outbox;
- reconciliation;
- audit references;
- object references;
- JSONB;
- indexes;
- constraints;
- concurrency;
- tenancy;
- partitioning;
- retention;
- migration;
- backup;
- restore;
- security;
- testing;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Runtime Data Architect approves;
- Metadata Runtime Platform Architect approves;
- Security Architect approves;
- Database Engineering Owner approves;
- Operations Architect approves;
- Runtime Provider Owners approve;
- Quality Architect approves;
- package and activation table ownership is assigned;
- retention and archive policy is approved;
- migration-tool ADR is accepted;
- required data-model ADRs are accepted.

---

## 157. References

### 157.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- [`06-runtime-provider-contract.md`](./06-runtime-provider-contract.md)
- [`07-cache-architecture.md`](./07-cache-architecture.md)
- [`08-security-model.md`](./08-security-model.md)
- Product Studio and platform documents referenced in Section 2;
- future Metadata Runtime documents listed in Section 154.

### 157.2 External References

- PostgreSQL
- Redis
- Apache Kafka
- OpenTelemetry
- Flyway
- Liquibase
- Testcontainers
- Docker
- JSON Schema
- Effective-dating patterns
- Transactional outbox patterns
- Content-addressed storage patterns
