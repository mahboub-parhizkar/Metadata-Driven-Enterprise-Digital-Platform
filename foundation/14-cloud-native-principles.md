# Cloud-Native Principles
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  

---

## 1. Purpose

This document defines the cloud-native principles, deployment standards, operational boundaries, infrastructure expectations, and evolution criteria for the Metadata-Driven Enterprise Digital Platform.

Cloud-native in this architecture means that platform and domain services are designed to:

- run as independently packaged containers;
- externalize configuration and secrets;
- expose standard health and observability interfaces;
- tolerate restart and partial failure;
- scale through explicit stateless and stateful patterns;
- support automated build, test, release, and deployment;
- remain portable across supported infrastructure environments;
- avoid dependence on one host, one process, or local mutable state;
- evolve toward more advanced orchestration only when measurable requirements justify it.

The current deployment baseline is Docker Compose.

Docker Compose shall support:

- local development;
- automated integration testing;
- shared development environments;
- demonstrations;
- controlled test environments;
- controlled production-like and initial production deployments where availability, capacity, security, and support requirements can be satisfied explicitly.

The platform shall not assume capabilities that Docker Compose does not provide automatically.

A future cluster orchestrator may be introduced only through an Architecture Decision Record based on measurable operational need.

Kubernetes is a possible future orchestration option, not the current baseline and not an assumed dependency of the application architecture.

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
- [`13-data-principles.md`](./13-data-principles.md)

The architecture principles establish Docker Compose as the current deployment baseline and require future orchestration to be evidence-driven.

The quality attributes define availability, resilience, portability, recoverability, operability, performance, and scalability expectations.

The security, integration, data, and multi-tenancy documents define the controls that deployment architecture must preserve.

This document provides the complete cloud-native doctrine for service implementation and operation.

---

## 3. Cloud-Native Objectives

The platform shall provide:

- reproducible deployment;
- consistent container packaging;
- explicit dependency management;
- secure configuration;
- externalized secrets;
- health visibility;
- failure isolation;
- controlled scaling;
- automated delivery;
- infrastructure portability;
- observable operations;
- tested recovery;
- cost awareness;
- safe evolution.

The architecture shall avoid:

- local mutable state inside application containers;
- manual undocumented deployment;
- host-specific application logic;
- embedded environment configuration;
- secrets in images or repositories;
- unbounded resource use;
- hidden service dependencies;
- deployment assumptions that exceed current infrastructure capabilities;
- premature adoption of complex orchestration.

---

## 4. Cloud-Native Principles Summary

| Principle | Statement |
|---|---|
| Containerized Delivery | Every deployable service is packaged as a Docker image |
| Immutable Runtime Artifact | A released image is not modified after publication |
| Externalized Configuration | Environment-specific configuration remains outside images |
| Externalized Secrets | Secrets are injected through approved mechanisms |
| Stateless Application Processes | Durable business state remains outside service processes |
| Explicit State Ownership | Stateful infrastructure has defined ownership, backup, and recovery |
| Health-Aware Operation | Services expose startup, readiness, and liveness information |
| Built-In Observability | Logs, metrics, traces, and business signals are emitted by default |
| Failure as a Normal Condition | Timeouts, retries, circuit breakers, and idempotency are designed explicitly |
| Docker Compose Baseline | Compose is the current composition and deployment standard |
| Evidence-Driven Evolution | More advanced orchestration requires measurable justification |
| Portable Service Design | Applications avoid infrastructure-specific business logic |
| Automated Delivery | Build, test, scan, package, and release are automated |
| Resource Governance | CPU, memory, storage, threads, and connections are bounded |
| Recovery by Design | Backup, restore, redeployment, and host recovery are tested |

---

# Part I — Cloud-Native Architecture Model

---

## 5. Deployment Architecture Layers

```mermaid
flowchart TB
    subgraph Delivery["Delivery Layer"]
        Source["Source Repositories"]
        CI["Continuous Integration"]
        Registry["Container Registry"]
        Packages["Metadata and Release Packages"]
    end

    subgraph Host["Docker Host or Controlled Host Set"]
        Gateway["API Gateway"]
        Studio["Product Studio"]
        Platform["Platform Services"]
        Domain["Domain Services"]
        Workers["Temporal Workers"]
        Integration["Integration Runtime"]
    end

    subgraph Infrastructure["Stateful Infrastructure"]
        Postgres["PostgreSQL"]
        Mongo["MongoDB where justified"]
        Redis["Redis"]
        Kafka["Kafka"]
        Temporal["Temporal Server"]
        ObjectStore["Object Storage"]
        Search["Search Platform"]
    end

    subgraph Operations["Operations"]
        Secrets["Secret Management"]
        Config["Configuration"]
        Observability["Logs, Metrics and Traces"]
        Backup["Backup and Recovery"]
        Security["Security Controls"]
    end

    Source --> CI
    CI --> Registry
    Registry --> Host
    Packages --> Host

    Gateway --> Platform
    Gateway --> Domain
    Studio --> Platform
    Platform --> Infrastructure
    Domain --> Infrastructure
    Workers --> Temporal
    Workers --> Platform
    Workers --> Domain
    Integration --> Kafka

    Secrets --> Host
    Config --> Host
    Host --> Observability
    Infrastructure --> Observability
    Infrastructure --> Backup
    Security --> Host
```

---

## 6. Workload Categories

The deployment model shall distinguish:

### 6.1 Stateless Request Services

Examples:

- REST APIs;
- metadata resolvers;
- Rule Engine;
- Decision Engine;
- Expression Engine;
- API Gateway;
- user-interface backend services.

Characteristics:

- no authoritative local process state;
- replaceable instances;
- horizontal scaling where routing supports it;
- external session state where necessary.

### 6.2 Durable Workers

Examples:

- Temporal workers;
- Kafka consumers;
- document render workers;
- notification workers;
- integration workers;
- batch workers.

Characteristics:

- work is received from durable infrastructure;
- execution may be retried;
- business effects require idempotency;
- concurrency is explicitly configured;
- task-queue or consumer-group ownership is defined.

### 6.3 Stateful Infrastructure

Examples:

- PostgreSQL;
- MongoDB;
- Kafka;
- Temporal persistence;
- object storage;
- search indexes;
- secret stores.

Characteristics:

- data durability;
- backup and recovery;
- capacity management;
- controlled upgrades;
- explicit ownership;
- stronger operational requirements.

### 6.4 Design-Time Applications

Examples:

- Product Studio;
- draft services;
- validation services;
- preview coordination;
- publication interfaces.

Characteristics:

- different availability class from runtime;
- independently deployable;
- not required for runtime continuity;
- separate security roles.

---

# Part II — Container Packaging

---

## 7. Docker Image Standard

Every deployable platform or domain service shall be packaged as a Docker image.

### 7.1 Image Requirements

Each image shall define:

- stable image name;
- immutable version tag;
- source revision;
- build timestamp;
- application version;
- supported architecture;
- startup command;
- health checks where applicable;
- exposed ports;
- runtime user;
- dependency inventory;
- software bill of materials;
- provenance.

### 7.2 Tagging Strategy

Tags may include:

```text
service-name:1.4.2
service-name:1.4.2-build.381
service-name:git-4d81f61
```

The `latest` tag shall not be used as the authoritative production release reference.

Production deployment shall use immutable version identifiers or image digests.

---

## 8. Immutable Images

A published image shall not be modified in place.

Corrections require:

- new build;
- new image digest;
- new version;
- new scan;
- new release record.

### 8.1 Rationale

Immutable images provide:

- reproducibility;
- rollback;
- traceability;
- vulnerability evidence;
- deployment consistency.

---

## 9. Base Image Governance

Base images shall be:

- approved;
- minimal;
- supported;
- scanned;
- version-pinned;
- regularly updated;
- documented.

### 9.1 Java Runtime

Java services shall use an approved Java 21 runtime image.

### 9.2 Frontend Runtime

Frontend deployment images shall use approved runtime images and shall not expose build-time secrets.

### 9.3 Prohibited Practices

- unpinned base images;
- full development toolchains in runtime images without need;
- package-manager caches left in final images;
- root execution by default;
- debugging tools in production images without approval.

---

## 10. Multi-Stage Builds

Multi-stage builds should separate:

- compilation;
- testing;
- packaging;
- runtime.

### 10.1 Benefits

- smaller images;
- reduced attack surface;
- reproducible builds;
- separation of build tools from runtime.

---

## 11. Runtime User

Containers should run as a non-root user.

Where root is required for initialization, privilege shall be dropped before application execution.

### 11.1 File Permissions

Writable paths shall be explicit.

The container should use:

- read-only filesystem where feasible;
- dedicated temporary directory;
- controlled mounted volumes;
- no write access to application binaries.

---

# Part III — Configuration and Secrets

---

## 12. Externalized Configuration

Environment-specific configuration shall remain outside images.

### 12.1 Configuration Examples

- service endpoints;
- timeouts;
- retry limits;
- feature settings;
- tenant-neutral operational settings;
- logging levels;
- cache settings;
- worker concurrency;
- connection-pool settings.

### 12.2 Configuration Sources

May include:

- environment variables;
- mounted configuration files;
- Configuration Service;
- approved host-level configuration;
- Compose override files that do not contain secrets.

### 12.3 Configuration Validation

Services shall validate configuration at startup.

Invalid critical configuration shall cause safe startup failure with a clear diagnostic.

---

## 13. Secret Management

Secrets shall be injected through approved mechanisms and shall not be stored in:

- source control;
- Dockerfiles;
- container images;
- frontend bundles;
- metadata;
- plain-text Compose files;
- logs.

### 13.1 Secret Examples

- database credentials;
- Kafka credentials;
- Temporal credentials;
- provider API keys;
- private keys;
- signing keys;
- encryption keys;
- SMTP credentials.

### 13.2 Secret Rotation

Secret rotation shall define:

- owner;
- cadence;
- overlap period;
- service reload behavior;
- rollback;
- revocation;
- audit.

### 13.3 Secret References

Metadata and configuration may reference a secret identifier.

They shall not contain the secret value.

---

## 14. Configuration Hierarchy

A configuration hierarchy may include:

1. application defaults;
2. environment defaults;
3. service configuration;
4. deployment override;
5. tenant configuration where supported;
6. emergency operational override with audit.

The hierarchy shall be deterministic and documented.

---

# Part IV — Process and State Design

---

## 15. Stateless Application Principle

Application containers shall not depend on local process memory or local files for durable business state.

### 15.1 Local State That May Be Permitted

- in-memory cache;
- temporary transformation files;
- transient request context;
- temporary render workspace;
- non-authoritative runtime optimization.

### 15.2 Local State Requirements

Temporary state shall:

- be bounded;
- be disposable;
- be tenant-safe;
- be cleaned up;
- not be required after restart;
- not contain unprotected secrets.

---

## 16. Session State

User session state should be:

- contained in secure tokens where appropriate;
- stored in an external session store when server-side sessions are required;
- revocable;
- tenant-aware;
- bounded by timeout.

A single service instance shall not be the only owner of session state.

---

## 17. Durable Workflow State

Temporal owns durable orchestration state.

Domain services own authoritative business state.

Temporal workers shall be replaceable.

A worker restart shall not lose workflow progress.

---

## 18. Kafka Consumer State

Kafka consumers shall store durable business effects in service-owned databases.

Offsets and processing state shall be managed through approved Kafka consumer patterns.

Consumers shall remain idempotent because messages may be redelivered.

---

## 19. File-System State

Persistent business files shall be stored through the File Service or approved object storage.

Local container file systems shall not be used for authoritative documents, uploads, exports, or metadata packages.

---

# Part V — Docker Compose Baseline

---

## 20. Docker Compose Normative Position

Docker Compose is the current standard for service composition and deployment.

### 20.1 Supported Uses

- local development;
- developer integration environments;
- CI integration tests;
- demonstrations;
- shared testing;
- controlled staging;
- controlled production-like environments;
- initial production environments where requirements are explicitly met.

### 20.2 Compose Responsibilities

Compose definitions shall describe:

- services;
- images;
- networks;
- volumes;
- configuration;
- secret mounts or references;
- health checks;
- dependencies;
- restart policies;
- resource limits where supported;
- profiles;
- ports;
- environment overlays.

---

## 21. Compose Project Structure

A recommended repository structure is:

```text
deploy/
  compose/
    compose.yml
    compose.infrastructure.yml
    compose.platform.yml
    compose.insurance.yml
    compose.observability.yml
    compose.integration.yml
    compose.dev.yml
    compose.test.yml
    compose.staging.yml
    compose.production.yml
    env/
    secrets/
    scripts/
    runbooks/
```

Secret material shall not be committed to the repository.

---

## 22. Compose Profiles

Profiles may include:

- `core-infrastructure`;
- `platform-runtime`;
- `design-time`;
- `insurance-core`;
- `integration`;
- `observability`;
- `ai`;
- `developer-tools`;
- `test-support`.

### 22.1 Example Logical Profile Mapping

```mermaid
flowchart LR
    Core["core-infrastructure"]
    Runtime["platform-runtime"]
    Design["design-time"]
    Insurance["insurance-core"]
    Integration["integration"]
    Observe["observability"]

    Core --> Runtime
    Core --> Design
    Core --> Insurance
    Core --> Integration
    Runtime --> Insurance
    Observe --> Runtime
    Observe --> Insurance
    Observe --> Integration
```

---

## 23. Compose Networks

Networks shall separate traffic according to responsibility.

Possible networks:

- edge;
- application;
- data;
- integration;
- observability;
- management.

### 23.1 Network Rules

- databases are not exposed publicly;
- management interfaces are restricted;
- external partner connectors use controlled egress;
- service ports are exposed only when required;
- internal service discovery uses stable service names.

---

## 24. Compose Volumes

Every persistent volume shall have:

- owner;
- purpose;
- backup policy;
- retention;
- capacity threshold;
- encryption requirement;
- restore procedure;
- cleanup procedure.

### 24.1 Volume Categories

- PostgreSQL data;
- MongoDB data;
- Kafka data;
- Temporal persistence;
- object storage;
- search data;
- observability data;
- temporary processing data.

---

## 25. Compose Dependency Handling

Startup order alone does not prove dependency readiness.

Services shall use:

- health checks;
- readiness checks;
- connection retry with bounded backoff;
- schema migration coordination;
- explicit startup validation.

### 25.1 Prohibited Assumption

A service shall not assume a dependency is usable merely because its container process has started.

---

## 26. Restart Policies

Restart policies shall be selected based on workload type.

Examples:

- always restart critical stateless services;
- restart workers after failure;
- do not continuously restart invalidly configured services without alerting;
- use controlled policies for migration jobs.

Restart does not replace incident investigation.

---

## 27. Compose Production Constraints

When Compose is used in production, the design shall explicitly address:

- host failure;
- host patching;
- service replacement;
- rollback;
- backups;
- data recovery;
- capacity;
- certificate renewal;
- secret rotation;
- network isolation;
- monitoring;
- log retention;
- maintenance windows;
- operational ownership.

### 27.1 Capabilities Not Automatically Provided

Docker Compose does not automatically provide:

- multi-host scheduling;
- automated workload relocation;
- automated leader election;
- autoscaling;
- rolling deployment;
- topology-aware placement;
- automatic persistent-volume failover;
- automatic certificate management;
- automatic secret rotation.

The architecture shall not claim these capabilities unless they are implemented through additional controlled mechanisms.

---

# Part VI — Health and Lifecycle Management

---

## 28. Health Model

Every runtime service shall expose health information.

### 28.1 Startup Health

Indicates whether initialization has completed.

### 28.2 Readiness

Indicates whether the service can accept traffic or work.

### 28.3 Liveness

Indicates whether the process is functioning and should remain running.

### 28.4 Dependency Health

May expose controlled status for:

- database;
- Kafka;
- Temporal;
- cache;
- external provider;
- metadata package store.

Sensitive details shall not be exposed publicly.

---

## 29. Health Endpoint Security

Public health endpoints shall expose minimal information.

Detailed health shall require authorization or remain on a protected management interface.

---

## 30. Graceful Startup

Services shall:

- validate configuration;
- validate required secrets;
- verify schema compatibility;
- register telemetry;
- establish dependency connections;
- warm critical caches where required;
- refuse readiness until safe.

---

## 31. Graceful Shutdown

Services shall support controlled termination.

### 31.1 Shutdown Behavior

- stop accepting new traffic;
- stop receiving new work;
- finish or checkpoint in-flight work;
- commit or roll back transactions;
- release leases;
- flush telemetry;
- close connections;
- terminate within defined deadline.

### 31.2 Worker Shutdown

Temporal workers and Kafka consumers shall stop polling before process exit and shall preserve retry-safe behavior.

---

# Part VII — Resilience

---

## 32. Failure Is Expected

Services shall be designed under the assumption that:

- containers restart;
- hosts fail;
- networks partition;
- dependencies time out;
- messages duplicate;
- providers throttle;
- disks fill;
- credentials expire;
- configuration is invalid;
- deployments fail.

---

## 33. Timeout Policy

Every outbound REST call shall have explicit timeouts.

Timeout budgets shall fit within upstream deadlines.

No call shall wait indefinitely.

---

## 34. Retry Policy

Retries shall be:

- bounded;
- classified by error;
- delayed with backoff;
- randomized with jitter;
- protected by idempotency;
- observable.

Retries shall not be duplicated independently at many layers without coordination.

---

## 35. Circuit Breakers

Circuit breakers shall protect callers and dependencies.

They shall define:

- failure threshold;
- open duration;
- half-open behavior;
- metrics;
- alerting;
- fallback.

---

## 36. Bulkheads

Bulkheads shall limit resource impact by:

- dependency;
- connector;
- tenant;
- worker queue;
- thread pool;
- connection pool;
- document job type.

---

## 37. Backpressure

The platform shall use backpressure to prevent overload.

Possible mechanisms:

- Kafka consumer lag control;
- bounded queues;
- rate limits;
- request rejection;
- worker concurrency;
- provider quotas;
- batch-size limits.

---

## 38. Idempotency

REST commands, Kafka consumers, Temporal Activities, document jobs, notification requests, and integration calls shall use idempotency where retry may create duplicate effects.

---

## 39. Degraded Modes

A service may define a degraded mode.

Examples:

- runtime uses cached immutable metadata while Metadata Service is unavailable;
- notifications queue while provider is unavailable;
- search is unavailable while authoritative transaction remains available;
- reports pause during operational load.

Degraded behavior shall be explicit and must not silently weaken security or domain invariants.

---

# Part VIII — Observability

---

## 40. OpenTelemetry Standard

OpenTelemetry shall be the standard instrumentation model for traces, metrics, and correlated telemetry.

### 40.1 Required Context

Telemetry should include:

- service name;
- service version;
- environment;
- tenant ID where permitted;
- correlation ID;
- trace ID;
- workflow ID where relevant;
- event ID where relevant;
- artifact version where relevant;
- domain resource identifier where permitted.

---

## 41. Structured Logging

Logs shall be structured.

### 41.1 Log Fields

- timestamp;
- level;
- service;
- version;
- environment;
- tenant;
- correlation;
- trace;
- event or workflow reference;
- error code;
- message.

### 41.2 Log Restrictions

Logs shall not contain:

- secrets;
- access tokens;
- passwords;
- private keys;
- unnecessary personal data;
- full regulated payloads;
- unbounded stack traces in normal operation.

---

## 42. Metrics

Every service shall publish relevant technical and business metrics.

### 42.1 Technical Metrics

- request rate;
- latency;
- error rate;
- CPU;
- memory;
- thread use;
- connection-pool use;
- queue depth;
- restart count;
- disk use.

### 42.2 Platform Metrics

- metadata resolution latency;
- cache hit rate;
- rule evaluation latency;
- workflow task-queue latency;
- Kafka lag;
- document render time;
- notification delivery time.

### 42.3 Business Metrics

May include:

- endorsement completion rate;
- policy issuance count;
- failed approval count;
- tenant onboarding time.

Business metrics shall preserve privacy and authorization.

---

## 43. Tracing

Distributed traces shall correlate:

- gateway request;
- service-to-service REST calls;
- Kafka event production and consumption;
- Temporal workflow and Activities;
- external connector calls;
- metadata resolution;
- database operations where appropriate.

---

## 44. Alerts

Alerts shall be actionable.

Every alert shall identify:

- owner;
- severity;
- runbook;
- threshold;
- notification path;
- escalation;
- suppression rules.

Alerting on every transient error is prohibited.

---

# Part IX — Resource Governance

---

## 45. Resource Limits

Every service shall define expected and maximum use of:

- CPU;
- memory;
- threads;
- connections;
- disk;
- temporary files;
- queue depth;
- worker concurrency.

### 45.1 Resource-Limit Rationale

Limits protect:

- host stability;
- tenant fairness;
- predictable capacity;
- incident containment.

---

## 46. JVM Resource Management

Java services shall define:

- heap limits;
- garbage-collection configuration where needed;
- thread-pool limits;
- connection-pool limits;
- container-aware memory settings;
- diagnostic settings.

The JVM shall not assume unrestricted host resources.

---

## 47. Connection Pools

Database, Kafka, and HTTP connection pools shall be bounded.

Pool sizes shall be based on:

- service concurrency;
- downstream capacity;
- host resources;
- tenant workload;
- database limits.

Larger pools do not automatically improve throughput.

---

## 48. Temporary Storage

Temporary disk use shall be:

- bounded;
- monitored;
- cleaned;
- tenant-safe;
- excluded from authoritative state;
- protected from path traversal.

Document rendering and file transformation require explicit temporary-storage limits.

---

# Part X — Scaling

---

## 49. Scaling Dimensions

The platform shall consider scaling by:

- request rate;
- tenant count;
- user count;
- event rate;
- workflow count;
- metadata count;
- document volume;
- storage size;
- external-provider rate;
- report complexity.

---

## 50. Horizontal Scaling

Stateless services and workers may scale horizontally when:

- routing supports multiple instances;
- state is externalized;
- idempotency exists;
- caches are safe;
- startup is repeatable;
- concurrency limits are defined.

### 50.1 Compose Scaling

Docker Compose may run multiple replicas manually or through explicit commands and routing configuration.

The operation shall define:

- port handling;
- load balancing;
- service discovery;
- instance health;
- deployment sequence;
- rollback.

---

## 51. Vertical Scaling

Vertical scaling may be appropriate for:

- databases;
- Kafka brokers;
- search;
- memory-intensive document rendering;
- initial controlled deployments.

Vertical scaling has host limits and shall not be the only long-term strategy for unbounded growth.

---

## 52. Worker Scaling

### 52.1 Temporal Workers

Scale by:

- task queue;
- workflow type;
- Activity type;
- concurrency;
- tenant isolation tier.

### 52.2 Kafka Consumers

Scale within partition limits.

Partition design shall support required consumer concurrency.

### 52.3 Document and Notification Workers

Scale according to queue depth, provider limits, and resource use.

---

## 53. Scaling Triggers

Scaling decisions should use:

- sustained CPU;
- sustained memory;
- request latency;
- queue depth;
- Kafka lag;
- Temporal task-queue latency;
- connection saturation;
- tenant workload;
- service objectives.

---

# Part XI — Availability and Recovery

---

## 54. Availability Architecture

Availability shall be designed by service criticality.

### 54.1 Critical Runtime Services

May require:

- multiple instances;
- load balancing;
- replicated data infrastructure;
- rapid restart;
- tested host recovery;
- cached immutable artifacts;
- durable queues.

### 54.2 Design-Time Services

May use different availability objectives.

Product Studio unavailability shall not stop published runtime behavior.

---

## 55. Host Failure

When one Docker host fails, the operational model shall define:

- detection;
- alerting;
- replacement host;
- volume recovery;
- image redeployment;
- secret restoration;
- network configuration;
- service validation;
- recovery time.

### 55.1 Single-Host Risk

A single-host production deployment is a known availability limitation.

It may be accepted only when:

- business impact is understood;
- recovery is documented;
- backups exist;
- recovery targets are achievable;
- governance approves the risk.

---

## 56. Backup

Backups shall cover stateful infrastructure according to data principles.

Backup success shall be monitored.

Backups shall be encrypted and protected from ordinary application credentials.

---

## 57. Restore

Restore procedures shall be tested.

A restore exercise shall validate:

- data integrity;
- schema compatibility;
- service startup;
- tenant isolation;
- workflow references;
- event offsets;
- object references;
- audit continuity.

---

## 58. Disaster Recovery

Disaster recovery shall define:

- disaster scenarios;
- recovery location;
- image availability;
- configuration availability;
- secret recovery;
- data recovery;
- DNS or routing change;
- validation;
- communication;
- return-to-primary process.

---

# Part XII — Delivery and Release

---

## 59. Continuous Integration

Every service repository shall automate:

- compilation;
- unit tests;
- architecture tests;
- integration tests;
- OpenAPI validation;
- event-schema validation;
- dependency scanning;
- secret scanning;
- container build;
- container scanning;
- software bill of materials;
- image publication;
- documentation validation.

---

## 60. Continuous Delivery

Delivery automation shall support:

- environment promotion;
- immutable image selection;
- configuration validation;
- database migration;
- deployment;
- health validation;
- smoke tests;
- rollback;
- release evidence.

---

## 61. Release Unit

A release may contain:

- service images;
- database migrations;
- Compose definitions;
- configuration;
- metadata packages;
- documentation;
- runbooks.

Software and metadata have distinct lifecycles but compatibility must be validated.

---

## 62. Deployment Strategy

Compose deployment strategies may include:

- stop and replace;
- side-by-side replacement;
- manual blue-green arrangement;
- traffic-switch deployment;
- maintenance-window deployment.

The selected strategy shall be explicit per environment.

---

## 63. Rollback

Rollback shall define:

- prior image;
- prior configuration;
- database compatibility;
- metadata compatibility;
- event compatibility;
- workflow compatibility;
- validation.

Database changes may require forward-fix rather than rollback.

---

## 64. Database Migration Coordination

Flyway or Liquibase shall manage database migrations.

Deployment shall define whether migrations run:

- as a dedicated job;
- during controlled service startup;
- through an operator command.

Multiple service replicas shall not race to apply unsafe migrations.

---

## 65. Temporal Worker Versioning

Temporal workflow deployments shall preserve deterministic replay.

The platform shall use an approved worker-versioning strategy.

Existing workflows shall not be broken by new code.

Replay tests shall run before release.

---

# Part XIII — Security

---

## 66. Container Security

Container security shall include:

- approved base images;
- vulnerability scanning;
- non-root execution;
- limited privileges;
- controlled ports;
- protected volumes;
- no embedded secrets;
- minimal packages;
- image provenance.

---

## 67. Network Security

Networks shall enforce:

- least connectivity;
- database isolation;
- management-interface restriction;
- controlled external egress;
- protected observability access;
- tenant isolation where deployment tier requires it.

---

## 68. Host Security

Docker hosts shall have:

- controlled administrative access;
- patching;
- time synchronization;
- disk monitoring;
- audit;
- firewall rules;
- malware protection where applicable;
- backup-agent protection;
- secure Docker daemon access.

The Docker socket is highly privileged and shall not be exposed to ordinary containers.

---

## 69. Supply-Chain Security

Release artifacts shall provide:

- source traceability;
- dependency inventory;
- image digest;
- scan results;
- software bill of materials;
- provenance;
- approval evidence.

---

# Part XIV — Multi-Tenancy and Cloud-Native Operation

---

## 70. Shared Deployment

A shared deployment may serve multiple tenants when:

- tenant context is enforced;
- data isolation is defined;
- resource quotas exist;
- noisy-neighbor controls exist;
- telemetry is tenant-aware where appropriate;
- support access is scoped.

---

## 71. Dedicated Tenant Deployment

A dedicated tenant deployment may use:

- separate Compose project;
- separate networks;
- separate databases;
- separate volumes;
- separate secrets;
- separate monitoring views;
- separate maintenance window.

### 71.1 Dedicated Deployment Naming

Example:

```text
platform-tenant-acme-production
```

---

## 72. Noisy-Neighbor Controls

Controls may include:

- rate limits;
- quotas;
- worker concurrency;
- connection limits;
- tenant-specific task queues;
- dedicated connector instances;
- dedicated databases;
- dedicated deployments.

---

# Part XV — Portability

---

## 73. Portability Principle

Applications shall depend on platform contracts and infrastructure adapters rather than host-specific behavior.

### 73.1 Portability Enablers

- Docker images;
- external configuration;
- REST;
- Kafka;
- object-storage abstraction;
- identity abstraction;
- database migration tooling;
- OpenTelemetry;
- standard health interfaces.

### 73.2 Portability Limitations

Portability does not mean every infrastructure capability is identical.

Differences shall be isolated through:

- adapters;
- configuration;
- ADRs;
- compatibility testing.

---

## 74. Future Orchestrator Portability

Service design shall avoid unnecessary assumptions that block future orchestrator adoption.

Examples:

- do not depend on fixed hostnames outside configuration;
- do not store durable state locally;
- expose health endpoints;
- support graceful shutdown;
- use immutable images;
- externalize secrets;
- emit standard telemetry.

These practices benefit Compose today and future orchestration later.

---

# Part XVI — Future Orchestration Decision

---

## 75. Evidence-Driven Orchestration

A future cluster orchestrator may be considered when Docker Compose no longer meets measurable needs.

### 75.1 Possible Triggers

- many hosts require automated placement;
- frequent independent deployments create operational burden;
- manual service replacement becomes unsafe;
- autoscaling is required;
- self-healing across hosts is required;
- multi-region operation is required;
- service count exceeds manageable Compose operations;
- certificate and secret distribution require automation;
- tenant placement requires advanced scheduling;
- availability objectives cannot be achieved economically.

### 75.2 Required ADR Content

The ADR shall include:

- current operational pain;
- measurable trigger;
- candidate options;
- cost;
- migration scope;
- team skills;
- security impact;
- availability impact;
- data impact;
- network impact;
- observability impact;
- rollback strategy;
- operating-model change.

### 75.3 Kubernetes Position

Kubernetes may be evaluated as one future option.

Its adoption shall not be assumed, preselected, or documented as current infrastructure.

---

## 76. Orchestration Readiness Checklist

Before future migration, services should already support:

- immutable images;
- externalized configuration;
- externalized secrets;
- readiness and liveness;
- graceful shutdown;
- resource limits;
- stateless processes;
- external durable state;
- standard telemetry;
- automated deployment;
- explicit ownership.

---

# Part XVII — Testing

---

## 77. Container Tests

Tests shall verify:

- image builds;
- process starts;
- non-root execution where required;
- health endpoints;
- configuration validation;
- secret absence;
- port exposure;
- graceful shutdown;
- resource behavior.

---

## 78. Compose Tests

Compose tests shall verify:

- profiles start;
- dependencies become ready;
- networks are correct;
- volumes persist;
- secrets are injected;
- migrations apply;
- smoke tests pass;
- profiles stop cleanly;
- restart behavior works.

---

## 79. Failure Tests

Failure tests shall include:

- service process crash;
- host restart;
- dependency timeout;
- database restart;
- Kafka restart;
- Temporal restart;
- cache loss;
- disk pressure;
- invalid configuration;
- expired credential;
- network interruption.

---

## 80. Recovery Tests

Recovery tests shall include:

- redeploy from registry;
- restore configuration;
- restore secrets;
- restore database;
- restore object storage;
- rebuild cache;
- resume workflow;
- replay events;
- validate service health.

---

## 81. Capacity Tests

Capacity tests shall measure:

- CPU;
- memory;
- latency;
- throughput;
- Kafka lag;
- Temporal task-queue latency;
- connection saturation;
- disk use;
- queue depth;
- tenant fairness.

---

# Part XVIII — Operational Runbooks

---

## 82. Required Runbooks

Every critical service shall have runbooks for:

- startup failure;
- readiness failure;
- high latency;
- memory pressure;
- disk pressure;
- dependency outage;
- certificate expiration;
- secret rotation;
- database migration failure;
- Kafka lag;
- Temporal stuck workflow;
- host replacement;
- rollback;
- restore.

---

## 83. Service Catalogue

Each deployable service shall have a catalogue entry with:

- name;
- purpose;
- owner;
- repository;
- image;
- ports;
- dependencies;
- health endpoints;
- configuration;
- secrets;
- data stores;
- SLOs;
- runbook;
- escalation contact.

---

# Part XIX — Governance and Fitness Functions

---

## 84. Cloud-Native Review Questions

Every service design shall answer:

1. Is the service packaged as an immutable Docker image?
2. Is configuration externalized?
3. Are secrets externalized?
4. Does the service run without local durable state?
5. What stateful dependencies exist?
6. What health endpoints exist?
7. How does startup validate dependencies?
8. How does shutdown preserve work?
9. What resource limits apply?
10. What timeout and retry policies apply?
11. How is the service observed?
12. How is the service backed up or rebuilt?
13. How is it restored?
14. How is it deployed with Docker Compose?
15. What happens if the host fails?
16. How is it scaled?
17. How is tenant isolation preserved?
18. How are images scanned and traced?
19. What rollback strategy exists?
20. Would the service remain portable to a future orchestrator?

---

## 85. Fitness Functions

Automated controls should verify:

- Dockerfile exists;
- image uses approved base;
- image is versioned;
- no embedded secrets;
- non-root runtime where required;
- health endpoints exist;
- OpenTelemetry instrumentation exists;
- container scan passes;
- software bill of materials exists;
- Compose service definition exists;
- resource limits are declared where supported;
- configuration validation exists;
- graceful shutdown is tested;
- database migration exists where needed;
- runbook exists;
- service catalogue entry exists;
- production deployment does not use `latest`;
- runtime data is not stored in local container filesystem.

---

# Part XX — Anti-Patterns

---

## 86. Prohibited Cloud-Native Anti-Patterns

### 86.1 Mutable Container

Editing files inside a running production container is prohibited.

### 86.2 Latest Tag Deployment

Production deployment shall not depend on a mutable `latest` tag.

### 86.3 Embedded Environment Configuration

Images shall not be rebuilt merely to change environment endpoints.

### 86.4 Embedded Secrets

Secrets shall not be stored in images or repositories.

### 86.5 Local Durable State

Authoritative business state shall not exist only inside a container filesystem.

### 86.6 Startup Order as Readiness

Container start order shall not replace health-aware dependency checks.

### 86.7 Restart Loop as Recovery

Continuous restart without diagnosis is not a recovery strategy.

### 86.8 Unlimited Resources

Services shall not use unbounded memory, threads, connections, or temporary disk.

### 86.9 Direct Docker Socket Access

Ordinary application containers shall not access the Docker daemon.

### 86.10 Compose Capability Assumption

The architecture shall not assume automatic failover, autoscaling, or rolling deployment.

### 86.11 Premature Orchestration

A cluster orchestrator shall not be introduced without measurable need and an ADR.

### 86.12 Host-Specific Business Logic

Business logic shall not depend on local host names, paths, or infrastructure commands.

---

# Part XXI — Advantages

---

## 87. Advantages

### 87.1 Reproducibility

The same immutable images can run across environments.

### 87.2 Portability

Applications remain less dependent on one infrastructure provider.

### 87.3 Operational Clarity

Compose files make current dependencies and topology explicit.

### 87.4 Safer Evolution

Future orchestration remains possible without forcing current complexity.

### 87.5 Reliability

Health checks, graceful shutdown, retries, and durable infrastructure reduce failure impact.

### 87.6 Security

Image governance, external secrets, and network boundaries reduce exposure.

### 87.7 Developer Productivity

Developers can start consistent local environments through Compose profiles.

---

# Part XXII — Limitations and Trade-Offs

---

## 88. Limitations

### 88.1 Compose Operational Limits

Compose requires manual or custom handling for multi-host orchestration, automatic failover, autoscaling, and rolling replacement.

### 88.2 Stateful Infrastructure Complexity

Databases, Kafka, Temporal, and object storage require specialized operations.

### 88.3 Observability Cost

Logs, metrics, traces, and retention consume infrastructure.

### 88.4 Container Debugging

Immutable minimal images may require dedicated diagnostic tooling.

### 88.5 Resource Tuning

Java services and workers require careful container-aware tuning.

### 88.6 Future Migration Cost

A future orchestrator adoption will require infrastructure and operating-model change even when applications are portable.

---

## 89. Trade-Off Matrix

| Decision | Benefit | Cost |
|---|---|---|
| Docker Compose baseline | Simplicity and transparency | Limited automation |
| Immutable images | Reproducibility | New build for every correction |
| Minimal images | Security | Reduced interactive diagnostics |
| External configuration | Portability | Configuration governance |
| Stateless services | Replaceability | External-state dependency |
| Detailed telemetry | Operability | Storage and privacy cost |
| Explicit resource limits | Stability | Capacity tuning |
| Future orchestrator by ADR | Avoid premature complexity | Later migration effort |

---

# Part XXIII — Risks

---

## 90. Cloud-Native Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| CN-001 | Compose used beyond safe scale | Availability and operational failure | Measurable migration triggers |
| CN-002 | Single-host dependency | Extended outage | Recovery plan and risk acceptance |
| CN-003 | Embedded secrets | Security breach | External secret management |
| CN-004 | Mutable images | Non-reproducible operation | Immutable image policy |
| CN-005 | Missing health checks | Unsafe routing and restart | Standard service template |
| CN-006 | Unbounded resources | Host instability | Resource limits and metrics |
| CN-007 | Local durable state | Data loss | External state ownership |
| CN-008 | Weak graceful shutdown | Duplicate or lost work | Shutdown testing |
| CN-009 | Base-image vulnerability | Supply-chain compromise | Scanning and update policy |
| CN-010 | Incomplete restore | Extended recovery | Restore exercises |
| CN-011 | Premature orchestrator adoption | Cost and skill burden | ADR and evidence |
| CN-012 | Host-specific application design | Portability loss | Adapter and configuration standards |

---

# Part XXIV — Future Extensions

---

## 91. Future Extensions

Future revisions may add:

- multi-host Compose operating patterns;
- automated certificate rotation;
- image signing;
- advanced software supply-chain attestation;
- regional deployment;
- active-active design;
- tenant placement;
- infrastructure-as-code standards;
- automated disaster recovery;
- energy and sustainability metrics;
- service mesh evaluation;
- cluster-orchestrator architecture;
- managed data-service strategy;
- confidential-computing options.

---

## 92. Open Questions

1. Which container registry will be selected?
2. Which approved Java 21 base image will be used?
3. Which frontend runtime image will be used?
4. Which secret-management implementation will be selected?
5. Which observability stack will receive OpenTelemetry data?
6. Which services require multiple instances under Compose?
7. Which load-balancing mechanism will be used?
8. Which environments may use Compose for production?
9. What host-recovery target is required?
10. Which stateful services require replication?
11. How will database migrations be coordinated?
12. Which services require explicit CPU and memory limits first?
13. Which image-signing or provenance standard will be adopted?
14. Which Compose profiles are required for Phase 1?
15. Which operational metrics trigger scaling?
16. Which operational metrics trigger future orchestrator review?
17. What Temporal worker-versioning strategy will be used?
18. How will certificates be renewed?
19. How will production configuration be approved?
20. Which cloud-native fitness functions shall block release?

---

## 93. References

### 93.1 Repository References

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
- [`13-data-principles.md`](./13-data-principles.md)
- `15-ai-readiness-principles.md`
- `16-low-code-principles.md`
- `17-governance-model.md`
- `18-documentation-roadmap.md`

### 93.2 External References

- Docker documentation concepts
- Docker Compose Specification
- OpenTelemetry
- Site Reliability Engineering by Betsy Beyer and contributors
- Release It! by Michael Nygard
- Building Secure and Reliable Systems by Heather Adkins and contributors
- Building Evolutionary Architectures by Neal Ford, Rebecca Parsons, and Patrick Kua
- Temporal durable-execution principles
- Apache Kafka operational principles
- PostgreSQL operational principles
- Flyway and Liquibase migration concepts
- Resilience4j

---

## 94. Review and Approval Criteria

This document may move from `Draft` to `Review` when:

- container packaging principles are accepted;
- immutable-image policy is accepted;
- configuration and secret principles are accepted;
- stateless-process principles are accepted;
- Docker Compose is confirmed as the current baseline;
- Compose limitations are explicit;
- health, observability, resilience, resource, scaling, and recovery principles are accepted;
- future orchestration criteria are accepted;
- cloud-native anti-patterns are accepted.

This document may move from `Review` to `Approved` when:

- container registry and base images are selected;
- secret and configuration mechanisms are selected;
- Compose profiles are defined;
- host and recovery model is approved;
- production Compose eligibility criteria are approved;
- resource defaults are defined;
- observability ownership is assigned;
- future orchestration triggers are approved;
- required cloud-native fitness functions are implemented or scheduled.
