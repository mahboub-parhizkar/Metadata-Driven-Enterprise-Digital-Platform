# ADR-029: Payment Allocation Ownership

## Title

Payment Owns Allocation; Billing Owns Invoice/Receivable

## Status

Accepted

## Date

2026-07-29

## Context

Architecture/Foundation language claimed Payment allocation under Billing, while Insurance Domain assigns allocation to Payment (URI-OWN-018; CPA-OWN-09). Freeze revision confirms **Payment allocation owner = Payment context**.

## Problem

Who owns payment allocation against invoices/receivables?

## Decision

**Payment owns allocation.** **Billing owns invoice/receivable** (and billed obligations). Allocation records and allocation APIs live in Payment. Billing exposes receivables for allocation reference but does not own allocation postings. Collections and Commission remain separate (ADR-011).

## Decision Details

1. Binding interpretation for Architecture/Foundation docs: amend to match Insurance — this ADR is authoritative.
2. Claim payouts: Claims authorizes; Payment executes; still not Billing allocation.
3. Hub may execute payment-provider operations; business allocation remains Payment.
4. Events: Payment emits allocation facts; Billing may project receivable status without taking allocation SoR.
5. No shared BillingPayment allocation table across contexts.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Billing owns allocation | Conflicts with Insurance SoR; freeze audit finding |
| Hub owns allocation | Hub not financial SoR |
| Ambiguous dual ownership | Causes incorrect implementations |

## Consequences

**Positive:** Resolves OWN-018 for implementers.  
**Negative:** Requires Architecture/Foundation doc fixes.  
**Neutral:** Architecture pack should add explicit Payment context (URI-OWN-019).

## Affected Packs

- Insurance Domain
- Enterprise Architecture Views
- Foundation
- Integration Hub (payment connectors only)

## Affected Contracts

- Payment allocation APIs/events
- Billing receivable query APIs
- Ownership matrix entries

## Migration or Remediation Notes

Update Arch `02` and Foundation statements that assign allocation to Billing. Move any mis-placed allocation code into Payment module.

## Validation Criteria

- [ ] Allocation endpoints live under Payment
- [ ] Billing schemas lack allocation SoR tables
- [ ] Architecture docs match this ADR
- [ ] Tests cover allocating a payment to a Billing receivable id by reference

## References

- URI-OWN-018
- Decision register revision note (Payment allocation owner = Payment)
- ADR-011, ADR-028
- Insurance `09`
