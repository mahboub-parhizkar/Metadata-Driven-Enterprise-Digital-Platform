# ADR-018: Hub Secrets by Reference

## Title

Secrets by Reference Only

## Status

Accepted

## Date

2026-07-29

## Context

Connectors need credentials, signing keys, and tokens. Packs forbid raw secrets in images, source, metadata packages, logs, workflow histories, and events. Hub APIs must not become secret exfiltration surfaces.

## Problem

How are secrets supplied to Integration Hub and related services?

## Decision

**Secrets by reference only** (HUB-D-009). Services store secret identifiers/references; secret material resides in an approved secret store/KMS. **No raw secret APIs** for routine connector configuration. Product choice for secret store/KMS remains open (URI-TECH-011) but the reference pattern is mandatory now.

## Decision Details

1. Connector Instances reference secrets; they do not embed secret values in Hub DB as cleartext configuration APIs.
2. Temporal histories, Kafka events, and OTel attributes must not contain raw secrets.
3. Metadata packages must not contain live credentials (ADR-022).
4. Studio must not hold live connector credentials.
5. Rotation is done in secret store; instances keep stable references where possible.

## Alternatives Considered

| Alternative | Why rejected |
|---|---|
| Secrets in Compose env committed to git | Leak risk |
| Secrets inside published packages | Package distribution leak |
| Hub API returns decrypted secrets to Studio | Expands blast radius |

## Consequences

**Positive:** Reduced leak surface; rotatable credentials.  
**Negative:** Local/dev needs secret-store stubs or sealed local refs.  
**Neutral:** KMS product ADR later.

## Affected Packs

- Integration Hub
- Product Studio
- Metadata Runtime (package contents)
- All services

## Affected Contracts

- Secret reference schema
- Connector Instance configuration APIs
- Logging/redaction standards

## Migration or Remediation Notes

Scrub any existing cleartext credential fields; rotate exposed secrets. Add redaction tests for logs/events.

## Validation Criteria

- [ ] Instance create/update APIs accept references, not raw passwords/keys
- [ ] Package scan/fitness rejects credential-like material patterns where feasible
- [ ] Workflow history fixtures contain no live secrets
- [ ] Docs never instruct committing `.env` production secrets

## References

- `integration-hub/09`, `10`
- HUB-D-009
- `architecture-freeze/implementation-assumptions.md` §8
- ADR-022
