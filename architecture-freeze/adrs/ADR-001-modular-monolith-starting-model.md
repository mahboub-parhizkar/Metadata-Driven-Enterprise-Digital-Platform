# ADR-001: Modular Monolith Starting Model

## Title

Modular Monolith Starting Model for Insurance Core

## Status

Accepted

## Date

2026-07-29

## Context

The Metadata-Driven Enterprise Digital Platform must deliver Insurance as the first domain while keeping platform capabilities (Studio, Metadata Runtime, Integration Hub) independently deployable. Insurance Domain Architecture v1.0 defines many bounded contexts. Premature microservice extraction would multiply operational cost before ownership, contracts, and first-vertical behavior are proven.

## Problem

How should Insurance Core be structured for Implementation Baseline v1.0 without locking the platform into either a big-ball-of-mud monolith or premature distributed microservices?

## Decision

Insurance Core starts as a **modular monolith**: bounded contexts are hard module boundaries inside one deployable, with service-owned schemas and enforced package/module rules. Services are extracted only when justified by scale, isolation, release cadence, or team ownership — and only via a new ADR.

Platform packs (Product Studio, Metadata Runtime, Integration Hub) remain separate deployables from day one.

## Decision Details

1. Bounded contexts (Proposal, Policy, Billing, Payment, Claims, Party, etc.) map to modules with clear ownership of aggregates and persistence.
2. Cross-context interaction uses in-process ports/adapters or the communication spine (REST/Kafka/Temporal) — never shared tables.
3. Module boundaries must be testable: no cyclic dependencies between context modules.
4. Extraction criteria include: independent scale, blast-radius isolation, distinct SLOs, or team Conway alignment.
5. Reinsurance and other deferred contexts are not modules until promoted from deferred scope.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Microservices per context day one | Excessive ops/contract cost before M1 vertical is stable |
| Single unstructured monolith | Violates service-owned data and context ownership |
| Extract only “hot” paths early | Encourages inconsistent patterns without governance |

## Consequences

**Positive:** Faster vertical delivery; simpler local Compose; clearer extraction path later.  
**Negative:** Discipline required to keep modules clean; one deploy unit shares failure domain.  
**Neutral:** Platform services stay distributed relative to Insurance Core.

## Affected Packs

- Insurance Domain
- Enterprise Architecture Views
- Foundation

## Affected Contracts

- Insurance context ownership matrix
- Module dependency fitness functions
- Deployment topology for Insurance Core

## Migration or Remediation Notes

If a context must be extracted later: freeze its OpenAPI/events first, introduce outbox-backed boundaries if not already present, migrate schema ownership, then cut over. Do not extract without ADR amendment to this decision.

## Validation Criteria

- [ ] Insurance Core builds as one deployable with distinct context modules
- [ ] No cross-module direct table access in CI fitness checks
- [ ] Motor Proposal/Quote vertical runs without requiring microservice extraction
- [ ] Extraction of any module requires a superseding ADR

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-001
- `architecture-freeze/implementation-assumptions.md` §7
- `insurance-domain/01-insurance-domain-vision.md`
- `architecture/02` (logical architecture / contexts)
