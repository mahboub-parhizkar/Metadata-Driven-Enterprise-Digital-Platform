# Module Dependency and Ownership Matrix

Supplements `docs/implementation-control/module-dependency-matrix.md` with **planned physical paths**. Architecture ownership unchanged.

| Module | May depend on | Must not depend on | Owned persistence | Notes |
|---|---|---|---|---|
| platform-shared-contracts | BOM | Any business module | None | Schema resources only |
| platform-tenant-context | shared-contracts | Business SoR | None (library) | |
| platform-outbox | shared-contracts | Foreign schemas | Convention; tables live in **owning service DB** | |
| product-studio-service | platform-*; Runtime/Hub **clients** | Domain JDBC; provider SDKs; Hub internals | Draft schemas `studio_*` | Design-time |
| metadata-runtime-service | platform-*; providers | Studio Draft DB; domain JDBC; Hub SDKs | `mrt_*` registry/activation | Exact resolve; no `latest` |
| form / rule providers | Runtime SPI | Hub; domain; Drafts | Cache only | Not Hub connectors |
| integration-hub-service | platform-*; simulator | Domain JDBC; Drafts; real SDKs (ADR-031) | `hub_*` ops/attempts/evidence/registry | `/api/integration-hub/v1` |
| verify-vehicle-simulator | Hub SPI | Domain | Simulator fixtures | Simulator only |
| insurance-core-proposal-quote | platform-*; Runtime/Hub **API clients** | Provider SDKs; Hub DB; Studio Drafts; Policy/Billing/Payment/Claims modules | `proposal_*` / `quote_*` | Pre-contract SoR |
| insurance-core | proposal-quote + platform | — | Wiring | Single deployable |

Cross-module DB access: **forbidden**. Enforce via fitness functions (see `architecture-fitness-function-plan.md`).
