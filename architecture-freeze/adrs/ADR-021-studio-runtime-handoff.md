# ADR-021: Studio Runtime Handoff

## Title

Product Studio → Metadata Runtime Package Handoff

## Status

Accepted

## Date

2026-07-29

## Context

Publication must move immutable packages from Studio authoring into Runtime registry/activation without dual SoRs. URI-API-004 flags the registration contract as not yet frozen in OpenAPI form; ownership is set by ADR-020.

## Problem

What is the handoff sequence and authority when Studio publishes metadata?

## Decision

Studio **publishes** immutable package bytes (content-addressed) and **requests registration** with Metadata Runtime. Runtime **Package Registry** accepts/validates metadata and becomes authoritative. Studio may **request** promotion/activation; Runtime owns eligibility decisions and resolution. Handoff never includes drafts as executable inputs.

## Decision Details

1. Bytes land in object store; digest recorded in Runtime registry.
2. Registration fails closed on digest mismatch or invalid manifest (ADR-027).
3. Promotion references the same digest across environments.
4. Activation writes eligibility records only.
5. Events for published/registered/activated must converge on a canonical catalogue (URI-TERM-002) — names may refine without changing ownership.
6. Shared OpenAPI for registration is a Priority-0 deliverable implementing this ADR.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Studio registry is SoT; Runtime caches | Dual catalogue (DUP-002) |
| Runtime pulls drafts from Studio | Plane violation |
| Rebuild package on each environment promote | Violates immutability/promotion |

## Consequences

**Positive:** Clear integration story for Studio/Runtime teams.  
**Negative:** Blocked on OpenAPI freeze for full interoperability tests.  
**Neutral:** Event names may still drift until catalogue ADR completes.

## Affected Packs

- Product Studio
- Metadata Runtime

## Affected Contracts

- Package registration OpenAPI
- Promotion/activation request APIs
- Publication/activation events
- Manifest v1

## Migration or Remediation Notes

Remove Studio endpoints that persist a competing authoritative catalogue. Provide read-through UX via Runtime queries.

## Validation Criteria

- [ ] Publish→register→activate→resolve path demoed with single registry SoT
- [ ] Digest mismatch rejected
- [ ] Draft IDs never accepted by resolution APIs
- [ ] Contract tests exist once OpenAPI lands (URI-API-004)

## References

- ADR-020, ADR-007, ADR-027
- URI-API-004
- Studio `07`/`10`; Runtime `02`/`10`
