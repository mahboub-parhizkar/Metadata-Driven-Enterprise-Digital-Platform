# ADR-P-008: Identity Not Party

## Title

Identity User Is Not Business Party

## Status

Accepted

## Date

2026-07-29

## Context

Login principals (users, service accounts) differ from insurance Parties (persons/organizations with roles like policyholder, claimant, broker contact). Conflating them causes GDPR, broker, and audit errors. Snapshots of party data on policies/claims are copies, not live master substitutes without rules.

## Problem

How are Identity and Party related?

## Decision

**Identity ≠ Party.** Identity Platform owns authentication principals. Party (Insurance) owns business party master data. Linkage is **explicit** and governed — never implicit equality of user id and party id.

## Decision Details

1. A user may link to zero or more parties; a party may have zero or more linked users.
2. Service accounts are identities without being persons.
3. Policy/Claim party snapshots are copies for evidence; Party master remains authoritative for master attributes per insurance rules.
4. Authorization uses identity + tenant + resource policies; party roles inform domain authorization but do not replace identity.
5. IdP product is selectable (URI-TECH-004); this ownership split remains.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| User record is the Party | Breaks non-user parties and org parties |
| Party login without Identity Platform | Fragments authn |
| Implicit email matching as sole link | Unsafe and ambiguous |

## Consequences

**Positive:** Cleaner privacy and broker models.  
**Negative:** Requires linkage APIs and careful UX.  
**Neutral:** Tenancy model detail still open for brokers.

## Affected Packs

- Insurance Domain
- Enterprise Architecture Views
- Foundation / Security

## Affected Contracts

- Identity↔Party linkage APIs
- Snapshot semantics on Policy/Claim

## Migration or Remediation Notes

Remove code that uses `userId` as `partyId`. Document linkage in Party and Identity packs consistently.

## Validation Criteria

- [ ] Domain models keep separate IdentityRef and PartyId
- [ ] Tests cover party without user and user without party
- [ ] Snapshots do not silently write back to Party master without commands

## References

- Architecture + insurance Party/Identity sections
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-008
- INS-D-008
