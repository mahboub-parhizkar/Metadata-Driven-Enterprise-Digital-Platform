# ADR-031 Architecture Component Map

| Component | Planned path | Role in vertical |
|---|---|---|
| Product Studio service + UI | `backend/product-studio-service`, `frontend/product-studio-ui` | Author Form/Rule drafts; publish |
| Metadata Runtime | `backend/metadata-runtime-service` | Register, activate, exact resolve |
| Form Runtime Provider | `backend/metadata-form-provider` | Execute form package |
| Rule/Decision Provider | `backend/metadata-rule-decision-provider` | Execute rule/decision package |
| Proposal/Quote module | `backend/insurance-core-proposal-quote` | Business SoR; request VerifyVehicle; apply result |
| Insurance Core app | `backend/insurance-core` | Assembly |
| Integration Hub | `backend/integration-hub-service` | Canonical VerifyVehicle |
| VerifyVehicle Simulator | `backend/integration-hub-verify-vehicle-simulator` | Simulated provider |
| Platform libs | `backend/platform-*` | Tenant, error, envelope, outbox, OTel |
| Contracts | `contracts/**` | OpenAPI + schemas |

```mermaid
sequenceDiagram
  participant STU as Product Studio
  participant MRT as Metadata Runtime
  participant PQ as Proposal Quote
  participant HUB as Integration Hub
  participant SIM as VV Simulator
  STU->>MRT: Publish/register package
  MRT->>MRT: Activate + exact resolve
  PQ->>MRT: Resolve Form/Rule packages
  MRT-->>PQ: Provider execution results
  PQ->>HUB: VerifyVehicle (tenant+idempotency)
  HUB->>SIM: Execute simulator instance
  SIM-->>HUB: Provider-shaped result
  HUB-->>PQ: Normalized outcome
  PQ->>PQ: Apply via domain command
```
