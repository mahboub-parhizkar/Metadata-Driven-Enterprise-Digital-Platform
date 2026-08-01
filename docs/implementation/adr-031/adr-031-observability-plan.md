# ADR-031 Observability Plan

- Trace: Studio publish → Runtime activate/resolve → Proposal command → Hub VerifyVehicle → simulator → apply
- Metrics: provider latency; Hub attempt outcomes by mode; Proposal apply counts; outbox lag
- Logs: correlation ids; no secrets/PII
- Evidence: Hub evidence APIs for recon support
- Increment 9 produces E2E evidence pack
