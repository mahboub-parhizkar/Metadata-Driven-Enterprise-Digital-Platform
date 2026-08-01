# Source of Truth Index

Precedence: accepted ADRs → frozen shared contracts → final freeze report → final cross-pack audit → detailed packs → high-level views → this control pack.

| Concern | Authoritative file | Secondary files | Owner | Usage rule |
|---|---|---|---|---|
| Architecture decisions | `architecture-freeze/adrs/*.md` | `architecture-freeze/architecture-decision-register.md` | Architecture Council | Follow accepted ADR text; amend only via new ADR |
| Freeze acceptance | `architecture-freeze/architecture-freeze-summary.md` | `architecture-approval-checklist.md`, `final-architecture-freeze-report.md` | Enterprise Platform Architect | Binding labels and permission matrix |
| Consistency | `architecture-freeze/final-cross-pack-consistency-audit.md` | `cross-pack-consistency-audit.md` | Enterprise Platform Architect | Use final audit for freeze verdicts |
| Traceability / URI closure | `architecture-freeze/remediation-traceability-matrix.md` | — | Enterprise Platform Architect | Evidence of Priority-0/1 closure |
| Glossary | `architecture-freeze/canonical-glossary.md` | Pack glossaries if any | Enterprise Platform Architect | Terms must match glossary |
| Event names | `architecture-freeze/event-name-map.md` | Pack catalogues | Enterprise Platform Architect | Prefer map + owning catalogue |
| Shared event envelope | `architecture-freeze/contracts/shared-event-envelope-v1.md` (+ `.schema.json`) | ADR-024 | Platform | All material Kafka facts |
| Shared error contract | `architecture-freeze/contracts/shared-error-contract-v1.md` (+ `.schema.json`) | ADR-025 | Platform | All REST errors |
| Tenant context | `architecture-freeze/contracts/tenant-context-contract-v1.md` | ADR-026, ADR-009 | Platform / Security | Protected ops fail closed |
| Metadata manifest | `architecture-freeze/contracts/metadata-manifest-v1.md` (+ `.schema.json`) | ADR-027 | Metadata Runtime | Published packages |
| Studio→Runtime handoff | `architecture-freeze/contracts/studio-runtime-handoff-v1.md` (+ OpenAPI) | ADR-021 | Studio + Runtime | Publication registration |
| Studio→Hub handoff | `architecture-freeze/contracts/studio-hub-handoff-v1.md` (+ OpenAPI) | ADR-022 | Studio + Hub | Design-time integration artifacts |
| Contract test DoD | `architecture-freeze/shared-contract-test-definition-of-done.md` | Pack test strategies | Quality | Contract PRs |
| Product Studio | `product-studio/` (esp. `07`, `10`, `06`) | ADR-006, ADR-020 | Product Studio | Design-time Draft ownership |
| Metadata Runtime | `metadata-runtime/` (esp. `03`–`06`, `10`) | ADR-007, ADR-020 | Metadata Runtime | Registry, activation, resolution |
| Integration Hub | `integration-hub/` (esp. `03`, `04`, `08`, `10`) | ADR-008, ADR-015–019 | Integration Hub | External I/O sole boundary |
| Motor Proposal/Quote | `insurance-domain/05-proposal-and-quote-architecture.md` | `02`, `11`, `12`, `16` | Proposal and Quote | Pre-contract SoR |
| Form Provider | `architecture-freeze/providers/form-provider-architecture.md` | `metadata-runtime/06` | Metadata Runtime Provider Registry | ADR-031 only Form+Rule set |
| Rule/Decision Provider | `architecture-freeze/providers/rule-decision-provider-architecture.md` | `metadata-runtime/06` | Metadata Runtime Provider Registry | ADR-031 only Form+Rule set |
| Quality / tests | ADR-013; pack `*test-strategy*` | `quality-gates.md`, fitness functions | Quality | Testcontainers + fitness |
| Security / tenancy | ADR-009; `architecture/05`, `09` | Tenant contract | Security | Trusted context |
| Operations / deploy | ADR-P-011; `architecture/04`, `08` | implementation-assumptions | Ops | Compose baseline; no K8s required |
| Authorization scope | ADR-031 | `implementation-authorization.md`, this pack | Governance | Agents must not expand |
| Deferred scope | `architecture-freeze/deferred-capabilities.md` | unresolved-items-register | Governance | Promote only via governance |
| Agent/branch governance | ADR-014 | `branch-and-worktree-strategy.md` | Delivery | No silent freeze edits |
| Implementation control | `docs/implementation-control/` | `AGENTS.md`, `.cursor/` | Governance | Lowest precedence; cannot override ADRs |

## Pack roots (must exist)

| Pack | Path |
|---|---|
| Foundation | `foundation/` |
| Enterprise Architecture Views | `architecture/` |
| Product Studio | `product-studio/` |
| Metadata Runtime | `metadata-runtime/` |
| Integration Hub | `integration-hub/` |
| Insurance Domain | `insurance-domain/` |
| Architecture Freeze | `architecture-freeze/` |
