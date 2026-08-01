# ADR-031 Delivery Boundary

Authorizing ADR: `architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md`  
Supporting: ADR-019, ADR-008, ADR-015–018, ADR-006/007/020/021, Form/Rule provider docs.

This document defines the **implementation boundary**. It is not a backlog.

## In scope

- Motor Proposal / Quote journeys (pre-contract)
- Form Runtime Provider + Rule/Decision Runtime Provider
- Product Studio foundations to author/publish Form+Rule packages for the vertical
- Metadata Runtime foundations to register, activate, and exactly resolve those packages
- Integration Hub foundations for Canonical Integration Operation **VerifyVehicle**
- VerifyVehicle **Provider Simulator** (same contracts as a future real connector)
- Required shared foundations listed in `implementation-authorization.md`

## Out of scope

- Real provider connectors (any)
- Production Policy issuance
- Production Billing, Payment, Collections, Commission, Claims
- Production regulatory/accounting integrations
- Non-motor lines, reinsurance, advanced AI agents
- Additional Runtime Providers beyond Form + Rule/Decision (DEF-PLT-006)
- Unrelated platform expansions (K8s, RabbitMQ primary, MongoDB default)

## Business journey (acceptance path)

```text
Author Form + Rule/Decision in Product Studio
  → Publish immutable packages (manifest)
  → Runtime register / activate / exact resolve
  → Motor Proposal / Quote flow uses Form + Rule/Decision providers
  → Proposal requests vehicle verification
  → Integration Hub VerifyVehicle canonical operation
  → Simulator connector Version/Instance executes
  → Normalized outcome returned / integration fact emitted
  → Proposal context applies business state via its own command
```

Demo validation criteria from ADR-031: path runs without real connector credentials; M1 success must not claim production Billing/Claims.

## Architecture components

| Component | Role |
|---|---|
| Product Studio | Design-time Drafts; publication request |
| Metadata Runtime | Package SoR; activation; resolution; Form/Rule providers |
| Integration Hub | VerifyVehicle Operation/Attempt; simulator; evidence |
| Proposal/Quote | Business state owner for pre-contract |
| Kafka + outbox | Facts |
| PostgreSQL | Authoritative stores per module |
| Temporal | Optional coordination only if justified |
| Tenant Context / Error / Envelope | Cross-cutting contracts |

## Integration sequence (logical)

1. Domain command on Proposal initiates verification need.
2. Domain calls Hub `VerifyVehicle` (OpenAPI `/api/integration-hub/v1`) with tenant + idempotency.
3. Hub creates Operation + Attempt; routes to simulator Instance.
4. Hub stores evidence; returns normalized result and/or publishes integration fact (envelope).
5. Domain apply-handler updates Proposal-owned state (never Hub JDBC to Proposal).

## Acceptance boundary

Accepted when:

- End-to-end path above works in controlled environment with simulator only.
- Contracts (error, envelope, tenant, manifest, Hub op) honored.
- Fitness rules hold (no provider SDK in domain; no Hub domain writes; no Draft reads; no `latest`).
- Tests per DoD pass without production credentials.

Not accepted when success criteria include production Policy/Billing/Payment/Claims or real connectors.

## Stop conditions

- Request for real vehicle provider
- Request to issue production Policy from quote acceptance
- Request to activate Billing/Payment
- Ownership conflict (Hub writing Proposal; Runtime reading Drafts)
- Contract incompatibility without ADR

## Later-phase handoffs

| Later capability | Handoff condition |
|---|---|
| Real VerifyVehicle connector | Certification (URI-CTL-012) + catalogue alignment + authorizing ADR |
| Policy issuance | ADR-030 path + explicit implementation authorization beyond ADR-031 |
| Billing trigger | ADR-028 + authorization |
| Other Runtime Providers | DEF-PLT-006 promotion |

Do not create implementation backlog items in this file.
