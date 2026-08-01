# ADR-020: Metadata Lifecycle Ownership

## Title

Metadata Lifecycle Ownership — Studio Drafts vs Runtime Lifecycle

## Status

Accepted

## Date

2026-07-29

## Context

Product Studio and Metadata Runtime both expose publication/promotion/registry-like concerns (URI-OWN-001/002, URI-DUP-001/002). Implementers need a single ownership model for drafts versus package lifecycle.

## Problem

Who owns drafts, package registry, promotion eligibility, activation, and resolution?

## Decision

| Concern | Owner |
|---|---|
| Mutable drafts | **Product Studio** (Draft Workspace) |
| Immutable package bytes | Object store |
| Package metadata / registry | **Metadata Runtime Package Registry** |
| Promotion eligibility | **Metadata Runtime** (intended authoritative; closes dual SoR direction) |
| Activation eligibility | **Metadata Runtime Activation** |
| Resolution | **Metadata Runtime** (exact keys) |
| Activation/promotion **requests** | **Studio may request only** — does not become eligibility SoR |

Runtime never reads drafts. Studio coordinates authoring/publication UX but does not compete as package metadata SoR.

## Decision Details

1. Publication creates immutable packages (ADR-007); Studio triggers registration into Runtime registry.
2. Promotion moves same package bytes; does not rebuild (provisional process detail may refine APIs).
3. Activation creates effective-dated eligibility; does not mutate bytes.
4. Caches are non-authoritative; admin plane ≠ resolution plane.
5. Runtime Provider Registry (Form/Rule/Decision engines) ≠ Hub Connector Registry.
6. Residual API duplication must be removed: Studio queries Runtime rather than hosting a second catalogue.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Studio owns package registry | Dual catalogue; runtime coupling to authoring |
| Runtime owns drafts | Violates design-time isolation |
| Split registry by environment in Studio | Recreates DUP-002 |

## Consequences

**Positive:** Clears OWN-001/002 direction for implementation.  
**Negative:** Studio UIs must be remoted to Runtime APIs.  
**Neutral:** Exact OpenAPI for registration still Priority-0 (URI-API-004); this ADR sets ownership.

## Affected Packs

- Product Studio
- Metadata Runtime
- Foundation (sequence diagrams)

## Affected Contracts

- Package registration OpenAPI (ADR-021)
- Promotion eligibility APIs
- Activation + resolution APIs
- Manifest v1 (ADR-027)

## Migration or Remediation Notes

Deprecate Studio-side competing package catalogues/promotion SoR writes. Fix Foundation draft-save sequences (URI-OWN-010). Until APIs freeze, treat Runtime registry as write SoT.

## Validation Criteria

- [ ] Only Runtime persists authoritative package metadata
- [ ] Studio draft DB never queried by resolution
- [ ] Activation request from Studio cannot bypass Runtime eligibility checks
- [ ] Dual-write registry tests fail in CI once enforced

## References

- Decision register §7, §9 ownership matrix
- URI-OWN-001, URI-OWN-002
- ADR-006, ADR-007, ADR-021
- STU-D-006; MRT-D-001…003
