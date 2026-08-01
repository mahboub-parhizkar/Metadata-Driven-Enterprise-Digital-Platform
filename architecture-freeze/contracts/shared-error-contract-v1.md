# Shared Error Contract v1
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-013  
Owner: Enterprise Platform Architect  
Schema: [`shared-error-contract-v1.schema.json`](./shared-error-contract-v1.schema.json)  

---

## 1. Purpose

Defines the single synchronous API error shape for Architecture v1.0 REST APIs (including Temporal Activity HTTP boundaries and approved tool APIs).

Based on RFC 7807 Problem Details with platform extensions. Closes URI-API-006.

**Canonical machine code field is `errorCode`.** Competing fields such as top-level `code`, nested `error.code`, or insurance-only `{ error: { code } }` wrappers must not be emitted by new v1.0 services.

---

## 2. Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | string (URI) | Yes | Stable problem type URI identifying the problem class. |
| `title` | string | Yes | Short, human-readable summary of the problem type. |
| `status` | integer | Yes | HTTP status code. |
| `errorCode` | string | Yes | **Canonical** stable machine-readable code (for example `PACKAGE_NOT_FOUND`). |
| `detail` | string | No | Occurrence-specific human-readable explanation safe for the caller. |
| `instance` | string (URI) | No | URI reference identifying this specific occurrence (often the request path). |
| `requestId` | string | No | Gateway/service request id for support. |
| `correlationId` | string | Yes | End-to-end correlation id. |
| `retryable` | boolean | Yes | Whether the client may retry with backoff under idempotency rules. |
| `fieldErrors` | array | No | Field-level validation problems. |

### fieldErrors[]

| Field | Type | Required | Description |
|---|---|---|---|
| `field` | string | Yes | JSON path or field name (for example `semanticVersion`). |
| `code` | string | Yes | Field-level machine code (for example `INVALID_FORMAT`). |
| `message` | string | Yes | Human-readable field message. |

---

## 3. Media Type

```text
Content-Type: application/problem+json
```

Clients must accept `application/problem+json` and may also accept `application/json` carrying the same schema during migration.

---

## 4. Example

```json
{
  "type": "https://platform.local/problems/package-not-found",
  "title": "Package Not Found",
  "status": 404,
  "errorCode": "PACKAGE_NOT_FOUND",
  "detail": "No MetadataPackage exists for packageId=pkg_missing.",
  "instance": "/api/metadata-runtime/v1/packages/pkg_missing",
  "requestId": "req_01HZX…",
  "correlationId": "corr_abc123",
  "retryable": false,
  "fieldErrors": []
}
```

Validation example:

```json
{
  "type": "https://platform.local/problems/validation-failed",
  "title": "Validation Failed",
  "status": 400,
  "errorCode": "VALIDATION_FAILED",
  "detail": "One or more fields failed validation.",
  "instance": "/api/product-studio/v1/publication-requests",
  "requestId": "req_01HZY…",
  "correlationId": "corr_def456",
  "retryable": false,
  "fieldErrors": [
    {
      "field": "semanticVersion",
      "code": "INVALID_FORMAT",
      "message": "semanticVersion must be SemVer MAJOR.MINOR.PATCH."
    }
  ]
}
```

---

## 5. errorCode Rules

1. `errorCode` is required on every error response for protected platform APIs.
2. Do **not** emit a sibling top-level `code` that duplicates or competes with `errorCode`.
3. Do **not** nest business errors as `{ "error": { "code": "…" } }` in new APIs.
4. `errorCode` values are UPPER_SNAKE_CASE and stable across releases within a major API version.
5. HTTP `status` conveys transport class; `errorCode` conveys precise platform meaning.
6. Field-level `fieldErrors[].code` is scoped to validation and must not replace top-level `errorCode`.

---

## 6. Mapping Guidance (Migration)

| Legacy shape | Mapping |
|---|---|
| Runtime/Studio/Hub `code` | Rename to `errorCode` |
| Insurance `{ error: { code, message, category } }` | Flatten: `errorCode` ← `error.code`; `detail` ← `error.message`; category → problem `type` URI or extension only if approved |
| Generic Spring/default error | Adapter to Problem Details + `errorCode` at API boundary |

Extensions beyond this schema require `shared-error-contract-v2` or a governed `extensions` object approved by Architecture Council.

---

## 7. Retry Semantics

| `retryable` | Client behavior |
|---|---|
| `true` | May retry with exponential backoff; must honor `Idempotency-Key` on unsafe methods |
| `false` | Must not blind-retry; fix request or escalate |

Servers must set `retryable=true` only for transient failures (for example 503, selected 409 conflict-on-progress). Validation and authz failures are `retryable=false`.

---

## 8. Security Rules

1. `detail` and `fieldErrors[].message` must not leak secrets, stack traces, or cross-tenant data.
2. Authorization failures should use stable generic titles where enumeration risk exists.
3. Always propagate/return `correlationId` when present on the request; generate one if missing on ingress (and log the generation).

---

## 9. Applicability

Applies to:

- `/api/product-studio/v1/**`
- `/api/metadata-runtime/v1/**` and admin/support variants
- `/api/integration-hub/v1/**`
- Insurance domain REST modules adopting Architecture v1.0
- Temporal Activity HTTP calls into those APIs

Does not replace Integration Evidence records or Business Audit entries.
