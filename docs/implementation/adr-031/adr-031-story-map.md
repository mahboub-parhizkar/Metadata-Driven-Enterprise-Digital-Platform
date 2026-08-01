# ADR-031 Story Map

Increments 0–9. Stories are planning artifacts — **no code**.

## Increment 0 — Required Foundations

Depends on Phase 0 Exit Gate. No new foundation invention here — consume Phase 0 outputs.


### ADR031-S-000 — Confirm foundations ready

| Field | Content |
|---|---|
| User or System Outcome | Phase 0 exit evidence attached to ADR-031 entry |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Cross-cutting |
| Architecture References | phase-0-exit-gate; Control Pack |
| Preconditions | Phase 0 exit signed |
| Inputs | Exit checklist |
| Outputs | Go/No-Go |
| API Contracts | — |
| Events | — |
| Persistence | — |
| Security | — |
| Tenant Impact | — |
| Observability | — |
| Tests | Checklist review |
| Dependencies | Phase 0 |
| Branch | n/a |
| Merge Order | 0 |
| Acceptance Criteria | Entry gate pass |
| Explicitly Excluded Behavior | Starting business code early |


## Increment 1 — Product Studio Motor Draft


### ADR031-S-101 — Author Motor Form draft

| Field | Content |
|---|---|
| User or System Outcome | Designer saves Form draft for Motor Proposal |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Product Studio |
| Architecture References | ADR-006; product-studio; form-provider-architecture |
| Preconditions | Studio service live |
| Inputs | Form draft payload |
| Outputs | Draft persisted |
| API Contracts | Studio Draft APIs |
| Events | optional coordination |
| Persistence | studio draft tables |
| Security | authn |
| Tenant Impact | tenant on draft |
| Observability | audit authoring |
| Tests | unit+API |
| Dependencies | S-000 |
| Branch | feature/adr031-studio-motor-draft |
| Merge Order | 1 |
| Acceptance Criteria | Draft CRUD tenant-safe; no runtime side effects |
| Explicitly Excluded Behavior | Live providers; Policy writes |



### ADR031-S-102 — Author Motor Rule/Decision draft

| Field | Content |
|---|---|
| User or System Outcome | Designer saves Rule/Decision draft |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Product Studio |
| Architecture References | rule-decision-provider-architecture |
| Preconditions | S-101 or parallel |
| Inputs | Rule draft |
| Outputs | Draft persisted |
| API Contracts | Studio Draft APIs |
| Events | — |
| Persistence | studio |
| Security | authn |
| Tenant Impact | tenant |
| Observability | audit |
| Tests | unit+API |
| Dependencies | S-000 |
| Branch | feature/adr031-studio-motor-draft |
| Merge Order | 1 |
| Acceptance Criteria | Draft saved |
| Explicitly Excluded Behavior | Runtime execution from Draft |


## Increment 2 — Metadata Publication and Resolution


### ADR031-S-201 — Publish immutable Motor packages

| Field | Content |
|---|---|
| User or System Outcome | Publication creates hashed packages + manifest |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Studio→Runtime |
| Architecture References | ADR-007/020/021/027; handoff contracts |
| Preconditions | Drafts ready |
| Inputs | Publish request |
| Outputs | Package id+digest |
| API Contracts | studio-runtime-handoff OpenAPI |
| Events | publication facts if catalogued |
| Persistence | mrt registry; object store bytes |
| Security | secrets none |
| Tenant Impact | tenant |
| Observability | trace publish |
| Tests | contract+IT |
| Dependencies | Inc1 |
| Branch | feature/adr031-mrt-publish-resolve |
| Merge Order | 2 |
| Acceptance Criteria | Immutable; digest bound; no latest |
| Explicitly Excluded Behavior | Draft fallback; mutate bytes |



### ADR031-S-202 — Activate and exact-resolve packages

| Field | Content |
|---|---|
| User or System Outcome | Activation eligibility; resolve by exact keys |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Metadata Runtime |
| Architecture References | ADR-007/020 |
| Preconditions | S-201 |
| Inputs | Activation request; resolve keys |
| Outputs | Resolved package bytes/refs |
| API Contracts | Runtime activation/resolve APIs |
| Events | activation facts |
| Persistence | mrt activation |
| Security | authz |
| Tenant Impact | tenant |
| Observability | metrics resolve |
| Tests | reject missing keys tests |
| Dependencies | S-201 |
| Branch | feature/adr031-mrt-publish-resolve |
| Merge Order | 2 |
| Acceptance Criteria | Exact resolve works; missing key fails closed |
| Explicitly Excluded Behavior | latest pointer |


## Increment 3 — Form Runtime Provider


### ADR031-S-301 — Execute Form Runtime Provider

| Field | Content |
|---|---|
| User or System Outcome | Form behavior for Proposal from published package |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Metadata Runtime Provider |
| Architecture References | form-provider-architecture; mrt/06 |
| Preconditions | S-202 |
| Inputs | Form package ref; input model |
| Outputs | Form render/validate result |
| API Contracts | Form provider contract |
| Events | — |
| Persistence | non-authoritative cache only |
| Security | tenant |
| Tenant Impact | tenant |
| Observability | provider latency |
| Tests | determinism+contract |
| Dependencies | S-202 |
| Branch | feature/adr031-form-provider |
| Merge Order | 3 |
| Acceptance Criteria | Provider uses published package only |
| Explicitly Excluded Behavior | Domain state ownership; Hub calls |


## Increment 4 — Rule / Decision Runtime Provider


### ADR031-S-401 — Execute Rule/Decision Provider

| Field | Content |
|---|---|
| User or System Outcome | Decision evaluation for Proposal path |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Metadata Runtime Provider |
| Architecture References | rule-decision-provider-architecture |
| Preconditions | S-202 |
| Inputs | Rule package ref; facts |
| Outputs | Decision outcome+explanation refs as designed |
| API Contracts | Rule/Decision provider contract |
| Events | — |
| Persistence | cache only |
| Security | tenant |
| Tenant Impact | tenant |
| Observability | provider metrics |
| Tests | determinism+contract |
| Dependencies | S-202 |
| Branch | feature/adr031-rule-decision-provider |
| Merge Order | 4 |
| Acceptance Criteria | Deterministic for inputs; no Draft |
| Explicitly Excluded Behavior | Rating provider; Claims rules |


## Increment 5 — Proposal / Quote State


### ADR031-S-501 — Create/update Motor Proposal

| Field | Content |
|---|---|
| User or System Outcome | Proposal aggregate owned by domain |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Proposal and Quote |
| Architecture References | insurance-domain/05; ADR-031 |
| Preconditions | Providers available |
| Inputs | Proposal commands |
| Outputs | Proposal+version |
| API Contracts | Proposal OpenAPI |
| Events | domain facts outbox |
| Persistence | proposal schema |
| Security | authz |
| Tenant Impact | tenantId required |
| Observability | domain metrics |
| Tests | persistence+tenant negatives |
| Dependencies | Inc3/4 |
| Branch | feature/adr031-proposal-quote-state |
| Merge Order | 5 |
| Acceptance Criteria | Proposal SoR in proposal module |
| Explicitly Excluded Behavior | Policy issuance; Payment |



### ADR031-S-502 — Quote preparation without bind

| Field | Content |
|---|---|
| User or System Outcome | Quote linked to Proposal Version |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Proposal and Quote |
| Architecture References | insurance-domain/05 |
| Preconditions | S-501 |
| Inputs | Quote commands |
| Outputs | Quote+validity |
| API Contracts | Proposal OpenAPI |
| Events | domain facts |
| Persistence | proposal/quote tables |
| Security | authz |
| Tenant Impact | tenant |
| Observability | metrics |
| Tests | unit+IT |
| Dependencies | S-501 |
| Branch | feature/adr031-proposal-quote-state |
| Merge Order | 5 |
| Acceptance Criteria | Quote not a Policy |
| Explicitly Excluded Behavior | Bind/issue Policy |


## Increment 6 — VerifyVehicle Canonical Contract


### ADR031-S-601 — Publish VerifyVehicle OpenAPI

| Field | Content |
|---|---|
| User or System Outcome | Canonical request/result/errors approved |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Integration Hub |
| Architecture References | ADR-015; hub/10; ADR-025 |
| Preconditions | Phase 0 OpenAPI foundation |
| Inputs | Spec PR |
| Outputs | Approved OpenAPI |
| API Contracts | contracts/openapi/integration-hub |
| Events | — |
| Persistence | — |
| Security | security schemes |
| Tenant Impact | tenant fields |
| Observability | — |
| Tests | contract review |
| Dependencies | S-000 |
| Branch | feature/adr031-verify-vehicle-contract |
| Merge Order | 6 |
| Acceptance Criteria | Spec reviewed; error contract |
| Explicitly Excluded Behavior | Real provider fields leaking |


## Increment 7 — Integration Hub Simulator Execution


### ADR031-S-701 — Hub Operation/Attempt + simulator route

| Field | Content |
|---|---|
| User or System Outcome | VerifyVehicle executes via simulator Instance |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Integration Hub |
| Architecture References | ADR-008/015–019 |
| Preconditions | S-601 |
| Inputs | VerifyVehicle request |
| Outputs | Operation+Attempt+normalized result |
| API Contracts | Hub VerifyVehicle API |
| Events | integration facts outbox |
| Persistence | hub ops/attempts/evidence |
| Security | secrets-by-ref |
| Tenant Impact | tenant-scoped evidence |
| Observability | hub metrics |
| Tests | idempotency+modes |
| Dependencies | S-601 |
| Branch | feature/adr031-hub-verify-vehicle-simulator |
| Merge Order | 7 |
| Acceptance Criteria | Simulator only; evidence stored |
| Explicitly Excluded Behavior | Real connector; domain JDBC |


## Increment 8 — Proposal Result Application


### ADR031-S-801 — Apply VerifyVehicle outcome

| Field | Content |
|---|---|
| User or System Outcome | Domain command updates Proposal from Hub result |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Proposal and Quote |
| Architecture References | ADR-017; insurance 05/12 |
| Preconditions | S-701; S-501 |
| Inputs | Normalized Hub result / event |
| Outputs | Proposal verification state |
| API Contracts | Proposal apply command API |
| Events | domain fact after apply |
| Persistence | proposal tables only |
| Security | authz |
| Tenant Impact | tenant match |
| Observability | correlation ids |
| Tests | duplicate apply safe |
| Dependencies | S-701 |
| Branch | feature/adr031-proposal-apply-verify |
| Merge Order | 8 |
| Acceptance Criteria | Apply idempotent; Hub never writes proposal |
| Explicitly Excluded Behavior | Auto Policy issue |


## Increment 9 — End-to-End Evidence and Observability


### ADR031-S-901 — E2E vertical evidence

| Field | Content |
|---|---|
| User or System Outcome | Full journey demo without real credentials |
| Authorization | ADR-031 AUTHORIZED / required foundations |
| Bounded Context | Cross-cutting |
| Architecture References | ADR-031 validation criteria |
| Preconditions | Inc1–8 |
| Inputs | Demo script |
| Outputs | Evidence pack |
| API Contracts | all |
| Events | all |
| Persistence | all |
| Security | tenant e2e |
| Tenant Impact | tenant |
| Observability | traces E2E |
| Tests | first-slice tests hub/12 §129–130 |
| Dependencies | Inc8 |
| Branch | feature/adr031-e2e-evidence |
| Merge Order | 9 |
| Acceptance Criteria | ADR-031 exit gate |
| Explicitly Excluded Behavior | Claiming Billing/Claims success |

