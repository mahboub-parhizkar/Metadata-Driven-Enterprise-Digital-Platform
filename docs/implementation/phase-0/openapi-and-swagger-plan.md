# OpenAPI and Swagger Plan

## Ownership

| Spec area | Owner path |
|---|---|
| Shared error components | platform-shared-contracts + `contracts/schemas` |
| Studio APIs | product-studio-service → `contracts/openapi/product-studio/` |
| Runtime APIs | metadata-runtime-service → `contracts/openapi/metadata-runtime/` |
| Hub APIs | integration-hub-service → `contracts/openapi/integration-hub/` |
| Proposal/Quote APIs | insurance-core-proposal-quote → `contracts/openapi/proposal-quote/` |

## Contract-first sequence

1. Write/update OpenAPI
2. Review (`/review-openapi-contract`)
3. Generate/validate clients as needed
4. Implement controllers to match — **never controller-first**

## Generated-client strategy

Optional OpenAPI Generator for TS UI and internal Java clients; version pinned in BOM. Prefer published specs in `contracts/openapi`.

## Versioning / security / errors

- URL version prefixes (e.g. `/api/.../v1`)
- Shared Error Contract components (ADR-025)
- Security schemes: bearer/JWT placeholder until IdP product ADR; tenant context as trusted server-side claim — not spoofable header alone (ADR-009)
- Pagination on collections

## Documentation grouping / UI access

Swagger UI per deployable in local profiles; Studio UI consumes published Studio + Runtime specs.

## Validation / compatibility

Spectral/OpenAPI Validator in CI; breaking change = ADR. First contracts to publish in Phase 0: empty skeletons with error component refs; ADR-031 fills VerifyVehicle + Proposal commands later.

## First ADR-031 APIs to design (not implement in P0)

See `docs/implementation/adr-031/adr-031-api-plan.md`.
