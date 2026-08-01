# PostgreSQL Module Ownership

## 1. Skill name

PostgreSQL Module Ownership

## 2. Purpose

Keep schemas/migrations/repositories inside the owning module.

## 3. When to use

Persistence design or migration stories.

## 4. Required inputs

- Module owner
- Entities

## 5. Authoritative architecture references

- ADR-002, ADR-P-006, ADR-017
- Rule `09-data-and-persistence-boundaries.mdc`

## 6. Preconditions

- Module identified; PostgreSQL default applies

## 7. Step-by-step procedure

1. Place tables in owned schema.
2. Own migrations in the module.
3. Ban foreign datasources.
4. Require tenantId on tenant-scoped entities.
5. Redis non-authoritative only.
6. Hub: Hub stores only.
7. Fitness function: no cross-module repository access.

## 8. Required outputs

Schema ownership map + migration plan + fitness checks.

## 9. Validation checklist

- [ ] No cross-module access
- [ ] Tenant columns present
- [ ] Hub has no domain migrations

## 10. Prohibited actions

- Shared DB tables across contexts
- Hub writing domain tables
- Alternate primary DB without ADR

## 11. Stop and escalation conditions

Stop on cross-module access proposal.

## 12. Example invocation

Proposal module schema for vehicle-verification request correlation fields.
