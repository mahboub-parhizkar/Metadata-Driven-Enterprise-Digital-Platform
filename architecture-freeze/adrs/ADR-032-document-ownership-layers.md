# ADR-032: Document Ownership Layers

## Title

Document Ownership Layers

## Status

Accepted

## Date

2026-07-29

## Context

Architecture suggested platform ownership of document business association, while Insurance Document owns business evidence (URI-OWN-020). Notification/Document intent vs Hub transport is an intentional split (URI-DUP-010). Implementers need a three-layer model.

## Problem

Who owns document rendering, insurance evidence, and transport?

## Decision

Three-layer document ownership:

1. **Document Service (platform)** — file/object mechanics, storage references, generic render/generation pipelines as platform capability.
2. **Insurance Document (domain)** — business evidence association (what the document means on Proposal/Policy/Claim), retention as insurance evidence, domain lifecycle.
3. **Integration Hub** — **transport only** for external signature/archive/provider document I/O; does not own business association or replace Insurance Document SoR.

Render ≠ evidence ownership ≠ transport.

## Decision Details

1. Hub may call external e-sign/archive providers via canonical ops; domain applies evidence state.
2. Metadata-driven Form render may use Document Service + Runtime-resolved templates without Hub.
3. Architecture `01` language claiming platform owns business association must be corrected to this model.
4. Insurance Documents Part VII API completeness remains URI-API-001; ownership is set here.
5. Packages named “Evidence Package” (regulatory) are distinct from file blobs and metadata packages.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Hub owns document evidence | Wrong SoR; transport conflation |
| Platform owns insurance associations | Conflicts with Insurance Document |
| Single monolith Document context | Hides layer concerns |

## Consequences

**Positive:** Clears OWN-020 direction; glossary-friendly.  
**Negative:** More handoffs for signed docs.  
**Neutral:** Document Service product details follow platform delivery.

## Affected Packs

- Enterprise Architecture Views
- Insurance Domain
- Integration Hub
- Foundation
- Metadata Runtime / Studio (templates)

## Affected Contracts

- Document Service APIs
- Insurance Document APIs/events
- Hub document transport ops
- Evidence association model

## Migration or Remediation Notes

Fix Architecture §23.1 association claims. Ensure Hub document ops end in domain evidence commands, not Hub-only “business filed” state.

## Validation Criteria

- [ ] Insurance evidence records owned in Insurance Document schema
- [ ] Hub stores transport/evidence-of-integration, not policy document meaning
- [ ] Render pipeline can operate without Hub for internal docs
- [ ] Architecture docs match three-layer model

## References

- URI-OWN-020, URI-DUP-010, URI-API-001
- Implementation assumptions §9.4
- ADR-008, ADR-017
