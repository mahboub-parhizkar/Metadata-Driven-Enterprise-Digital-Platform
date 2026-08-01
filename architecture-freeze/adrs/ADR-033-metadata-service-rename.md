# ADR-033: Metadata Service Rename

## Title

Canonical Name Metadata Runtime — Deprecate Metadata Service

## Status

Accepted

## Date

2026-07-29

## Context

Packs and diagrams alternately say “Metadata Service” and “Metadata Runtime” (URI-TERM-001). The capability pack path is `metadata-runtime/`. Ambiguous naming causes wrong draft-save sequences and ownership confusion with Studio.

## Problem

What is the canonical name for the runtime metadata capability?

## Decision

Canonical name is **Metadata Runtime**. The term **Metadata Service** is **deprecated** in architecture documentation and new code module names. References in Foundation/Architecture must be updated to Metadata Runtime (Package Registry, Activation, Resolution, Provider Registry).

## Decision Details

1. Pack folder remains `metadata-runtime/`.
2. ADR-P-013 lists Metadata Runtime among the six packs.
3. Do not name new services `metadata-service` unless a temporary facade with explicit deprecation.
4. Distinguish Runtime Provider Registry from Hub Connector Registry in all renames.
5. Drafts remain Studio-owned; renaming must not imply Runtime stores drafts (URI-OWN-010).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Keep both names as synonyms indefinitely | Sustains TERM-001 defects |
| Rename pack to Metadata Service | Conflicts with Runtime semantics and path |
| “Metadata Platform” umbrella | Too vague; blurs Studio vs Runtime |

## Consequences

**Positive:** Terminological clarity; supports ADR-020.  
**Negative:** Doc churn across Foundation/Architecture.  
**Neutral:** Event names still need catalogue alignment separately.

## Affected Packs

- Metadata Runtime
- Foundation
- Enterprise Architecture Views
- Product Studio (cross-links)
- Insurance Domain references

## Affected Contracts

- Glossary entries
- OpenAPI titles/tags
- Diagram labels

## Migration or Remediation Notes

Global doc replace with review for false positives. Update Foundation sequences that save drafts to “Metadata Service.” Code packages may keep legacy artifact ids only with mapping notes.

## Validation Criteria

- [ ] New ADRs/docs use Metadata Runtime
- [ ] Glossary marks Metadata Service deprecated
- [ ] URI-TERM-001 can be closed after sweep evidence
- [ ] No new module named metadata-service in baseline templates

## References

- URI-TERM-001
- ADR-P-013, ADR-020
- `metadata-runtime/` pack
- Decision register §3 ADR-P-013
