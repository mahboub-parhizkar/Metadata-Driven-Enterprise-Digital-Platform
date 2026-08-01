# ADR-031 Persistence Plan

No SQL in this task. All tables module-owned; tenant key on tenant-scoped entities; optimistic concurrency where aggregates require; outbox in publisher schemas; no cross-module access.

| Module | Owned tables (logical) | Aggregate | Tenant key | Unique / concurrency | Outbox | Evidence | Migration owner |
|---|---|---|---|---|---|---|---|
| Product Studio | drafts, draft_revisions, … | Draft | tenant_id | draft id per tenant; version | optional | — | product-studio-service |
| Metadata Runtime | packages, manifests, activations, … | Package / Activation | tenant_id / env dims as designed | digest unique; exact key unique | yes for lifecycle facts | — | metadata-runtime-service |
| Form/Rule providers | optional cache tables only | — | tenant-aware cache keys | — | no SoR | — | provider modules |
| Integration Hub | operations, attempts, evidence, connector_def/ver/inst, mappings | Operation/Attempt | tenant_id | idempotency unique | yes | evidence blobs/refs | integration-hub-service |
| Simulator | fixture/mode config (non-prod) | — | tenant or global test | — | no | — | simulator module |
| Proposal/Quote | proposals, proposal_versions, quotes, verification_requests/outcomes | Proposal / Quote | tenant_id | proposal number; version OCC | yes | links to Hub evidence ids | insurance-core-proposal-quote |

Hub **must not** own Proposal tables. Runtime **must not** own Draft tables.
