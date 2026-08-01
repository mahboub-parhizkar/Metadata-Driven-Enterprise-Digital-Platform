# ADR-P-005: Domain vs Platform Ownership

## Title

Domain versus Platform Ownership

## Status

Accepted

## Date

2026-07-29

## Context

Platform teams and domain teams share a repository of packs. Without ownership rules, neutral services accumulate insurance-specific invariants, and domains re-implement platform concerns (connectors, package registry, identity).

## Problem

What do domains own versus what does the platform own?

## Decision

**Domains own aggregates and systems of record** for their business. **Platform owns neutral capabilities**: Product Studio, Metadata Runtime, Integration Hub patterns, identity/tenant/audit platform services, shared contracts, and cross-cutting non-domain infrastructure patterns. Domains must not embed provider SDKs; platform/Hub must not own domain business approvals or aggregates.

## Decision Details

1. Insurance contexts own Policy, Claim, Proposal, Billing, Payment, Party, etc.
2. Hub owns integration mechanics, not business outcomes (ADR-008).
3. Runtime owns package lifecycle execution concerns (ADR-020), not product commercial meaning (Product/Coverage context owns definitions).
4. AI is platform-mediated and non-authoritative (ADR-P-009).
5. Document layers split per ADR-032.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Platform owns all insurance SoR | Destroys domain autonomy and neutrality |
| Domains own Hub/connectors | Credential/ACL sprawl |
| Shared ambiguous ownership | Causes freeze findings (OWN-*) |

## Consequences

**Positive:** Clear RACI for ADRs and URIs.  
**Negative:** Cross-team contracts required at every handoff.  
**Neutral:** Some residual hedges remain TRACKED in insurance vision.

## Affected Packs

- Foundation
- All packs

## Affected Contracts

- Ownership matrix (freeze register §9)
- Context maps

## Migration or Remediation Notes

Resolve dual-claimed items (promotion, allocation language, issuance events) via specific ADRs (020, 029, 030) rather than blurring this principle.

## Validation Criteria

- [ ] Ownership matrix lists a single authoritative owner per concern
- [ ] Hub/Runtime PRs rejected if they mutate domain aggregates directly
- [ ] Domain PRs rejected if they embed provider SDKs

## References

- `foundation/07`
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-005; §9
- ADR-008, ADR-020
