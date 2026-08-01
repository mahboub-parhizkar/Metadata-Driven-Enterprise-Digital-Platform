# ADR-031 Event Plan

Prefer few events. Kafka is not request/response.

| Canonical Name (working) | Owner | Producer | Consumers | Trigger | Payload Summary | Aggregate | Partition Key | Version | Tenant | Idempotency | Outbox Owner |
|---|---|---|---|---|---|---|---|---|---|---|---|
| MetadataPackageRegistered | Runtime | Runtime | Studio UX / ops (optional) | Register success | packageId, digest | Package | packageId | v1 | Yes | eventId | Runtime |
| MetadataPackageActivated | Runtime | Runtime | Proposal/Runtime caches | Activation | packageId, keys | Activation | packageId | v1 | Yes | eventId | Runtime |
| IntegrationAttemptCompleted | Hub | Hub | Proposal apply (or sync-only) | Attempt terminal | operationId, attemptId, outcome | Attempt | operationId | v1 | Yes | attemptId | Hub |
| ProposalVehicleVerificationApplied | Proposal | Proposal | Observability / future | After apply command | proposalId, outcome | Proposal | proposalId | v1 | Yes | applyId | Proposal |

Finalize names via `event-name-map.md` + Hub/Insurance catalogues before code. Avoid event proliferation. If sync Hub response is sufficient for M1 apply, Kafka consumption may be optional but outbox still required for any published facts.
