# ADR-003: REST and OpenAPI Contract Standard

## Title

REST + OpenAPI as Synchronous Contract Standard

## Status

Accepted

## Date

2026-07-29

## Context

The platform communication spine separates synchronous commands/queries from asynchronous facts and workflow coordination. Consumers include UI shells, domain modules, Temporal Activities, Hub callers, and approved AI tools. Without a single sync contract style, packs diverge into ad-hoc RPC and undocumented endpoints.

## Problem

What standard governs all synchronous APIs across platform and domain services?

## Decision

All synchronous APIs use **REST with OpenAPI** as the contract standard. This includes Temporal Activity I/O boundaries and approved AI tool invocations that perform side-effecting or SoR-affecting calls. GraphQL/gRPC are not baseline sync standards.

## Decision Details

1. Public and internal sync APIs are described in versioned OpenAPI documents.
2. Temporal Activities call owning services via REST; Activities do not embed business SoR writes.
3. AI Gateway tools that mutate or query SoR use the same OpenAPI-governed endpoints (or explicitly approved tool wrappers over them).
4. Hub API base path for Integration Hub is `/api/integration-hub/v1`.
5. Contract tests and consumer-driven checks bind to OpenAPI, not informal wiki sketches.
6. Async facts remain Kafka events (ADR-004); they are not modeled as REST resources.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| gRPC-first | Extra toolchain for first vertical; not required by packs |
| GraphQL platform-wide | Poor fit for command-heavy domain/Hub operations |
| Undocumented internal REST | Breaks cross-pack governance and agent delivery |

## Consequences

**Positive:** Uniform client generation, clearer Hub↔domain binding, testable contracts.  
**Negative:** Some chatty UI cases may need BFF later (out of scope).  
**Neutral:** Event catalogue remains a separate shared contract (ADR-024).

## Affected Packs

- All six architecture packs
- Shared platform contracts (future)

## Affected Contracts

- OpenAPI catalogues per service
- Hub `10` API catalogue
- Studio↔Runtime and Studio↔Hub handoff OpenAPIs
- Temporal Activity HTTP client contracts

## Migration or Remediation Notes

Informal path sketches (e.g. insurance `12` vs Hub `10`) must converge to Hub OpenAPI as source of truth for connector paths (URI-API-013). New endpoints without OpenAPI are defects.

## Validation Criteria

- [ ] Every sync service publishes OpenAPI in repo
- [ ] Temporal Activities invoke REST only for SoR I/O
- [ ] AI tools do not bypass OpenAPI-governed domain/Hub APIs
- [ ] Contract tests fail on breaking undocumented changes

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-003
- ADR-P-003 Communication Spine
- `integration-hub/10` API catalogue
- `architecture-freeze/implementation-assumptions.md` §3
