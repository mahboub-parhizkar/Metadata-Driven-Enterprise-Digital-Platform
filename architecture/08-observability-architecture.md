# Observability Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-008  
Owner: Observability and Reliability Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the observability architecture of the Metadata-Driven Enterprise Digital Platform.

It establishes how the platform produces, collects, transports, stores, analyzes, visualizes, alerts on, and governs operational telemetry.

The observability architecture covers:

- structured logs;
- metrics;
- distributed traces;
- business telemetry;
- security telemetry;
- audit correlation;
- Kafka observability;
- Temporal observability;
- database observability;
- metadata-runtime observability;
- Integration Hub observability;
- AI observability;
- tenant-aware monitoring;
- dashboards;
- alerts;
- service-level indicators;
- service-level objectives;
- error budgets;
- incident support;
- telemetry retention;
- privacy and redaction;
- testing;
- governance;
- operational ownership.

Observability is not limited to infrastructure monitoring.

The platform shall make it possible to understand:

- what happened;
- where it happened;
- which tenant was affected;
- which user or service initiated it;
- which metadata version was used;
- which event or workflow caused it;
- which external provider was involved;
- whether the result was successful;
- whether the behavior met its service objective.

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

It is governed by:

- [`../foundation/04-architecture-principles.md`](../foundation/04-architecture-principles.md)
- [`../foundation/05-quality-attributes.md`](../foundation/05-quality-attributes.md)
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

- reliability engineers;
- operations engineers;
- observability engineers;
- platform architects;
- solution architects;
- backend and frontend engineers;
- integration engineers;
- security engineers;
- data engineers;
- AI engineers;
- support teams;
- incident commanders;
- service owners;
- governance reviewers.

---

## 4. Scope

### 4.1 In Scope

- telemetry generation;
- telemetry collection;
- telemetry transport;
- telemetry processing;
- logs;
- metrics;
- traces;
- business telemetry;
- security telemetry;
- dashboards;
- alerts;
- SLOs and SLIs;
- tenant-aware observability;
- correlation;
- retention;
- redaction;
- operational access;
- incident support;
- observability governance;
- testing.

### 4.2 Out of Scope

- exact observability-vendor selection;
- exact storage sizing;
- exact alert thresholds for every service;
- complete incident-management procedures;
- detailed security-operations playbooks;
- final dashboard visual design;
- final data-retention policy values.

---

## 5. Observability Objectives

The observability architecture shall:

1. Provide end-to-end correlation.
2. Support tenant-aware diagnosis.
3. Identify the affected service, workflow, event, provider, and metadata version.
4. expose health, performance, reliability, and business outcomes.
5. distinguish technical failure from business rejection.
6. support proactive alerting.
7. minimize telemetry noise.
8. protect secrets and personal data.
9. support production support without direct database access.
10. make SLO performance measurable.
11. support incident investigation.
12. support capacity planning.
13. support security monitoring.
14. support AI and low-code governance.
15. remain compatible with Docker Compose deployment.
16. support future scaling without redesigning instrumentation.

---

# Part I — Observability Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| Instrument by Default | Every production service emits logs, metrics, traces, and health |
| Correlate End to End | Requests, events, workflows, integrations, and AI executions share correlation |
| Prefer Structured Data | Logs and events use structured fields |
| Measure User Outcomes | Infrastructure health alone is insufficient |
| Tenant-Aware but Privacy-Safe | Tenant impact is visible without exposing unnecessary data |
| Alert on Symptoms | Alerts prioritize user-impacting symptoms over low-value internal signals |
| Ownership Is Mandatory | Every alert, dashboard, and SLO has an owner |
| Telemetry Is Not Audit | Operational telemetry and audit evidence have distinct responsibilities |
| Protect Telemetry | Logs and traces shall not leak secrets or restricted data |
| Control Cardinality | Metrics labels remain bounded |
| Sampling Is Intentional | Trace and log sampling preserves critical journeys and failures |
| Dashboards Support Decisions | Every dashboard answers an operational question |
| Retention Is Risk-Based | Retention matches operational, security, and compliance needs |
| Observability Is Tested | Instrumentation and alerts are verified |
| Errors Are Classified | Business rejection, validation failure, and technical failure are distinct |

---

# Part II — Observability Reference Architecture

---

## 7. High-Level Architecture

```mermaid
flowchart TB
    subgraph Sources["Telemetry Sources"]
        Frontend["Frontend Applications"]
        APIs["REST API Services"]
        Workers["Background and Temporal Workers"]
        Kafka["Kafka"]
        Temporal["Temporal Server"]
        Databases["Databases"]
        Integration["Integration Runtime"]
        AI["AI Gateway"]
        Hosts["Docker Hosts"]
    end

    subgraph Collection["Collection Layer"]
        SDK["OpenTelemetry SDKs"]
        Collectors["OpenTelemetry Collectors"]
        Agents["Host and Infrastructure Agents"]
    end

    subgraph Processing["Processing Layer"]
        Enrich["Enrichment and Correlation"]
        Redact["Redaction and Filtering"]
        Sample["Sampling and Aggregation"]
        Route["Routing"]
    end

    subgraph Stores["Observability Stores"]
        Logs["Log Store"]
        Metrics["Metrics Store"]
        Traces["Trace Store"]
        Security["Security Analytics"]
    end

    subgraph Consumption["Operational Consumption"]
        Dashboards["Dashboards"]
        Alerts["Alerting"]
        Support["Support Views"]
        SLO["SLO and Error Budget"]
        Incident["Incident Investigation"]
    end

    Sources --> SDK
    Sources --> Agents
    SDK --> Collectors
    Agents --> Collectors
    Collectors --> Enrich
    Enrich --> Redact
    Redact --> Sample
    Sample --> Route
    Route --> Logs
    Route --> Metrics
    Route --> Traces
    Route --> Security
    Logs --> Dashboards
    Metrics --> Dashboards
    Traces --> Dashboards
    Security --> Alerts
    Metrics --> Alerts
    Logs --> Support
    Traces --> Incident
    Metrics --> SLO
```

---

## 8. OpenTelemetry Baseline

OpenTelemetry is the standard instrumentation and collection model.

The platform shall use OpenTelemetry-compatible:

- tracing;
- metrics;
- log correlation;
- context propagation;
- resource attributes;
- collectors;
- exporters.

The architecture shall avoid binding application code directly to one telemetry vendor where practical.

---

## 9. Collection Topology

A Docker Compose environment may use:

- one collector per host;
- one shared collector for a small environment;
- separate gateway collector for production;
- dedicated security telemetry route;
- separate high-volume log pipeline.

The selected topology shall define:

- availability;
- buffering;
- backpressure;
- routing;
- TLS;
- authentication;
- resource limits;
- failure behavior.

---

# Part III — Telemetry Context and Correlation

---

## 10. Correlation Identifiers

The platform should use:

- trace ID;
- span ID;
- correlation ID;
- causation ID;
- event ID;
- workflow ID;
- business resource ID;
- tenant ID;
- support session ID;
- deployment version.

These identifiers serve different purposes and shall not be conflated.

---

## 11. Correlation Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Gateway
    participant Policy as Policy Service
    participant Kafka
    participant Worker
    participant Temporal
    participant Connector
    participant Provider

    User->>Gateway: Request with client context
    Gateway->>Policy: Propagate trace and correlation
    Policy->>Kafka: Publish event with trace link
    Kafka->>Worker: Deliver event
    Worker->>Temporal: Start workflow with correlation
    Temporal->>Worker: Execute Activity
    Worker->>Connector: External operation
    Connector->>Provider: Provider request
    Provider-->>Connector: Provider response
    Connector-->>Worker: Normalized result
```

---

## 12. Trace Context in REST

REST calls shall propagate approved trace context.

The receiving service shall:

- validate headers;
- start or continue a trace;
- record service identity;
- record tenant where permitted;
- record route rather than raw sensitive URL values;
- record response classification.

---

## 13. Trace Context in Kafka

Kafka messages shall include:

- event ID;
- correlation ID;
- causation ID;
- trace context or trace link;
- tenant ID where applicable;
- producer;
- event type;
- event version.

Consumers should create processing spans linked to producer context.

---

## 14. Trace Context in Temporal

Workflow input or memo may contain approved correlation identifiers.

Workflow and Activity telemetry should include:

- workflow type;
- workflow ID;
- run ID;
- task queue;
- Activity type;
- attempt;
- tenant where permitted;
- business key reference.

Sensitive workflow data shall not become trace attributes.

---

# Part IV — Logging Architecture

---

## 15. Structured Logging

All application logs shall use structured fields.

Recommended fields include:

```text
timestamp
severity
service
serviceVersion
environment
message
traceId
spanId
correlationId
tenantId
principalId
servicePrincipalId
operation
resourceType
resourceId
eventType
workflowType
workflowId
connectorId
provider
errorCode
errorClass
retryable
```

Not every log requires every field.

---

## 16. Log Levels

### 16.1 ERROR

Use for:

- failed operation;
- data loss risk;
- unrecoverable processing;
- exhausted retry;
- security-relevant failure.

### 16.2 WARN

Use for:

- degraded behavior;
- retry;
- fallback;
- approaching limit;
- suspicious but non-fatal condition.

### 16.3 INFO

Use for:

- lifecycle event;
- significant business or operational transition;
- startup and shutdown;
- deployment version;
- connector state;
- workflow completion.

### 16.4 DEBUG

Use for diagnostic detail in controlled environments or temporary production troubleshooting.

### 16.5 TRACE

Use sparingly.

TRACE shall not be enabled broadly in production without review.

---

## 17. Logging Rules

Logs shall:

- be structured;
- be concise;
- avoid duplicate messages;
- include stable error codes;
- use parameterized logging;
- avoid secrets;
- avoid full sensitive payloads;
- avoid excessive stack traces for known business errors;
- identify retryable failures;
- identify business rejection separately.

---

## 18. Sensitive Data Redaction

The logging layer shall redact:

- passwords;
- access tokens;
- refresh tokens;
- private keys;
- API keys;
- payment credentials;
- sensitive personal data;
- full documents;
- unrestricted external payloads.

Redaction shall occur before telemetry leaves the process where practical.

---

## 19. Log Sampling

High-volume success logs may be sampled.

The following should not be sampled by default:

- errors;
- security denials;
- tenant-isolation failures;
- workflow failures;
- dead-letter creation;
- replay;
- metadata activation failure;
- privileged support action;
- AI policy denial.

---

# Part V — Metrics Architecture

---

## 20. Metric Types

The platform shall use:

- counters;
- gauges;
- histograms;
- summaries only where justified.

Histograms are preferred for latency distributions where aggregation is required.

---

## 21. Metric Naming

Metrics shall use:

- stable names;
- consistent units;
- explicit suffixes;
- bounded labels;
- documented ownership.

Examples:

```text
http_server_requests_total
http_server_request_duration_seconds
kafka_consumer_lag
temporal_activity_failures_total
metadata_resolution_duration_seconds
connector_requests_total
document_jobs_in_progress
ai_requests_total
tenant_rate_limit_rejections_total
```

---

## 22. Cardinality Control

High-cardinality labels are prohibited by default.

Avoid labels such as:

- user ID;
- policy ID;
- claim ID;
- request ID;
- raw URL;
- document ID;
- event ID.

Tenant ID may be allowed only when:

- tenant count is bounded;
- access is controlled;
- operational value justifies cardinality;
- aggregation strategy is defined.

---

## 23. Golden Signals

Every critical service should expose:

- latency;
- traffic;
- errors;
- saturation.

Additional domain signals may be required.

---

## 24. REST Metrics

Required REST metrics include:

- request count;
- latency;
- status class;
- timeout;
- authentication failure;
- authorization denial;
- concurrency conflict;
- rate-limit rejection;
- active request count.

---

## 25. Kafka Metrics

Required Kafka metrics include:

- produce count;
- produce latency;
- produce failure;
- consumer lag;
- processing latency;
- duplicate count;
- retry count;
- dead-letter count;
- partition imbalance;
- consumer rebalance.

---

## 26. Temporal Metrics

Required Temporal metrics include:

- workflow starts;
- workflow completions;
- workflow failures;
- workflow duration;
- Activity attempts;
- Activity failures;
- task-queue latency;
- schedule-to-start latency;
- stuck workflows;
- cancellation;
- signal failure.

---

## 27. Database Metrics

Required database metrics include:

- connection-pool usage;
- query latency;
- slow query count;
- lock wait;
- transaction rollback;
- disk usage;
- replication status where applicable;
- backup status;
- migration status.

---

## 28. Redis Metrics

Required Redis metrics include:

- hit rate;
- miss rate;
- memory usage;
- eviction;
- command latency;
- connection count;
- keyspace growth;
- restart.

---

## 29. Object Storage Metrics

Required object-storage metrics include:

- upload count;
- download count;
- upload failure;
- scan failure;
- object size;
- storage growth;
- signed-link failure;
- retention deletion;
- unavailable object reference.

---

# Part VI — Distributed Tracing

---

## 30. Trace Coverage

Tracing shall cover:

- inbound REST requests;
- outbound REST calls;
- Kafka publication;
- Kafka consumption;
- Temporal workflow and Activity execution;
- database calls;
- Redis calls;
- connector calls;
- document rendering;
- notification dispatch;
- AI Gateway calls.

---

## 31. Span Attributes

Approved attributes may include:

- service;
- operation;
- route;
- tenant class;
- tenant ID where permitted;
- event type;
- workflow type;
- connector ID;
- provider;
- metadata artifact type;
- metadata version;
- model ID;
- prompt version;
- error code.

---

## 32. Trace Sampling

Sampling strategy may combine:

- head sampling;
- tail sampling;
- error-based retention;
- latency-based retention;
- high-risk journey retention;
- tenant-criticality retention.

Always retain traces for:

- failed critical workflow;
- cross-tenant denial;
- replay;
- privileged support action;
- high-impact AI action where policy requires;
- security incident.

---

## 33. Trace Retention

Trace retention shall balance:

- incident-investigation need;
- storage cost;
- data sensitivity;
- regulatory need;
- sampling strategy.

---

# Part VII — Business Observability

---

## 34. Business Telemetry

Business observability measures outcomes rather than only technical health.

Examples:

- proposals submitted;
- policies issued;
- endorsements completed;
- claims registered;
- payments reconciled;
- notifications delivered;
- documents generated;
- workflows awaiting approval;
- failed product activations;
- partner transactions completed.

---

## 35. Business Event Metrics

Business metrics should derive from:

- domain events;
- authoritative service counters;
- workflow completion events;
- audited business transitions.

They shall not be inferred solely from UI clicks.

---

## 36. Business Failure Classification

Business failures shall be classified separately from technical failures.

Examples:

- underwriting declined;
- endorsement rejected;
- claim not covered;
- invalid policy state;
- payment refused by provider;
- customer cancelled operation.

A business rejection may be a successful system execution.

---

## 37. Journey Dashboard

A journey dashboard should show:

- request volume;
- completion rate;
- abandonment;
- business rejection;
- technical failure;
- latency;
- workflow wait time;
- external-provider delay;
- tenant distribution.

---

# Part VIII — Metadata and Product Studio Observability

---

## 38. Design-Time Metrics

Product Studio should expose:

- active authors;
- draft count;
- validation failures;
- preview execution;
- review duration;
- publication success;
- activation success;
- rollback;
- dependency conflict;
- artifact type usage.

---

## 39. Runtime Metadata Metrics

Runtime metadata observability shall include:

- resolution latency;
- cache hit rate;
- package-load failure;
- compatibility failure;
- inactive artifact request;
- overlay conflict;
- content-hash mismatch;
- runtime-provider mismatch.

---

## 40. Artifact Correlation

A runtime trace should record:

- artifact ID;
- artifact version;
- package version;
- overlay version;
- activation ID;
- runtime provider version.

Sensitive artifact content shall not be included.

---

# Part IX — Integration Observability

---

## 41. Connector Metrics

Every connector shall expose:

- request count;
- success rate;
- provider latency;
- timeout;
- retry;
- circuit state;
- authentication failure;
- rate-limit response;
- mapping failure;
- provider business rejection;
- quota use.

---

## 42. Partner Health

Partner health should include:

- last successful interaction;
- error rate;
- latency;
- certificate expiry;
- credential expiry;
- callback backlog;
- dead letters;
- replay activity;
- support status.

---

## 43. Mapping Observability

Mapping telemetry should include:

- mapping ID;
- version;
- source schema;
- target schema;
- transformation latency;
- validation failure;
- reference-data failure;
- field-error category.

Payload values shall not be logged by default.

---

# Part X — AI Observability

---

## 44. AI Metrics

AI Gateway shall expose:

- request count;
- success;
- policy denial;
- model failure;
- provider timeout;
- output-validation failure;
- fallback use;
- human-review requirement;
- model latency;
- token or cost usage;
- cache use where approved.

---

## 45. AI Quality Metrics

AI quality metrics may include:

- evaluation score;
- groundedness;
- structured-output validity;
- human acceptance;
- human correction;
- false-positive rate;
- false-negative rate;
- drift indicator;
- policy violation.

---

## 46. AI Correlation

AI execution shall be traceable to:

- use case;
- tenant;
- caller;
- model;
- prompt version;
- retrieval index version;
- source references;
- tool calls;
- validation result;
- human review;
- final domain outcome.

---

## 47. AI Cost Monitoring

Cost telemetry should support:

- tenant;
- use case;
- model;
- provider;
- operation;
- time period;
- budget threshold;
- anomaly detection.

---

# Part XI — Security Observability

---

## 48. Security Telemetry

Security telemetry includes:

- authentication failure;
- authorization denial;
- tenant mismatch;
- suspicious tenant switching;
- privilege elevation;
- secret-access anomaly;
- replay operation;
- unusual export;
- malware detection;
- certificate expiry;
- vulnerable image;
- AI policy denial;
- low-code security violation.

---

## 49. Security Event Routing

Security-relevant telemetry may be routed to:

- security analytics;
- incident alerting;
- compliance evidence;
- audit correlation.

Access shall be restricted.

---

## 50. Security Alert Priorities

High-priority alerts include:

- confirmed cross-tenant access;
- secret exposure;
- privileged-account compromise;
- suspicious replay;
- audit tampering;
- malware in uploaded content;
- unauthorized AI tool invocation;
- provider credential misuse.

---

# Part XII — Tenant-Aware Observability

---

## 51. Tenant Visibility

Tenant-aware observability supports:

- affected-tenant identification;
- tenant-level SLOs;
- tenant rate limits;
- tenant-specific provider health;
- tenant-specific metadata activation;
- noisy-neighbor detection;
- support scoping.

---

## 52. Tenant Privacy

Tenant identifiers in telemetry shall be:

- internal stable IDs;
- access-controlled;
- minimized;
- excluded from public dashboards;
- omitted when not operationally necessary.

Tenant names and business-sensitive labels should be resolved only in protected support tools.

---

## 53. Tenant Fairness Metrics

Metrics may include:

- resource usage by tenant;
- request volume;
- queue depth;
- connector volume;
- storage growth;
- AI cost;
- throttling;
- latency distribution.

These metrics support noisy-neighbor controls and capacity planning.

---

# Part XIII — Health Architecture

---

## 54. Health Types

Every service shall expose:

- startup;
- readiness;
- liveness.

---

## 55. Readiness Semantics

A service is ready when it can safely accept its intended workload.

Readiness should consider only mandatory dependencies.

Optional dependency failure may result in degraded status without removing readiness.

---

## 56. Dependency Health

Dependency health should classify:

- healthy;
- degraded;
- unavailable;
- unknown.

The health endpoint should not expose sensitive configuration.

---

## 57. Synthetic Monitoring

Synthetic checks should validate critical journeys.

Examples:

- login;
- tenant selection;
- metadata resolution;
- safe policy query;
- Kafka publication path;
- Temporal worker polling;
- document generation;
- connector sandbox operation.

---

# Part XIV — SLI, SLO, and Error Budget

---

## 58. Service-Level Indicator

An SLI is a quantitative measure of service behavior.

Examples:

- successful request ratio;
- latency percentile;
- workflow completion time;
- event-processing delay;
- metadata-resolution success;
- document-generation success;
- connector success.

---

## 59. Service-Level Objective

An SLO defines the target for an SLI over a window.

Every critical service shall have SLOs appropriate to its responsibilities.

---

## 60. Example SLO Categories

- availability;
- latency;
- correctness;
- freshness;
- durability;
- workflow completion;
- event-processing delay;
- provider integration;
- recovery.

---

## 61. Error Budget

Error budget is the permitted unreliability within the SLO window.

Error-budget policy may influence:

- release pace;
- reliability work;
- change freeze;
- capacity investment;
- incident review.

---

## 62. SLO Hierarchy

SLOs may exist at:

- service level;
- journey level;
- tenant tier;
- provider integration;
- business capability.

Journey-level objectives are often more meaningful than isolated service objectives.

---

# Part XV — Dashboards

---

## 63. Dashboard Types

### 63.1 Executive Reliability Dashboard

Shows:

- critical journey availability;
- major incidents;
- SLO compliance;
- tenant impact;
- error-budget status.

### 63.2 Platform Operations Dashboard

Shows:

- service health;
- host health;
- Kafka;
- Temporal;
- databases;
- Redis;
- storage;
- deployments.

### 63.3 Domain Dashboard

Shows:

- domain throughput;
- business failures;
- technical failures;
- workflow backlog;
- event delay.

### 63.4 Integration Dashboard

Shows:

- partner health;
- connector latency;
- retries;
- circuit state;
- dead letters;
- replay.

### 63.5 Product Studio Dashboard

Shows:

- validation;
- publication;
- activation;
- authoring backlog;
- runtime compatibility.

### 63.6 Security Dashboard

Shows:

- authentication anomalies;
- authorization denials;
- privileged access;
- vulnerabilities;
- security incidents.

---

## 64. Dashboard Design Rules

A dashboard shall:

- state its audience;
- state the question it answers;
- identify owner;
- avoid redundant panels;
- use consistent units;
- include thresholds or targets;
- link to runbooks;
- support drill-down;
- show deployment version;
- show data freshness.

---

# Part XVI — Alerting

---

## 65. Alert Principles

Alerts shall be:

- actionable;
- owned;
- severity-classified;
- deduplicated;
- routed;
- linked to a runbook;
- tested;
- reviewed.

---

## 66. Alert Categories

- availability;
- latency;
- saturation;
- correctness;
- security;
- data quality;
- event lag;
- workflow backlog;
- provider failure;
- backup failure;
- certificate expiry;
- cost anomaly.

---

## 67. Symptom-Based Alerting

Prefer alerts such as:

- endorsement completion SLO violated;
- policy API error rate above threshold;
- Kafka consumer lag threatens freshness objective;
- connector circuit open for critical provider;
- metadata resolution failing.

Avoid paging only because:

- CPU briefly increased;
- one container restarted;
- one non-critical log appeared.

---

## 68. Alert Severity

### Severity 1

- broad critical outage;
- cross-tenant security breach;
- confirmed data loss;
- critical business journey unavailable.

### Severity 2

- major degradation;
- one critical tenant affected;
- critical provider unavailable;
- severe backlog.

### Severity 3

- limited degradation;
- non-critical component failure;
- recoverable operational issue.

### Severity 4

- informational or maintenance action.

---

## 69. Alert Routing

Routing shall consider:

- service owner;
- domain owner;
- operations;
- security;
- data;
- integration;
- tenant-support team.

---

## 70. Alert Suppression

Suppression may be used for:

- approved maintenance;
- known dependency incident;
- duplicated downstream symptoms;
- planned test.

Suppression shall be time-limited and auditable.

---

# Part XVII — Incident Support

---

## 71. Incident Investigation Flow

```mermaid
flowchart LR
    Alert["Alert or User Report"]
    Scope["Identify Service, Tenant, and Journey"]
    Correlate["Correlate Logs, Metrics, Traces, Events, and Workflows"]
    Diagnose["Diagnose Failure"]
    Mitigate["Mitigate"]
    Verify["Verify Recovery"]
    Review["Post-Incident Review"]

    Alert --> Scope --> Correlate --> Diagnose --> Mitigate --> Verify --> Review
```

---

## 72. Investigation Context

Support tooling should display:

- tenant;
- service;
- deployment version;
- trace;
- event;
- workflow;
- connector;
- metadata version;
- recent errors;
- SLO status;
- related incident.

---

## 73. Operational Timeline

An incident timeline should combine:

- deployment;
- configuration change;
- metadata activation;
- provider incident;
- alert;
- service restart;
- workflow failure;
- remediation action.

---

## 74. Post-Incident Observability Review

Every significant incident shall ask:

- Was the issue detected automatically?
- Was the alert actionable?
- Was correlation complete?
- Were dashboards useful?
- Was critical telemetry missing?
- Was telemetry too noisy?
- Did sensitive data appear?
- Should an SLO or runbook change?

---

# Part XVIII — Retention and Storage

---

## 75. Telemetry Retention

Retention shall differ by telemetry type.

Factors include:

- incident investigation;
- security;
- cost;
- data sensitivity;
- compliance;
- sampling;
- aggregate preservation.

---

## 76. Suggested Retention Tiers

### Hot

Recent searchable telemetry for active operations.

### Warm

Lower-cost searchable telemetry for investigation and trend analysis.

### Archive

Longer-term compressed evidence where required.

Exact periods shall be governed separately.

---

## 77. Telemetry Data Lifecycle

Telemetry shall support:

- ingestion;
- enrichment;
- redaction;
- storage;
- access;
- retention;
- deletion;
- archive;
- legal hold where required.

---

## 78. Capacity Management

Capacity planning shall consider:

- log volume;
- trace volume;
- metric cardinality;
- tenant count;
- service count;
- event volume;
- incident retention;
- AI telemetry;
- dashboard query load.

---

# Part XIX — Privacy and Security

---

## 79. Telemetry Classification

Telemetry may contain:

- Internal;
- Confidential;
- Restricted data.

Classification applies to logs, traces, metrics labels, dashboards, and exports.

---

## 80. Access Control

Observability access shall be role-based.

Examples:

- service owner;
- domain operator;
- tenant support;
- security analyst;
- platform administrator;
- auditor.

Cross-tenant access requires privileged authorization.

---

## 81. Redaction and Tokenization

Sensitive identifiers may be:

- masked;
- hashed;
- tokenized;
- omitted;
- resolved only in protected support tooling.

---

## 82. Telemetry Export

Exports shall be:

- authorized;
- scoped;
- encrypted;
- expiring;
- audited;
- classified.

---

# Part XX — Deployment and Reliability of Observability

---

## 83. Collector Availability

Collector failure shall not block critical application transactions.

Applications should:

- buffer within safe limits;
- drop low-priority telemetry under pressure;
- preserve critical error and security telemetry where practical;
- expose collector-export failure metrics.

---

## 84. Backpressure

The telemetry pipeline shall define:

- queue limits;
- batch size;
- retry;
- disk buffering where approved;
- drop policy;
- priority policy.

---

## 85. Observability Store Failure

When an observability store is unavailable:

- application processing continues;
- collectors buffer within limits;
- alerts indicate telemetry loss;
- security-critical telemetry receives priority;
- recovery procedures restore ingestion.

---

## 86. Docker Compose Deployment

A Compose observability profile may include:

- OpenTelemetry Collector;
- log store;
- metrics store;
- trace store;
- dashboard service;
- alert manager;
- host exporter;
- database exporters;
- Kafka exporter;
- Temporal telemetry integration.

---

# Part XXI — Observability Testing

---

## 87. Instrumentation Tests

Tests shall verify:

- trace creation;
- context propagation;
- structured logging;
- required resource attributes;
- metric registration;
- redaction;
- error classification;
- tenant-field policy.

---

## 88. Alert Tests

Alerts shall be tested through:

- synthetic failure;
- threshold simulation;
- dependency outage;
- certificate-expiry simulation;
- Kafka lag;
- Temporal backlog;
- provider timeout;
- backup failure.

---

## 89. Dashboard Tests

Dashboard validation should confirm:

- data source;
- freshness;
- units;
- filters;
- tenant scope;
- drill-down;
- owner;
- runbook link.

---

## 90. SLO Tests

SLO calculations shall be validated against:

- known test data;
- maintenance windows;
- partial failures;
- business rejection;
- missing telemetry;
- multi-tenant aggregation.

---

# Part XXII — Governance

---

## 91. Observability Ownership

Every service owner owns:

- service metrics;
- service dashboards;
- service alerts;
- service SLOs;
- service runbooks.

The platform observability team owns:

- standards;
- collectors;
- shared stores;
- shared dashboards;
- common libraries;
- telemetry governance.

---

## 92. Review Triggers

Observability review is required for:

- new critical service;
- new business journey;
- new external provider;
- new Kafka event family;
- new Temporal workflow;
- new AI use case;
- new tenant tier;
- new high-cardinality metric;
- new security-sensitive telemetry.

---

## 93. Observability Catalogue

The observability catalogue should contain:

- service;
- owner;
- dashboards;
- alerts;
- SLOs;
- runbooks;
- telemetry sources;
- retention;
- access policy;
- status.

---

## 94. Fitness Functions

Automated controls should verify:

- every production service emits health;
- every production service emits traces;
- every critical API has latency and error metrics;
- every Kafka consumer exposes lag;
- every Temporal worker exposes task-queue metrics;
- every connector exposes provider metrics;
- every alert has owner and runbook;
- no metric uses prohibited high-cardinality labels;
- no logs contain known secret patterns;
- every critical journey has an SLO;
- telemetry includes service version;
- tenant-aware views enforce access control.

---

# Part XXIII — Observability Risks

---

## 95. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| OBS-001 | Logs contain secrets | Security breach | Redaction and scanning |
| OBS-002 | Metrics have unbounded cardinality | Cost and performance failure | Label governance |
| OBS-003 | Alerts are noisy | Alert fatigue | Symptom-based alerting |
| OBS-004 | Missing tenant context | Slow incident scope | Trusted tenant correlation |
| OBS-005 | Telemetry is mistaken for audit | Evidence gap | Separate audit architecture |
| OBS-006 | Product Studio actions are not correlated to runtime | Change diagnosis failure | Artifact and activation IDs |
| OBS-007 | Kafka lag is not monitored | Stale projections | Consumer-lag SLOs |
| OBS-008 | Temporal backlog is hidden | Process delay | Task-queue metrics |
| OBS-009 | Provider failures lack visibility | Customer-impact delay | Connector dashboards |
| OBS-010 | AI cost grows unnoticed | Financial risk | Cost telemetry and budgets |
| OBS-011 | Observability store failure blocks application | Availability loss | Asynchronous collection |
| OBS-012 | Cross-tenant dashboards expose data | Privacy breach | Scoped access and internal IDs |

---

# Part XXIV — Decisions Confirmed

---

## 96. Observability Decisions

This document confirms:

1. OpenTelemetry is the instrumentation baseline.
2. Logs, metrics, traces, and audit are distinct but correlated.
3. Every production service emits structured telemetry.
4. End-to-end correlation spans REST, Kafka, Temporal, connectors, and AI.
5. Tenant-aware observability is required.
6. Metrics cardinality is governed.
7. Critical journeys have SLOs.
8. Alerts are symptom-based and actionable.
9. Product Studio publication and runtime activation are observable.
10. Kafka lag and Temporal backlog are first-class signals.
11. AI quality, cost, and policy outcomes are observable.
12. Observability failure shall not block critical business processing.
13. Telemetry retention is risk-based.
14. Dashboards and alerts have owners.
15. Observability controls are tested and governed.

---

# Part XXV — Follow-On Documents

---

## 97. Follow-On Architecture Views

- `09-tenancy-architecture.md`
- `10-disaster-recovery-architecture.md`

---

## 98. Follow-On Observability Specifications

- telemetry field standard;
- logging standard;
- metric naming standard;
- trace propagation standard;
- alert-severity standard;
- SLO template;
- dashboard template;
- OpenTelemetry Collector deployment;
- Kafka observability runbook;
- Temporal observability runbook;
- connector monitoring standard;
- AI observability standard;
- telemetry retention matrix;
- incident-correlation guide.

---

# Part XXVI — Review and Approval

---

## 99. Review Questions

1. Is end-to-end correlation complete?
2. Are log fields and redaction rules sufficient?
3. Are metric labels bounded?
4. Are traces linked across REST, Kafka, and Temporal?
5. Are business outcomes observable?
6. Is Product Studio and metadata runtime observable?
7. Are connector and partner metrics complete?
8. Is AI quality and cost observable?
9. Is tenant privacy protected?
10. Are health semantics correct?
11. Are SLOs and error budgets practical?
12. Are dashboards audience-specific?
13. Are alerts actionable?
14. Does incident support have enough context?
15. Are telemetry retention and access governed?
16. Is observability resilient?
17. Are tests complete?
18. Are ownership and governance clear?
19. Is the design practical for Docker Compose?
20. Are unresolved issues recorded as ADRs or risks?

---

## 100. Approval Criteria

This document may move from `Draft` to `Review` when:

- observability principles are accepted;
- collection and correlation architecture are accepted;
- logging, metrics, and tracing standards are accepted;
- business, metadata, integration, AI, security, and tenant observability are accepted;
- health, SLO, dashboard, alert, incident, retention, security, and testing models are accepted.

This document may move from `Review` to `Approved` when:

- Observability and Reliability Architect approves;
- Enterprise Platform Architect approves;
- Security Architect approves;
- Operations Architect approves;
- Domain and Integration owners approve relevant signals;
- telemetry ownership is assigned;
- initial collector, dashboard, alert, and SLO standards are created;
- required observability ADRs are accepted.

---

## 101. References

### 101.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- [`05-security-architecture.md`](./05-security-architecture.md)
- [`06-data-architecture.md`](./06-data-architecture.md)
- [`07-integration-architecture.md`](./07-integration-architecture.md)
- foundation documents listed in Section 2;
- `09-tenancy-architecture.md`;
- `10-disaster-recovery-architecture.md`.

### 101.2 External References

- OpenTelemetry
- Site Reliability Engineering by Betsy Beyer and contributors
- The Site Reliability Workbook by Betsy Beyer and contributors
- Distributed Systems Observability by Cindy Sridharan
- Release It! by Michael Nygard
- Apache Kafka operational concepts
- Temporal observability concepts
- Docker Compose Specification
