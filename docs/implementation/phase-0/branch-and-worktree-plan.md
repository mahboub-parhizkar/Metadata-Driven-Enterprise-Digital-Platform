# Phase 0 Branch and Worktree Plan

## Branch set

| Branch | Owner role | Files owned | Prerequisites | Parallel? |
|---|---|---|---|---|
| `feature/p0-repository-foundation` | Repository Foundation Agent | `backend/**` skeleton, `frontend/**` shell, root build | Human plan approval | First — serial |
| `feature/p0-shared-contracts` | Shared Contracts Agent | `contracts/**`, `backend/platform-shared-contracts/**` | foundation merged | After foundation |
| `feature/p0-tenant-context` | Tenant and Security Agent | `backend/platform-tenant-context/**` | shared-contracts | After contracts |
| `feature/p0-persistence-migrations` | Persistence Agent | `**/db/migration/**`, migration config | **Migration tool approved** | Blocked until decision |
| `feature/p0-kafka-outbox` | Kafka and Outbox Agent | `backend/platform-outbox/**` | persistence | After persistence |
| `feature/p0-openapi-swagger` | OpenAPI Agent | `contracts/openapi/**`, swagger wiring | shared-contracts | Parallel with tenant |
| `feature/p0-test-foundation` | Testing Foundation Agent | test harness | persistence | After persistence |
| `feature/p0-observability` | Observability Agent | `backend/platform-observability/**` | foundation | Parallel |
| `feature/p0-architecture-fitness` | Architecture Compliance Reviewer | `tests/architecture-fitness/**` | foundation | Parallel |
| `feature/p0-local-environment` | Repository Foundation Agent | `deploy/compose/**` | foundation | Parallel |
| `feature/p0-ci-gates` | Testing + Merge Authority | CI workflows | test + fitness + openapi | Last |

## Protected shared files

`backend/pom.xml`, parent BOM, `AGENTS.md`, Control Pack rules, Compose root — serialize via branch owner.

## Worktrees

One worktree per active agent. Foreground agents for first scaffolding stories (`p0-repository-foundation`, `p0-shared-contracts`).

## Integration branch policy

Prefer PR → `main` after gates. Optional `integration/p0` only if human requests; no long-lived agent dumps.

## Conflict resolution

Stop agents → branch owner decides → no force-push to shared remotes.

## Review requirements

Architecture Compliance Reviewer on fitness/boundaries; Security on tenant; Human Merge Authority always.

## Background agents

Allowed for review/test evidence after plans exist — not for first scaffold or architecture edits.
