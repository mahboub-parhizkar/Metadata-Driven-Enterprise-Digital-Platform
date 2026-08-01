# ADR-P-002: Logical Layers

## Title

Seven Logical Layers

## Status

Accepted

## Date

2026-07-29

## Context

Enterprise logical architecture defines layered responsibilities from experience channels through data/analytics. Teams need a frozen layer model to place capabilities without duplication (e.g. Hub vs API Gateway naming).

## Problem

What logical layering is baseline for the platform?

## Decision

Adopt the **seven logical layers** as defined in the Enterprise logical architecture (`architecture/02`). Capabilities are placed by layer responsibility; cross-layer shortcuts that bypass ownership (especially Hub and domain SoR) are forbidden.

## Decision Details

1. Layers follow the published logical architecture (experience → application/API → domain → metadata → integration → platform services → data/analytics — exact naming per `architecture/02`).
2. Asymmetric spine still applies: Studio authors → Runtime executes → Domains own SoR → Hub adapts externals.
3. Foundation edge API Gateway ≠ Hub Inbound/Callback Gateway (URI-TERM-011).
4. Analytics layer consumes governed data products only (ADR-P-010).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Collapse to 3-tier only | Loses metadata/integration distinctions critical to this platform |
| Per-team custom layering | Breaks cross-pack consistency |
| Hub as universal middle tier for domain logic | Violates Hub non-ownership |

## Consequences

**Positive:** Shared placement language across packs.  
**Negative:** Requires glossary hygiene for gateway/provider terms.  
**Neutral:** Physical deployment may map multiple layers per process (modular monolith).

## Affected Packs

- Enterprise Architecture Views
- Foundation
- All capability packs

## Affected Contracts

- Logical architecture diagrams
- Capability placement matrix

## Migration or Remediation Notes

When Architecture omits Payment context or mis-places document ownership, fix Architecture to match Insurance and ADR-032 — do not invent a new layer model.

## Validation Criteria

- [ ] New capabilities map to an existing layer in design reviews
- [ ] Hub capabilities not placed as domain SoR
- [ ] Studio remains design-time plane relative to runtime layers

## References

- `architecture/02` logical architecture
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-002
- ADR-P-003 Communication Spine
