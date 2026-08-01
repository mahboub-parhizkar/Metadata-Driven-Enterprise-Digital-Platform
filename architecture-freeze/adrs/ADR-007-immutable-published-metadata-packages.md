# ADR-007: Immutable Published Metadata Packages

## Title

Immutable Published Metadata Packages

## Status

Accepted

## Date

2026-07-29

## Context

Metadata (forms, rules, decisions, product definitions references, integration design artifacts) must be reproducible across environments. Mutable “latest” resolution and in-place package edits cause non-deterministic runtime behavior and audit gaps.

## Problem

What is the immutability and resolution model for published metadata packages?

## Decision

Published metadata packages are **immutable**, content-addressed (hashed), and dependency-locked. Runtime resolution uses **exact multi-dimensional keys**. Undefined **“latest”** resolution is forbidden. Runtime **never** falls back to drafts. Activation creates eligibility; it does not mutate package bytes. Promotion moves the **same package bytes** (does not rebuild).

## Decision Details

1. Object store holds immutable package bytes; Package Registry holds metadata (ADR-020).
2. Hash / digest binds bytes to registry records.
3. Resolution selects by exact key dimensions agreed for v1; overlays beyond agreed dims are deferred (DEF-MRT-001).
4. Hot package mutation is permanently disallowed (DEF-MRT-002).
5. Full PKI signing is deferred; hash integrity is required now (DEF-PLT-004 / URI-TECH-006).
6. Coverage Package ≠ Metadata Runtime Package ≠ Evidence Package (glossary).

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Mutable packages in place | Breaks audit and reproducibility |
| “Latest” pointer resolution | Non-deterministic; forbidden |
| Rebuild on promote | Violates promotion principle (DEF-MRT-003) |
| Draft fallback on cache miss | Plane separation violation |

## Consequences

**Positive:** Deterministic runtime; safe promotion; auditable lineage.  
**Negative:** More package versions; authors must publish to test production paths.  
**Neutral:** Manifest schema v1 frozen in ADR-027; signing policy still open for BEFORE-PROD.

## Affected Packs

- Product Studio
- Metadata Runtime
- Insurance Domain (product/coverage consumption)
- Integration Hub (published refs consumption)

## Affected Contracts

- Metadata Manifest v1 (ADR-027)
- Package Registry APIs
- Resolution key contract
- Publication events (pending catalogue alignment)

## Migration or Remediation Notes

Any “update package content” API must create a new package identity. Dual Studio/Runtime catalogues must designate Runtime Package Registry as authoritative metadata store (URI-OWN-002).

## Validation Criteria

- [ ] Mutating published package bytes fails closed in API tests
- [ ] Resolution tests reject missing exact keys (no silent latest)
- [ ] Promote copies/references same digest across environments
- [ ] Runtime never reads Draft Workspace in failure paths

## References

- `architecture-freeze/architecture-decision-register.md` §4 ADR-007; §7 MRT decisions
- ADR-020 Metadata Lifecycle Ownership
- ADR-027 Metadata Manifest v1
- `metadata-runtime/` pack
