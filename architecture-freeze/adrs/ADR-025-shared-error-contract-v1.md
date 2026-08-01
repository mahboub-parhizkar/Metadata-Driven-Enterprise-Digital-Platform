# ADR-025: Shared Error Contract v1

## Title

Shared Error Contract v1

## Status

Accepted

## Date

2026-07-29

## Context

API clients across Studio, Runtime, Hub, and Insurance need stable error semantics. URI-API-006 flags missing shared error contract; Hub has local error shapes.

## Problem

How are synchronous API errors represented consistently?

## Decision

Adopt **Shared Error Contract v1** for REST/OpenAPI error responses across platform and domain services. Transport remains HTTP status codes; body uses a common problem structure suitable for OpenAPI components.

## Decision Details

Minimum error body fields (v1):

1. `code` — stable machine-readable error code (namespaced, e.g. `hub.connector.not_found`)
2. `message` — human-readable, safe for operators (no secrets)
3. `correlationId` — ties to logs/traces
4. `tenantId` — when applicable/safe
5. `details` — optional structured causes/fields
6. `retryable` — boolean hint where known
7. `timestamp`

Rules:

- Prefer RFC 7807-inspired shape if implemented (`type`/`title`/`status` may map alongside `code`).
- Validation failures list field errors in `details`.
- Authn/authz failures do not leak whether a cross-tenant resource exists beyond policy.
- Hub and domain map internal exceptions to this contract at API edges.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Free-form string errors only | Breaks clients |
| Per-pack incompatible problem types | Blocks shared UI/gateway handling |
| Throwing raw stack traces to clients | Security/noise risk |

## Consequences

**Positive:** Uniform client handling; better supportability.  
**Negative:** Requires error-code registries per pack.  
**Neutral:** Exact OpenAPI component file is implementation follow-on.

## Affected Packs

- All API-producing packs

## Affected Contracts

- OpenAPI `components.schemas.Error` (shared)
- Error code catalogues per pack
- Gateway error mapping

## Migration or Remediation Notes

Wrap existing Hub/insurance local errors behind converters. Keep old fields temporarily only if versioned and documented.

## Validation Criteria

- [ ] OpenAPI docs reference shared error schema
- [ ] 4xx/5xx sample responses include `code` and `correlationId`
- [ ] Contract tests reject secret-bearing messages in fixtures
- [ ] Tenant isolation errors do not leak cross-tenant data

## References

- URI-API-006
- ADR-003
- Hub `10` local errors
- Insurance `00` §36
