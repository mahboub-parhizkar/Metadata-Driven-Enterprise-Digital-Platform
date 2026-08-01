# Vertical Slice Planning

## 1. Skill name

Vertical Slice Planning

## 2. Purpose

Produce an end-to-end ADR-031 slice plan without writing code.

## 3. When to use

After scope validation passes; for `/plan-implementation-story` and `/dry-run-adr-031`.

## 4. Required inputs

- Authorized story
- Authorization result

## 5. Authoritative architecture references

- `docs/implementation-control/adr-031-delivery-boundary.md`
- `docs/implementation-control/implementation-story-template.md`
- `docs/implementation-control/module-dependency-matrix.md`
- Insurance `05`, Hub `03`/`10`, providers docs

## 6. Preconditions

- Scope is AUTHORIZED or REQUIRED_FOUNDATION

## 7. Step-by-step procedure

1. Describe user journey (Motor Proposal → VerifyVehicle simulator).
2. List modules and owners.
3. List contracts (OpenAPI, envelope, error, tenant, manifest as needed).
4. Persistence per module.
5. Events + outbox.
6. Security/tenant.
7. Observability.
8. Tests.
9. Branch split and merge order.
10. Risks and stop conditions.

## 8. Required outputs

Complete plan with required sections from `/plan-implementation-story`.

## 9. Validation checklist

- [ ] Journey stays inside ADR-031 boundary
- [ ] Simulator not real connector
- [ ] Proposal owns business state; Hub owns integration
- [ ] Merge order respects dependencies

## 10. Prohibited actions

- Planning Policy issuance or Payment activation
- Planning real provider connectors
- Writing application code in this skill

## 11. Stop and escalation conditions

Stop on scope expansion, ownership ambiguity, or contract conflict.

## 12. Example invocation

Plan first story: Proposal submits VerifyVehicle via Hub simulator.
