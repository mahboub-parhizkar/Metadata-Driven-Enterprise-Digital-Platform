# /review-openapi-contract

## Purpose

Review OpenAPI changes for contract-first and shared Error Contract compliance.

## Code modification allowed

**NO**.

## Procedure

1. Execute `agent-skills/openapi-contract-first/SKILL.md`.
2. Compare against ADR-003, ADR-025, and `architecture-freeze/contracts/shared-error-contract-v1.*`.
3. Confirm versioning, command endpoints, pagination, and Swagger exposure intent.
4. Confirm no incompatible change without ADR.

## Required output

```text
## OpenAPI Contract Review
Specs touched: ...
Error contract compliance: ...
Versioning: ...
Breaking changes: ...
Contract tests required: ...
Verdict: PASS | FAIL
Code modification allowed: NO
```
