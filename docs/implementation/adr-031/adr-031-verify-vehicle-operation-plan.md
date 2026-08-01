# VerifyVehicle Operation Plan

## Canonical request / result / errors

Defined in Hub OpenAPI (to be published under Increment 6). Uses shared Error Contract. Includes tenant context and Idempotency-Key.

## Lifecycle

Create Operation → create Attempt → route to simulator Instance → map request → execute → map response → store evidence → return normalized result / emit integration fact.

## Routing / mapping

Versioned Mapping; Connector Definition/Version/Instance (ADR-016). Provider DTOs isolated in Hub ACL.

## Result delivery

Sync API response to Proposal client and/or `IntegrationAttemptCompleted` fact. Proposal **apply command** owns business state update.

## Prohibited

- Real provider integration
- Provider DTO leakage outside Hub
- Hub write to Proposal tables
- Automatic Policy issuance
- Financial effects
