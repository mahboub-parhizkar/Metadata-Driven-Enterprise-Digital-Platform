# Observability Foundation Plan

## Baseline

OpenTelemetry traces/metrics/logs correlation (ADR-P-012). Business audit vs technical logging (ADR-012) — technical baseline in Phase 0.

## Requirements

- Trace ids across REST → DB → Kafka publish
- Standard latency/error metrics per service
- No PII/secrets in attributes
- Hub operations expose attempt metrics when implemented (ADR-031)

## Phase 0 deliverable

`platform-observability` starter + smoke test. Full journey dashboards wait for ADR-031 Increment 9.
