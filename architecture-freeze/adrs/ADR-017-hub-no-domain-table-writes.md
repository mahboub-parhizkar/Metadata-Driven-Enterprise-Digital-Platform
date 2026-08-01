# ADR-017: Hub No Domain Table Writes

## Title

Integration Hub Must Not Write Domain Tables

## Status

Accepted

## Date

2026-07-29

## Context

Inbound gateways, callbacks, and file ingestion are high-risk paths for accidental SoR corruption. Permanently disallowed rules forbid Hub writing domain tables and callbacks mutating Payment/Claim without domain commands.

## Problem

May Hub persistence update Policy, Claim, Payment, Billing, Proposal, or Party tables?

## Decision

**No.** Inbound/callback/file paths and all Hub modules **never write domain tables directly** (HUB-D-006). Hub returns normalized results and/or emits integration events; **owning domain services** apply business state via their commands. Hub may write only Hub-owned stores (operations, attempts, evidence, quarantine, connector registries, etc.).

## Decision Details

1. Applies equally to simulators and real connectors.
2. Temporal Activities in Hub orchestration call Hub/domain REST — not foreign JDBC to domain schemas.
3. Payment/Claim unknown-outcome handling remains domain-owned with Hub evidence support.
4. Fitness functions should detect domain datasource usage from Hub.
5. Notification/document **transport** via Hub does not grant Hub document business association ownership (ADR-032).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Callback updates Claim status in DB | Bypasses domain invariants/audit |
| Hub “helper” SQL for performance | Permanently disallowed |
| Shared tables for “integration fields” | Creates hidden coupling |

## Consequences

**Positive:** Preserves domain invariants and audit.  
**Negative:** Explicit apply handlers required per outcome.  
**Neutral:** Event/command patterns must be catalogued.

## Affected Packs

- Integration Hub
- Insurance Domain
- Foundation

## Affected Contracts

- Integration outcome events
- Domain apply command APIs
- Hub evidence APIs

## Migration or Remediation Notes

Remove any Hub code paths with domain EntityManager/repositories. Replace with domain commands. Treat violations as release blockers.

## Validation Criteria

- [ ] Hub deployable has no domain schema migrations
- [ ] Callback tests assert domain state changes only via domain APIs
- [ ] Fitness function/CI check for forbidden dependencies
- [ ] File ingestion lands in Hub quarantine/evidence before domain apply

## References

- `integration-hub/06`
- HUB-D-006
- `architecture-freeze/deferred-capabilities.md` §7 items 12–13
- ADR-008, ADR-015
