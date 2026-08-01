# ADR-026: Tenant Context Contract v1

## Title

Tenant Context Contract v1

## Status

Accepted

## Date

2026-07-29

## Context

Tenant isolation (ADR-009 / ADR-P-007) requires a frozen propagation contract. URI-GAP-004 marks tenant-context contract as BLOCKING for cross-pack work. Public headers alone are untrusted.

## Problem

How is tenant context represented and propagated across HTTP, Kafka, and workflows?

## Decision

Adopt **Tenant Context Contract v1** defining required fields, trust boundaries, and propagation rules for REST, Kafka (via ADR-024), and Temporal Activity/workflow metadata.

## Decision Details

Required logical fields:

1. `tenantId` — mandatory on protected operations
2. Optional: `organizationId` (within tenant), `principalId`, `channel`, `locale`
3. `correlationId` for tracing

Propagation rules:

1. Edge gateway authenticates and establishes trusted context; downstream services do not trust raw client-supplied tenant alone.
2. Service-to-service calls propagate trusted context via platform propagation headers/tokens (exact header names in shared OpenAPI/security doc).
3. Kafka facts carry `tenantId` in envelope.
4. Temporal workflows/Activities include tenant in workflow business inputs/search attributes as appropriate — not as spoofable sole authz.
5. Missing tenant on protected ops → reject (ADR-025 codes).
6. Break-glass context must be explicit, time-limited, audited.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Tenant only in JWT without propagation profile | Inconsistent across Kafka/Temporal |
| Optional tenant on “internal” APIs | Creates isolation holes |
| Organization replaces tenant | Violates ADR-009 |

## Consequences

**Positive:** Implementable isolation across spine.  
**Negative:** Broker/insurer mapping still URI-TECH-008.  
**Neutral:** Header names can be finalized in shared security artifact without changing this decision.

## Affected Packs

- All packs

## Affected Contracts

- Propagation header/token profile
- Event envelope tenant field
- Gateway trust rules
- Error codes for missing tenant

## Migration or Remediation Notes

Instrument all protected endpoints. Add consumer filters requiring envelope tenantId. Document broker tenancy when URI-TECH-008 closes as an amendment to mapping examples, not to the boundary.

## Validation Criteria

- [ ] Protected REST tests cover missing tenant rejection
- [ ] Kafka contract tests require tenantId
- [ ] Activity calls propagate tenant to downstream REST
- [ ] Cross-tenant access attempts fail closed

## References

- URI-GAP-004
- ADR-009, ADR-P-007, ADR-024, ADR-025
- Implementation assumptions §4, §8
