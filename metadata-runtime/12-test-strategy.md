# Metadata Runtime Test Strategy
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: MDR-TST-012  
Owner: Metadata Runtime Quality Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the test strategy for Metadata Runtime within the Metadata-Driven Enterprise Digital Platform.

Metadata Runtime is a production-critical platform capability responsible for:

- registering immutable metadata packages;
- verifying package identity and integrity;
- promoting packages across environments;
- managing effective-dated activations;
- resolving exact runtime packages;
- enforcing tenant isolation;
- validating runtime-provider compatibility;
- supporting overlays;
- caching deterministic results;
- preserving historical package evidence;
- publishing lifecycle events;
- supporting rollback, revocation, reconciliation, and recovery.

A defect in Metadata Runtime can cause:

- incorrect product behavior;
- wrong form, rule, decision, workflow, mapping, document, or notification selection;
- cross-tenant metadata exposure;
- use of an unapproved package;
- use of a revoked package;
- activation ambiguity;
- provider incompatibility;
- stale-cache execution;
- historical interpretation failure;
- failed rollback;
- runtime outage;
- incomplete audit evidence.

The test strategy shall demonstrate that Metadata Runtime is:

- deterministic;
- tenant-safe;
- secure;
- resilient;
- observable;
- recoverable;
- backward-compatible;
- operationally supportable;
- independent from Product Studio availability;
- extensible without weakening existing guarantees.

This document defines:

- quality objectives;
- test principles;
- test levels;
- test environments;
- test-data strategy;
- package tests;
- activation tests;
- resolution-engine tests;
- provider-contract tests;
- cache tests;
- security tests;
- API tests;
- persistence tests;
- event tests;
- observability tests;
- performance tests;
- resilience tests;
- disaster-recovery tests;
- migration tests;
- compatibility tests;
- historical-resolution tests;
- tenant-isolation tests;
- release gates;
- automation;
- defect handling;
- evidence;
- governance.

The strategy is domain-neutral and supports insurance-first delivery.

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
- [`09-data-model.md`](./09-data-model.md)
- [`10-api-contracts.md`](./10-api-contracts.md)
- [`11-observability-and-operations.md`](./11-observability-and-operations.md)

It depends on Product Studio documents governing:

- artifact models;
- publication;
- package construction;
- provider registration;
- preview and simulation;
- security;
- APIs;
- frontend;
- test strategy.

It is governed by platform documents for:

- quality attributes;
- security;
- tenancy;
- integration;
- data;
- observability;
- disaster recovery;
- cloud-native operation;
- governance.

---

## 3. Audience

Primary readers include:

- Metadata Runtime Quality Architects;
- QA engineers;
- backend engineers;
- Metadata Runtime architects;
- runtime-provider owners;
- Product Studio teams;
- security engineers;
- database engineers;
- performance engineers;
- site reliability engineers;
- release engineers;
- operations engineers;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- automated and manual test strategy;
- unit testing;
- aggregate testing;
- repository testing;
- component testing;
- integration testing;
- API contract testing;
- provider certification;
- event testing;
- security testing;
- tenant-isolation testing;
- deterministic-resolution testing;
- cache testing;
- package integrity testing;
- activation testing;
- historical-resolution testing;
- performance testing;
- resilience testing;
- fault injection;
- migration testing;
- backup and restore testing;
- observability testing;
- release quality gates;
- test evidence;
- governance.

### 4.2 Out of Scope

- detailed test cases for every future artifact type;
- final test-management product;
- final performance thresholds;
- full enterprise penetration-testing process;
- complete Product Studio test strategy;
- detailed runtime-provider internal implementation tests;
- complete domain-service business test suites;
- final staffing plan.

---

## 5. Quality Objectives

The Metadata Runtime test strategy shall prove that:

1. Packages remain immutable.
2. Package hashes and manifests are verified.
3. Activations reference eligible packages only.
4. Effective dates are interpreted correctly.
5. Resolution is deterministic.
6. Ambiguity fails closed.
7. Tenant isolation is enforced end to end.
8. Provider compatibility is enforced.
9. Cache behavior does not alter correctness.
10. Revocation propagates safely.
11. Rollback creates correct superseding state.
12. Historical evidence remains reproducible.
13. REST and OpenAPI contracts remain compatible.
14. Outbox publication is reliable.
15. PostgreSQL remains authoritative.
16. Redis and Kafka failures are survivable according to policy.
17. Backup and restore preserve integrity and tenant scope.
18. Telemetry exposes failures without leaking sensitive data.
19. Releases meet documented quality gates.
20. New artifact types and providers cannot weaken existing contracts.

---

# Part I — Test Principles

---

## 6. Core Principles

| Principle | Statement |
|---|---|
| Test the Invariants First | Package immutability, tenant isolation, activation eligibility, and deterministic resolution are primary |
| Shift Left | Schemas, contracts, policies, and package rules are validated before deployment |
| Test at the Lowest Reliable Level | Fast unit tests cover pure logic; integration tests cover infrastructure contracts |
| Production-Like Dependencies | PostgreSQL, Redis, and Kafka behavior is tested using real compatible services |
| Determinism Is Measured | Identical inputs and state shall produce identical results |
| Failure Is a Test Input | Dependency failure, stale cache, event delay, and recovery are tested deliberately |
| Tenant Isolation Is Negative-Tested | Tests actively attempt cross-tenant access |
| Immutable Evidence Is Reused | Golden packages and recorded scenarios support repeatable regression |
| Contracts Are Executable | OpenAPI, package schemas, provider contracts, and event schemas drive tests |
| Tests Are Observable | Test runs confirm metrics, logs, traces, and alerts |
| Release Gates Are Objective | Promotion depends on measurable evidence |
| Historical Behavior Matters | Prior package and policy versions remain testable |
| Security Is Continuous | Authorization, package integrity, secret handling, and support access are tested in pipelines |
| Flaky Tests Are Defects | Unreliable tests are quarantined temporarily, owned, and repaired |
| Test Data Is Governed | Synthetic and masked data replaces unnecessary production data |

---

## 7. Testing Pyramid

The recommended test distribution is:

1. many fast unit and policy tests;
2. substantial component and repository tests;
3. focused integration and contract tests;
4. targeted end-to-end tests;
5. specialized performance, resilience, security, and recovery tests.

```mermaid
flowchart TB
    E2E["End-to-End and Operational Tests"]
    Integration["Integration and Contract Tests"]
    Component["Component and Repository Tests"]
    Unit["Unit, Aggregate, Policy, and Schema Tests"]

    Unit --> Component --> Integration --> E2E
```

---

## 8. Test Independence

Tests shall avoid:

- hidden execution order;
- shared mutable tenant state;
- dependence on wall-clock timing without control;
- dependence on global latest package;
- reuse of unscoped idempotency keys;
- direct mutation of test databases outside owned fixtures.

---

## 9. Reproducibility

A test shall capture:

- application version;
- database schema version;
- package ID and hash;
- activation-policy version;
- provider version;
- test-data version;
- clock input;
- random seed where applicable;
- environment configuration.

---

# Part II — Test Levels

---

## 10. Unit Tests

Unit tests cover:

- value objects;
- package-hash validation;
- lifecycle rules;
- effective-interval logic;
- context normalization;
- precedence comparison;
- fallback decisions;
- ambiguity detection;
- generation calculation;
- error mapping;
- permission predicates;
- idempotency request hashing.

Unit tests shall be:

- fast;
- deterministic;
- isolated;
- run on every commit.

---

## 11. Aggregate Tests

Aggregate tests cover:

- MetadataPackage transitions;
- Activation transitions;
- ProviderVersion transitions;
- OverlaySet immutability;
- ResolutionPolicy versioning;
- approval binding;
- rollback creation;
- package revocation;
- optimistic concurrency behavior.

---

## 12. Component Tests

Component tests exercise one logical module with real internal dependencies where practical.

Examples:

- Package Registry with PostgreSQL;
- Activation Administration with PostgreSQL;
- Resolution Engine with stubbed external services and real Redis;
- Package Delivery with object-storage emulator or compatible service;
- Provider Compatibility with real registry persistence.

---

## 13. Repository Tests

Repository tests verify:

- SQL mappings;
- tenant predicates;
- indexes;
- effective-date queries;
- optimistic locking;
- JSONB validation;
- outbox persistence;
- append-only history;
- migration compatibility.

Use PostgreSQL through Testcontainers.

---

## 14. Integration Tests

Integration tests cover collaborations among:

- API and application service;
- database;
- Redis;
- Kafka;
- object storage;
- Tenant Management adapter;
- Identity adapter;
- Audit adapter;
- runtime-provider adapter.

---

## 15. Contract Tests

Contract tests prove compatibility between:

- Product Studio and package registration;
- release tooling and promotion;
- administrative UI and activation APIs;
- runtime clients and Resolution API;
- runtime providers and Package Delivery;
- Runtime Providers and domain-service commands;
- lifecycle event producers and consumers.

---

## 16. End-to-End Tests

End-to-end tests validate complete user and service outcomes.

Examples:

- publish package, register, verify, promote, activate, resolve, load, execute;
- schedule future activation and verify boundary transition;
- revoke active package and verify fallback or failure;
- rollback production activation;
- reconstruct historical package evidence;
- restore platform state and resolve known package.

End-to-end tests shall remain focused and stable.

---

# Part III — Test Environments

---

## 17. Environment Model

Recommended test environments:

- local developer;
- pull-request ephemeral;
- integration;
- contract certification;
- security;
- performance;
- staging;
- disaster-recovery exercise;
- pilot production.

---

## 18. Local Environment

Local development uses Docker Compose with:

- Metadata Runtime;
- PostgreSQL;
- Redis;
- Kafka;
- object storage;
- OpenTelemetry collector;
- selected provider stubs or services.

---

## 19. Pull-Request Environment

An ephemeral environment may run:

- migrations;
- API tests;
- integration tests;
- contract tests;
- synthetic package flows;
- tenant-isolation tests.

---

## 20. Integration Environment

The integration environment connects:

- Product Studio publication;
- Metadata Runtime;
- Runtime Providers;
- Tenant Management;
- Identity;
- Audit;
- Kafka;
- object storage.

---

## 21. Contract Certification Environment

This environment certifies:

- provider versions;
- package schemas;
- component versions;
- generated clients;
- OpenAPI compatibility;
- event schemas.

---

## 22. Performance Environment

Performance testing requires:

- production-like topology;
- realistic package inventory;
- realistic tenant count;
- controlled background load;
- representative cache state;
- isolated measurements.

---

## 23. Staging Environment

Staging should match production in:

- application version;
- database schema;
- security policy;
- cache behavior;
- provider contracts;
- object storage;
- telemetry;
- activation process.

---

## 24. Test Environment Isolation

Each environment shall use separate:

- credentials;
- tenants;
- package namespaces;
- object paths;
- Kafka topics or logical prefixes;
- audit scope;
- support sessions.

---

# Part IV — Test Data Strategy

---

## 25. Test Data Principles

Test data shall be:

- synthetic by default;
- tenant-scoped;
- versioned;
- reproducible;
- minimal;
- classified;
- safe for lower environments.

---

## 26. Synthetic Tenants

Maintain synthetic tenants representing:

- shared platform tenant;
- standard tenant;
- tenant group;
- dedicated tenant;
- suspended tenant;
- tenant with limited entitlement;
- multilingual tenant;
- multi-jurisdiction tenant.

---

## 27. Golden Package Catalogue

Maintain versioned golden packages for:

1. Minimal Valid Package;
2. Product Version Package;
3. Form Package;
4. Rule Set Package;
5. Decision Model Package;
6. Workflow Package;
7. Mapping Package;
8. Document Package;
9. Notification Package;
10. Tenant Overlay Package;
11. Composed Tenant Package;
12. Legacy Manifest Package;
13. Large Package;
14. Revoked Package;
15. Corrupted Package;
16. Unsupported Provider Package;
17. Missing Dependency Package;
18. Secret-Containing Invalid Package.

---

## 28. Golden Activation Catalogue

Maintain activations for:

- immediate tenant activation;
- future activation;
- bounded activation;
- open-ended activation;
- tenant-group baseline;
- domain baseline;
- platform baseline;
- channel override;
- locale override;
- jurisdiction override;
- rollout group;
- overlapping invalid activation;
- rollback activation;
- suspended activation;
- revoked-package activation.

---

## 29. Test Clocks

Effective-dating tests shall use a controllable clock.

Do not rely on real waiting for activation boundaries.

---

## 30. Test Identifiers

Test IDs shall be opaque and clearly separated from production namespaces.

---

## 31. Production Data Use

Production data shall not be used unless:

- explicitly approved;
- masked;
- minimized;
- tenant authorization exists;
- retention and deletion are defined;
- audit is recorded.

---

# Part V — Package Model Testing

---

## 32. Package Identity Tests

Verify:

- package ID is unique;
- package version follows policy;
- root artifact is explicit;
- tenant scope is valid;
- manifest version is supported;
- package hash is present;
- manifest hash is present.

---

## 33. Package Immutability Tests

After verification, attempt to change:

- package object reference;
- manifest reference;
- package hash;
- root artifact;
- tenant scope;
- included artifacts;
- provider requirements.

Every attempt shall fail.

Lifecycle status changes remain allowed through commands.

---

## 34. Manifest Tests

Validate:

- schema;
- required sections;
- included artifact entries;
- dependency locks;
- component locks;
- provider requirements;
- tenant scope;
- integrity section;
- extension handling;
- unknown required fields.

---

## 35. Dependency Closure Tests

Verify:

- direct dependencies;
- transitive dependencies;
- exact versions;
- exact hashes;
- optional dependency semantics;
- missing dependency failure;
- incompatible duplicate dependency failure;
- forbidden cycle failure.

---

## 36. Integrity Tests

Verify:

- correct package hash;
- wrong package hash;
- wrong manifest hash;
- wrong entry hash;
- missing object;
- truncated archive;
- altered generated plan;
- changed canonicalization version;
- restored object integrity.

---

## 37. Secret Scan Tests

Packages containing:

- passwords;
- access tokens;
- private keys;
- connection strings;
- credentials;

shall fail publication or registration.

Approved secret references shall pass.

---

## 38. Package Lifecycle Tests

Test valid and invalid transitions among:

- REGISTERED;
- VERIFIED;
- PROMOTED;
- AVAILABLE;
- DEPRECATED;
- SUSPENDED;
- REVOKED;
- ARCHIVED.

---

## 39. Package Promotion Tests

Verify:

- same package bytes across environments;
- no rebuild during promotion;
- required evidence;
- target provider compatibility;
- production authorization;
- duplicate promotion idempotency;
- revoked package rejection.

---

# Part VI — Activation Testing

---

## 40. Activation Creation Tests

Verify:

- eligible package required;
- tenant scope matches;
- environment promotion exists;
- effective interval valid;
- artifact identity matches package;
- overlay set valid;
- provider compatible;
- rollback package valid;
- approval requirements identified.

---

## 41. Effective-Date Tests

Test:

- exact start instant;
- one instant before start;
- exact end instant;
- one instant before end;
- open-ended interval;
- future interval;
- historical interval;
- local midnight;
- daylight-saving transition;
- business timezone conversion.

---

## 42. Conflict Tests

Test conflicts across:

- same tenant and artifact;
- tenant versus tenant group;
- tenant group overlap;
- channel wildcard;
- locale wildcard;
- jurisdiction hierarchy;
- rollout group;
- customer segment;
- equal priority;
- custom extension dimension.

---

## 43. Ambiguity Prevention Tests

Activation administration shall reject or flag candidate sets that would produce equal preferred resolution.

---

## 44. Approval Tests

Verify:

- independent approver;
- step-up authentication where required;
- approval content hash;
- scope binding;
- package binding;
- effective-time binding;
- policy-version binding;
- approval invalidation after material change.

---

## 45. Scheduling Tests

Verify:

- scheduled activation readiness;
- preloading;
- status transitions;
- missed scheduler event;
- resolver correctness despite scheduler delay;
- cache expiry before boundary;
- ActivationStarted event.

---

## 46. Rollback Tests

Verify:

- prior package eligible;
- target package promoted;
- target package not revoked;
- provider compatible;
- new superseding activation created;
- original history preserved;
- cache generation updated;
- rollback event published;
- repeated request idempotent.

---

## 47. Suspension and Revocation Tests

Verify:

- suspended activation no longer resolves;
- resumed activation resolves when valid;
- revoked package invalidates dependent activations;
- safe fallback used only when approved;
- controlled no-result when no fallback;
- provider-local use blocked.

---

# Part VII — Resolution Engine Testing

---

## 48. Context Validation Tests

Test:

- valid tenant;
- missing tenant;
- unauthorized tenant;
- invalid environment;
- unsupported artifact type;
- unknown dimension;
- malformed locale;
- invalid effective time;
- unauthorized historical request;
- provider impersonation.

---

## 49. Normalization Tests

Verify canonical handling for:

- locale;
- channel;
- jurisdiction;
- artifact key;
- environment;
- tenant;
- timestamps;
- empty values;
- wildcard values;
- extension dimensions.

---

## 50. Resolution Key Tests

For every registered dimension:

- changing the dimension changes key or generation;
- tenant always changes tenant-scoped key;
- policy version changes key;
- effective boundary changes key or generation;
- absent and wildcard semantics remain distinct;
- sensitive values are excluded.

---

## 51. Candidate Discovery Tests

Verify:

- exact tenant candidate;
- tenant-group candidate;
- domain baseline;
- platform baseline;
- effective interval;
- lifecycle filtering;
- channel exact and wildcard;
- locale exact and fallback;
- jurisdiction exact and parent;
- rollout group;
- bounded candidate count.

---

## 52. Deterministic Selection Tests

Given identical:

- normalized context;
- activation records;
- package registry;
- provider registry;
- tenant entitlement;
- policy version;

the same activation and package shall be selected.

Run repeated, randomized-order, and concurrent tests.

---

## 53. Precedence Tests

Test the approved order among:

- exact tenant;
- tenant group;
- domain baseline;
- platform baseline;
- exact artifact;
- jurisdiction;
- channel;
- locale;
- rollout group;
- customer segment;
- priority.

---

## 54. Ambiguity Tests

Create equal candidates and verify:

- no package is returned;
- standard error code;
- no cache population;
- operational event or telemetry;
- privileged explanation available;
- no tenant data leakage.

---

## 55. Fallback Tests

Verify:

- tenant default;
- domain baseline;
- platform baseline;
- locale fallback;
- controlled no-result;
- prohibited implicit latest;
- prohibited cross-tenant fallback;
- prohibited revoked-package fallback.

---

## 56. Overlay Resolution Tests

Verify:

- exact baseline;
- overlay order;
- tenant match;
- protected paths;
- composed hash;
- incompatible overlay failure;
- revoked overlay failure;
- explicit baseline fallback policy.

---

## 57. Historical Resolution Tests

Test:

- direct persisted package evidence;
- reconstructed historical context;
- prior policy version;
- ended activation;
- archived package;
- missing evidence;
- confidence classification;
- no rewriting of historical state.

---

# Part VIII — Runtime Provider Contract Testing

---

## 58. Provider Registration Tests

Verify:

- stable provider identity;
- immutable provider version;
- contract version;
- supported artifact types;
- supported schemas;
- supported components;
- tenant modes;
- environment support;
- owner;
- certification evidence.

---

## 59. Provider Compatibility Tests

Test:

- exact compatible version;
- bounded schema range;
- unsupported schema;
- unsupported component;
- missing capability;
- tenant-mode mismatch;
- environment mismatch;
- suspended provider;
- deprecated provider;
- certified fallback.

---

## 60. Package Acquisition Tests

Verify:

- resolved package evidence required;
- provider identity required;
- package hash verified;
- tenant scope verified;
- signed reference expiration;
- package download retry;
- local package cache;
- preload;
- revoked package blocked.

---

## 61. Provider Execution Contract Tests

Verify standard execution context:

- tenant;
- environment;
- package;
- package hash;
- activation;
- resolution;
- artifact;
- provider;
- effective time;
- correlation.

---

## 62. Deterministic Provider Tests

For deterministic providers, identical:

- package;
- provider version;
- input;
- reference data;
- time;
- policy;

shall produce equivalent output and reason codes.

---

## 63. Domain Command Tests

Verify:

- provider uses authenticated REST command;
- tenant context preserved;
- idempotency key used;
- domain rejection preserved;
- no direct database mutation;
- package evidence included;
- retry does not duplicate side effects.

---

## 64. Preview Tests

Verify preview:

- uses exact package snapshot;
- uses synthetic or masked data;
- suppresses production side effects;
- uses sandbox dependencies;
- produces trace;
- never sends real notification;
- never initiates payment;
- never mutates production domain state.

---

## 65. Temporal Workflow Tests

For workflows using Temporal:

- workflow code is deterministic;
- I/O occurs through Activities;
- retry policies are explicit;
- task queues are tenant-safe where required;
- workflow versioning supports replay;
- package evidence is preserved;
- long-running execution survives worker restart;
- domain state remains in owning service.

---

# Part IX — Cache Testing

---

## 66. Cache Layer Tests

Test:

- L0 request cache;
- L1 local cache;
- L2 Redis cache;
- package metadata cache;
- provider-local package cache;
- package-delivery cache.

---

## 67. Cache Correctness Tests

Verify:

- cached result equals authoritative result;
- package lifecycle validated;
- provider generation validated;
- tenant generation validated;
- overlay generation validated;
- policy generation validated;
- hard validity boundary enforced.

---

## 68. Invalidation Tests

Trigger:

- activation create;
- activation start;
- activation end;
- activation suspend;
- rollback;
- package revoke;
- provider compatibility change;
- tenant entitlement change;
- overlay change;
- resolution-policy change.

Verify affected entries are bypassed or invalidated.

---

## 69. Missed Event Tests

Drop invalidation event and verify:

- generation mismatch protects correctness;
- periodic reconciliation detects drift;
- stale hard-invalid entry is not used.

---

## 70. Negative Cache Tests

Verify:

- short TTL;
- complete key;
- activation creation invalidation;
- entitlement change invalidation;
- provider change invalidation;
- no cross-tenant disclosure;
- malformed requests are not cached.

---

## 71. Stampede Tests

Simulate:

- cold start;
- Redis restart;
- popular-key expiry;
- mass activation boundary;
- broad invalidation;
- provider-fleet restart.

Verify:

- bounded authoritative load;
- single-flight;
- request coalescing;
- tenant fairness;
- recovery.

---

## 72. Stale-Use Tests

Verify:

- low-risk approved soft stale;
- hard stale rejection;
- revoked rejection;
- high-risk fail closed;
- unknown generation behavior;
- telemetry and audit where required.

---

## 73. Cache Poisoning Tests

Attempt:

- altered payload;
- wrong tenant;
- wrong package hash;
- wrong schema version;
- malicious serialized content;
- forged generation;
- copied signed reference.

Every attempt shall fail safely.

---

# Part X — API Testing

---

## 74. OpenAPI Conformance

Every implemented endpoint shall match OpenAPI for:

- path;
- method;
- security;
- headers;
- request schema;
- response schema;
- status codes;
- errors;
- examples;
- deprecation.

---

## 75. Generated Client Tests

Generated Java and TypeScript clients shall:

- compile;
- authenticate;
- set tenant context;
- set correlation;
- set idempotency key;
- use ETag;
- parse operation resources;
- parse errors;
- tolerate additive fields.

---

## 76. Error Contract Tests

Verify:

- Problem Details-compatible shape;
- stable error code;
- correlation ID;
- retryable flag;
- field errors;
- no stack trace;
- no cross-tenant detail;
- correct HTTP status.

---

## 77. Idempotency Tests

Test:

- first request;
- exact replay;
- same key with different request;
- concurrent duplicate requests;
- expired key;
- tenant-scoped uniqueness;
- operation replay.

---

## 78. Concurrency Tests

Test:

- valid ETag;
- stale ETag;
- missing `If-Match`;
- concurrent activation approval;
- concurrent package suspension;
- concurrent provider lifecycle command;
- optimistic-lock error mapping.

---

## 79. Pagination Tests

Verify:

- cursor stability;
- tenant binding;
- filter binding;
- maximum page size;
- invalid cursor;
- sorting allowlist;
- changing collection behavior.

---

## 80. Rate-Limit Tests

Verify:

- service-specific limits;
- tenant fairness;
- historical-request limits;
- package-delivery limits;
- support limits;
- correct `429` response.

---

# Part XI — Persistence Testing

---

## 81. PostgreSQL Repository Tests

Use Testcontainers to verify:

- schema;
- constraints;
- foreign keys;
- tenant predicates;
- effective-date query;
- partial indexes;
- optimistic locking;
- JSONB schema validation;
- append-only history;
- transaction boundaries.

---

## 82. Outbox Tests

Verify:

- aggregate state and outbox commit together;
- failed transaction produces neither;
- duplicate publication safe;
- retry;
- ordering per aggregate;
- correlation and causation preserved;
- cleanup does not remove pending event.

---

## 83. Reconciliation Tests

Create drift:

- missing package object;
- orphan object;
- hash mismatch;
- invalid activation;
- provider incompatibility;
- stale cache generation;
- outbox backlog;
- missing audit reference.

Verify finding, severity, repair command, and evidence.

---

## 84. Migration Tests

Every Flyway or Liquibase migration shall run against:

- empty database;
- previous supported schema;
- representative active data;
- pending outbox;
- scheduled activations;
- archived packages;
- large transition history.

---

## 85. Backfill Tests

Verify backfills are:

- idempotent;
- resumable;
- batched;
- tenant-safe;
- observable;
- compatible with live application versions.

---

# Part XII — Event Testing

---

## 86. Event Schema Tests

Every event shall validate:

- event type;
- event version;
- aggregate ID;
- tenant;
- timestamp;
- correlation;
- causation;
- reason code;
- payload restrictions.

---

## 87. Producer Tests

Verify:

- event follows commit;
- unauthorized event is not published;
- duplicate command does not create unintended duplicate state;
- package bytes are not in event;
- secret values are absent.

---

## 88. Consumer Tests

Verify:

- duplicate event;
- out-of-order event;
- delayed event;
- unsupported version;
- invalid tenant;
- poison message;
- replay;
- idempotent generation update.

---

## 89. Kafka Interruption Tests

Simulate Kafka unavailable:

- state commits;
- outbox retains event;
- retry occurs;
- backlog alert fires;
- cache and providers reconcile after recovery.

---

# Part XIII — Security Testing

---

## 90. Authentication Tests

Test:

- expired token;
- wrong issuer;
- wrong audience;
- missing permission;
- revoked session;
- provider identity mismatch;
- service identity mismatch;
- expired certificate where applicable.

---

## 91. Authorization Tests

Attempt:

- package registration without permission;
- production promotion by non-production role;
- self-approval where prohibited;
- rollback another tenant;
- revoke package without privilege;
- inspect support evidence without session;
- broad invalidation without permission;
- package export without classification access.

---

## 92. Tenant-Isolation Tests

Attempt:

- cross-tenant resolution;
- cross-tenant package query;
- cross-tenant package delivery;
- cross-tenant activation inspection;
- copied cache key;
- copied delivery reference;
- provider-local package reuse;
- cross-tenant cursor reuse;
- tenant-group membership race.

---

## 93. Package Security Tests

Attempt:

- replace package object;
- alter manifest;
- wrong hash;
- embedded secret;
- duplicate package ID with different content;
- unsupported signature;
- access restricted package;
- download revoked package.

---

## 94. Activation Security Tests

Attempt:

- activate unpromoted package;
- activate revoked package;
- bypass approval;
- change scope after approval;
- use unauthorized priority;
- retroactive rewrite;
- rollback without incident reference;
- emergency command without step-up.

---

## 95. Support Security Tests

Verify:

- session tenant scope;
- session expiry;
- read-only behavior;
- reason requirement;
- audit;
- masked content;
- denied impersonation;
- no secret access.

---

## 96. Security Scanning

Pipelines should include:

- dependency scanning;
- container scanning;
- secret scanning;
- static analysis;
- infrastructure configuration checks;
- OpenAPI security linting;
- license policy checks.

---

## 97. Penetration Testing

Independent testing should focus on:

- tenant escape;
- package tampering;
- activation manipulation;
- provider impersonation;
- signed-reference theft;
- cache poisoning;
- support-session abuse;
- API enumeration;
- denial of service;
- supply-chain compromise.

---

# Part XIV — Observability Testing

---

## 98. Metric Tests

Verify:

- metric emitted;
- correct labels;
- bounded cardinality;
- success and failure separation;
- cache status;
- provider ID;
- no secret or personal labels.

---

## 99. Log Tests

Verify:

- structured format;
- correlation;
- package and activation identifiers;
- correct severity;
- no token;
- no secret;
- no signed reference;
- no full package payload;
- tenant masking policy.

---

## 100. Trace Tests

Verify context propagation across:

- Gateway;
- resolver;
- PostgreSQL;
- Redis;
- object storage;
- Kafka;
- provider;
- domain command;
- Temporal workflow where used.

---

## 101. Alert Tests

Every critical alert shall be triggered safely in a controlled environment.

Verify:

- threshold;
- severity;
- owner;
- runbook link;
- deduplication;
- recovery notification.

---

## 102. Dashboard Tests

Verify dashboards display:

- resolution health;
- activation readiness;
- package integrity;
- provider compatibility;
- cache health;
- outbox;
- reconciliation;
- backup and restore;
- security signals.

---

# Part XV — Performance Testing

---

## 103. Performance Objectives

Performance testing shall establish:

- baseline;
- capacity;
- scalability;
- bottlenecks;
- cache effectiveness;
- regression thresholds;
- failure behavior under load.

---

## 104. Workload Profiles

Test:

1. steady-state resolution;
2. cache-hit-heavy resolution;
3. cache-miss-heavy resolution;
4. cold start;
5. mass tenant launch;
6. scheduled activation boundary;
7. package preload;
8. historical-resolution burst;
9. provider compatibility evaluation;
10. rollback and revocation event burst.

---

## 105. Resolution Performance

Measure:

- median;
- p95;
- p99;
- throughput;
- error rate;
- candidate count;
- database time;
- cache time;
- compatibility time;
- serialization time.

---

## 106. Package Performance

Measure:

- registration;
- verification;
- manifest parsing;
- hash calculation;
- object upload;
- object download;
- large package delivery;
- provider first load;
- parsed-plan load.

---

## 107. Activation Performance

Measure:

- validation;
- conflict detection;
- approval command;
- scheduling;
- impact analysis;
- rollback creation;
- revocation impact inventory.

---

## 108. Scalability Tests

Increase:

- tenants;
- active packages;
- activations;
- resolution dimensions;
- provider versions;
- cache entries;
- concurrent requests;
- package size.

Verify horizontal scaling and bounded degradation.

---

## 109. Capacity Breakpoint Tests

Identify the point where:

- database latency rises;
- Redis eviction increases;
- outbox backlog grows;
- object storage saturates;
- provider preload misses deadline;
- resolver threads saturate.

---

## 110. Performance Regression Gate

A release fails when agreed critical-path regression exceeds tolerance without approved exception.

---

# Part XVI — Resilience and Fault Injection

---

## 111. Dependency Failure Matrix

Test failure of:

- PostgreSQL;
- Redis;
- Kafka;
- object storage;
- Identity Platform;
- Tenant Management;
- Audit Service;
- provider registry;
- Runtime Provider;
- secret store;
- domain service.

---

## 112. Redis Failure

Verify:

- authoritative fallback;
- increased latency but correct result;
- bounded database load;
- degraded telemetry;
- recovery and preload;
- no data loss.

---

## 113. PostgreSQL Failure

Verify:

- safe use of valid cached results within policy;
- high-risk fail closed after hard boundary;
- administrative writes fail safely;
- retries bounded;
- readiness reflects failure;
- recovery restores service.

---

## 114. Object Storage Failure

Verify:

- cached verified package may continue within policy;
- new uncached delivery fails;
- package metadata resolution remains separate;
- provider reports correct failure;
- recovery verifies hash.

---

## 115. Kafka Failure

Verify:

- state and outbox commit;
- lifecycle event delayed;
- outbox alert;
- replay after recovery;
- consumers reconcile.

---

## 116. Audit Failure

Verify policy for high-impact commands:

- fail;
- remain pending;
- durable local queue;
- security alert.

---

## 117. Provider Failure

Verify distinction between:

- resolution success;
- provider execution failure;
- provider health;
- provider compatibility;
- certified fallback.

---

## 118. Network Delay and Partial Failure

Inject:

- timeout;
- packet loss;
- slow object storage;
- slow tenant service;
- intermittent Redis;
- partial provider fleet loss.

---

## 119. Process Restart

Verify:

- stateless resolver restart;
- local cache rebuild;
- Temporal workflow continuation;
- outbox continuation;
- provider package cache recovery.

---

# Part XVII — Disaster Recovery Testing

---

## 120. Backup Tests

Verify:

- PostgreSQL backup;
- object-storage backup or replication;
- encryption;
- retention;
- legal hold;
- backup monitoring;
- restore eligibility.

---

## 121. Restore Tests

Restore shall validate:

- package records;
- package bytes;
- manifest hashes;
- package hashes;
- activations;
- approvals;
- provider registry;
- resolution policies;
- revoked state;
- outbox;
- tenant isolation;
- archive references.

---

## 122. Recovery Scenarios

Test:

- database loss;
- object-store loss;
- Redis loss;
- Kafka loss;
- environment rebuild;
- region loss where applicable;
- corrupted backup;
- incomplete restore.

---

## 123. Recovery Resolution Tests

After restore, resolve:

- active tenant package;
- baseline package;
- overlay package;
- historical package;
- rollback package;
- revoked package rejection.

---

## 124. Recovery Point Validation

Compare:

- expected last committed package;
- expected last activation;
- outbox state;
- audit reference;
- object inventory.

---

## 125. Disaster-Recovery Exercise Evidence

Record:

- recovery point;
- recovery time;
- data loss;
- integrity findings;
- tenant-isolation findings;
- unresolved gaps;
- corrective actions.

---

# Part XVIII — Compatibility and Upgrade Testing

---

## 126. Backward Compatibility

Verify new Metadata Runtime versions can read:

- existing package records;
- existing package manifests;
- existing activations;
- existing provider versions;
- existing policy versions;
- pending outbox events;
- cached record versions during rolling deployment.

---

## 127. Forward Compatibility

Where declared, older readers shall safely reject unsupported required content and ignore only approved non-executable extensions.

---

## 128. Rolling Deployment Tests

Test mixed versions for:

- API compatibility;
- cache serialization;
- outbox event version;
- database schema;
- provider compatibility;
- package delivery;
- operation polling.

---

## 129. Provider Upgrade Tests

Verify:

- active package inventory;
- schema compatibility;
- component compatibility;
- canary execution;
- fallback provider;
- provider rollback;
- long-running workflow replay.

---

## 130. Manifest Upgrade Tests

Test:

- old manifest reader;
- new manifest reader;
- unsupported manifest;
- migration tool;
- package re-registration prohibition;
- historical package retrieval.

---

## 131. Resolution Policy Upgrade Tests

Replay representative contexts before and after policy change.

Identify:

- changed result;
- new ambiguity;
- fallback change;
- cache-key impact;
- tenant impact.

---

# Part XIX — End-to-End Scenarios

---

## 132. Standard Publication-to-Execution Scenario

1. Product Studio publishes package.
2. Metadata Runtime registers package.
3. Verification passes.
4. Package is promoted.
5. Activation is created and approved.
6. Resolver returns exact package.
7. Provider retrieves and verifies package.
8. Provider executes.
9. Domain command is accepted.
10. Evidence, events, logs, metrics, and traces correlate.

---

## 133. Scheduled Activation Scenario

1. future activation created;
2. conflict check passes;
3. package preloaded;
4. readiness check passes;
5. cache expires before boundary;
6. resolver changes package at exact time;
7. provider executes new package;
8. monitoring validates launch.

---

## 134. Revocation Scenario

1. active package identified as unsafe;
2. package revoked;
3. dependent activations identified;
4. cache generations updated;
5. providers notified;
6. package delivery blocked;
7. approved fallback or controlled failure;
8. evidence preserved;
9. reconciliation confirms no active use.

---

## 135. Rollback Scenario

1. incident detected;
2. prior package validated;
3. rollback approved;
4. superseding activation created;
5. cache invalidated;
6. provider preloads prior package;
7. exact package resolves;
8. tenant recovers;
9. audit and event evidence completed.

---

## 136. Product Studio Outage Scenario

Verify:

- existing package resolution continues;
- provider package loading continues;
- historical resolution continues;
- new Studio publication unavailable;
- Runtime does not query Studio data.

---

## 137. Cross-Tenant Attack Scenario

Attempt access through:

- API tenant header;
- package ID;
- activation ID;
- cache key;
- delivery reference;
- provider local cache;
- support endpoint.

Every path shall deny or conceal safely.

---

# Part XX — Release Quality Gates

---

## 138. Commit Gate

Every commit requires:

- compilation;
- unit tests;
- aggregate tests;
- schema validation;
- static analysis;
- secret scan;
- formatting and linting.

---

## 139. Pull-Request Gate

Every pull request requires:

- component tests;
- repository tests;
- OpenAPI lint;
- migration tests;
- tenant-isolation tests;
- architecture fitness functions;
- changed-contract review;
- code review.

---

## 140. Integration Gate

Integration promotion requires:

- Product Studio registration contract;
- provider contract tests;
- Kafka tests;
- Redis tests;
- object-storage tests;
- Audit and Tenant Management adapter tests;
- end-to-end publication-to-resolution flow.

---

## 141. Staging Gate

Staging promotion requires:

- security tests;
- performance smoke tests;
- resilience smoke tests;
- scheduled activation test;
- rollback test;
- observability test;
- alert verification;
- migration rehearsal.

---

## 142. Production Gate

Production release requires:

- approved evidence;
- no unresolved critical defects;
- no unresolved high-severity security finding without exception;
- migration approval;
- rollback plan;
- capacity approval;
- dashboard readiness;
- runbook readiness;
- change approval.

---

## 143. Provider Certification Gate

A provider version becomes Active only when:

- contract tests pass;
- package verification passes;
- tenant tests pass;
- side-effect tests pass;
- security review passes;
- performance tests pass;
- resilience tests pass;
- upgrade and rollback tests pass;
- operational owner approves.

---

## 144. Package Activation Gate

Production activation requires:

- package verified;
- package promoted;
- provider compatible;
- tenant entitled;
- no blocking conflict;
- overlay verified;
- rollback package ready where required;
- approval;
- readiness evidence.

---

# Part XXI — Test Automation Architecture

---

## 145. Automation Layers

Automation should include:

- JUnit tests;
- Spring Boot tests;
- Testcontainers;
- OpenAPI linting;
- schema validation;
- contract-test framework;
- security scanning;
- performance tooling;
- fault-injection tooling;
- migration tooling;
- synthetic monitoring.

---

## 146. Testcontainers Baseline

Use Testcontainers for:

- PostgreSQL;
- Redis;
- Kafka;
- object-storage-compatible service where appropriate;
- Temporal Server where workflow integration is tested.

---

## 147. Test Fixture Libraries

Provide reusable builders for:

- packages;
- manifests;
- activations;
- providers;
- compatibility results;
- tenant contexts;
- resolution policies;
- events;
- support sessions.

---

## 148. Deterministic Fixture Generation

Fixture generation shall use:

- fixed seeds;
- controlled clocks;
- versioned schemas;
- stable ordering;
- explicit tenant.

---

## 149. Parallel Test Execution

Parallel tests shall isolate:

- database schema or data;
- tenant;
- package namespace;
- Kafka consumer group;
- Redis namespace;
- object-storage path;
- idempotency keys.

---

## 150. Test Result Publication

Pipelines shall publish:

- test summary;
- failed cases;
- coverage;
- contract compatibility;
- security findings;
- performance comparison;
- migration result;
- artifact links;
- environment and version metadata.

---

# Part XXII — Coverage Strategy

---

## 151. Coverage Categories

Track:

- code coverage;
- branch coverage;
- mutation-testing score for critical policy code;
- API operation coverage;
- error-code coverage;
- lifecycle-transition coverage;
- authorization-matrix coverage;
- tenant-isolation coverage;
- event-schema coverage;
- runbook-exercise coverage.

---

## 152. Critical Logic Coverage

Critical logic includes:

- package integrity;
- activation lifecycle;
- effective dating;
- precedence;
- ambiguity;
- tenant authorization;
- provider compatibility;
- revocation;
- rollback;
- cache validity;
- idempotency;
- outbox.

Coverage expectations for critical logic should be higher than generic utility code.

---

## 153. Mutation Testing

Mutation testing is recommended for:

- precedence comparator;
- effective-date boundary;
- tenant predicates;
- lifecycle transitions;
- fallback logic;
- cache-generation validation.

---

## 154. Coverage Limitations

Coverage percentage alone does not prove correctness.

Scenario diversity, invariant testing, negative tests, and fault injection remain necessary.

---

# Part XXIII — Defect Management

---

## 155. Defect Severity

### Critical

- cross-tenant exposure;
- package integrity bypass;
- revoked package execution;
- unauthorized production activation;
- irreversible data loss;
- widespread resolution failure.

### High

- major tenant outage;
- incorrect package resolution;
- failed rollback;
- provider incompatibility affecting active package;
- historical evidence loss.

### Medium

- non-critical feature failure;
- support explanation defect;
- cache-performance regression;
- partial observability gap.

### Low

- documentation;
- minor usability issue;
- non-production-only defect.

---

## 156. Defect Evidence

A defect should include:

- environment;
- build;
- package;
- activation;
- provider;
- tenant test alias;
- correlation;
- reproduction;
- expected result;
- actual result;
- logs or traces;
- severity rationale.

---

## 157. Flaky Tests

Flaky tests shall be:

- identified automatically;
- assigned an owner;
- quarantined only temporarily;
- excluded from release confidence calculations;
- repaired or removed.

---

## 158. Escape Analysis

Production defects require analysis of:

- missing test;
- inadequate environment;
- incorrect assumption;
- telemetry gap;
- release-gate failure;
- process gap;
- architecture weakness.

---

# Part XXIV — Test Evidence and Audit

---

## 159. Evidence Requirements

Release evidence should include:

- test suite versions;
- application build;
- database schema;
- package fixtures;
- provider versions;
- security scan;
- performance result;
- migration result;
- rollback result;
- restore result where required;
- approvals.

---

## 160. Evidence Immutability

Evidence should be retained in an approved immutable or controlled repository.

---

## 161. Traceability

Requirements and architecture decisions should map to:

- tests;
- results;
- defects;
- release gates.

---

## 162. Regulatory Evidence

Where metadata affects regulated behavior, retain:

- package;
- activation;
- provider;
- policy version;
- test scenario;
- expected result;
- actual result;
- approval.

---

# Part XXV — Architecture Fitness Functions

---

## 163. Mandatory Automated Controls

Automated controls shall verify:

- runtime modules cannot read Product Studio draft stores;
- package content has no update path;
- package hashes are verified;
- every package has one root artifact;
- every production activation references a verified promoted package;
- tenant scope is mandatory;
- ambiguity fails closed;
- resolution policy version is recorded;
- provider compatibility passes;
- cache is not authoritative;
- cache keys include registered dimensions;
- revoked packages do not resolve or deliver;
- provider-local execution blocks revoked packages;
- rollback creates a superseding activation;
- history is append-only;
- lifecycle changes write outbox events;
- support sessions expire and audit;
- secret values are absent;
- OpenAPI matches implementation;
- restore validates integrity and tenant scope.

---

# Part XXVI — Governance

---

## 164. Test Ownership

Named owners are required for:

- package tests;
- activation tests;
- resolution tests;
- provider certification;
- cache tests;
- API tests;
- persistence tests;
- security tests;
- performance tests;
- resilience tests;
- disaster recovery tests;
- release gates;
- test-data catalogue;
- test environments.

---

## 165. Test Strategy Review

The strategy shall be reviewed:

- quarterly;
- after major incident;
- after new artifact type;
- after new provider;
- after new resolution dimension;
- after major infrastructure change;
- after major compliance change.

---

## 166. New Artifact Type Admission

A new artifact type requires:

- golden package;
- package-schema tests;
- activation tests;
- resolution-dimension tests;
- provider contract tests;
- security tests;
- performance profile;
- operations tests;
- owner.

---

## 167. New Provider Admission

A new provider requires:

- registration tests;
- compatibility tests;
- package-load tests;
- tenant-isolation tests;
- side-effect tests;
- health tests;
- observability tests;
- upgrade tests;
- rollback tests;
- certification.

---

## 168. New Resolution Dimension Admission

A new dimension requires:

- normalization tests;
- key tests;
- conflict tests;
- precedence tests;
- cache invalidation tests;
- privacy tests;
- migration tests;
- backward-compatibility tests.

---

## 169. Test Exception

A test exception requires:

- reason;
- risk;
- compensating control;
- owner;
- expiry;
- approval;
- tracking;
- release impact.

---

# Part XXVII — Risks and Trade-Offs

---

## 170. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| TST-001 | Excessive end-to-end tests become unstable | Slow unreliable pipeline | Strong lower-level coverage |
| TST-002 | Unit tests mock infrastructure behavior incorrectly | Production mismatch | Testcontainers and integration tests |
| TST-003 | Tenant isolation is tested only positively | Security defect | Adversarial negative tests |
| TST-004 | Effective dates depend on real clock | Flaky boundary tests | Controllable clock |
| TST-005 | Cache tests ignore missed events | Stale behavior | Generation and reconciliation tests |
| TST-006 | Provider certification tests only happy path | Runtime failure | Negative and side-effect tests |
| TST-007 | Performance environment is unrealistic | False capacity confidence | Production-like workload |
| TST-008 | Restore tests verify process but not integrity | Unsafe recovery | Hash and tenant validation |
| TST-009 | OpenAPI drifts from implementation | Client failure | Conformance and diff gates |
| TST-010 | Test fixtures use production data | Privacy risk | Synthetic data by default |
| TST-011 | Flaky tests are ignored | Weak release confidence | Ownership and repair policy |
| TST-012 | Release gate allows unresolved critical defect | Production incident | Objective severity gate |

---

## 171. Trade-Offs

### 171.1 Test Depth versus Pipeline Speed

Fast feedback is essential.

Critical invariant, tenant, schema, and contract tests run on every change; heavier performance, resilience, and recovery suites run at later gates.

### 171.2 Real Dependencies versus Test Isolation

Real compatible dependencies improve confidence.

Unit tests remain isolated for speed, while Testcontainers covers infrastructure behavior.

### 171.3 Full Resolution Evidence versus Test Volume

Persisting all evidence simplifies diagnosis.

Test environments may retain detailed evidence, while production uses policy-based retention.

### 171.4 Broad Compatibility versus Maintenance Cost

Supporting many old package and provider versions improves continuity.

Compatibility matrices and test fixtures increase maintenance and shall follow explicit support policy.

### 171.5 Automation versus Exploratory Testing

Automation protects regression.

Exploratory testing remains valuable for administrative usability, support workflows, unusual conflict scenarios, and incident procedures.

---

# Part XXVIII — Decisions Confirmed

---

## 172. Test Strategy Decisions

This document confirms:

1. Metadata Runtime uses a layered test strategy.
2. Critical invariants receive the strongest automated coverage.
3. PostgreSQL, Redis, Kafka, and Temporal integrations use real compatible services through Testcontainers where practical.
4. Golden package and activation catalogues are versioned.
5. Effective-date tests use a controllable clock.
6. Deterministic resolution is tested repeatedly and under reordered inputs.
7. Tenant isolation is tested adversarially across APIs, data, caches, objects, events, and providers.
8. Provider versions require certification before activation.
9. Cache correctness is tested independently from cache availability.
10. Revocation, rollback, reconciliation, and historical resolution are first-class test areas.
11. OpenAPI conformance and generated clients are tested continuously.
12. Performance, resilience, and disaster recovery have dedicated environments and gates.
13. Release gates are evidence-based.
14. Flaky tests are treated as defects.
15. Test evidence is retained and traceable to architecture requirements.

---

# Part XXIX — Follow-On Document

---

## 173. Planned Document

The final planned Metadata Runtime document is:

1. `metadata-runtime/13-delivery-roadmap.md`

---

# Part XXX — Review and Approval

---

## 174. Review Questions

1. Are quality objectives complete?
2. Is the test pyramid balanced?
3. Are environments production-like enough?
4. Is test data governed?
5. Are package tests complete?
6. Are activation and effective-date tests sufficient?
7. Is deterministic resolution adequately tested?
8. Are ambiguity and fallback tests complete?
9. Is provider certification enforceable?
10. Are cache invalidation and missed-event tests complete?
11. Are API, persistence, and event tests sufficient?
12. Are security and tenant-isolation tests adversarial enough?
13. Are observability tests included?
14. Are performance and capacity tests realistic?
15. Are resilience and fault-injection tests complete?
16. Are backup and restore tests sufficient?
17. Are compatibility and upgrade tests complete?
18. Are release gates objective?
19. Are evidence and governance sufficient?
20. Is the final document sequence correct?

---

## 175. Approval Criteria

This document may move from `Draft` to `Review` when:

- objectives;
- principles;
- levels;
- environments;
- data;
- package tests;
- activation tests;
- resolution tests;
- provider tests;
- cache tests;
- API tests;
- persistence tests;
- event tests;
- security tests;
- observability tests;
- performance tests;
- resilience tests;
- recovery tests;
- compatibility tests;
- end-to-end scenarios;
- gates;
- automation;
- coverage;
- defects;
- evidence;
- governance;

are accepted.

This document may move from `Review` to `Approved` when:

- Metadata Runtime Quality Architect approves;
- Metadata Runtime Platform Architect approves;
- Security Architect approves;
- Runtime Provider Owners approve;
- Database Engineering Owner approves;
- Operations Architect approves;
- Performance Architect approves;
- Product Studio Quality Owner approves;
- test-environment ownership is assigned;
- provider-certification gate is approved;
- production release gates are approved;
- required testing ADRs are accepted.

---

## 176. References

### 176.1 Repository References

- [`01-metadata-runtime-vision.md`](./01-metadata-runtime-vision.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-package-model.md`](./03-package-model.md)
- [`04-activation-model.md`](./04-activation-model.md)
- [`05-resolution-engine.md`](./05-resolution-engine.md)
- [`06-runtime-provider-contract.md`](./06-runtime-provider-contract.md)
- [`07-cache-architecture.md`](./07-cache-architecture.md)
- [`08-security-model.md`](./08-security-model.md)
- [`09-data-model.md`](./09-data-model.md)
- [`10-api-contracts.md`](./10-api-contracts.md)
- [`11-observability-and-operations.md`](./11-observability-and-operations.md)
- Product Studio and platform documents referenced in Section 2;
- final Metadata Runtime document listed in Section 173.

### 176.2 External References

- JUnit
- Spring Boot Test
- Testcontainers
- OpenAPI Specification
- JSON Schema
- PostgreSQL
- Redis
- Apache Kafka
- Temporal durable-execution principles
- OpenTelemetry
- Resilience4j
- Docker
- Contract-testing patterns
- Property-based testing patterns
- Fault-injection practices
