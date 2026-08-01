# Stop and Escalation Policy

Agents must **stop rather than guess**.

## Mandatory stop conditions

See `.cursor/rules/15-stop-and-escalation-conditions.mdc` and `AGENTS.md`. Summary:

- No authorizing ADR
- Gated production areas (Policy/Billing/Payment/Claims/real connectors)
- Frozen source conflicts unresolved by precedence
- New bounded context required
- Provider-specific type leakage outside Hub
- Cross-module DB access
- Incompatible contract change
- New technology outside ADR-P-012
- Architecture files need modification
- Real connector under ADR-031
- UNKNOWN scope
- Production credentials required for ADR-031 path

## Required escalation output

```text
STOP
Reason:
Authorizing ADR (or none):
Conflicting / missing sources:
Requested vs authorized scope:
Recommended next step: (ADR proposal | human architecture review | re-scope story)
Artifacts produced:
Code modification allowed: NO
```

## Escalation routes

| Situation | Route |
|---|---|
| Scope / ADR gap | Human reviewer → Architecture owner; possibly `/propose-architecture-change` |
| Contract conflict | Architecture owner; ADR if incompatible |
| Security/tenant ambiguity | Security reviewer |
| Multi-agent file conflict | Branch owner |

## Non-negotiable

Do not implement gated capabilities as “temporary.” Do not edit freeze verdicts to unblock delivery.
