# ADR-008: Integration Hub External-System Boundary

## Title

Integration Hub as Sole External-System Boundary

## Status

Accepted

## Date

2026-07-29

## Context

Insurance and platform services must integrate with vehicle verification, payments rails, document signing, partner APIs, files, and callbacks. Embedding provider SDKs in domain services creates ACL leakage, credential sprawl, and inconsistent resilience. The Integration Hub pack (`00`–`13`) is the detailed baseline.

## Problem

Where do external provider/partner protocols, credentials, callbacks, routing, and resilience live?

## Decision

**All external provider/partner I/O goes through Integration Hub.** Hub is anti-corruption layer + connector + canonical-operation runtime. Hub **does not own** business outcomes (Policy, Claim, Payment status, Proposal, Party, Billing, Commission, product definitions, business approvals, or domain workflows). Domains apply results via their own commands after Hub returns normalized outcomes / emits integration events. **ACL is required** at Hub boundaries.

## Decision Details

1. Domain services must not embed provider SDKs or call providers directly.
2. Hub owns connector Definition/Version/Instance, mapping execution, routing, resilience, callbacks, files, evidence, and reconciliation **support**.
3. Inbound/callback/file paths never write domain tables (ADR-017).
4. Phase-1 uses simulators; real connectors require certification (ADR-019; DEF-PLT-005).
5. Hub does not depend on Product Studio draft state.
6. API base: `/api/integration-hub/v1`.
7. Runtime may resolve published package refs used by Hub; Hub owns live connector/mapping **execution** registry.
8. Foundation edge API Gateway ≠ Hub Inbound/Callback Gateway.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Per-domain provider adapters | Duplicates credentials/resilience; weak ACL |
| ESB owning business workflows | Hub must not own domain approvals/workflows |
| Studio as live connector runtime | Violates design-time isolation |

## Consequences

**Positive:** Single external boundary; consistent evidence/idempotency; simulator path.  
**Negative:** Extra hop; Hub becomes critical path for externals.  
**Neutral:** Connector marketplace/full SDK certification deferred.

## Affected Packs

- Integration Hub
- Insurance Domain
- Product Studio (design-time only)
- Metadata Runtime (published refs)
- Foundation / Architecture

## Affected Contracts

- Hub OpenAPI + event catalogue (`integration-hub/10`)
- Canonical Integration Operation model (ADR-015)
- Studio→Hub design handoff (ADR-022)
- Insurance integration map alignment (URI-GAP-005)

## Migration or Remediation Notes

Remove any domain-embedded provider clients. Align insurance `12` sketches to Hub `10` before real connectors (URI-API-013). Treat Hub catalogue as more specific SoT until alignment closes.

## Validation Criteria

- [ ] Fitness function: no provider SDK dependencies in domain modules
- [ ] Hub APIs never expose raw domain table writes
- [ ] VerifyVehicle (or equivalent) works via Hub simulator in M1
- [ ] Callbacks authenticated before trust

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-008; §5 Hub decisions
- `integration-hub/00`–`13`
- ADR-015…019
- `architecture-freeze/implementation-assumptions.md` §6
