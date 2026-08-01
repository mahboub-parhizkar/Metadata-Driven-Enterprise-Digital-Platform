# Architecture Traceability

## 1. Skill name

Architecture Traceability

## 2. Purpose

Connect a task to authorization ADR, capability, module, contracts, tests, and PR evidence.

## 3. When to use

Before planning or reviewing any implementation story; when preparing PRs.

## 4. Required inputs

- Task statement
- Optional module hints

## 5. Authoritative architecture references

- `architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md`
- `architecture-freeze/remediation-traceability-matrix.md`
- `docs/implementation-control/architecture-traceability-template.md`
- `docs/implementation-control/source-of-truth-index.md`

## 6. Preconditions

- Binding baseline known (Freeze Pack 1.4.0)
- Task described

## 7. Step-by-step procedure

1. Restate the task in one sentence.
2. Identify authorizing ADR (expect ADR-031 for implementation).
3. Map to architecture capability / journey step.
4. Map to owning module / bounded context.
5. List affected APIs, events, schemas (exact paths).
6. List required tests and fitness functions.
7. Define PR evidence artifacts.
8. Record gaps as stop/escalation items.

## 8. Required outputs

Filled traceability chain: Task → ADR → Capability → Module → API/Event/Schema → Test → PR evidence.

## 9. Validation checklist

- [ ] Authorizing ADR cited with path
- [ ] Owner module named
- [ ] Contracts are real repo paths
- [ ] Tests mapped
- [ ] No gated capability smuggled in

## 10. Prohibited actions

- Inventing document paths
- Skipping ADR identification
- Claiming Policy/Billing/Payment/Claims as ADR-031 authorized

## 11. Stop and escalation conditions

Stop if no ADR authorizes the task, or chain cannot be completed without guessing.

## 12. Example invocation

Trace: 'Submit VerifyVehicle for Motor Proposal via Hub simulator'.
