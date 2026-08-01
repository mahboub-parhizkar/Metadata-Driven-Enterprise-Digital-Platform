# ADR-019: Hub Simulators Before Real Connectors

## Title

Simulators Before Real Connectors

## Status

Accepted

## Date

2026-07-29

## Context

Real provider connectors require certification, aligned insurance↔Hub catalogues, and payment unknown-outcome gates. Blocking all Hub work on real providers would stall the Motor vertical. Hub roadmap centers Phase-1 on simulators.

## Problem

What external connectivity is allowed in Implementation Baseline Phase 1?

## Decision

**Phase-1 uses simulators** behind Hub interfaces (HUB-D-012). Real connectors require catalogue alignment (URI-GAP-005) and certification (DEF-PLT-005 / URI-CTL-012). Reference path includes **VerifyVehicle** simulator-backed canonical operation for the first vertical.

## Decision Details

1. Simulators implement the same canonical operation contracts as real connectors.
2. Domains must not bypass Hub to call real providers “temporarily.”
3. Shadow/dual-write rollout deferred (DEF-PLT-015).
4. Full certification environment is Phase 4+ (DEF-HUB-001).
5. Hub pack Draft→Approved is non-blocking for simulators (URI-GAP-011).
6. Unrestricted partner generic provider execution APIs remain restricted (DEF-HUB-004).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Real connectors from day one | Certification/catalogue gates unmet |
| Domain-local mocks skipping Hub | Breaks boundary learning and contracts |
| Wait for Hub Approved status | Unnecessarily blocks M1 |

## Consequences

**Positive:** Unblocks Motor Proposal/Quote vertical.  
**Negative:** Simulator fidelity gaps must be managed.  
**Neutral:** Real connector PRs gated explicitly.

## Affected Packs

- Integration Hub
- Insurance Domain
- Product Studio (preview mocks)

## Affected Contracts

- Simulator connector versions/instances
- Canonical ops used in M1 (VerifyVehicle)
- Certification checklist (future)

## Migration or Remediation Notes

When promoting a real connector: certify, align insurance `12` to Hub `10`, keep simulator for CI, and feature-flag instance selection per environment.

## Validation Criteria

- [ ] M1 path runs VerifyVehicle via Hub simulator
- [ ] CI does not require real provider credentials
- [ ] Real connector introduction references certification evidence
- [ ] Domain code calls Hub ops, not provider URLs

## References

- `integration-hub/12`, `13`
- HUB-D-012
- ADR-031 Canonical First Vertical Scope
- DEF-PLT-005, URI-CTL-012
