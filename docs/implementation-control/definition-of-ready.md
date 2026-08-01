# Definition of Ready

A story is Ready for implementation only when all apply:

- [ ] Authorizing ADR identified (ADR-031 or later explicit authorization)
- [ ] Scope classified AUTHORIZED or REQUIRED_FOUNDATION (`authorized-scope-matrix.md`)
- [ ] Architecture references listed (ADR + pack + contract paths that exist)
- [ ] Clear bounded-context owner
- [ ] APIs / events / schemas identified (contract-first)
- [ ] Persistence owner and schema impact identified
- [ ] Tenant / security impact assessed
- [ ] Test plan outlined (unit, component, contract, Testcontainers, fitness, tenant negatives)
- [ ] Observability needs noted
- [ ] Branch name + file ownership proposed
- [ ] Dependencies / merge order noted
- [ ] Stop conditions listed
- [ ] **No unresolved scope ambiguity** (UNKNOWN → not Ready)
- [ ] Human reviewed `/plan-implementation-story` output

If any item fails → not Ready. Do not start coding.
