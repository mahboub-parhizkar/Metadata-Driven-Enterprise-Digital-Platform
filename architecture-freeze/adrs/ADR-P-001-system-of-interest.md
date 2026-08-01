# ADR-P-001: System of Interest

## Title

System of Interest — Metadata-Driven Enterprise Digital Platform

## Status

Accepted

## Date

2026-07-29

## Context

Architecture views must bound what is “inside” the system versus external actors and domains. Insurance is the first business domain implementation, but treating Insurance as the platform kernel would prevent a second domain and pollute neutral capabilities.

## Problem

What is the system of interest for Enterprise Platform Architecture v1.0?

## Decision

The system of interest is the **Metadata-Driven Enterprise Digital Platform**. **Insurance is the first domain, not the kernel.** Platform capabilities remain domain-neutral; Insurance Domain Architecture is a consumer/implementer of platform services.

## Decision Details

1. Platform owns Studio, Metadata Runtime, Integration Hub patterns, identity/tenant/audit platform concerns, and shared contracts.
2. Insurance owns insurance aggregates and insurance-specific workflows/rules.
3. A second domain later validates platform neutrality (DEF-PLT-011 deferred).
4. External systems (providers, IdP product, GL, channels) sit outside or at Hub boundary per ADR-008.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Insurance Platform as system of interest | Couples kernel to one domain |
| Only Integration Hub as system | Too narrow; misses Studio/Runtime |
| Unbounded “enterprise everything” | Prevents freeze and delivery focus |

## Consequences

**Positive:** Clear neutrality; Insurance can deepen without rewriting kernel.  
**Negative:** Requires discipline to keep insurance logic out of Hub/Runtime.  
**Neutral:** Motor-first vertical still proceeds inside Insurance pack.

## Affected Packs

- Foundation
- Enterprise Architecture Views
- Insurance Domain
- All platform packs

## Affected Contracts

- System context diagrams
- Domain onboarding checklist (future)

## Migration or Remediation Notes

Rename or re-scope any docs that equate “the platform” with “the insurance core.” Keep Insurance pack separate from Foundation/Architecture kernel docs.

## Validation Criteria

- [ ] System context shows Insurance as domain, not kernel
- [ ] Platform services lack hard-coded single-domain assumptions in core APIs
- [ ] Second-domain readiness checklist exists as deferred work, not blocked principle

## References

- `architecture/01-system-context.md`
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-001
- `architecture-freeze/architecture-freeze-summary.md` §6.1
