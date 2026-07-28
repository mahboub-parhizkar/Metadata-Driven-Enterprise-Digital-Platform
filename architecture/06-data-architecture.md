# Data Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-006  
Owner: Data Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the data architecture of the Metadata-Driven Enterprise Digital Platform.

It establishes how operational, metadata, workflow, integration, analytical, audit, document, cache, search, and AI-related data are owned, stored, exchanged, protected, evolved, retained, restored, and governed.

The data architecture is based on the principle that data ownership follows bounded-context and service ownership.

The platform shall not use one shared enterprise database as the integration mechanism between services.

This document defines:

- data ownership;
- data domains;
- transactional data;
- metadata data;
- workflow data;
- event data;
- derived data;
- analytical data products;
- document and file data;
- tenant isolation;
- data classification;
- lineage;
- retention;
- deletion;
- migrations;
- consistency;
- quality;
- backup and restore;
- data access;
- data governance;
- data risks and decisions.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- [`05-security-architecture.md`](./05-security-architecture.md)

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/07-domain-platform-boundaries.md`](../foundation/07-domain-platform-boundaries.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/12-integration-principles.md`](../foundation/12-integration-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/14-cloud-native-principles.md`](../foundation/14-cloud-native-principles.md)
- [`../foundation/15-ai-readiness-principles.md`](../foundation/15-ai-readiness-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

---

## 3. Audience

Primary readers include:

- data architects;
- enterprise and platform architects;
- domain architects;
- backend engineers;
- database engineers;
- integration engineers;
- analytics engineers;
- AI engineers;
- security and privacy teams;
- operations engineers;
- QA engineers;
- governance reviewers.

---

## 4. Scope

### 4.1 In Scope

- logical data ownership;
- data categories;
- transactional storage;
- metadata storage;
- event and workflow data;
- derived read models;
- analytical data products;
- tenant-aware storage;
- data classification;
- retention;
- deletion;
- migrations;
- consistency;
- lineage;
- data quality;
- backup and restore;
- operational data access;
- data governance.

### 4.2 Out of Scope

- exact physical schemas for every service;
- exact table definitions;
- exact storage sizing;
- detailed database tuning;
- final cloud-provider storage selection;
- complete regulatory mappings;
- detailed analytics implementation;
- final enterprise data-platform design.

---

## 5. Data Architecture Objectives

The data architecture shall:

1. Assign an authoritative owner to every critical dataset.
2. Keep service databases private.
3. Preserve tenant isolation.
4. Use PostgreSQL as the default transactional store.
5. Use MongoDB only where justified.
6. Treat Redis, search, reporting, and AI indexes as derived.
7. Preserve exact metadata versions.
8. Support event-driven propagation.
9. Support durable workflow execution without confusing workflow history with domain state.
10. Provide data lineage.
11. Support retention and deletion.
12. Support backup and restore.
13. Enable analytical use without coupling analytics to operational databases.
14. Support future domains without redesigning the platform kernel.
15. Protect sensitive data.
16. Make data quality measurable.
17. Support controlled migration and evolution.

---

# Part I — Data Principles

---

## 6. Core Data Principles

| Principle | Statement |
|---|---|
| Data Has an Owner | Every authoritative dataset belongs to one service or bounded context |
| Database per Service | Services do not share operational schemas |
| APIs and Events Integrate | Data is exchanged through contracts, not cross-database queries |
| Tenant Context Is Mandatory | Tenant-aware data includes trusted tenant identity |
| Derived Data Is Rebuildable | Search, reporting, caches, and AI indexes are not authoritative |
| Published Metadata Is Immutable | Published artifact versions are never edited |
| Workflow State Is Not Domain State | Temporal history coordinates work but does not replace business records |
| Data Is Classified | Protection matches data sensitivity |
| Data Is Minimized | Stores and messages contain only necessary information |
| Lineage Is Preserved | Derived data can be traced to authoritative sources |
| Deletion Propagates | Deletion and retention apply to derived stores |
| Migrations Are Owned | Each service owns its schema and migration lifecycle |
| Analytics Is Governed | Analytical consumers use data products, events, or approved extracts |
| Quality Is Measured | Critical data has explicit quality expectations |
| Backup Is Verified | Recovery capability is tested, not assumed |

---

# Part II — Data Domain Model

---

## 7. Data Categories

```mermaid
flowchart TB
    Operational["Operational Transactional Data"]
    Metadata["Design-Time and Published Metadata"]
    Workflow["Workflow and Task Data"]
    Events["Event and Outbox Data"]
    Content["Documents and Files"]
    Derived["Search, Cache, and Reporting Data"]
    Analytics["Analytical Data Products"]
    Audit["Audit and Compliance Data"]
    AI["AI Execution, Retrieval, and Evaluation Data"]

    Operational --> Events
    Operational --> Derived
    Operational --> Analytics
    Metadata --> Derived
    Metadata --> AI
    Workflow --> Audit
    Events --> Derived
    Events --> Analytics
    Content --> AI
    Operational --> Audit
    AI --> Audit
```

---

## 8. Operational Transactional Data

Operational transactional data includes:

- tenant;
- identity;
- party;
- proposal;
- underwriting;
- policy;
- endorsement;
- claim;
- billing;
- collections;
- renewal;
- cancellation;
- integration operation state;
- notification state;
- document metadata.

Characteristics:

- authoritative;
- transactionally consistent within service boundary;
- tenant-aware;
- versioned where business history matters;
- protected by service authorization;
- changed only through owning service.

---

## 9. Metadata Data

Metadata data includes:

- drafts;
- artifact definitions;
- schemas;
- dependencies;
- validations;
- test cases;
- review records;
- publication packages;
- activation records;
- tenant overlays;
- component definitions;
- prompt and model policy artifacts.

Metadata data is split into:

1. mutable design-time data;
2. immutable published data;
3. runtime activation data.

These stores have different access and availability requirements.

---

## 10. Workflow Data

Workflow data includes:

- Temporal workflow history;
- task queues;
- Activity state;
- timers;
- signals;
- human-task references;
- workflow version markers.

Workflow history is authoritative for workflow execution.

It is not authoritative for final domain state.

Domain services store business workflow status required for business queries and reporting.

---

## 11. Event Data

Event data includes:

- outbox records;
- Kafka event records;
- consumer offsets;
- dead-letter records;
- replay evidence;
- deduplication records.

Events represent completed facts.

They shall not become mutable business records.

---

## 12. Content Data

Content data includes:

- uploaded files;
- generated documents;
- signatures;
- archived documents;
- immutable metadata packages;
- export files.

Content is normally stored in object storage.

Metadata and business associations remain in owning services.

---

## 13. Derived Data

Derived data includes:

- Redis caches;
- search indexes;
- reporting read models;
- operational dashboards;
- projections;
- denormalized query models;
- AI vector indexes.

Derived stores shall be rebuildable or reconstructable from authoritative data and events.

---

## 14. Analytical Data

Analytical data includes:

- portfolio measures;
- financial reporting data;
- claims analytics;
- operational performance data;
- regulatory reporting data;
- approved machine-learning datasets;
- historical snapshots.

Analytical data shall be delivered as governed data products or approved extracts.

---

## 15. Audit Data

Audit data includes:

- actor;
- service;
- tenant;
- action;
- resource;
- timestamp;
- decision context;
- metadata version;
- model version;
- workflow reference;
- result.

Audit data is append-oriented and protected.

---

# Part III — Data Ownership

---

## 16. Ownership Model

Every dataset shall have:

- Business Owner;
- Domain Owner;
- Data Owner;
- Data Steward;
- Technical Owner;
- Security Classification;
- Retention Policy;
- Quality Objectives;
- Access Contract;
- Backup or Rebuild Strategy.

---

## 17. Authoritative Ownership Matrix

| Data | Authoritative Owner |
|---|---|
| Identity User | Identity Platform |
| Tenant | Tenant Management |
| Business Person | Party Context |
| Product metadata draft | Metadata Design-Time |
| Published metadata package | Metadata Publication Capability |
| Activation state | Activation Registry |
| Proposal | Proposal Context |
| Underwriting case | Underwriting Context |
| Policy | Policy Context |
| Endorsement | Endorsement Context |
| Claim | Claims Context |
| Billing obligation | Billing Context |
| Collection case | Collections Context |
| Workflow execution history | Temporal |
| Business workflow status | Owning domain |
| Connector definition | Integration Hub |
| Mapping artifact | Integration Hub |
| Notification delivery state | Notification Service |
| Document metadata | Document Service and owning-domain reference |
| File object metadata | File Service |
| Audit record | Audit Service |
| Search index | Search Service, derived |
| Reporting model | Reporting or data-product owner, derived |
| AI execution record | AI Gateway |
| AI knowledge index | AI Knowledge Service, derived |

---

## 18. Ownership Boundary Rules

A service shall not:

- update another service’s database;
- create foreign keys into another service’s schema;
- rely on another service’s internal table structure;
- use another service’s database as a query API;
- copy sensitive data without purpose and governance.

A service may store:

- opaque external resource IDs;
- denormalized display fields;
- derived local projections;
- integration references.

Such copies require lineage and refresh rules.

---

# Part IV — Transactional Data Architecture

---

## 19. PostgreSQL as Default

PostgreSQL is the default store for:

- aggregates;
- transactional state;
- outbox;
- configuration registries;
- audit indexes;
- workflow-support records;
- service-owned operational data.

Reasons include:

- transactional consistency;
- mature indexing;
- relational constraints;
- JSON support where appropriate;
- migration tooling;
- operational maturity.

---

## 20. MongoDB Use

MongoDB may be used when justified by:

- highly variable document structure;
- document retrieval patterns;
- write patterns unsuitable for relational modeling;
- isolated capability ownership;
- operational readiness.

MongoDB shall not be selected merely because data is represented as JSON.

The decision requires an ADR.

---

## 21. Aggregate Persistence

Aggregates should be persisted with:

- stable ID;
- tenant ID;
- aggregate version;
- status;
- created time;
- updated time;
- effective dates where relevant;
- audit references.

Persistence models need not be identical to API models or domain models.

---

## 22. Optimistic Concurrency

Critical aggregate updates shall use optimistic concurrency.

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant Service
    participant DB

    Client->>Service: Update aggregate with expected version
    Service->>DB: Update where version equals expected version

    alt Version matches
        DB-->>Service: Updated
        Service-->>Client: New version
    else Version conflict
        DB-->>Service: No row updated
        Service-->>Client: Concurrency conflict
    end
```

---

## 23. Transaction Boundary

A service transaction may atomically update:

- aggregate state;
- service-owned dependent records;
- outbox event;
- audit reference where locally owned.

It shall not include another service’s database transaction.

---

## 24. Outbox Data

Outbox records should include:

- outbox ID;
- aggregate ID;
- tenant ID;
- event type;
- event version;
- payload;
- correlation;
- creation time;
- publication state;
- retry count.

Outbox retention shall be defined.

---

# Part V — Metadata Data Architecture

---

## 25. Metadata Store Separation

Metadata storage should distinguish:

- draft workspace;
- schema registry;
- artifact registry;
- dependency graph;
- immutable package store;
- activation registry;
- runtime cache;
- test and validation evidence.

---

## 26. Draft Workspace

Draft data may support:

- revisions;
- branches;
- comments;
- author;
- locks;
- merge;
- validation state;
- review state.

Draft data is mutable.

It is never read by production runtime.

---

## 27. Published Package Store

Published packages shall be:

- immutable;
- content-addressable or content-hashed;
- versioned;
- dependency-locked;
- tenant-scoped where required;
- recoverable;
- auditable.

Object storage is suitable for package content.

Relational storage is suitable for package registry and lineage.

---

## 28. Activation Registry

The Activation Registry maps runtime context to exact package version.

It may include:

- environment;
- tenant;
- artifact;
- package version;
- effective dates;
- channel;
- locale;
- rollout group;
- overlay version;
- activation status.

---

## 29. Metadata Dependency Graph

The dependency graph records relationships such as:

- product to form;
- form to field;
- workflow to decision;
- document to template fragment;
- connector to mapping;
- prompt to model policy.

The graph supports:

- validation;
- impact analysis;
- deprecation;
- migration;
- publication locking.

---

# Part VI — Event and Streaming Data

---

## 30. Event Envelope

A standard event envelope should include:

```text
eventId
eventType
eventVersion
occurredAt
producer
tenantId
correlationId
causationId
aggregateId
aggregateVersion
classification
payload
```

Not every event requires every field, but tenant-scoped events require tenant identity.

---

## 31. Event Schema Governance

Event schemas shall be:

- versioned;
- registered;
- validated;
- owned;
- backward-compatible where required;
- linked to producer and consumers;
- classified;
- documented.

---

## 32. Event Retention

Retention depends on:

- replay need;
- audit need;
- consumer recovery;
- volume;
- legal constraints;
- data sensitivity.

Kafka retention is not a substitute for business-record retention.

---

## 33. Deduplication Data

Deduplication records should include:

- event ID;
- consumer;
- tenant;
- processing time;
- result;
- retention expiry.

Deduplication storage may be relational or otherwise durable.

Redis alone should not be the sole durable deduplication store for critical effects.

---

## 34. Dead-Letter Data

Dead-letter records shall include:

- original event reference;
- tenant;
- consumer;
- failure classification;
- error;
- retry attempts;
- first failure time;
- last failure time;
- owner;
- remediation state;
- replay evidence.

---

# Part VII — Workflow Data

---

## 35. Temporal History

Temporal stores execution history required for deterministic replay.

Workflow history may contain:

- workflow input;
- decisions;
- Activity scheduling;
- Activity results;
- timers;
- signals;
- version markers;
- completion or failure.

Sensitive and large payloads should be referenced rather than embedded.

---

## 36. Domain Workflow Status

Domain services should store business-facing status such as:

- requested;
- validating;
- waiting for approval;
- approved;
- rejected;
- completed;
- cancelled.

This status is authoritative for domain queries.

Temporal history remains authoritative for orchestration execution.

---

## 37. Human Task Data

Human tasks may require:

- task ID;
- tenant;
- workflow ID;
- business resource;
- assignment;
- candidate roles;
- due date;
- status;
- decision;
- evidence;
- audit.

Human-task ownership shall be explicit.

---

# Part VIII — Derived Data Architecture

---

## 38. Derived Data Principles

Derived data shall be:

- rebuildable;
- non-authoritative;
- source-linked;
- tenant-aware;
- deletion-aware;
- monitored for freshness;
- versioned where necessary.

---

## 39. Redis

Redis may support:

- immutable metadata cache;
- reference-data cache;
- session state;
- short-lived query cache;
- rate limiting;
- distributed locks where carefully justified.

Redis shall not be used as the only authoritative store for critical business data.

---

## 40. Search Index

Search indexes may contain:

- policy summaries;
- claim summaries;
- document text;
- customer-search projections;
- metadata-search projections.

Search documents shall include:

- tenant;
- source ID;
- source version;
- classification;
- index version;
- update time.

---

## 41. Reporting Read Models

Reporting models may be built from:

- Kafka events;
- scheduled extracts;
- governed service APIs;
- data products.

Reporting models shall not be updated by writing back into operational services.

---

## 42. AI Retrieval Indexes

AI retrieval indexes shall include:

- tenant;
- source ID;
- source version;
- chunk ID;
- classification;
- authorization metadata;
- embedding version;
- index version;
- deletion state.

Retrieved content remains untrusted input to the model.

---

# Part IX — Analytical Data Products

---

## 43. Data Product Definition

A data product shall define:

- purpose;
- owner;
- source systems;
- schema;
- consumers;
- tenant behavior;
- quality objectives;
- freshness;
- retention;
- lineage;
- access policy;
- operational support.

---

## 44. Data Product Flow

```mermaid
flowchart LR
    Services["Operational Services"]
    Events["Kafka Events"]
    Extract["Governed Extracts"]
    Transform["Transformation and Quality"]
    Product["Data Product"]
    BI["Business Intelligence"]
    Regulatory["Regulatory Reporting"]
    ML["Approved Analytics and ML"]

    Services --> Events
    Services --> Extract
    Events --> Transform
    Extract --> Transform
    Transform --> Product
    Product --> BI
    Product --> Regulatory
    Product --> ML
```

---

## 45. Analytical Isolation

Analytical workloads shall be isolated from operational workloads through:

- read models;
- replicas where appropriate;
- extracts;
- event streams;
- separate compute;
- query limits.

---

## 46. Historical Snapshots

Historical reporting may require:

- daily snapshot;
- monthly snapshot;
- policy-term snapshot;
- financial close snapshot;
- regulatory snapshot.

Snapshot ownership and retention shall be explicit.

---

# Part X — Documents and Files

---

## 47. Object Model

An object record should include:

- object ID;
- tenant ID;
- storage location;
- content type;
- size;
- checksum;
- classification;
- owner service;
- business reference;
- retention class;
- encryption status;
- scan status;
- created time.

---

## 48. File Upload Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Initiated
    Initiated --> Uploaded
    Uploaded --> Scanning
    Scanning --> Quarantined
    Scanning --> Available
    Available --> Expired
    Available --> Deleted
    Quarantined --> Deleted
    Expired --> Deleted
    Deleted --> [*]
```

---

## 49. Document Versioning

Generated documents shall record:

- template ID;
- template version;
- metadata version;
- domain resource version;
- generation time;
- locale;
- tenant;
- checksum.

---

## 50. Deletion and Legal Hold

Deletion shall consider:

- retention;
- legal hold;
- regulatory preservation;
- business dispute;
- audit evidence;
- derived copies;
- backups.

Legal hold prevents ordinary deletion until released.

---

# Part XI — Multi-Tenant Data Architecture

---

## 51. Isolation Models

Supported logical isolation models include:

- shared table with tenant discriminator;
- schema per tenant;
- database per tenant;
- dedicated deployment.

The chosen model may vary by service and tenant tier.

---

## 52. Shared Table Controls

A shared-table model requires:

- non-null tenant column;
- tenant-aware primary or unique constraints;
- tenant-aware indexes;
- repository filters;
- query tests;
- tenant-aware migrations;
- tenant-aware backup and export procedures.

---

## 53. Schema-per-Tenant Controls

Schema-per-tenant requires:

- schema registry;
- migration coordination;
- connection routing;
- backup scope;
- monitoring;
- schema-count limits;
- tenant lifecycle automation.

---

## 54. Database-per-Tenant Controls

Database-per-tenant requires:

- provisioning automation;
- credential isolation;
- migration orchestration;
- backup isolation;
- capacity management;
- tenant-routing registry;
- retirement procedure.

---

## 55. Tenant Data Movement

Tenant data export, migration, or deletion requires:

- authorization;
- scope;
- snapshot or consistency point;
- checksum;
- encryption;
- transfer audit;
- import validation;
- source cleanup;
- derived-store updates.

---

# Part XII — Data Classification and Privacy

---

## 56. Data Classification

The platform should use classifications such as:

- Public;
- Internal;
- Confidential;
- Restricted.

Classification shall be attached to:

- fields;
- documents;
- events;
- data products;
- AI knowledge sources;
- exports.

---

## 57. Personal Data

Personal data handling shall define:

- purpose;
- lawful basis where applicable;
- access;
- retention;
- deletion;
- export;
- masking;
- lower-environment use;
- cross-region transfer.

---

## 58. Data Minimization

Services shall avoid storing data merely because it is available.

Data duplication requires a clear purpose.

---

## 59. Pseudonymization and Anonymization

Approved analytics may use:

- pseudonymized identifiers;
- tokenization;
- aggregation;
- anonymization.

Anonymization claims require validation that re-identification risk is acceptably low.

---

# Part XIII — Data Consistency

---

## 60. Consistency Boundaries

Strong consistency applies within a service transaction.

Across services, consistency is normally eventual.

---

## 61. Saga and Workflow Consistency

Long-running cross-service processes use Temporal coordination.

The workflow:

- calls owning services;
- observes outcomes;
- retries technical failures;
- performs compensation where defined;
- does not create distributed database transactions.

---

## 62. Read-Your-Write

A command response should return the authoritative result or version.

Consumers shall not rely immediately on asynchronous search or reporting projections for read-your-write behavior.

---

## 63. Eventual Consistency Communication

User interfaces and APIs should expose:

- processing status;
- projection delay where relevant;
- workflow status;
- stale-data indicators where needed.

---

# Part XIV — Data Migration and Evolution

---

## 64. Migration Ownership

Every service owns:

- schema migrations;
- data migrations;
- rollback or roll-forward strategy;
- compatibility;
- validation;
- operational runbook.

---

## 65. Expand-and-Contract

The preferred migration pattern is:

1. add compatible structure;
2. deploy compatible code;
3. backfill;
4. switch reads and writes;
5. verify;
6. remove old structure later.

---

## 66. Data Backfill

Backfill jobs shall define:

- owner;
- tenant scope;
- batch size;
- retry;
- checkpoint;
- idempotency;
- monitoring;
- rollback or correction;
- completion evidence.

---

## 67. Metadata Migration

Metadata schema evolution may require:

- artifact migration;
- compatibility adapter;
- republishing;
- tenant-overlay migration;
- test regeneration;
- runtime compatibility checks.

Published historical artifacts remain immutable.

---

## 68. Event Schema Evolution

Event changes shall prefer:

- additive fields;
- optional fields;
- compatible defaults;
- parallel versions where necessary.

Breaking changes require consumer migration planning.

---

# Part XV — Data Lineage

---

## 69. Lineage Model

Lineage shall answer:

- where data originated;
- which service owns it;
- which event propagated it;
- which transformation changed it;
- which version was used;
- which data product contains it;
- where it was deleted or retained.

---

## 70. Lineage Chain

```mermaid
flowchart LR
    Source["Authoritative Service Record"]
    Event["Integration Event"]
    Projection["Derived Projection"]
    Product["Data Product"]
    Report["Report or Model"]

    Source --> Event
    Event --> Projection
    Projection --> Product
    Product --> Report
```

---

## 71. Metadata Lineage

Metadata lineage shall include:

- draft revision;
- author;
- reviewer;
- publication version;
- content hash;
- activation;
- runtime execution reference;
- supersession.

---

## 72. AI Lineage

AI lineage shall include:

- use case;
- input classification;
- model;
- prompt;
- knowledge sources;
- output;
- human review;
- final domain action.

---

# Part XVI — Data Quality

---

## 73. Quality Dimensions

Data quality dimensions include:

- completeness;
- accuracy;
- validity;
- uniqueness;
- consistency;
- timeliness;
- integrity;
- traceability.

---

## 74. Quality Ownership

The authoritative owner defines quality expectations.

Data consumers shall not silently reinterpret poor-quality data.

---

## 75. Quality Controls

Controls may include:

- schema constraints;
- domain validation;
- reference-data validation;
- reconciliation;
- duplicate detection;
- event-consumer checks;
- projection freshness;
- data-product tests;
- anomaly alerts.

---

## 76. Quality Metrics

Examples:

- missing required fields;
- duplicate business keys;
- invalid tenant references;
- failed event transformations;
- projection lag;
- unreconciled payments;
- orphaned file references;
- stale metadata activations;
- failed deletion propagation.

---

# Part XVII — Retention and Deletion

---

## 77. Retention Policy

Every data category shall have:

- retention period;
- legal basis;
- owner;
- archival rule;
- deletion rule;
- legal-hold rule;
- backup behavior;
- derived-store behavior.

---

## 78. Deletion Workflow

```mermaid
flowchart LR
    Request["Authorized Deletion Request"]
    Validate["Validate Identity, Scope, and Hold"]
    Source["Delete or Anonymize Authoritative Data"]
    Events["Publish Deletion Event"]
    Derived["Delete Derived Copies"]
    Content["Delete Files and Documents"]
    AI["Delete Retrieval and AI Copies"]
    Verify["Verify Completion"]
    Audit["Record Evidence"]

    Request --> Validate --> Source --> Events
    Events --> Derived
    Events --> Content
    Events --> AI
    Derived --> Verify
    Content --> Verify
    AI --> Verify
    Verify --> Audit
```

---

## 79. Backup Deletion

Backups may retain deleted data until backup expiry.

The policy shall define:

- backup retention;
- access restriction;
- restoration handling;
- deletion reapplication after restore.

---

# Part XVIII — Backup and Restore

---

## 80. Backup Categories

Backup shall cover:

- PostgreSQL;
- MongoDB where used;
- Temporal persistence;
- object storage;
- metadata registry;
- published packages;
- configuration;
- critical analytical stores where rebuild is impractical.

Redis and search may be rebuilt unless recovery objectives require backup.

---

## 81. Recovery Objectives

Each dataset shall define:

- Recovery Point Objective;
- Recovery Time Objective;
- consistency requirements;
- tenant validation;
- dependency order.

---

## 82. Restore Order

A typical restore order is:

1. tenant and identity dependencies;
2. metadata registry and packages;
3. domain databases;
4. Temporal persistence;
5. object storage;
6. Kafka recovery or event reconciliation;
7. derived stores;
8. caches;
9. smoke tests.

---

## 83. Restore Verification

Restore verification shall check:

- schema version;
- row counts;
- checksums;
- tenant isolation;
- referential integrity;
- outbox consistency;
- workflow references;
- object references;
- event offsets;
- application startup;
- critical journeys.

---

# Part XIX — Data Access

---

## 84. Operational Data Access

Operational access occurs through:

- service REST APIs;
- approved support APIs;
- governed exports;
- approved data products.

Direct database access is limited to authorized operations and administration.

---

## 85. Support Access

Support access shall be:

- tenant-scoped;
- purpose-limited;
- masked where possible;
- read-only by default;
- time-limited;
- audited.

---

## 86. Administrative Access

Database administration requires:

- privileged identity;
- approved network;
- least privilege;
- reason;
- audit;
- change control.

---

## 87. Data Export

Exports shall define:

- requester;
- authorization;
- tenant;
- fields;
- classification;
- format;
- encryption;
- expiry;
- download controls;
- audit.

---

# Part XX — Data Governance

---

## 88. Governance Bodies

Data governance involves:

- Data Governance Council;
- Domain Owners;
- Data Owners;
- Data Stewards;
- Security and Privacy;
- Platform Architecture;
- Operations;
- Analytics Owners.

---

## 89. Data Change Review

Review is required for:

- new critical dataset;
- ownership transfer;
- new sensitive-data copy;
- new analytical export;
- new retention policy;
- new tenant-isolation model;
- new storage technology;
- AI training or evaluation use;
- cross-region transfer.

---

## 90. Data Catalogue

The data catalogue should include:

- dataset;
- owner;
- description;
- schema;
- source;
- consumers;
- classification;
- retention;
- tenant model;
- lineage;
- quality metrics;
- support contact.

---

## 91. Data Fitness Functions

Automated controls should verify:

- service schemas are isolated;
- tenant columns exist where required;
- tenant-aware unique constraints exist;
- migrations are versioned;
- OpenAPI and event contracts match schemas;
- outbox exists where required;
- derived stores are marked non-authoritative;
- data owners are assigned;
- retention exists;
- backups are configured;
- restore evidence is current;
- AI indexes include tenant and source version;
- expired deletion tasks are escalated.

---

# Part XXI — Data Testing

---

## 92. Test Categories

- schema migration tests;
- rollback or roll-forward tests;
- tenant isolation tests;
- transaction tests;
- optimistic concurrency tests;
- outbox tests;
- event-schema tests;
- deduplication tests;
- projection rebuild tests;
- retention tests;
- deletion-propagation tests;
- backup and restore tests;
- data-product quality tests;
- AI index authorization tests.

---

## 93. Testcontainers

Testcontainers should be used for service-level integration tests involving:

- PostgreSQL;
- MongoDB where used;
- Kafka;
- Redis;
- object storage;
- other supported dependencies.

---

## 94. Reconciliation Tests

Reconciliation should compare:

- authoritative totals;
- billing and payment totals;
- event counts;
- projection counts;
- document references;
- tenant record counts;
- data-product measures.

---

# Part XXII — Data Risks

---

## 95. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| DATA-001 | Shared database becomes integration layer | Tight coupling | Database-per-service rule |
| DATA-002 | Tenant filter omitted | Cross-tenant breach | Layered isolation and tests |
| DATA-003 | Derived store treated as authority | Incorrect decisions | Source ownership and freshness |
| DATA-004 | Workflow history treated as domain state | Business inconsistency | Domain status ownership |
| DATA-005 | Events contain excessive personal data | Privacy exposure | Event minimization |
| DATA-006 | Metadata draft reaches runtime | Production inconsistency | Store separation |
| DATA-007 | Search deletion is not propagated | Retention breach | Deletion events and verification |
| DATA-008 | Analytics queries operational databases | Performance degradation | Data products |
| DATA-009 | Migration is destructive | Service outage or loss | Expand-and-contract |
| DATA-010 | Backup exists but restore fails | Extended outage | Restore exercises |
| DATA-011 | AI index crosses tenants | Data breach | Tenant-aware indexing |
| DATA-012 | Ownership is unclear | Poor quality and unresolved issues | Data catalogue and governance |

---

# Part XXIII — Decisions Confirmed

---

## 96. Data Decisions

This document confirms:

1. Data ownership follows service and bounded-context ownership.
2. PostgreSQL is the default transactional store.
3. MongoDB requires justification and an ADR.
4. Services do not share operational schemas.
5. Integration occurs through REST and Kafka.
6. Published metadata is immutable.
7. Draft metadata is separate from runtime.
8. Workflow history is not domain state.
9. Redis, search, reporting, and AI indexes are derived.
10. Kafka is not the business system of record.
11. Analytical consumers use governed data products.
12. Tenant isolation applies to every data category.
13. Retention and deletion propagate to derived stores.
14. Each service owns migrations.
15. Backup is incomplete until restore is verified.

---

# Part XXIV — Follow-On Documents

---

## 97. Follow-On Architecture Views

- `07-integration-architecture.md`
- `08-observability-architecture.md`
- `09-tenancy-architecture.md`
- `10-disaster-recovery-architecture.md`

---

## 98. Follow-On Data Specifications

- enterprise data catalogue;
- service database standard;
- PostgreSQL standard;
- MongoDB decision standard;
- event-envelope schema;
- outbox implementation standard;
- data-classification standard;
- retention matrix;
- deletion workflow;
- analytical data-product template;
- metadata storage specification;
- AI retrieval-index specification;
- backup and restore matrix;
- data-quality strategy.

---

# Part XXV — Review and Approval

---

## 99. Review Questions

1. Is authoritative ownership clear?
2. Are service databases private?
3. Is PostgreSQL the appropriate default?
4. Are MongoDB criteria sufficiently strict?
5. Are metadata stores correctly separated?
6. Are workflow and domain data boundaries clear?
7. Are event and outbox models complete?
8. Are derived stores explicitly non-authoritative?
9. Are analytical data products governed?
10. Are document and file models complete?
11. Are tenant-isolation options clear?
12. Are classification and privacy controls sufficient?
13. Are consistency expectations clear?
14. Are migrations safe?
15. Is lineage complete?
16. Are quality controls measurable?
17. Are retention and deletion practical?
18. Are backup and restore requirements sufficient?
19. Is data access governed?
20. Are unresolved issues recorded as ADRs or risks?

---

## 100. Approval Criteria

This document may move from `Draft` to `Review` when:

- data categories are accepted;
- ownership matrix is accepted;
- transactional storage principles are accepted;
- metadata, event, workflow, derived, analytical, document, and AI data models are accepted;
- tenant isolation is accepted;
- classification, consistency, migration, lineage, quality, retention, and recovery are accepted;
- governance and testing are accepted.

This document may move from `Review` to `Approved` when:

- Data Architect approves;
- Enterprise Platform Architect approves;
- Domain Architects approve;
- Security and Privacy approve;
- Integration Architect approves;
- Operations Architect approves;
- data ownership is assigned;
- required data ADRs and standards are accepted;
- initial data catalogue structure is created.

---

## 101. References

### 101.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- [`05-security-architecture.md`](./05-security-architecture.md)
- foundation documents listed in Section 2;
- `07-integration-architecture.md`;
- `08-observability-architecture.md`;
- `09-tenancy-architecture.md`;
- `10-disaster-recovery-architecture.md`.

### 101.2 External References

- Domain-Driven Design by Eric Evans
- Designing Data-Intensive Applications by Martin Kleppmann
- PostgreSQL architecture and operational concepts
- MongoDB data-modeling concepts
- Apache Kafka design concepts
- Temporal durable-execution concepts
- JSON Schema
- OpenAPI Specification
- OpenTelemetry
- Flyway and Liquibase migration concepts
