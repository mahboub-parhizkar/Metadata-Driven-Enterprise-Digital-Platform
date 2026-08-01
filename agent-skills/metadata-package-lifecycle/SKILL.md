# Metadata Package Lifecycle

## 1. Skill name

Metadata Package Lifecycle

## 2. Purpose

Implement or review Studio publish → Runtime register/activate/resolve without Draft leakage or `latest`.

## 3. When to use

Stories involving publication, activation, resolution, or manifest.

## 4. Required inputs

- Package type (Form / Rule/Decision under ADR-031)
- Environment intent

## 5. Authoritative architecture references

- ADR-006, ADR-007, ADR-020, ADR-021, ADR-027
- `contracts/metadata-manifest-v1.*`
- `contracts/studio-runtime-handoff-v1.*`

## 6. Preconditions

- ADR-031 authorization for Form/Rule path

## 7. Step-by-step procedure

1. Confirm Draft remains Studio-only.
2. Publication produces immutable hashed package + manifest.
3. Register into Runtime Package Registry (authoritative).
4. Activation creates eligibility only.
5. Resolution uses exact keys — reject missing keys; never `latest`; never Draft fallback.
6. Add contract/idempotency tests.

## 8. Required outputs

Lifecycle design or change set with manifest + resolution evidence.

## 9. Validation checklist

- [ ] Immutability enforced
- [ ] No `latest`
- [ ] No Draft reads from Runtime
- [ ] Manifest schema validated

## 10. Prohibited actions

- Hot mutation of published bytes
- Dual authoritative catalogues
- Additional provider types beyond Form+Rule/Decision without authorization

## 11. Stop and escalation conditions

Stop if `latest` requested or Draft fallback proposed.

## 12. Example invocation

Plan activation of Form package for Motor Proposal quote form.
