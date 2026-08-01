# ADR-009: Tenant Isolation Model

## Title

Tenant Isolation Model

## Status

Accepted

## Date

2026-07-29

## Context

The platform is multi-tenant. Trusted tenant context must flow end to end across Studio, Runtime, Hub, and Insurance. Organization nesting may exist within a tenant. Broker-versus-insurer tenancy detail remains an open refinement (URI-TECH-008) but does not suspend the isolation boundary.

## Problem

What is the mandatory tenant isolation model for Implementation Baseline v1.0?

## Decision

**Tenant is a security boundary end to end.** Every protected operation requires trusted tenant context. Missing or untrusted tenant context **rejects** the operation. Organization is a structure **within** tenant, not a substitute for tenant isolation. Public headers alone are untrusted; gateway may do coarse checks, but the owning service performs final resource authorization.

## Decision Details

1. Tenant context contract is defined in ADR-026 (materialize/freeze shared artifact).
2. Support/break-glass access is privileged, time-limited, reason-coded, and audited.
3. Dedicated per-tenant deployments are deferred (DEF-PLT-010); shared-first with logical isolation.
4. Hub connector instances and evidence are tenant-scoped unless an explicit governed shared-account exception exists (URI-TECH-016).
5. Telemetry must not leak cross-tenant data.
6. Broker-as-tenant vs insurer-as-tenant commercial model is refined under URI-TECH-008 without weakening this ADR.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Organization as top-level security boundary | Insufficient isolation for multi-insurer/broker |
| Header-only trust | Spoofable; insecure |
| Soft “best effort” filtering | Forbidden for protected ops |

## Consequences

**Positive:** Clear reject-closed default; consistent authz posture.  
**Negative:** Multi-broker pilot blocked until URI-TECH-008 detail lands.  
**Neutral:** IdP product choice open (URI-TECH-004); authz remains platform/domain-owned.

## Affected Packs

- All six packs
- Security / tenancy views in Architecture

## Affected Contracts

- Tenant context contract v1 (ADR-026)
- Gateway authentication/propagation rules
- Hub instance tenancy rules

## Migration or Remediation Notes

Any endpoint accepting optional tenant “for convenience” on protected resources must fail closed. Document broker/insurer mapping when URI-TECH-008 closes; amend Decision Details, not the isolation principle.

## Validation Criteria

- [ ] Missing tenant context returns reject (not empty success) on protected APIs
- [ ] Cross-tenant read/write tests fail closed
- [ ] Break-glass paths emit business audit events
- [ ] Hub simulator ops carry tenant context

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-009
- ADR-P-007 Tenant Security Boundary
- ADR-026 Tenant Context Contract v1
- URI-TECH-008
