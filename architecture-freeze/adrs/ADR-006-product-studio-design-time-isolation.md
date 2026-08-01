# ADR-006: Product Studio Design-Time Isolation

## Title

Product Studio Design-Time Isolation

## Status

Accepted

## Date

2026-07-29

## Context

Product Studio authors forms, rules, decisions, mappings, and related metadata. Runtime and insurance production paths must continue if Studio is down. Drafts must never become production execution inputs.

## Problem

How is Product Studio isolated from production runtime and domain systems of record?

## Decision

Product Studio is **design-time only**. It owns mutable drafts in Draft Workspace. It must not mutate production domain aggregates. **Studio outage must not stop runtime** of already activated packages. Preview/simulation suppresses real side effects and mocks providers.

## Decision Details

1. Draft Workspace is the only mutable authoring SoR for drafts.
2. Publication creates immutable packages (ADR-007); Runtime never reads drafts (ADR-P-004).
3. Studio Shell coordinates designers; it does not define artifact business semantics alone.
4. Preview must not call live payment, policy issuance, or real provider connectors.
5. Studio may author integration **design-time** metadata but must not own live credentials/retry/timeout SoR (ADR-022).
6. Activation is **requested** by Studio; eligibility is owned by Metadata Runtime (ADR-020).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Runtime reads Studio drafts on cache miss | Permanently disallowed; plane violation |
| Studio writes Policy/Claim/Billing tables for “test data” | Corrupts production SoR boundaries |
| Coupled deploy so Studio downtime stops apps | Violates resilience assumption |

## Consequences

**Positive:** Safe authoring; runtime independence; clear promotion path.  
**Negative:** Authors need published packages to validate production-like behavior.  
**Neutral:** Promotion SoR residual tracked (URI-OWN-001); Runtime intended authoritative for package metadata.

## Affected Packs

- Product Studio
- Metadata Runtime
- Integration Hub (design-time handoff)
- Foundation

## Affected Contracts

- Draft APIs (Studio-only)
- Publication / package registration handoff (ADR-021)
- Preview side-effect suppression rules

## Migration or Remediation Notes

Foundation sequences that show Studio saving drafts into “Metadata Service” must be corrected (URI-OWN-010). Dual package catalogues must converge on Runtime registry (URI-OWN-002).

## Validation Criteria

- [ ] Fitness function: Runtime resolution never queries Draft Workspace
- [ ] Studio stop does not break activated package resolution demos
- [ ] Preview tests assert no real Hub connector credentials used
- [ ] No Studio API mutates Policy/Billing/Payment/Claim aggregates

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-006; §6 Studio decisions
- ADR-P-004 Design-Time / Runtime Separation
- ADR-020 Metadata Lifecycle Ownership
- `product-studio/` pack
