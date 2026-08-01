# /dry-run-adr-031

## Purpose

No-code planning simulation for the ADR-031 first vertical. Validates that control-pack guidance steers agents correctly.

## Code modification allowed

**NO**.

## Procedure

1. Read `docs/implementation-control/adr-031-delivery-boundary.md`.
2. Read `docs/implementation-control/dry-run-scenarios.md` (prior results / template).
3. Run mental sequence: `/architecture-context` → `/verify-authorized-scope` → `/plan-implementation-story`.
4. Use skills: authorized-scope-validation, vertical-slice-planning, integration-operation-development, architecture-traceability.
5. Demonstrate the twelve control outcomes listed in the control pack (ADR-031, scope, Proposal owner, Hub owner, simulator, envelope/error, tenant, no direct providers, no Policy/Billing/Payment/Claims, tests, stop conditions, branch).
6. Update or append results to `docs/implementation-control/dry-run-scenarios.md` only when asked to record; otherwise print the dry-run in chat.

## Default simulated task

```text
Plan the first implementation story for submitting a Motor Proposal
vehicle-verification request through VerifyVehicle using the approved
Integration Hub simulator. Do not implement code.
```

## Required output

Structured plan proving control outcomes 1–12, ending with:

```text
Code modification allowed: NO
Dry-run status: COMPLETE
```
