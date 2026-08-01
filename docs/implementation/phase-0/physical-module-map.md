# Physical Module Map

Planned paths only. **Path Exists Now? = No** for all application modules. Authorized Phase: Phase 0 foundations vs ADR-031 as noted.

| Module Name | Planned Physical Path | Bounded Context | Owner | Purpose | May Depend On | Must Not Depend On | Owned Persistence | Exposed Contracts | Consumed Contracts | Published Events | Consumed Events | Authorized Phase |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| platform-bom | `backend/platform-bom/` | Platform | Platform | Dependency BOM | — | Domain/Hub business | — | — | — | — | — | P0 |
| platform-shared-contracts | `backend/platform-shared-contracts/` | Platform | Platform | Error/Envelope/Tenant/Manifest types + resources | BOM; `contracts/schemas` | Domain repos | — | Shared schemas | Freeze contract copies | — | — | P0 |
| platform-tenant-context | `backend/platform-tenant-context/` | Platform | Platform / Security | Trusted tenant propagation helpers | shared-contracts | Hub connectors; domain SoR | — | Tenant context API helpers | tenant-context-contract-v1 | — | — | P0 |
| platform-outbox | `backend/platform-outbox/` | Platform | Platform | Outbox writer/publisher pattern | shared-contracts; JDBC | Foreign schemas | Outbox table convention (per service DB) | Outbox SPI | Envelope | — | — | P0 |
| platform-observability | `backend/platform-observability/` | Platform | Platform | OTel baseline | BOM | Business modules as owners | — | — | — | — | — | P0 |
| product-studio-service | `backend/product-studio-service/` | Product Studio | Product Studio | Draft Workspace + publish request | platform-*; Runtime/Hub handoff clients | Domain SoR; live provider SDKs; Hub execution internals | Studio draft schemas | Studio APIs; handoff clients | studio-runtime-handoff; studio-hub-handoff | Publication coordination facts (if any) | — | P0 skeleton; ADR-031 drafts |
| product-studio-ui | `frontend/product-studio-ui/` | Product Studio | Product Studio | Design-time UI | Studio APIs | Direct DB; provider SDKs | — | — | Studio OpenAPI | — | — | P0 shell; ADR-031 |
| metadata-runtime-service | `backend/metadata-runtime-service/` | Metadata Runtime | Metadata Runtime | Registry, activation, resolution | platform-*; providers; object-store client | Studio Draft DB; Hub connector SDKs; domain repos | Package registry, activation | Runtime APIs | metadata-manifest; handoff | Package lifecycle facts | — | P0 + ADR-031 |
| metadata-form-provider | `backend/metadata-form-provider/` | Metadata Runtime Provider | Metadata Runtime | Form Runtime Provider | runtime-service APIs/SPI; shared-contracts | Hub connectors; domain SoR; Drafts | Provider-local cache non-authoritative only | Form provider contract | Form packages | — | — | ADR-031 (P0 skeleton ok) |
| metadata-rule-decision-provider | `backend/metadata-rule-decision-provider/` | Metadata Runtime Provider | Metadata Runtime | Rule/Decision Runtime Provider | same pattern | Hub; domain SoR; Drafts | Non-authoritative cache only | Rule/Decision provider contract | Rule packages | — | — | ADR-031 |
| integration-hub-service | `backend/integration-hub-service/` | Integration Hub | Integration Hub | Canonical ops, routing, resilience, evidence | platform-*; simulator module; secrets-by-ref | Domain JDBC; Studio Drafts; real provider SDKs under ADR-031 | Operations, Attempts, evidence, connector registry | `/api/integration-hub/v1` | Hub OpenAPI | Integration facts | Callbacks (Hub) | P0 skeleton; ADR-031 VerifyVehicle |
| integration-hub-verify-vehicle-simulator | `backend/integration-hub-verify-vehicle-simulator/` | Integration Hub | Integration Hub | VerifyVehicle simulator connector | Hub SPI only | Domain modules; production credentials | Simulator state (non-prod) | Simulator admin/test hooks (non-prod) | Canonical VerifyVehicle mapping | — | — | ADR-031 |
| insurance-core | `backend/insurance-core/` | Insurance Core assembly | Insurance Domain | Modular monolith Spring Boot app | proposal-quote module; platform-* | Direct Hub simulator; provider SDKs | App wiring only | Aggregated OpenAPI | — | — | — | P0 assembly |
| insurance-core-proposal-quote | `backend/insurance-core-proposal-quote/` | Proposal and Quote | Proposal and Quote | Pre-contract business SoR | platform-*; Runtime client; Hub client | Provider SDKs; Hub persistence; Studio Drafts; Policy/Billing/Payment/Claims modules | Proposal/Quote schemas | Proposal/Quote OpenAPI | Runtime resolve/provider; Hub VerifyVehicle | Domain facts via outbox | Hub integration facts → apply | ADR-031 (P0 skeleton) |
| architecture-fitness | `tests/architecture-fitness/` | Quality | Quality / Architecture | Fitness functions | All module jars for analysis | — | — | — | — | — | — | P0 |
| e2e-tests | `tests/e2e/` | Quality | Quality | Cross-service evidence | Deployed services | Real providers | — | — | — | — | — | Late P0 / ADR-031 |
| contracts-openapi | `contracts/openapi/` | Cross-cutting | Per-owner | Published OpenAPI | — | — | — | OpenAPI files | — | — | — | P0 |
| contracts-events | `contracts/events/` | Cross-cutting | Per-owner | Event schemas | Envelope schema | — | — | Event schemas | — | — | — | P0 |
| contracts-schemas | `contracts/schemas/` | Platform | Platform | Shared JSON Schema copies | Freeze contracts (copy) | Editing freeze in place | — | Schemas | — | — | — | P0 |
| compose | `deploy/compose/` | Ops | Ops | Local spine | — | Production secrets | — | — | — | — | — | P0 (after approval) |

## Dependency diagram (logical)

```mermaid
flowchart TB
  UI[product-studio-ui] --> STU[product-studio-service]
  STU --> MRT[metadata-runtime-service]
  STU -.->|design handoff| HUB[integration-hub-service]
  FORM[metadata-form-provider] --> MRT
  RULE[metadata-rule-decision-provider] --> MRT
  PQ[insurance-core-proposal-quote] --> MRT
  PQ --> HUB
  SIM[verify-vehicle-simulator] --> HUB
  PQ --> CORE[insurance-core assembly]
  PLAT[platform-*] --> STU
  PLAT --> MRT
  PLAT --> HUB
  PLAT --> PQ
```

Hard bans: no arrows from Hub to Proposal DB; no arrows from Runtime to Studio Draft DB; no provider SDK into PQ/STU/MRT.
