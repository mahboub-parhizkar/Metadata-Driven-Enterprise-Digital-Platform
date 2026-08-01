# ADR-P-007: Tenant Security Boundary

## Title

Tenant as Security Boundary

## Status

Accepted

## Date

2026-07-29

## Context

Enterprise platform services process multi-tenant insurance and metadata. Security reviews require an unambiguous isolation boundary distinct from organization hierarchy and channel identity.

## Problem

What is the primary security isolation boundary?

## Decision

**Tenant context is a security boundary end to end.** It must be present, trusted, and enforced on protected operations across Studio, Runtime, Hub, and domain services. See ADR-009 for operational isolation model and ADR-026 for the propagation contract.

## Decision Details

1. Gateway coarse authn/authz; owning service final resource authorization.
2. Public headers alone are untrusted.
3. Missing tenant rejects protected ops.
4. Break-glass is exceptional, audited, time-limited.
5. Degraded modes must not weaken tenant isolation.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Channel or API-key as only boundary | Insufficient for multi-tenant SoR |
| Organization-only isolation | Nested orgs do not replace tenant |
| Best-effort filtering | Unsafe default |

## Consequences

**Positive:** Consistent security language across packs.  
**Negative:** Broker/insurer modeling still needs URI-TECH-008.  
**Neutral:** Complements Identity ≠ Party (ADR-P-008).

## Affected Packs

- All packs

## Affected Contracts

- Tenant context contract (ADR-026)
- Authn/authz patterns

## Migration or Remediation Notes

Implement ADR-026 artifact and wire gateways/services. Do not wait for broker tenancy detail to enforce tenant presence.

## Validation Criteria

- [ ] Protected API tests cover missing/invalid tenant rejection
- [ ] Cross-tenant access attempts fail closed
- [ ] Hub and Runtime propagate tenant on outbound calls

## References

- `architecture/01`, `architecture/09`
- ADR-009, ADR-026
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-007
