# Integration Operation Development — VerifyVehicle Simulator

## 1. Skill name

Integration Operation Development — VerifyVehicle Simulator

## 2. Purpose

Implement VerifyVehicle as a Hub Canonical Integration Operation using the simulator only.

## 3. When to use

Any VerifyVehicle / vehicle verification story under ADR-031.

## 4. Required inputs

- Domain correlation ids
- Tenant context
- Idempotency key

## 5. Authoritative architecture references

- ADR-008, ADR-015, ADR-016, ADR-017, ADR-018, ADR-019, ADR-031
- `integration-hub/03`, `10`, `12`, `13`

## 6. Preconditions

- ADR-031 in force
- No certification evidence for real connector (must remain simulator)

## 7. Step-by-step procedure

1. Define/confirm canonical VerifyVehicle operation contract.
2. Create Operation + Attempt records in Hub stores.
3. Route to **simulator** Connector Version/Instance.
4. Execute versioned mapping; isolate provider-specific DTOs.
5. Persist evidence; return normalized outcome to domain.
6. Domain applies business state via its own command — Hub does not write Proposal tables.
7. Emit Hub integration facts via outbox/envelope as applicable.
8. Tests: idempotency, tenant, failure modes, no real credentials.

## 8. Required outputs

VerifyVehicle simulator path design or authorized Hub-side change set.

## 9. Validation checklist

- [ ] Simulator only
- [ ] Attempt separation
- [ ] No domain table writes
- [ ] Secrets by reference
- [ ] Domain apply path identified

## 10. Prohibited actions

- **Creating a real provider connector**
- Domain calling provider URLs
- Hub writing Proposal/Policy tables
- Leaking provider DTOs to domain

## 11. Stop and escalation conditions

Stop immediately if real connector requested. Escalate for certification-gated ADR later.

## 12. Example invocation

Plan Hub VerifyVehicle simulator invocation from Motor Proposal.
