# ADR-014: Cursor Agent and Branch Governance

## Title

Cursor Agent and Branch Governance

## Status

Accepted

## Date

2026-07-29

## Context

Delivery is expected to use Cursor/agent-assisted development. Freeze decisions, ownership matrices, and deferred capabilities must not be silently rewritten by agents during feature work. Architecture change control remains with Architecture Council.

## Problem

How do agent-assisted changes interact with the architecture freeze?

## Decision

**Freeze decisions must not be silently altered by agents.** Agents may implement against the baseline, fix defects, and refine compatible documentation, but incompatible architecture changes require explicit ADR amendment and governance review. Contradictory code is a defect unless an approved exception exists.

## Decision Details

1. Binding sources: architecture packs + `architecture-freeze/` registers and ADRs.
2. Agents must not reclassify BLOCKING unresolved items as deferred to bypass gates.
3. Branch discipline: architecture-affecting PRs call out ADR IDs; do not “fix forward” by editing freeze verdicts without review.
4. Compatible refinements (clarifications, non-semantic doc fixes) allowed with owner awareness.
5. Incompatible changes require ADR update + Architecture Council review (freeze summary §9).
6. Secrets must never be committed; agents must follow secrets-by-reference (ADR-018).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Agents freely rewrite architecture | Destroys freeze meaning |
| Freeze docs immutable forever | Blocks controlled evolution |
| Code as only SoT | Diverges from governed packs |

## Consequences

**Positive:** Protects baseline; clearer PR review.  
**Negative:** Some agent suggestions need human architecture review.  
**Neutral:** Refine status on this ADR as tooling/hooks mature.

## Affected Packs

- All packs
- Delivery / contribution guidelines

## Affected Contracts

- Freeze change-control process
- PR checklist referencing ADR IDs
- Unresolved Items / Deferred registers integrity

## Migration or Remediation Notes

If an agent changed freeze meaning without ADR: revert or open formal ADR amendment. Add repo hooks/rules as needed without changing this decision’s intent.

## Validation Criteria

- [ ] PRs changing `architecture-freeze/` decision meaning include ADR IDs and rationale
- [ ] BLOCKING URIs not moved to deferred without Council exception
- [ ] Implementation assumptions list agent delivery under this ADR
- [ ] Reviewers reject silent ownership flips in packs

## References

- `architecture-freeze/architecture-freeze-summary.md` §9
- `architecture-freeze/implementation-assumptions.md` §2
- `architecture-freeze/architecture-decision-register.md` §4 ADR-014
