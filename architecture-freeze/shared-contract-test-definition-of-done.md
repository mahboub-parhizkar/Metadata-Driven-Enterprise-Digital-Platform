# Shared Contract Test Definition of Done
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-018  
Owner: Enterprise Platform Architect  
Applies to: Metadata-Driven Enterprise Digital Platform Architecture v1.0  

---

## 1. Purpose

Defines the **cross-pack contract test Definition of Done (DoD)** that must be satisfied before a handoff path is considered release-ready.

Closes URI-CTL-005 for Architecture v1.0 freeze hygiene. Companion contracts:

- [`canonical-glossary.md`](./canonical-glossary.md)
- [`event-name-map.md`](./event-name-map.md)
- [`contracts/shared-event-envelope-v1.md`](./contracts/shared-event-envelope-v1.md)
- [`contracts/shared-error-contract-v1.md`](./contracts/shared-error-contract-v1.md)
- [`contracts/tenant-context-contract-v1.md`](./contracts/tenant-context-contract-v1.md)
- [`contracts/metadata-manifest-v1.md`](./contracts/metadata-manifest-v1.md)
- [`contracts/studio-runtime-handoff-v1.md`](./contracts/studio-runtime-handoff-v1.md)
- [`contracts/studio-hub-handoff-v1.md`](./contracts/studio-hub-handoff-v1.md)

Tests are expected to use Testcontainers (ADR-013) where infrastructure is involved.

---

## 2. Global DoD Gates (All Paths)

A path is Done only if all of the following pass:

1. **Canonical names** — APIs/events use glossary + event-name map; no new legacy aliases emitted.
2. **Tenant Context** — trusted context required; public headers alone rejected.
3. **Error Contract** — failures return Problem Details with `errorCode` (not competing `code` / `error.code`).
4. **Event Envelope** — Kafka facts use shared envelope with `payload` (not `data`).
5. **Idempotency** — duplicate commands/events do not double-apply.
6. **No secrets** — credentials absent from events, logs, manifests, workflow histories, and Studio→Hub bodies.
7. **Fitness** — draft isolation, immutability, and Hub-no-domain-DB-writes hold for the path under test.

---

## 3. Path DoD Matrices

### 3.1 Studio → Runtime

| # | Criterion | Pass evidence |
|---|---|---|
| SR-1 | Draft never readable by Runtime resolution/registration | Negative test attempting draft id as `artifactReference` fails |
| SR-2 | Publication request creates evidence + candidate bytes | `ArtifactPublicationRequested` + publication request status |
| SR-3 | Registration accepts Manifest v1 with dependency lock | Schema validate + hash verify |
| SR-4 | Duplicate `packageId` with different hash rejected | 409/`PACKAGE_HASH_CONFLICT` (or equivalent `errorCode`) |
| SR-5 | Promotion does not rebuild/rehash | Same `artifactHash` before/after `PackagePromoted` |
| SR-6 | Activation creates eligibility only | Package bytes unchanged; `ActivationStarted` emitted |
| SR-7 | Resolution exact key succeeds; “latest” rejected | Positive resolve + negative latest |
| SR-8 | Studio outage after activation does not block resolve | Runtime-only resolve test |

### 3.2 Studio → Hub

| # | Criterion | Pass evidence |
|---|---|---|
| SH-1 | Design validation does not persist Studio draft as Hub SoR | Hub has no draft workspace dependency |
| SH-2 | Package reference requires exact `packageId`+`artifactHash` | Reject floating refs |
| SH-3 | Mapping Binding create/activate works with Hub policy refs | Binding ACTIVE; resilience via `resiliencePolicyId` only |
| SH-4 | Connector Version compatibility validate returns evidence | Compatibility result + evidence ref |
| SH-5 | Studio requests containing credentials rejected | Contract test with secret fields → 400/`SECRET_NOT_ALLOWED` |
| SH-6 | Inline Studio retry/timeout SoR rejected or ignored per policy | Aligns URI-OWN-015 |
| SH-7 | Activation emits `ConnectorInstanceActivated` (not `ConnectorActivated`) | Event assert |

### 3.3 Runtime → Providers

| # | Criterion | Pass evidence |
|---|---|---|
| RP-1 | Provider receives only activated+resolved package refs | No draft/unpublished |
| RP-2 | Provider compatibility declared in manifest enforced | Incompatible provider → controlled failure `errorCode` |
| RP-3 | Cache miss still resolves correctly | Non-authoritative cache proven |
| RP-4 | Mapping Runtime is **not** registered as Metadata Runtime Provider | Registry negative assertion (URI-OWN-021) |

### 3.4 Domain → Runtime

| # | Criterion | Pass evidence |
|---|---|---|
| DR-1 | Domain resolve uses exact dimensions + tenant | Envelope/tenant on downstream facts if any |
| DR-2 | Missing activation → controlled not-found/unresolvable | Shared error contract |
| DR-3 | Cross-tenant resolve rejected | `TENANT_MISMATCH` |
| DR-4 | Historical resolve (if offered) is explicit and authorized | No silent fallback to current |

### 3.5 Domain → Hub

| # | Criterion | Pass evidence |
|---|---|---|
| DH-1 | Domain submits Integration Operation via Hub API only | No provider SDK in domain module |
| DH-2 | Hub returns/accepts operation; domain does not require `IntegrationOperationAccepted` as Hub emit | Projection mapping tested if UI needs ACCEPTED |
| DH-3 | Unknown outcomes do not auto-finalize Payment/Claim | Domain status unchanged until domain command |
| DH-4 | Tenant + correlation propagated into Hub operation | Operation record fields assert |

### 3.6 Hub → Domain

| # | Criterion | Pass evidence |
|---|---|---|
| HD-1 | Hub emits Integration Events with shared envelope | Schema + `eventType` canonical |
| HD-2 | Hub never writes domain tables | DB fitness / ACL test |
| HD-3 | Domain applies results via domain API/command | Outbox domain event after apply |
| HD-4 | Attempt lifecycle uses `IntegrationAttemptStarted` | Alias Created not required |

### 3.7 Kafka

| # | Criterion | Pass evidence |
|---|---|---|
| KF-1 | Producer uses transactional outbox for aggregate facts | Dual-write atomicity test |
| KF-2 | At-least-once duplicate delivery is idempotent | Replay same `eventId` |
| KF-3 | Envelope requires `tenantId` or approved `platformScope` | Negative reject |
| KF-4 | Alias consumption window documented if enabled | Consumer mapper tests for listed aliases |
| KF-5 | `PolicyIssuanceRequested` produced only by Policy | Proposal producer negative test |

### 3.8 Temporal

| # | Criterion | Pass evidence |
|---|---|---|
| TM-1 | Domain and Hub workflows use distinct task queues/namespaces | Config assert (URI-OWN-017) |
| TM-2 | Activities call REST/Hub; workflow code does not write domain DB | Static/arch unit + integration |
| TM-3 | Tenant + correlation propagated to Activities | Header/context assert |
| TM-4 | Workflow history contains no secrets | Redaction/scan test |

### 3.9 Tenant

| # | Criterion | Pass evidence |
|---|---|---|
| TN-1 | Untrusted public `X-Tenant-Id` alone rejected | Security test |
| TN-2 | Support session requires `supportSessionId` + audit | Support path test |
| TN-3 | Callbacks bind tenant via Hub instance auth, not body alone | Inbound Gateway test |
| TN-4 | File/job batches carry per-item `tenantId` | Batch control-record test |

### 3.10 Error

| # | Criterion | Pass evidence |
|---|---|---|
| ER-1 | `Content-Type: application/problem+json` on error paths | Contract test |
| ER-2 | `errorCode` present; top-level `code` absent | Schema/`not` constraints |
| ER-3 | `retryable` correct for 400 vs 503 classes | Matrix test |
| ER-4 | `fieldErrors` populated on validation failures | Publication/registration samples |

### 3.11 Envelope

| # | Criterion | Pass evidence |
|---|---|---|
| EN-1 | Required envelope fields present | JSON Schema validate |
| EN-2 | `payload` used; `data` rejected in producer tests | Negative producer lint/test |
| EN-3 | Canonical `eventType` from event-name map | Catalogue conformance |
| EN-4 | Classification set; no secrets in payload | Scanner + samples |

### 3.12 Manifest

| # | Criterion | Pass evidence |
|---|---|---|
| MF-1 | Manifest validates against `metadata-manifest-v1.schema.json` | Schema test |
| MF-2 | Dependency entries include exact hashes | Reject floating deps |
| MF-3 | Evidence headers include publicationRequestId + validationReportRef | Registration reject if missing |
| MF-4 | Mutating registered manifest bytes impossible via API | Negative test |
| MF-5 | Promotion path leaves manifest/hash unchanged | Hash equality |

---

## 4. Release Gate Application

| Workstream | Minimum DoD sections before merge/release of that path |
|---|---|
| Studio/Runtime bootstrap | §2, §3.1, §3.9–3.12 |
| Hub simulator slice | §2, §3.2, §3.5–3.8, §3.9–3.11 |
| Motor proposal vertical | §2, §3.1, §3.3, §3.4, §3.7, §3.9–3.12 |
| Real connectors | All sections + Hub certification gates (DEF-PLT-005) |

---

## 5. Evidence Requirements

Each DoD criterion must be traceable to:

1. automated test name/id in the owning pack test strategy, or
2. an explicitly waived Architecture Council exception with expiry.

Manual-only checks are insufficient for §2 Global Gates on CI-protected branches.

---

## 6. Change Control

Adding a handoff path requires extending this DoD in the same change set as the contract. Weakening a criterion requires Architecture Council approval.
