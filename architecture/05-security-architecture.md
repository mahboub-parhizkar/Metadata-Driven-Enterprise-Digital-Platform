# Security Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-21  
Author: Enterprise Platform Architecture Team  
Document ID: ARCH-VIEW-005  
Owner: Security Architect  
Review Date: 2026-10-21  

---

## 1. Purpose

This document defines the security architecture of the Metadata-Driven Enterprise Digital Platform.

It translates the foundation security principles into concrete trust boundaries, identity flows, authorization rules, tenant-isolation controls, privileged-access patterns, data-protection requirements, secrets management, secure integration patterns, audit, threat mitigation, incident response, and security-verification practices.

The security architecture applies to:

- customer and staff channels;
- Product Studio;
- platform services;
- Insurance Core;
- future domain services;
- Integration Hub;
- Kafka;
- Temporal;
- PostgreSQL;
- MongoDB where justified;
- Redis;
- object storage;
- AI Gateway;
- low-code artifacts;
- Docker Compose environments;
- observability and support tooling.

Security is a cross-cutting architectural responsibility. It shall not be delegated only to the edge, the identity provider, the API Gateway, infrastructure, or operational procedures. Every service remains responsible for validating the security context of the operation it performs.

---

## 2. Relationship to Other Documents

This document refines:

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)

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

- security architects;
- platform and solution architects;
- backend and frontend engineers;
- identity engineers;
- integration engineers;
- data architects;
- operations and reliability engineers;
- support teams;
- privacy and compliance reviewers;
- QA engineers;
- governance bodies.

---

## 4. Scope

### 4.1 In Scope

- security objectives;
- trust zones;
- identity and authentication;
- service identity;
- authorization;
- tenant isolation;
- privileged access;
- session security;
- API, event, and workflow security;
- metadata and low-code security;
- AI security;
- data protection;
- secrets and keys;
- network, container, and host security;
- audit;
- threat mitigation;
- incident response;
- security verification;
- security operations.

### 4.2 Out of Scope

- detailed identity-provider product configuration;
- exact firewall rules;
- exact certificate-authority procedures;
- full regulatory control mappings;
- complete penetration-test scripts;
- final privacy impact assessments;
- exact production key-management implementation.

---

## 5. Security Objectives

The security architecture shall:

1. Authenticate every protected principal.
2. Authenticate every service.
3. Establish trusted tenant context.
4. Authorize every protected action.
5. Enforce least privilege.
6. Preserve separation of duties.
7. Protect data in transit and at rest.
8. Keep secrets outside code, images, metadata, and logs.
9. Prevent cross-tenant access.
10. Protect design-time and runtime separately.
11. Restrict privileged support access.
12. Provide tamper-evident audit.
13. Isolate external providers.
14. Constrain low-code and AI tools.
15. Support rapid revocation and containment.
16. Produce evidence for security review.
17. Remain practical for Docker Compose deployment.

---

# Part I — Security Principles

## 6. Core Security Principles

| Principle | Statement |
|---|---|
| Zero Implicit Trust | Internal network location does not establish trust |
| Strong Tenant Boundary | Tenant context is authenticated and validated |
| Service-Level Authorization | Every owning service performs final resource authorization |
| Least Privilege | Identities receive only required permissions |
| Separation of Duties | High-impact authoring, approval, publication, and support are separated |
| Secure by Default | New services and artifacts begin with restrictive defaults |
| Explicit Trust Boundary | Every interaction crosses a known security boundary |
| Secrets Are External | Secrets never appear in source, images, metadata, or logs |
| Data Is Minimized | Services receive only information required for the task |
| Audit Is Mandatory | Significant security and business actions are traceable |
| Failure Is Closed | Missing or invalid security context causes rejection |
| Human Accountability | AI and automation do not remove accountable authorization |
| Tenant Isolation Is End-to-End | Isolation applies to APIs, events, workflows, caches, files, and analytics |
| Security Controls Are Testable | Controls are verified through automated and manual evidence |
| Exceptions Are Time-Bound | Security exceptions require owner, expiry, and compensating controls |

---

# Part II — Trust Architecture

## 7. Trust Zones

```mermaid
flowchart TB
    Public["Public and Partner Zone"]
    Edge["Trusted Edge Zone"]
    App["Application Zone"]
    Data["Data Zone"]
    Integration["Integration Zone"]
    Admin["Privileged Administration Zone"]
    Observe["Observability and Security Zone"]
    External["External Provider Zones"]

    Public --> Edge
    Edge --> App
    App --> Data
    App --> Integration
    Integration --> External
    Admin --> Edge
    Admin --> App
    Admin --> Data
    App --> Observe
    Data --> Observe
    Integration --> Observe
```

## 8. Public and Partner Zone

Contains browsers, mobile clients, partner clients, anonymous users, external upload sources, and untrusted internet traffic.

Controls include:

- TLS;
- authentication where required;
- rate limiting;
- request-size controls;
- abuse detection;
- upload validation;
- content-security controls;
- tenant-context establishment.

## 9. Trusted Edge Zone

Contains the reverse proxy, API Gateway, and public frontend runtime where applicable.

Responsibilities include:

- TLS termination or forwarding;
- token validation;
- coarse routing policy;
- rate limiting;
- request normalization;
- correlation;
- denial of malformed requests;
- controlled public exposure.

The edge does not perform final resource authorization.

## 10. Application Zone

Contains platform APIs, domain APIs, workers, Product Studio APIs, Integration Hub services, and AI Gateway.

Every service shall:

- authenticate the caller;
- validate tenant context;
- authorize the requested operation;
- validate input;
- emit security telemetry;
- reject missing or inconsistent security context.

## 11. Data Zone

Contains PostgreSQL, MongoDB where justified, Kafka, Temporal persistence, Redis, object storage, search stores, and analytical read models.

Controls include:

- service-specific credentials;
- network restriction;
- encryption;
- backup protection;
- least privilege;
- restricted administration;
- tenant-isolation enforcement.

## 12. Integration Zone

Contains connector runtime, partner adapters, mapping runtime, external credential references, and controlled egress.

This zone isolates external protocols, provider credentials, provider-specific error models, and external trust assumptions.

## 13. Privileged Administration Zone

Contains protected administration for platform, tenants, services, Kafka, Temporal, databases, secrets, replay, and support tooling.

Access shall require:

- privileged identity;
- multi-factor authentication;
- least privilege;
- time-limited elevation where practical;
- reason;
- approval where required;
- full audit.

---

# Part III — Identity Architecture

## 14. Identity Model

The platform distinguishes:

- Identity User;
- Service Identity;
- Tenant Membership;
- Role;
- Permission;
- Business Person;
- Organization;
- Support Session;
- Delegation.

Identity User is not Business Person. Their relationship is explicit and domain-aware.

## 15. Human Authentication

Human users authenticate through an approved Identity Provider.

Authentication may support:

- enterprise federation;
- tenant federation;
- workforce identity;
- customer identity;
- partner identity;
- multi-factor authentication;
- step-up authentication.

A validated token may provide subject identifier, issuer, audience, authentication strength, and authentication time. The platform then resolves tenant memberships, roles, permissions, business-person linkage, and organization context.

## 16. Service Identity

Every service-to-service request shall use an authenticated service identity.

A service identity shall have:

- unique identifier;
- owner;
- allowed services;
- allowed operations;
- credential or certificate;
- rotation policy;
- audit trail.

Shared generic service credentials are prohibited.

## 17. Acting-on-Behalf-of Context

Where a service acts for a user, the request context may contain service identity, user identity, tenant, delegated operation, correlation, and original authentication strength.

The downstream service authorizes both the calling service and represented user context where required.

## 18. Anonymous Access

Anonymous access may be allowed for selected journeys such as quote initiation, public information, claim-notification start, or invitation acceptance.

Anonymous flows shall use:

- rate limiting;
- anti-automation controls;
- limited data access;
- expiring transaction references;
- step-up authentication before sensitive action;
- audit.

## 19. Session Security

Sessions shall define:

- idle timeout;
- maximum duration;
- token refresh;
- revocation;
- device or channel policy;
- tenant switching;
- reauthentication requirements;
- logout.

Sensitive operations may require recent authentication.

---

# Part IV — Authorization Architecture

## 20. Authorization Model

Authorization combines:

- role-based access;
- attribute-based conditions;
- tenant scope;
- organization scope;
- resource ownership;
- aggregate state;
- separation of duties;
- environment;
- support context;
- data classification.

## 21. Authorization Flow

```mermaid
sequenceDiagram
    autonumber
    participant Caller
    participant Gateway
    participant Service
    participant Identity
    participant Resource as Domain Resource
    participant Audit

    Caller->>Gateway: Authenticated request
    Gateway->>Identity: Validate principal and tenant membership
    Identity-->>Gateway: Trusted context
    Gateway->>Service: Request with trusted context
    Service->>Service: Check permission
    Service->>Resource: Load tenant-scoped resource
    Service->>Service: Check ownership, state, and policy

    alt Authorized
        Service->>Audit: Record significant action
        Service-->>Caller: Result
    else Denied
        Service->>Audit: Record denied high-risk action where required
        Service-->>Caller: Access denied
    end
```

## 22. Permission Model

Permissions should use stable identifiers, for example:

```text
metadata.artifact.read
metadata.artifact.edit
metadata.artifact.publish
metadata.artifact.activate
policy.read
policy.issue
endorsement.request
endorsement.approve
claim.assess
claim.approve-payment
tenant.member.manage
integration.replay.execute
workflow.cancel
ai.usecase.execute
```

## 23. Role Model

Example roles include:

- Product Designer;
- Metadata Reviewer;
- Metadata Publisher;
- Underwriter;
- Claims Handler;
- Claims Approver;
- Billing Operator;
- Tenant Administrator;
- Platform Operator;
- Security Auditor;
- Integration Operator.

Roles shall remain tenant-scoped unless explicitly global.

## 24. Separation of Duties

High-impact flows may require distinct users for authoring, review, approval, publication, activation, payment approval, replay, and privileged support.

A user shall not approve their own high-risk change by default.

## 25. Resource Authorization

Resource authorization shall verify:

- resource tenant;
- resource organization;
- ownership;
- assignment;
- status;
- requested operation;
- legal or contractual restriction;
- support-session scope.

Permission alone is insufficient when resource conditions matter.

---

# Part V — Multi-Tenant Security

## 26. Tenant Context as Security Context

Tenant context shall be established from trusted identity or service configuration.

It shall be propagated through REST, Kafka, Temporal, database access, cache keys, search filters, object references, reports, AI requests, and audit.

## 27. Tenant Isolation Layers

Tenant isolation shall exist at multiple layers:

1. identity and membership;
2. API authorization;
3. service query filtering;
4. persistence constraints;
5. event validation;
6. workflow context;
7. cache keying;
8. search filtering;
9. object-storage namespace;
10. reporting filters;
11. operational access.

## 28. Persistence Isolation

A shared-table model shall include trusted tenant identifiers and enforce:

- non-null tenant;
- tenant-aware unique constraints;
- tenant-aware indexes;
- repository filtering;
- authorization tests.

Higher isolation tiers may use separate schema, separate database, or dedicated deployment.

## 29. Cross-Tenant Operations

Cross-tenant operations are exceptional and require:

- dedicated permission;
- explicit tenant set;
- purpose;
- approval where required;
- restricted output;
- audit;
- no unrestricted query.

## 30. Tenant Switching

A user with multiple memberships may switch tenants only through an authorized tenant-selection flow.

The platform shall validate membership, establish new trusted context, clear tenant-specific client caches, prevent mixed-tenant state, and record the switch where required.

---

# Part VI — API Security

## 31. API Authentication

Protected APIs require:

- valid token or service credential;
- trusted issuer;
- allowed audience;
- valid time;
- required authentication strength;
- valid tenant membership.

## 32. API Authorization

Every operation shall document:

- required permission;
- tenant behavior;
- resource checks;
- acting-on-behalf-of behavior;
- support behavior;
- audit policy.

## 33. API Input Security

REST APIs shall enforce:

- OpenAPI schema;
- size limits;
- type validation;
- enum validation;
- safe pagination;
- filter allowlists;
- file restrictions;
- output encoding;
- path normalization;
- protection against mass assignment.

## 34. Idempotency Security

Idempotency keys shall be scoped to tenant, caller, operation, and time window.

A caller shall not reuse another tenant’s idempotency key to infer or retrieve results.

## 35. Rate Limiting

Rate limits may apply by tenant, user, service identity, endpoint, provider, IP, and cost class.

High-cost operations require stricter limits.

---

# Part VII — Event Security

## 36. Event Security Model

Every Kafka event shall include trusted event ID, tenant ID where applicable, producer identity, event type, schema version, correlation, and classification.

## 37. Producer Authorization

Only approved producers may publish specific event types and topics.

Topic write access shall follow least privilege.

## 38. Consumer Authorization

Consumers shall have access only to required topics and consumer groups.

A consumer shall validate schema, tenant, producer, classification, and supported version.

## 39. Event Data Minimization

Events shall contain only data required by consumers.

Large documents, secrets, credentials, and unnecessary personal data shall not be embedded.

## 40. Replay Security

Replay requires privileged authorization, tenant scope, event range, idempotency confirmation, approval, audit, rate limiting, and completion evidence.

---

# Part VIII — Temporal Security

## 41. Workflow Security Context

Workflow input shall include tenant, authenticated initiator, service identity, business key, permission context where needed, and correlation.

Security context shall not rely on mutable untrusted payloads.

## 42. Activity Authentication

Every Activity that calls a service shall use a service identity and propagate tenant context. Acting-user context is propagated only when required.

## 43. Workflow Administration

Workflow query, signal, cancel, and termination operations shall have separate permissions.

Termination is more privileged than cancellation.

## 44. Sensitive Data in Workflow History

Workflow histories shall not contain secrets, access tokens, full payment credentials, unnecessary personal data, or large documents. References and minimized payloads shall be used.

---

# Part IX — Metadata and Low-Code Security

## 45. Metadata Security Classification

Every artifact type shall define:

- author permissions;
- review permissions;
- publication permissions;
- activation permissions;
- tenant scope;
- data classification;
- runtime permissions;
- audit requirements.

## 46. Draft Security

Drafts may contain sensitive business configuration.

Draft access shall be tenant-scoped, workspace-scoped, role-restricted, audited where high-risk, and excluded from runtime.

## 47. Publication Security

Publication requires a validated artifact, approved author and reviewer roles, dependency lock, content hash, separation of duties where required, and audit.

## 48. Activation Security

Activation is separate from publication.

Production activation requires explicit environment permission, tenant scope, effective date, approved artifact version, audit, and rollback reference.

## 49. Low-Code Component Security

Every component shall declare allowed data, required permission, tenant behavior, side effects, runtime provider, resource limits, and security-review status.

## 50. Restricted Expressions

Expressions shall not access arbitrary network destinations, file systems, databases, secrets, reflection, unrestricted loops, or process-level functions.

---

# Part X — AI Security

## 51. AI Gateway Boundary

All model access passes through AI Gateway.

The Gateway enforces use-case authorization, model and provider allowlists, tenant context, data classification, prompt version, retrieval policy, tool policy, output validation, cost limits, and audit.

## 52. AI Data Protection

AI requests shall minimize personal data, regulated data, documents, internal identifiers, and secrets.

Provider policy shall define retention, training use, region, deletion, and incident notification.

## 53. Prompt Injection

Controls include:

- untrusted-content labeling;
- separation of system policy and retrieved content;
- tool allowlists;
- output validation;
- restricted retrieval;
- refusal of conflicting instructions;
- human review for high-impact actions.

## 54. AI Tool Security

Every AI tool shall have a stable ID, REST contract, required permission, tenant behavior, side-effect classification, idempotency, approval requirement, timeout, and audit.

AI tools shall not provide direct database or unrestricted infrastructure access.

## 55. AI Output Security

AI output is untrusted input.

It shall pass schema validation, content validation, tenant validation, authorization, domain validation, and human review where required.

---

# Part XI — Data Protection

## 56. Data Classification

A classification model should include:

- Public;
- Internal;
- Confidential;
- Restricted.

Restricted data may include secrets, payment credentials, regulated personal data, privileged security data, and private keys.

## 57. Encryption in Transit

Protected traffic shall use TLS for user-to-edge, service-to-service, service-to-database, service-to-Kafka, service-to-Temporal, service-to-provider, and observability export.

## 58. Encryption at Rest

Encryption at rest shall be applied according to data classification, environment, storage technology, regulatory need, and tenant contract.

## 59. Field-Level Protection

Highly sensitive fields may require application-level encryption, tokenization, masking, restricted views, separate storage, or limited retention.

## 60. Data Masking

Sensitive data shall be masked in logs, support tools, lower environments, screenshots, exports, analytics, and AI requests.

## 61. Lower-Environment Data

Production personal data shall not be copied into lower environments without approved masking, minimization, and legal basis. Synthetic data is preferred.

---

# Part XII — Secrets and Key Management

## 62. Secret Categories

- database credentials;
- Kafka credentials;
- Temporal credentials;
- provider API keys;
- signing keys;
- encryption keys;
- private certificates;
- SMTP credentials;
- backup credentials.

## 63. Secret Lifecycle

Every secret shall define owner, purpose, storage, consumers, creation, rotation, expiry, revocation, recovery, and audit.

## 64. Secret Injection

Secrets may be injected through protected mounted files, an approved external secret store, or a controlled host mechanism.

Secrets shall not be committed to repositories or Compose manifests.

## 65. Key Rotation

Rotation procedures shall support overlap, new-key activation, old-key revocation, service reload, rollback, audit, and verification.

---

# Part XIII — Container and Host Security

## 66. Container Security

Containers shall:

- run as non-root;
- use approved base images;
- be vulnerability-scanned;
- use least privilege;
- avoid privileged mode;
- avoid Docker socket access;
- use read-only filesystems where practical;
- expose only required ports;
- avoid embedded secrets.

## 67. Host Security

Docker hosts shall have controlled administration, patching, hardening, firewall rules, time synchronization, disk monitoring, audit, a secure Docker daemon, backup protection, and restricted shell access.

## 68. Image Supply Chain

Release evidence shall include source revision, dependency inventory, image digest, scan result, software bill of materials, provenance, and approval.

---

# Part XIV — Integration Security

## 69. Connector Credentials

Connector credentials shall be referenced rather than embedded, tenant-scoped where required, provider-scoped, least privilege, rotatable, and audited.

## 70. External Endpoint Control

Connectors shall call only registered endpoints.

Arbitrary runtime endpoint entry is prohibited.

## 71. Inbound Partner Security

Inbound partner traffic may require mutual TLS, signed payloads, tokens, IP allowlists, replay protection, timestamp validation, schema validation, and rate limiting.

## 72. Anti-Corruption Validation

External payloads are untrusted.

Mapping and anti-corruption layers shall validate type, size, tenant, business reference, signature, and supported version.

---

# Part XV — Audit Architecture

## 73. Audit Objectives

Audit shall provide evidence of who acted, which service acted, which tenant was affected, what operation occurred, which resource was affected, when it occurred, why it occurred where required, which metadata or model version was used, and whether the action succeeded.

## 74. Audit Events

Significant audit events include:

- login and logout;
- failed high-risk access;
- tenant switch;
- role assignment;
- metadata publication;
- production activation;
- policy issuance;
- endorsement approval;
- claim decision;
- payment approval;
- replay;
- workflow cancellation;
- secret rotation;
- privileged support action;
- high-impact AI tool use.

## 75. Audit Integrity

Audit records shall be append-oriented, access-controlled, tamper-evident, tenant-scoped, retained according to policy, searchable, exportable, and correlated with operational traces.

## 76. Audit Privacy

Audit shall not become an unrestricted archive of sensitive payloads.

Store references, classifications, hashes, and minimized details where possible.

---

# Part XVI — Security Monitoring

## 77. Security Telemetry

Security telemetry should include authentication failures, authorization denials, tenant mismatch, privilege elevation, suspicious API use, rate-limit events, secret-access anomalies, replay operations, AI policy denials, malware-scan findings, container vulnerabilities, and unusual data export.

## 78. Security Alerts

Alerts shall define severity, owner, threshold, response time, runbook, escalation, and evidence retention.

## 79. Detection Correlation

Security investigation should correlate user identity, service identity, tenant, IP or client, trace ID, event ID, workflow ID, resource ID, support session, and deployment version.

---

# Part XVII — Threat Model

## 80. Threat Categories

The architecture shall address:

- identity spoofing;
- token theft;
- privilege escalation;
- cross-tenant access;
- insecure direct-object reference;
- injection;
- malicious upload;
- event forgery and replay;
- workflow manipulation;
- secret leakage;
- provider compromise;
- supply-chain compromise;
- denial of service;
- denial of wallet;
- insider misuse;
- audit tampering;
- AI prompt injection;
- low-code escape.

## 81. Representative Threats

| Threat ID | Threat | Primary Control |
|---|---|---|
| SEC-T01 | User accesses another tenant’s policy | Tenant and resource authorization |
| SEC-T02 | Service token is reused broadly | Scoped service identity and rotation |
| SEC-T03 | Malicious metadata executes code | Restricted schemas and runtime |
| SEC-T04 | Kafka event is forged | Producer authorization and schema validation |
| SEC-T05 | Workflow signal changes another tenant’s process | Tenant-aware workflow authorization |
| SEC-T06 | Connector leaks provider credential | Secret isolation and redaction |
| SEC-T07 | Support user exports unrestricted data | Privileged session and purpose controls |
| SEC-T08 | AI tool performs unauthorized action | Tool permission and domain authorization |
| SEC-T09 | Uploaded file contains malware | Scanning and quarantine |
| SEC-T10 | Image contains vulnerable dependency | Build scanning and remediation policy |
| SEC-T11 | Redis key omits tenant | Tenant-aware cache fitness tests |
| SEC-T12 | Audit record is altered | Tamper-evident audit storage |

## 82. Threat Review Triggers

Threat review is required for a new public endpoint, file upload, tenant isolation tier, privileged role, external provider, AI tool, metadata artifact type, cross-tenant report, data classification, or administration capability.

---

# Part XVIII — Security Incident Response

## 83. Security Incident Categories

- credential compromise;
- cross-tenant exposure;
- unauthorized privileged action;
- malware;
- provider breach;
- secret leakage;
- data exfiltration;
- supply-chain compromise;
- audit tampering;
- AI tool misuse.

## 84. Incident Response Flow

```mermaid
flowchart LR
    Detect["Detect"]
    Triage["Triage"]
    Contain["Contain"]
    Preserve["Preserve Evidence"]
    Assess["Assess Tenants and Data"]
    Remediate["Remediate"]
    Recover["Recover"]
    Notify["Notify Stakeholders"]
    Review["Post-Incident Review"]

    Detect --> Triage --> Contain --> Preserve --> Assess --> Remediate --> Recover --> Notify --> Review
```

## 85. Containment Controls

Containment may include revoking a user, revoking a service credential, disabling a connector or AI use case, suspending a tenant, blocking an endpoint, stopping a worker, isolating a host, rotating a key, disabling metadata activation, or halting replay.

## 86. Security Recovery

Recovery shall verify that unauthorized access is removed, credentials are rotated, data integrity is checked, affected tenants are identified, audit evidence is preserved, services are validated, and corrective controls are tested.

---

# Part XIX — Security Verification

## 87. Automated Security Tests

- authentication tests;
- authorization tests;
- tenant-isolation tests;
- service-identity tests;
- token-validation tests;
- input-validation tests;
- secret scanning;
- dependency scanning;
- image scanning;
- OpenAPI security checks;
- event tenant checks;
- metadata permission checks;
- AI tool-policy tests;
- low-code sandbox tests.

## 88. Manual Security Tests

- threat modeling;
- penetration testing;
- privileged-access review;
- architecture review;
- data-flow review;
- abuse-case testing;
- incident exercise;
- restore-security validation.

## 89. Security Fitness Functions

Automated controls should verify:

- every protected endpoint declares authentication;
- every tenant-scoped API receives trusted tenant context;
- every repository query includes tenant filtering;
- every event includes tenant where required;
- every cache key includes tenant where required;
- no secrets exist in source;
- no service uses shared database credentials;
- no container runs privileged without exception;
- no AI tool lacks permission declaration;
- no high-risk artifact is self-approved by default;
- no production image uses a mutable tag;
- no active security exception is expired.

---

# Part XX — Security Operations

## 90. Access Review

Periodic access review shall cover platform administrators, tenant administrators, publishers, support users, service accounts, connector identities, AI tool identities, database administrators, and backup operators.

## 91. Vulnerability Management

The vulnerability process shall define discovery, severity, owner, remediation target, exception, retest, and closure.

Critical vulnerabilities in exposed components require accelerated action.

## 92. Certificate and Secret Expiry

Expiry monitoring shall cover certificates, service credentials, provider credentials, signing keys, encryption keys, and backup credentials.

## 93. Security Baselines

Security baselines shall exist for Java services, React applications, Docker images, Docker hosts, PostgreSQL, Kafka, Temporal, Redis, object storage, external connectors, and AI Gateway.

---

# Part XXI — Security Risks

## 94. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| SEC-001 | Tenant context trusted from a client header | Cross-tenant breach | Trusted tenant resolution |
| SEC-002 | Gateway treated as sole authorization point | Resource exposure | Service-level authorization |
| SEC-003 | Identity and Business Person merged | Security and domain confusion | Separate models |
| SEC-004 | Shared service credentials | Broad compromise | Unique scoped identities |
| SEC-005 | Secrets stored in metadata | Credential leakage | Secret references only |
| SEC-006 | Workflow history stores sensitive payload | Long-lived exposure | Minimized references |
| SEC-007 | Replay tool misused | Duplicate or unauthorized effects | Privileged governed replay |
| SEC-008 | Support bypasses service APIs | Integrity loss | Support APIs and audit |
| SEC-009 | AI tool has broad permissions | Unauthorized action | Scoped tool registry |
| SEC-010 | Low-code permits arbitrary execution | Platform compromise | Restricted runtime |
| SEC-011 | Security telemetry exposes personal data | Privacy breach | Redaction and access controls |
| SEC-012 | Security exception becomes permanent | Persistent exposure | Expiry and escalation |

---

# Part XXII — Decisions Confirmed

## 95. Security Decisions

This document confirms:

1. Internal network location does not establish trust.
2. Authentication and authorization are separate.
3. Every service performs final resource authorization.
4. Identity User and Business Person remain separate.
5. Every service uses a unique service identity.
6. Tenant context is trusted only after validation.
7. Tenant isolation exists at every runtime layer.
8. Metadata publication and activation are separately authorized.
9. Kafka producers and consumers use least privilege.
10. Temporal administration is privileged and audited.
11. AI access passes through AI Gateway.
12. Low-code runtime is restricted.
13. Secrets remain external.
14. Audit is append-oriented and protected.
15. Security verification is automated where possible.

---

# Part XXIII — Follow-On Documents

## 96. Follow-On Architecture Views

- `06-data-architecture.md`
- `07-integration-architecture.md`
- `08-observability-architecture.md`
- `09-tenancy-architecture.md`
- `10-disaster-recovery-architecture.md`

## 97. Follow-On Security Specifications

- identity platform security model;
- tenant membership and role model;
- permission catalogue;
- service-identity standard;
- API security standard;
- Kafka access-control standard;
- Temporal administration policy;
- secret-management standard;
- privileged-support policy;
- audit-event catalogue;
- data-classification standard;
- threat-model template;
- security incident runbook;
- security test strategy.

---

# Part XXIV — Review and Approval

## 98. Review Questions

1. Are trust zones complete?
2. Is identity separated from business-person data?
3. Are service identities explicit?
4. Is tenant context trustworthy?
5. Is authorization enforced by owning services?
6. Are separation-of-duties controls sufficient?
7. Are APIs, events, and workflows secured?
8. Are metadata and low-code boundaries safe?
9. Is AI tool access constrained?
10. Are data classification and encryption requirements clear?
11. Are secrets externalized?
12. Are container and host controls sufficient?
13. Are integration credentials protected?
14. Is audit sufficient and privacy-aware?
15. Are security alerts actionable?
16. Are representative threats complete?
17. Is incident containment practical?
18. Are security fitness functions enforceable?
19. Is the design practical for Docker Compose?
20. Are unresolved issues recorded as ADRs or risks?

## 99. Approval Criteria

This document may move from `Draft` to `Review` when trust zones, identity, authorization, tenancy, API, event, workflow, metadata, low-code, AI, data protection, secrets, infrastructure controls, audit, monitoring, threat response, and verification controls are accepted.

This document may move from `Review` to `Approved` when:

- Security Architect approves;
- Enterprise Platform Architect approves;
- Identity Owner approves;
- Data Architect approves;
- Integration Architect approves;
- Operations Architect approves;
- Privacy Owner approves where required;
- security ownership is assigned;
- required security ADRs and standards are accepted.

---

## 100. References

### 100.1 Repository References

- [`01-system-context.md`](./01-system-context.md)
- [`02-logical-architecture.md`](./02-logical-architecture.md)
- [`03-runtime-architecture.md`](./03-runtime-architecture.md)
- [`04-deployment-architecture.md`](./04-deployment-architecture.md)
- foundation documents listed in Section 2;
- `06-data-architecture.md`;
- `07-integration-architecture.md`;
- `08-observability-architecture.md`;
- `09-tenancy-architecture.md`;
- `10-disaster-recovery-architecture.md`.

### 100.2 External References

- NIST Cybersecurity Framework concepts
- ISO/IEC 27001 security-management principles
- OWASP application-security guidance
- OWASP guidance for large-language-model applications
- OpenAPI Specification
- Apache Kafka security concepts
- Temporal security concepts
- OpenTelemetry
- Docker security concepts
- PostgreSQL security concepts
