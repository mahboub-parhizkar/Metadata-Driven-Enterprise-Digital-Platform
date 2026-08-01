# Implementation Authorization

| Field | Value |
|---|---|
| Binding Date | **2026-08-01** |
| Authorized ADR | **ADR-031** — `architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md` |
| Architecture Baseline | Enterprise Platform Architecture v1.0 / Insurance Domain Architecture v1.0 |
| Freeze Pack Revision | **1.4.0** (Accepted with Controlled Revision Expectation) |
| Supporting ADRs (mandatory for path) | ADR-019 (simulators), ADR-008/015–018 (Hub), ADR-006/007/020 (Studio/Runtime), ADR-001–005, ADR-009, ADR-013, ADR-014, ADR-021–027, ADR-P-011/012 as applicable |

> Freeze Pack **1.3.0** was Final Freeze Candidate (2026-07-29). Binding accepted revision is **1.4.0**.

## Statement

```text
Implementation is AUTHORIZED for the ADR-031 first vertical and required
platform foundations only. Production Policy/Billing/Payment/Claims and
real connectors remain conditionally gated.
```

Evidence: `architecture-freeze/architecture-freeze-summary.md` §5,  
`architecture-freeze/final-architecture-freeze-report.md` §1,  
`architecture-freeze/implementation-assumptions.md` §1.

## AUTHORIZED capabilities

| Capability | Notes |
|---|---|
| Motor product line Proposal / Quote journeys | Insurance Proposal and Quote context |
| Form Runtime Provider | `architecture-freeze/providers/form-provider-architecture.md` |
| Rule / Decision Runtime Provider | `architecture-freeze/providers/rule-decision-provider-architecture.md` |
| VerifyVehicle Canonical Integration Operation | Via Hub |
| VerifyVehicle Provider Simulator | ADR-019; no real connector |
| Product Studio foundations for Form/Rule author→publish | Design-time only |
| Metadata Runtime foundations for register/activate/resolve | Exact keys; no `latest` |
| Integration Hub foundations for simulator path | Operation/Attempt/evidence |

## REQUIRED_FOUNDATION (only as needed for ADR-031)

Tenant Context; shared Error Contract; shared Event Envelope; Metadata Manifest; PostgreSQL module ownership; transactional outbox; Kafka publication; OpenAPI/Swagger; basic Temporal coordination where explicitly required; Testcontainers; observability baseline; security baseline; architecture fitness functions; local Docker Compose; CI quality gates.

## DESIGN_REFERENCE_ONLY

Full Policy Administration, Billing, Payment, Claims, Commission, Collections packs and catalogues may be **read** for alignment, but must not be implemented as production paths under this authorization.

## CONDITIONALLY_GATED

Production Policy issuance; production Billing/Payment/Collections/Commission/Claims; production regulatory/accounting integrations; real external provider connectors; certification-gated Hub connectors; broad claims-service networks; production legacy migration cutovers.

Trigger: new accepted ADR + explicit implementation authorization + certification where required (URI-CTL-012 / ADR-019).

## PROHIBITED (under this control pack)

- Implementing real providers while claiming ADR-031 compliance
- Hub writes to domain tables
- Runtime reading Studio Drafts
- Undefined `latest` metadata resolution
- Silent architecture freeze edits
- Production credentials in ADR-031 CI/demo path

## DEFERRED

See `architecture-freeze/deferred-capabilities.md` (DEF-INS-*, DEF-PLT-*, DEF-HUB-*, DEF-MRT-*).

## Optional countersignatures

Individual role countersignatures may be added later. They are **not** required for this control pack and must not be invented here.
