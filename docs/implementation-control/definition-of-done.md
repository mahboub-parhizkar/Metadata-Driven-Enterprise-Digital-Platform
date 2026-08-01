# Definition of Done

A story is Done only when all apply:

- [ ] Implementation completed within authorized scope only
- [ ] OpenAPI / event / schema contracts updated and validated
- [ ] Unit + component tests passed
- [ ] Contract tests passed (shared-contract-test DoD)
- [ ] Testcontainers persistence tests passed where persistence changed
- [ ] Architecture fitness functions passed for touched rules
- [ ] Tenant negative tests passed for tenant-scoped resources
- [ ] Idempotency / failure-mode tests passed where applicable
- [ ] Temporal replay tests passed if Temporal used
- [ ] Telemetry/observability added for new critical paths
- [ ] Documentation updated (module README / control evidence as needed) — **not** freeze ADR rewrites
- [ ] Architecture traceability complete (Task→ADR→module→contracts→tests→PR)
- [ ] **No gated capability introduced** (Policy/Billing/Payment/Claims/real connectors)
- [ ] No raw secrets or production credentials
- [ ] PR checklist complete; human merge authority approved

Not Done if success depends on real providers or production Policy/Billing/Payment/Claims.
