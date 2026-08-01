# Architecture Fitness Functions

Future automated rules (ArchUnit / similar, dependency-lint, contract CI). Agents must design code to pass these even before CI exists.

| ID | Fitness function | Binding ADR / rule |
|---|---|---|
| FF-01 | No provider SDK outside Integration Hub | ADR-008 |
| FF-02 | No cross-module repository / datasource access | ADR-001, ADR-P-006 |
| FF-03 | No Hub writes to domain tables | ADR-017 |
| FF-04 | No Runtime access to Studio Drafts | ADR-006, ADR-007, ADR-020 |
| FF-05 | No production Policy/Billing/Payment/Claims modules under ADR-031 authorization | ADR-031 |
| FF-06 | No real connector modules under ADR-031 | ADR-019, ADR-031 |
| FF-07 | All tenant-scoped entities require tenantId (or equivalent) | ADR-009, ADR-026 |
| FF-08 | All material events use shared Event Envelope | ADR-024 |
| FF-09 | All APIs use shared Error Contract | ADR-025 |
| FF-10 | All Kafka facts for SoR commands publish through outbox | ADR-004 |
| FF-11 | No undefined `latest` metadata resolution | ADR-007 |
| FF-12 | No raw secrets in repo / logs / workflow histories | ADR-018 |
| FF-13 | No production credentials in ADR-031 paths | ADR-019, ADR-031 |
| FF-14 | No unversioned mapping or connector Definition/Version/Instance | ADR-016, ADR-022 |
| FF-15 | Temporal Activities do not use foreign JDBC | ADR-005 |
| FF-16 | Runtime Provider Registry ≠ Hub Connector Registry | ADR-016, ADR-020 |

## Verification

- Unit-level dependency tests where possible
- Package/module allowlists
- Contract schema validation in CI
- Explicit negative tests for FF-03, FF-04, FF-07, FF-11

Failures are **merge blockers** unless Architecture Exception Gate applies (rare; never for FF-05/FF-06 under ADR-031).
