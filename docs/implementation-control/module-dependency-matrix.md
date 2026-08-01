# Module Dependency Matrix (ADR-031 planned modules)

Implementation source trees are **not yet present** in this repository. Rows describe **planned deployables/modules** derived from ADR-001, ADR-P-012, and pack ownership — not an invented physical tree that conflicts with architecture.

Planned logical modules:

| Logical module | Deployable shape | Notes |
|---|---|---|
| Product Studio | Separate deployable | Design-time |
| Metadata Runtime | Separate deployable | Package + providers |
| Integration Hub | Separate deployable | External boundary |
| Insurance Core — Proposal/Quote module | Modular monolith module | ADR-001 |
| Shared platform kernel (tenant, error, envelope, outbox libs) | Shared libraries / platform module | No business SoR |

Exact Maven/Gradle/npm paths will be fixed in Phase-0 planning without contradicting this matrix.

---

## Product Studio

| Dimension | Rule |
|---|---|
| May depend on | Shared contracts (OpenAPI clients to Runtime/Hub handoff); Identity/auth client; object-store client for publish bytes as designed |
| Must not depend on | Hub live connector execution SDKs; domain SoR repositories; Runtime Draft APIs (none); Payment/Policy/Claim modules |
| Owned persistence | Draft Workspace schemas only |
| Exposed APIs | Draft/authoring/publication request APIs (Studio catalogue) |
| Consumed APIs | Runtime registration/eligibility query; Hub design-time handoff APIs |
| Published events | Publication coordination facts only if catalogue requires (not domain business events) |
| Consumed events | As needed for UX notifications — not domain SoR |

## Metadata Runtime

| Dimension | Rule |
|---|---|
| May depend on | Shared envelope/error/tenant; object store for package bytes; Form + Rule/Decision provider engines |
| Must not depend on | Studio Draft DB; Hub connector SDKs for business externals; Insurance domain repositories |
| Owned persistence | Package Registry, activation eligibility, resolution metadata, provider registry (runtime engines) |
| Exposed APIs | Register/activate/resolve; provider invoke contracts |
| Consumed APIs | Object store; Studio handoff registration inputs |
| Published events | Package registered/activated facts as catalogued |
| Consumed events | As required for cache invalidation — non-authoritative |

## Integration Hub

| Dimension | Rule |
|---|---|
| May depend on | Shared contracts; secrets-by-reference provider; simulator adapters; Resilience4j; optional Temporal for Hub outbound only |
| Must not depend on | Domain EntityManagers/repositories; Studio Drafts; embedding domain Policy/Proposal write models; real provider SDKs under ADR-031 |
| Owned persistence | Operations, Attempts, evidence, quarantine, connector Definition/Version/Instance, mapping versions |
| Exposed APIs | `/api/integration-hub/v1` canonical ops (VerifyVehicle) |
| Consumed APIs | Domain apply is **not** Hub calling domain DB — domain consumes Hub results via API response and/or integration events |
| Published events | Integration/operation/attempt facts (envelope) — **not** domain Proposal/Policy events |
| Consumed events | Callbacks/inbound as Hub-owned; never direct domain table updates |

## Insurance Core — Proposal/Quote

| Dimension | Rule |
|---|---|
| May depend on | Metadata Runtime resolve/provider APIs; Integration Hub VerifyVehicle API; shared tenant/error/envelope/outbox |
| Must not depend on | Provider SDKs; Hub internal stores; Studio Drafts; Billing/Payment/Policy/Claims module persistence |
| Owned persistence | Proposal, Proposal Version, Quote, related pre-contract tables |
| Exposed APIs | Proposal/Quote commands and queries (OpenAPI) |
| Consumed APIs | Runtime Form/Rule providers; Hub VerifyVehicle |
| Published events | Proposal/Quote domain facts via outbox |
| Consumed events | Hub integration outcomes (apply via domain commands); not Hub writing local tables |

## Shared platform foundations

| Dimension | Rule |
|---|---|
| May depend on | ADR-P-012 stack only |
| Must not depend on | Domain or Hub business modules in ways that invert ownership |
| Owned persistence | Only truly shared non-business utilities (if any) — prefer library-only |
| Exposed APIs | Tenant context propagation utilities; error/envelope helpers |
| Events | None as business owner |

## Hard bans (all modules)

- No cross-module database access.
- No provider SDK outside Integration Hub.
- No Integration Hub write to domain tables.
- No Runtime access to Studio Drafts.
- No production Policy/Billing/Payment/Claims modules activated under ADR-031.
