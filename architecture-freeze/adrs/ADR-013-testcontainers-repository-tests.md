# ADR-013: Testcontainers and Production-Like Repository Tests

## Title

Testcontainers for Production-Like Repository Tests

## Status

Accepted

## Date

2026-07-29

## Context

Services depend on PostgreSQL, Kafka, and other infrastructure. Mocking persistence with in-memory substitutes hides SQL, migration, and transactional-outbox defects. Packs already assume Testcontainers in the technology baseline.

## Problem

How should repository and infrastructure-integration tests be executed in CI and local development?

## Decision

Use **Testcontainers** (or equivalent containerized fixtures) for production-like dependency tests — especially PostgreSQL repository/outbox tests. Prefer real engines over pure mocks for persistence and broker integration tests that validate transactional behavior.

## Decision Details

1. Unit tests may still mock pure domain logic without IO.
2. Repository, migration, and outbox publisher tests use containerized PostgreSQL.
3. Kafka/Temporal integration tests should use containers where feasible for contract paths.
4. Cross-pack publish→register→activate→resolve→Hub simulate→domain apply paths need shared DoD (URI-CTL-005).
5. Fitness functions for draft isolation, tenant isolation, immutability, idempotency, and Hub no-domain-writes should run in CI.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| H2-only persistence tests | Dialect/feature drift from PostgreSQL |
| Mocks-only for repositories | Misses constraint/transaction bugs |
| Manual shared staging DB for unit CI | Flaky, non-isolated, unsafe |

## Consequences

**Positive:** Higher confidence migrations/outbox; closer to prod.  
**Negative:** Heavier CI; needs Docker-in-CI.  
**Neutral:** Numeric SLO thresholds may remain later (URI-CTL-004).

## Affected Packs

- All implementing packs
- QA / testing strategy docs

## Affected Contracts

- CI pipeline conventions
- Cross-pack contract test DoD (future)

## Migration or Remediation Notes

Replace H2-based repository suites for SoR services before production. Keep mocks for pure domain unit tests.

## Validation Criteria

- [ ] SoR services have Testcontainers-based repository tests
- [ ] Outbox transaction tests run against PostgreSQL container
- [ ] CI fails if required container tests are skipped without waiver
- [ ] Hub boundary fitness checks executable in CI (tracked maturity URI-CTL-011)

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-013
- ADR-P-012 Technology Baseline
- `architecture-freeze/implementation-assumptions.md` §3, §10
