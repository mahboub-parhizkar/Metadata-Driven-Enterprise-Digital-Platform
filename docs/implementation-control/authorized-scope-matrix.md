# Authorized Scope Matrix

Statuses: **AUTHORIZED** | **REQUIRED_FOUNDATION** | **DESIGN_REFERENCE_ONLY** | **CONDITIONALLY_GATED** | **PROHIBITED** | **DEFERRED**

| Capability | Status | Reason | ADR / DEF | Next authorization trigger |
|---|---|---|---|---|
| Motor Proposal / Quote journeys | AUTHORIZED | Canonical first vertical | ADR-031 | — |
| Form Runtime Provider | AUTHORIZED | M1 metadata providers | ADR-031; form-provider-architecture | — |
| Rule / Decision Runtime Provider | AUTHORIZED | M1 metadata providers | ADR-031; rule-decision-provider-architecture | — |
| VerifyVehicle canonical operation | AUTHORIZED | Hub op for vertical | ADR-015, ADR-031 | — |
| VerifyVehicle **simulator** connector | AUTHORIZED | Simulators before real | ADR-019, ADR-031 | — |
| Studio Draft authoring for Form/Rule | AUTHORIZED | Design-time path | ADR-006, ADR-031 | — |
| Studio publish → Runtime register | AUTHORIZED | Required for vertical | ADR-021, ADR-020 | — |
| Runtime activate + exact resolve | AUTHORIZED | Required for vertical | ADR-007, ADR-020 | — |
| Hub Operation/Attempt/evidence for VerifyVehicle | AUTHORIZED | Hub mechanics | ADR-015–017 | — |
| Tenant Context contract implementation | REQUIRED_FOUNDATION | Security boundary | ADR-009, ADR-026 | — |
| Shared Error Contract | REQUIRED_FOUNDATION | API standard | ADR-025 | — |
| Shared Event Envelope + outbox + Kafka | REQUIRED_FOUNDATION | Communication spine | ADR-004, ADR-024 | — |
| Metadata Manifest v1 | REQUIRED_FOUNDATION | Package integrity | ADR-027 | — |
| PostgreSQL module-owned schemas | REQUIRED_FOUNDATION | Persistence baseline | ADR-002, ADR-P-006 | — |
| OpenAPI / Swagger | REQUIRED_FOUNDATION | API standard | ADR-003 | — |
| Temporal (only if path requires) | REQUIRED_FOUNDATION | Coordination only | ADR-005, ADR-023 | Justify per story |
| Testcontainers + fitness functions | REQUIRED_FOUNDATION | Quality | ADR-013 | — |
| Observability baseline (OTel) | REQUIRED_FOUNDATION | Ops | ADR-P-012 | — |
| Security baseline (no raw secrets) | REQUIRED_FOUNDATION | Security | ADR-018, ADR-009 | — |
| Docker Compose local env | REQUIRED_FOUNDATION | Deploy baseline | ADR-P-011 | — |
| CI quality gates | REQUIRED_FOUNDATION | Delivery | ADR-014 + control pack | — |
| Modular monolith Insurance Core shell | REQUIRED_FOUNDATION | Starting model for Proposal module | ADR-001 | Extraction needs new ADR |
| Policy Administration (full pack) | DESIGN_REFERENCE_ONLY | Read for future alignment | insurance-domain/06 | Production path gated |
| Billing / Payment / Claims architectures | DESIGN_REFERENCE_ONLY | Read only | insurance-domain/08–09 | Gated |
| Production Policy issuance | CONDITIONALLY_GATED | Not in M1 | ADR-030, ADR-031 out of scope | Explicit ADR + auth |
| Production Billing | CONDITIONALLY_GATED | Not in M1 | ADR-028, ADR-031 | Explicit ADR + auth |
| Production Payment / allocation | CONDITIONALLY_GATED | Not in M1 | ADR-011, ADR-029 | Explicit ADR + auth |
| Production Collections / Commission | CONDITIONALLY_GATED | Not in M1 | ADR-031 | Explicit ADR + auth |
| Production Claims | CONDITIONALLY_GATED | Not in M1 | ADR-031 | Explicit ADR + auth |
| Real vehicle-verification provider | CONDITIONALLY_GATED / PROHIBITED under ADR-031 | Certification required | ADR-019; URI-CTL-012 | Cert + ADR authorization |
| Real payment / identity / signature / notification providers | CONDITIONALLY_GATED | Not in M1 | ADR-019 | Cert + ADR |
| Production regulatory / accounting integrations | CONDITIONALLY_GATED | Not in M1 | ADR-031 | Explicit ADR |
| Legacy provider migration cutover | CONDITIONALLY_GATED | Deferred rollout | DEF-PLT-015 | After certification |
| Broad claims-service provider networks | DEFERRED / GATED | Pack deferred | DEF-HUB-002 | URI-GAP-012 + Claims phase |
| Other Runtime Providers beyond Form+Rule/Decision | DEFERRED | Gap remainder | DEF-PLT-006 | Per-artifact ADR/authorization |
| Reinsurance / non-motor lines | DEFERRED | Motor first | DEF-INS-001/009 | Product-line ADR |
| Kubernetes | DEFERRED | Compose baseline | DEF-PLT-001 | Scale/ops ADR |
| RabbitMQ primary bus | DEFERRED | Kafka primary | DEF-PLT-002 | Explicit ADR |
| MongoDB default store | DEFERRED | PostgreSQL default | DEF-PLT-003 | Per-service ADR |
| Implementing real connector claiming ADR-031 done | PROHIBITED | Violates ADR-019/031 | ADR-019 | — |
| Hub writes domain tables | PROHIBITED | Permanently disallowed | ADR-017 | — |
| Runtime reads Drafts / `latest` resolution | PROHIBITED | Permanently disallowed | ADR-007 | — |
| Provider SDK outside Hub | PROHIBITED | Boundary | ADR-008 | — |
| Silent freeze / ADR edits in feature work | PROHIBITED | Governance | ADR-014 | ADR proposal flow only |

## Classification rule for agents

If a capability is not listed and not clearly implied by ADR-031 → **UNKNOWN** → **STOP**.
