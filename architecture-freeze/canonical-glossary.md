# Canonical Glossary
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-010  
Owner: Enterprise Platform Architect  
Applies to: Metadata-Driven Enterprise Digital Platform Architecture v1.0  

---

## 1. Purpose

This glossary freezes canonical terminology for Enterprise Platform Architecture v1.0 and Insurance Domain Architecture v1.0.

Rules:

1. Prefer the **canonical term** in all new architecture, OpenAPI, events, ADRs, and code.
2. Legacy or alias names are recorded in [`event-name-map.md`](./event-name-map.md) and must not be reintroduced as competing names.
3. When a word is overloaded, always use the qualified canonical form (for example `MetadataPackage`, not bare “package”).
4. Conflicts with pack text are defects against those packs; this glossary wins for v1.0 freeze hygiene until pack text is revised.

Companions: `event-name-map.md`, `contracts/*`, `architecture-decision-register.md`, `cross-pack-consistency-audit.md`.

---

## 2. Design-Time and Metadata Lifecycle

### Draft

Mutable design-time artifact state owned exclusively by **Product Studio** (Draft Workspace).

- Exists only on the design-time plane.
- May be edited, validated, previewed, and reviewed.
- Must never be executed, resolved, or read by Metadata Runtime, Integration Hub, or domain services for production behavior.
- Publication ends the draft’s candidacy as a runtime input; the draft is not mutated into a package—publication produces a new immutable package.

### Published Package

An immutable, content-addressed unit produced by successful publication.

- Bytes are fixed; hash and dependency closure are locked.
- Stored as object bytes (object store) plus registry metadata (Package Registry).
- Identity is `packageId` (opaque) plus content hashes; semantic version is descriptive, not a mutable pointer.
- Synonym in freeze language: **MetadataPackage** when distinguishing package kinds (see §4).

### Package Registry

Authoritative catalogue of immutable package metadata owned by **Metadata Runtime**.

- Owns registration, integrity verification state, lineage references, environment eligibility metadata, deprecation/suspension/revocation status, and package catalogue queries.
- Does **not** own draft state.
- Product Studio may coordinate publication UX and emit publication requests; it is not a competing System of Record (SoR) for registered packages (ADR direction: Runtime Package Registry SoR).

### Promotion

Governed movement of the **same immutable package bytes** across environment eligibility boundaries (for example DEV → TEST → UAT → PROD).

- Does **not** rebuild, rehash, or rewrite package content.
- Creates or updates eligibility / promotion records; package identity remains unchanged.
- Metadata Runtime owns promotion eligibility (provisional SoR; Studio requests only).
- Canonical event: `PackagePromoted`.

### Activation

Creation of an **effective-dated eligibility record** that makes a registered package selectable by Resolution under an explicit multi-dimensional key (tenant, environment, effective time, artifact type, and related dimensions).

- Does **not** mutate package bytes.
- Distinct from Connector Instance activation and Policy activation (see qualified forms below).
- Studio may request activation; Metadata Runtime Activation owns eligibility state.
- Canonical lifecycle start event: `ActivationStarted`.

**Qualified forms (mandatory when ambiguous):**

| Term | Meaning | Owner |
|---|---|---|
| **MetadataActivation** | Package eligibility for resolution | Metadata Runtime |
| **ConnectorActivation** | Connector Instance becomes live for Hub routing | Integration Hub |
| **PolicyActivation** | Insurance policy/coverage becomes in-force (business) | Policy Administration |

### Resolution

Deterministic selection of an exact activated MetadataPackage (and related provider artifacts) using an **exact multi-dimensional resolution key**.

- Never uses undefined “latest”.
- Never reads drafts.
- Cache is non-authoritative; registry + activation records are authoritative for eligibility.
- Owned by Metadata Runtime Resolution.

---

## 3. Providers and Connectors

### Provider (disambiguation)

Bare “Provider” is forbidden in freeze contracts. Use:

| Canonical term | Meaning | Owner |
|---|---|---|
| **Metadata Runtime Provider** | Pluggable metadata engine that interprets activated package content (Form, Rule/Decision, Workflow metadata engine, etc.) | Metadata Runtime Provider Registry |
| **External Provider** (also **Integration Provider**) | External system, partner, or third-party service reached only through Integration Hub | Integration Hub |

### Metadata Runtime Provider

A versioned metadata engine registered with Metadata Runtime that executes or interprets resolved MetadataPackage content for a declared artifact type.

- Examples (v1.0 direction): Form Provider, Rule/Decision Provider.
- Bound by the Runtime Provider Contract.
- Distinct from Hub connectors and from Hub Mapping Runtime (Hub module, not a Metadata Runtime Provider Registry entry).

### External Provider

Any system outside the platform’s trusted domain boundary that exchanges business or technical messages with the platform.

- All protocol I/O, credentials, callbacks, files, and provider-specific adapters belong to Integration Hub.
- Domains must not embed External Provider SDKs or call External Providers directly.

### Connector Definition

Hub-owned design of a connector capability: operations supported, message shapes, authentication modes (by reference), and configuration schema—without live secrets or environment-specific endpoints as the sole identity.

### Connector Version

Immutable published revision of a Connector Definition, including compatibility metadata and release/deprecation lifecycle.

### Connector Instance

Environment- and tenant-scoped live configuration of a Connector Version used for execution: endpoints, secret references, resilience policy references, and activation state.

- Canonical activation event: `ConnectorInstanceActivated` (not `ConnectorActivated`).

### Mapping Artifact

Design-time or published description of a transformation between canonical Hub models and External Provider models (or between Hub canonical shapes).

- Product Studio may author Mapping Artifacts.
- Integration Hub Mapping Runtime executes versioned mappings; Hub does not approve business domain state.

### Mapping Version

Immutable revision of a Mapping Artifact with locked transformation rules and compatibility declarations.

### Mapping Binding

Hub-owned association that binds a Mapping Version to a Connector Version/Instance (and related operation scope) for runtime use.

- Created/activated in Hub; Studio may request creation by package reference but never supplies credentials.

---

## 4. Package Kind Disambiguation

| Canonical term | Meaning | Owner | Must not confuse with |
|---|---|---|---|
| **MetadataPackage** | Immutable published metadata unit (forms, rules, product metadata, integration design packages, etc.) registered in Package Registry | Metadata Runtime | CoveragePackage, EvidencePackage |
| **CoveragePackage** | Insurance product/coverage definition structure used by Product/Coverage domain semantics | Insurance Product/Coverage context | MetadataPackage |
| **EvidencePackage** | Bundled regulatory or operational evidence set for retention, disclosure, or audit export | Regulatory Evidence (business) and/or Hub Integration Evidence (technical support) — always qualify | MetadataPackage |

When documents say “package” without qualification in cross-pack contracts, read **MetadataPackage** unless the owning context is explicitly Coverage or Evidence.

---

## 5. Integration Runtime

### Integration Operation

Hub-owned canonical unit of work representing a business-meaningful external interaction request (for example VerifyVehicle), including lifecycle, routing, mapping, attempts, evidence links, and outcomes returned to the domain.

- System of Record: Integration Hub (`integration-hub/10`).
- Domains submit operations; Hub never writes domain tables.

### Integration Attempt

A single try within an Integration Operation against a Connector Instance (submit, timeout, fail, succeed).

- Canonical start event: `IntegrationAttemptStarted` (alias `IntegrationAttemptCreated` is legacy).

### Domain Event

A business fact emitted by a domain bounded context about a domain aggregate change (for example `QuoteAccepted`, `PolicyIssued`).

- Produced by the owning domain SoR.
- Consumed by other domains or platform components under explicit contracts.
- Uses the shared event envelope; `payload` carries domain-specific body.

### Integration Event

A fact emitted by Integration Hub about integration lifecycle (operations, attempts, connector/mapping lifecycle, evidence, reconciliation support).

- Does not assert final business ownership of Policy, Claim, Payment, or Billing state.
- Domains apply Hub results via their own commands/events.

### Reconciliation

Governed comparison of Hub Integration Evidence / provider statements against domain financial or claim truth to detect mismatches, unknowns, and exceptions.

- Hub owns reconciliation **support** (runs, items, exceptions tooling).
- Payment/Claim/Billing own business status and corrective domain actions.

### Inbound Gateway

Hub component that receives partner/provider callbacks, webhooks, and inbound protocol traffic, authenticates them, and maps them into Hub operations/evidence—**never** writing domain tables directly.

### Edge API Gateway

Platform edge ingress for trusted client and service traffic (authn coarse checks, routing, TLS termination). Distinct from Inbound Gateway, Callback Gateway, and AI Gateway.

---

## 6. Tenancy, Party, and Identity

### Tenant

Security and data isolation boundary for platform operations.

- Required on protected requests, events, workflows, jobs, and evidence.
- Missing or untrusted tenant context must reject the operation.
- Organization exists **within** a tenant; tenant ≠ organization.

### Organization

Legal or operating business unit modeled inside a Tenant (for example insurer entity, broker firm under a tenancy model).

- Not a substitute for Tenant isolation.
- Broker-as-tenant vs insurer-as-tenant detail remains URI-TECH-008; glossary still requires explicit Tenant on all secured paths.

### Party

Business person or organization known to the insurance domain (customer, insured, claimant, payee, intermediary party record).

- Owned by Party context (master) with snapshots copied into other aggregates.
- **Party ≠ Identity Principal.**

### Identity Principal

Authenticated security subject (human user, service account, partner application principal) owned by the Identity Platform.

- Linked to Party only through explicit governed linkage—never by conflating IDs.
- Appears in tenant context as `actorId` / `servicePrincipalId` / `partnerApplicationId` as applicable.

---

## 7. Audit, Logging, and Evidence

### Business Audit

First-class, queryable record of business-significant actions and state transitions (who/what/when/why/outcome) retained for accountability and regulated inquiry.

- Owned by Audit Service (platform) consuming domain/platform audit emissions.
- **Logs are not audit.**

### Technical Log

Operational diagnostics (application logs, traces, metrics) for reliability and debugging.

- Must not be treated as System of Record for business facts.
- Must not contain secrets or unnecessary sensitive personal data.

### Integration Evidence

Hub-retained proofs of external interaction (request/response digests, provider references, attempt timelines, file receipts) supporting operations, support, and reconciliation.

- Does not replace domain financial or claim truth.
- Distinct from Regulatory **EvidencePackage** unless explicitly packaged for regulatory export.

---

## 8. Billing and Payment

### Billing Obligation

A receivable or billed amount owned by the **Billing** context (invoices, schedules, billed obligations derived from policy/product rules).

- Rating produces premium calculations; Billing owns billed obligations.
- Policy→Billing trigger pattern (event vs command) remains URI-OWN-008; ownership of the obligation record is Billing.

### Payment Allocation

Assignment of received or executed payment amounts against Billing Obligations, claims payables, or other payment targets.

- Owned by the **Payment** context (INS-D-012 / CPA-OWN-09).
- Billing owns receivables/invoices; Collections and Commission are separate.
- Architecture/Foundation language that assigns allocation outside Payment is obsolete relative to this freeze.

---

## 9. Workflow Coordination

### Temporal Domain Workflow

Temporal workflow owned by a domain or insurance modular component to coordinate **domain** multi-step processes.

- Coordinates only; Activities perform I/O via REST (and Hub APIs).
- Must not become business SoR; must not write domain DBs from workflow code except through owning service APIs.
- Must use domain-owned task queues / workflow ID namespaces (URI-OWN-017).

### Temporal Integration Workflow

Temporal workflow owned by Integration Hub to coordinate **connector/outbound/inbound integration** work only.

- Distinct queues/namespaces from Temporal Domain Workflows.
- Must not own Policy/Claim/Payment approvals or domain aggregate transitions.

---

## 10. Platform Components (Canonical Names)

### Metadata Runtime

Platform runtime control plane for MetadataPackage registration, promotion eligibility, activation, resolution, and Metadata Runtime Provider registry.

- **Canonical name:** Metadata Runtime.
- **Deprecated alias:** “Metadata Service” — do not use in new contracts, events, or APIs (TERM-001).

### Product Studio

Design-time authoring, draft workspace, designers, preview/simulation, publication request coordination, and activation/promotion **requests**.

- Does not hold live connector credentials.
- Outage must not stop runtime of already activated packages.

### Integration Hub

Sole external-system boundary for External Providers: connectors, mappings, routing, resilience, callbacks, files, canonical operations, evidence, and reconciliation support.

---

## 11. Term Index (A–Z)

| Canonical term | Section |
|---|---|
| Activation | §2 |
| Billing Obligation | §8 |
| Business Audit | §7 |
| Connector Definition / Version / Instance | §3 |
| CoveragePackage | §4 |
| Domain Event | §5 |
| Draft | §2 |
| Edge API Gateway | §5 |
| EvidencePackage | §4 |
| External Provider | §3 |
| Identity Principal | §6 |
| Inbound Gateway | §5 |
| Integration Attempt | §5 |
| Integration Event | §5 |
| Integration Evidence | §7 |
| Integration Operation | §5 |
| Mapping Artifact / Version / Binding | §3 |
| Metadata Runtime | §10 |
| Metadata Runtime Provider | §3 |
| MetadataPackage | §4 |
| Organization | §6 |
| Package Registry | §2 |
| Party | §6 |
| Payment Allocation | §8 |
| Promotion | §2 |
| Published Package | §2 |
| Reconciliation | §5 |
| Resolution | §2 |
| Technical Log | §7 |
| Temporal Domain Workflow | §9 |
| Temporal Integration Workflow | §9 |
| Tenant | §6 |

---

## 12. Change Control

Incompatible glossary changes require Architecture Council approval and an ADR amendment. Compatible clarifications may revise this document with version bump and freeze summary note.
