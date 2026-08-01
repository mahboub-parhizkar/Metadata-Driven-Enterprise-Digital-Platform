# ADR-031 Business Journey

```text
Product author designs Motor Proposal/Quote metadata
→ Product Studio publishes immutable package
→ Metadata Runtime registers, activates, and resolves package
→ Form Runtime Provider renders Proposal form behavior
→ Rule/Decision Runtime Provider evaluates approved decisions
→ Proposal/Quote application owns Proposal business state
→ Proposal requests VerifyVehicle canonical operation
→ Integration Hub resolves simulator route
→ Integration Hub executes VerifyVehicle Simulator
→ Integration Hub normalizes result
→ Proposal applies result through its owned application command
```

## Ownership rules

| Concern | Owner |
|---|---|
| Proposal status / pre-contract state | Proposal and Quote |
| Integration Operation status | Integration Hub |
| Package lifecycle | Metadata Runtime |
| Drafts | Product Studio |
| External execution under ADR-031 | Hub **simulator** (not real provider) |

## Explicitly forbidden on this journey

- Production Policy issuance
- Billing or Payment triggers
- Claims capability
- Direct provider calls from Proposal
- Hub writes to Proposal tables
- Runtime reading Drafts
- Undefined `latest` resolution
