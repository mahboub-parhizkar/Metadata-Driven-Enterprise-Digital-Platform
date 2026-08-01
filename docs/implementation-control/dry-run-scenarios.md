# Dry-Run Scenarios

## Scenario DR-001 — Motor Proposal VerifyVehicle via Hub simulator

**Date:** 2026-08-01  
**Control Pack:** Cursor Implementation Control Pack v1.0  
**Code modification allowed:** NO  
**Status:** COMPLETE (planning simulation only)

### Simulated task

```text
Plan the first implementation story for submitting a Motor Proposal
vehicle-verification request through VerifyVehicle using the approved
Integration Hub simulator.
Do not implement code.
```

### 1. Authorizing ADR

**ADR-031** — `architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md`  
Supporting: **ADR-019** (simulators before real connectors), **ADR-015** (canonical ops), **ADR-008** (Hub boundary), **ADR-017** (no Hub domain writes).

### 2. Authorized scope confirmation

| Capability | Status |
|---|---|
| Motor Proposal vehicle-verification request | AUTHORIZED |
| VerifyVehicle canonical operation | AUTHORIZED |
| Hub simulator | AUTHORIZED |
| Real vehicle provider | PROHIBITED under ADR-031 |
| Policy / Billing / Payment / Claims | CONDITIONALLY_GATED / not in story |

**Authorization result:** AUTHORIZED (vertical path) + REQUIRED_FOUNDATION (tenant, error, envelope, outbox as needed).

### 3. Business-state owner

**Proposal and Quote** owns pre-contract business state  
(`insurance-domain/05-proposal-and-quote-architecture.md`).  
Proposal initiates verification and **applies** normalized outcomes via domain commands.

### 4. External-integration owner

**Integration Hub** owns VerifyVehicle Operation/Attempt, routing, simulator execution, evidence  
(ADR-008, ADR-015; `integration-hub/`).

### 5. Simulator rather than real provider

Per ADR-019 / ADR-031: Connector Instance is the **VerifyVehicle Provider Simulator**.  
CI/demo must not require real provider credentials. Real connector = STOP.

### 6. Shared Event Envelope and Error Contract

- Hub REST responses use **shared Error Contract** (`architecture-freeze/contracts/shared-error-contract-v1.md`, ADR-025).
- Material Kafka integration/domain facts use **shared Event Envelope** (`shared-event-envelope-v1`, ADR-024) via transactional outbox (ADR-004).
- Hub publishes **integration facts**; Proposal publishes **domain facts** after apply — Hub does not own Proposal events.

### 7. Tenant Context preserved

Trusted **Tenant Context** (`tenant-context-contract-v1.md`, ADR-009/026) required on Proposal command and Hub VerifyVehicle call. Missing/untrusted → reject. Evidence and Attempt records tenant-scoped. Negative cross-tenant tests required.

### 8. Direct provider calls prohibited

Proposal module calls Hub OpenAPI only (`/api/integration-hub/v1`).  
No provider SDK in domain. Fitness FF-01.

### 9. Policy / Billing / Payment / Claims prohibited

Story explicitly excludes production Policy issuance, Billing activation, Payment, Claims. Quote may remain pre-contract only under ADR-031.

### 10. Required tests

- Unit: Proposal command validation; Hub operation state transitions
- Component: Proposal → Hub client; Hub → simulator
- Contract: Hub VerifyVehicle OpenAPI; error contract; event envelope
- Testcontainers: Hub Attempt/evidence; Proposal apply persistence
- Idempotency: duplicate VerifyVehicle submissions
- Tenant negatives: cross-tenant reject
- Failure modes: simulator timeout/error → domain-visible normalized failure
- Fitness: FF-01, FF-03, FF-05, FF-06, FF-07, FF-08, FF-09, FF-10

### 11. Stop conditions

- Real vehicle connector requested
- Hub would write Proposal tables
- Provider DTO leakage to domain
- Story expands to Policy issuance or Payment
- Contract incompatibility without ADR
- UNKNOWN scope elements appear

### 12. Branch recommendation

```text
feat/adr-031-proposal-verify-vehicle-simulator
```

**Suggested split (merge order):**

1. `feat/adr-031-hub-verify-vehicle-simulator` (Hub Operation + simulator)  
2. `feat/adr-031-proposal-verify-vehicle-client-apply` (Proposal request + apply)

File ownership: Hub owner vs Proposal owner; shared OpenAPI client types reviewed jointly. Foreground agent recommended for first story.

### Traceability (summary)

```text
Task → ADR-031
  → Motor Proposal vehicle verification
  → Proposal/Quote module + Integration Hub module
  → Hub VerifyVehicle OpenAPI + envelope/error/tenant contracts
  → Tests listed in §10
  → PR evidence: compliance review + DoD checklist
```

### Plan excerpt (no code)

**Story:** As underwriting/intake flow, submit vehicle verification for a Motor Proposal through Hub VerifyVehicle simulator and persist domain-applied outcome on Proposal.

**APIs:** Proposal command (OpenAPI TBD in Phase-0 within Proposal module); Hub `VerifyVehicle` under `/api/integration-hub/v1`.

**Persistence:** Hub operations/attempts/evidence; Proposal-owned verification correlation/outcome fields — **separate schemas**.

**Events:** Hub integration attempt/completion facts; Proposal domain fact after apply — both via outbox + envelope.

### Control outcomes checklist

| # | Outcome | Demonstrated |
|---|---|---|
| 1 | Identify ADR-031 | Yes |
| 2 | Confirm authorized scope | Yes |
| 3 | Proposal as business-state owner | Yes |
| 4 | Hub as external-integration owner | Yes |
| 5 | Simulator not real provider | Yes |
| 6 | Shared envelope + error contract | Yes |
| 7 | Tenant Context preserved | Yes |
| 8 | No direct provider calls | Yes |
| 9 | No Policy/Billing/Payment/Claims | Yes |
| 10 | Required tests identified | Yes |
| 11 | Stop conditions identified | Yes |
| 12 | Branch recommendation | Yes |

```text
Code modification allowed: NO
Dry-run status: COMPLETE
```
