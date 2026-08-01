# Cursor Implementation Control Pack v1.0

## Purpose

This pack governs **AI-assisted and human implementation work** for the Metadata-Driven Enterprise Digital Platform. It does **not** redefine architecture. It constrains agents, branches, reviews, and delivery so that only the authorized ADR-031 first vertical (and required foundations) is implemented against the frozen baseline.

## Architecture baseline

```text
Architecture: Enterprise Platform Architecture v1.0
Domain Architecture: Insurance Domain Architecture v1.0
Freeze Date: 2026-08-01
Freeze Pack Revision: 1.4.0
Status: Accepted with Controlled Revision Expectation
```

Sources: `architecture-freeze/architecture-freeze-summary.md`,  
`architecture-freeze/final-architecture-freeze-report.md`.

## Authorized scope

**Only** ADR-031 First Vertical and required foundations:

- Motor Proposal / Quote
- Product Studio foundations required for the vertical
- Metadata Runtime foundations required for the vertical
- Form Runtime Provider
- Rule / Decision Runtime Provider
- Integration Hub foundations required for the vertical
- VerifyVehicle canonical Integration Operation
- VerifyVehicle Provider Simulator
- Shared platform foundations required for that path

Production Policy / Billing / Payment / Claims and **real** provider connectors remain gated.  
See `implementation-authorization.md` and `authorized-scope-matrix.md`.

## File structure

```text
AGENTS.md
.cursor/rules/          # modular .mdc governance rules
.cursor/commands/       # invocable agent commands
agent-skills/           # repository playbooks (plain Markdown)
docs/implementation-control/  # this pack
architecture-freeze/    # binding architecture (do not edit during implementation)
```

## How Rules work

Cursor rules under `.cursor/rules/` inject mandatory constraints:

- **Always-apply:** baseline, scope, precedence, ownership, git/agent, change control, stop conditions (`00`–`03`, `13`–`15`).
- **Path-scoped:** Studio, Runtime, Hub, Proposal/Quote, API/events, persistence, security, Kafka/Temporal, testing (`04`–`12`) using **planned** globs until modules exist.

Rules reference ADRs and contracts; they do not copy full architecture packs.

## How Commands work

Invoke from Cursor (e.g. `/architecture-context`). Each command:

- reads control-pack and freeze sources;
- produces structured output;
- states whether code modification is allowed (usually **NO** for planning/review).

## How Skills are used

`agent-skills/*/SKILL.md` are playbooks referenced by rules and commands. Agents should read the relevant skill before executing the procedure. They are not a separate binary loader — plain Markdown in-repo.

## How an Agent starts a task

1. Read `AGENTS.md`
2. Run `/architecture-context`
3. Run `/verify-authorized-scope`
4. Run `/plan-implementation-story`
5. Human reviews the plan
6. Create scoped branch or worktree
7. Implement only authorized scope
8. Run quality gates (`/run-quality-gates`)
9. Run architecture compliance review
10. Prepare pull request (`/prepare-pull-request`)

## How a human reviews a task

- Confirm authorization result and ADR citations.
- Review plan against `adr-031-delivery-boundary.md`.
- Run `/review-architecture-compliance` (and focused reviews as needed).
- Enforce `definition-of-done.md` and `pull-request-checklist.md`.
- Reject gated capability creep and architecture-file edits in feature PRs.

## How architecture changes are proposed

Use `/propose-architecture-change` → ADR proposal only → stop.  
Do not mix freeze amendments into feature implementation. See ADR-014 and `controlled-revision-policy.md`.

## How scope violations are handled

Stop per `stop-and-escalation-policy.md`. Do not “temporarily” implement gated work. Re-scope or obtain a new authorizing ADR.

## What must happen before implementation starts

- Formal baseline understood (Freeze Pack 1.4.0 / binding date 2026-08-01).
- Control pack dry-run completed (`dry-run-scenarios.md`).
- Phase-0 readiness checklist reviewed (`phase-0-readiness-checklist.md`).
- Human approval of the first implementation plan.
- Scoped branch/worktree created — **no direct `main` edits**.

**Status after control pack creation / planning:** superseded by Phase 0 Planning Authorization.

**Current status:** Control Pack **Accepted**; Phase 0 plan **Approved for scaffolding**; Flyway **ADR-034 Accepted**.  

```text
READY TO BEGIN PHASE-0 SCAFFOLDING
```

ADR-031 business implementation remains gated until Phase 0 Exit Gate. See `docs/implementation/phase-0/phase-0-planning-authorization.md`.
