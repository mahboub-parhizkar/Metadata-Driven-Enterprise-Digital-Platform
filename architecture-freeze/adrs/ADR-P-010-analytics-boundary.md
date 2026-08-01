# ADR-P-010: Analytics Boundary

## Title

Analytics Boundary — Governed Data Products Only

## Status

Accepted

## Date

2026-07-29

## Context

Reporting, search, and analytics consumers need insurance and platform data. Direct SoR coupling or ad-hoc replica scraping creates unauthorized cross-service data access and unstable schemas.

## Problem

How do analytics and reporting consume operational data?

## Decision

Analytics and reporting consume **governed data products** (derived, versioned, rebuildable exports/projections). Analytical stores are **not** systems of record. Search/reporting indexes are derived and rebuildable.

## Decision Details

1. No cross-service SQL into operational SoR for analytics convenience (ADR-P-006).
2. Insurance Reporting APIs/events remain to be completed (URI-API-002) but must respect this boundary.
3. Semantic metric registry instantiation is BEFORE-PROD (URI-CTL-003); boundary still holds.
4. Hub evidence may inform recon analytics; it does not replace financial SoR.
5. PII minimization and tenant isolation apply to data products.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Live SoR mirroring without contracts | Fragility and security risk |
| Analytics writes back to SoR | Blurs ownership |
| Unbounded warehouse CDC from all tables | Ungoverned PII/tenancy risk |

## Consequences

**Positive:** Stable analytical contracts; SoR protected.  
**Negative:** Requires explicit product publication work.  
**Neutral:** Search engine product still open (URI-TECH-005).

## Affected Packs

- Enterprise Architecture Views
- Insurance Domain (reporting)
- Foundation / data principles

## Affected Contracts

- Data product contracts
- Reporting catalogues
- Metric registry (future)

## Migration or Remediation Notes

Replace report queries that hit foreign operational schemas with approved products. Document interim exemptions with expiry if unavoidable.

## Validation Criteria

- [ ] Analytics pipelines declare source data products
- [ ] No write path from analytics into domain SoR
- [ ] Tenant fields preserved in products

## References

- Architecture analytics views
- `insurance-domain` reporting sections (`14`)
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-010
