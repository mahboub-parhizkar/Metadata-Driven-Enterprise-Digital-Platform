# ADR-012: Business Audit versus Technical Logging

## Title

Business Audit versus Technical Logging

## Status

Accepted

## Date

2026-07-29

## Context

Regulated insurance operations require reconstructable business evidence (who approved what, when a policy term changed, break-glass access). Technical logs (stdout, OTel traces, app logs) are necessary for ops but are not a substitute for business audit.

## Problem

How are business audit and technical logging separated?

## Decision

**Business audit is first-class** and distinct from technical logging. Logs and traces **are not** the business audit trail. An Audit Service (platform) owns business audit records; pack API materialization remains BEFORE-PROD (URI-API-007) but the separation principle is frozen now. Hub evidence supports integration reconciliation and does not replace domain financial or policy audit truth.

## Decision Details

1. Business-significant state transitions emit/store audit records with actor, tenant, reason, correlation ids.
2. Technical logs must not be the only evidence for approvals, break-glass, or SoR changes.
3. Telemetry must not leak secrets or unnecessary PII.
4. Regulatory Evidence context packages regulatory evidence; distinct from Hub integration evidence and Metadata packages.
5. Retention/SIEM products remain open (URI-CTL-001); principles still apply.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| “Logs are enough for audit” | Non-durable, non-queryable as SoR evidence |
| Hub evidence as policy audit | Wrong ownership; integration ≠ business audit |
| Single sink for logs and audit | Confuses retention, access, and legal hold |

## Consequences

**Positive:** Clear compliance posture; safer ops practices.  
**Negative:** Extra instrumentation until Audit Service pack exists.  
**Neutral:** Implementers may use interim audit tables per service if queryable and tenant-scoped, pending platform Audit APIs.

## Affected Packs

- Foundation
- Enterprise Architecture Views
- Insurance Domain
- Integration Hub (evidence vs audit)
- All services

## Affected Contracts

- Future Audit Service API pack
- Correlation / tenant fields on audit records
- Break-glass audit requirements (ADR-009)

## Migration or Remediation Notes

Do not delete technical logs assuming audit exists. When Audit Service lands, migrate interim audit stores via governed cutover; keep historical business audit queryable.

## Validation Criteria

- [ ] Critical SoR transitions have audit records independent of log files
- [ ] Break-glass paths produce business audit entries
- [ ] Log pipelines are not referenced as sole compliance evidence in runbooks
- [ ] Hub evidence APIs are not used as Policy/Billing audit SoR

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-012
- `architecture-freeze/implementation-assumptions.md` §9
- URI-API-007
- Insurance security/audit packs
