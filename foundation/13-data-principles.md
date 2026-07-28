# Data Principles
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the data principles, ownership rules, storage-selection criteria, consistency models, temporal-data practices, lifecycle controls, governance requirements, and operational standards for the Metadata-Driven Enterprise Digital Platform.

Data is owned by bounded contexts and platform capabilities.

The platform shall support:

- authoritative transactional data;
- metadata;
- identity data;
- tenant data;
- workflow state;
- integration state;
- documents and files;
- audit evidence;
- search indexes;
- reporting read models;
- analytical data products;
- artificial-intelligence data where approved.

The architecture shall avoid:

- shared operational databases;
- direct cross-service data access;
- uncontrolled duplication;
- ambiguous ownership;
- undocumented temporal semantics;
- unrestricted reporting against transactional stores;
- hidden personal-data propagation;
- mutable audit history;
- tenant-unaware storage;
- database schemas used as integration contracts.

This document establishes:

- data ownership;
- aggregate consistency;
- database-per-service principles;
- PostgreSQL as the default transactional store;
- MongoDB usage criteria;
- Redis usage boundaries;
- Kafka event data;
- Temporal persistence boundaries;
- object-storage principles;
- search and reporting read models;
- operational and analytical separation;
- temporal modeling;
- schema evolution;
- data classification;
- privacy;
- retention;
- deletion;
- legal hold;
- data residency;
- lineage;
- quality;
- backup;
- restore;
- migration;
- multi-tenancy;
- observability;
- governance;
- testing;
- anti-patterns.

---

## 2. Relationship to Other Foundation Documents

This document is governed by:

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- [`09-metadata-driven-platform-principles.md`](./09-metadata-driven-platform-principles.md)
- [`10-multi-tenancy-principles.md`](./10-multi-tenancy-principles.md)
- [`11-security-principles.md`](./11-security-principles.md)
- [`12-integration-principles.md`](./12-integration-principles.md)

The architecture principles require independent data ownership, PostgreSQL as the default transactional store, explicit temporal modeling, and separation of operational and analytical workloads.

The domain and platform boundary document requires domain services to own authoritative business state.

The multi-tenancy and security documents require tenant isolation, classification, privacy, and protected access.

The integration principles require REST and governed events rather than direct database access.

This document provides the detailed data doctrine for all platform and domain services.

---

## 3. Data Objectives

The data architecture shall provide:

- clear ownership;
- domain integrity;
- tenant isolation;
- privacy;
- traceability;
- temporal correctness;
- controlled duplication;
- recoverability;
- portability;
- schema evolution;
- auditability;
- analytical access without operational coupling;
- long-term maintainability.

---

## 4. Data Principles Summary

| Principle | Statement |
|---|---|
| Service-Owned Data | Each service owns its operational data |
| Database Is Private | Database schemas are implementation details |
| Aggregate Consistency | Immediate consistency remains inside aggregate boundaries |
| Explicit Time | Effective and transaction time are modeled where meaningful |
| PostgreSQL Default | PostgreSQL is the default transactional store |
| Purposeful Polyglot Persistence | Other stores require workload justification |
| Controlled Duplication | Replication is explicit, traceable, and reconstructable |
| Tenant-Aware Storage | Tenant scope is enforced in every stateful capability |
| Operational/Analytical Separation | Reporting and analytics do not depend on unrestricted operational access |
| Classification-Driven Protection | Data sensitivity determines controls |
| Lifecycle Governance | Retention, deletion, archival, and legal hold are explicit |
| Schema Evolution | Migrations are versioned, reversible or forward-recoverable, and tested |
| Recoverability | Backup and restore are validated, not assumed |
| Data Quality Ownership | Producers own quality at the source |
| Lineage and Provenance | Critical data and metadata are traceable to origin and transformation |

---

# Part I — Data Ownership

---

## 5. Service-Owned Data

### 5.1 Normative Statement

Each platform service and domain service SHALL own its operational data.

No service SHALL directly read or write another service’s database.

### 5.2 Ownership Includes

The owning service is responsible for:

- schema;
- migrations;
- credentials;
- access control;
- validation;
- integrity;
- data quality;
- retention;
- archival;
- deletion;
- backup;
- restore;
- API exposure;
- event publication;
- analytical export;
- incident response.

### 5.3 Ownership Diagram

```mermaid
flowchart LR
    Policy["Policy Service"]
    PolicyDB[("Policy Database")]
    Endorsement["Endorsement Service"]
    EndorsementDB[("Endorsement Database")]
    Billing["Billing Service"]
    BillingDB[("Billing Database")]
    Kafka["Kafka"]
    Reporting["Reporting Service"]
    ReadModel[("Reporting Read Model")]

    Policy --> PolicyDB
    Endorsement --> EndorsementDB
    Billing --> BillingDB

    Policy --> Kafka
    Endorsement --> Kafka
    Billing --> Kafka
    Kafka --> Reporting
    Reporting --> ReadModel
```

The reporting read model receives governed data through events or approved data products.

It does not query operational databases directly.

---

## 6. Database Is Not an Integration Contract

Database schemas shall remain private implementation details.

### 6.1 Required Integration Mechanisms

Services shall exchange data through:

- REST APIs;
- Kafka events;
- approved data products;
- controlled batch import or export;
- object references;
- replicated read models.

### 6.2 Prohibited Practices

- cross-service SQL joins;
- shared write access;
- shared ORM entities;
- direct database credentials for consumers;
- database triggers spanning service ownership;
- integration through database views;
- reporting through unrestricted database accounts.

### 6.3 Why

Database coupling prevents:

- independent schema evolution;
- independent deployment;
- independent scaling;
- clear authorization;
- clear ownership;
- controlled compatibility.

---

## 7. Shared Infrastructure versus Shared Ownership

Multiple services may use the same PostgreSQL cluster.

This does not permit shared ownership.

### 7.1 Shared Cluster Requirements

- separate database or schema ownership;
- separate credentials;
- separate migrations;
- restricted privileges;
- service-specific backup and restore procedures where feasible;
- explicit resource limits;
- operational monitoring by service.

### 7.2 Isolation Options

- database per service;
- schema per service;
- separate cluster for high-criticality or high-isolation services.

The choice shall consider:

- scale;
- security;
- tenant model;
- recovery;
- operational cost;
- service criticality.

---

# Part II — Domain and Transactional Consistency

---

## 8. Aggregate Consistency Boundary

An aggregate defines the primary boundary of immediate consistency.

### 8.1 Transaction Scope

A transactional operation should update:

- one aggregate;
- supporting owned records;
- an outbox record;
- audit evidence where transactionally required.

### 8.2 Cross-Aggregate Coordination

Cross-aggregate or cross-service operations shall use:

- application services;
- domain events;
- integration events;
- Temporal workflows;
- compensation;
- reconciliation.

### 8.3 Prohibited Distributed Transaction Assumption

The platform shall not rely on a global transaction spanning independent services.

---

## 9. Transactional Outbox

When a service changes authoritative state and publishes an event, it should use a transactional outbox.

### 9.1 Outbox Data Model

```mermaid
erDiagram
    DOMAIN_AGGREGATE ||--o{ OUTBOX_EVENT : produces

    DOMAIN_AGGREGATE {
        uuid aggregate_id PK
        uuid tenant_id
        bigint version
        string status
        timestamp updated_at
    }

    OUTBOX_EVENT {
        uuid event_id PK
        uuid tenant_id
        string aggregate_type
        uuid aggregate_id
        bigint aggregate_version
        string event_type
        string event_version
        json payload
        string publication_status
        timestamp occurred_at
        timestamp published_at
    }
```

### 9.2 Outbox Requirements

- event ID generated once;
- tenant preserved;
- aggregate version preserved;
- publication retried safely;
- duplicate publication tolerated;
- retention and cleanup defined;
- metrics emitted.

---

## 10. Concurrency Control

Every aggregate shall define concurrency semantics.

### 10.1 Supported Approaches

- optimistic versioning;
- pessimistic locking where justified;
- unique constraints;
- state-transition validation;
- idempotency records;
- compare-and-set behavior.

### 10.2 Optimistic Concurrency

A version field should be used when concurrent updates are possible.

A conflict shall not silently overwrite state.

### 10.3 Conflict Response

Conflict handling may:

- reject with a conflict response;
- reload and retry at application level;
- merge through domain-specific logic;
- route to manual review.

---

## 11. Idempotency Data

Commands and Activities that may be retried shall persist idempotency evidence where business effects matter.

### 11.1 Idempotency Record

May include:

- tenant;
- idempotency key;
- operation;
- caller;
- request hash;
- result reference;
- status;
- created time;
- expiration.

### 11.2 Scope

Idempotency scope shall prevent collisions across:

- tenants;
- operations;
- callers;
- versions.

---

# Part III — Storage Selection

---

## 12. PostgreSQL as Default Transactional Store

### 12.1 Normative Statement

PostgreSQL SHALL be the default operational database for platform and domain services unless another store is justified by workload characteristics.

### 12.2 Appropriate Uses

- aggregates;
- transactions;
- strong constraints;
- relational queries;
- temporal records;
- audit references;
- workflow-related domain records;
- outbox;
- configuration with relational semantics;
- identity and tenant relationships.

### 12.3 PostgreSQL Strengths

- ACID transactions;
- constraints;
- indexing;
- mature tooling;
- JSON support where needed;
- row-level security;
- partitioning;
- backup and recovery;
- ecosystem maturity.

### 12.4 PostgreSQL Design Rules

- use constraints to protect integrity;
- index tenant and business keys;
- avoid uncontrolled JSON for strongly relational data;
- use migrations;
- monitor lock contention;
- define transaction boundaries;
- avoid long-running transactions;
- avoid using one database as enterprise integration.

---

## 13. MongoDB Usage Criteria

MongoDB MAY be used when document-shaped access dominates and relational constraints are not primary.

### 13.1 Appropriate Uses

Potential examples:

- flexible draft editor state;
- document-shaped metadata drafts;
- schema-flexible imported payload staging;
- large nested documents read and written as units;
- content that evolves independently from relational aggregates.

### 13.2 Inappropriate Uses

MongoDB should not be selected merely because:

- schemas may change;
- JSON is convenient;
- developers prefer document APIs;
- relational modeling requires design effort.

### 13.3 Required Justification

A MongoDB service design shall document:

- access patterns;
- document boundaries;
- indexing;
- tenant isolation;
- schema validation;
- migration;
- transaction needs;
- backup;
- restore;
- size growth;
- consistency expectations.

---

## 14. Redis Usage Boundaries

Redis MAY be used for:

- caching;
- rate limiting;
- temporary coordination;
- short-lived distributed locks where carefully designed;
- ephemeral session or token data where approved;
- deduplication acceleration;
- runtime artifact cache.

Redis SHALL NOT silently become the authoritative store for business state.

### 14.1 Redis Requirements

- tenant-aware keys;
- bounded TTL;
- memory policy;
- persistence expectations documented;
- cache miss behavior;
- cache rebuild strategy;
- sensitive-data policy;
- no unbounded key growth.

---

## 15. Object Storage

Object storage shall be used for:

- documents;
- files;
- immutable artifact packages;
- large binary content;
- exports;
- archives;
- generated outputs.

### 15.1 Object Metadata

Objects shall record or reference:

- tenant;
- owner service;
- resource association;
- classification;
- retention;
- content type;
- content hash;
- creation time;
- encryption;
- access policy.

### 15.2 Object Key Design

Example:

```text
tenant/{tenantId}/service/{serviceName}/resource/{resourceId}/object/{objectId}
```

Object keys shall not expose unnecessary personal data.

---

## 16. Search Storage

Search indexes are derived read models.

They shall not be systems of record.

### 16.1 Search Requirements

- rebuildable;
- tenant-aware;
- authorization-aware;
- versioned mapping;
- source lineage;
- delete propagation;
- retention alignment;
- monitored lag.

### 16.2 Search Consistency

Search may be eventually consistent.

The user experience shall not present search results as authoritative when immediate consistency is required.

---

## 17. Temporal Persistence Boundary

Temporal persistence stores workflow execution state.

It does not store authoritative domain state.

### 17.1 Temporal Data Includes

- workflow history;
- task state;
- timers;
- signals;
- retry state;
- search attributes;
- execution metadata.

### 17.2 Domain Data Exclusion

Temporal shall not be the only location for:

- policy state;
- endorsement state;
- billing state;
- claim state;
- approval evidence required by the domain;
- authoritative document ownership.

### 17.3 Search Attribute Restrictions

Sensitive personal data shall not be placed in Temporal search attributes.

Use opaque references.

---

# Part IV — Temporal and Historical Data

---

## 18. Temporal Data Principle

Time shall be modeled explicitly when business meaning depends on:

- when a fact became effective;
- when the platform learned the fact;
- which version was active;
- what was known at a historical point;
- future-dated changes;
- retroactive corrections.

### 18.1 Time Dimensions

The platform should distinguish:

- transaction time;
- effective time;
- recorded time;
- publication time;
- activation time;
- event occurrence time;
- event processing time.

---

## 19. Effective Dating

Effective dating shall be used for:

- product versions;
- policy versions;
- endorsements;
- reference data;
- role assignments;
- tenant configuration;
- metadata activations;
- feature entitlements.

### 19.1 Effective Period Model

```mermaid
classDiagram
    class EffectivePeriod {
        +Instant effectiveFrom
        +Instant effectiveTo
    }

    class VersionedBusinessRecord {
        +UUID recordId
        +UUID tenantId
        +Long version
        +Instant recordedAt
        +EffectivePeriod validity
    }

    VersionedBusinessRecord --> EffectivePeriod
```

### 19.2 Period Rules

- start is inclusive;
- end semantics shall be standardized;
- open-ended periods shall be explicit;
- overlapping periods shall be validated;
- time zone shall be explicit;
- daylight-saving effects shall be considered for local-time rules.

---

## 20. Policy Versioning

Policy data shall support historical reconstruction.

### 20.1 Recommended Model

A policy aggregate may contain or reference immutable policy-version snapshots.

Each version should include:

- policy version ID;
- policy ID;
- tenant;
- effective period;
- creation cause;
- source endorsement or issuance;
- product version;
- coverage snapshot;
- commitment snapshot;
- premium snapshot;
- status;
- content hash where appropriate.

### 20.2 Base and Effective State

The architecture shall distinguish:

- original issued policy;
- subsequent endorsement changes;
- currently effective policy;
- future-effective policy changes;
- historical versions.

---

## 21. Event Time and Processing Time

Kafka events shall record occurrence time.

Consumers may also record processing time.

These values shall not be assumed equal.

### 21.1 Uses

- ordering analysis;
- latency measurement;
- late-event handling;
- reconciliation;
- historical reporting;
- effective-date decisions.

---

# Part V — Data Models and API Contracts

---

## 22. Persistence Models Shall Not Be API Models

Persistence entities shall not be returned directly through REST APIs.

### 22.1 Separation

Use separate models for:

- domain entities;
- persistence records;
- API requests;
- API responses;
- events;
- reporting models;
- search documents.

### 22.2 Rationale

Separation enables:

- schema evolution;
- security filtering;
- compatibility;
- aggregate encapsulation;
- external contract stability.

---

## 23. Domain Identifiers

Identifiers shall be:

- stable;
- opaque where possible;
- tenant-safe;
- non-meaningful unless business meaning is required;
- unique within defined scope.

### 23.1 Business Identifiers

Business identifiers such as policy numbers may be tenant-scoped.

Use composite uniqueness where appropriate.

### 23.2 Technical Identifiers

UUID or other approved opaque identifiers may be used.

Identifier format shall not leak sensitive data.

---

## 24. Nullability and Optionality

Null semantics shall be explicit.

A field may be:

- unknown;
- not applicable;
- not yet collected;
- intentionally removed;
- unavailable due to authorization.

These meanings should not be collapsed into ambiguous null values when business distinction matters.

---

## 25. Monetary Data

Money shall be modeled with:

- amount;
- currency;
- scale;
- rounding rule;
- calculation context.

Floating-point types shall not be used for authoritative monetary values.

### 25.1 Example

```mermaid
classDiagram
    class Money {
        +Decimal amount
        +String currency
    }
```

---

## 26. Date and Time Data

The platform shall distinguish:

- date;
- local date-time;
- instant;
- duration;
- time zone.

### 26.1 Rules

- use UTC instants for system timestamps;
- preserve business time zone where relevant;
- avoid ambiguous local times;
- document truncation and precision;
- avoid implicit server time zone.

---

# Part VI — Schema Evolution and Migrations

---

## 27. Migration Principle

Every persistent schema change shall be versioned and automated through Flyway or Liquibase.

### 27.1 Migration Requirements

- unique version;
- owner;
- description;
- deterministic execution;
- environment testing;
- backup or recovery plan;
- compatibility with current application rollout;
- tenant isolation awareness;
- observability.

### 27.2 Migration Types

- additive;
- backfill;
- transformation;
- constraint introduction;
- index creation;
- column retirement;
- table split;
- tenant migration;
- storage migration.

---

## 28. Expand-and-Contract Pattern

Breaking schema changes should use expand-and-contract.

```mermaid
flowchart LR
    Expand["Add New Schema"]
    DualWrite["Write Old and New"]
    Backfill["Backfill Existing Data"]
    ReadNew["Switch Reads"]
    Validate["Validate"]
    StopOld["Stop Old Writes"]
    Contract["Remove Old Schema Later"]

    Expand --> DualWrite --> Backfill --> ReadNew --> Validate --> StopOld --> Contract
```

### 28.1 Benefits

- safer rolling change;
- rollback support;
- compatibility;
- reduced downtime.

### 28.2 Caution

Dual writes require consistency monitoring.

Event-driven synchronization may be preferable when ownership changes.

---

## 29. Data Backfill

Backfill shall be:

- idempotent;
- resumable;
- observable;
- tenant-aware;
- rate-limited;
- validated;
- reversible or forward-recoverable;
- independent from normal transactions where possible.

### 29.1 Validation

Validate:

- row count;
- checksum;
- business invariants;
- tenant distribution;
- null rates;
- referential integrity;
- sample domain behavior.

---

## 30. Index Migration

Large index changes shall consider:

- lock duration;
- database load;
- deployment window;
- online creation where supported;
- rollback;
- query-plan validation.

---

# Part VII — Data Classification and Privacy

---

## 31. Data Classification

Every data element or dataset shall have a classification.

### 31.1 Suggested Classes

- Public;
- Internal;
- Confidential;
- Restricted;
- Secret.

### 31.2 Classification Attributes

May include:

- personal data;
- financial data;
- health data;
- legal data;
- authentication data;
- business-sensitive data;
- regulatory data;
- model-training eligibility.

---

## 32. Privacy by Design

Privacy shall be addressed during architecture and schema design.

### 32.1 Required Practices

- collect only required data;
- define purpose;
- restrict access;
- minimize duplication;
- mask where possible;
- retain only as required;
- delete when permitted;
- record consent or legal basis where required;
- protect exports;
- avoid personal data in logs and events.

---

## 33. Data Minimization

A service shall not receive complete business objects when only a subset is needed.

### 33.1 Examples

- Notification Service receives recipient and rendered content inputs, not the full policy.
- Search index receives approved searchable fields, not unrestricted records.
- Kafka events carry needed state, not entire database rows.
- AI Gateway receives redacted or minimized context.

---

## 34. Masking and Tokenization

Masking may be applied to:

- user interfaces;
- logs;
- reports;
- support tools;
- lower environments;
- exports.

Tokenization may be used when systems require stable references without direct exposure.

---

## 35. Lower Environment Data

Production data shall not be copied to lower environments without approved protection.

### 35.1 Allowed Approaches

- synthetic data;
- generated data;
- masked data;
- tokenized data;
- minimized samples.

### 35.2 Controls

- approval;
- traceability;
- access restrictions;
- retention;
- deletion;
- re-identification risk assessment.

---

# Part VIII — Retention, Archival, and Deletion

---

## 36. Data Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Active
    Active --> Inactive
    Inactive --> Archived
    Archived --> Deleted
    Active --> LegalHold
    Inactive --> LegalHold
    Archived --> LegalHold
    LegalHold --> Archived
    Deleted --> [*]
```

### 36.1 Lifecycle States

- created;
- active;
- inactive;
- archived;
- legal hold;
- deleted.

---

## 37. Retention Policy

Every dataset shall define:

- owner;
- retention period;
- retention basis;
- start event;
- archival policy;
- deletion method;
- legal-hold behavior;
- backup behavior;
- derived-data behavior;
- audit evidence.

### 37.1 Retention Consistency

Retention shall be aligned across:

- primary database;
- search;
- reporting;
- files;
- documents;
- events;
- audit;
- caches;
- AI stores;
- backups.

---

## 38. Legal Hold

Legal hold shall:

- suspend deletion;
- identify affected resources;
- preserve audit;
- restrict access;
- record reason;
- record authority;
- support release of hold.

A legal hold shall not silently change business state.

---

## 39. Deletion

Deletion shall be:

- authorized;
- policy-driven;
- tenant-aware;
- auditable;
- propagated to derived systems;
- verified.

### 39.1 Deletion Modes

- logical deletion;
- physical deletion;
- anonymization;
- cryptographic deletion;
- archival.

The selected mode shall be justified.

### 39.2 Soft Delete Caution

Soft delete is not equivalent to privacy deletion.

Soft-deleted records remain accessible unless controls enforce exclusion.

---

# Part IX — Data Residency and Sovereignty

---

## 40. Residency

Residency requirements may affect:

- database location;
- object storage;
- backup location;
- event replication;
- search indexes;
- reporting stores;
- AI providers;
- support access.

### 40.1 Residency Metadata

Tenant and dataset profiles shall record:

- approved region;
- prohibited regions;
- replication rules;
- backup rules;
- export restrictions.

### 40.2 Cross-Region Transfer

Cross-region transfer shall require:

- approved purpose;
- authorization;
- encryption;
- audit;
- policy validation;
- tenant-contract validation.

---

# Part X — Operational and Analytical Separation

---

## 41. Operational Data

Operational stores support:

- transactions;
- current state;
- bounded-context queries;
- process execution;
- operational support.

They are optimized for service ownership and transaction integrity.

---

## 42. Analytical Data

Analytical stores support:

- trends;
- aggregations;
- historical analysis;
- business intelligence;
- regulatory reporting;
- artificial-intelligence training where approved.

Analytical data shall be supplied through governed pipelines.

---

## 43. Data Products

A data product shall have:

- owner;
- purpose;
- schema;
- quality objectives;
- lineage;
- access policy;
- refresh policy;
- retention;
- consumer documentation.

### 43.1 Data Product Boundary

A data product is not an unrestricted database replica.

It is a governed consumer contract.

---

## 44. Reporting Read Models

Reporting read models may be built from:

- Kafka events;
- approved extracts;
- service APIs;
- data-product pipelines.

### 44.1 Requirements

- source lineage;
- rebuild capability;
- tenant scope;
- authorization;
- refresh lag;
- retention;
- quality validation.

---

## 45. CQRS Usage

CQRS MAY be used when read and write needs differ materially.

### 45.1 Appropriate Cases

- complex search;
- high-volume queries;
- reporting read models;
- workflow support views;
- metadata catalogues;
- tenant dashboards.

### 45.2 Inappropriate Cases

CQRS shall not be introduced merely to follow a pattern.

It requires:

- clear benefit;
- eventual-consistency handling;
- rebuild strategy;
- monitoring;
- ownership.

---

## 46. Event Sourcing

Event sourcing MAY be used only where justified by strong requirements for:

- complete state history;
- temporal reconstruction;
- audit;
- complex domain evolution.

### 46.1 Required ADR

Event sourcing requires an ADR covering:

- aggregate model;
- event schema;
- versioning;
- snapshotting;
- replay;
- correction;
- privacy deletion;
- operational complexity;
- migration.

The platform does not mandate event sourcing globally.

---

# Part XI — Data Quality

---

## 47. Data Quality Dimensions

- accuracy;
- completeness;
- consistency;
- timeliness;
- validity;
- uniqueness;
- integrity;
- traceability.

### 47.1 Ownership

The producer owns quality at the source.

Consumers may detect issues but shall not silently redefine source truth.

---

## 48. Data Validation

Validation occurs at:

- API boundary;
- domain boundary;
- persistence boundary;
- event boundary;
- mapping boundary;
- analytical ingestion boundary.

### 48.1 Validation Types

- schema;
- type;
- format;
- referential;
- business;
- temporal;
- tenant;
- classification;
- compatibility.

---

## 49. Data Quality Metrics

Potential metrics:

- invalid record rate;
- missing required field rate;
- duplicate rate;
- stale-data rate;
- reconciliation difference;
- failed mapping rate;
- late-event rate;
- unowned dataset count;
- unknown-lineage count.

---

## 50. Reconciliation

Reconciliation is required when:

- money moves;
- external systems are authoritative;
- asynchronous updates may diverge;
- migration occurs;
- batch import occurs;
- replay occurs.

### 50.1 Reconciliation Evidence

- source totals;
- target totals;
- matched count;
- unmatched records;
- correction status;
- tenant;
- time period;
- owner.

---

# Part XII — Lineage and Provenance

---

## 51. Data Lineage

Critical data shall be traceable through:

- source service;
- source aggregate;
- event or API;
- transformation;
- mapping version;
- destination model;
- report or AI use.

### 51.1 Lineage Example

```mermaid
flowchart LR
    PolicyDB["Policy Database"]
    Event["PolicyIssued Event"]
    Mapping["Analytics Mapping v2"]
    DataProduct["Policy Data Product"]
    Report["Portfolio Report"]
    Model["Approved AI Model"]

    PolicyDB --> Event
    Event --> Mapping
    Mapping --> DataProduct
    DataProduct --> Report
    DataProduct --> Model
```

---

## 52. Metadata Provenance

Published metadata shall record:

- author;
- reviewer;
- approver;
- publisher;
- source revision;
- content hash;
- schema version;
- dependency versions;
- tenant scope;
- activation history.

---

## 53. Transformation Provenance

Every significant transformation should record:

- source schema;
- target schema;
- mapping version;
- execution time;
- tenant;
- input reference;
- output reference;
- errors;
- correlation.

---

# Part XIII — Backup and Recovery

---

## 54. Backup Principle

Backups shall be:

- encrypted;
- monitored;
- retained;
- isolated from ordinary service credentials;
- tested through restore;
- aligned with RPO;
- documented.

### 54.1 Backup Scope

May include:

- PostgreSQL;
- MongoDB;
- object storage;
- metadata packages;
- configuration;
- Temporal persistence;
- search snapshots where useful;
- audit stores.

Redis caches normally require rebuild rather than backup unless a specific use case requires persistence.

---

## 55. Recovery Objectives

Every service shall define:

- Recovery Time Objective;
- Recovery Point Objective;
- backup frequency;
- restore sequence;
- dependency sequence;
- verification steps;
- owner.

### 55.1 Service Dependency Recovery

Recovery order may include:

1. identity and secrets;
2. databases;
3. Kafka;
4. Temporal;
5. metadata control plane;
6. runtime services;
7. domain services;
8. search and reporting;
9. integrations;
10. user interfaces.

Actual order shall be documented per environment.

---

## 56. Restore Testing

Restore testing shall verify:

- backup readability;
- schema compatibility;
- tenant integrity;
- business invariants;
- outbox consistency;
- event offset handling;
- workflow references;
- search rebuild;
- object references;
- audit continuity.

### 56.1 Restore Frequency

Critical services shall have scheduled restore exercises.

A successful backup job is not proof of recoverability.

---

## 57. Tenant-Specific Restore

In shared storage models, tenant-specific restore requires a controlled process.

A possible method is:

1. restore backup to temporary isolated storage;
2. extract tenant data;
3. validate dependencies;
4. import through service-controlled logic;
5. rebuild read models;
6. reconcile events;
7. verify tenant isolation;
8. audit.

---

# Part XIV — Data Migration

---

## 58. Migration Principles

Data migration shall be:

- planned;
- versioned;
- idempotent;
- observable;
- tenant-aware;
- validated;
- reversible or forward-recoverable;
- protected by backup;
- documented.

### 58.1 Migration Types

- application schema migration;
- service extraction;
- tenant isolation migration;
- product version migration;
- external-system migration;
- regional migration;
- archive migration;
- database technology migration.

---

## 59. Service Boundary Migration

When data ownership moves from one service to another:

- ownership change shall be explicit;
- source writes shall be controlled;
- migration API or event stream shall be defined;
- duplicate ownership shall be temporary;
- reconciliation shall occur;
- old access shall be revoked;
- ADR shall document the transition.

---

## 60. Tenant Migration

Tenant migration may move:

- database;
- schema;
- storage bucket;
- deployment;
- region;
- isolation tier.

The migration shall coordinate:

- active workflows;
- events;
- integrations;
- scheduled jobs;
- file references;
- search;
- reporting;
- audit.

---

# Part XV — Multi-Tenancy

---

## 61. Tenant-Owned Data

Every tenant-owned record shall include or derive tenant identity.

### 61.1 Shared Database Requirements

- tenant column;
- tenant-aware primary and unique constraints;
- tenant-aware indexes;
- tenant-aware repository APIs;
- tenant-aware queries;
- cross-tenant tests;
- optional row-level security as defense in depth.

### 61.2 Tenant Key Example

```text
UNIQUE (tenant_id, external_reference)
```

---

## 62. Tenant Isolation in Derived Stores

Tenant scope applies to:

- Redis;
- search;
- reports;
- object storage;
- Kafka;
- Temporal;
- backups;
- exports;
- AI datasets.

A derived store shall not weaken the isolation of the source.

---

# Part XVI — APIs and Events

---

## 63. Data Access APIs

Services shall expose task-appropriate REST APIs.

Examples:

```http
GET /api/v1/policies/{policyId}
GET /api/v1/policies?policyNumber=...
POST /api/v1/policies/{policyId}/versions
GET /api/v1/reports/policy-portfolio
POST /api/v1/data-exports
```

### 63.1 Query Controls

- tenant scope;
- authorization;
- pagination;
- filtering limits;
- sorting;
- field-level protection;
- export controls.

---

## 64. Data Events

Data-bearing integration events shall define:

- owner;
- schema;
- version;
- tenant;
- occurrence time;
- source aggregate;
- aggregate version;
- classification;
- retention;
- consumer guidance.

### 64.1 Sensitive Data

Events shall minimize sensitive payloads.

Consumers shall preserve classification and retention.

---

# Part XVII — Observability

---

## 65. Database Metrics

- connection usage;
- query latency;
- transaction latency;
- deadlocks;
- lock waits;
- cache hit ratio;
- storage growth;
- replication health where applicable;
- backup status;
- restore validation;
- migration status.

---

## 66. Data Pipeline Metrics

- event lag;
- ingestion rate;
- failed transformations;
- duplicate rate;
- late-event rate;
- reconciliation differences;
- data-quality failures;
- lineage gaps.

---

## 67. Tenant Data Metrics

Where appropriate:

- storage by tenant;
- growth by tenant;
- query volume by tenant;
- export volume;
- deletion status;
- backup scope;
- noisy-neighbor indicators.

Access to tenant metrics shall be controlled.

---

# Part XVIII — Testing

---

## 68. Data Testing

Required tests may include:

- repository tests;
- migration tests;
- constraint tests;
- tenant-isolation tests;
- optimistic-concurrency tests;
- idempotency tests;
- outbox tests;
- restore tests;
- data-quality tests;
- mapping tests;
- retention tests;
- deletion tests;
- legal-hold tests.

### 68.1 Testcontainers

Testcontainers should be used to test against real infrastructure components such as:

- PostgreSQL;
- MongoDB;
- Redis;
- Kafka;
- object storage where supported.

---

## 69. Migration Testing

Migrations shall be tested for:

- clean installation;
- upgrade from supported versions;
- retry behavior;
- tenant-scale execution;
- data preservation;
- rollback or forward-fix;
- application compatibility.

---

## 70. Privacy Testing

Privacy tests shall verify:

- field masking;
- export controls;
- deletion propagation;
- search removal;
- log redaction;
- lower-environment masking;
- tenant isolation;
- legal-hold behavior.

---

# Part XIX — Deployment and Operations

---

## 71. Docker Compose Data Services

Docker Compose may include:

- PostgreSQL;
- MongoDB;
- Redis;
- Kafka;
- Temporal persistence;
- object storage;
- search;
- backup utilities.

### 71.1 Volume Management

Volumes shall define:

- owner;
- mount path;
- backup policy;
- encryption;
- capacity;
- cleanup;
- restore.

### 71.2 Production-Like Use

Initial controlled production-like Compose deployments shall document:

- host storage;
- redundancy;
- backup;
- restore;
- monitoring;
- capacity;
- patching;
- maintenance;
- failure recovery.

---

## 72. Database Change Operations

Operational procedures shall cover:

- migration execution;
- migration failure;
- index creation;
- backup before high-risk change;
- connection draining;
- rollback;
- post-migration validation;
- tenant-specific failure.

---

# Part XX — Governance

---

## 73. Data Ownership Roles

Each dataset shall identify:

- Business Owner;
- Domain Owner;
- Data Owner;
- Technical Owner;
- Data Steward;
- Security Reviewer;
- Privacy Reviewer where required;
- Operational Owner.

---

## 74. Data Catalogue

The data catalogue should record:

- dataset name;
- owner;
- purpose;
- source;
- schema;
- classification;
- tenant model;
- retention;
- residency;
- lineage;
- quality objectives;
- consumers;
- access method;
- support status.

---

## 75. Data Review Questions

Every service design shall answer:

1. What data does the service own?
2. What aggregate boundaries exist?
3. Which store is selected and why?
4. How is tenant scope enforced?
5. What consistency is required?
6. How is concurrency handled?
7. How are events published reliably?
8. What temporal semantics exist?
9. What classification applies?
10. What retention applies?
11. What deletion applies?
12. What legal-hold behavior applies?
13. How is data exported?
14. How is analytical access provided?
15. What lineage is recorded?
16. What quality metrics exist?
17. How is backup performed?
18. How is restore validated?
19. How are migrations executed?
20. Does any consumer access the database directly?

---

## 76. Data Fitness Functions

Automated controls should verify:

- migration files present;
- service-specific credentials;
- no cross-service database dependency;
- tenant column or isolation strategy;
- tenant-aware unique constraints;
- outbox presence where required;
- optimistic versioning where required;
- schema compatibility;
- sensitive-log scanning;
- retention metadata;
- backup monitoring;
- restore exercise evidence;
- data-catalogue entry;
- no authoritative business state in Redis;
- no reporting access to operational schemas.

---

# Part XXI — Anti-Patterns

---

## 77. Prohibited Data Anti-Patterns

### 77.1 Shared Enterprise Database

One database shared by all services as a common model is prohibited.

### 77.2 Database Integration

Direct SQL integration across services is prohibited.

### 77.3 Reporting on Production Schemas

Unrestricted reporting against service databases is prohibited.

### 77.4 Redis as System of Record

Redis shall not become authoritative without explicit architecture approval.

### 77.5 Uncontrolled JSON Storage

Strongly structured domain data shall not be hidden in ungoverned JSON documents.

### 77.6 Missing Temporal Semantics

Effective dates shall not be inferred from update timestamps.

### 77.7 Mutable History

Historical business versions shall not be overwritten.

### 77.8 Soft Delete as Complete Deletion

Soft delete alone shall not satisfy privacy deletion.

### 77.9 Production Data in Development

Unprotected production data shall not be copied to lower environments.

### 77.10 Tenantless Cache or Index

Tenant-owned data shall not be stored in unscoped caches or indexes.

### 77.11 Event Payload as Database Row

Events shall not expose persistence structures directly.

### 77.12 Backup Without Restore Test

Backup success shall not be treated as proof of recovery.

---

# Part XXII — Advantages

---

## 78. Advantages

### 78.1 Clear Ownership

Every dataset has an accountable service and team.

### 78.2 Independent Evolution

Service schemas can evolve without direct consumer breakage.

### 78.3 Stronger Integrity

Aggregates, constraints, concurrency, and idempotency protect business state.

### 78.4 Better Auditability

Temporal models and lineage enable historical reconstruction.

### 78.5 Better Tenant Safety

Tenant scope is enforced across all stores.

### 78.6 Better Analytics

Analytical workloads use governed read models and data products.

### 78.7 Better Recovery

Backup and restore are explicit and testable.

---

# Part XXIII — Limitations and Trade-Offs

---

## 79. Limitations

### 79.1 More Data Duplication

Read models and data products intentionally duplicate data.

### 79.2 Eventual Consistency

Derived stores may lag behind authoritative state.

### 79.3 Migration Complexity

Independent services require coordinated compatibility planning.

### 79.4 Analytical Pipeline Cost

Governed analytics requires additional infrastructure.

### 79.5 Tenant Restore Complexity

Shared databases complicate tenant-specific recovery.

### 79.6 Historical Storage Growth

Immutable versions and audit evidence increase storage.

---

## 80. Trade-Off Matrix

| Decision | Benefit | Cost |
|---|---|---|
| Service-owned database | Autonomy | More integration work |
| PostgreSQL default | Consistency and maturity | Less specialized optimization |
| MongoDB by justification | Document flexibility | More operational diversity |
| Derived read models | Query performance | Eventual consistency |
| Immutable history | Auditability | Storage growth |
| Database per tenant | Isolation | Fleet management |
| Event sourcing by exception | Full history | High complexity |
| Strong retention controls | Compliance | Operational overhead |

---

# Part XXIV — Risks

---

## 81. Data Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| DATA-001 | Shared database coupling | Loss of autonomy | Service-owned schemas and credentials |
| DATA-002 | Missing tenant predicate | Data breach | Central enforcement and tests |
| DATA-003 | Lost event after commit | Inconsistent consumers | Transactional outbox |
| DATA-004 | Concurrent overwrite | Data corruption | Versioning and conflict handling |
| DATA-005 | Unbounded JSON | Weak governance | Typed schemas |
| DATA-006 | Reporting load on transactions | Performance degradation | Read models |
| DATA-007 | Incomplete deletion | Compliance failure | Full lifecycle inventory |
| DATA-008 | Untested restore | Extended outage | Scheduled restore tests |
| DATA-009 | Temporal ambiguity | Incorrect historical behavior | Explicit effective and transaction time |
| DATA-010 | Production data in lower environment | Privacy breach | Synthetic or masked data |
| DATA-011 | Missing lineage | Untrusted analytics | Provenance and catalogue |
| DATA-012 | Redis authoritative use | Data loss | Cache-only policy |

---

# Part XXV — Future Extensions

---

## 82. Future Extensions

Future revisions may add:

- data mesh operating model;
- domain data products;
- automated lineage;
- privacy-enhancing technology;
- tenant-specific encryption keys;
- data clean rooms;
- regional replication;
- active-active data architecture;
- archival tiers;
- advanced temporal databases;
- policy-based retention automation;
- AI training-data governance;
- feature-store principles;
- cluster-based database operations.

---

## 83. Open Questions

1. Which services require separate PostgreSQL databases?
2. Which services may share a PostgreSQL cluster?
3. Which use cases justify MongoDB?
4. Which Redis persistence mode is required?
5. Which object-storage implementation will be selected?
6. Which search technology will be selected?
7. Which reporting and analytical architecture will be selected?
8. Which services require temporal policy versioning first?
9. What are the retention periods for insurance records?
10. Which datasets require legal-hold support?
11. What data-classification model will be adopted?
12. What tenant isolation tier applies to each service?
13. Which database migration tool will be standardized?
14. Which outbox implementation will be standardized?
15. What backup and restore objectives apply to each service?
16. Which data products are required for the first release?
17. How will deletion propagate to Kafka-derived stores?
18. Which services may use CQRS?
19. Does any bounded context justify event sourcing?
20. Which data fitness functions must block release?

---

## 84. References

### 84.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- [`09-metadata-driven-platform-principles.md`](./09-metadata-driven-platform-principles.md)
- [`10-multi-tenancy-principles.md`](./10-multi-tenancy-principles.md)
- [`11-security-principles.md`](./11-security-principles.md)
- [`12-integration-principles.md`](./12-integration-principles.md)
- `14-cloud-native-principles.md`
- `15-ai-readiness-principles.md`
- `17-governance-model.md`

### 84.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Designing Data-Intensive Applications by Martin Kleppmann
- Enterprise Integration Patterns by Gregor Hohpe and Bobby Woolf
- Software Architecture: The Hard Parts by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani
- PostgreSQL documentation concepts
- MongoDB architecture concepts
- Redis architecture concepts
- Apache Kafka design principles
- Temporal durable-execution principles
- Flyway and Liquibase migration concepts
- Docker Compose Specification
- OpenTelemetry

---

## 85. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- service-owned data is accepted;
- direct cross-service database access is prohibited;
- aggregate consistency rules are accepted;
- PostgreSQL is accepted as the default transactional store;
- MongoDB and Redis usage criteria are accepted;
- temporal modeling principles are accepted;
- operational and analytical separation is accepted;
- classification, retention, deletion, and residency principles are accepted;
- backup and restore principles are accepted;
- migration and schema-evolution principles are accepted;
- anti-patterns are accepted.

This document may move from `Review` to `Approved` when:

- initial storage selections are made;
- database ownership is assigned;
- migration tooling is selected;
- outbox standard is approved;
- classification and retention policies are approved;
- backup and recovery objectives are assigned;
- first analytical data products are defined;
- required data fitness functions are implemented or scheduled.
