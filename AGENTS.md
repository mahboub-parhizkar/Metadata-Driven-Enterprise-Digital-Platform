# AGENTS.md — Repository Constitution

Cursor Implementation Control Pack v1.0  
Binding for human developers and Cursor agents.

## Architecture identity

```text
Architecture: Enterprise Platform Architecture v1.0
Domain Architecture: Insurance Domain Architecture v1.0
Freeze Date: 2026-08-01
Freeze Pack Revision: 1.4.0
Status: Accepted with Controlled Revision Expectation
```

Formal acceptance evidence: `architecture-freeze/architecture-approval-checklist.md`,  
`architecture-freeze/architecture-freeze-summary.md`,  
`architecture-freeze/final-architecture-freeze-report.md`.

> Note: Freeze Pack 1.3.0 was the Final Freeze Candidate (2026-07-29).  
> Binding accepted revision is **1.4.0** (2026-08-01).

## Authorized implementation scope

Implementation is authorized **only** for:

```text
ADR-031 First Vertical and its required foundations
```

That is: Motor Proposal/Quote + Product Studio foundations required for the vertical +  
Metadata Runtime foundations required for the vertical + Form Runtime Provider +  
Rule/Decision Runtime Provider + Integration Hub foundations required for the vertical +  
VerifyVehicle canonical Integration Operation + VerifyVehicle Provider Simulator +  
shared platform foundations required for ADR-031.

Authorizing ADR:  
`architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md`

Detail: `docs/implementation-control/implementation-authorization.md`,  
`docs/implementation-control/authorized-scope-matrix.md`.  
Planning packs (no-code): `docs/implementation/phase-0/`, `docs/implementation/adr-031/`.  
Phase 0 scaffolding authorization: `docs/implementation/phase-0/phase-0-planning-authorization.md`  
Migration tool: Flyway — `architecture-freeze/adrs/ADR-034-flyway-migration-tool.md`

## Prohibited / gated implementation scope

Do **not** implement production Policy issuance, Billing, Payment, Collections,  
Commission, Claims, real external provider connectors, real payment/identity/vehicle/  
signature/notification providers, regulatory/accounting production integrations, or  
legacy migration cutovers — unless a later ADR and explicit implementation  
authorization permit them.

See: `docs/implementation-control/authorized-scope-matrix.md`,  
`architecture-freeze/deferred-capabilities.md`.

## Required sources (read before implementation)

| Concern | Path |
|---|---|
| Authorization ADR | `architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md` |
| Freeze summary | `architecture-freeze/architecture-freeze-summary.md` |
| Final freeze report | `architecture-freeze/final-architecture-freeze-report.md` |
| Consistency audit | `architecture-freeze/final-cross-pack-consistency-audit.md` |
| Traceability | `architecture-freeze/remediation-traceability-matrix.md` |
| Glossary | `architecture-freeze/canonical-glossary.md` |
| Event names | `architecture-freeze/event-name-map.md` |
| Contract DoD | `architecture-freeze/shared-contract-test-definition-of-done.md` |
| Shared contracts | `architecture-freeze/contracts/` |
| ADRs | `architecture-freeze/adrs/` |
| Form / Rule providers | `architecture-freeze/providers/` |
| Packs | `foundation/`, `architecture/`, `product-studio/`, `metadata-runtime/`, `integration-hub/`, `insurance-domain/` |
| Control pack | `docs/implementation-control/` |

**Precedence** (when sources disagree): accepted ADRs → frozen shared contracts →  
final architecture-freeze report → final cross-pack consistency audit → detailed  
bounded-context pack → high-level architecture views → implementation-control docs.

## Ownership principles

- Product Studio owns Draft authoring (design-time only).
- Metadata Runtime owns immutable package lifecycle and exact resolution.
- Integration Hub owns external provider execution (simulators under ADR-031).
- Insurance domains own business state (Proposal/Quote owns pre-contract state).
- Temporal coordinates and does not own business state.
- PostgreSQL is authoritative; Redis is non-authoritative.
- Kafka carries facts through transactional outbox.
- No cross-service / cross-module database access.
- No provider SDK outside Integration Hub.
- No Integration Hub write to domain tables.
- Runtime never reads Studio Drafts; Studio does not own live connector retry/credentials.

Rules: `.cursor/rules/03-bounded-context-ownership.mdc` and related path rules.

## Agent behavior

Every agent must:

1. Identify the ADR authorizing the task.
2. Identify affected modules / bounded contexts.
3. Identify affected contracts (OpenAPI, events, schemas).
4. Identify tenant and security impact.
5. Identify required tests.
6. Verify the task is in authorized scope.
7. Produce a plan before modifying code.
8. Stop when architecture is ambiguous.
9. Never silently expand scope.

Operational sequence: `docs/implementation-control/README.md`.  
Skills: `agent-skills/`. Commands: `.cursor/commands/`.

## Stop conditions

Agents **must stop** (do not guess) when:

- no ADR authorizes the work;
- the work touches gated production areas;
- two frozen sources conflict;
- a new bounded context is required;
- a provider-specific type would leak outside Integration Hub;
- cross-module database access would be introduced;
- an event or API contract would be changed incompatibly;
- a new technology would be introduced outside ADR-P-012;
- architecture files would need modification during implementation;
- a real connector would be created under ADR-031.

Escalation: `docs/implementation-control/stop-and-escalation-policy.md`,  
`.cursor/rules/15-stop-and-escalation-conditions.mdc`.

## Architecture change

Implementation agents must not modify frozen architecture. Propose an ADR only  
via `/propose-architecture-change` and stop. See ADR-014 and  
`.cursor/rules/14-architecture-change-control.mdc`.
