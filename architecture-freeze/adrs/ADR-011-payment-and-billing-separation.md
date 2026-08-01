# ADR-011: Payment and Billing Separation

## Title

Payment and Billing Separation

## Status

Accepted

## Date

2026-07-29

## Context

Insurance financial flows conflate easily: premium billing, payment capture, collections, and commission. Packs historically used umbrella labels (“Billing and Collections”). Clear bounded-context ownership is required for Implementation Baseline.

## Problem

How are Billing, Payment, Collections, and Commission separated?

## Decision

**Billing ≠ Payment ≠ Collections ≠ Commission.** Each is a distinct ownership concern. Billing owns invoices/receivables/billed obligations. Payment owns payment execution and **allocation** (ADR-029). Collections owns collection cases/processes. Commission owns intermediary remuneration. Claims may authorize claim payments; Payment executes authorized payouts.

## Decision Details

1. Rating ≠ invoice; Billing creates billed obligations (INS-D-003).
2. Policy does not write Billing tables; obligation creation follows ADR-028.
3. Architecture/Foundation language that assigns allocation to Billing must be corrected to match Insurance (URI-OWN-018) — this ADR + ADR-029 are binding.
4. General ledger is external/deferred; Billing exports obligations (DEF-INS-005).
5. Hub may transport payment-provider I/O; Payment/Claim **business status** remains domain-owned.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Single “Billing & Collections” context | Hides ownership; causes allocation conflicts |
| Policy owns invoices | Violates SoR separation |
| Hub owns payment status | Hub is not business SoR |

## Consequences

**Positive:** Clear financial ownership; safer integrations.  
**Negative:** More cross-context events/commands.  
**Neutral:** Architecture pack must add explicit Payment context (URI-OWN-019).

## Affected Packs

- Insurance Domain
- Enterprise Architecture Views
- Foundation
- Integration Hub (payment connectors)

## Affected Contracts

- Billing obligation APIs/events
- Payment allocation APIs/events (ADR-029)
- Policy→Billing trigger (ADR-028)

## Migration or Remediation Notes

Update Architecture/Foundation docs that claim Billing owns allocation. Do not implement combined BillingPayment modules that share tables across concerns.

## Validation Criteria

- [ ] Separate modules/schemas for Billing vs Payment at minimum
- [ ] Allocation APIs owned by Payment
- [ ] Invoice/receivable APIs owned by Billing
- [ ] Commission and Collections not collapsed into Billing codepaths for M1+ financial work

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-011; INS-D-012
- ADR-028, ADR-029
- URI-OWN-018
- `insurance-domain/` financial contexts
