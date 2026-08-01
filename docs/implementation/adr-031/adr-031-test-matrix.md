# ADR-031 Test Matrix

| Requirement | Architecture Rule | Test Level | Scenario | Expected Result | Test Data | Infra | Evidence | Blocking |
|---|---|---|---|---|---|---|---|---|
| Happy path E2E | ADR-031 | E2E | MATCHED journey | Proposal applied matched | Motor fixture | Compose+TC | Trace+DB | Blocker |
| Validation | ADR-003/025 | Contract/API | Invalid VerifyVehicle body | Error contract | Bad payload | — | Response | Blocker |
| Duplicate request | ADR-015 | Component | Same Idempotency-Key | Single operation semantics | Dup keys | TC | Hub rows | Blocker |
| Concurrent duplicate | ADR-015 | IT | Parallel dup | One logical op | Threads | TC | Hub rows | Blocker |
| Tenant isolation | ADR-009 | Negative | Cross-tenant read | Reject | Two tenants | TC | Status codes | Blocker |
| Mapping failure | ADR-016 | Component | MALFORMED | Quarantine/fail; no domain corruption | Fixture | TC | Evidence | Blocker |
| No eligible route | Hub routing | Component | Suspend connector | Controlled error | Config | TC | Error | Blocker |
| Simulator timeout | ADR-019 | IT | TIMEOUT | Retryable; safe | Fixture | TC | Attempt | Blocker |
| Safe retry | ADR-015 | IT | Retry after timeout | Idempotent | Keys | TC | Attempts | Blocker |
| Permanent failure | Simulator | IT | PERMANENT_FAILURE | Terminal; apply failure | Fixture | TC | State | Blocker |
| Unknown result | Simulator | IT | UNKNOWN_STATUS | Conservative; no Policy | Fixture | TC | State | Blocker |
| Outbox | ADR-004 | IT | Publish after commit | Envelope valid | — | Kafka TC | Outbox | Blocker |
| Result application | ADR-017 | IT | Apply twice | Idempotent Proposal | Outcome | TC | Proposal | Blocker |
| Event compatibility | ADR-024 | Contract | Envelope validate | Pass | Samples | — | Schema | Blocker |
| OpenAPI | ADR-003 | Contract | Spec lint | Pass | Specs | — | CI | Blocker |
| Observability | OTel | E2E | Trace present | Linked spans | — | Compose | Trace export | High |
| Forbidden Policy module | ADR-031 | Fitness | Import Policy module | Fail build | — | — | Fitness | Blocker |
| Forbidden real connector | ADR-019 | Fitness | Non-simulator connector | Fail build | — | — | Fitness | Blocker |
| No Hub→Proposal JDBC | ADR-017 | Fitness | Domain datasource in Hub | Fail | — | — | Fitness | Blocker |
