# ADR-022: Studio Hub Integration Design Handoff

## Title

Studio → Hub Integration Design Handoff

## Status

Accepted

## Date

2026-07-29

## Context

Studio Mapping Designer and connector configuration UIs conflict with Hub ownership of live mapping execution and resilience (URI-OWN-015, URI-DUP-008, URI-API-015). Studio must author design-time artifacts without owning live retry/timeout/credentials.

## Problem

How do Studio-authored integration artifacts relate to Hub live bindings?

## Decision

- **Studio authors** mapping/connector **design-time** metadata and publishes immutable packages as needed.
- **Runtime** may hold/resolve **published package refs** consumed by integration design.
- **Hub owns live bindings**: Connector Definition/Version/Instance, mapping **execution**, routing, resilience (retry/timeout policies), callbacks, and credentials **by reference**.
- **Studio never owns** live retry/timeout SoR or live connector credentials.

## Decision Details

1. Resilience policy SoR = Hub (closes URI-OWN-015 direction).
2. Published mapping packages are inputs; Hub Mapping Runtime executes versioned mappings.
3. Preview in Studio mocks providers; no live credential use.
4. OpenAPI handoff Studio↔Hub is required before connector config UI production (URI-API-015).
5. Hub does not read Studio drafts (HUB-D-013).
6. Channel notification policy ≠ Hub connector resilience (URI-DUP-011) — keep separate.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Studio stores live retry/timeout as SoR | Conflicts with Hub; permanently disallowed (DEF-STU-005) |
| Hub authors all mappings only in Hub UI | Blocks designer experience; still need design-time pack |
| Runtime executes Hub mappings as metadata providers | Wrong registry (URI-OWN-021) |

## Consequences

**Positive:** Safe design-time UX; Hub remains execution SoR.  
**Negative:** Explicit publish/bind pipeline required.  
**Neutral:** Full OpenAPI still BLOCKING for config UI.

## Affected Packs

- Product Studio
- Integration Hub
- Metadata Runtime

## Affected Contracts

- Studio↔Hub mapping/connector metadata OpenAPI
- Published mapping package manifest sections
- Hub Instance binding APIs

## Migration or Remediation Notes

Remove Studio persistence of live resilience SoR. Migrate any such fields into Hub Instance/policy objects. Update Studio `13` language accordingly.

## Validation Criteria

- [ ] Studio APIs cannot set production connector credentials in cleartext
- [ ] Live retry/timeout changes go through Hub APIs only
- [ ] Hub execution tests never require Draft Workspace
- [ ] Design handoff contract tests once OpenAPI exists

## References

- URI-OWN-015, URI-DUP-008, URI-API-015
- ADR-008, ADR-016, ADR-018
- Hub `00`/`05`; Studio `13`
