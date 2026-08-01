# OpenAPI Contract-First

## 1. Skill name

OpenAPI Contract-First

## 2. Purpose

Require OpenAPI (and error contract) before implementation of REST endpoints.

## 3. When to use

Any new or changed REST API.

## 4. Required inputs

- API owner module
- Change intent

## 5. Authoritative architecture references

- ADR-003, ADR-025
- `contracts/shared-error-contract-v1.*`
- Pack API catalogues as applicable

## 6. Preconditions

- Owning module identified

## 7. Step-by-step procedure

1. Draft/update OpenAPI before code.
2. Apply shared Error Contract.
3. Explicit command endpoints for state changes.
4. Pagination for list resources.
5. Version path/headers per standard.
6. Plan Swagger exposure.
7. Add contract tests per shared DoD.

## 8. Required outputs

OpenAPI diff + error examples + contract test plan.

## 9. Validation checklist

- [ ] Spec precedes or accompanies code
- [ ] Error contract used
- [ ] No silent breaking change

## 10. Prohibited actions

- Coding endpoints without OpenAPI
- Ad-hoc error shapes
- Incompatible change without ADR

## 11. Stop and escalation conditions

Stop on incompatible break without ADR proposal.

## 12. Example invocation

Contract-first: POST VerifyVehicle under `/api/integration-hub/v1`.
