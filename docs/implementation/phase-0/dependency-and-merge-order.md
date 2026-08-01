# Dependency and Merge Order

```mermaid
flowchart TD
  A[Repository Structure] --> B[Shared Contracts]
  A --> O[Observability]
  A --> F[Fitness Skeleton]
  A --> L[Local Compose]
  B --> T[Tenant Context]
  B --> API[OpenAPI Foundation]
  A --> M[Migration Tool Approval Gate]
  M --> P[Persistence/Migrations]
  P --> K[Kafka/Outbox]
  P --> TEST[Testing Foundation]
  API --> CI[CI Quality Gates]
  TEST --> CI
  F --> CI
  K --> CI
  CI --> READY[Phase 0 Exit Gate]
  READY --> ADR031[ADR-031 Stories]
```

## Serial constraints

1. Structure before everything.
2. Shared contracts before tenant and OpenAPI consumers.
3. **Migration tool approval** before persistence migrations.
4. Persistence before outbox atomicity proof and Testcontainers persistence ITs.
5. CI last among foundations.
6. ADR-031 business stories only after Phase 0 Exit Gate.

## Parallelizable

- Observability || Fitness || Local Compose (after structure)
- Tenant || OpenAPI (after shared contracts)
- Not: migrations before tool approval

## Module skeletons

Empty Studio/Runtime/Hub/Insurance-Core apps land with structure/build epic; business packages remain empty until ADR-031.
