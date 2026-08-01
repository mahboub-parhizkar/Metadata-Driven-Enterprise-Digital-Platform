# Tenant Isolation

## 1. Skill name

Tenant Isolation

## 2. Purpose

Apply trusted tenant context across REST, DB, Kafka, Redis, Temporal, evidence, and support access.

## 3. When to use

Any tenant-scoped resource or Hub operation.

## 4. Required inputs

- Resource type
- Entry points

## 5. Authoritative architecture references

- ADR-009, ADR-P-007, ADR-026
- `contracts/tenant-context-contract-v1.md`

## 6. Preconditions

- Resource classification: tenant-scoped vs platform

## 7. Step-by-step procedure

1. Require trusted tenant context on protected ops; reject if missing/untrusted.
2. Propagate context across REST → DB → Kafka → Temporal → evidence.
3. Tenant-aware repositories.
4. Redis keys tenant-scoped when caching tenant data; never SoR.
5. Hub operations/evidence tenant-scoped.
6. Support/break-glass: time-limited, reason-coded, audited.
7. Negative tests for cross-tenant access.

## 8. Required outputs

Tenant flow diagram + negative test list.

## 9. Validation checklist

- [ ] Fail-closed without context
- [ ] Cross-tenant tests
- [ ] No restricted data leakage in logs/events

## 10. Prohibited actions

- Header-only trust
- Optional tenant on protected resources
- Soft empty success for cross-tenant

## 11. Stop and escalation conditions

Stop if tenancy model for the resource is ambiguous (e.g. unresolved broker/insurer URI-TECH-008 impacting design).

## 12. Example invocation

VerifyVehicle simulator must carry tenant context and reject cross-tenant reads.
