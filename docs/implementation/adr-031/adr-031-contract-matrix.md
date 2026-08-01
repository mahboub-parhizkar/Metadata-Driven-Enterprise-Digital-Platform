# ADR-031 Contract Matrix

Do not invent contracts where freeze artifacts exist.

| Producer | Consumer | Type | Contract Name | Version | Authoritative Source | Input | Output | Errors | Tenant | Idempotency | Evidence | Owner |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Studio | Metadata Runtime | OpenAPI handoff | studio-runtime-handoff | v1 | `architecture-freeze/contracts/studio-runtime-handoff-v1.*` | Publish/register | Package refs | Error contract | Yes | Publish key | Package digest | Studio+Runtime |
| Studio | Hub | OpenAPI handoff | studio-hub-handoff | v1 | `studio-hub-handoff-v1.*` | Design artifacts | Accepted design refs | Error contract | Yes | As specified | Design refs | Studio+Hub |
| Metadata Runtime | Form Provider | Provider SPI | Form Runtime Provider | ADR-031 | `providers/form-provider-architecture.md`; mrt/06 | Package+input | Form result | Provider errors→Error contract | Yes | N/A or exec key | Optional | Runtime |
| Metadata Runtime | Rule/Decision Provider | Provider SPI | Rule/Decision Provider | ADR-031 | `providers/rule-decision-provider-architecture.md` | Package+facts | Decision result | Error contract | Yes | N/A or exec key | Optional | Runtime |
| Proposal | Metadata Runtime | OpenAPI | Resolve/execute providers | v1 (to publish) | mrt/10 + provider docs | Exact keys | Resolved/exec result | Error contract | Yes | — | — | Runtime |
| Proposal | Integration Hub | OpenAPI | VerifyVehicle | v1 (to publish) | hub/10; ADR-015 | Canonical request | Operation result | Error contract | Yes | Idempotency-Key | Attempt evidence | Hub |
| Hub | VerifyVehicle Simulator | Connector SPI | Simulator Instance | v1 | ADR-016/019; hub/04 | Mapped request | Provider-shaped response | Simulator modes | Yes | Provider idempotency | Raw+mapped evidence | Hub |
| Hub | Proposal | Sync response and/or Kafka | Normalized result / integration fact | v1 | Envelope ADR-024; hub catalogue | Attempt completed | Apply command trigger | Error/outcome codes | Yes | Consumer idempotent | Correlation | Hub produces; Proposal consumes |
| Any SoR publisher | Consumers | Kafka | Shared Event Envelope | v1 | `shared-event-envelope-v1.*` | Fact | Fact | N/A | Required field | Producer outbox; consumer idempotent | — | Owning BC |
| Any API | Clients | REST errors | Shared Error Contract | v1 | `shared-error-contract-v1.*` | — | Error body | Canonical | — | — | — | Platform |
| Platform | All | Context | Tenant Context | v1 | `tenant-context-contract-v1.md` | Trusted context | Context | Reject | Core | — | — | Platform |
| Studio/Runtime | Runtime | Manifest | Metadata Manifest | v1 | `metadata-manifest-v1.*` | Package meta | Manifest | Validation errors | As applicable | — | Digest | Runtime |

Temporal Activities: only if enabled — Activity HTTP = owning OpenAPI; no separate invented bus.
