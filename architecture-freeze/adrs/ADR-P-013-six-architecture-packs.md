# ADR-P-013: Six Architecture Packs

## Title

Six Architecture Packs Constitute the Baseline

## Status

Accepted

## Date

2026-07-29

## Context

The repository historically risked missing Integration Hub as a first-class pack. Freeze revision 1.1+ closes that gap. Implementers need a definitive pack list for ownership and reviews.

## Problem

Which architecture packs form the Implementation Baseline?

## Decision

Exactly **six** architecture packs:

1. **Foundation** — `foundation/`
2. **Enterprise Architecture Views** — `architecture/`
3. **Product Studio** — `product-studio/`
4. **Metadata Runtime** — `metadata-runtime/`
5. **Integration Hub** — `integration-hub/`
6. **Insurance Domain** — `insurance-domain/`

Supporting freeze artifacts live in `architecture-freeze/` (registers, ADRs, assumptions). They are governance overlays, not a seventh capability pack.

## Decision Details

1. Hub pack `00`–`13` is detailed baseline (Draft→Approved still tracked URI-GAP-011).
2. Cross-pack consistency audit is required companion evidence.
3. New major capability areas need either placement into an existing pack or a governed pack addition (baseline bump).
4. Canonical naming: **Metadata Runtime** (not Metadata Service) — ADR-033.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Five packs excluding Hub | Closed as incorrect (URI-GAP-001) |
| Merge Studio+Runtime | Blurs design-time/runtime planes |
| Treat freeze folder as capability pack | Confuses governance vs product architecture |

## Consequences

**Positive:** Complete coverage of asymmetric spine.  
**Negative:** More cross-pack contract work.  
**Neutral:** Hub formal approval still open; simulators unblocked.

## Affected Packs

- All six packs
- `architecture-freeze/`

## Affected Contracts

- Pack README/index conventions
- Cross-pack audit checklist

## Migration or Remediation Notes

Update stale audits that claim Hub missing. Link ADRs from the decision register.

## Validation Criteria

- [ ] Freeze summary lists six packs
- [ ] Reviews require Hub consideration for any external I/O design
- [ ] No “Metadata Service” pack name in new docs (ADR-033)

## References

- `integration-hub/00` §2
- `architecture-freeze/architecture-freeze-summary.md` §2
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-013
