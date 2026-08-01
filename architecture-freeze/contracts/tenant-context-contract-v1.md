# Tenant Context Contract v1
Version: 1.0.0  
Status: Implementation Baseline — Freeze Artifact  
Last Updated: 2026-07-29  
Document ID: ARCH-FREEZE-014  
Owner: Enterprise Platform Architect  
Applies to: Metadata-Driven Enterprise Digital Platform Architecture v1.0  

---

## 1. Purpose

Freezes the trusted **Tenant Context** object and its propagation rules across REST, Kafka, Temporal, callbacks, files, jobs, and support sessions.

Closes URI-GAP-004. Aligns with ADR-P-007 / ADR-009 and [`../canonical-glossary.md`](../canonical-glossary.md) (Tenant, Organization, Identity Principal).

---

## 2. Context Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `tenantId` | string | Yes | Isolation boundary. Missing ⇒ reject. |
| `actorType` | string | Yes | One of: `USER`, `SERVICE`, `PARTNER_APPLICATION`, `SYSTEM_JOB`, `SUPPORT`. |
| `actorId` | string | Yes* | Identity of the human or logical actor. *Required for `USER` / `SUPPORT`; for pure service calls may equal `servicePrincipalId`. |
| `servicePrincipalId` | string | No | Calling service principal when service-to-service. |
| `partnerApplicationId` | string | No | Partner application principal when partner-facing. |
| `environment` | string | Yes | Deployment environment (for example `dev`, `test`, `uat`, `prod`). |
| `roles` | string[] | No | Role names resolved for authorization hints; owning service still enforces. |
| `scopes` | string[] | No | OAuth/scope strings; not a substitute for resource authz. |
| `supportSessionId` | string | No | Required when `actorType=SUPPORT` (break-glass). Time-limited, reason-coded, audited. |
| `correlationId` | string | Yes | End-to-end correlation id. |

Optional governed extensions:

| Field | Notes |
|---|---|
| `organizationId` | Organization within tenant; never replaces `tenantId`. |
| `channel` | `REST`, `KAFKA`, `TEMPORAL`, `CALLBACK`, `FILE`, `JOB`, `SUPPORT`. |

---

## 3. Trust Model

1. **Public headers are not trusted** as the sole source of tenant or actor identity.
2. Edge API Gateway (or mTLS service mesh equivalent) authenticates the caller and establishes trusted context.
3. Downstream services accept context only from:
   - validated access tokens / mTLS identity claims, and/or
   - an internal signed/trusted context propagation header or library object derived from those claims.
4. A raw client-supplied `X-Tenant-Id` alone is insufficient. It may be used as a *requested* tenant hint that must match authorized claims.
5. Owning services perform final resource authorization (tenant match + permission).

---

## 4. Propagation by Channel

### 4.1 REST

- Ingress validates token/mTLS → builds Tenant Context.
- Propagate `correlationId` via `X-Correlation-Id` (or equivalent) and context via trusted internal mechanism.
- Admin/support planes still require `tenantId` for tenant-scoped resources.
- Responses use Shared Error Contract when context is missing/invalid (`errorCode` such as `TENANT_CONTEXT_REQUIRED`, `TENANT_MISMATCH`).

### 4.2 Kafka

- Every tenant-scoped event includes `tenantId` and `correlationId` in the shared envelope.
- Consumer Tenant Context is derived from the event + consumer service principal (not from headers forged by producers outside outbox controls).
- Reject/quarantine events with missing tenant (unless approved `platformScope`).

### 4.3 Temporal

- Workflow memo/search attributes and Activity headers must carry `tenantId`, `environment`, and `correlationId`.
- Activities call REST with trusted service context; workflow code must not invent cross-tenant ids.
- Domain workflows and Hub workflows keep distinct task queues; both still propagate tenant.

### 4.4 Callbacks (Inbound Gateway)

- Authenticate provider signature/mTLS **before** trusting any tenant mapping.
- Map partner identity → Connector Instance → `tenantId` via Hub configuration, not via unverified callback body fields alone.
- Reject callbacks that cannot be bound to a tenant securely.

### 4.5 Files

- File ingestion batches must include manifest/control records with `tenantId` and `correlationId`.
- Object paths should namespace by tenant; path alone is not sufficient authorization evidence.
- Processing jobs reconstruct Tenant Context from control record + service principal.

### 4.6 Jobs / Schedulers

- System jobs run as `actorType=SYSTEM_JOB` with explicit `servicePrincipalId`, `tenantId` (or approved multi-tenant iteration that still sets per-item `tenantId`), `environment`, and `correlationId` per run/item.

### 4.7 Support / Break-Glass

- Requires `actorType=SUPPORT`, `supportSessionId`, reason code in Business Audit, time limit, and step-up authentication policy.
- Support context cannot silently broaden to all tenants without separate authorized sessions per tenant policy.

---

## 5. Validation Rules

| Rule | Behavior |
|---|---|
| Missing `tenantId` on tenant-scoped op | Reject |
| Token tenant ≠ resource tenant | Reject (`TENANT_MISMATCH`) |
| `SUPPORT` without `supportSessionId` | Reject |
| Partner callback without instance binding | Reject |
| Cross-tenant aggregate reference | Reject |

---

## 6. Example (Logical Object)

```json
{
  "tenantId": "ten_001",
  "actorType": "USER",
  "actorId": "user_42",
  "servicePrincipalId": null,
  "partnerApplicationId": null,
  "environment": "prod",
  "roles": ["PRODUCT_PUBLISHER"],
  "scopes": ["metadata.package.register"],
  "supportSessionId": null,
  "correlationId": "corr_abc123",
  "organizationId": "org_insurer_1",
  "channel": "REST"
}
```

---

## 7. Relationship to Other Contracts

| Contract | Relationship |
|---|---|
| Shared Event Envelope | Carries `tenantId` + `correlationId` |
| Shared Error Contract | Expresses tenant failures via `errorCode` |
| Metadata Manifest | Declares `tenantScope` of package content; runtime still requires request Tenant Context |
| Studio/Hub handoffs | All handoff APIs require Tenant Context |

---

## 8. Non-Goals

- Does not select IdP product (URI-TECH-004).
- Does not finalize broker-as-tenant vs insurer-as-tenant commercial model (URI-TECH-008); both models still use this context shape.
- Does not replace resource-level ABAC/RBAC decisioning inside owning services.
