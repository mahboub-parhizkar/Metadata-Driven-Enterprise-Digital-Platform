# ADR-016: Hub Connector Definition / Version / Instance

## Title

Connector Definition, Version, and Instance Separation

## Status

Accepted

## Date

2026-07-29

## Context

“Connector” is overloaded across packs. Insurance docs often say bare “connector”; Hub requires precise Definition / Version / Instance separation for safe upgrades, tenancy, and certification. Runtime Provider Registry must not be confused with Hub Connector Registry.

## Problem

How are connectors modeled in Integration Hub?

## Decision

Hub separates **Connector Definition**, **Connector Version**, and **Connector Instance** (HUB-D-004). Definitions describe capability type; versions pin implementation/mappings; instances bind tenant/environment configuration (by secret reference). Adopt Hub terminology in insurance integration docs (URI-TERM-010).

## Decision Details

1. Hub Connector Registry ≠ Metadata Runtime Provider Registry (MRT-D-007; URI-OWN-016).
2. Studio may author design-time connector/mapping metadata; Hub owns live execution registry (ADR-022).
3. Real connector versions require certification before production financial use (ADR-019).
4. Shared provider accounts are exception-only (URI-TECH-016 / DEF-HUB-003).
5. Path style follows Hub (`/connector-instances`, etc.), not divergent insurance sketches.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Single mutable connector record | Unsafe upgrades; poor tenancy |
| Runtime owns connectors | Wrong registry; Runtime owns metadata engines |
| Studio owns live instances | Violates Hub execution SoR |

## Consequences

**Positive:** Safe versioning and tenant binding.  
**Negative:** More entities to learn; docs must be updated.  
**Neutral:** Marketplace/SDK certification deferred (DEF-PLT-005).

## Affected Packs

- Integration Hub
- Insurance Domain (`12`)
- Product Studio
- Metadata Runtime (disambiguation only)

## Affected Contracts

- Connector Definition/Version/Instance APIs
- Glossary terms
- Studio→Hub metadata handoff OpenAPI

## Migration or Remediation Notes

Update insurance `12` to Hub terms and paths (URI-API-013, URI-TERM-010). Remove Mapping Runtime from Metadata Provider lists (URI-OWN-021).

## Validation Criteria

- [ ] APIs expose Definition/Version/Instance distinctly
- [ ] New docs use Hub connector terms
- [ ] Runtime Provider Registry docs exclude Hub connectors
- [ ] Instance configs reference secrets, not raw values (ADR-018)

## References

- `integration-hub/04`
- HUB-D-004
- URI-TERM-010, URI-OWN-016
- ADR-022
