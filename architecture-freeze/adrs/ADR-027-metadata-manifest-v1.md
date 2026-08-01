# ADR-027: Metadata Manifest v1

## Title

Metadata Manifest Version 1

## Status

Accepted

## Date

2026-07-29

## Context

Published packages need a stable manifest for identity, digest, dependencies, artifact types, and evidence headers. URI-TECH-010 / URI-GAP-003 mark Manifest v1 as BLOCKING for package interoperability.

## Problem

What manifest format identifies and validates immutable metadata packages?

## Decision

Freeze **Metadata Manifest v1** as the required metadata document inside/alongside each published package. Manifest binds package identity to content digest, declares artifacts and dependencies, and supports Runtime registration/resolution. Full PKI signing remains deferred; **hash integrity is mandatory**.

## Decision Details

Manifest v1 must include:

1. `manifestVersion` = `1`
2. `packageId` / unique package identity
3. `contentDigest` (hash algorithm + value)
4. `createdAt`, `createdBy` (principal/system)
5. `tenantScope` rules as applicable (or explicit multi-tenant package policy)
6. `artifacts[]` — type, path/ref, digest
7. `dependencies[]` — locked package refs/digests
8. `metadataEngineHints` — e.g. Form/Rule/Decision provider requirements
9. Optional evidence/headers section for provenance (non-secret)

Disambiguation: Metadata Runtime Package ≠ Coverage Package ≠ Evidence Package (URI-TERM-003).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Unsigned mutable descriptors | Breaks immutability |
| Ad-hoc zip without manifest | Non-interoperable |
| Require PKI before any packages | Unnecessarily blocks M1 (DEF-PLT-004) |

## Consequences

**Positive:** Interoperable Studio→Runtime handoff.  
**Negative:** Producers must compute digests correctly.  
**Neutral:** JSON Schema file materialization is the next engineering task under this ADR.

## Affected Packs

- Product Studio
- Metadata Runtime
- Insurance Domain (consumers)
- Integration Hub (published mapping refs)

## Affected Contracts

- Manifest JSON Schema v1
- Package registration validation
- Resolution inputs

## Migration or Remediation Notes

Reject packages missing manifestVersion 1 in Runtime registration. Provide Studio publisher library for digest+manifest generation.

## Validation Criteria

- [ ] Registration rejects digest mismatch
- [ ] Manifest schema published and referenced by Studio/Runtime
- [ ] Dependencies are exact locks (no floating latest)
- [ ] No credentials in manifest fixtures

## References

- URI-TECH-010, URI-GAP-003, URI-TERM-003
- ADR-007, ADR-020, ADR-021
- Runtime pack manifest sections
