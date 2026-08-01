# ADR-023: Temporal Multi-Owner

## Title

Temporal Multi-Owner — Domain versus Hub Isolation

## Status

Accepted

## Date

2026-07-29

## Context

Both Insurance domain processes and Hub outbound connector orchestration may use Temporal (ADR-005; HUB-D-007). Without queue/namespace/ID ownership rules, workflows collide, ops cannot attribute load, and security reviews blur blast radius (URI-OWN-017 / URI-GAP-008).

## Problem

How are Temporal resources partitioned between domain and Hub?

## Decision

Domain workflows and Hub workflows use **distinct ownership**:

| Dimension | Rule |
|---|---|
| Namespaces (or logical equivalent) | Separate domain vs Hub |
| Task queues | Separate prefixes/ownership; no shared dual-purpose queues |
| Workflow ID prefixes | Distinct prefixes per owner (`domain/…`, `hub/…` or equivalent) |
| What they may orchestrate | Domain: domain processes; Hub: connector/integration work only |

Neither uses Temporal as business SoR. Activities still call REST.

## Decision Details

1. Compose baseline must define separate queues for domain and Hub workers.
2. Hub workflows must not directly apply Policy/Claim/Payment state (ADR-017).
3. Cross-owner signals/commands go through public APIs/events, not by sharing workflow internals.
4. Search attributes/metadata should include tenant and owning system.
5. Secrets never in histories (ADR-018).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Single shared queue for all workers | Noisy neighbor; ownership ambiguity |
| Only domain may use Temporal | Blocks Hub outbound orchestration model |
| Hub workflows mutate domain DB | Violates ADR-005/017 |

## Consequences

**Positive:** Clear ops and security boundaries.  
**Negative:** More workers/config in Compose.  
**Neutral:** Exact namespace product layout may refine with ops ADR.

## Affected Packs

- Integration Hub
- Insurance Domain
- Enterprise Architecture Views
- Deployment baseline

## Affected Contracts

- Queue/namespace naming standard
- Workflow ID prefix standard
- Worker deployment manifests

## Migration or Remediation Notes

Split any existing shared queues before production. Document prefix registry in Hub and Insurance ops guides.

## Validation Criteria

- [ ] Hub worker does not poll domain queues
- [ ] Domain worker does not poll Hub queues
- [ ] Workflow IDs visibly indicate owner
- [ ] Runbooks attribute failures to owner pack

## References

- ADR-005
- URI-OWN-017, URI-GAP-008
- `integration-hub/07`
- HUB-D-007
