# ADR-024: Shared Event Envelope v1

## Title

Shared Platform Event Envelope v1

## Status

Accepted

## Date

2026-07-29

## Context

Cross-pack consumers (Insurance, Hub, Studio, Runtime) need a common event wrapper. URI-API-005 flags missing shared envelope + catalogue. Hub currently has local envelopes; insurance references platform envelope needs.

## Problem

What common envelope wraps Kafka facts across packs?

## Decision

Adopt **Shared Event Envelope v1** for all cross-pack Kafka facts. Domain-specific payloads sit inside the envelope. A canonical event-name catalogue will refine names (URI-TERM-002) but must use this envelope. At-least-once delivery + idempotent consumers still apply (ADR-004).

## Decision Details

Minimum envelope fields (v1):

1. `eventId` — unique id for idempotency
2. `eventType` — canonical name
3. `eventVersion` — payload schema version
4. `occurredAt` — producer business time (UTC)
5. `producedAt` — emit time (UTC)
6. `tenantId` — required for tenant-scoped facts
7. `correlationId` / `causationId`
8. `producer` — service/system identifier
9. `payload` — typed business body
10. Optional: `subjectIds`, `partitionKey` hint, `sensitivity` tags

Rules: no raw secrets; PII minimized; Hub integration events and domain facts share the envelope even if payload types differ.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Per-pack incompatible envelopes | Breaks cross-pack consumers |
| CloudEvents-only without platform profile | May be used as inspiration but platform fields still required |
| Payload-only topics without envelope | Weak observability/idempotency |

## Consequences

**Positive:** Interoperable consumers; clearer tracing.  
**Negative:** Producers must migrate local formats.  
**Neutral:** Full catalogue of eventType names remains follow-on work.

## Affected Packs

- All packs producing/consuming Kafka facts

## Affected Contracts

- Event envelope JSON Schema / Avro (implementation choice later)
- Event type catalogue
- Outbox payload serialization

## Migration or Remediation Notes

Version topics or use envelope version field during migration. Prefer additive consumer compatibility. Align Hub local envelopes to v1.

## Validation Criteria

- [ ] New cross-pack events include required envelope fields
- [ ] Consumers reject/park events missing tenantId when required
- [ ] Contract tests validate envelope schema
- [ ] No secret material in envelope or payload fixtures

## References

- URI-API-005, URI-TERM-002
- ADR-004
- Insurance `00` §36; Hub event sections
- Decision register Priority-0 backlog
