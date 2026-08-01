# Agent Operating Model

## Roles

| Role | Responsibility |
|---|---|
| Foreground agent | Interactive Cursor agent for planning, dry-runs, and tightly scoped stories; primary for first dry run and initial controlled stories |
| Background agent | Optional for long reviews/tests after plans exist; must use same branch ownership rules; not for architecture amendments |
| Human reviewer | Reviews plans, PRs, scope classification; rejects gated creep |
| Architecture owner | Architecture Council / Enterprise Platform Architect; accepts ADRs and freeze revisions |
| Branch owner | Human accountable for a branch/worktree; assigns file ownership to agents |
| Integration owner | Hub module owner for VerifyVehicle/simulator changes |
| Quality reviewer | Enforces DoD, contract tests, fitness functions |
| Security reviewer | Tenant isolation, secrets, logging |
| Merge authority | Human only; merge to `main` after gates |

## Recommendations

1. **First dry run and first controlled stories: foreground agents only.**
2. One agent per scoped branch/worktree.
3. Planning commands (`/architecture-context`, `/verify-authorized-scope`, `/plan-implementation-story`) before any code agent.
4. Background agents may run compliance review or test evidence gathering — not scope expansion.
5. Architecture change proposals use a dedicated agent session that **stops after ADR draft**.

## Interaction rules

- Agents must cite ADR-031 (or other authorizing ADR) in plans and PRs.
- Agents must not invent countersignatures or close BEFORE-PROD items.
- Conflicts between agents → branch owner pauses both; no force-push resolution.

See also: ADR-014, `branch-and-worktree-strategy.md`.
