# Form Runtime Provider Plan

Authoritative: `architecture-freeze/providers/form-provider-architecture.md`, `metadata-runtime/06-runtime-provider-contract.md`

| Topic | Plan |
|---|---|
| Provider contract | Runtime Provider Registry entry — **not** Hub connector |
| Package type | Form |
| Input | Exact package ref + form input/context |
| Output | Render/validate/evaluation result per provider doc |
| Determinism | Same package+input → same result (aside from explicit time hooks if any — avoid) |
| Errors | Map to shared Error Contract |
| Tenant | Required |
| Evidence | Optional execution trace refs |
| Caching | Non-authoritative; invalidate on activation |
| Versioning | Package digest + providerVersion |
| Tests | Exact resolve; missing key; no Draft; contract tests |
| Domain state | **None** — Proposal owns business state |

Do not broaden to Rating or other providers (DEF-PLT-006).
