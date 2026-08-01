# Quality Gates

Executable CI is **not** created by this control pack. Gates below are mandatory control points; wire them into CI when Phase-0 tooling exists.

## Plan Gate

- Authorization result AUTHORIZED or REQUIRED_FOUNDATION
- DoR satisfied
- Human plan approval

## Branch Gate

- Branch naming compliant
- File ownership respected
- No architecture-freeze normative edits
- No gated modules introduced

## Pull Request Gate

- DoD evidence attached
- Contract tests + fitness functions
- Tenant negatives where applicable
- `/review-architecture-compliance` PASS or PASS_WITH_FOLLOWUPS (no blockers)
- Secrets scan clean

## Main Branch Gate

- PR Gate passed
- Human merge authority
- Short-lived branch cleanup planned

## Release Candidate Gate

- ADR-031 acceptance boundary satisfied for the vertical increment
- No real provider credentials required for declared M1 paths
- Observability and security baselines present
- Unresolved BEFORE-PROD items explicitly listed (not silently closed)

## Architecture Exception Gate

- Only via accepted ADR / Architecture Council
- Exception documented; time-bounded if temporary
- Never used to sneak real connectors or production Policy/Billing/Payment/Claims under ADR-031

## Evidence artifacts

Prefer: test reports, OpenAPI diff, event schema validation, fitness test output, traceability table, compliance review output.
