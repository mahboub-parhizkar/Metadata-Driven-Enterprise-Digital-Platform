# ADR-P-006: Service-Owned Data

## Title

Service-Owned Data — No Cross-Service Database Access

## Status

Accepted

## Date

2026-07-29

## Context

Modular monolith and multi-service deployments both fail when teams share databases for convenience. Integration Hub inbound paths and analytics consumers are common violators if unconstrained.

## Problem

Who may read/write a database?

## Decision

**Each service (or bounded-context module with a designated data owner) owns its persistence.** **No cross-service direct database access.** Integration and composition occur via REST, Kafka, or Temporal Activities calling owners — never foreign SQL.

## Decision Details

1. Applies to Hub: never write domain tables (ADR-017).
2. Applies to AI Gateway: no domain DB writes (ADR-P-009).
3. Applies to Temporal Activities: no foreign JDBC.
4. Derived search/reporting stores are rebuildable projections, not back-doors into SoR writes.
5. Shared PostgreSQL **server** may host multiple databases/schemas; ownership boundaries still apply.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Shared enterprise schema | Coupling; unclear ownership |
| Read-only foreign SQL “just for reports” | Becomes de facto API; breaks evolution |
| Hub writes domain tables for speed | Permanently disallowed |

## Consequences

**Positive:** Independent evolution; clearer audits.  
**Negative:** More APIs/events for joins.  
**Neutral:** Modular monolith may use separate schemas per module in one deployable.

## Affected Packs

- All packs

## Affected Contracts

- Data ownership matrix
- Hub inbound/callback rules
- Analytics data-product contracts

## Migration or Remediation Notes

Replace foreign joins with owner APIs or governed data products. Treat discovered cross-DB access as severity defects.

## Validation Criteria

- [ ] CI/fitness can detect foreign schema dependencies where instrumented
- [ ] Hub code review checklist includes no domain datasource beans
- [ ] Reporting uses approved exports/products, not live SoR coupling for writes

## References

- `architecture/02`, `architecture/06`
- ADR-017
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-006
