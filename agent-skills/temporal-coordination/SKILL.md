# Temporal Coordination

## 1. Skill name

Temporal Coordination

## 2. Purpose

Use Temporal only for coordination with REST Activities and separated domain/Hub ownership.

## 3. When to use

When a story claims Temporal is required for ADR-031 path.

## 4. Required inputs

- Process justification
- Owner: domain | Hub

## 5. Authoritative architecture references

- ADR-005, ADR-023
- Rule `11-kafka-outbox-and-temporal.mdc`

## 6. Preconditions

- Explicit justification Temporal is required (not default for every story)

## 7. Step-by-step procedure

1. Justify timers/retries/compensation need.
2. Declare workflow owner (domain vs Hub) and queue isolation.
3. Keep business state in SoR services.
4. Activities call OpenAPI REST only — no foreign JDBC.
5. Deterministic workflows; no secrets in histories.
6. Replay + cancellation/deadline tests.

## 8. Required outputs

Workflow ownership diagram + Activity API list + replay test plan.

## 9. Validation checklist

- [ ] Not used as SoR
- [ ] Queue isolation
- [ ] Idempotent Activities
- [ ] Replay tests planned

## 10. Prohibited actions

- Storing Proposal/Policy truth in workflow state
- Activities writing foreign DBs
- Mixing domain/Hub queues

## 11. Stop and escalation conditions

Stop if Temporal proposed without justification or as SoR.

## 12. Example invocation

Optional Hub outbound retry workflow for VerifyVehicle simulator timeouts.
