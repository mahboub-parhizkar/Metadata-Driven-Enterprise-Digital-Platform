# Branch and Worktree Strategy

Aligned with ADR-014.

## Rules

1. **No direct changes on `main`.**
2. One scoped branch or git worktree per agent / story.
3. Short-lived branches; delete after merge or abandon cleanup.
4. Explicit file ownership listed in the story plan.
5. No force push to shared remote branches.
6. No unrelated refactoring.
7. No modification of frozen architecture normative files during implementation.
8. Merge only after quality gates + human merge authority.

## Branch naming

```text
feat/adr-031-<short-scope>
fix/adr-031-<short-scope>
chore/adr-031-<short-scope>
docs/control-pack-<short-scope>    # control-pack docs only
adr/proposal-<nnn-or-slug>         # ADR proposal branches only (no feature code)
```

Examples:

- `feat/adr-031-verify-vehicle-simulator`
- `feat/adr-031-proposal-apply-verify-outcome`
- `feat/adr-031-form-runtime-provider`

## Worktree isolation

- Prefer separate worktrees when multiple agents run concurrently.
- Do not share dirty worktrees across agents.
- Shared files (root configs) require branch-owner serialization.

## Merge order (typical ADR-031 vertical)

1. Shared contracts / platform foundations (tenant, error, envelope, outbox libs)
2. Metadata Runtime package + Form/Rule providers
3. Integration Hub VerifyVehicle simulator
4. Product Studio publish handoff (can parallelize carefully with Runtime contracts)
5. Proposal/Quote domain apply + journey wiring
6. Compose/CI quality gate enablement

Adjust only with dependency justification; never merge gated modules “early.”

## Shared-file restrictions

Serialize changes to: root build files (when they exist), Compose, shared libraries, `AGENTS.md`, control-pack docs, OpenAPI aggregates.

## Conflict process

1. Stop both agents.
2. Branch owner decides ownership split or rebase strategy.
3. No history rewrite on shared remotes.

## Abandoned-agent cleanup

- Mark branch abandoned in PR/description.
- Close PR; delete remote branch after owner confirmation.
- Do not leave partial gated features on long-lived branches.
