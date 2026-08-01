# ADR-031 Branch and Merge Plan

```text
feature/adr031-studio-motor-draft
feature/adr031-mrt-publish-resolve
feature/adr031-form-provider
feature/adr031-rule-decision-provider
feature/adr031-proposal-quote-state
feature/adr031-verify-vehicle-contract
feature/adr031-hub-verify-vehicle-simulator
feature/adr031-proposal-apply-verify
feature/adr031-e2e-evidence
```

## Merge order

1. Foundations (Phase 0 done)
2. Studio drafts (can parallel carefully with Runtime contracts)
3. MRT publish/resolve
4. Form provider ∥ Rule provider (after resolve)
5. Proposal state
6. VerifyVehicle contract
7. Hub simulator
8. Proposal apply
9. E2E evidence

Hub simulator and Proposal apply are serial relative to contract + Proposal state.
