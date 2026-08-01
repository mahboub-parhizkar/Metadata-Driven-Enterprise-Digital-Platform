# ADR-015: Hub Canonical Operations

## Title

Integration Hub Canonical Integration Operation Model

## Status

Accepted

## Date

2026-07-29

## Context

External interactions need a uniform lifecycle for requests, retries, evidence, quarantine, and reconciliation support. Ad-hoc per-connector status models diverge (insurance simplified enums vs Hub rich lifecycle).

## Problem

What is the Hub’s unit of integration work?

## Decision

Integration Hub uses a **Canonical Integration Operation** model with **Attempts**, evidence, quarantine, and reconciliation support (HUB-D-001/003). Domains invoke canonical operations (e.g. VerifyVehicle); Hub executes via connectors and returns normalized results / emits integration events. Hub does not own domain business approvals.

## Decision Details

1. Operation + Attempt are Hub SoR for integration mechanics.
2. Mapping Runtime executes versioned mappings; does not approve business state (HUB-D-005).
3. Routing, resilience, and idempotency owned by Hub modules (HUB-D-008).
4. Payment/Claim **business** status remains domain-owned even when Hub holds provider evidence (HUB-D-010).
5. Event naming should canonicalize toward Hub `10` (URI-API-014 tracked).
6. API base `/api/integration-hub/v1` (HUB-D-011).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Domain-specific raw connector calls | No shared lifecycle/evidence |
| Hub auto-updates Policy/Claim | Violates domain ownership |
| Single attempt without operation aggregate | Weak idempotency/recon |

## Consequences

**Positive:** Uniform observability and recon.  
**Negative:** Domains must map Hub outcomes to business commands.  
**Neutral:** Status enum alignment with insurance `12` tracked.

## Affected Packs

- Integration Hub
- Insurance Domain
- Enterprise Architecture Views

## Affected Contracts

- Hub OpenAPI operation/attempt resources
- Integration events catalogue
- Idempotency keys

## Migration or Remediation Notes

Align insurance integration sketches to Hub operation model before real connectors (URI-GAP-005). Prefer Hub `10` as specific SoT.

## Validation Criteria

- [ ] VerifyVehicle (or M1 op) creates Operation/Attempt records
- [ ] Duplicate submissions are idempotent
- [ ] Domain tests apply business state only after Hub outcome handling
- [ ] Evidence stored for recon support

## References

- `integration-hub/03`, `10`
- `architecture-freeze/architecture-decision-register.md` §5 HUB-D-001…003
- ADR-008
