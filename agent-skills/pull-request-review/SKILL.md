# Pull Request Review

## 1. Skill name

Pull Request Review

## 2. Purpose

Prepare or review PR evidence against Definition of Done and checklists.

## 3. When to use

`/prepare-pull-request` and human PR review.

## 4. Required inputs

- Branch
- Traceability artifact

## 5. Authoritative architecture references

- `pull-request-checklist.md`
- `definition-of-done.md`
- ADR-014

## 6. Preconditions

- Implementation claimed complete for story

## 7. Step-by-step procedure

1. Verify authorizing ADR in PR body.
2. Verify DoD items.
3. Verify no architecture-freeze normative edits.
4. Verify no gated capabilities.
5. Verify tests + fitness evidence.
6. Recommend compliance review command before merge.

## 8. Required outputs

PR package + checklist status.

## 9. Validation checklist

- [ ] Traceability complete
- [ ] DoD satisfied
- [ ] Secrets absent
- [ ] Scope intact

## 10. Prohibited actions

- Merging without gates
- Mixing architecture ADR amendments with feature code silently

## 11. Stop and escalation conditions

Stop merge recommendation if DoD or scope fails.

## 12. Example invocation

Prepare PR for Proposal→VerifyVehicle simulator story.
