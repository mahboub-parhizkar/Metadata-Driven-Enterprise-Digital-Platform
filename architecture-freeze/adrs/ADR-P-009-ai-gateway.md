# ADR-P-009: AI Gateway

## Title

AI Gateway — Sole Model Access Path

## Status

Accepted

## Date

2026-07-29

## Context

AI features (assistive underwriting hints, document classification, authoring help) will appear. Unconstrained model access from services risks data leakage, non-deterministic SoR writes, and bypass of OpenAPI governance. Autonomous high-impact agents are deferred.

## Problem

How may services access AI models, and what authority do AI outputs have?

## Decision

**All model access goes through the AI Gateway.** AI outputs are **non-authoritative** until deterministic validation (and human approval when required). AI **must not** write domain databases or own domain decisions. Approved tools that call SoR use OpenAPI-governed APIs (ADR-003).

## Decision Details

1. No direct vendor SDK calls from domain services to foundation models.
2. Prompts/telemetry must respect tenant isolation and PII minimization.
3. Autonomous high-impact agents deferred (DEF-INS-003 / DEF-PLT-008 depth).
4. Preview/Studio AI assists must not cause production side effects.
5. Gateway enforces policy, routing, and auditability of model invocations.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Per-service model SDKs | Credential/policy sprawl |
| AI writes Policy/Claim directly | Permanently disallowed |
| AI as authoritative UW decision maker | Violates non-authority |

## Consequences

**Positive:** Controllable AI adoption; safer SoR.  
**Negative:** Extra gateway dependency for AI features.  
**Neutral:** Deep AI platform capabilities remain partial/deferred.

## Affected Packs

- Enterprise Architecture Views
- Foundation
- Product Studio (assistive)
- Insurance Domain (assistive only)

## Affected Contracts

- AI Gateway APIs
- Tool allowlists over OpenAPI
- Validation/human-in-the-loop hooks

## Migration or Remediation Notes

Redirect any direct model calls through Gateway. Treat AI-originated domain writes without validation as defects.

## Validation Criteria

- [ ] No domain module depends on raw model vendor SDKs
- [ ] AI suggestion paths require validation before SoR commit
- [ ] Tenant context present on Gateway invocations

## References

- `architecture/03`
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-009
- DEF-INS-003
