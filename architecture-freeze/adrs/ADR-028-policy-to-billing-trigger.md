# ADR-028: Policy to Billing Trigger

## Title

Policy → Billing Obligation Trigger

## Status

Accepted

## Date

2026-07-29

## Context

URI-OWN-008 flagged Policy→Billing obligation trigger as unset (event vs command). Billing must own billed obligations; Policy must not write Billing tables. Rating ≠ invoice.

## Problem

How does Policy issuance (or equivalent billable lifecycle points) create Billing obligations without breaking SoR ownership?

## Decision

On **`PolicyIssued`** (and other explicitly catalogued billable policy facts), **Billing creates the obligation**. The trigger is **Kafka fact via transactional outbox** from Policy (or Policy’s outbox after commit). **Policy never writes Billing tables.** Billing consumes the event idempotently and owns invoice/receivable creation.

## Decision Details

1. Pattern: Policy aggregate + outbox in one transaction → Kafka `PolicyIssued` (envelope ADR-024) → Billing handler creates obligation.
2. Synchronous command from Policy into Billing is discouraged as the primary path (coupling/timeout); if used for UX ACK, it must still not share tables and must be idempotent — event remains the durable integration fact.
3. Payment allocation remains Payment-owned (ADR-029); this ADR only covers obligation creation.
4. Hub is not in the Policy→Billing path unless collecting external premium rails later.
5. Exact additional trigger events (endorsement premium change, cancellation return) are catalogued later but follow the same ownership rule.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Policy inserts into Billing schema | Violates service-owned data |
| Billing polls Policy DB | Foreign read coupling |
| Hub creates invoices | Hub is not financial SoR |

## Consequences

**Positive:** Clears OWN-008; clean Billing Phase 1 design.  
**Negative:** Billing must handle at-least-once duplicates.  
**Neutral:** Full event catalogue names may refine under URI-TERM-002.

## Affected Packs

- Insurance Domain (Policy, Billing)
- Foundation / Architecture financial views

## Affected Contracts

- `PolicyIssued` (and related) event payloads
- Billing obligation APIs
- Idempotency keys (policyVersion/term ids)

## Migration or Remediation Notes

Remove any Policy-side invoice tables. If early code used sync-only create without outbox, remediate before production billing traffic.

## Validation Criteria

- [ ] Policy module has no Billing datasource
- [ ] Outbox test emits PolicyIssued on issuance
- [ ] Billing consumer creates obligation exactly once under duplicates
- [ ] Invoice SoR rows owned by Billing schema only

## References

- URI-OWN-008
- ADR-004, ADR-011, ADR-024, ADR-030
- INS-D-003
- Insurance `02`/`09`
