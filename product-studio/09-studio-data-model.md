# Product Studio Data Model
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: PST-DATA-009  
Owner: Product Studio Data Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the logical and physical data architecture for Product Studio within the Metadata-Driven Enterprise Digital Platform.

It translates Product Studio concepts into governed data structures while preserving the mandatory separation between:

- mutable design-time drafts;
- immutable published artifacts;
- runtime activation data;
- operational evidence;
- derived search and reporting views;
- audit records.

The Product Studio data model shall support:

- workspaces;
- artifact identities;
- drafts;
- immutable revisions;
- review requests;
- comments;
- approvals;
- validation runs;
- simulation and preview evidence;
- artifact-type registrations;
- designer-plugin registrations;
- component registrations;
- runtime-provider registrations;
- dependency graphs;
- package construction;
- publication coordination;
- promotion records;
- activation requests;
- tenant overlays;
- migration plans;
- documentation;
- lineage;
- collaboration;
- retention;
- export;
- recovery.

The model shall remain:

- tenant-aware;
- version-aware;
- auditable;
- extensible;
- compatible with PostgreSQL;
- compatible with object storage;
- suitable for Docker Compose deployment;
- suitable for future service extraction;
- independent from one domain;
- safe for long-term evolution.

This document defines data ownership, aggregate boundaries, relational structures, document content storage, object storage, indexing, transaction boundaries, concurrency, event publication, retention, archival, security, migration, operational controls, and review criteria.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- [`03-artifact-model.md`](./03-artifact-model.md)
- [`04-designer-plugin-contract.md`](./04-designer-plugin-contract.md)
- [`05-component-registry.md`](./05-component-registry.md)
- [`06-preview-and-simulation.md`](./06-preview-and-simulation.md)
- [`07-publication-and-promotion.md`](./07-publication-and-promotion.md)
- [`08-studio-security-model.md`](./08-studio-security-model.md)

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

It aligns with:

- [`../architecture/05-security-architecture.md`](../architecture/05-security-architecture.md)
- [`../architecture/06-data-architecture.md`](../architecture/06-data-architecture.md)
- [`../architecture/08-observability-architecture.md`](../architecture/08-observability-architecture.md)
- [`../architecture/09-tenancy-architecture.md`](../architecture/09-tenancy-architecture.md)
- [`../architecture/10-disaster-recovery-architecture.md`](../architecture/10-disaster-recovery-architecture.md)

---

## 3. Audience

Primary readers include:

- Product Studio architects;
- data architects;
- backend engineers;
- metadata architects;
- database engineers;
- security architects;
- QA engineers;
- operations engineers;
- migration engineers;
- Product Studio product owners;
- architecture reviewers.

---

## 4. Scope

### 4.1 In Scope

- data ownership;
- aggregate and entity boundaries;
- logical relational model;
- JSON document storage;
- object storage;
- immutable revisions;
- registries;
- validation evidence;
- review and approval evidence;
- dependency graph;
- publication coordination;
- package registry;
- activation requests;
- overlays;
- migration data;
- search and reporting projections;
- indexing;
- tenancy;
- security;
- retention;
- archival;
- backup;
- schema migration;
- concurrency;
- events;
- data quality;
- testing.

### 4.2 Out of Scope

- complete production DDL;
- exact column sizes for every field;
- exact ORM mappings;
- exact partition counts;
- final backup schedule;
- final search-engine selection;
- full Metadata Service data model;
- full Audit Service data model;
- full Identity Platform data model;
- final analytics warehouse model.

---

## 5. Data Model Objectives

The Product Studio data model shall:

1. Preserve stable artifact identity.
2. Preserve immutable revision history.
3. Separate drafts from published packages.
4. Bind approval to exact content.
5. preserve exact dependency lineage.
6. support tenant isolation.
7. support future artifact types.
8. avoid uncontrolled schema changes for each artifact type.
9. support relational lifecycle and governance.
10. support structured metadata content.
11. support large package and evidence objects.
12. support optimistic concurrency.
13. support reliable event publication.
14. support retention and archival.
15. support search without making search authoritative.
16. support restore and disaster recovery.
17. support eventual service extraction.

---

# Part I — Data Principles

---

## 6. Product Studio Data Principles

| Principle | Statement |
|---|---|
| Relational State Is Authoritative | Lifecycle, identity, ownership, and evidence use relational records |
| Metadata Content Is Versioned | Artifact content belongs to immutable revisions and publications |
| Runtime Never Reads Draft Tables | Draft data is design-time only |
| Published Content Is Immutable | Corrections create new versions |
| Tenant Scope Is Explicit | Every tenant-scoped record contains tenant identity |
| References Use Stable IDs | Display names are not foreign keys |
| Evidence Is Bound to Hashes | Validation and approval refer to exact content |
| Search Is Derived | Search indexes can be rebuilt |
| Audit Is Separate | Audit records are correlated but not stored as ordinary Studio tables |
| Large Objects Use Object Storage | Packages and large evidence do not overload relational rows |
| Transactions Stay Within Owners | Cross-service consistency uses coordinated workflows and events |
| Concurrency Is Explicit | Aggregate versions and revision IDs prevent lost updates |
| Retention Is Policy-Driven | Drafts, evidence, and packages have distinct retention |
| Schema Evolution Is Controlled | Database and artifact schemas evolve independently |
| Data Classification Applies | Artifact logic and evidence may be sensitive |

---

# Part II — Data Ownership

---

## 7. Ownership Boundaries

The Product Studio backend owns:

- workspaces;
- workspace members and design-time roles;
- artifact identities;
- drafts;
- revisions;
- comments;
- review requests;
- approval evidence;
- validation evidence;
- preview and simulation evidence references;
- artifact-type registry records;
- designer-plugin registry records;
- component registry records;
- dependency graph;
- migration records;
- publication coordination records;
- promotion coordination records;
- activation requests;
- generated-document references.

Metadata Service owns:

- published artifact registry used by runtime;
- package registration used by runtime;
- activation registry;
- runtime resolution data.

Audit Service owns:

- immutable audit events;
- privileged access evidence;
- security-relevant action history.

Object Storage owns object bytes technically, while Product Studio or Metadata Service owns object metadata and lifecycle.

Identity Platform owns users, service identities, and global roles.

Tenant Management owns tenant identity and lifecycle.

---

## 8. Data Ownership Matrix

| Data Object | Authoritative Owner | Product Studio Access |
|---|---|---|
| Identity User | Identity Platform | Reference only |
| Tenant | Tenant Management | Reference only |
| Workspace | Product Studio | Read and write |
| Artifact Identity | Product Studio | Read and write |
| Draft Revision | Product Studio | Read and write through append |
| Review Request | Product Studio | Read and write |
| Approval Evidence | Product Studio | Append and read |
| Validation Evidence | Product Studio | Append and read |
| Published Package Object | Package Store / Metadata Service | Create and read |
| Activation Record | Metadata Service | Request and query |
| Audit Record | Audit Service | Append through API, query by permission |
| Runtime Execution State | Runtime owner | Read-only references where allowed |
| Secret Value | Secret Store | No direct read |
| Secret Reference | Product Studio metadata | Read and write by policy |

---

# Part III — Data Domain Overview

---

## 9. Major Data Domains

Product Studio data is grouped into:

1. Workspace and Collaboration;
2. Artifact Identity and Drafts;
3. Revision and Content;
4. Validation;
5. Review and Approval;
6. Registry;
7. Dependency and Lineage;
8. Preview and Simulation;
9. Publication and Promotion;
10. Activation Requests;
11. Overlay and Migration;
12. Documentation and Evidence;
13. Search and Reporting Projections;
14. Operational Outbox.

---

## 10. High-Level Entity Relationship View

```mermaid
erDiagram
    TENANT ||--o{ WORKSPACE : scopes
    WORKSPACE ||--o{ WORKSPACE_MEMBER : contains
    WORKSPACE ||--o{ ARTIFACT : contains
    ARTIFACT ||--o{ DRAFT : has
    DRAFT ||--o{ ARTIFACT_REVISION : records
    ARTIFACT_REVISION ||--o{ VALIDATION_RUN : validates
    ARTIFACT_REVISION ||--o{ REVIEW_REQUEST : reviews
    REVIEW_REQUEST ||--o{ REVIEW_COMMENT : contains
    REVIEW_REQUEST ||--o{ APPROVAL_RECORD : produces
    ARTIFACT ||--o{ ARTIFACT_DEPENDENCY : source
    ARTIFACT_TYPE ||--o{ ARTIFACT : classifies
    ARTIFACT_TYPE ||--o{ DESIGNER_PLUGIN_REGISTRATION : uses
    COMPONENT_DEFINITION ||--o{ COMPONENT_VERSION : versions
    ARTIFACT_REVISION ||--o{ PREVIEW_SESSION : previews
    ARTIFACT_REVISION ||--o{ PUBLICATION_REQUEST : publishes
    PUBLICATION_REQUEST ||--o| PACKAGE_RECORD : creates
    PACKAGE_RECORD ||--o{ PROMOTION_RECORD : promotes
    PACKAGE_RECORD ||--o{ ACTIVATION_REQUEST : activates
    ARTIFACT ||--o{ MIGRATION_RECORD : migrates
    ARTIFACT ||--o{ OVERLAY_RECORD : overlays
```

---

# Part IV — Workspace and Collaboration Model

---

## 11. Workspace

A Workspace groups related design-time work.

Suggested logical fields:

```text
workspace_id
tenant_id
workspace_key
name
description
workspace_type
status
owner_user_id
review_policy_id
target_environment
classification
created_at
created_by
updated_at
updated_by
aggregate_version
archived_at
```

---

## 12. Workspace Type

Workspace types may include:

- Product Development;
- Tenant Customization;
- Integration Design;
- Regulatory Change;
- Migration;
- Experiment;
- Platform Baseline;
- Domain Baseline.

The type supports policy and reporting.

---

## 13. Workspace Status

Workspace status may be:

- Proposed;
- Active;
- Frozen;
- Archived;
- Deleted Pending Retention.

A Frozen workspace may allow read and review but prevent editing.

---

## 14. Workspace Member

Suggested fields:

```text
workspace_member_id
workspace_id
tenant_id
identity_user_id
workspace_role
status
valid_from
valid_to
added_by
added_at
last_reviewed_at
```

Workspace roles do not replace platform permissions.

---

## 15. Workspace Role

Example roles:

- Owner;
- Designer;
- Reviewer;
- Approver;
- Observer;
- Support Read-Only.

---

## 16. Collaboration Session

Optional collaboration-session data may include:

```text
session_id
workspace_id
artifact_id
identity_user_id
client_session_id
opened_at
last_seen_at
editing_mode
expires_at
```

This data is operational and short-lived.

It shall not become the authoritative membership record.

---

## 17. Comment Thread

Comments may be attached to:

- artifact;
- revision;
- review;
- schema location;
- component instance;
- dependency;
- validation result.

Suggested fields:

```text
comment_id
tenant_id
workspace_id
artifact_id
revision_id
review_request_id
parent_comment_id
location_path
author_user_id
message
status
created_at
resolved_at
resolved_by
```

---

# Part V — Artifact Identity Model

---

## 18. Artifact Entity

Suggested logical fields:

```text
artifact_id
tenant_id
tenant_scope
artifact_key
namespace
artifact_type_id
display_name
description
owner_user_id
business_owner_ref
domain_owner_ref
classification
lifecycle_status
current_draft_id
latest_published_version
created_at
created_by
updated_at
updated_by
aggregate_version
```

---

## 19. Artifact Key Uniqueness

A human-readable artifact key should be unique within:

```text
tenant_scope + tenant_id + namespace + artifact_key
```

The stable artifact ID remains authoritative.

---

## 20. Artifact External Reference

A separate table should support multiple typed external references.

Suggested fields:

```text
external_reference_id
artifact_id
reference_type
reference_value
source_system
created_at
```

Examples:

- requirement ID;
- regulatory reference;
- legacy product code;
- ticket ID.

---

## 21. Artifact Tag

Tags should use a normalized association:

```text
artifact_tag
------------
artifact_id
tag_key
tag_value
```

Tags shall not control authorization.

---

## 22. Artifact Ownership

Ownership may use a separate structure where multiple owners are required:

```text
artifact_owner
--------------
artifact_id
owner_type
owner_ref
valid_from
valid_to
```

Owner types may include:

- Business;
- Technical;
- Domain;
- Security;
- Support;
- Data Steward.

---

# Part VI — Draft Model

---

## 23. Draft Entity

Suggested fields:

```text
draft_id
artifact_id
tenant_id
workspace_id
status
current_revision_id
branch_name
base_published_version
created_at
created_by
updated_at
updated_by
aggregate_version
```

---

## 24. Draft Status

Draft status may be:

- Editing;
- Validating;
- In Review;
- Approved;
- Publication Pending;
- Published;
- Abandoned;
- Archived.

Status transitions shall be controlled by domain logic.

---

## 25. Multiple Drafts

An artifact may have multiple drafts when:

- branching is enabled;
- maintenance and future version work proceed in parallel;
- tenant overlay work is separated;
- migration work is isolated.

Only one draft may be designated as the default active draft for a workspace and branch.

---

## 26. Branch Key

A branch key should be a design-time concept.

It is not a source-control branch.

Suggested uniqueness:

```text
artifact_id + workspace_id + branch_name
```

---

# Part VII — Revision and Content Model

---

## 27. Artifact Revision

Suggested fields:

```text
revision_id
draft_id
artifact_id
tenant_id
parent_revision_id
merge_parent_revision_id
revision_number
content_storage_type
content_json
content_object_ref
content_hash
schema_id
schema_version
designer_plugin_id
designer_plugin_version
dependency_snapshot_hash
change_summary
created_at
created_by
client_session_id
```

---

## 28. Immutable Revision Rule

An Artifact Revision is append-only.

The following fields shall never change after successful creation:

- content;
- content hash;
- schema version;
- designer version;
- parent;
- author;
- creation time.

Corrections create another revision.

---

## 29. Content Storage Strategy

Two storage strategies are supported.

### 29.1 PostgreSQL JSONB

Use for:

- ordinary metadata documents;
- transactional save;
- queryable structural fields;
- moderate document sizes.

### 29.2 Object Storage Reference

Use for:

- very large artifacts;
- imported packages;
- binary or mixed evidence;
- generated documentation;
- large simulation outputs.

The relational row retains:

- object reference;
- checksum;
- size;
- classification;
- storage status.

---

## 30. JSONB Use

JSONB is suitable because artifact types evolve independently from the relational schema.

Relational columns still store:

- identity;
- lifecycle;
- tenant;
- ownership;
- version;
- content hash;
- schema version;
- timestamps.

This avoids hiding governance fields inside an opaque document.

---

## 31. Content Hash

The content hash should be calculated from a canonicalized representation.

Hash use cases include:

- approval binding;
- duplicate detection;
- package integrity;
- revision comparison;
- cache keys;
- forensic verification.

---

## 32. Canonicalization

Canonicalization shall define:

- property ordering;
- number formatting;
- null handling;
- list ordering where semantically irrelevant;
- Unicode normalization;
- ignored transient fields.

---

## 33. Revision Sequence

`revision_number` is useful for human navigation.

It shall not replace the opaque revision ID.

---

## 34. Revision Parentage

Parent relationships support:

- linear history;
- branching;
- merge;
- migration lineage;
- restore.

---

## 35. Revision Content Index

Selected searchable attributes may be extracted into a derived index.

The index shall not become authoritative.

---

# Part VIII — Validation Data Model

---

## 36. Validation Run

Suggested fields:

```text
validation_run_id
tenant_id
artifact_id
revision_id
content_hash
dependency_snapshot_hash
policy_id
policy_version
status
requested_at
requested_by
started_at
completed_at
blocking_count
warning_count
error_summary
```

---

## 37. Validator Execution

Suggested fields:

```text
validator_execution_id
validation_run_id
validator_id
validator_version
execution_order
status
started_at
completed_at
result_count
blocking_count
failure_code
failure_detail_ref
```

---

## 38. Validation Result

Suggested fields:

```text
validation_result_id
validation_run_id
validator_execution_id
severity
result_code
message_key
message_parameters
location_path
element_id
suggestion
blocking
evidence_object_ref
```

Localized display text should be rendered from `message_key` and parameters where practical.

---

## 39. Validation Result Retention

Validation evidence linked to publication or approval shall be retained according to publication evidence policy.

Temporary validation runs may have shorter retention.

---

## 40. Validation Policy

Suggested fields:

```text
validation_policy_id
tenant_scope
artifact_type_id
environment
risk_class
policy_version
required_validators
warning_policy
expiry_policy
status
```

---

# Part IX — Review and Approval Data Model

---

## 41. Review Request

Suggested fields:

```text
review_request_id
tenant_id
workspace_id
artifact_id
revision_id
content_hash
dependency_snapshot_hash
review_policy_id
status
requested_by
requested_at
due_at
completed_at
```

---

## 42. Review Assignment

Suggested fields:

```text
review_assignment_id
review_request_id
reviewer_user_id
reviewer_role
status
assigned_at
responded_at
decision
comment
```

---

## 43. Approval Record

Suggested fields:

```text
approval_record_id
review_request_id
artifact_id
revision_id
content_hash
dependency_snapshot_hash
validation_run_id
approver_user_id
approver_role
decision
policy_version
approved_at
comment
```

---

## 44. Approval Immutability

Approval records are append-only.

A revoked or superseded approval is represented by another record and status.

---

## 45. Separation-of-Duties Evidence

Suggested fields:

```text
duty_evaluation_id
review_request_id
author_user_id
reviewer_user_id
publisher_user_id
activator_user_id
policy_id
result
exception_approval_ref
evaluated_at
```

---

# Part X — Registry Data Model

---

## 46. Artifact Type Registration

Suggested fields:

```text
artifact_type_id
artifact_type_version
name
description
owner_ref
schema_id
schema_version
designer_plugin_id
designer_plugin_version_range
runtime_provider_id
runtime_provider_version_range
lifecycle_policy_id
security_policy_id
tenant_policy_id
status
content_hash
registered_at
registered_by
```

---

## 47. Designer Plugin Registration

Suggested fields:

```text
plugin_id
plugin_version
manifest_object_ref
manifest_hash
entry_module_ref
host_contract_range
status
owner_ref
security_review_ref
test_evidence_ref
registered_at
registered_by
```

---

## 48. Component Definition

Suggested fields:

```text
component_id
name
namespace
category
owner_ref
status
created_at
created_by
```

---

## 49. Component Version

Suggested fields:

```text
component_id
component_version
manifest_object_ref
manifest_hash
configuration_schema_ref
input_schema_ref
output_schema_ref
runtime_provider_ref
side_effect_class
tenant_policy_ref
status
published_at
published_by
```

---

## 50. Runtime Provider Registration

Suggested fields:

```text
runtime_provider_id
provider_version
contract_version
capabilities
artifact_type_support
component_support
environment_support
status
owner_ref
registered_at
```

---

## 51. Validator Registration

Suggested fields:

```text
validator_id
validator_version
validation_layer
supported_artifact_types
execution_mode
timeout_policy
owner_ref
status
```

---

## 52. Registry Versioning

Registry versions are immutable.

New compatibility or lifecycle status may be stored in separate temporal records when historical interpretation matters.

---

# Part XI — Dependency Data Model

---

## 53. Design-Time Dependency

Suggested fields:

```text
artifact_dependency_id
tenant_id
source_artifact_id
source_revision_id
dependency_type
target_kind
target_id
target_version_constraint
required
location_path
reason
created_at
```

---

## 54. Dependency Snapshot

A dependency snapshot captures the effective design-time dependency set for one revision.

Suggested fields:

```text
dependency_snapshot_id
artifact_id
revision_id
snapshot_hash
created_at
created_by
```

Snapshot entries:

```text
dependency_snapshot_entry
-------------------------
dependency_snapshot_id
dependency_type
target_kind
target_id
version_constraint
resolved_candidate_version
content_hash
```

---

## 55. Publication Dependency Lock

The publication lock stores exact versions.

Suggested fields:

```text
dependency_lock_id
package_id
lock_hash
created_at
```

Entries:

```text
dependency_lock_entry
---------------------
dependency_lock_id
dependency_type
target_kind
target_id
exact_version
content_hash
required
```

---

## 56. Dependency Graph Projection

A derived graph projection may support:

- impact analysis;
- deprecation analysis;
- transitive closure;
- cycle detection;
- migration planning.

The authoritative dependency source remains relational records and package locks.

---

# Part XII — Preview and Simulation Data Model

---

## 57. Preview Session

Suggested fields:

```text
preview_session_id
tenant_id
workspace_id
artifact_id
revision_id
content_hash
dependency_snapshot_id
scenario_id
status
started_by
started_at
completed_at
expires_at
provider_profile
```

---

## 58. Preview Input

Small input may use JSONB.

Large or sensitive input should use protected object storage.

Suggested fields:

```text
preview_input_id
preview_session_id
input_json
input_object_ref
classification
masked
created_at
```

---

## 59. Preview Trace

Suggested fields:

```text
preview_trace_id
preview_session_id
trace_object_ref
trace_hash
step_count
warning_count
created_at
expires_at
```

---

## 60. Scenario

Suggested fields:

```text
scenario_id
tenant_id
workspace_id
name
description
artifact_type_id
input_ref
expected_result_ref
status
created_by
created_at
updated_at
```

---

## 61. Assertion Result

Suggested fields:

```text
assertion_result_id
preview_session_id
assertion_key
expected_ref
actual_ref
status
message
```

---

## 62. Preview Retention

Preview data should be short-lived unless explicitly attached as publication evidence.

Sensitive preview input shall be minimized and deleted promptly.

---

# Part XIII — Publication Data Model

---

## 63. Publication Request

Suggested fields:

```text
publication_request_id
tenant_id
artifact_id
revision_id
content_hash
dependency_snapshot_id
validation_run_id
approval_record_id
requested_by
requested_at
status
target_release_line
failure_code
```

---

## 64. Publication Step

Publication may use durable coordination.

Suggested fields:

```text
publication_step_id
publication_request_id
step_name
status
attempt
started_at
completed_at
result_ref
error_code
```

---

## 65. Package Record

Product Studio may retain a coordination copy while Metadata Service owns runtime registration.

Suggested fields:

```text
package_id
root_artifact_id
root_artifact_version
package_version
tenant_scope
manifest_object_ref
manifest_hash
package_object_ref
package_hash
status
created_at
created_by
metadata_registration_id
```

---

## 66. Package Artifact Entry

Suggested fields:

```text
package_artifact_entry
----------------------
package_id
artifact_id
artifact_version
artifact_type_id
content_hash
schema_version
runtime_provider_id
content_object_ref
```

---

## 67. Publication Evidence

Suggested fields:

```text
publication_evidence_id
publication_request_id
validation_run_id
approval_record_id
dependency_lock_id
package_hash
publisher_user_id
published_at
evidence_object_ref
```

---

## 68. Promotion Record

Suggested fields:

```text
promotion_record_id
package_id
source_stage
target_stage
status
requested_by
requested_at
approved_by
approved_at
completed_at
compatibility_evidence_ref
failure_code
```

---

# Part XIV — Activation Request Data Model

---

## 69. Activation Request

Product Studio coordinates activation while Metadata Service owns the resulting activation.

Suggested fields:

```text
activation_request_id
package_id
tenant_id
environment
channel
locale
rollout_group
effective_from
effective_to
overlay_set_ref
requested_by
requested_at
approved_by
status
metadata_activation_id
rollback_package_id
failure_code
```

---

## 70. Activation Conflict

Suggested fields:

```text
activation_conflict_id
activation_request_id
conflict_type
conflicting_activation_ref
details
detected_at
resolved_at
resolution
```

---

## 71. Rollback Request

Suggested fields:

```text
rollback_request_id
tenant_id
current_activation_ref
target_package_id
reason
requested_by
approved_by
effective_at
status
metadata_activation_id
```

---

# Part XV — Overlay Data Model

---

## 72. Overlay Artifact

An overlay is still an Artifact and Draft.

Additional overlay relationship fields may include:

```text
overlay_record_id
overlay_artifact_id
tenant_id
baseline_artifact_id
baseline_version_constraint
overlay_type
allowed_path_policy_id
status
```

---

## 73. Overlay Patch

Patch content belongs to revision content.

A derived table may index changed paths:

```text
overlay_path_index
------------------
overlay_artifact_id
revision_id
json_path
operation_type
protected
```

---

## 74. Overlay Compatibility

Suggested fields:

```text
overlay_compatibility_result_id
overlay_artifact_id
overlay_revision_id
baseline_artifact_id
baseline_version
result
migration_required
validated_at
validator_version
```

---

# Part XVI — Migration Data Model

---

## 75. Migration Plan

Suggested fields:

```text
migration_plan_id
artifact_type_id
source_schema_range
target_schema_version
migration_provider_id
migration_provider_version
status
manual_review_required
created_at
created_by
```

---

## 76. Migration Execution

Suggested fields:

```text
migration_execution_id
tenant_id
artifact_id
source_revision_id
source_published_version
migration_plan_id
target_draft_id
generated_revision_id
status
started_at
completed_at
requested_by
warning_count
error_code
report_object_ref
```

---

## 77. Migration Item

For bulk migration:

```text
migration_item_id
migration_execution_id
artifact_id
source_ref
target_revision_id
status
warning_count
error_code
```

---

## 78. Migration Immutability

Migration never mutates source revisions or published versions.

---

# Part XVII — Documentation and Evidence Data

---

## 79. Generated Document

Suggested fields:

```text
generated_document_id
tenant_id
artifact_id
revision_id
published_version
document_type
generator_id
generator_version
object_ref
content_hash
classification
created_at
expires_at
```

---

## 80. Evidence Attachment

Suggested fields:

```text
evidence_attachment_id
evidence_type
owner_record_type
owner_record_id
object_ref
content_hash
classification
created_at
created_by
retention_class
```

---

## 81. Object Metadata

All object references should retain:

```text
object_ref
bucket_or_namespace
tenant_id
content_type
size_bytes
content_hash
encryption_state
scan_state
created_at
retention_expiry
```

---

# Part XVIII — Outbox and Event Data

---

## 82. Transactional Outbox

Each owning service shall use a transactional outbox for reliable event publication.

Suggested fields:

```text
outbox_event_id
aggregate_type
aggregate_id
tenant_id
event_type
event_version
payload_json
correlation_id
causation_id
occurred_at
publication_status
published_at
attempt_count
```

---

## 83. Outbox Retention

Published outbox records may be archived or deleted according to recovery and audit policy.

The outbox is not the long-term event archive.

---

## 84. Inbox or Deduplication

Consumers that require deduplication may retain:

```text
consumer_id
event_id
processed_at
result
```

---

# Part XIX — Search and Reporting Projections

---

## 85. Artifact Search Projection

A search projection may include:

- artifact ID;
- tenant;
- artifact type;
- display name;
- namespace;
- lifecycle;
- owner;
- tags;
- latest revision;
- latest publication;
- validation status;
- review status;
- classification;
- dependency terms.

---

## 86. Permission Filtering

Search results shall be filtered by:

- tenant;
- workspace membership;
- artifact permission;
- classification;
- support session;
- lifecycle.

Search filtering shall be server-side.

---

## 87. Reporting Projection

Reporting may include:

- draft age;
- review cycle time;
- validation defects;
- publication frequency;
- plugin use;
- component use;
- tenant overlay count;
- migration backlog;
- deprecated dependency use.

---

## 88. Projection Rebuild

Search and reporting projections shall be rebuildable from authoritative records and events.

---

# Part XX — Indexing Strategy

---

## 89. Core Indexes

Recommended indexes include:

- workspace by tenant and status;
- artifact by tenant, namespace, and key;
- draft by artifact and status;
- revision by draft and creation time;
- review by reviewer and status;
- validation by revision and status;
- dependency by source artifact;
- reverse dependency by target ID;
- component by category and status;
- plugin by status and compatibility;
- publication by artifact and time;
- activation request by tenant and status;
- migration by artifact and status;
- outbox by publication status and occurred time.

---

## 90. Tenant-Prefix Indexing

Shared-table indexes should generally begin with `tenant_id` for tenant-scoped queries.

Example:

```text
(tenant_id, artifact_type_id, lifecycle_status)
```

---

## 91. Unique Constraints

Examples:

```text
UNIQUE (tenant_scope, tenant_id, namespace, artifact_key)
UNIQUE (draft_id, revision_number)
UNIQUE (plugin_id, plugin_version)
UNIQUE (component_id, component_version)
UNIQUE (artifact_id, published_version)
```

Null handling for platform-scoped records shall be deliberate.

---

## 92. JSONB Indexing

JSONB indexing should be selective.

Do not index every property.

Index only fields needed for:

- critical validation;
- search extraction;
- operational support;
- migration inventory.

---

# Part XXI — Tenancy and Isolation

---

## 93. Tenant Columns

Every tenant-scoped table shall include non-null `tenant_id`.

Platform-scoped records shall use explicit `tenant_scope` and a documented null or platform identifier policy.

---

## 94. Tenant Foreign-Key Consistency

Relationships between tenant-scoped records shall ensure tenant consistency.

Where practical, use composite references including tenant ID or application-level invariant checks plus database constraints.

---

## 95. Shared Table Model

The default initial implementation may use shared tables with tenant discriminators.

Required safeguards include:

- repository scoping;
- database roles;
- tenant-aware indexes;
- negative isolation tests;
- support-session controls.

---

## 96. Schema or Database per Tenant

Higher isolation tiers may route the same logical model to:

- tenant schema;
- tenant database;
- dedicated deployment.

The application model shall not assume one physical tenancy strategy.

---

## 97. Tenant Migration

Tenant migration shall preserve:

- stable IDs;
- revision hashes;
- package references;
- approvals;
- evidence;
- object references;
- lineage;
- timestamps.

---

# Part XXII — Security and Classification

---

## 98. Data Classification

Classification applies to:

- artifact content;
- rules;
- mappings;
- comments;
- preview input;
- simulation output;
- generated documentation;
- evidence;
- exports.

---

## 99. Encryption

Data shall be encrypted:

- in transit;
- at rest;
- in object storage;
- in backups.

Additional field-level protection may be required for restricted values.

---

## 100. Secret References

Secret references may be stored as:

```text
secret_reference_id
secret_store_key
purpose
tenant_id
provider
status
```

Actual secret values remain outside Product Studio.

---

## 101. Access Logging

Sensitive reads should emit audit or security telemetry, particularly for:

- restricted rules;
- partner mappings;
- exports;
- preview evidence;
- cross-tenant support access;
- publication evidence.

---

## 102. Data Minimization

Product Studio should avoid storing production personal data.

Preview and simulation should use synthetic or masked data.

---

# Part XXIII — Concurrency and Transactions

---

## 103. Aggregate Version

Mutable aggregates should use optimistic concurrency through an `aggregate_version`.

Examples:

- Workspace;
- Artifact;
- Draft;
- Review Request;
- Publication Request;
- Activation Request.

---

## 104. Revision Save Transaction

A revision save transaction should:

1. validate tenant and permission;
2. validate expected current revision;
3. insert immutable revision;
4. update draft pointer;
5. update artifact timestamp;
6. create outbox event;
7. commit.

---

## 105. Review Transaction

A review decision transaction should:

- verify exact revision;
- verify reviewer assignment;
- create immutable decision;
- update review status;
- create outbox event;
- commit.

---

## 106. Publication Coordination

Publication spans:

- Product Studio database;
- object storage;
- Metadata Service;
- Audit Service;
- Kafka.

It requires durable coordination rather than a distributed database transaction.

Temporal may coordinate the publication workflow while each service preserves local transaction ownership.

---

## 107. Idempotency

Idempotency keys should be supported for:

- create workspace;
- create artifact;
- save named revision;
- request validation;
- request publication;
- request promotion;
- request activation;
- request migration.

---

# Part XXIV — Retention and Archival

---

## 108. Retention Classes

Suggested retention classes:

- Temporary Editing;
- Active Draft;
- Publication Evidence;
- Operational Evidence;
- Audit;
- Legal Hold;
- Tenant Exit;
- Recovery.

---

## 109. Draft Retention

Abandoned drafts may be archived or deleted after policy-defined periods.

Drafts linked to published versions or investigations may require longer retention.

---

## 110. Revision Retention

Named and reviewed revisions should have longer retention than transient autosave revisions.

---

## 111. Preview Retention

Preview inputs and traces should have short retention unless attached to review or publication evidence.

---

## 112. Package Retention

Published package versions required for:

- active runtime;
- historical interpretation;
- rollback;
- audit;
- claims or policy history;
- disaster recovery;

shall not be deleted prematurely.

---

## 113. Tenant Offboarding

Offboarding shall address:

- drafts;
- workspaces;
- comments;
- tenant overlays;
- preview data;
- tenant-specific packages;
- exports;
- evidence;
- search projections;
- object storage;
- backups;
- legal hold.

---

## 114. Archival

Archived relational records may be moved to lower-cost storage while preserving:

- identity;
- checksum;
- lookup reference;
- restore procedure;
- access controls.

---

# Part XXV — Backup and Recovery

---

## 115. Backup Scope

Backups shall cover:

- PostgreSQL data;
- package objects;
- revision objects;
- validation and review evidence;
- registry manifests;
- generated documents;
- migration reports;
- configuration required for restore.

---

## 116. Recovery Priority

Recovery order should prioritize:

1. tenant and identity references;
2. artifact and registry records;
3. drafts and revisions;
4. approval and validation evidence;
5. package objects;
6. publication coordination;
7. search and reporting projections.

Published runtime package recovery is also governed by Metadata Service and disaster recovery architecture.

---

## 117. Integrity Validation

Restore validation shall check:

- row counts;
- foreign keys;
- tenant consistency;
- content hashes;
- package hashes;
- object existence;
- current revision pointers;
- registry compatibility;
- outbox state.

---

# Part XXVI — Database Migration

---

## 118. Database Migration Tool

Flyway or Liquibase shall manage relational schema evolution.

One shall be selected by ADR.

---

## 119. Migration Rules

Database migrations shall be:

- versioned;
- repeatable only where safe;
- reviewed;
- tested with production-like volume;
- backward-compatible during rolling change where required;
- observable;
- reversible through forward correction or restore plan.

---

## 120. Expand-and-Contract

Breaking database changes should use:

1. expand schema;
2. deploy compatible application;
3. migrate data;
4. switch reads and writes;
5. validate;
6. remove old structure later.

---

## 121. Artifact Schema versus Database Schema

Artifact schema version and database schema version are separate.

A database migration shall not silently rewrite published artifact content.

---

## 122. Backfill

Backfills require:

- tenant scope;
- batch size;
- checkpoint;
- idempotency;
- metrics;
- failure handling;
- support runbook.

---

# Part XXVII — Data Quality

---

## 123. Quality Dimensions

Product Studio data quality includes:

- completeness;
- uniqueness;
- referential integrity;
- tenant consistency;
- version consistency;
- hash consistency;
- lifecycle consistency;
- evidence binding;
- object availability;
- compatibility.

---

## 124. Data Quality Checks

Automated checks should identify:

- draft pointer to missing revision;
- approval hash mismatch;
- publication without approval;
- dependency to missing target;
- package object missing;
- plugin registration without owner;
- active component without runtime provider;
- tenant mismatch;
- expired object referenced by active record;
- outbox backlog.

---

## 125. Repair Policy

Repairs should use service-owned commands.

Direct SQL repair is exceptional and requires:

- approved procedure;
- backup;
- scope;
- audit;
- validation;
- post-repair report.

---

# Part XXVIII — Observability

---

## 126. Database Metrics

Monitor:

- query latency;
- connection-pool use;
- lock waits;
- deadlocks;
- transaction rollback;
- database size;
- table growth;
- index size;
- slow queries;
- migration status.

---

## 127. Data Lifecycle Metrics

Monitor:

- workspaces;
- artifacts;
- drafts;
- revisions;
- autosave growth;
- validation evidence;
- review backlog;
- publication requests;
- activation requests;
- object-store growth;
- archive backlog.

---

## 128. Data Integrity Alerts

Alert on:

- failed hash validation;
- missing package object;
- outbox backlog;
- tenant-isolation anomaly;
- failed database migration;
- backup failure;
- restore-test failure;
- registry inconsistency.

---

# Part XXIX — Logical SQL Examples

---

## 129. Artifact Table Example

```sql
CREATE TABLE studio_artifact (
    artifact_id UUID PRIMARY KEY,
    tenant_id UUID,
    tenant_scope VARCHAR(32) NOT NULL,
    namespace VARCHAR(255) NOT NULL,
    artifact_key VARCHAR(255) NOT NULL,
    artifact_type_id VARCHAR(255) NOT NULL,
    display_name VARCHAR(500) NOT NULL,
    lifecycle_status VARCHAR(32) NOT NULL,
    current_draft_id UUID,
    classification VARCHAR(32) NOT NULL,
    aggregate_version BIGINT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL,
    updated_by UUID NOT NULL
);
```

This is illustrative and not final DDL.

---

## 130. Revision Table Example

```sql
CREATE TABLE studio_artifact_revision (
    revision_id UUID PRIMARY KEY,
    draft_id UUID NOT NULL,
    artifact_id UUID NOT NULL,
    tenant_id UUID,
    parent_revision_id UUID,
    revision_number BIGINT NOT NULL,
    content_json JSONB,
    content_object_ref VARCHAR(1000),
    content_hash VARCHAR(128) NOT NULL,
    schema_id VARCHAR(255) NOT NULL,
    schema_version VARCHAR(64) NOT NULL,
    designer_plugin_id VARCHAR(255) NOT NULL,
    designer_plugin_version VARCHAR(64) NOT NULL,
    dependency_snapshot_hash VARCHAR(128),
    change_summary TEXT,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_by UUID NOT NULL
);
```

---

## 131. Outbox Table Example

```sql
CREATE TABLE studio_outbox_event (
    outbox_event_id UUID PRIMARY KEY,
    aggregate_type VARCHAR(128) NOT NULL,
    aggregate_id UUID NOT NULL,
    tenant_id UUID,
    event_type VARCHAR(255) NOT NULL,
    event_version INTEGER NOT NULL,
    payload_json JSONB NOT NULL,
    correlation_id VARCHAR(128),
    causation_id VARCHAR(128),
    occurred_at TIMESTAMP WITH TIME ZONE NOT NULL,
    publication_status VARCHAR(32) NOT NULL,
    published_at TIMESTAMP WITH TIME ZONE,
    attempt_count INTEGER NOT NULL DEFAULT 0
);
```

---

# Part XXX — Service Extraction Readiness

---

## 132. Initial Modular Backend

The initial Studio backend may use one PostgreSQL database with schemas or module-owned tables.

Logical ownership shall remain explicit.

---

## 133. Extraction Candidates

Potential future service boundaries include:

- Workspace and Artifact Service;
- Validation Service;
- Registry Service;
- Review and Approval Service;
- Publication Service;
- Preview Service.

---

## 134. Extraction Rules

Extraction requires:

- clear table ownership;
- no cross-module direct writes;
- stable APIs;
- event contracts;
- migration plan;
- independent operational need.

---

## 135. Cross-Module Reads

Cross-module reads should use:

- application APIs;
- read models;
- events;
- controlled repository interface within a modular monolith.

Unrestricted table joins across ownership boundaries should be avoided.

---

# Part XXXI — Testing Strategy

---

## 136. Data Test Categories

- repository tests;
- tenant-isolation tests;
- unique-constraint tests;
- optimistic-concurrency tests;
- immutable-revision tests;
- approval-binding tests;
- hash tests;
- dependency-integrity tests;
- outbox tests;
- object-reference tests;
- retention tests;
- migration tests;
- restore tests;
- performance tests.

---

## 137. Testcontainers

Testcontainers should be used for:

- PostgreSQL integration tests;
- migration tests;
- transaction tests;
- JSONB behavior;
- index tests;
- outbox tests.

---

## 138. Volume Tests

Volume tests should include:

- many tenants;
- many artifacts;
- deep revision history;
- large dependency graphs;
- large review queues;
- high autosave rate;
- bulk migration;
- package creation.

---

## 139. Negative Isolation Tests

Tests shall attempt:

- reading another tenant’s draft;
- attaching another tenant’s dependency;
- loading another tenant’s preview;
- approving another tenant’s artifact;
- cross-tenant search;
- cross-tenant object reference;
- cache leakage.

---

## 140. Architecture Fitness Functions

Automated controls should verify:

- every tenant-scoped table has tenant ID;
- every revision is immutable;
- every draft current pointer resolves;
- every approval hash matches its revision;
- every publication request references passing validation;
- every package has a hash;
- every object reference has metadata;
- every outbox event has publication status;
- no runtime service credential can read draft tables;
- no secret values appear in artifact content;
- search projections are rebuildable;
- database migrations are versioned;
- every registry version is immutable.

---

# Part XXXII — Risks and Trade-Offs

---

## 141. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| DATA-001 | Artifact content stored only as opaque JSON | Weak governance | Relational lifecycle plus schema validation |
| DATA-002 | Too many relational tables per artifact type | Slow evolution | Shared artifact model and JSONB |
| DATA-003 | Draft and runtime data share access path | Production risk | Separate stores and credentials |
| DATA-004 | Autosave creates uncontrolled growth | Storage and performance | Retention and compaction policy |
| DATA-005 | Approval is not hash-bound | Unauthorized publication | Immutable approval evidence |
| DATA-006 | Search becomes authoritative | Inconsistent behavior | Rebuildable projection rule |
| DATA-007 | Object reference exists but object is missing | Evidence loss | Integrity reconciliation |
| DATA-008 | Tenant ID omitted from association table | Cross-tenant leak | Schema fitness functions |
| DATA-009 | Large JSONB indexes cause write overhead | Performance degradation | Selective extraction |
| DATA-010 | Publication coordination leaves partial state | Ambiguous package status | Durable workflow and idempotency |
| DATA-011 | Direct SQL repair bypasses domain logic | Corruption | Service-owned repair commands |
| DATA-012 | Registry data drifts from packages | Runtime incompatibility | Hashes and reconciliation |

---

## 142. Trade-Offs

### 142.1 JSONB versus Fully Normalized Content

JSONB supports evolving artifact types.

Normalization improves querying and constraints.

The architecture uses normalized governance fields and JSONB for artifact-specific content.

### 142.2 Single Database versus Multiple Databases

A single initial database simplifies delivery.

Logical ownership and controlled access preserve future extraction.

### 142.3 Revision Granularity versus Storage Cost

Frequent revisions improve recovery and collaboration.

Retention policies distinguish transient autosaves from durable revisions.

### 142.4 Relational Dependency Graph versus Graph Database

Relational storage is sufficient initially.

A derived graph projection may be introduced if impact-analysis complexity justifies it.

---

# Part XXXIII — Decisions Confirmed

---

## 143. Product Studio Data Decisions

This document confirms:

1. PostgreSQL is the authoritative store for Product Studio lifecycle and governance data.
2. Artifact-specific content may use JSONB.
3. Large packages and evidence use object storage.
4. Draft revisions are append-only.
5. Published packages are immutable.
6. Runtime never reads Product Studio draft tables.
7. Validation and approval bind to exact content hashes.
8. Dependencies are stored explicitly and locked at publication.
9. Search and reporting are derived projections.
10. Tenant identity is explicit in every tenant-scoped record.
11. Optimistic concurrency protects mutable aggregates.
12. A transactional outbox supports reliable events.
13. Flyway or Liquibase manages database schema changes.
14. Product Studio may begin as a modular backend with clear table ownership.
15. Retention, archival, backup, and restore are first-class data concerns.

---

# Part XXXIV — Follow-On Documents

---

## 144. Planned Documents

The next Product Studio documents are:

1. `product-studio/10-studio-api-contracts.md`
2. `product-studio/11-studio-frontend-architecture.md`
3. `product-studio/12-studio-test-strategy.md`
4. `product-studio/13-studio-delivery-roadmap.md`

---

# Part XXXV — Review and Approval

---

## 145. Review Questions

1. Are data ownership boundaries explicit?
2. Are workspace and artifact entities sufficient?
3. Is draft and revision modeling safe?
4. Is JSONB use appropriately constrained?
5. Are validation and approval evidence models complete?
6. Is the registry model extensible?
7. Are dependency snapshots and locks clear?
8. Is preview retention safe?
9. Is publication coordination modeled correctly?
10. Are activation requests separated from activation ownership?
11. Are overlays and migrations non-destructive?
12. Are object references governed?
13. Is the outbox model sufficient?
14. Are search and reporting clearly derived?
15. Are indexes tenant-aware?
16. Are security and classification sufficient?
17. Are concurrency and transaction boundaries clear?
18. Are retention and recovery complete?
19. Are migration and testing strategies practical?
20. Are service-extraction boundaries preserved?

---

## 146. Approval Criteria

This document may move from `Draft` to `Review` when:

- ownership, workspace, artifact, draft, revision, validation, review, registry, dependency, preview, publication, activation, overlay, migration, documentation, event, search, indexing, tenancy, security, concurrency, retention, recovery, migration, observability, and testing models are accepted.

This document may move from `Review` to `Approved` when:

- Product Studio Data Architect approves;
- Enterprise Platform Architect approves;
- Product Studio Architect approves;
- Security Architect approves;
- Database Engineering Owner approves;
- Metadata Architect approves;
- Operations Architect approves;
- preliminary schema ownership is assigned;
- database migration tooling is selected;
- initial retention classes are approved;
- required data-model ADRs are accepted.

---

## 147. References

### 147.1 Repository References

- [`01-studio-vision.md`](./01-studio-vision.md)
- [`02-studio-logical-architecture.md`](./02-studio-logical-architecture.md)
- [`03-artifact-model.md`](./03-artifact-model.md)
- [`04-designer-plugin-contract.md`](./04-designer-plugin-contract.md)
- [`05-component-registry.md`](./05-component-registry.md)
- [`06-preview-and-simulation.md`](./06-preview-and-simulation.md)
- [`07-publication-and-promotion.md`](./07-publication-and-promotion.md)
- [`08-studio-security-model.md`](./08-studio-security-model.md)
- foundation and architecture documents listed in Section 2;
- `10-studio-api-contracts.md`;
- `11-studio-frontend-architecture.md`;
- `12-studio-test-strategy.md`.

### 147.2 External References

- PostgreSQL
- JSON Schema
- OpenAPI Specification
- Flyway
- Liquibase
- Testcontainers
- Apache Kafka
- Temporal durable-execution principles
- OpenTelemetry
- Domain-Driven Design by Eric Evans
- Designing Data-Intensive Applications by Martin Kleppmann
