# Shared Event Envelope v1
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-012  
Owner: Enterprise Platform Architect  
Schema: [`shared-event-envelope-v1.schema.json`](./shared-event-envelope-v1.schema.json)  

---

## 1. Purpose

Defines the single Kafka / platform event envelope for Architecture v1.0 across Product Studio, Metadata Runtime, Integration Hub, Insurance Domain, and shared platform services.

Closes URI-API-005 directionally with a freeze-ready contract. Event *type names* are governed by [`../event-name-map.md`](../event-name-map.md).

---

## 2. Envelope Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `eventId` | string (UUID) | Yes | Globally unique event instance id. Producer-generated. Idempotency key for consumers when combined with consumer group processing rules. |
| `eventType` | string | Yes | Canonical event name (for example `PackageRegistered`). No legacy aliases in new emits. |
| `eventVersion` | string | Yes | Envelope-compatible payload schema version for this `eventType`. SemVer string recommended (`1.0.0`). |
| `occurredAt` | string (date-time) | Yes | UTC instant when the fact occurred in the producer. |
| `tenantId` | string | Yes* | Tenant isolation key. *Required for tenant-scoped facts. Platform-global facts may omit only when `platformScope` is set and governance allows. |
| `platformScope` | string | No | Explicit non-tenant or multi-tenant platform scope token (for example `platform`, `ops`). Mutually exclusive with ordinary tenant business facts; see §4. |
| `aggregateType` | string | Yes | Aggregate or resource type that owns the fact (for example `MetadataPackage`, `IntegrationOperation`, `Policy`). |
| `aggregateId` | string | Yes | Identifier of the aggregate/resource instance. |
| `aggregateVersion` | integer / string | Yes | Producer aggregate version or monotonic revision used for ordering and optimistic concurrency hints. Integer preferred; string allowed for opaque versions. |
| `correlationId` | string | Yes | End-to-end correlation across REST → outbox → Kafka → consumers → Temporal. |
| `causationId` | string | No | Immediate cause (`eventId` or command id). Recommended for chains. |
| `classification` | string | Yes | Data classification label for handling/retention (for example `internal`, `confidential`, `restricted`). |
| `payload` | object | Yes | Event-specific body. **Must use `payload`, never `data`.** |

Optional producer extensions (non-breaking if ignored by consumers):

| Field | Type | Notes |
|---|---|---|
| `producer` | string | Logical service name (for example `metadata-runtime`). |
| `actor` | object | `{ "actorType", "actorId" }` snapshot; not a security boundary. |
| `effectiveAt` | string (date-time) | Business effective time when distinct from `occurredAt`. |
| `eventNamespace` | string | Optional pack namespace; does not replace `eventType`. |

---

## 3. Example

```json
{
  "eventId": "8f3c2a1e-4b5d-6e7f-8091-a2b3c4d5e6f7",
  "eventType": "PackageRegistered",
  "eventVersion": "1.0.0",
  "occurredAt": "2026-07-29T12:00:00.000Z",
  "tenantId": "ten_001",
  "aggregateType": "MetadataPackage",
  "aggregateId": "pkg_001",
  "aggregateVersion": 1,
  "correlationId": "corr_abc123",
  "causationId": "cmd_pub_001",
  "classification": "internal",
  "payload": {
    "packageId": "pkg_001",
    "semanticVersion": "1.0.0",
    "artifactHash": "sha256:…",
    "packageType": "FORM"
  }
}
```

---

## 4. Tenant Validation Rules

1. Every tenant-scoped producer **must** set `tenantId` to the trusted tenant from Tenant Context (not from an untrusted public header alone).
2. Consumers **must** reject events that lack `tenantId` unless an approved `platformScope` exception applies.
3. Consumers **must not** apply a tenant-scoped event to a different tenant’s aggregates.
4. Support/break-glass processing must preserve original `tenantId` on the business fact; support session ids belong in audit/context, not as tenant substitution.
5. Cross-tenant fan-out is forbidden without an explicit governed multi-tenant product and separate events per tenant where required.

---

## 5. Versioning Rules

1. `eventVersion` versions the **payload schema** for a given `eventType`, not the envelope document version.
2. Envelope document version is this contract (`shared-event-envelope-v1`); breaking envelope changes require `shared-event-envelope-v2`.
3. Additive optional payload fields are compatible within the same major `eventVersion`.
4. Removing/renaming payload fields or changing semantics requires a new major `eventVersion` and consumer compatibility tests.
5. `eventType` renames are incompatible; use [`../event-name-map.md`](../event-name-map.md) and dual-publish only under Architecture Council approval.

---

## 6. Outbox Rules

1. Prefer transactional outbox (ADR-004): aggregate state change and outbox row commit atomically.
2. Outbox publishers must copy envelope fields faithfully; they must not invent a second `eventId`.
3. At-least-once delivery is assumed; duplicates are expected.
4. Ordering is best-effort per partition key; consumers must tolerate reordering unless a stronger contract is documented for that topic.

**Recommended partition key:** `{tenantId}:{aggregateType}:{aggregateId}` unless the owning catalogue specifies otherwise.

---

## 7. Idempotency Rules

1. Consumers must treat `eventId` as the primary deduplication key (per consumer durable store).
2. Where business uniqueness differs (for example operation id), consumers should also enforce business-level idempotency.
3. Reprocessing a duplicate must not double-apply side effects.
4. Producers must not reuse `eventId` for different facts.

---

## 8. Sensitive Data Rules

1. Envelope and payload must not contain raw secrets, credentials, session tokens, or private keys.
2. Minimize PII; prefer tokens/references. Classification must reflect residual sensitivity.
3. Integration Evidence references belong in payload as references/ids, not full provider payloads, unless an approved evidence topic contract says otherwise.
4. Technical logs correlating events must not dump restricted payloads.

---

## 9. Producer / Consumer Obligations

| Role | Obligations |
|---|---|
| Producer | Emit Canonical `eventType`; validate schema; set correlation; outbox; classification |
| Consumer | Idempotent; tenant-safe; ignore unknown optional fields; fail poison messages to quarantine policy |
| Schema governance | Register payload schemas; compatibility checks before release |

---

## 10. Non-Goals

- This envelope is not a command bus contract.
- Temporal workflow payloads may carry a subset for signals but REST Activity I/O remains OpenAPI.
- Hub-local diagnostic envelopes must not fork a competing public contract; Hub public integration events use this envelope.
