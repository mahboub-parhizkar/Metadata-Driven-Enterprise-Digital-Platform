# Testcontainers Quality

## 1. Skill name

Testcontainers Quality

## 2. Purpose

Define Testcontainers, contract, fitness, negative, and failure-mode evidence.

## 3. When to use

When writing Definition of Done / PR evidence / quality gates.

## 4. Required inputs

- Modules touched
- Contracts touched

## 5. Authoritative architecture references

- ADR-013
- `shared-contract-test-definition-of-done.md`
- `docs/implementation-control/quality-gates.md`
- `architecture-fitness-functions.md`

## 6. Preconditions

- Story plan exists

## 7. Step-by-step procedure

1. Unit tests for logic.
2. Testcontainers PostgreSQL for repositories/outbox.
3. Contract tests for OpenAPI + event schemas.
4. Architecture fitness functions for ownership rules.
5. Tenant negative tests.
6. Idempotency + failure-mode tests.
7. Temporal replay tests if workflows used.
8. Record evidence for PR gate.

## 8. Required outputs

Test matrix mapped to DoD + gate level.

## 9. Validation checklist

- [ ] Testcontainers for persistence paths
- [ ] Contract DoD satisfied
- [ ] Fitness functions listed
- [ ] No real provider credentials required

## 10. Prohibited actions

- Skipping contract tests
- Using only mocks for SoR persistence
- Requiring production credentials in CI

## 11. Stop and escalation conditions

Stop if tests would require gated production systems.

## 12. Example invocation

Test plan for VerifyVehicle simulator + Proposal apply path.
