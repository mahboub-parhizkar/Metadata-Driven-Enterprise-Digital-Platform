# ADR-P-011: Deployment Compose Baseline

## Title

Docker Compose Deployment Baseline

## Status

Accepted

## Date

2026-07-29

## Context

Teams need a shared local/integration deployment topology. Kubernetes and multi-region active-active DR are explicitly deferred. Packaging as Docker images is assumed.

## Problem

What is the current deployment baseline?

## Decision

**Docker Compose is the current deployment baseline** for development and early integration. An orchestrator (e.g. Kubernetes) requires a future ADR. Multi-region active-active is deferred (DEF-PLT-009).

## Decision Details

1. Services package as Docker images.
2. Compose stacks include PostgreSQL, Kafka, Temporal, Redis, and pack services as needed.
3. Production hardening may still use Compose or a future orchestrator — switching is governed.
4. Dedicated per-tenant deployments deferred (DEF-PLT-010).
5. Temporal domain vs Hub queues must be representable in Compose (ADR-023).

## Alternatives Considered

| Alternative | Why rejected for v1.0 baseline |
|---|---|
| Kubernetes-first | Deferred ops complexity (DEF-PLT-001) |
| Bare-metal undocumented installs | Non-reproducible |
| Serverless-only | Poor fit for Temporal/Kafka baseline |

## Consequences

**Positive:** Fast onboarding; reproducible demos.  
**Negative:** Compose limits at scale; migration ADR later.  
**Neutral:** Image registries/CI details left to delivery.

## Affected Packs

- Enterprise Architecture Views (`architecture/04`)
- All implementable packs

## Affected Contracts

- Compose file conventions
- Port/service naming
- Local secret reference patterns (not raw secrets)

## Migration or Remediation Notes

When adopting Kubernetes, publish superseding ADR; keep service contracts stable. Do not require K8s for M1 vertical.

## Validation Criteria

- [ ] Documented Compose path brings up spine dependencies
- [ ] No baseline doc mandates Kubernetes for Implementation Baseline
- [ ] Hub simulators runnable in Compose

## References

- `architecture/04`
- DEF-PLT-001, DEF-PLT-009, DEF-PLT-010
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-011
