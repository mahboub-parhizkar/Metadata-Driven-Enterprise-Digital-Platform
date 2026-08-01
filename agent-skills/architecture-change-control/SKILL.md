# Architecture Change Control

## 1. Skill name

Architecture Change Control

## 2. Purpose

Produce ADR proposals only; never silently amend the freeze.

## 3. When to use

When implementation is blocked by architecture; `/propose-architecture-change`.

## 4. Required inputs

- Problem statement
- Blocking ADR/pack references

## 5. Authoritative architecture references

- ADR-014
- `controlled-revision-policy.md`
- Rule `14-architecture-change-control.mdc`

## 6. Preconditions

- Confirmed need is architectural (not a bug fix within baseline)

## 7. Step-by-step procedure

1. State problem and why baseline blocks.
2. List alternatives.
3. Draft ADR proposal (new doc / chat) — do not edit accepted ADR files.
4. List impacted contracts/packs.
5. State implementation must wait for acceptance.
6. STOP.

## 8. Required outputs

ADR proposal text + STOP.

## 9. Validation checklist

- [ ] No accepted ADR files modified
- [ ] No implementation of proposed change
- [ ] Hard boundaries called out

## 10. Prohibited actions

- Editing freeze verdicts
- Implementing the change 'ahead of ADR'
- Inventing approval signatures

## 11. Stop and escalation conditions

Always stop after proposal. Escalate to Architecture Council / human owner.

## 12. Example invocation

Propose ADR to authorize a real vehicle provider connector after certification.
