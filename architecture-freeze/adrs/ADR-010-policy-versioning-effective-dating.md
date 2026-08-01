# ADR-010: Policy Versioning and Effective Dating

## Title

Policy Versioning and Effective Dating

## Status

Accepted

## Date

2026-07-29

## Context

Insurance Policy Administration must support terms, versions, and point-in-time truth for regulatory and customer journeys. Silent last-write-wins on policy state creates audit and legal risk. Proposal/Quote is not Policy (INS-D-005).

## Problem

Who owns Policy versioning/effective dating, and what concurrency model is forbidden?

## Decision

**Policy Administration owns** Policy, Term, Version, and Snapshot aggregates. Changes are explicit, effective-dated, and auditable. **No silent last-write-wins** on critical policy aggregates. Endorsement/Renewal/Cancellation own cases; Policy applies authorized results (ownership hedges tracked separately).

## Decision Details

1. Proposal/Quote conversion requests issuance; Policy owns issuance lifecycle events per ADR-030.
2. Snapshots are copies for evidence/journey use; they do not replace Party master or live Policy SoR incorrectly.
3. Future-dated and overlapping change conflict policy is BEFORE-PROD (URI-OWN-009); until then, implementations must not invent silent LWW.
4. Rating outputs are not invoices; Billing owns billed obligations (ADR-011, ADR-028).
5. Metadata activation effective dating is Runtime-owned and distinct from Policy term dating (ADR-020).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Silent LWW on Policy | Permanently disallowed for critical aggregates |
| Proposal owns Policy versions | Violates Proposal ≠ Policy |
| Document store without versions | Insufficient audit/effective dating |

## Consequences

**Positive:** Auditable policy history; clear SoR.  
**Negative:** More explicit case/apply flows for mid-term changes.  
**Neutral:** Endorsement module-vs-context hedges remain TRACKED.

## Affected Packs

- Insurance Domain
- Enterprise Architecture Views
- Foundation (consistency principles)

## Affected Contracts

- Policy version/term/snapshot model
- Issuance event ownership (ADR-030)
- Conflict policy (future ADR when URI-OWN-009 closes)

## Migration or Remediation Notes

Any UI or batch job that overwrites policy rows in place without versioning is a defect. Align Architecture language with Insurance Policy Administration ownership.

## Validation Criteria

- [ ] Policy updates create versions / effective-dated records, not silent overwrite
- [ ] Tests cover concurrent update rejection or explicit conflict handling
- [ ] Proposal aggregates never store authoritative Policy versions
- [ ] Audit can reconstruct policy state at time T

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-010
- Insurance Domain Policy Administration contexts
- ADR-030 Policy Issuance Event Ownership
- `architecture-freeze/deferred-capabilities.md` §7 (no silent LWW)
