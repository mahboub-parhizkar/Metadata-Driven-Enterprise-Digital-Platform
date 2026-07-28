# Deployment Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-004  
Owner: Platform Operations Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the deployment architecture of the Metadata-Driven Enterprise Digital Platform.

It translates the logical and runtime architecture into deployable units, container images, Docker Compose profiles, environment topologies, networks, persistent volumes, configuration, secrets, stateful infrastructure, deployment sequencing, scaling patterns, availability controls, release strategies, rollback procedures, observability, backup integration, and production-readiness expectations.

Docker Compose is the current deployment baseline.

The architecture does not assume a cluster orchestrator. A future orchestrator may be introduced only through an Architecture Decision Record based on measurable operational need.

---

## 2. Related Documents

This document refines:

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
- [`../foundation/10-multi-tenancy-principles.md`](../foundation/10-multi-tenancy-principles.md)
- [`../foundation/11-security-principles.md`](../foundation/11-security-principles.md)
- [`../foundation/13-data-principles.md`](../foundation/13-data-principles.md)
- [`../foundation/14-cloud-native-principles.md`](../foundation/14-cloud-native-principles.md)
- [`../foundation/17-governance-model.md`](../foundation/17-governance-model.md)

---

## 3. Scope

### 3.1 In Scope

- deployment units;
- Docker image standards;
- Docker Compose structure;
- environment profiles;
- network segmentation;
- persistent storage;
- configuration and secrets;
- startup and shutdown;
- health checks;
- release sequencing;
- deployment strategies;
- scaling;
- availability;
- rollback and roll-forward;
- backup integration;
- observability integration;
- production readiness.

### 3.2 Out of Scope

- exact host names and IP addresses;
- cloud-vendor-specific services;
- detailed firewall rules;
- detailed database tuning;
- final disaster-recovery runbooks;
- future orchestrator selection;
- exact production sizing.

---

## 4. Deployment Objectives

The deployment architecture shall:

1. Package every deployable service as an immutable Docker image.
2. Promote the same image across environments.
3. Externalize configuration and secrets.
4. Keep durable state outside application containers.
5. Provide startup, readiness, and liveness health.
6. Support graceful startup and shutdown.
7. Support controlled migration, deployment, validation, and rollback.
8. Preserve tenant isolation and service-owned data.
9. Support independent service and worker scaling.
10. Integrate logs, metrics, traces, backup, and recovery.
11. Remain practical for Docker Compose.
12. Preserve a future migration path without premature complexity.

---

# Part I — Deployment Principles

## 5. Immutable Images

Every deployable application component shall be delivered as an immutable Docker image.

A release image shall be identifiable by:

- semantic version;
- source revision;
- build number;
- image digest;
- build timestamp;
- software bill of materials;
- scan status;
- provenance.

Production shall not rely on a mutable `latest` tag.

## 6. Build Once, Promote Many

The same image shall be promoted through development, integration, staging, and production.

Environment differences shall come from:

- configuration;
- secrets;
- feature entitlements;
- metadata activation;
- resource allocation;
- deployment profile.

Images shall not be rebuilt merely to change an endpoint or environment value.

## 7. Disposable Application Containers

Application containers shall be replaceable.

Authoritative state shall remain in approved external stores such as:

- PostgreSQL;
- MongoDB where justified;
- Kafka;
- Temporal persistence;
- object storage;
- search stores;
- approved backup systems.

Local container filesystems shall not contain authoritative business state.

## 8. Explicit Ownership

Every deployment unit shall have:

- owner;
- repository;
- image;
- configuration;
- secrets;
- dependencies;
- health checks;
- resource expectations;
- runbook;
- service objective;
- backup or rebuild strategy.

---

# Part II — Deployment Units

## 9. Deployment Unit Categories

### 9.1 Frontend Applications

Examples:

- Customer Web;
- Staff Portal;
- Product Studio;
- Administration Portal;
- Support Portal.

A frontend application may be deployed as static assets served from an approved web runtime image.

### 9.2 REST API Services

Examples:

- Metadata Service;
- Identity Platform;
- Tenant Management;
- Policy Service;
- Endorsement Service;
- Claims Service;
- Billing Service;
- Audit Service;
- AI Gateway.

Each API service is independently packaged.

### 9.3 Background Workers

Examples:

- outbox publisher;
- Kafka consumer;
- document renderer;
- notification dispatcher;
- search indexer;
- reporting projector;
- connector worker;
- AI evaluation worker.

### 9.4 Temporal Workers

Temporal workers should be separate from public APIs when task queues, scaling, permissions, or deployment cadence differ.

### 9.5 Migration Jobs

Database migrations shall run through controlled migration jobs or controlled startup procedures.

Migration jobs shall not remain running after completion.

### 9.6 Stateful Infrastructure

Examples:

- PostgreSQL;
- MongoDB;
- Kafka;
- Temporal Server;
- Redis;
- object storage;
- search platform;
- observability stores.

---

## 10. Logical-to-Deployment Mapping

| Logical Capability | Typical Deployment Unit |
|---|---|
| Product Studio UI | Frontend image |
| Studio API | Spring Boot service image |
| Metadata Service | Spring Boot service image |
| Metadata Resolver | Dedicated service or runtime module image |
| Rule Engine | Spring Boot service image |
| Decision Engine | Spring Boot service image |
| Workflow API | Spring Boot service image |
| Temporal Workers | Worker image by task-queue group |
| Domain Service | Spring Boot service image |
| Connector Runtime | Connector service or worker image |
| Document Renderer | Worker image |
| Notification Dispatcher | Worker image |
| Search Indexer | Kafka consumer image |
| AI Gateway | Spring Boot service image |
| Database Migration | Ephemeral migration image |

---

# Part III — Docker Image Standards

## 11. Java 21 Service Image

A Java service image shall:

- use an approved Java 21 runtime base;
- use multi-stage build where appropriate;
- run as non-root;
- expose only required ports;
- contain no unnecessary build tools;
- define an explicit startup command;
- define JVM resource behavior;
- include version metadata;
- emit logs to standard output and error;
- support graceful termination;
- expose health endpoints.

### 11.1 JVM Runtime Controls

Each Java service shall define:

- heap strategy;
- maximum memory;
- thread-pool limits;
- connection-pool limits;
- garbage-collection settings where needed;
- timezone;
- locale;
- temporary-directory behavior.

## 12. Frontend Image

A frontend image shall:

- contain only built assets and required runtime;
- avoid build-time secrets;
- serve immutable assets with suitable cache headers;
- expose runtime configuration safely;
- define health behavior;
- avoid tenant-specific production values in the image;
- support content-security controls.

## 13. Image Security

Images shall be:

- based on approved base images;
- version-pinned;
- scanned;
- associated with a software bill of materials;
- rebuilt when critical base-image vulnerabilities are remediated;
- signed or attested when the selected supply-chain process supports it.

---

# Part IV — Docker Compose Architecture

## 14. Compose Baseline

Docker Compose shall describe:

- services;
- images;
- networks;
- volumes;
- configuration;
- secret references;
- dependencies;
- health checks;
- restart policies;
- resource constraints where supported;
- profiles;
- environment-specific overrides.

## 15. Canonical Compose Structure

```text
deploy/
  compose/
    compose.yml
    compose-edge.yml
    compose-platform.yml
    compose-design-time.yml
    compose-insurance.yml
    compose-integration.yml
    compose-data.yml
    compose-observability.yml
    compose-ai.yml

    overrides/
      compose.local.yml
      compose.ci.yml
      compose.integration.yml
      compose.staging.yml
      compose.production.yml

    env/
      local.env.example
      integration.env.example
      staging.env.example
      production.env.example

    secrets/
      README.md

    scripts/
      start.sh
      stop.sh
      migrate.sh
      smoke-test.sh
      backup.sh
      restore-validate.sh
      status.sh
```

Secret values shall not be committed.

## 16. Compose Profiles

Recommended profiles include:

- `edge`;
- `platform-core`;
- `design-time`;
- `insurance-core`;
- `integration`;
- `documents`;
- `analytics`;
- `observability`;
- `ai`;
- `developer-tools`;
- `test-support`.

```mermaid
flowchart LR
    Data["data"]
    Edge["edge"]
    Platform["platform-core"]
    Studio["design-time"]
    Insurance["insurance-core"]
    Integration["integration"]
    Observe["observability"]
    AI["ai"]

    Data --> Platform
    Data --> Insurance
    Data --> Integration
    Data --> AI
    Edge --> Platform
    Edge --> Insurance
    Platform --> Studio
    Platform --> Insurance
    Platform --> Integration
    Observe --> Platform
    Observe --> Insurance
    Observe --> Integration
    Observe --> AI
```

## 17. Service Naming

Service names shall be stable, lowercase, and hyphenated.

Examples:

```text
api-gateway
metadata-service
metadata-resolver
policy-service
endorsement-service
temporal-worker-endorsement
connector-runtime
document-worker
audit-service
```

## 18. Compose Project Naming

Examples:

```text
enterprise-platform-local
enterprise-platform-integration
enterprise-platform-staging
enterprise-platform-production
enterprise-platform-tenant-acme
```

---

# Part V — Environment Model

## 19. Local Development

Local development shall support:

- fast startup;
- selected profiles;
- source debugging;
- Testcontainers;
- synthetic data;
- isolated developer state;
- mock providers.

A developer should be able to start only the capabilities needed for the task.

## 20. Continuous Integration

CI environments shall be:

- ephemeral;
- automated;
- reproducible;
- isolated;
- seeded with test data;
- cleaned after execution.

Testcontainers should support service-level integration tests. Compose may support larger multi-service suites.

## 21. Shared Development

A shared development environment may provide:

- common infrastructure;
- selected platform services;
- test identity;
- mock external providers;
- shared observability;
- seeded tenants.

It shall not contain production secrets or production personal data.

## 22. Integration Environment

The integration environment validates:

- service contracts;
- Kafka events;
- Temporal workflows;
- connector behavior;
- metadata publication;
- tenant isolation;
- end-to-end journeys.

## 23. Staging

Staging shall be production-like in:

- images;
- configuration structure;
- network segmentation;
- secret injection;
- observability;
- migrations;
- backup validation;
- release procedure.

## 24. Production

Production shall define:

- controlled image promotion;
- approved configuration;
- protected secrets;
- resource limits;
- monitoring;
- backup;
- restore;
- incident ownership;
- release windows;
- rollback;
- support access;
- security controls.

---

# Part VI — Deployment Topologies

## 25. Local Single-Host Topology

```mermaid
flowchart TB
    Developer["Developer Workstation"]
    Compose["Docker Compose Project"]
    Apps["Application Containers"]
    Infra["Local Infrastructure Containers"]
    Tools["Developer Tools"]

    Developer --> Compose
    Compose --> Apps
    Compose --> Infra
    Compose --> Tools
```

This topology is intended for development and test.

## 26. Controlled Single-Host Production Topology

```mermaid
flowchart TB
    Internet["Users and Partners"]
    Edge["Reverse Proxy / API Gateway"]
    Apps["Application and Worker Containers"]
    Data["Stateful Infrastructure"]
    Backup["External Backup Target"]
    Observe["Monitoring and Security"]
    Admin["Protected Administration"]

    Internet --> Edge
    Edge --> Apps
    Apps --> Data
    Data --> Backup
    Apps --> Observe
    Data --> Observe
    Admin --> Edge
    Admin --> Apps
    Admin --> Data
```

### 26.1 Limitations

A single-host production deployment has:

- a host single point of failure;
- maintenance downtime risk;
- limited workload relocation;
- limited rolling deployment;
- limited horizontal scaling.

It requires explicit risk acceptance.

## 27. Controlled Multi-Host Topology

```mermaid
flowchart TB
    Internet["Users and Partners"]
    EdgeA["Edge Host A"]
    EdgeB["Edge Host B"]
    AppA["Application Host A"]
    AppB["Application Host B"]
    Worker["Worker Host"]
    Data["Stateful Infrastructure"]
    Observe["Observability"]
    Backup["Backup Target"]

    Internet --> EdgeA
    Internet --> EdgeB
    EdgeA --> AppA
    EdgeA --> AppB
    EdgeB --> AppA
    EdgeB --> AppB
    AppA --> Data
    AppB --> Data
    Worker --> Data
    AppA --> Observe
    AppB --> Observe
    Worker --> Observe
    Data --> Observe
    Data --> Backup
```

Docker Compose does not schedule workloads across hosts automatically.

A multi-host topology therefore requires:

- explicit host assignment;
- deployment scripts;
- routing configuration;
- health validation;
- replacement procedures;
- configuration synchronization.

## 28. Dedicated Tenant Topology

A dedicated tenant deployment may isolate:

- Compose project;
- networks;
- application services;
- databases;
- Kafka topics or infrastructure;
- object-storage namespace;
- secrets;
- observability views.

Dedicated deployment is an isolation option, not the universal default.

---

# Part VII — Network Architecture

## 29. Logical Networks

Recommended networks include:

- `edge-network`;
- `application-network`;
- `data-network`;
- `integration-network`;
- `observability-network`;
- `management-network`.

## 30. Network Responsibilities

### 30.1 Edge Network

Contains public entry components such as reverse proxy and API Gateway.

### 30.2 Application Network

Contains platform APIs, domain APIs, and workers.

### 30.3 Data Network

Contains PostgreSQL, MongoDB, Kafka, Temporal persistence, Redis, object storage, and search stores.

### 30.4 Integration Network

Contains connector runtime and controlled external egress.

### 30.5 Management Network

Contains protected health, metrics, administration, and operator interfaces.

## 31. Exposure Rules

- databases are never public;
- Kafka is not exposed to ordinary external partners;
- Temporal administration is protected;
- service metrics are protected;
- public traffic enters through controlled edge components;
- direct service exposure requires approval;
- connector destinations are controlled.

---

# Part VIII — Configuration and Secrets

## 32. Configuration Sources

Configuration may come from:

- environment variables;
- mounted files;
- Configuration Service;
- Compose overrides;
- approved host configuration.

Configuration includes:

- endpoints;
- timeouts;
- retries;
- feature flags;
- logging;
- pools;
- worker concurrency;
- resource behavior.

Tenant business configuration shall not be encoded as host environment variables.

## 33. Secrets

Secrets include:

- database passwords;
- Kafka credentials;
- provider API keys;
- signing keys;
- encryption keys;
- SMTP credentials;
- private certificates.

Secrets shall be:

- injected at runtime;
- encrypted at rest;
- access-controlled;
- rotatable;
- excluded from source control;
- excluded from images;
- excluded from logs.

## 34. Configuration Validation

Every service shall validate critical configuration during startup.

Invalid configuration shall prevent readiness and produce a clear diagnostic.

---

# Part IX — Persistent Storage

## 35. Volume Governance

Every persistent volume shall define:

- owner;
- purpose;
- service;
- path;
- capacity;
- backup;
- encryption;
- retention;
- restore;
- cleanup.

## 36. Database Volumes

Database volumes shall be:

- durable;
- monitored;
- backed up;
- separated by environment;
- isolated by tenant where required;
- inaccessible to unrelated services.

## 37. Kafka Storage

Kafka storage shall define:

- ownership;
- retention;
- capacity;
- topic criticality;
- replication model where used;
- recovery strategy;
- operational runbook.

## 38. Temporal Persistence

Temporal persistence shall have:

- dedicated ownership;
- backup;
- restore;
- compatibility management;
- capacity monitoring;
- workflow retention policy.

## 39. Object Storage

Object storage may hold:

- uploads;
- generated documents;
- immutable metadata packages;
- approved exports;
- backup material where appropriate.

Namespaces shall preserve tenant and environment isolation.

## 40. Redis

Redis is non-authoritative.

The platform shall be able to rebuild cached state after Redis loss.

---

# Part X — Health and Lifecycle

## 41. Health Endpoints

Every service shall expose:

- startup health;
- readiness;
- liveness.

Readiness shall represent whether the service can safely accept work.

Liveness shall represent whether the process should remain running.

## 42. Dependency Health

Dependencies shall be classified as:

- mandatory;
- degraded;
- optional.

A service shall not become unready solely because an optional dependency is unavailable.

## 43. Startup Sequence

A typical startup sequence is:

1. stateful infrastructure;
2. schema migrations;
3. platform core;
4. domain services;
5. workers;
6. Integration Hub;
7. Product Studio;
8. observability dashboards;
9. smoke tests.

Compose startup order does not replace readiness checks.

## 44. Graceful Shutdown

A service shall:

- stop receiving new traffic;
- stop polling for new work;
- finish or checkpoint active work;
- release leases;
- close connections;
- flush telemetry;
- terminate within a defined deadline.

---

# Part XI — Database Migration Deployment

## 45. Migration Strategy

Flyway or Liquibase shall manage database migrations.

Supported modes include:

- dedicated migration job;
- controlled startup migration;
- operator-triggered migration.

## 46. Migration Sequencing

A safe sequence may be:

1. additive schema change;
2. new service deployment;
3. data backfill;
4. traffic switch;
5. deprecated-field removal in a later release.

## 47. Migration Ownership

Each service owns migrations for its database.

No central migration process shall modify another service’s schema without ownership approval.

---

# Part XII — Release and Deployment

## 48. Release Package

A release package may contain:

- Docker images;
- Compose manifests;
- configuration;
- migrations;
- metadata packages;
- OpenAPI contracts;
- event schemas;
- release notes;
- runbooks;
- rollback instructions.

## 49. Deployment Pipeline

```mermaid
flowchart LR
    Source["Source Commit"]
    Build["Build and Test"]
    Scan["Scan and SBOM"]
    Registry["Publish Image"]
    Promote["Promote Release"]
    Migrate["Run Migrations"]
    Deploy["Deploy Services"]
    Validate["Health and Smoke Tests"]
    Activate["Activate Metadata"]
    Observe["Observe Release"]

    Source --> Build --> Scan --> Registry --> Promote --> Migrate --> Deploy --> Validate --> Activate --> Observe
```

## 50. Deployment Strategies

### 50.1 Recreate

Suitable for development, test, non-critical services, or approved maintenance windows.

### 50.2 Side-by-Side

Old and new versions run concurrently.

Requires compatible APIs, data schemas, and routing.

### 50.3 Blue-Green

May be implemented with duplicate application capacity and controlled traffic switching.

### 50.4 Canary

May target a tenant, cohort, or request percentage where routing supports it.

Docker Compose does not provide canary behavior automatically.

## 51. Release Order

A typical release order is:

1. additive database migration;
2. backward-compatible producers;
3. backward-compatible consumers;
4. service deployment;
5. worker deployment;
6. metadata activation;
7. deprecated behavior removal later.

## 52. Smoke Tests

Post-deployment validation shall check:

- service health;
- authentication;
- tenant selection;
- metadata resolution;
- one safe domain query;
- one safe command path;
- Kafka publication;
- Temporal worker polling;
- connector health;
- document generation;
- observability.

---

# Part XIII — Rollback and Roll-Forward

## 53. Rollback Scope

Rollback may involve:

- image version;
- Compose manifest;
- configuration;
- metadata activation;
- connector version;
- mapping version;
- workflow worker version.

## 54. Rollback Constraints

Rollback may be unsafe when:

- a migration is destructive;
- new events are incompatible;
- workflow history requires new code;
- business effects are irreversible.

In these cases, roll-forward may be required.

## 55. Metadata Rollback

Metadata rollback normally means activating a previous immutable version.

Historical executions remain linked to the original version.

## 56. Workflow Rollback

Temporal worker rollback shall remain replay-safe for existing workflow histories.

---

# Part XIV — Scaling

## 57. Horizontal Scaling

Stateless APIs may run multiple instances when:

- state is externalized;
- routing supports multiple instances;
- sessions are externalized or token-based;
- caches are safe;
- database pools remain bounded;
- each instance exposes health.

## 58. Worker Scaling

### 58.1 Kafka Consumers

Scale through partitions, consumer groups, and controlled concurrency.

### 58.2 Temporal Workers

Scale by task queue, workflow type, Activity type, backlog, and queue latency.

### 58.3 Document Workers

Scale according to queue depth, CPU, memory, and temporary storage.

## 59. Vertical Scaling

Vertical scaling may be suitable for databases, Kafka, search, document rendering, and early production.

It shall not be the only strategy for unbounded growth.

## 60. Resource Limits

Every service shall define maximum and expected:

- CPU;
- memory;
- threads;
- connections;
- temporary disk;
- queue depth;
- concurrency.

---

# Part XV — Availability

## 61. Application Availability

Critical stateless services may run multiple instances behind routing.

Availability design shall consider:

- host failure;
- process failure;
- database failure;
- network failure;
- provider failure;
- worker failure.

## 62. Stateful Availability

Stateful systems may require replication, standby, backup, restore, failover procedures, and maintenance windows.

## 63. Product Studio Availability

Product Studio may have a lower availability objective than runtime.

Runtime shall continue to execute already published artifacts while Product Studio is unavailable.

## 64. External Provider Availability

Provider failures shall be isolated through:

- timeouts;
- bounded retries;
- circuit breakers;
- queueing;
- Temporal;
- manual review;
- approved alternatives.

---

# Part XVI — Observability Deployment

## 65. Telemetry Collection

All services shall emit OpenTelemetry-compatible telemetry.

The deployment shall collect:

- traces;
- metrics;
- logs.

## 66. Log Handling

Containers shall write logs to standard output and error.

They shall not rely on local log files.

## 67. Management Endpoints

Metrics and detailed health endpoints shall remain on protected management networks.

## 68. Deployment Dashboards

Dashboards should expose:

- container status;
- service health;
- restart count;
- CPU and memory;
- disk;
- Kafka lag;
- Temporal queue latency;
- database health;
- provider health;
- backup status.

---

# Part XVII — Security Deployment Controls

## 69. Container Privileges

Containers shall:

- run as non-root;
- use least privilege;
- avoid privileged mode;
- avoid host mounts unless approved;
- avoid Docker socket access;
- use read-only filesystems where practical.

## 70. Port Exposure

Only required ports shall be exposed.

Internal and management ports shall remain private.

## 71. Certificate Management

The deployment shall define:

- certificate owner;
- issuance;
- renewal;
- storage;
- rotation;
- expiry alerting;
- rollback.

## 72. Administrative Access

Administrative access shall be:

- authenticated;
- multi-factor protected;
- role-restricted;
- audited;
- time-limited where practical;
- separated from ordinary user traffic.

---

# Part XVIII — Backup and Recovery Integration

## 73. Backup Integration

Backups shall cover:

- service databases;
- Temporal persistence;
- object storage;
- critical metadata packages;
- configuration recovery;
- secret-recovery procedures;
- Kafka state according to recovery strategy.

## 74. Restore Validation

Restore tests shall verify:

- data integrity;
- schema compatibility;
- service startup;
- tenant isolation;
- object references;
- workflow references;
- event reconciliation;
- smoke tests.

## 75. Host Rebuild

A host shall be rebuildable from:

- approved operating-system baseline;
- Docker installation;
- Compose manifests;
- configuration;
- secrets;
- images;
- restored state.

Undocumented host customization is prohibited.

---

# Part XIX — Production Readiness

## 76. Production Readiness Checklist

A production deployment shall confirm:

1. owner assigned;
2. image immutable;
3. scan passed;
4. configuration validated;
5. secrets injected securely;
6. health checks configured;
7. resource limits defined;
8. migrations tested;
9. rollback or roll-forward plan approved;
10. observability active;
11. alerts configured;
12. runbook available;
13. backup configured;
14. restore tested where required;
15. tenant isolation tested;
16. security review complete;
17. support access defined;
18. release notes available;
19. smoke tests automated;
20. unresolved risks accepted.

## 77. Production Compose Eligibility

Docker Compose may be used in production when:

- workload scale is understood;
- availability needs are achievable;
- host recovery is acceptable;
- deployment frequency is manageable;
- service count is manageable;
- stateful infrastructure is supportable;
- monitoring is complete;
- risks are approved.

## 78. Future Orchestrator Trigger

A future orchestrator evaluation may be triggered by:

- many hosts requiring automated scheduling;
- repeated placement errors;
- need for automated self-healing;
- need for autoscaling;
- high deployment frequency;
- multi-region operation;
- complex tenant placement;
- operational cost exceeding migration cost;
- availability objectives not achievable with the current model.

The decision requires an ADR.

---

# Part XX — Deployment Testing

## 79. Image Tests

- image builds;
- image starts;
- non-root execution;
- health checks;
- configuration validation;
- graceful shutdown;
- secret absence;
- vulnerability policy.

## 80. Compose Tests

- profile startup;
- network connectivity;
- dependency readiness;
- volume persistence;
- migration;
- secret injection;
- restart policy;
- smoke tests;
- clean shutdown.

## 81. Failure Tests

- application restart;
- host restart;
- database restart;
- Kafka restart;
- Temporal restart;
- Redis loss;
- disk pressure;
- invalid configuration;
- expired certificate;
- provider outage.

## 82. Capacity Tests

Capacity testing shall measure:

- throughput;
- latency;
- CPU;
- memory;
- connection pools;
- Kafka lag;
- Temporal queue latency;
- document queue depth;
- storage growth;
- tenant fairness.

---

# Part XXI — Risks

## 83. Deployment Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| DEP-001 | Single-host production failure | Extended outage | Explicit risk acceptance and recovery |
| DEP-002 | Mutable image tag | Non-reproducible release | Digest-based deployment |
| DEP-003 | Secrets in Compose files | Security breach | External secret injection |
| DEP-004 | Startup order treated as readiness | Failed dependency chain | Health checks and retries |
| DEP-005 | Local durable state | Data loss | External storage |
| DEP-006 | Unbounded JVM memory | Host instability | Container-aware limits |
| DEP-007 | Migration race | Schema failure | Controlled migration job |
| DEP-008 | Too many exposed ports | Larger attack surface | Network segmentation |
| DEP-009 | No graceful shutdown | Duplicate or lost work | Lifecycle testing |
| DEP-010 | Compose used beyond scale | Reliability failure | Measurable migration trigger |
| DEP-011 | Incomplete restore | Prolonged recovery | Restore exercises |
| DEP-012 | Manual host drift | Inconsistent operation | Rebuild from versioned definitions |

---

# Part XXII — Decisions Confirmed

## 84. Deployment Decisions

This document confirms:

1. Docker Compose is the current deployment baseline.
2. Every deployable component is packaged as a Docker image.
3. Images are immutable.
4. The same image is promoted across environments.
5. Configuration and secrets are externalized.
6. Application containers are disposable.
7. Databases remain service-owned.
8. API services and workers may deploy separately.
9. Temporal workers may be isolated by task queue.
10. Persistent volumes require ownership and backup.
11. Health checks and graceful shutdown are mandatory.
12. Startup order does not replace readiness.
13. Multi-host operation requires explicit procedures.
14. Product Studio availability is independent from runtime.
15. Future orchestration requires measurable need and an ADR.

---

# Part XXIII — Follow-On Documents

## 85. Follow-On Architecture Views

- `05-security-architecture.md`
- `06-data-architecture.md`
- `07-integration-architecture.md`
- `08-observability-architecture.md`
- `09-tenancy-architecture.md`
- `10-disaster-recovery-architecture.md`

## 86. Follow-On Deployment Specifications

- Docker Compose repository standard;
- production Compose profile;
- Java image standard;
- frontend image standard;
- database migration runbook;
- certificate-management runbook;
- secret-rotation runbook;
- deployment runbook;
- rollback runbook;
- host-rebuild runbook;
- capacity model;
- production-readiness checklist.

---

# Part XXIV — Review and Approval

## 87. Review Questions

1. Are deployment units correctly separated?
2. Are image standards sufficient?
3. Is the Compose structure practical?
4. Are profiles complete?
5. Are environment differences externalized?
6. Are network boundaries clear?
7. Are stateful services protected?
8. Are secrets handled safely?
9. Is startup sequencing safe?
10. Are migrations controlled?
11. Are deployment strategies realistic?
12. Is rollback feasible?
13. Are Temporal worker deployments replay-safe?
14. Are scaling patterns explicit?
15. Are availability limitations honest?
16. Is observability integrated?
17. Are production controls sufficient?
18. Are backup and restore integrated?
19. Are future-orchestrator triggers measurable?
20. Are unresolved issues captured as ADRs?

## 88. Approval Criteria

This document may move from `Draft` to `Review` when:

- deployment-unit mapping is accepted;
- image standards are accepted;
- Compose structure and profiles are accepted;
- environment topology is accepted;
- network model is accepted;
- configuration, secrets, and storage rules are accepted;
- migration, release, rollback, scaling, and availability patterns are accepted;
- production-readiness criteria are accepted;
- future-orchestrator triggers are accepted.

This document may move from `Review` to `Approved` when:

- Platform Operations Architect approves;
- Enterprise Platform Architect approves;
- Security Architect approves;
- Data Architect approves;
- Integration Architect approves;
- Reliability Engineer approves;
- production ownership is assigned;
- required deployment ADRs are accepted;
- initial Compose repository structure is created.

---

## 89. References

### 89.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- foundation documents listed in Section 2;
- `05-security-architecture.md`;
- `06-data-architecture.md`;
- `08-observability-architecture.md`;
- `09-tenancy-architecture.md`;
- `10-disaster-recovery-architecture.md`.

### 89.2 External References

- Docker documentation concepts
- Docker Compose Specification
- Open Container Initiative image concepts
- OpenTelemetry
- Site Reliability Engineering by Betsy Beyer and contributors
- Release It! by Michael Nygard
- Building Secure and Reliable Systems by Heather Adkins and contributors
- PostgreSQL operational concepts
- Apache Kafka operational concepts
- Temporal durable-execution concepts
- Flyway and Liquibase migration concepts
