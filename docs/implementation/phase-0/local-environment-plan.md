# Local Environment Plan

## Goal

Reproducible local spine via Docker Compose (ADR-P-011). **Do not create Compose files in this planning task.**

## Planned services

| Service | Purpose | Phase 0 |
|---|---|---|
| PostgreSQL | Authoritative DB (per-service DB or schemas) | Required |
| Kafka (+ ZooKeeper/KRaft as chosen later) | Event bus | Required |
| Redis | Non-authoritative cache | Required |
| Temporal (+ UI) | Optional profile | Optional — not required for Phase 0 exit if unused |
| Object storage simulator (e.g. MinIO) | Package bytes | Recommended for Runtime |
| App containers | Studio/Runtime/Hub/Insurance-Core | After skeletons |

## Rules

- No production secrets; simulator credentials by reference/local vault files gitignored
- Domain vs Hub Temporal namespaces representable if Temporal enabled (ADR-023)
- Healthchecks documented
- Compose lives at `deploy/compose/` when scaffolded

## Exit evidence

`compose up` brings spine; apps can connect; documented in runbook snippet (docs only until scaffold).
