# ADR-031 Metadata Package Plan

## Package types (authorized)

Form package · Rule/Decision package (Motor Proposal/Quote path)

## Identity / manifest / dependencies

- Content-addressed digest; Metadata Manifest v1 (`metadata-manifest-v1`)
- Dependency-locked; promotion moves same bytes (ADR-007/020)

## Lifecycle

Draft (Studio) → Publish/register (Runtime) → Activate → Exact resolve → Provider execute

## Forbidden

- Draft execution in production path
- Undefined `latest`
- Hot mutation of published bytes

## First Motor package contents (logical)

- Form definition for Motor Proposal intake / vehicle section as required by vertical
- Rule/Decision set for approved M1 decisions only (no Claims/Payment rules)

Evidence: digests, activation records, resolution audit.
