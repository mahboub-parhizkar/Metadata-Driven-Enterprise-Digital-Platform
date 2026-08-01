# ADR-031 Scope and Authorization

## Authorization

| Field | Value |
|---|---|
| ADR | ADR-031 Canonical First Vertical Scope |
| Path | `architecture-freeze/adrs/ADR-031-canonical-first-vertical-scope.md` |
| Freeze Pack | 1.4.0 |
| Supporting | ADR-019, ADR-008, ADR-015–018, ADR-006/007/020/021, Form/Rule provider docs |

## In scope

Motor Proposal/Quote · Studio foundations for Form/Rule · Runtime register/activate/resolve · Form Runtime Provider · Rule/Decision Runtime Provider · Hub foundations · VerifyVehicle canonical op · VerifyVehicle **simulator** · required shared foundations (from Phase 0)

## Out of scope / gated

Production Policy issuance · Billing · Payment · Collections · Commission · Claims · **Real** vehicle/payment/notification/signature providers · production accounting/regulatory integrations · legacy migration

## Rules

Do not broaden ADR-031. Architectural examples in packs are not authorization. Control Pack cannot expand scope.
