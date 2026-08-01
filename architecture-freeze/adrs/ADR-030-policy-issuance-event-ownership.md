# ADR-030: Policy Issuance Event Ownership

## Title

Policy Issuance Event Ownership

## Status

Accepted

## Date

2026-07-29

## Context

`PolicyIssuanceRequested` was dual-listed under Proposal and Policy catalogues (URI-OWN-003), blocking clean issuance implementation. Proposal/Quote ≠ Policy must be preserved.

## Problem

Which context owns which issuance-related events?

## Decision

Event ownership split:

**Proposal context owns:**

- `QuoteAccepted`
- `ProposalConverted` (and equivalent proposal-side conversion facts)

**Policy context owns:**

- `PolicyIssuanceRequested`
- `PolicyIssued`
- `PolicyIssuanceRejected`

Proposal may command/request issuance, but **Policy owns issuance request/result facts** after accepting responsibility for the Policy aggregate lifecycle. Proposal must not emit `PolicyIssued`.

## Decision Details

1. Typical flow: Proposal conversion fact/command → Policy starts issuance → Policy emits `PolicyIssuanceRequested` (if async) → `PolicyIssued` or `PolicyIssuanceRejected`.
2. Exact command vs event between Proposal→Policy may use REST command + Policy outbox events; ownership of the three Policy events remains Policy.
3. Billing trigger consumes `PolicyIssued` (ADR-028).
4. Catalogue docs (insurance `11`) must remove dual listing.
5. Names may be catalogued under ADR-024 envelope without changing owners.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Proposal owns `PolicyIssuanceRequested` | Dual ownership; confuses Policy SoR |
| Single `PolicyIssued` from Proposal | Violates Proposal ≠ Policy |
| Hub emits issuance events | Wrong boundary |

## Consequences

**Positive:** Clears OWN-003; clear consumers.  
**Negative:** Catalogue edits required across insurance docs.  
**Neutral:** Underwriting gates may sit between conversion and issuance without changing owners.

## Affected Packs

- Insurance Domain (Proposal, Policy, Billing consumers)

## Affected Contracts

- Event catalogues in insurance `11`
- Proposal→Policy issuance command API
- Billing consumer bindings

## Migration or Remediation Notes

Deduplicate catalogue entries. Update consumers listening to Proposal for `PolicyIssuanceRequested` to Policy topics.

## Validation Criteria

- [ ] Only Policy producer publishes the three Policy issuance events
- [ ] Proposal tests publish conversion/acceptance facts only
- [ ] Catalogue grep shows single owner per event type
- [ ] Billing binds to PolicyIssued from Policy

## References

- URI-OWN-003
- ADR-028, ADR-024
- INS-D-005
- Insurance `05`/`06`/`11`
