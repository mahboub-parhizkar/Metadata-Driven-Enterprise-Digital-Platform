# VerifyVehicle Simulator Plan

Aligned with `integration-hub/12-integration-test-strategy.md` §38 and first-slice modes §129.

## Required modes (first slice)

| Mode | Trigger | Hub behavior | Proposal behavior | Evidence | Metrics | Tests | Retry safety |
|---|---|---|---|---|---|---|---|
| MATCHED | Config/header/fixture | Attempt SUCCESS; normalized match | Apply matched verification | Store raw+mapped | success | Yes | Idempotent replay same |
| MATCHED_WITH_WARNINGS | Fixture | SUCCESS with warnings | Apply with warnings visible | Yes | success_warn | Yes | Safe |
| DISCREPANCY | Fixture | SUCCESS/terminal with discrepancy codes | Apply discrepancy state | Yes | discrepancy | Yes | Safe |
| NOT_FOUND | Fixture | Terminal not found | Apply not-found | Yes | not_found | Yes | Safe |
| TIMEOUT | Delay/kill | Retryable failure per policy | Surface retryable; no false success | Partial | timeout | Yes | Safe retry |
| RATE_LIMIT | Fixture | Retryable | Retryable handling | Yes | rate_limit | Yes | Safe retry |
| MALFORMED_RESPONSE | Fixture | Mapping/quarantine path | Permanent/mapping failure apply | Yes | malformed | Yes | No blind success |
| RETRYABLE_FAILURE | Fixture | Retryable | Retryable | Yes | retryable | Yes | Safe |
| PERMANENT_FAILURE | Fixture | Terminal failure | Permanent failure apply | Yes | permanent | Yes | No infinite retry |
| UNKNOWN_STATUS | Fixture | Unknown handling per Hub rules | Unknown — no Policy effects | Yes | unknown | Yes | Conservative |

Also respect general simulator catalogue modes where relevant (TIMEOUT_BEFORE/AFTER_SUBMISSION, etc.) without implementing Payment simulator.

## Rules

Simulator is first-class versioned connector Instance. No production credentials. Domains must not bypass Hub.
