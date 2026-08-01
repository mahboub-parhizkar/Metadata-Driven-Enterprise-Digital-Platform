# Repository Target Structure

Freeze Pack: **1.4.0** · ADR-001 modular monolith · ADR-P-012 technology · separate Studio/Runtime/Hub deployables

## Current repository structure

```text
/
  AGENTS.md
  .cursor/rules, commands
  agent-skills/
  docs/implementation-control/
  architecture/                 # enterprise views (docs)
  architecture-freeze/          # ADRs, contracts, providers
  foundation/                   # principles (docs)
  product-studio/               # architecture pack (docs)
  metadata-runtime/             # architecture pack (docs)
  integration-hub/              # architecture pack (docs)
  insurance-domain/             # architecture pack (docs)
```

No application `src/`, build files, or Compose exist yet.

## Proposed target structure

```text
/
  AGENTS.md
  .cursor/
  agent-skills/
  docs/
    implementation-control/
    implementation/phase-0/
    implementation/adr-031/
  architecture/ … insurance-domain/     # UNCHANGED architecture documentation packs
  architecture-freeze/                  # UNCHANGED freeze

  backend/                              # Java 21 / Spring Boot (Maven multi-module)
    pom.xml                             # parent
    platform-bom/
    platform-shared-contracts/          # error/envelope/tenant/manifest resources + types
    platform-tenant-context/
    platform-outbox/
    platform-observability/
    product-studio-service/             # deployable
    metadata-runtime-service/           # deployable
    metadata-form-provider/             # library used by runtime (or nested module)
    metadata-rule-decision-provider/
    integration-hub-service/            # deployable
    integration-hub-verify-vehicle-simulator/  # simulator connector module (Hub-owned)
    insurance-core/                     # modular monolith deployable (assembly)
    insurance-core-proposal-quote/      # bounded-context module (jar), not separate deployable

  frontend/
    product-studio-ui/                  # React + TS + Mantine

  contracts/
    openapi/                            # module-owned OpenAPI published copies
    events/                             # event schemas / catalogues for build
    schemas/                            # JSON Schema copies of freeze shared contracts

  deploy/
    compose/                            # local spine (created in scaffolding — not this task)

  tests/
    architecture-fitness/               # ArchUnit / dependency rules
    e2e/                                # cross-service tests (later)

  tools/                                # optional scripts (non-secret)
```

## Rationale

1. Keeps **frozen architecture markdown packs** at repo root unchanged (SoT for decisions).
2. Places **executable code** under `backend/` and `frontend/` to avoid colliding with pack folder names (`product-studio/` docs vs `product-studio-service/` code).
3. Honors ADR-001: Proposal/Quote is a **module inside** `insurance-core`, not a microservice.
4. Studio, Runtime, Hub remain **separate deployables**.
5. Simulator lives **inside Hub ownership** (`integration-hub-verify-vehicle-simulator`), never in domain.
6. Shared contracts are buildable artifacts under `contracts/` + `platform-shared-contracts`, sourced from freeze contracts without editing freeze files.

## Module ownership (summary)

| Path | Owner |
|---|---|
| `backend/product-studio-service` | Product Studio |
| `backend/metadata-runtime-service` + providers | Metadata Runtime |
| `backend/integration-hub-service` + simulator | Integration Hub |
| `backend/insurance-core-proposal-quote` | Proposal and Quote |
| `backend/platform-*` | Platform foundations |
| `frontend/product-studio-ui` | Product Studio UI |
| `contracts/*` | Contract owners per file; platform maintains shared schemas |
| `tests/architecture-fitness` | Architecture / Quality |

## Shared-contract location

- Authoritative markdown/schemas: `architecture-freeze/contracts/` (immutable this phase)
- Build copies / codegen inputs: `contracts/schemas/`, `contracts/openapi/`, consumed by `platform-shared-contracts`

## Frontend / backend / integration-test / docs / deploy

As in tree above. Integration tests: `tests/e2e` (+ module `src/test`). Documentation: existing packs + `docs/implementation/*`. Deployment: `deploy/compose`.

## Future extraction boundaries

Any Insurance Core module extraction requires a **new ADR** superseding ADR-001. Hub/Runtime/Studio already deployable separately.

## Migration from current to target

1. Human approve structure.
2. Scaffold empty Maven/React trees (Phase 0 stories) — **not this task**.
3. Sync freeze schemas into `contracts/schemas` via documented copy/generate step (no freeze edits).
4. Update Cursor rule globs when paths exist (planned globs already set).

## Rejected alternatives

| Alternative | Why rejected |
|---|---|
| Put code inside `product-studio/` pack folders | Collides with architecture SoT; risk of editing freeze-adjacent docs |
| Microservices per insurance context day one | Violates ADR-001 |
| Single unstructured monolith for Studio+Hub+Insurance | Violates deployable separation and Hub boundary |
| npm-only backend | Violates ADR-P-012 |
| Implement under `architecture-freeze/` | Forbidden |

## Status

**Proposed — pending human approval.** Directories for `backend/`, `frontend/`, etc. must **not** be created in this planning task.
