# ADR-031 Agent Work Allocation

| Role | Allowed | Forbidden | Branch examples | Reviewer |
|---|---|---|---|---|
| Studio Agent | Drafts/publish client | Live connectors; domain SoR | `feature/adr031-studio-motor-draft` | Studio owner |
| Runtime Agent | Registry/activate/resolve/providers | Draft DB; Hub SDKs | `feature/adr031-mrt-publish-resolve`, form/rule branches | Runtime owner |
| Hub Agent | VerifyVehicle + simulator | Domain JDBC; real providers | `feature/adr031-hub-verify-vehicle-simulator` | Integration Owner |
| Proposal Agent | Proposal/Quote + apply | Provider SDKs; Policy/Billing | `feature/adr031-proposal-*` | Domain owner |
| Contracts Agent | OpenAPI/events | Scope expansion | contract branches | Compliance |
| Architecture Compliance Reviewer | Reviews/fitness | Feature coding while reviewing | n/a | Architecture owner |
| Human Merge Authority | Merges after gates | — | — | — |

Foreground agents for first Hub simulator and Proposal apply stories.
