# Multi-Tenancy Principles
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the multi-tenancy principles, boundaries, models, controls, and operational requirements for the Metadata-Driven Enterprise Digital Platform.

Multi-tenancy is a foundational platform capability.

It shall support multiple customers, legal entities, subsidiaries, business units, agencies, or hosted organizations while preserving:

- security;
- data isolation;
- metadata isolation;
- configuration isolation;
- workflow isolation;
- event isolation;
- cache isolation;
- file and document isolation;
- search and reporting isolation;
- operational traceability;
- controlled delegated administration;
- predictable lifecycle management;
- commercial flexibility.

This document establishes:

- the tenant concept;
- the distinction between tenant, organization, user, and business person;
- tenant lifecycle;
- tenant context establishment and propagation;
- isolation models;
- data isolation;
- metadata and configuration overlays;
- identity and authorization scope;
- REST, Kafka, and Temporal tenancy;
- cache and search isolation;
- document and file isolation;
- reporting and audit isolation;
- provisioning;
- suspension;
- migration;
- backup;
- recovery;
- tenant exit;
- operational governance;
- architecture anti-patterns.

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

The platform vision establishes multi-tenancy as a core capability.

The architecture principles define tenant context as a security boundary.

The quality attributes classify tenant isolation as foundational.

The domain and platform boundary document distinguishes tenant from organization and business person.

The metadata principles define tenant overlays and tenant-aware artifact resolution.

This document provides the complete tenancy doctrine that all platform and domain services shall implement.

---

## 3. Normative Tenancy Principle

### 3.1 Core Statement

Tenant context SHALL be established at a trusted boundary, propagated through every relevant interaction, validated by every resource-owning service, and enforced in every stateful capability.

### 3.2 Security Meaning

Tenant context is not merely a filter.

It is a security boundary.

A missing, invalid, forged, stale, or ambiguous tenant context shall be treated as a security error.

### 3.3 Universal Scope

Tenant enforcement applies to:

- REST requests;
- service-to-service calls;
- Kafka events;
- Temporal workflow inputs;
- Temporal Activities;
- scheduled jobs;
- databases;
- Redis caches;
- search indexes;
- object storage;
- files;
- documents;
- notifications;
- metadata;
- configuration;
- reports;
- audit records;
- logs;
- traces;
- metrics;
- feature entitlements;
- AI requests;
- support operations.

---

# Part I — Tenant Concept Model

---

## 4. Tenant Definition

A tenant is an independently governed platform-consumer boundary.

A tenant may represent:

- an insurance carrier;
- a bank;
- a healthcare organization;
- a government department;
- a subsidiary;
- a legal entity;
- a business unit;
- a managed-service customer;
- an external enterprise customer;
- a partner ecosystem boundary.

### 4.1 Tenant Characteristics

A tenant has:

- tenant identity;
- lifecycle status;
- security boundary;
- data-isolation model;
- metadata scope;
- configuration scope;
- feature entitlements;
- quotas;
- branding;
- organizations;
- users;
- integrations;
- audit scope;
- operational ownership;
- commercial or internal service agreement.

### 4.2 Tenant Is Not an Organization

A tenant is not interchangeable with organization.

One tenant may contain:

- multiple legal entities;
- multiple business units;
- multiple branches;
- multiple teams;
- multiple operational organizations.

An organization may be modeled inside a tenant without creating a new tenant.

### 4.3 Tenant Is Not a User

A user may belong to:

- one tenant;
- multiple tenants;
- one organization;
- multiple organizations;
- one or more roles per tenant.

User identity and tenant membership shall be modeled separately.

### 4.4 Tenant Is Not a Business Person

A policyholder, claimant, patient, citizen, supplier, or beneficiary is a business person.

A Business Person may exist without an Identity User.

An Identity User may act on behalf of a Business Person.

These relationships shall be explicit.

---

## 5. Tenant Concept Diagram

```mermaid
classDiagram
    class Tenant {
        +UUID tenantId
        +String tenantKey
        +String name
        +TenantStatus status
        +IsolationTier isolationTier
        +Instant effectiveFrom
        +Instant effectiveTo
    }

    class Organization {
        +UUID organizationId
        +UUID tenantId
        +String name
        +OrganizationType type
    }

    class IdentityUser {
        +UUID identityId
        +String subject
        +IdentityStatus status
    }

    class TenantMembership {
        +UUID membershipId
        +UUID tenantId
        +UUID identityId
        +MembershipStatus status
    }

    class RoleAssignment {
        +UUID assignmentId
        +UUID membershipId
        +UUID roleId
        +String scopeType
        +UUID scopeId
    }

    class BusinessPerson {
        +UUID personId
        +String personType
        +PersonStatus status
    }

    class IdentityPersonLink {
        +UUID linkId
        +UUID identityId
        +UUID personId
        +String relationshipType
    }

    Tenant "1" --> "0..*" Organization
    Tenant "1" --> "0..*" TenantMembership
    IdentityUser "1" --> "0..*" TenantMembership
    TenantMembership "1" --> "0..*" RoleAssignment
    IdentityUser "1" --> "0..*" IdentityPersonLink
    BusinessPerson "1" --> "0..*" IdentityPersonLink
```

---

# Part II — Tenant Lifecycle

---

## 6. Tenant Lifecycle States

```mermaid
stateDiagram-v2
    [*] --> Prospect
    Prospect --> Contracted
    Contracted --> Provisioning
    Provisioning --> Active
    Provisioning --> Failed
    Failed --> Provisioning
    Active --> Suspended
    Suspended --> Active
    Active --> Terminating
    Suspended --> Terminating
    Terminating --> Archived
    Archived --> Deleted
    Archived --> LegalHold
    LegalHold --> Archived
    Deleted --> [*]
```

### 6.1 Prospect

Commercial or internal evaluation stage.

No production data or entitlements are active.

### 6.2 Contracted

Tenant agreement exists.

Isolation tier, service entitlements, residency, support, and retention requirements shall be known.

### 6.3 Provisioning

Platform resources are being created.

### 6.4 Active

Tenant may use enabled platform and domain capabilities.

### 6.5 Suspended

New activity may be restricted while preserving data and required operations.

### 6.6 Terminating

Tenant is preparing for exit.

### 6.7 Archived

Production use has ended.

Data remains under retention or legal obligations.

### 6.8 Legal Hold

Deletion is blocked due to legal, regulatory, or contractual requirement.

### 6.9 Deleted

Data and resources have been removed according to policy.

---

## 7. Tenant Provisioning

### 7.1 Provisioning Inputs

Provisioning requires:

- tenant identity;
- tenant key;
- legal name;
- display name;
- isolation tier;
- data residency;
- retention policy;
- initial administrators;
- enabled domains;
- feature entitlements;
- quotas;
- default metadata packages;
- default configuration;
- integration requirements;
- branding;
- localization;
- support tier;
- audit policy.

### 7.2 Provisioning Steps

```mermaid
flowchart LR
    Request["Provisioning Request"]
    Validate["Validate Commercial and Security Requirements"]
    Create["Create Tenant Identity"]
    Identity["Create Initial Administrators"]
    Data["Provision Data Isolation"]
    Config["Apply Configuration"]
    Metadata["Activate Metadata Packages"]
    Features["Assign Feature Entitlements"]
    Integration["Configure Integrations"]
    Observe["Configure Monitoring and Audit"]
    Verify["Run Isolation and Readiness Tests"]
    Activate["Activate Tenant"]

    Request --> Validate --> Create --> Identity --> Data --> Config --> Metadata --> Features --> Integration --> Observe --> Verify --> Activate
```

### 7.3 Provisioning Idempotency

Provisioning shall be idempotent.

A retry shall not create:

- duplicate tenants;
- duplicate databases;
- duplicate administrators;
- duplicate metadata activation;
- duplicate integration credentials.

### 7.4 Provisioning Failure

Provisioning failures shall:

- be visible;
- retain partial-state evidence;
- support safe retry;
- support controlled compensation;
- avoid exposing partially active tenants.

---

# Part III — Tenant Context

---

## 8. Tenant Context Model

Tenant context shall be explicit.

### 8.1 Minimum Context

```text
tenantId
tenantKey
tenantMembershipId or service scope
principalId
authenticationContext
correlationId
traceId
```

### 8.2 Optional Context

May include:

- organizationId;
- organizationUnitId;
- role set;
- delegated scope;
- locale;
- jurisdiction;
- isolation tier;
- data residency;
- feature entitlements;
- support impersonation context;
- acting-on-behalf-of identity;
- workflow ID;
- artifact version.

### 8.3 Trusted Establishment

Tenant context may be established from:

- authenticated token claims;
- trusted API Gateway enrichment;
- service identity and approved tenant binding;
- scheduled job configuration;
- Temporal workflow input;
- Kafka event envelope;
- controlled support session.

### 8.4 Untrusted Inputs

External clients shall not be trusted to establish tenant identity through an arbitrary header.

A client-provided tenant selector may be used only after authorization confirms the principal is entitled to that tenant.

---

## 9. Tenant Context Propagation

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant IdP as Identity Provider
    participant Gateway as API Gateway
    participant ServiceA as Calling Service
    participant ServiceB as Owning Service
    participant Kafka
    participant Temporal
    participant Audit

    User->>IdP: Authenticate
    IdP-->>User: Token with identity and memberships
    User->>Gateway: REST request with token
    Gateway->>Gateway: Validate identity and tenant selection
    Gateway->>ServiceA: Trusted tenant context
    ServiceA->>ServiceA: Authorize request
    ServiceA->>ServiceB: REST call with service identity and tenant context
    ServiceB->>ServiceB: Revalidate tenant authorization
    ServiceB->>Kafka: Publish event with tenant ID
    ServiceB->>Temporal: Start workflow with tenant context
    ServiceB->>Audit: Record tenant-scoped action
```

### 9.1 Propagation Rules

Tenant context shall be:

- immutable during one request or workflow step unless an explicit cross-tenant operation is authorized;
- included in correlation;
- validated at service boundaries;
- included in event envelopes;
- included in workflow input;
- included in cache keys;
- included in audit evidence.

### 9.2 Missing Tenant Context

A tenant-scoped service shall reject requests with missing tenant context.

The default response shall not silently assume a global tenant.

---

# Part IV — Isolation Models

---

## 10. Isolation Spectrum

The platform shall support multiple isolation tiers.

### 10.1 Tier A — Shared Service, Shared Database, Tenant Discriminator

Characteristics:

- shared service instances;
- shared database;
- tenant discriminator in each tenant-owned record;
- tenant-aware indexes;
- optional row-level security;
- shared infrastructure.

Advantages:

- high density;
- lower cost;
- simpler operations.

Risks:

- application filtering errors;
- noisy-neighbor risk;
- shared recovery scope;
- stricter testing requirements.

### 10.2 Tier B — Shared Service, Isolated Schema

Characteristics:

- shared service instances;
- tenant-specific database schema;
- separate migration scope;
- stronger logical separation.

Advantages:

- improved data isolation;
- easier tenant export;
- easier tenant-specific restore.

Risks:

- schema count growth;
- migration complexity;
- connection management.

### 10.3 Tier C — Shared Service, Isolated Database

Characteristics:

- shared service instances;
- tenant-specific database;
- separate credentials;
- separate backup and restore.

Advantages:

- strong data isolation;
- flexible residency;
- isolated recovery.

Risks:

- increased operational cost;
- connection-pool complexity;
- database fleet management.

### 10.4 Tier D — Isolated Deployment

Characteristics:

- dedicated service deployment;
- dedicated data stores;
- dedicated networks where required;
- dedicated operational controls.

Advantages:

- strongest isolation;
- custom service objectives;
- dedicated maintenance windows.

Risks:

- highest cost;
- deployment duplication;
- upgrade coordination.

### 10.5 Hybrid Isolation

Different services may use different tiers for the same tenant.

Example:

- shared Metadata Service;
- isolated Policy database;
- shared Notification Service;
- dedicated document storage bucket;
- isolated integration credentials.

---

## 11. Isolation Selection Criteria

Isolation tier shall be selected using:

- regulatory requirements;
- contractual requirements;
- data sensitivity;
- data residency;
- tenant size;
- performance;
- availability;
- recovery requirements;
- commercial tier;
- operational cost;
- migration complexity;
- noisy-neighbor risk.

### 11.1 Isolation Decision Matrix

| Requirement | Shared DB | Isolated Schema | Isolated DB | Isolated Deployment |
|---|---:|---:|---:|---:|
| Lowest cost | Strong | Medium | Low | Lowest |
| Strongest data isolation | Low | Medium | Strong | Strongest |
| Tenant-specific restore | Weak | Medium | Strong | Strong |
| Tenant-specific maintenance | Weak | Medium | Strong | Strongest |
| Operational simplicity | Strong | Medium | Low | Lowest |
| Custom residency | Weak | Medium | Strong | Strongest |
| Noisy-neighbor protection | Weak | Medium | Medium | Strongest |

---

# Part V — Data Isolation

---

## 12. Database Isolation

### 12.1 Shared Database Rules

When a tenant discriminator is used:

- every tenant-owned table shall include `tenant_id`;
- primary and unique keys shall include tenant scope where required;
- indexes shall support tenant filtering;
- repository methods shall require tenant context;
- query builders shall apply tenant predicates;
- migrations shall protect tenant columns;
- row-level security may be used as defense in depth;
- bulk operations shall remain tenant-scoped;
- cross-tenant queries shall require elevated platform authorization.

### 12.2 Example Tenant-Owned Entity

```mermaid
classDiagram
    class TenantOwnedRecord {
        +UUID tenantId
        +UUID recordId
        +Long version
        +Instant createdAt
        +UUID createdBy
        +Instant updatedAt
        +UUID updatedBy
    }
```

### 12.3 Unique Constraints

A business key that is unique within a tenant shall use a composite constraint.

Example:

```text
UNIQUE (tenant_id, policy_number)
```

A global unique constraint shall be used only when global uniqueness is intentional.

### 12.4 Database Credentials

Services shall not share database credentials.

Tenant-specific credentials may be required for stronger isolation tiers.

### 12.5 Cross-Tenant Administrative Queries

Cross-tenant queries shall:

- be rare;
- require explicit platform-administrator permission;
- be audited;
- support data minimization;
- avoid business-user exposure;
- use approved reporting or operational interfaces.

---

## 13. PostgreSQL Isolation Patterns

Supported patterns include:

- tenant discriminator;
- PostgreSQL schema per tenant;
- database per tenant;
- cluster per tenant where required.

### 13.1 Row-Level Security

PostgreSQL Row-Level Security may provide defense in depth.

It shall not replace application authorization.

### 13.2 Migration Strategy

Migration tooling shall support the selected isolation model.

For schema or database per tenant, migrations shall provide:

- tenant inventory;
- migration status;
- retries;
- failure isolation;
- rollback or forward-fix policy;
- version reporting.

---

## 14. MongoDB Isolation

Supported patterns include:

- shared collection with tenant field;
- collection per tenant where justified;
- database per tenant.

Every document shall include tenant identity when shared storage is used.

Indexes shall include tenant scope.

---

## 15. Redis Isolation

Redis is a high-risk cross-tenant surface.

### 15.1 Cache Key Rules

Every tenant-scoped cache key shall include tenant identity.

Example:

```text
tenant:{tenantId}:policy:{policyId}
```

### 15.2 Prohibited Cache Keys

```text
policy:{policyId}
artifact:{artifactId}:latest
user:{userId}
```

These are unsafe unless the object is provably global.

### 15.3 Redis Usage Rules

- tenant-aware key namespaces;
- bounded TTL;
- no authoritative business state;
- no unscoped scans;
- tenant-aware rate limits;
- tenant-aware distributed locks;
- metrics by tenant where permitted.

---

# Part VI — Metadata and Configuration Isolation

---

## 16. Tenant Metadata

Tenant metadata may be:

- tenant-owned artifact;
- tenant overlay;
- tenant activation of a global artifact;
- tenant-specific localization;
- tenant-specific document template;
- tenant-specific workflow variant;
- tenant-specific mapping.

### 16.1 Tenant Metadata Requirements

- explicit tenant owner;
- artifact version;
- base version where overlay;
- allowed override scope;
- approval;
- effective dates;
- content hash;
- runtime lineage;
- compatibility validation;
- audit.

### 16.2 Metadata Resolution

Runtime resolution shall include tenant context.

No global artifact shall be assumed when tenant-specific activation is required.

---

## 17. Tenant Configuration

Tenant configuration may include:

- branding;
- locale;
- time zone;
- feature entitlement;
- quotas;
- external endpoints;
- support contacts;
- retention settings;
- notification defaults;
- business calendars.

### 17.1 Configuration Boundary

Configuration shall not contain:

- passwords;
- private keys;
- access tokens;
- domain aggregates;
- unrestricted scripts.

### 17.2 Configuration Precedence

A possible precedence model is:

1. platform default;
2. environment default;
3. domain default;
4. tenant configuration;
5. organization configuration;
6. user preference.

Precedence shall be explicit by configuration type.

---

# Part VII — Identity and Authorization

---

## 18. Tenant Membership

A user may have separate membership in each tenant.

Membership shall define:

- tenant;
- user;
- status;
- effective dates;
- invitation status;
- terms acceptance;
- role assignments;
- organization scope;
- delegated administration scope.

### 18.1 Membership Status

- invited;
- active;
- suspended;
- expired;
- revoked.

### 18.2 Multi-Tenant Users

A user with access to multiple tenants shall explicitly select or establish active tenant context.

The platform shall not infer active tenant from prior activity without a clear and secure session model.

---

## 19. Authorization Scope

Authorization may be scoped by:

- tenant;
- organization;
- organization unit;
- domain;
- resource;
- action;
- metadata namespace;
- environment;
- support role;
- data classification.

### 19.1 Resource Owner Enforcement

The resource-owning service shall enforce authorization.

The API Gateway may perform coarse checks but is not sufficient.

### 19.2 Service Accounts

A service account shall have:

- explicit tenant scope;
- explicit cross-tenant permission if needed;
- limited API scope;
- rotation;
- audit;
- owner.

A platform-wide service identity shall not automatically have access to all tenant data.

---

## 20. Delegated Administration

Tenants may administer:

- users;
- memberships;
- roles;
- organization structure;
- approved metadata overlays;
- configuration;
- integration endpoints;
- branding.

### 20.1 Delegation Limits

Tenant administrators shall not:

- modify platform-global security policy;
- grant permissions they do not possess;
- access another tenant;
- publish unrestricted platform artifacts;
- bypass separation of duties;
- change isolation tier without platform approval.

---

# Part VIII — REST Tenancy

---

## 21. REST Request Model

### 21.1 External Request

An external request shall include authenticated identity.

Tenant context shall be derived from:

- token claims;
- authorized tenant selection;
- gateway policy;
- requested resource ownership.

### 21.2 Internal Request

Internal REST calls shall include:

- service identity;
- tenant context;
- correlation ID;
- trace context;
- user context where acting on behalf of a user;
- idempotency key where relevant.

### 21.3 Tenant Header

A trusted internal header may carry tenant context.

It shall:

- be removed or overwritten at the external boundary;
- be generated by trusted infrastructure;
- be validated by receiving services;
- not be accepted blindly from public clients.

### 21.4 Error Responses

Tenant-related errors shall avoid information leakage.

The response should not confirm existence of another tenant’s resource.

---

## 22. Cross-Tenant APIs

Cross-tenant APIs may be required for:

- platform administration;
- aggregated operations;
- compliance;
- billing;
- support;
- tenant migration.

They shall:

- use dedicated endpoints or permissions;
- avoid reusing ordinary tenant-scoped APIs with hidden bypass flags;
- be audited;
- minimize returned data;
- require elevated authorization;
- apply rate and export controls.

---

# Part IX — Kafka Tenancy

---

## 23. Event Tenant Context

Every tenant-scoped event shall include tenant identity in the event envelope.

### 23.1 Required Fields

- tenant ID;
- event ID;
- event type;
- event version;
- producer;
- correlation ID;
- causation ID;
- occurred time;
- subject ID;
- data classification;
- payload schema reference.

### 23.2 Partitioning

Tenant ID may contribute to the Kafka partition key when ordering per tenant or tenant aggregate is required.

The partition strategy shall also consider hot-tenant risk.

### 23.3 Topic Models

Supported approaches include:

- shared topic with tenant field;
- topic per domain and event type;
- dedicated topic for exceptional tenant isolation;
- dedicated Kafka infrastructure for highest isolation tier.

### 23.4 Consumer Rules

Consumers shall:

- validate tenant context;
- reject malformed events;
- process idempotently;
- preserve tenant scope in downstream calls;
- avoid cross-tenant aggregation unless authorized;
- include tenant in dead-letter metadata.

---

## 24. Dead-Letter and Replay

Dead-letter records shall preserve tenant context.

Replay shall:

- remain tenant-scoped where possible;
- require authorization;
- avoid replaying one tenant’s events into another tenant’s state;
- preserve original event ID;
- use replay correlation;
- produce audit evidence.

---

# Part X — Temporal Tenancy

---

## 25. Workflow Tenant Context

Every tenant-scoped Temporal workflow shall receive tenant context at start.

### 25.1 Workflow Input

The workflow input shall include:

- tenant ID;
- workflow business reference;
- initiating identity or service;
- correlation ID;
- artifact versions;
- domain context;
- security classification.

### 25.2 Search Attributes

Tenant ID should be recorded as a Temporal Search Attribute where supported and authorized.

This enables:

- tenant-scoped workflow operations;
- support lookup;
- metrics;
- stuck-workflow detection;
- controlled cancellation.

### 25.3 Task Queues

Task queues may be:

- shared with tenant context;
- separated by domain;
- separated by workload;
- dedicated for high-isolation tenants.

The choice shall consider:

- isolation;
- scale;
- operations;
- noisy-neighbor risk;
- worker deployment.

### 25.4 Activity Propagation

Every Activity call shall propagate tenant context to:

- REST calls;
- audit;
- logs;
- metrics;
- external integration;
- file and document services.

### 25.5 Workflow Prohibitions

- starting workflow without tenant;
- changing tenant mid-workflow without explicit approved cross-tenant design;
- storing another tenant’s business data;
- using unscoped workflow queries;
- support cancellation without tenant authorization.

---

# Part XI — Search, Reporting, Files, and Documents

---

## 26. Search Isolation

Search indexes may use:

- shared index with tenant field;
- index alias per tenant;
- index per tenant;
- search cluster per tenant for exceptional requirements.

### 26.1 Search Requirements

- tenant filter enforced server-side;
- authorization filter;
- no client-only filtering;
- tenant-aware indexing;
- tenant-aware delete;
- tenant-aware rebuild;
- tenant-aware export;
- tenant-aware diagnostics.

### 26.2 Search Leakage Risk

Search is high risk because:

- indexes duplicate data;
- full-text results can expose fragments;
- aggregations can reveal counts;
- autocomplete can reveal terms;
- caches may reuse queries.

All search features shall be tenant-aware.

---

## 27. Reporting Isolation

Reports shall be:

- tenant-scoped by default;
- authorized;
- based on governed read models or data products;
- audited for sensitive exports;
- restricted by data classification;
- protected against inference through aggregates.

### 27.1 Cross-Tenant Reporting

Cross-tenant reporting is a platform-administration capability.

It shall not be exposed to ordinary tenant users.

---

## 28. File and Object Storage Isolation

Supported storage patterns include:

- shared bucket with tenant prefix;
- bucket per tenant;
- storage account per tenant;
- dedicated storage for isolated deployments.

### 28.1 Object Key

Example:

```text
tenant/{tenantId}/domain/{domain}/resource/{resourceId}/{fileId}
```

### 28.2 File Access

File access shall require:

- tenant context;
- resource authorization;
- classification check;
- retention check;
- audit for sensitive access.

### 28.3 Signed Access

Signed URLs, when used, shall be:

- short-lived;
- tenant-scoped;
- resource-specific;
- non-guessable;
- revocable where possible;
- audited at issuance.

---

## 29. Document Isolation

Generated documents shall record:

- tenant;
- source resource;
- template version;
- generation time;
- access policy;
- retention policy;
- classification;
- content hash;
- storage reference.

Document-generation caches shall be tenant-aware.

---

## 30. Notification Isolation

Notification requests shall include tenant context.

Tenant context may determine:

- branding;
- sender identity;
- provider account;
- template version;
- consent policy;
- localization;
- throttling;
- delivery audit.

A notification shall never use another tenant’s branding, sender, template, or recipient list.

---

# Part XII — Audit and Observability

---

## 31. Tenant Audit

Audit records shall include tenant identity.

### 31.1 Audit Scope

- identity changes;
- role changes;
- tenant configuration;
- metadata publication;
- workflow support actions;
- integration changes;
- data export;
- document access;
- support impersonation;
- tenant suspension;
- tenant migration;
- deletion.

### 31.2 Audit Isolation

Tenant users may access only authorized audit records for their tenant.

Platform auditors may access cross-tenant audit only under dedicated authorization.

---

## 32. Logs and Traces

Logs and traces shall include tenant ID where permitted.

### 32.1 Privacy Considerations

Tenant ID may be sensitive.

Observability access shall be controlled.

### 32.2 Trace Context

A trace spanning services shall preserve:

- tenant ID;
- correlation ID;
- principal;
- workflow ID;
- artifact version;
- service identity.

---

## 33. Metrics

Metrics may be:

- global;
- per service;
- per tenant;
- per isolation tier;
- per domain.

Per-tenant metrics shall avoid exposing sensitive business volume to unauthorized users.

### 33.1 Noisy-Neighbor Metrics

The platform should measure:

- requests per tenant;
- event volume per tenant;
- workflow count per tenant;
- storage growth per tenant;
- cache consumption per tenant;
- integration calls per tenant;
- error rate per tenant;
- throttling per tenant.

---

# Part XIII — Quotas and Noisy-Neighbor Control

---

## 34. Quotas

Quotas may apply to:

- REST requests;
- Kafka production;
- workflow starts;
- workflow concurrency;
- document generation;
- notification volume;
- file storage;
- search requests;
- report execution;
- AI usage;
- metadata publication.

### 34.1 Quota Scope

Quotas may be:

- tenant-wide;
- domain-specific;
- capability-specific;
- user-specific;
- organization-specific;
- time-window based.

### 34.2 Quota Behavior

The platform shall define:

- hard limit;
- soft warning;
- burst allowance;
- reset policy;
- escalation;
- commercial override;
- audit.

---

## 35. Rate Limiting

Rate limiting shall include tenant context.

A global rate limit alone is insufficient.

### 35.1 Objectives

- protect platform stability;
- prevent one tenant from exhausting shared resources;
- enforce commercial plans;
- reduce abuse;
- preserve service objectives.

---

# Part XIV — Backup, Recovery, and Migration

---

## 36. Tenant-Aware Backup

Backup policy shall align with isolation tier.

### 36.1 Shared Storage

When tenants share a database, backup may be shared.

Tenant-specific restore becomes more complex and shall be designed explicitly.

### 36.2 Isolated Database

Database-per-tenant enables:

- tenant-specific backup;
- tenant-specific restore;
- tenant-specific retention.

### 36.3 Backup Metadata

Backup records shall identify:

- tenant scope;
- services included;
- timestamp;
- encryption;
- retention;
- restore point;
- validation status.

---

## 37. Tenant Restore

Tenant-specific restore shall avoid overwriting other tenants.

Possible patterns include:

- restore to temporary database;
- extract tenant data;
- validate;
- import through service-controlled process;
- rebuild search and read models;
- reconcile events;
- audit the restore.

Direct table copying shall be controlled and documented.

---

## 38. Tenant Migration

Migration may include:

- isolation tier change;
- database movement;
- regional movement;
- storage movement;
- service deployment movement;
- tenant merge or split;
- product migration.

### 38.1 Migration Requirements

- source and target inventory;
- compatibility;
- maintenance window;
- data validation;
- event freeze or coordination;
- workflow handling;
- rollback;
- tenant communication;
- audit.

### 38.2 Active Temporal Workflows

Tenant migration shall define how active workflows are handled.

Options include:

- complete before migration;
- pause and resume;
- preserve workflow namespace and workers;
- migrate external references while workflow remains in place.

---

# Part XV — Tenant Suspension and Exit

---

## 39. Suspension

Suspension may restrict:

- user login;
- new transactions;
- metadata publication;
- workflow starts;
- integration calls;
- document generation;
- AI usage.

Suspension shall not automatically:

- delete data;
- terminate active legal obligations;
- stop required retention;
- break recovery;
- hide audit evidence.

### 39.1 Selective Suspension

Different suspension types may exist:

- commercial suspension;
- security suspension;
- operational suspension;
- regulatory suspension;
- partial capability suspension.

---

## 40. Tenant Exit

Tenant exit shall include:

- data inventory;
- data export;
- export format;
- document export;
- metadata export;
- audit export where contractually permitted;
- integration shutdown;
- user disablement;
- secret revocation;
- workflow handling;
- retention;
- deletion;
- legal hold;
- final verification.

### 40.1 Exit Data Package

An exit package may include:

- domain data;
- documents;
- files;
- metadata owned by tenant;
- configuration;
- audit extracts;
- event extracts where agreed;
- schema documentation;
- integrity hashes.

### 40.2 Deletion

Deletion shall be:

- policy-driven;
- auditable;
- verified;
- blocked by legal hold;
- applied to derived systems;
- applied to caches;
- applied to search;
- applied to object storage;
- applied to backups according to retention policy.

---

# Part XVI — Operational Model

---

## 41. Tenant Operations

Tenant operations shall support:

- provisioning;
- activation;
- entitlement;
- quota management;
- monitoring;
- suspension;
- migration;
- export;
- deletion;
- support access;
- incident communication.

### 41.1 Ownership

| Responsibility | Owner |
|---|---|
| Tenant commercial relationship | Business or account owner |
| Tenant platform lifecycle | Tenant Management Team |
| Identity and membership | Identity Team |
| Data isolation | Service and Data Owners |
| Metadata overlays | Domain and Metadata Owners |
| Integration credentials | Integration Team |
| Support access | Support Governance |
| Exit and deletion | Tenant Operations and Data Governance |

---

## 42. Docker Compose and Tenancy

Docker Compose is the current deployment baseline.

### 42.1 Shared Deployment

A shared Compose environment may host multiple tenants when isolation requirements are satisfied.

### 42.2 Dedicated Deployment

A dedicated tenant may use:

- separate Compose project;
- separate networks;
- separate volumes;
- separate databases;
- separate configuration;
- separate secret scope.

### 42.3 Compose Project Naming

Example:

```text
platform-shared
tenant-acme-insurance
tenant-contoso-bank
```

### 42.4 Explicit Operational Constraints

Docker Compose does not automatically provide:

- tenant-aware scheduling;
- tenant-aware autoscaling;
- automated multi-host placement;
- automated failover.

These responsibilities shall be designed and operated explicitly.

---

# Part XVII — APIs and Events

---

## 43. Tenant Management APIs

Examples:

```http
POST /api/v1/tenants
GET /api/v1/tenants/{tenantId}
POST /api/v1/tenants/{tenantId}/activate
POST /api/v1/tenants/{tenantId}/suspend
POST /api/v1/tenants/{tenantId}/resume
POST /api/v1/tenants/{tenantId}/terminate
POST /api/v1/tenants/{tenantId}/exports
POST /api/v1/tenants/{tenantId}/migrations
```

### 43.1 Membership APIs

```http
POST /api/v1/tenants/{tenantId}/memberships
GET /api/v1/tenants/{tenantId}/memberships
POST /api/v1/tenants/{tenantId}/memberships/{membershipId}/roles
DELETE /api/v1/tenants/{tenantId}/memberships/{membershipId}
```

All APIs shall use REST and OpenAPI.

---

## 44. Tenant Events

| Event | Meaning |
|---|---|
| `TenantContracted.v1` | Tenant agreement completed |
| `TenantProvisioningStarted.v1` | Provisioning began |
| `TenantProvisioned.v1` | Provisioning completed |
| `TenantActivated.v1` | Tenant became active |
| `TenantSuspended.v1` | Tenant was suspended |
| `TenantResumed.v1` | Tenant resumed |
| `TenantMigrationStarted.v1` | Migration began |
| `TenantMigrationCompleted.v1` | Migration completed |
| `TenantTerminationStarted.v1` | Exit process began |
| `TenantArchived.v1` | Tenant archived |
| `TenantDeleted.v1` | Deletion completed |

### 44.1 Event Security

Tenant lifecycle events may contain sensitive operational information.

Consumers shall be explicitly authorized.

---

# Part XVIII — Testing

---

## 45. Tenant Isolation Tests

Every tenant-aware service shall include automated tests for:

- valid tenant access;
- invalid tenant access;
- missing tenant context;
- forged tenant context;
- cross-tenant resource identifier;
- cache-key isolation;
- search isolation;
- event propagation;
- workflow propagation;
- file access;
- report export;
- administrator scope;
- service-account scope.

---

## 46. Cross-Tenant Penetration Testing

Security testing shall include:

- identifier substitution;
- token tenant manipulation;
- header injection;
- cache poisoning;
- search inference;
- file URL reuse;
- report aggregation leakage;
- event replay across tenant;
- workflow query across tenant;
- support impersonation misuse.

---

## 47. Provisioning Tests

Provisioning tests shall verify:

- idempotency;
- isolation resources;
- default metadata;
- initial admin;
- quotas;
- entitlements;
- integration configuration;
- audit;
- cleanup after failure.

---

## 48. Tenant Exit Tests

Exit tests shall verify:

- export completeness;
- credential revocation;
- integration shutdown;
- workflow handling;
- search deletion;
- cache deletion;
- file and document handling;
- audit retention;
- legal-hold blocking;
- deletion evidence.

---

# Part XIX — Anti-Patterns

---

## 49. Prohibited Multi-Tenancy Anti-Patterns

### 49.1 Tenant ID from Untrusted Header

External clients shall not determine tenant scope through an unchecked header.

### 49.2 Optional Tenant Filter

Tenant filtering shall not depend on developers remembering to add a predicate manually.

### 49.3 Tenantless Cache Keys

Tenant-owned data shall not be cached without tenant scope.

### 49.4 Global Search Without Authorization Filter

Client-side filtering is prohibited.

### 49.5 Tenant-Specific Source Branch

Tenant variation shall not be implemented through code forks.

### 49.6 Shared Credentials Across Tenants

Credentials shall be scoped appropriately.

### 49.7 Organization Used as Tenant

Business hierarchy shall not replace isolation identity.

### 49.8 Workflow Without Tenant

A tenant-scoped workflow shall not start without tenant context.

### 49.9 Event Without Tenant

A tenant-scoped event shall not omit tenant identity.

### 49.10 Shared Object Path Without Tenant Prefix

Tenant-owned files shall not use ambiguous global paths.

### 49.11 Support Backdoor

Support access shall not bypass authorization or audit.

### 49.12 Tenant Deletion Limited to Primary Database

Deletion shall include derived and replicated systems.

---

# Part XX — Governance

---

## 50. Tenant Architecture Review Questions

Every service design shall answer:

1. Is the service tenant-aware?
2. How is tenant context established?
3. How is tenant context propagated?
4. How is tenant context validated?
5. Which isolation model is used?
6. How is tenant identity represented in storage?
7. How are unique constraints tenant-scoped?
8. How are caches isolated?
9. How are events tenant-scoped?
10. How are Temporal workflows tenant-scoped?
11. How are files and documents isolated?
12. How is search isolated?
13. How is reporting isolated?
14. How are support actions authorized?
15. How is tenant-specific restore performed?
16. How is tenant migration performed?
17. How is tenant exit performed?
18. Which quotas apply?
19. What noisy-neighbor controls exist?
20. How is tenant leakage tested?

---

## 51. Fitness Functions

Automated controls should verify:

- tenant column in tenant-owned tables;
- tenant-aware repository methods;
- tenant in cache keys;
- tenant in event envelope;
- tenant in Temporal workflow input;
- tenant in object keys;
- tenant in audit;
- no external tenant-header trust;
- cross-tenant tests;
- tenant-scoped unique constraints;
- tenant-aware search filters;
- tenant-aware metrics where required;
- tenant overlay compatibility;
- no hardcoded tenant identifiers.

---

# Part XXI — Advantages

---

## 52. Advantages

### 52.1 Commercial Flexibility

The platform can support multiple service tiers and isolation levels.

### 52.2 Security

Tenant identity becomes an enforceable boundary.

### 52.3 Controlled Customization

Tenant differences use configuration and metadata overlays.

### 52.4 Operational Visibility

Usage and incidents can be understood per tenant.

### 52.5 Domain Reuse

Platform capabilities can serve multiple tenants and domains.

### 52.6 Migration Flexibility

Isolation tiers can evolve when supported by planned migration.

---

# Part XXII — Limitations and Trade-Offs

---

## 53. Limitations

### 53.1 Higher Testing Burden

Every stateful capability must be tested for cross-tenant leakage.

### 53.2 Isolation Cost

Stronger isolation increases infrastructure and operational cost.

### 53.3 Restore Complexity

Tenant-specific restore is difficult in shared databases.

### 53.4 Migration Complexity

Changing isolation tiers requires careful data and workflow handling.

### 53.5 Observability Sensitivity

Tenant-aware telemetry can expose sensitive usage information.

### 53.6 Operational Fleet Growth

Database-per-tenant and deployment-per-tenant increase fleet management complexity.

---

## 54. Trade-Off Matrix

| Decision | Benefit | Cost |
|---|---|---|
| Shared database | Density and cost | Higher leakage and restore risk |
| Database per tenant | Strong isolation | Operational fleet complexity |
| Shared Kafka topics | Simplicity | Strong tenant-validation requirement |
| Dedicated topic | Isolation | Topic proliferation |
| Shared Temporal task queue | Efficiency | Noisy-neighbor risk |
| Dedicated task queue | Isolation | Worker complexity |
| Tenant overlays | Flexible customization | Resolution complexity |
| Per-tenant metrics | Better operations | Privacy and metric cardinality |

---

# Part XXIII — Risks

---

## 55. Multi-Tenancy Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| TEN-001 | Missing tenant filter | Cross-tenant disclosure | Central tenant enforcement and tests |
| TEN-002 | Cache collision | Data leakage | Tenant-aware keys |
| TEN-003 | Search leakage | Sensitive disclosure | Server-side tenant and authorization filter |
| TEN-004 | Event tenant mismatch | Wrong tenant mutation | Envelope validation |
| TEN-005 | Workflow tenant mismatch | Cross-tenant effect | Immutable workflow tenant context |
| TEN-006 | Shared restore overwrites data | Data loss | Tenant-aware restore process |
| TEN-007 | Support privilege misuse | Unauthorized access | Scoped support sessions and audit |
| TEN-008 | Tenant overlay conflict | Incorrect behavior | Deterministic precedence |
| TEN-009 | Noisy tenant exhausts capacity | Availability degradation | Quotas and rate limits |
| TEN-010 | Tenant deletion incomplete | Compliance failure | Full-system deletion inventory |
| TEN-011 | Isolation tier undocumented | Contract and security mismatch | Explicit tenant profile |
| TEN-012 | Hardcoded tenant logic | Upgrade complexity | Metadata and configuration |

---

# Part XXIV — Future Extensions

---

## 56. Future Extensions

Future versions may add:

- regional tenant residency;
- tenant-specific encryption keys;
- tenant-specific Kafka infrastructure;
- tenant-specific Temporal namespaces;
- tenant marketplace packages;
- tenant self-service provisioning;
- automated isolation-tier migration;
- tenant billing and metering;
- cross-tenant consortium models;
- cryptographic tenant attestations;
- tenant data clean rooms;
- advanced tenant-level AI governance;
- cluster-based tenant placement.

---

## 57. Open Questions

1. Which isolation tiers will be commercially supported?
2. Which services use shared database versus isolated database?
3. Which tenants require dedicated deployment?
4. Will PostgreSQL Row-Level Security be mandatory for shared databases?
5. How will tenant-specific restore be implemented?
6. What tenant context claims will appear in access tokens?
7. How will multi-tenant users select active tenant?
8. Which tenant headers are used internally?
9. Which Kafka topic model will be adopted?
10. Will Temporal namespaces be shared or tenant-specific?
11. Which task queues require tenant isolation?
12. Which object-storage isolation model will be used?
13. Which search isolation model will be used?
14. What quotas are required in the first release?
15. Which tenant events are exposed to domain services?
16. How will tenant migration handle active workflows?
17. What is the tenant deletion evidence model?
18. Which support roles can access multiple tenants?
19. How will data residency be represented?
20. Which tenant-level metrics are commercially visible?

---

## 58. References

### 58.1 Repository References

- [`01-master-prompt.md`](./01-master-prompt.md)
- [`02-platform-vision.md`](./02-platform-vision.md)
- [`03-business-context.md`](./03-business-context.md)
- [`04-architecture-principles.md`](./04-architecture-principles.md)
- [`05-quality-attributes.md`](./05-quality-attributes.md)
- [`06-platform-capability-map.md`](./06-platform-capability-map.md)
- [`07-domain-platform-boundaries.md`](./07-domain-platform-boundaries.md)
- [`08-design-time-runtime-separation.md`](./08-design-time-runtime-separation.md)
- [`09-metadata-driven-platform-principles.md`](./09-metadata-driven-platform-principles.md)
- `11-security-principles.md`
- `12-integration-principles.md`
- `13-data-principles.md`
- `14-cloud-native-principles.md`
- `17-governance-model.md`

### 58.2 External References

- Domain-Driven Design by Eric Evans
- Implementing Domain-Driven Design by Vaughn Vernon
- Designing Data-Intensive Applications by Martin Kleppmann
- Software Architecture: The Hard Parts by Neal Ford, Mark Richards, Pramod Sadalage, and Zhamak Dehghani
- OAuth 2.0
- OpenID Connect
- OpenAPI Specification
- AsyncAPI Specification
- PostgreSQL Row-Level Security concepts
- Docker Compose Specification
- Temporal durable-execution principles
- OpenTelemetry

---

## 59. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- tenant definition is accepted;
- tenant, organization, identity, and business-person distinctions are accepted;
- tenant lifecycle is accepted;
- context establishment and propagation are accepted;
- isolation tiers are accepted;
- database, cache, event, workflow, search, file, and document isolation principles are accepted;
- delegated administration is accepted;
- provisioning and exit requirements are accepted;
- Docker Compose tenancy patterns are accepted;
- multi-tenancy anti-patterns are accepted.

This document may move from `Review` to `Approved` when:

- initial isolation tiers are selected;
- tenant token claims are defined;
- shared-database enforcement is designed;
- Kafka and Temporal tenant models are approved;
- tenant-aware backup and restore are designed;
- tenant provisioning ownership is assigned;
- tenant exit and deletion policy is approved;
- required fitness functions are implemented or scheduled.
