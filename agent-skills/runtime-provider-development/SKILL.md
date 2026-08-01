# Runtime Provider Development (Form + Rule/Decision)

## 1. Skill name

Runtime Provider Development (Form + Rule/Decision)

## 2. Purpose

Develop only the authorized Form and Rule/Decision Runtime Providers.

## 3. When to use

When implementing metadata engine providers for ADR-031.

## 4. Required inputs

- Provider type: Form | Rule/Decision
- Package/manifest refs

## 5. Authoritative architecture references

- `architecture-freeze/providers/form-provider-architecture.md`
- `architecture-freeze/providers/rule-decision-provider-architecture.md`
- `metadata-runtime/06-runtime-provider-contract.md`
- ADR-031, ADR-020

## 6. Preconditions

- Provider type is Form or Rule/Decision only

## 7. Step-by-step procedure

1. Confirm provider type is authorized.
2. Keep Runtime Provider Registry distinct from Hub Connector Registry.
3. Resolve exact package versions via Runtime.
4. Execute provider against published package bytes only.
5. Return results to domain via defined contracts — no Draft access.
6. Tests: exact resolution, missing key reject, no side-effect leakage.

## 8. Required outputs

Provider design/implementation plan limited to Form or Rule/Decision.

## 9. Validation checklist

- [ ] Not a Hub connector
- [ ] No Draft fallback
- [ ] ADR-031 provider set only

## 10. Prohibited actions

- Implementing other provider types (DEF-PLT-006)
- Calling real external providers from Runtime Providers
- Collapsing into Hub connectors

## 11. Stop and escalation conditions

Stop if asked to implement a non-Form/Rule provider under ADR-031.

## 12. Example invocation

Implement Form Runtime Provider resolution for motor proposal form package.
