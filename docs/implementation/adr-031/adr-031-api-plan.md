# ADR-031 API Plan (design-level)

Every API: OpenAPI · shared Error Contract · Tenant Context · versioning · owner · idempotency where noted.

| API area | Owner | Notes | Idempotency |
|---|---|---|---|
| Studio Draft CRUD (Form/Rule) | Product Studio | Design-time only | Conditional create keys |
| Studio publication request | Product Studio | Handoff to Runtime | Publish idempotency key |
| Runtime register/activate/resolve | Metadata Runtime | Exact keys; no latest | Activation request ids |
| Form provider execute | Metadata Runtime | Via Runtime | Optional exec key |
| Rule/Decision provider execute | Metadata Runtime | Via Runtime | Optional exec key |
| Proposal commands/queries | Proposal/Quote | Create/update/get Proposal/Quote | Command idempotency keys |
| Proposal request VerifyVehicle | Proposal → Hub client | Does not call providers | Uses Hub idempotency |
| Hub VerifyVehicle submit | Integration Hub | `/api/integration-hub/v1` | Required Idempotency-Key |
| Hub operation/attempt status | Integration Hub | Query | Read-only |
| Proposal apply verification result | Proposal/Quote | Domain command | Apply idempotent |
| Simulator admin/test hooks | Hub simulator | Non-prod only | N/A |

No controller-first implementation. Administration beyond simulator test hooks only where authorized.
