# Bounded Context Implementation

## 1. Skill name

Bounded Context Implementation

## 2. Purpose

Guide implementation within a single owning bounded context without crossing SoR boundaries.

## 3. When to use

When coding or reviewing module-scoped changes (after plan approval).

## 4. Required inputs

- Context name
- Story plan
- Allowed file ownership

## 5. Authoritative architecture references

- ADR-001, ADR-P-005, ADR-P-006
- Rule `03-bounded-context-ownership.mdc`
- `module-dependency-matrix.md`

## 6. Preconditions

- Authorization passed
- Human approved plan for code work

## 7. Step-by-step procedure

1. Confirm owning context and schema.
2. Confirm may-depend-on / must-not-depend-on.
3. Implement only through owned APIs/persistence.
4. Integrate via REST/Kafka/Temporal ports.
5. Add fitness-oriented tests for forbidden dependencies.
6. Update traceability evidence.

## 8. Required outputs

Change set limited to owned module + contract tests + evidence.

## 9. Validation checklist

- [ ] No foreign repositories
- [ ] No shared mutable aggregates
- [ ] Dependencies match matrix

## 10. Prohibited actions

- Cross-context DB access
- Hub domain writes
- Provider SDK outside Hub

## 11. Stop and escalation conditions

Stop if implementation requires a new context or foreign schema access.

## 12. Example invocation

Implement Proposal apply-handler for VerifyVehicle outcome (domain side only).
