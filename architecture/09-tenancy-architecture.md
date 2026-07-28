# Tenancy Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-009  
Owner: Multi-Tenancy Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the multi-tenancy architecture of the Metadata-Driven Enterprise Digital Platform.

It establishes how tenants are represented, provisioned, authenticated, authorized, isolated, configured, operated, monitored, billed, migrated, suspended, exported, and retired.

The tenancy architecture applies to:

- customer and staff channels;
- Product Studio;
- runtime platform services;
- Insurance Core;
- future domain services;
- Integration Hub;
- Kafka;
- Temporal;
- PostgreSQL;
- MongoDB where justified;
- Redis;
- search;
- reporting;
- object storage;
- AI Gateway;
- observability;
- support tooling;
- Docker Compose deployments.

A tenant is a security, data, configuration, operational, and governance boundary.

A tenant is not merely a column in a database or a value in a request header.

The platform shall support multiple isolation models while preserving a common application architecture.

This document defines:

- tenant concepts;
- tenant lifecycle;
- tenant identity;
- memberships;
- trusted tenant context;
- isolation tiers;
- shared and dedicated deployment models;
- tenant-aware APIs;
- tenant-aware events;
- tenant-aware workflows;
- tenant-aware data;
- metadata overlays;
- configuration;
- integration;
- observability;
- support;
- capacity;
- noisy-neighbor controls;
- migration;
- export and deletion;
- tenant governance;
- testing;
- risks and decisions.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- [`05-security-architecture.md`](./05-security-architecture.md)
- [`06-data-architecture.md`](./06-data-architecture.md)
- [`07-integration-architecture.md`](./07-integration-architecture.md)
- [`08-observability-architecture.md`](./08-observability-architecture.md)

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/07-domain-platform-boundaries.md`](../foundation/07-domain-platform-boundaries.md)
- [`../foundation/08-design-time-runtime-separation.md`](../foundation/08-design-time-runtime-separation.md)
- [`../foundation/09-metadata-driven-platform-principles.md`](../foundation/09-metadata-driven-platform-principles.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/12-integration-principles.md`](../foundation/12-integration-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/14-cloud-native-principles.md`](../foundation/14-cloud-native-principles.md)
- [`../foundation/15-ai-readiness-principles.md`](../foundation/15-ai-readiness-principles.md)
- [`../foundation/16-low-code-principles.md`](../foundation/16-low-code-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

---

## 3. Audience

Primary readers include:

- enterprise and platform architects;
- multi-tenancy architects;
- domain architects;
- security architects;
- data architects;
- backend engineers;
- Product Studio engineers;
- Integration Hub engineers;
- operations engineers;
- reliability engineers;
- tenant-onboarding teams;
- support teams;
- billing and commercial teams;
- governance reviewers.

---

## 4. Scope

### 4.1 In Scope

- tenant definition;
- tenant lifecycle;
- tenant identity and membership;
- tenant context;
- isolation models;
- shared and dedicated runtime;
- tenant-aware APIs, events, workflows, caches, search, files, reports, and AI;
- tenant metadata overlays;
- tenant configuration;
- tenant integration;
- tenant observability;
- tenant operations;
- tenant migration;
- export;
- suspension;
- retirement;
- testing;
- governance.

### 4.2 Out of Scope

- final tenant pricing model;
- detailed commercial contracts;
- exact production host placement;
- detailed regulatory residency mappings;
- complete tenant administration UI;
- exact per-tenant capacity values;
- final backup schedules for each tenant tier;
- exact external identity-provider configuration.

---

## 5. Tenancy Objectives

The tenancy architecture shall:

1. Make tenant identity explicit.
2. Establish trusted tenant context.
3. Prevent cross-tenant access.
4. Support multiple isolation tiers.
5. avoid tenant-specific source-code forks.
6. support tenant-specific metadata and configuration.
7. keep shared platform services domain-neutral.
8. support independent tenant lifecycle.
9. support tenant-aware integration.
10. support tenant-aware observability.
11. support tenant migration between isolation tiers.
12. support export and offboarding.
13. support noisy-neighbor controls.
14. support tenant-specific service objectives where required.
15. support future domains.
16. remain practical for Docker Compose deployment.
17. provide verifiable isolation evidence.

---

# Part I — Tenancy Principles

---

## 6. Core Tenancy Principles

| Principle | Statement |
|---|---|
| Tenant Is a Security Boundary | Tenant context is authenticated and enforced |
| Tenant Is a Data Boundary | Every tenant-scoped record belongs to one tenant |
| Tenant Context Is End-to-End | REST, Kafka, Temporal, cache, search, files, reports, and AI preserve tenant identity |
| No Tenant Code Forks | Tenant variation uses metadata, configuration, entitlements, or dedicated deployment |
| Isolation Is Tiered | Different tenants may use different isolation levels |
| Shared Does Not Mean Unprotected | Shared infrastructure requires strong logical isolation |
| Dedicated Does Not Mean Ungoverned | Dedicated tenants still follow common platform contracts |
| Tenant Configuration Is Versioned | Tenant settings and overlays are governed and auditable |
| Cross-Tenant Access Is Exceptional | Cross-tenant operations require explicit privileged authority |
| Tenant Lifecycle Is Automated | Provisioning, migration, suspension, and retirement are controlled workflows |
| Tenant Ownership Is Explicit | Every tenant has business and technical ownership |
| Tenant Fairness Is Measured | Resource consumption and throttling are observable |
| Tenant Support Is Scoped | Support access is purpose-limited and audited |
| Tenant Exit Is Designed | Export, deletion, and evidence are part of the lifecycle |
| Isolation Is Tested | Cross-tenant isolation is verified continuously |

---

# Part II — Tenant Concept Model

---

## 7. Tenant Definition

A tenant represents an independently governed customer, organization group, public body, business unit, regulated entity, or operational partition that requires isolated:

- identity membership;
- data;
- metadata;
- configuration;
- entitlements;
- integrations;
- audit;
- operations;
- reporting;
- support;
- lifecycle.

A tenant may represent:

- an insurance company;
- a bank;
- a healthcare organization;
- a government agency;
- a regional operating entity;
- a managed-service customer;
- an internal business unit.

---

## 8. Tenant and Organization

A tenant is the primary isolation boundary.

An organization is a business structure inside or associated with a tenant.

A tenant may contain:

- legal entities;
- branches;
- departments;
- agencies;
- distribution channels;
- broker organizations;
- service centers.

Organization scope shall not replace tenant scope.

---

## 9. Tenant and Business Person

A Business Person may be associated with one or more tenants through domain relationships.

The Business Person record is not automatically a tenant membership.

Tenant membership belongs to Identity Platform.

Business relationships belong to domain contexts.

---

## 10. Tenant and Environment

A tenant exists separately in each environment where it is provisioned.

Examples:

- development tenant;
- integration tenant;
- staging tenant;
- production tenant.

Tenant IDs should be stable within an environment.

Cross-environment equivalence should use a separate external or logical tenant key.

---

## 11. Tenant Entity

A tenant record should include:

```text
tenantId
externalTenantKey
name
status
tenantType
isolationTier
homeRegion
dataResidencyPolicy
defaultLocale
defaultTimezone
featureEntitlements
supportTier
createdAt
activatedAt
suspendedAt
retiredAt
version
```

Sensitive commercial information may remain in a separate system.

---

# Part III — Tenant Lifecycle

---

## 12. Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Approved
    Approved --> Provisioning
    Provisioning --> Ready
    Ready --> Active
    Active --> Suspended
    Suspended --> Active
    Active --> Migrating
    Migrating --> Active
    Active --> Offboarding
    Suspended --> Offboarding
    Offboarding --> Retired
    Retired --> Archived
    Archived --> [*]
```

---

## 13. Proposed

The tenant is being evaluated.

Required information may include:

- business owner;
- technical owner;
- domain scope;
- user population;
- expected volume;
- isolation need;
- residency;
- integrations;
- support tier;
- security requirements.

---

## 14. Approved

The tenant has:

- commercial or internal approval;
- risk classification;
- isolation tier;
- target environment;
- ownership;
- onboarding plan;
- implementation schedule.

---

## 15. Provisioning

Provisioning may create:

- tenant record;
- identity memberships;
- roles;
- configuration;
- metadata baseline;
- storage namespaces;
- database schema or database;
- Kafka resources;
- object-storage prefix;
- search partition;
- observability views;
- connector configuration;
- secrets;
- support record.

---

## 16. Ready

A Ready tenant has passed:

- provisioning validation;
- security validation;
- tenant-isolation tests;
- metadata activation checks;
- integration sandbox tests;
- observability checks;
- backup registration;
- support readiness.

---

## 17. Active

An Active tenant may process production workloads.

Activation shall record:

- date;
- environment;
- approved features;
- isolation tier;
- active product versions;
- support ownership.

---

## 18. Suspended

Suspension may occur because of:

- security incident;
- contract issue;
- administrative request;
- regulatory requirement;
- severe operational risk;
- tenant migration.

Suspension shall define whether:

- logins are blocked;
- read access remains;
- workflows pause;
- integrations pause;
- inbound events are rejected or queued;
- exports are allowed;
- support access remains.

---

## 19. Migrating

A tenant may migrate between:

- shared table and isolated schema;
- isolated schema and isolated database;
- shared deployment and dedicated deployment;
- regions;
- provider integrations;
- product versions.

Migration shall use a controlled workflow.

---

## 20. Offboarding

Offboarding includes:

- final export;
- integration shutdown;
- user revocation;
- workflow completion or cancellation;
- metadata archival;
- data retention;
- deletion scheduling;
- secret revocation;
- support closure.

---

## 21. Retired and Archived

A retired tenant cannot process new transactions.

Archived state preserves required:

- audit;
- legal records;
- export evidence;
- deletion evidence;
- configuration history;
- ownership history.

---

# Part IV — Tenant Provisioning Architecture

---

## 22. Provisioning Flow

```mermaid
sequenceDiagram
    autonumber
    participant Admin
    participant Tenant as Tenant Management
    participant Temporal
    participant Identity
    participant Metadata
    participant Data
    participant Kafka
    participant Storage
    participant Integration
    participant Observe

    Admin->>Tenant: Approve provisioning request
    Tenant->>Temporal: Start tenant provisioning workflow
    Temporal->>Identity: Create memberships and admin role
    Temporal->>Data: Provision schema or database
    Temporal->>Kafka: Provision tenant event resources
    Temporal->>Storage: Create tenant namespace
    Temporal->>Metadata: Activate baseline artifacts
    Temporal->>Integration: Register tenant connector configuration
    Temporal->>Observe: Create dashboards and alert routing
    Temporal->>Tenant: Mark Ready
```

---

## 23. Provisioning Idempotency

Every provisioning step shall be idempotent.

A repeated provisioning workflow shall:

- detect existing resources;
- validate compatibility;
- avoid duplicate creation;
- record correction actions;
- support compensation.

---

## 24. Provisioning Evidence

Provisioning evidence should include:

- tenant ID;
- isolation tier;
- resources created;
- metadata activated;
- identities created;
- integration status;
- backup status;
- observability status;
- validation results;
- approver;
- completion time.

---

## 25. Provisioning Failure

Failure handling may:

- retry;
- compensate;
- mark partial state;
- create support task;
- suspend tenant;
- require manual intervention.

A tenant shall not be marked Ready while mandatory resources remain incomplete.

---

# Part V — Tenant Identity and Membership

---

## 26. Membership Model

A Tenant Membership connects an Identity User to a tenant.

It may include:

```text
membershipId
tenantId
identityUserId
status
roles
organizationScopes
validFrom
validTo
invitedBy
approvedBy
lastReviewedAt
```

---

## 27. Membership States

- invited;
- active;
- suspended;
- expired;
- revoked.

---

## 28. Tenant Administrator

A Tenant Administrator may manage:

- memberships;
- approved roles;
- organization scopes;
- tenant settings;
- branding;
- delegated administration.

A Tenant Administrator cannot:

- access another tenant;
- grant platform-global permissions;
- modify platform kernel;
- override mandatory security policy;
- approve prohibited cross-tenant access.

---

## 29. Platform Administrator

A Platform Administrator may administer multiple tenants only through privileged controls.

Every cross-tenant administrative operation requires:

- explicit tenant selection;
- reason;
- privileged permission;
- audit;
- time limit where practical.

---

## 30. Tenant Switching

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Channel
    participant Identity
    participant Tenant
    participant Service

    User->>Channel: Select tenant
    Channel->>Identity: Request tenant context
    Identity->>Tenant: Validate active membership
    Tenant-->>Identity: Authorized tenant
    Identity-->>Channel: Trusted tenant context
    Channel->>Channel: Clear prior tenant state
    Channel->>Service: Request under selected tenant
    Service->>Service: Validate tenant and resource
```

---

# Part VI — Trusted Tenant Context

---

## 31. Tenant Context Sources

Trusted tenant context may come from:

- validated membership;
- service-account binding;
- workflow input created by an authorized service;
- Kafka envelope created by an approved producer;
- scheduler configuration;
- approved support session.

Raw client input is not sufficient.

---

## 32. Tenant Context Propagation

Tenant context shall be propagated through:

- REST;
- Kafka;
- Temporal;
- persistence;
- Redis;
- search;
- object storage;
- reports;
- AI Gateway;
- audit;
- observability.

---

## 33. Tenant Context Validation

Every receiving component shall validate:

- tenant is present where required;
- tenant is active;
- caller is authorized;
- resource belongs to tenant;
- requested operation is permitted;
- tenant isolation tier is supported.

Missing or inconsistent context causes rejection.

---

## 34. Tenant Context Object

A service-level tenant context may include:

```text
tenantId
organizationId
principalId
servicePrincipalId
membershipId
supportSessionId
locale
timezone
channel
correlationId
```

The context shall remain immutable during one request or unit of work.

---

# Part VII — Isolation Tiers

---

## 35. Tier Model

The platform supports four logical isolation tiers.

| Tier | Application Runtime | Database | Typical Use |
|---|---|---|---|
| Tier 1 | Shared | Shared tables | Standard tenants |
| Tier 2 | Shared | Schema per tenant | Stronger data isolation |
| Tier 3 | Shared or semi-dedicated | Database per tenant | High-value or regulated tenants |
| Tier 4 | Dedicated deployment | Dedicated data and runtime | Contractual or exceptional isolation |

---

## 36. Tier 1 — Shared Tables

Characteristics:

- shared application services;
- shared database;
- tenant discriminator;
- tenant-aware constraints;
- shared Kafka infrastructure;
- shared object storage with tenant namespace;
- logical observability separation.

Advantages:

- lower operational cost;
- high density;
- easier shared upgrades.

Risks:

- strongest reliance on application and database controls;
- noisy-neighbor exposure;
- tenant-aware backup and export complexity.

---

## 37. Tier 2 — Schema per Tenant

Characteristics:

- shared service runtime;
- isolated schema per tenant;
- shared database server;
- connection or schema routing;
- per-schema migration.

Advantages:

- stronger data separation;
- easier tenant export;
- reduced accidental cross-tenant query risk.

Risks:

- migration coordination;
- schema-count growth;
- connection complexity;
- operational overhead.

---

## 38. Tier 3 — Database per Tenant

Characteristics:

- shared or semi-dedicated application services;
- dedicated database;
- dedicated credentials;
- dedicated backup scope;
- tenant-routing registry.

Advantages:

- strong data isolation;
- tenant-specific recovery;
- clearer export and retention.

Risks:

- database count;
- migration orchestration;
- connection-pool scaling;
- monitoring complexity;
- higher cost.

---

## 39. Tier 4 — Dedicated Deployment

Characteristics:

- dedicated Compose project;
- dedicated application services;
- dedicated databases;
- dedicated secrets;
- dedicated networks;
- dedicated observability views;
- optional dedicated Kafka and Temporal resources.

Advantages:

- strongest operational and data isolation;
- independent release windows;
- tenant-specific capacity.

Risks:

- highest cost;
- operational duplication;
- version drift;
- deployment complexity.

---

## 40. Tier Selection Criteria

Tier selection shall consider:

- regulatory requirements;
- data sensitivity;
- residency;
- contract;
- workload;
- availability;
- recovery;
- noisy-neighbor risk;
- integration uniqueness;
- support model;
- cost;
- migration feasibility.

---

## 41. Isolation Tier Governance

A tenant tier requires:

- documented rationale;
- owner;
- implementation plan;
- operational model;
- backup model;
- recovery model;
- support model;
- cost allocation;
- review date.

---

# Part VIII — Tenant-Aware Data Architecture

---

## 42. Shared Table Design

Shared tables shall include:

- non-null `tenant_id`;
- tenant-aware indexes;
- tenant-aware unique constraints;
- tenant-aware repository methods;
- tenant-aware migration tests.

Example uniqueness:

```text
UNIQUE (tenant_id, policy_number)
```

not:

```text
UNIQUE (policy_number)
```

unless global uniqueness is a deliberate platform rule.

---

## 43. Repository Enforcement

Repositories shall:

- receive tenant context explicitly or through trusted service context;
- apply tenant predicates;
- reject unscoped operations;
- prevent cross-tenant joins;
- expose privileged methods separately.

---

## 44. Database-Level Controls

Where suitable, database controls may add defense in depth through:

- role separation;
- views;
- row policies;
- schema isolation;
- dedicated credentials.

Database controls do not replace service authorization.

---

## 45. Tenant Routing Registry

For schema-per-tenant or database-per-tenant models, a routing registry may contain:

```text
tenantId
serviceId
isolationTier
databaseRef
schemaName
credentialRef
region
status
migrationVersion
```

The routing registry is protected platform configuration.

---

## 46. Tenant Data Export

An export shall define:

- tenant;
- data domains;
- time range;
- classification;
- format;
- encryption;
- consistency point;
- object references;
- checksum;
- retention;
- requester;
- approval;
- audit.

---

## 47. Tenant Data Deletion

Deletion shall include:

- authoritative service data;
- search;
- reporting;
- caches;
- AI retrieval indexes;
- documents and files;
- integration dead letters;
- tenant configuration;
- credentials;
- derived data.

Legal hold and retention may delay deletion.

---

# Part IX — Tenant-Aware APIs

---

## 48. API Tenant Model

Every tenant-scoped API shall document:

- tenant source;
- required membership;
- resource-tenant validation;
- cross-tenant behavior;
- support behavior;
- audit;
- error response.

---

## 49. Tenant in URL

Tenant ID may appear in the URL only when:

- it improves explicit resource scoping;
- authorization validates it;
- it matches trusted tenant context;
- no cross-tenant enumeration is exposed.

A URL tenant value shall not override trusted identity context.

---

## 50. Tenant Mismatch

A mismatch between:

- token tenant;
- selected tenant;
- resource tenant;
- URL tenant;
- request tenant;

shall result in rejection and security telemetry.

---

## 51. Cross-Tenant APIs

Cross-tenant APIs shall be separate from tenant-scoped APIs.

They require:

- privileged permission;
- explicit tenant set;
- purpose;
- audit;
- bounded result;
- stronger review.

---

# Part X — Tenant-Aware Events

---

## 52. Event Tenant Identity

Every tenant-scoped Kafka event shall contain trusted tenant identity.

Consumers shall validate tenant before processing.

---

## 53. Topic Strategy

Possible topic strategies include:

- shared topic with tenant in envelope;
- topic group by tenant class;
- dedicated topic for high-isolation tenant;
- dedicated Kafka infrastructure for Tier 4.

Selection depends on:

- isolation;
- volume;
- ordering;
- operations;
- cost.

---

## 54. Consumer Safety

Consumers shall:

- validate tenant;
- use tenant-aware deduplication;
- write only to tenant-scoped stores;
- preserve tenant in derived projections;
- emit tenant-aware telemetry.

---

## 55. Replay by Tenant

Replay shall support exact tenant scoping.

Cross-tenant replay is prohibited unless explicitly approved.

---

# Part XI — Tenant-Aware Temporal Workflows

---

## 56. Workflow Identity

Workflow IDs should include or derive from tenant and business key in a deterministic way.

Example:

```text
tenant/{tenantId}/endorsement/{endorsementId}
```

The exact form shall avoid exposing sensitive names.

---

## 57. Workflow Input

Workflow input shall include:

- tenant;
- business resource;
- initiator;
- service identity;
- correlation;
- workflow version.

---

## 58. Activity Tenant Context

Every Activity shall propagate tenant context to downstream REST calls.

An Activity shall not select a different tenant unless the workflow explicitly represents a privileged cross-tenant operation.

---

## 59. Workflow Search and Support

Workflow search views shall enforce tenant scope.

Support users shall not query all tenant workflows by default.

---

## 60. Tenant Suspension and Workflows

Suspension policy shall define whether workflows:

- continue;
- pause at safe boundary;
- reject new Activities;
- allow compensations;
- allow support intervention.

---

# Part XII — Tenant Metadata and Overlays

---

## 61. Metadata Layers

A runtime artifact may be composed from:

1. platform baseline;
2. domain baseline;
3. product version;
4. tenant overlay;
5. locale overlay;
6. channel overlay;
7. environment activation.

Composition rules shall be explicit.

---

## 62. Tenant Overlay

A tenant overlay may customize:

- labels;
- branding;
- form layout;
- notification wording;
- document templates;
- approved thresholds;
- integration mappings;
- reference data;
- feature configuration.

A tenant overlay shall not:

- bypass mandatory security;
- weaken isolation;
- modify platform kernel;
- introduce arbitrary code;
- override domain invariants outside approved extension points.

---

## 63. Overlay Resolution

```mermaid
sequenceDiagram
    autonumber
    participant Runtime
    participant Resolver
    participant Baseline
    participant Product
    participant TenantOverlay
    participant Cache

    Runtime->>Resolver: Resolve effective artifact
    Resolver->>Baseline: Load platform and domain baseline
    Resolver->>Product: Load exact product version
    Resolver->>TenantOverlay: Load approved tenant overlay
    Resolver->>Resolver: Validate compatibility and compose
    Resolver->>Cache: Cache exact effective artifact
    Resolver-->>Runtime: Effective artifact and lineage
```

---

## 64. Overlay Governance

Tenant overlays require:

- owner;
- scope;
- validation;
- review;
- publication;
- activation;
- rollback;
- compatibility;
- audit.

---

# Part XIII — Tenant Configuration and Entitlements

---

## 65. Configuration Categories

Tenant configuration may include:

- locale;
- timezone;
- branding;
- feature flags;
- thresholds;
- operational calendars;
- notification preferences;
- provider selection;
- reporting settings.

---

## 66. Feature Entitlements

Entitlements determine which capabilities a tenant may use.

Examples:

- Claims;
- AI assistance;
- advanced reporting;
- dedicated connector;
- Product Studio authoring;
- low-code publishing;
- premium support.

Entitlement does not replace permission.

---

## 67. Configuration Resolution

Configuration resolution should follow explicit precedence:

1. secure platform mandatory setting;
2. environment setting;
3. tenant setting;
4. organization setting where allowed;
5. user preference where allowed.

Lower-precedence configuration cannot weaken mandatory security.

---

## 68. Configuration Versioning

Tenant configuration changes shall record:

- previous value;
- new value;
- owner;
- actor;
- effective date;
- reason;
- version;
- audit.

---

# Part XIV — Tenant Integrations

---

## 69. Tenant Connector Configuration

A tenant connector configuration may include:

- connector ID;
- connector version;
- provider;
- endpoint reference;
- credential reference;
- mapping version;
- timeout policy;
- rate policy;
- status.

---

## 70. Shared Connector Runtime

A shared connector runtime shall resolve tenant-specific:

- configuration;
- credentials;
- rate limits;
- mapping;
- endpoint;
- observability labels.

---

## 71. Dedicated Integration

Dedicated integration may be used when:

- tenant-specific network access is required;
- provider contract requires dedicated credentials;
- data residency requires isolation;
- volume requires dedicated capacity;
- tenant risk justifies separation.

---

## 72. Integration Suspension

Tenant suspension may disable:

- outbound connector calls;
- inbound partner callbacks;
- event forwarding;
- provider credential use;
- replay.

The suspension policy shall preserve audit and recovery.

---

# Part XV — Tenant-Aware Files and Documents

---

## 73. Object Namespace

Object storage shall preserve tenant isolation through:

- tenant prefix;
- tenant bucket where required;
- access policy;
- object metadata;
- signed URL scope;
- encryption policy.

---

## 74. Signed Access

Signed links shall be:

- short-lived;
- tenant-scoped;
- object-scoped;
- purpose-limited;
- revocable where supported;
- audited for sensitive objects.

---

## 75. Document Branding

Document generation may resolve:

- tenant logo;
- tenant legal name;
- locale;
- document template;
- regulatory wording;
- footer;
- contact information.

Branding cannot alter authoritative domain values.

---

# Part XVI — Tenant Search and Reporting

---

## 76. Search Isolation

Search indexes shall include tenant identity.

Search APIs shall apply tenant and authorization filters server-side.

---

## 77. Search Index Strategies

Possible strategies include:

- shared index with tenant field;
- index per tenant;
- index group per tier;
- dedicated search deployment.

Selection depends on tenant count, data size, and isolation needs.

---

## 78. Reporting Isolation

Reporting shall support:

- tenant-scoped datasets;
- tenant-scoped row filtering;
- tenant-specific reports;
- dedicated data products where required;
- cross-tenant reports only for privileged platform roles.

---

## 79. Cross-Tenant Analytics

Cross-tenant analytics require:

- approved purpose;
- minimized data;
- aggregation;
- privacy review;
- restricted access;
- audit;
- no tenant-level exposure unless authorized.

---

# Part XVII — Tenant-Aware AI

---

## 80. AI Request Isolation

AI Gateway shall enforce tenant scope for:

- prompts;
- knowledge retrieval;
- model policy;
- tool calls;
- cost;
- audit;
- output.

---

## 81. Retrieval Isolation

AI retrieval indexes shall include:

- tenant ID;
- source ID;
- source version;
- classification;
- authorization metadata;
- deletion status.

A retrieval query shall never search unrestricted cross-tenant content.

---

## 82. AI Cost by Tenant

AI cost and quotas may be tracked by:

- tenant;
- use case;
- model;
- provider;
- period;
- budget.

---

## 83. Tenant AI Policy

A tenant may have policy for:

- allowed models;
- allowed providers;
- data classes;
- retention;
- human review;
- AI feature enablement;
- tool permissions.

Tenant policy cannot weaken platform mandatory restrictions.

---

# Part XVIII — Tenant Observability

---

## 84. Tenant Metrics

Tenant-aware metrics may include:

- request volume;
- error rate;
- latency;
- Kafka backlog;
- workflow backlog;
- storage growth;
- connector usage;
- AI cost;
- document volume;
- throttling.

---

## 85. Tenant Dashboard

A tenant operations dashboard may show:

- service health;
- critical journeys;
- integrations;
- workflows;
- active metadata;
- incidents;
- capacity;
- SLO compliance.

---

## 86. Tenant Privacy in Observability

Tenant names and sensitive details shall not appear in broadly accessible dashboards.

Protected support tools may resolve internal tenant IDs to tenant names.

---

## 87. Noisy-Neighbor Detection

Noisy-neighbor indicators include:

- disproportionate request volume;
- connection usage;
- event production;
- consumer backlog;
- document jobs;
- AI usage;
- object-storage growth;
- search load.

---

# Part XIX — Capacity and Fairness

---

## 88. Tenant Resource Model

Resource controls may exist at:

- API Gateway;
- service thread pools;
- database connections;
- Kafka partitions;
- worker queues;
- document queues;
- AI quotas;
- object storage;
- reporting jobs.

---

## 89. Tenant Rate Limits

Rate limits may vary by:

- tenant tier;
- endpoint;
- channel;
- operation cost;
- provider quota;
- support contract.

---

## 90. Tenant Quotas

Quotas may include:

- users;
- storage;
- requests;
- documents;
- workflows;
- events;
- AI requests;
- reports;
- integrations.

---

## 91. Fair Scheduling

Worker systems may enforce fairness through:

- queue partitioning;
- tenant concurrency limits;
- weighted scheduling;
- reserved capacity;
- priority classes.

---

# Part XX — Tenant Operations and Support

---

## 92. Tenant Support Session

A support session shall include:

```text
supportSessionId
supportUserId
tenantId
reason
approvedScope
validFrom
validTo
approver
status
```

---

## 93. Support Access

Support access shall be:

- tenant-scoped;
- time-limited;
- read-only by default;
- masked where possible;
- audited;
- approved for high-risk action.

---

## 94. Support Actions

Privileged support actions may include:

- inspect workflow;
- retry Activity;
- replay event;
- export data;
- rotate connector credential;
- suspend integration;
- activate rollback artifact.

Each action requires its own permission.

---

## 95. Tenant Incident

An incident record should include:

- affected tenant;
- service;
- journey;
- impact;
- start and end time;
- cause;
- mitigation;
- communication;
- SLO impact;
- corrective actions.

---

# Part XXI — Tenant Migration

---

## 96. Migration Scenarios

- shared table to schema;
- schema to database;
- database to dedicated deployment;
- region migration;
- provider migration;
- product-version migration;
- tenant split;
- tenant merge where business rules permit.

---

## 97. Migration Flow

```mermaid
flowchart LR
    Assess["Assess and Approve"]
    Prepare["Provision Target"]
    Snapshot["Create Consistent Snapshot"]
    Copy["Copy and Transform"]
    Sync["Synchronize Changes"]
    Validate["Validate Integrity"]
    Switch["Switch Tenant Routing"]
    Observe["Observe"]
    Retire["Retire Source"]

    Assess --> Prepare --> Snapshot --> Copy --> Sync --> Validate --> Switch --> Observe --> Retire
```

---

## 98. Migration Requirements

Migration shall define:

- source;
- target;
- tenant;
- downtime;
- consistency;
- workflow handling;
- event handling;
- object storage;
- search and reports;
- connector credentials;
- rollback;
- validation;
- communication.

---

## 99. Workflow Migration

Active workflows require a strategy:

- allow completion on source;
- pause and resume;
- continue with shared Temporal;
- migrate references;
- prevent duplicate workflow start.

---

## 100. Event Migration

Event migration shall preserve:

- producer identity;
- tenant;
- offsets;
- deduplication;
- ordering assumptions;
- replay state.

---

# Part XXII — Tenant Exit and Deletion

---

## 101. Exit Package

A tenant exit package may include:

- data export;
- document export;
- metadata export;
- configuration export;
- integration records;
- audit evidence;
- deletion plan;
- certificate of completion.

---

## 102. Revocation

Offboarding shall revoke:

- memberships;
- service accounts;
- connector credentials;
- signed links;
- API access;
- AI use;
- support sessions.

---

## 103. Deletion Verification

Deletion verification shall confirm:

- operational data removed or retained lawfully;
- files handled;
- search removed;
- reporting removed;
- AI index removed;
- caches invalidated;
- credentials revoked;
- backups governed;
- audit retained as required.

---

# Part XXIII — Tenant Testing

---

## 104. Isolation Tests

Isolation tests shall verify:

- one tenant cannot query another tenant’s resource;
- one tenant cannot update another tenant’s resource;
- cache keys are isolated;
- search is isolated;
- event consumers preserve tenant;
- workflows preserve tenant;
- files are isolated;
- reports are isolated;
- AI retrieval is isolated.

---

## 105. Cross-Tenant Negative Tests

Tests should intentionally attempt:

- tenant-header manipulation;
- URL tenant mismatch;
- object-ID guessing;
- event tenant mismatch;
- workflow signal mismatch;
- search filter bypass;
- signed-link reuse;
- support-session misuse;
- AI cross-tenant retrieval.

---

## 106. Tier Tests

Each isolation tier shall have tests for:

- provisioning;
- routing;
- migration;
- backup;
- restore;
- export;
- suspension;
- retirement.

---

## 107. Noisy-Neighbor Tests

Tests should simulate:

- high request volume;
- large document queue;
- high AI usage;
- heavy reporting;
- event burst;
- storage growth.

The platform shall preserve acceptable service for other tenants.

---

# Part XXIV — Tenant Governance

---

## 108. Tenant Governance Roles

- Tenant Business Owner;
- Tenant Technical Owner;
- Tenant Administrator;
- Platform Tenant Owner;
- Security Owner;
- Data Owner;
- Support Owner;
- Integration Owner;
- Billing Owner.

---

## 109. Tenant Review Triggers

Review is required for:

- new tenant;
- tier change;
- region change;
- dedicated deployment;
- cross-tenant analytics;
- new high-risk integration;
- new AI capability;
- tenant merge or split;
- offboarding;
- suspension due to security.

---

## 110. Tenant Registry

The Tenant Registry shall include:

- tenant identity;
- status;
- tier;
- environments;
- regions;
- owners;
- entitlements;
- integrations;
- active product versions;
- support tier;
- data residency;
- backup class;
- SLO class.

---

## 111. Tenancy Fitness Functions

Automated controls should verify:

- tenant-scoped tables include tenant ID;
- tenant-aware unique constraints exist;
- tenant context is required on protected APIs;
- tenant-scoped events include tenant ID;
- workflow IDs are tenant-aware;
- cache keys include tenant where required;
- search documents include tenant;
- object references include tenant scope;
- AI indexes include tenant and authorization metadata;
- support sessions have expiry;
- no tenant-specific code branch exists;
- tenant tier is recorded;
- tenant deletion propagates to derived stores.

---

# Part XXV — Risks

---

## 112. Tenancy Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| TEN-001 | Tenant context trusted from client input | Cross-tenant breach | Trusted context establishment |
| TEN-002 | Repository query omits tenant filter | Data exposure | Repository standards and tests |
| TEN-003 | Shared cache key omits tenant | Cross-tenant leakage | Tenant-aware key fitness function |
| TEN-004 | Search filtering is client-side | Data exposure | Server-side filtering |
| TEN-005 | Workflow signal targets wrong tenant | Unauthorized process change | Tenant-aware authorization |
| TEN-006 | Tenant overlay weakens security | Platform compromise | Mandatory baseline precedence |
| TEN-007 | Dedicated tenant drifts in version | Operational fragmentation | Common release governance |
| TEN-008 | Tenant migration duplicates effects | Data corruption | Idempotent migration and routing switch |
| TEN-009 | Support user queries all tenants | Privacy breach | Scoped support session |
| TEN-010 | Noisy neighbor consumes shared capacity | SLO degradation | Quotas and fairness |
| TEN-011 | Tenant exit leaves derived data | Retention breach | Deletion orchestration and verification |
| TEN-012 | Tier selected without cost ownership | Unsustainable operation | Tier governance |

---

# Part XXVI — Decisions Confirmed

---

## 113. Tenancy Decisions

This document confirms:

1. Tenant is a security, data, configuration, and operational boundary.
2. Tenant and organization are separate concepts.
3. Identity membership is separate from Business Person relationships.
4. Tenant context must be trusted and immutable within a unit of work.
5. Four isolation tiers are supported.
6. Shared-table deployment is the default economical tier.
7. Higher isolation tiers may be selected by risk and contract.
8. Tenant-specific behavior uses metadata, configuration, entitlements, integrations, or deployment—not source-code forks.
9. Tenant context applies to REST, Kafka, Temporal, data, cache, search, files, reports, AI, audit, and observability.
10. Tenant overlays cannot weaken mandatory security or domain invariants.
11. Support access is tenant-scoped and time-limited.
12. Noisy-neighbor controls are mandatory for shared tiers.
13. Tenant migration is a controlled workflow.
14. Tenant exit includes export, revocation, retention, deletion, and evidence.
15. Isolation is continuously tested.

---

# Part XXVII — Follow-On Documents

---

## 114. Follow-On Architecture View

- `10-disaster-recovery-architecture.md`

---

## 115. Follow-On Tenancy Specifications

- Tenant Management Service overview;
- tenant registry schema;
- tenant provisioning workflow;
- tenant-context standard;
- tenant-membership model;
- isolation-tier standard;
- shared-table database standard;
- tenant-routing registry;
- tenant-overlay standard;
- tenant support-session standard;
- tenant migration runbook;
- tenant offboarding runbook;
- tenant isolation test pack;
- tenant fairness and quota standard.

---

# Part XXVIII — Review and Approval

---

## 116. Review Questions

1. Is the tenant definition complete?
2. Are tenant and organization separated?
3. Is Identity User separated from Business Person?
4. Is the lifecycle complete?
5. Is provisioning idempotent?
6. Is trusted tenant context established correctly?
7. Are isolation tiers practical?
8. Are data models tenant-safe?
9. Are APIs, events, and workflows tenant-aware?
10. Are metadata overlays governed?
11. Are configuration and entitlements separated?
12. Are integrations tenant-safe?
13. Are files, search, reporting, and AI isolated?
14. Are observability and support appropriately scoped?
15. Are noisy-neighbor controls sufficient?
16. Is migration safe?
17. Is offboarding complete?
18. Are tests comprehensive?
19. Is the design practical for Docker Compose?
20. Are unresolved issues recorded as ADRs or risks?

---

## 117. Approval Criteria

This document may move from `Draft` to `Review` when:

- tenant concepts are accepted;
- lifecycle and provisioning are accepted;
- identity and tenant-context models are accepted;
- isolation tiers are accepted;
- tenant-aware data, API, event, workflow, metadata, configuration, integration, file, search, reporting, AI, observability, support, migration, and exit models are accepted;
- testing and governance are accepted.

This document may move from `Review` to `Approved` when:

- Multi-Tenancy Architect approves;
- Enterprise Platform Architect approves;
- Security Architect approves;
- Data Architect approves;
- Integration Architect approves;
- Operations Architect approves;
- Domain Architects approve;
- tenant ownership is assigned;
- the Tenant Registry design is accepted;
- required tenancy ADRs and standards are accepted.

---

## 118. References

### 118.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- [`05-security-architecture.md`](./05-security-architecture.md)
- [`06-data-architecture.md`](./06-data-architecture.md)
- [`07-integration-architecture.md`](./07-integration-architecture.md)
- [`08-observability-architecture.md`](./08-observability-architecture.md)
- foundation documents listed in Section 2;
- `10-disaster-recovery-architecture.md`.

### 118.2 External References

- Domain-Driven Design by Eric Evans
- Designing Data-Intensive Applications by Martin Kleppmann
- PostgreSQL multi-tenant data-modeling concepts
- Apache Kafka operational concepts
- Temporal durable-execution concepts
- OpenTelemetry
- Docker Compose Specification
- OWASP application-security guidance
