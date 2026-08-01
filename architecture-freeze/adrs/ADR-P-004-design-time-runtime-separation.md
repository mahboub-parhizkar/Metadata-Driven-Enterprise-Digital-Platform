# ADR-P-004: Design-Time / Runtime Separation

## Title

Design-Time and Runtime Plane Separation

## Status

Accepted

## Date

2026-07-29

## Context

Metadata-driven behavior requires authoring (design-time) and execution (runtime) planes. Collapsing them causes production dependency on drafts and Studio availability.

## Problem

How are design-time and runtime planes separated?

## Decision

**Product Studio is design-time only.** **Runtime never reads drafts.** Published packages are **immutable**. Activation/resolution happen in Metadata Runtime. Production execution depends on activated published packages, not Studio draft state. Hub does not depend on Studio drafts.

## Decision Details

1. Draft Workspace owns mutable drafts (ADR-006).
2. Publication → immutable hashed packages (ADR-007).
3. Runtime Package Registry / Activation / Resolution ownership per ADR-020.
4. Preview suppresses side effects.
5. Draft fallback on cache/store failure is permanently disallowed.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Runtime reads drafts | Permanently disallowed |
| Editable published packages | Breaks immutability |
| Studio-hosted runtime engines | Couples production to authoring plane |

## Consequences

**Positive:** Safe authoring; resilient production.  
**Negative:** Explicit publish/activate ceremonies.  
**Neutral:** Promotion SoR residual URI-OWN-001.

## Affected Packs

- Product Studio
- Metadata Runtime
- Integration Hub
- Foundation

## Affected Contracts

- Package handoff (ADR-021)
- Manifest v1 (ADR-027)
- Activation eligibility APIs

## Migration or Remediation Notes

Correct Foundation sequences showing draft save into Metadata Runtime incorrectly (URI-OWN-010). Remove any runtime code paths that query Studio draft APIs.

## Validation Criteria

- [ ] Runtime resolution tests never call Draft Workspace
- [ ] Studio outage drill does not stop activated package execution
- [ ] Published package mutation APIs fail closed

## References

- `foundation/08`
- ADR-006, ADR-007, ADR-020
- `architecture-freeze/architecture-decision-register.md` §3 ADR-P-004
