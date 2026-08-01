# ADR-031: Canonical First Vertical Scope

## Title

Canonical First Vertical Scope — Motor Proposal/Quote Slice

## Status

Accepted

## Date

2026-07-29

## Context

Pilot scope drifted across vision/roadmap/catalogue (URI-CTL-006). Teams need one M0/M1 definition that is allowed under the freeze permission matrix without pulling production Policy/Billing/Payment/Claims or real connectors.

## Problem

What is in-scope for the canonical first vertical?

## Decision

Canonical first vertical (controlled M1):

**In scope**

- Motor product line
- **Proposal / Quote** journeys
- **Form** + **Rule/Decision** metadata providers
- **VerifyVehicle** via **Hub simulator**
- Platform spine pieces required for that path (Studio publish, Runtime resolve, Hub simulate, domain apply)

**Out of scope for this vertical slice**

- Real provider connectors (certification-gated)
- Production **Policy / Billing / Payment / Claims** paths (conditional workstreams remain gated)
- Reinsurance, advanced AI agents, internal GL, non-motor lines

## Decision Details

1. Aligns freeze summary permission matrix: Motor Proposal/Quote **Yes (controlled)**; production Policy/Billing/Claims **Conditional**.
2. URI-CTL-006 closes by adopting this ADR as the single M1 definition; roadmaps must defer conflicting wider claims.
3. Additional metadata providers beyond Form+Rule/Decision wait on URI-GAP-002 unless stubbed non-authoritatively.
4. Simulators-before-real-connectors (ADR-019) is mandatory for this slice.
5. Shared contracts Priority-0 (envelope/error/tenant/manifest/ADRs) still apply as first governance sprint.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Full Policy+Billing+Claims in M1 | Blocked by OWN/API/tenancy gates |
| Real vehicle provider in M1 | Certification/catalogue gates |
| Multi-line first vertical | Motor-first principle |

## Consequences

**Positive:** Clear sprint planning; reduces scope thrash.  
**Negative:** Stakeholders wanting full policy admin wait.  
**Neutral:** Broader paths proceed only as gates close.

## Affected Packs

- Insurance Domain
- Product Studio
- Metadata Runtime
- Integration Hub
- Program planning docs

## Affected Contracts

- M0/M1 scope checklist
- VerifyVehicle simulator op
- Form/Rule package path

## Migration or Remediation Notes

Update insurance `01`/`16`/`11` where pilot scope conflicts. Do not expand M1 via silent backlog inflation without baseline revision.

## Validation Criteria

- [ ] Demo path: author Form/Rule → publish → activate → resolve → quote flow → VerifyVehicle simulator
- [ ] No real connector credentials required for M1 CI
- [ ] No production Billing/Claims release claimed as M1 success criteria
- [ ] Roadmap docs cite this ADR for M1

## References

- URI-CTL-006
- Freeze summary §8 permission matrix
- ADR-019, ADR-001
- Insurance `01`/`16`; Hub Phase-1
