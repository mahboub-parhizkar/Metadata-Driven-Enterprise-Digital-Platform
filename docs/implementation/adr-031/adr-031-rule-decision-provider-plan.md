# Rule / Decision Runtime Provider Plan

Authoritative: `architecture-freeze/providers/rule-decision-provider-architecture.md`, `metadata-runtime/06`

| Topic | Plan |
|---|---|
| Provider contract | Runtime Provider Registry — distinct from Hub |
| Package type | Rule/Decision |
| Input | Exact package ref + evaluation facts |
| Output | Decision outcome + explainability refs as designed |
| Determinism | Required for identical inputs/package |
| Errors | Shared Error Contract |
| Tenant | Required |
| Evidence | Decision execution refs |
| Caching | Non-authoritative |
| Versioning | Package digest + providerVersion |
| Tests | Determinism; no Draft; contract |
| Domain state | **None** |

No Claims/Payment/Policy issuance decisions as production side effects under ADR-031.
