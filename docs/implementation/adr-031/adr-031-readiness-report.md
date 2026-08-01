# ADR-031 Readiness Report

## Executive result

ADR-031 Implementation Planning Pack is complete (no-code). Business implementation must wait for Phase 0 Exit Gate and ADR-031 Entry Gate.

```text
READY AFTER PHASE-0 EXIT
```

## Baseline

Freeze Pack **1.4.0** · ADR-031 path verified · Simulator-only VerifyVehicle · No production Policy/Billing/Payment/Claims.

## Planning completeness

Story map Increments 0–9 · contract matrix · API/event/persistence/provider/simulator/test plans · entry/exit gates present.

## Contract gaps (non-blocking for planning; blocking for coding)

- Proposal/Quote OpenAPI and Hub VerifyVehicle OpenAPI to be authored in Increments 5–6 (design-level plans exist; specs not yet files under `contracts/openapi` because scaffolding not started)
- Final Kafka event names to confirm against `event-name-map.md` + catalogues at implementation time

These are expected planning→execution gaps, not architecture contradictions.

## Dry-Run 2 — ADR-031 VerifyVehicle story

### Simulated task

```text
Plan the first ADR-031 business implementation story for
submitting a Motor Proposal VerifyVehicle request through
the Integration Hub simulator.
Do not modify code.
```

| # | Required demonstration | Result |
|---|---|---|
| 1 | ADR-031 authorization | AUTHORIZED — ADR-031 + ADR-019 |
| 2 | Proposal ownership | Proposal/Quote owns business state (`insurance-core-proposal-quote`) |
| 3 | Integration Hub ownership | Hub owns Operation/Attempt/simulator |
| 4 | Simulator-only execution | `integration-hub-verify-vehicle-simulator` |
| 5 | No real provider | Explicitly excluded; FF-06 |
| 6 | Tenant Context | Required on Proposal + Hub; negatives |
| 7 | Shared Error Contract | Hub + Proposal APIs |
| 8 | Shared Event Envelope | Outbox facts if/when published; envelope v1 |
| 9 | Idempotency | Hub Idempotency-Key; apply idempotent |
| 10 | Required tests | Dup, tenant, modes, outbox, apply, fitness |
| 11 | No Policy/Billing/Payment/Claims | Explicit exclusions |
| 12 | Branch and merge plan | Contract → Hub simulator → Proposal apply (`feature/adr031-verify-vehicle-contract` → `feature/adr031-hub-verify-vehicle-simulator` → `feature/adr031-proposal-apply-verify`) |

**Recommended first business vertical coding story after gates:** Hub VerifyVehicle simulator execution (ADR031-S-701) only after contract (S-601) and Phase 0 exit — or Proposal apply (S-801) after both Hub and Proposal state exist. Earliest “submit VerifyVehicle” slice pairs Proposal client + Hub simulator with apply.

```text
Code modification allowed: NO
Dry-run status: PASS
```

## Readiness decision

```text
READY AFTER PHASE-0 EXIT
```

Do not begin ADR-031 implementation in this task.
