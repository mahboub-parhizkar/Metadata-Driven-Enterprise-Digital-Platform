# Security and Tenant Foundation Plan

## Tenant Context

Source: trusted identity/gateway propagation → service validates → `tenant-context-contract-v1` (ADR-026). Missing/untrusted → **reject**.

## Propagation

REST (server-side authn) · DB (tenant columns) · Kafka (envelope tenant fields) · Temporal (context in headers carefully; no secrets) · Evidence (tenant-scoped)

## Authorization boundary

Gateway coarse; owning service final (ADR-009).

## Secrets

Secrets-by-reference (ADR-018). Simulator credentials local/non-prod only. No raw secrets in repo. No production credentials for ADR-031 CI.

## Logging

No restricted data/secrets in logs. Support/break-glass time-limited, reason-coded, audited.

## Negative tests

Cross-tenant read/write must fail closed — Phase 0 tenant story exit evidence.

## IdP / KMS

Product choices remain BEFORE-PROD / URI-TECH open — do not select production IdP/KMS in Phase 0 unless already approved elsewhere.
