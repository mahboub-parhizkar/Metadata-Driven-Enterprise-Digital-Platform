# Billing, Payments, and Collections Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-BPC-009  
Owner: Insurance Billing and Payments Domain Architect  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the architecture for Billing, Payments, and Collections within the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

These capabilities govern how contractual insurance pricing becomes:

- financial obligations;
- invoices;
- installments;
- receivables;
- charges;
- credits;
- adjustments;
- payment transactions;
- payment allocations;
- refunds;
- delinquency;
- collection cases;
- write-offs;
- reconciliation evidence.

The architecture establishes strict separation between:

- Premium Calculation;
- Written Premium;
- Billing Obligation;
- Invoice;
- Receivable;
- Payment;
- Payment Allocation;
- Refund Obligation;
- Refund Execution;
- Collection Case;
- Commission;
- Accounting Entry.

The separation is essential because these values may be related but are not interchangeable.

Billing owns amounts due or owed.

Payment owns money movement and allocation execution.

Collections owns delinquency handling and collection strategy.

Policy Administration owns Policy status.

Claims owns Claim Payment Authorization.

Commission owns intermediary remuneration.

The architecture shall prevent common implementation failures such as:

- treating a Rating Result as an Invoice;
- treating a Payment-provider response as the Billing ledger;
- storing all financial behavior in Policy Administration;
- allowing Payment to modify Policy status;
- allowing Collections to cancel a Policy directly;
- marking a refund as paid when only a Refund Obligation exists;
- allocating a Payment more than once;
- creating duplicate invoices from repeated Policy events;
- deriving balances from event history without an authoritative receivable model;
- merging claim payments and premium payments without explicit purpose;
- losing financial history through in-place balance updates;
- using workflow history as the financial system of record;
- storing payment credentials inside insurance domain tables;
- allowing cross-tenant financial access through search or support tools.

This document defines:

- bounded-context responsibilities;
- Billing Account;
- Billing Plan;
- Invoice;
- Invoice Line;
- Installment;
- Receivable;
- Charge;
- Credit;
- Adjustment;
- Billing Balance;
- Payment;
- Payment Attempt;
- Payment Allocation;
- Refund Obligation;
- Refund Payment;
- Delinquency;
- Collection Case;
- Promise to Pay;
- Write-Off;
- Policy cancellation coordination;
- Claims payment boundary;
- Commission boundary;
- Accounting and reconciliation boundary;
- APIs;
- events;
- persistence;
- security;
- privacy;
- observability;
- operations;
- testing;
- migration;
- first motor-insurance financial slice;
- risks;
- governance;
- acceptance criteria.

---

## 2. Relationship to Other Documents

This document follows:

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`
- `insurance-domain/07-endorsement-renewal-and-cancellation.md`
- `insurance-domain/08-claims-architecture.md`

It precedes:

1. `insurance-domain/10-party-broker-and-commission.md`
2. `insurance-domain/11-insurance-api-and-event-catalogue.md`
3. `insurance-domain/12-insurance-integration-map.md`
4. `insurance-domain/13-regulatory-security-and-audit.md`
5. `insurance-domain/14-insurance-data-and-reporting.md`
6. `insurance-domain/15-insurance-test-strategy.md`
7. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on:

- Policy Administration;
- Endorsement;
- Renewal;
- Cancellation and Reinstatement;
- Claims;
- Party and Intermediary;
- Commission;
- Integration Hub;
- Workflow Runtime;
- Rule Runtime;
- Decision Runtime;
- Notification Service;
- Insurance Document;
- Identity;
- Tenant Management;
- Audit;
- Reporting;
- Search;
- File Storage;
- OpenTelemetry;
- PostgreSQL;
- Redis;
- Kafka.

---

## 3. Audience

Primary readers include:

- Billing Domain Architects;
- Payment Domain Architects;
- Collections Domain Architects;
- finance product owners;
- insurance operations teams;
- policy operations teams;
- collections teams;
- payment operations teams;
- reconciliation teams;
- claims teams;
- commission teams;
- backend engineers;
- API architects;
- event architects;
- integration architects;
- workflow architects;
- data architects;
- security architects;
- QA engineers;
- operations engineers;
- reporting teams;
- regulatory and audit teams;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- Billing Accounts;
- Billing Plans;
- invoices;
- invoice lines;
- installments;
- receivables;
- charges;
- credits;
- adjustments;
- balances;
- payment initiation;
- payment receipt;
- payment attempts;
- payment confirmation;
- payment allocation;
- reversals;
- overpayments;
- refunds;
- delinquency;
- grace periods;
- collection cases;
- reminders;
- promises to pay;
- non-payment cancellation requests;
- write-offs;
- reconciliation;
- APIs;
- events;
- persistence;
- security;
- operations;
- testing;
- migration;
- first motor-insurance financial slice.

### 4.2 Out of Scope

- general ledger implementation;
- bank-accounting system;
- actuarial premium calculation;
- policy contract ownership;
- claim adjudication;
- commission calculation internals;
- taxation-engine internals;
- collections agency vendor selection;
- payment gateway vendor selection;
- final accounting standards;
- final jurisdiction-specific collection law;
- final user-interface design;
- final production capacity targets.

---

## 5. Architectural Objectives

The architecture shall:

1. Make Billing the authoritative owner of receivables and amounts due.
2. Make Payment the authoritative owner of payment execution and allocation.
3. Make Collections the authoritative owner of delinquency cases and strategies.
4. Keep Policy status independent from Billing and Collections status.
5. Separate Premium Calculation from Billing Obligation.
6. Separate Refund Obligation from Refund Payment.
7. Prevent duplicate invoices, payments, allocations, and refunds.
8. Preserve append-only financial evidence.
9. Support installments, partial payment, overpayment, and reversal.
10. Support policy issuance, endorsement, renewal, and cancellation adjustments.
11. Support claim-payment execution through a separate payment purpose.
12. Support reconciliation with payment providers, banks, and accounting systems.
13. Support multi-tenant and multi-currency behavior.
14. Support strong authorization, audit, and separation of duties.
15. Use workflows for coordination, not financial truth.
16. Remain correct when Redis, Search, or external providers are unavailable.
17. Support migration from legacy billing and payment systems.
18. Support phased motor-insurance implementation.

---

# Part I — Context Boundaries

---

## 6. Billing Context

Billing owns:

- Billing Account;
- Billing Plan;
- Invoice;
- Invoice Line;
- Installment;
- Receivable;
- Charge;
- Credit;
- Adjustment;
- Refund Obligation;
- Billing Balance;
- Billing Status;
- Financial Obligation Reference;
- Billing Reconciliation Record;
- Billing Transition History.

Billing does not own:

- Policy;
- Rating Result;
- Payment-provider transaction;
- Payment Allocation execution;
- Collection Case;
- Claim;
- Commission Settlement;
- General Ledger.

---

## 7. Payment Context

Payment owns:

- Payment;
- Payment Attempt;
- Payment Method Reference;
- Payment Confirmation;
- Payment Reversal;
- Payment Allocation;
- Refund Payment;
- Provider Transaction Reference;
- Payment Reconciliation Result;
- Payment Transition History.

Payment does not own:

- Invoice;
- Receivable;
- Policy;
- Claim liability;
- Collection Case;
- Commission Agreement;
- payment credentials stored by external providers.

---

## 8. Collections Context

Collections owns:

- Delinquency;
- Collection Case;
- Collection Stage;
- Reminder;
- Promise to Pay;
- Grace Period;
- Escalation;
- Collection Assignment;
- Write-Off Recommendation;
- Non-Payment Cancellation Request;
- Collection Resolution.

Collections does not own:

- Invoice;
- Receivable;
- Payment;
- Policy cancellation;
- general ledger;
- external agency account.

---

## 9. System-of-Record Matrix

| Business Fact | Authoritative Owner |
|---|---|
| Written Premium Snapshot | Policy Administration |
| Invoice and Receivable | Billing |
| Payment Transaction | Payment |
| Payment Allocation | Payment |
| Refund Obligation | Billing |
| Refund Payment | Payment |
| Delinquency | Collections |
| Collection Case | Collections |
| Policy Status | Policy Administration |
| Cancellation Decision | Cancellation and Reinstatement |
| Claim Payment Authorization | Claims |
| Commission Accrual | Commission |
| Accounting Entry | External accounting or future ledger capability |
| Payment connector configuration | Integration Hub |
| Current Party | Party and Intermediary |

---

## 10. Context Interaction

```mermaid
flowchart LR
    Policy["Policy Administration"]
    Endorsement["Endorsement"]
    Renewal["Renewal"]
    Cancellation["Cancellation and Reinstatement"]
    Claims["Claims"]
    Billing["Billing"]
    Payment["Payment"]
    Collections["Collections"]
    Commission["Commission"]
    Integration["Integration Hub"]
    Docs["Insurance Document"]
    Notify["Notification Service"]
    Accounting["Accounting or ERP"]

    Policy --> Billing
    Endorsement --> Billing
    Renewal --> Billing
    Cancellation --> Billing

    Billing --> Payment
    Billing --> Collections
    Collections --> Cancellation

    Claims --> Payment
    Payment --> Commission
    Policy --> Commission

    Payment --> Integration
    Billing --> Docs
    Collections --> Notify
    Billing --> Accounting
    Payment --> Accounting
```

---

# Part II — Financial Concept Separation

---

## 11. Premium Calculation

Premium Calculation is owned by Rating.

It represents calculated price before contractual and financial processing.

It may include:

- base premium;
- discounts;
- loadings;
- taxes;
- fees;
- minimum premium;
- rounding;
- proration.

It is not an Invoice.

---

## 12. Written Premium

Written Premium is preserved in Policy as the accepted contractual price for a Policy transaction.

It is not:

- receivable;
- payment;
- earned premium;
- collected amount;
- accounting revenue.

---

## 13. Billing Obligation

A Billing Obligation is Billing’s interpretation of a Policy transaction into amounts due or owed.

Source transactions may include:

- issuance;
- endorsement;
- renewal;
- cancellation;
- reinstatement;
- fee;
- correction.

---

## 14. Invoice

An Invoice is a formal request for payment containing one or more Invoice Lines.

An Invoice may include:

- premium;
- tax;
- fee;
- adjustment;
- credit;
- prior balance;
- installment amount.

---

## 15. Receivable

A Receivable is an amount owed and available for allocation.

An Invoice may create one or more Receivables.

---

## 16. Payment

A Payment is money received, initiated, confirmed, failed, reversed, or refunded.

It is independent from Invoice state until allocation occurs.

---

## 17. Payment Allocation

Payment Allocation links a confirmed Payment amount to one or more Receivables.

Allocation is explicit and idempotent.

---

## 18. Refund Obligation

Refund Obligation is an amount Billing determines is owed to a Party.

It is not considered paid until Payment executes and confirms the refund.

---

## 19. Collection Case

Collection Case is an operational process for delinquent obligations.

It does not own Receivable or Policy status.

---

## 20. Accounting Entry

Accounting Entry belongs to a future internal ledger or external accounting system.

Billing and Payment emit or export controlled accounting facts.

They shall not pretend that operational balances are the full enterprise ledger.

---

# Part III — Billing Account

---

## 21. Billing Account Definition

A Billing Account groups financial obligations for one payer relationship.

Canonical fields:

```text
billingAccountId
tenantId
payerPartyId
currency
billingMethod
status
policyReferences
defaultBillingPlanId
currentBalance
creditBalance
createdAt
updatedAt
aggregateVersion
```

---

## 22. Billing Account Scope

A Billing Account may be scoped to:

- one Policy;
- one customer across Policies;
- one broker;
- one group account;
- one employer or affinity group.

The initial motor slice should use one Billing Account per Policy and payer.

---

## 23. Billing Account Status

Recommended statuses:

```text
OPEN
CURRENT
DELINQUENT
SUSPENDED
CLOSED
WRITTEN_OFF
```

Billing Account status does not directly determine Policy status.

---

## 24. Billing Account Invariants

- tenant is mandatory;
- payer Party is explicit;
- one base currency unless multi-currency is explicitly supported;
- balance is derived from owned financial transactions;
- status changes through owned commands;
- closed accounts cannot accept new obligations without reopening;
- cross-tenant Policy references are rejected;
- current balance cannot be updated outside Billing transaction logic.

---

# Part IV — Billing Plan and Installments

---

## 25. Billing Plan

Billing Plan defines how a Billing Obligation is scheduled.

Canonical fields:

```text
billingPlanId
tenantId
planCode
frequency
installmentCount
depositRequirement
dueDateRule
gracePeriodRule
lateFeePolicyReference
paymentMethodRequirement
effectiveInterval
status
```

---

## 26. Billing Plan Types

Examples:

```text
PAID_IN_FULL
MONTHLY
QUARTERLY
SEMI_ANNUAL
CUSTOM_SCHEDULE
```

---

## 27. Installment

Canonical fields:

```text
installmentId
billingAccountId
policyId
policyTermId
sequenceNumber
dueDate
originalAmount
outstandingAmount
currency
status
invoiceId
```

---

## 28. Installment Status

Recommended values:

```text
SCHEDULED
INVOICED
PARTIALLY_PAID
PAID
OVERDUE
CANCELLED
WAIVED
WRITTEN_OFF
```

---

## 29. Due Date Rules

Due dates may depend on:

- Policy effective date;
- issue date;
- billing cycle;
- business day;
- jurisdiction;
- payment method;
- grace period;
- renewal date.

Due-date logic is versioned and auditable.

---

## 30. Plan Changes

Plan changes may occur due to:

- customer request;
- endorsement;
- payment failure;
- reinstatement;
- renewal;
- operational correction.

A plan change shall not rewrite paid historical installments.

---

# Part V — Invoice and Receivable Architecture

---

## 31. Invoice Aggregate

Canonical fields:

```text
invoiceId
invoiceNumber
tenantId
billingAccountId
policyId
policyTermId
status
issueDate
dueDate
currency
totalAmount
outstandingAmount
lineCount
createdAt
updatedAt
aggregateVersion
```

---

## 32. Invoice Status

Recommended values:

```text
DRAFT
ISSUED
PARTIALLY_PAID
PAID
OVERDUE
CANCELLED
CREDITED
WRITTEN_OFF
```

---

## 33. Invoice Line

Canonical fields:

```text
invoiceLineId
invoiceId
lineType
sourceTransactionType
sourceTransactionId
coverageReference
servicePeriod
amount
taxAmount
feeAmount
currency
reasonCode
contentHash
```

---

## 34. Invoice Line Types

Examples:

```text
PREMIUM
TAX
FEE
ENDORSEMENT_ADJUSTMENT
RENEWAL_PREMIUM
CANCELLATION_CREDIT
REINSTATEMENT_FEE
LATE_FEE
WRITE_OFF
OTHER
```

---

## 35. Receivable Aggregate or Entity

Initial recommendation:

> Model Receivable as a strongly controlled child entity of Invoice or Billing Account, with an independent identifier and allocation history.

Canonical fields:

```text
receivableId
invoiceLineId
billingAccountId
originalAmount
outstandingAmount
currency
dueDate
status
createdAt
updatedAt
version
```

---

## 36. Receivable Status

Recommended values:

```text
OPEN
PARTIALLY_SATISFIED
SATISFIED
OVERDUE
CREDITED
WRITTEN_OFF
CANCELLED
```

---

## 37. Invoice Invariants

1. Tenant is mandatory.
2. Currency is explicit.
3. Invoice total equals line totals.
4. Outstanding amount equals open Receivables.
5. Issued Invoice is immutable except through controlled adjustment.
6. Paid Invoice cannot become unpaid without Payment reversal or adjustment.
7. Duplicate source transaction cannot create duplicate obligation.
8. Invoice Number is unique within configured tenant scope.
9. Cross-tenant source references are rejected.
10. State and outbox commit atomically.

---

# Part VI — Charges, Credits, and Adjustments

---

## 38. Charge

Charge increases an amount owed.

Sources:

- issuance;
- endorsement premium increase;
- renewal;
- reinstatement fee;
- late fee;
- correction.

---

## 39. Credit

Credit reduces an amount owed.

Sources:

- endorsement premium decrease;
- cancellation;
- correction;
- goodwill adjustment;
- overpayment transfer;
- tax correction.

---

## 40. Adjustment

Adjustment records a controlled change to Billing state.

Canonical fields:

```text
adjustmentId
billingAccountId
sourceTransactionId
adjustmentType
amount
currency
reasonCode
effectiveAt
approvedBy
createdAt
```

---

## 41. Adjustment Types

Examples:

```text
CHARGE
CREDIT
REVERSAL
CORRECTION
WRITE_OFF
REFUND_OBLIGATION
TRANSFER
```

---

## 42. Adjustment Rules

- no direct balance edit;
- every adjustment has source and reason;
- high-impact adjustment requires approval;
- reversal references original transaction;
- currency must match account unless explicit conversion architecture exists;
- audit and outbox required.

---

# Part VII — Billing Event Intake

---

## 43. Policy Issuance Intake

Billing receives:

```text
CreatePolicyBillingObligation
- policyId
- policyTermId
- policyVersionId
- transactionType
- payerPartyId
- currency
- premiumComponents
- taxes
- fees
- billingPlanPreference
- effectiveAt
- sourceHash
- idempotencyKey
```

---

## 44. Endorsement Intake

Billing receives:

```text
CreateEndorsementBillingAdjustment
- endorsementId
- policyId
- policyTermId
- resultingPolicyVersionId
- effectiveAt
- premiumDifference
- taxDifference
- feeDifference
- sourceHash
- idempotencyKey
```

---

## 45. Renewal Intake

Billing receives:

```text
CreateRenewalBillingObligation
- renewalId
- policyId
- newPolicyTermId
- initialPolicyVersionId
- payerPartyId
- premium
- taxes
- fees
- billingPlanPreference
- sourceHash
- idempotencyKey
```

---

## 46. Cancellation Intake

Billing receives:

```text
CreateCancellationBillingAdjustment
- cancellationId
- policyId
- policyTermId
- resultingPolicyVersionId
- effectiveAt
- premiumAdjustment
- taxAdjustment
- feeAdjustment
- cancellationMethod
- sourceHash
- idempotencyKey
```

---

## 47. Intake Idempotency

Billing shall prevent duplicate financial obligations using:

- tenant;
- source context;
- source transaction ID;
- source Policy Version;
- command type;
- idempotency key;
- source hash.

---

# Part VIII — Payment Architecture

---

## 48. Payment Definition

Payment represents one money-movement record.

Payment purposes may include:

- premium collection;
- claim payment;
- refund;
- commission settlement;
- recovery receipt;
- miscellaneous approved purpose.

Purpose is explicit.

---

## 49. Payment Aggregate

Canonical fields:

```text
paymentId
tenantId
paymentReference
paymentPurpose
payerPartyId
payeePartyId
amount
currency
status
paymentMethodReference
providerTransactionReference
receivedAt
confirmedAt
failedAt
reversedAt
createdAt
updatedAt
aggregateVersion
```

---

## 50. Payment Status

Recommended values:

```text
CREATED
PENDING
AUTHORIZED
CONFIRMED
FAILED
CANCELLED
REVERSED
PARTIALLY_REVERSED
REFUNDED
```

---

## 51. Payment Attempt

Canonical fields:

```text
paymentAttemptId
paymentId
attemptNumber
connectorId
providerReference
status
requestedAt
completedAt
failureCode
failureCategory
retryable
```

---

## 52. Payment Method Reference

Payment stores only a secure reference such as:

- provider token;
- bank mandate reference;
- masked account reference;
- wallet reference;
- cheque reference;
- cash receipt reference.

Raw payment credentials shall not enter insurance databases.

---

## 53. Payment Initiation

Payment may be initiated by:

- customer;
- broker;
- Billing autopay;
- Claims authorization;
- Commission settlement;
- refund workflow;
- internal operations.

---

## 54. Payment Provider Boundary

Payment uses Integration Hub for:

- authorize payment;
- capture payment;
- query status;
- reverse payment;
- issue refund;
- retrieve settlement report.

Provider-specific statuses are normalized.

---

## 55. Payment Confirmation

Payment is confirmed only after:

- provider confirmation;
- bank confirmation;
- approved cash or cheque posting;
- reconciliation confirmation according to payment method.

A user-interface success message alone is insufficient.

---

## 56. Payment Failure

Failure classification:

```text
VALIDATION
AUTHORIZATION
INSUFFICIENT_FUNDS
EXPIRED_METHOD
PROVIDER_UNAVAILABLE
TIMEOUT
DUPLICATE
COMPLIANCE
UNKNOWN
```

Retry policy depends on classification.

---

# Part IX — Payment Allocation

---

## 57. Allocation Definition

Payment Allocation applies confirmed money to one or more Receivables.

Canonical fields:

```text
allocationId
tenantId
paymentId
receivableId
amount
currency
allocatedAt
allocationOrder
status
reversalReference
idempotencyKey
```

---

## 58. Allocation Status

Recommended values:

```text
PENDING
ALLOCATED
REVERSED
PARTIALLY_REVERSED
```

---

## 59. Allocation Invariants

1. Payment must be confirmed or approved for allocation.
2. Allocation currency must match.
3. Total allocations cannot exceed available payment.
4. Allocation cannot exceed outstanding Receivable.
5. Repeated allocation request is idempotent.
6. Allocation reversal references original allocation.
7. Billing and Payment updates are coordinated safely.
8. Cross-tenant allocation is prohibited.

---

## 60. Allocation Strategy

Possible strategies:

- explicit Invoice;
- oldest due first;
- policy-specific;
- installment-specific;
- customer-selected;
- configured priority;
- manual allocation.

The selected strategy is versioned and recorded.

---

## 61. Allocation Coordination

Recommended flow:

1. Payment confirms money.
2. Payment creates Allocation intent.
3. Billing validates Receivable availability.
4. Payment records Allocation.
5. Billing reduces outstanding amount through an authenticated command.
6. both contexts emit events.
7. reconciliation verifies consistency.

Distributed coordination requires idempotency and reconciliation.

---

## 62. Partial Payment

Partial payment:

- reduces one or more Receivables;
- updates Invoice to partially paid;
- may leave Installment overdue;
- may alter Collection Case state;
- preserves original obligation.

---

## 63. Overpayment

Overpayment may become:

- unallocated balance;
- customer credit;
- transfer to another Receivable;
- Refund Obligation.

Business policy determines handling.

---

## 64. Payment Reversal

Reversal requires:

- original Payment;
- provider confirmation;
- authority;
- reversal reason;
- allocation reversal;
- Billing reinstatement of Receivable;
- Collections impact;
- audit.

---

# Part X — Refund Architecture

---

## 65. Refund Obligation

Billing creates Refund Obligation from:

- cancellation;
- endorsement credit;
- overpayment;
- correction;
- failed service;
- commission adjustment where applicable.

Canonical fields:

```text
refundObligationId
tenantId
billingAccountId
sourceTransactionId
payeePartyId
amount
currency
status
createdAt
approvedAt
paymentReference
aggregateVersion
```

---

## 66. Refund Obligation Status

Recommended values:

```text
CREATED
APPROVAL_PENDING
APPROVED
PAYMENT_REQUESTED
PARTIALLY_PAID
PAID
REJECTED
CANCELLED
REVERSED
```

`PAID` requires Payment confirmation.

---

## 67. Refund Execution

Billing sends:

```text
ExecuteRefund
- refundObligationId
- payeePartyId
- amount
- currency
- paymentMethodReference
- approvalEvidence
- idempotencyKey
```

Payment owns execution.

---

## 68. Refund Controls

- payee verification;
- sanctions or compliance check where required;
- separation of duties;
- duplicate prevention;
- approved amount;
- source transaction evidence;
- secure payment method;
- reconciliation.

---

# Part XI — Delinquency and Collections

---

## 69. Delinquency

A Receivable becomes delinquent according to:

- due date;
- grace period;
- payment status;
- jurisdiction;
- billing plan;
- dispute status;
- collection hold.

---

## 70. Delinquency Record

Canonical fields:

```text
delinquencyId
tenantId
billingAccountId
receivableIds
delinquentAmount
currency
startedAt
gracePeriodEnd
severity
status
reasonCode
```

---

## 71. Collection Case

Canonical fields:

```text
collectionCaseId
tenantId
billingAccountId
caseNumber
status
stage
delinquentAmount
currency
assignedOwner
strategyReference
openedAt
updatedAt
aggregateVersion
```

---

## 72. Collection Status

Recommended values:

```text
OPEN
REMINDER
PROMISE_TO_PAY
ESCALATED
CANCELLATION_REQUESTED
AGENCY_ASSIGNED
RESOLVED
WRITTEN_OFF
CLOSED
```

---

## 73. Collection Stages

Example stages:

1. courtesy reminder;
2. overdue notice;
3. grace period;
4. final notice;
5. cancellation review;
6. external agency;
7. write-off review.

Stages are tenant and jurisdiction specific.

---

## 74. Promise to Pay

Canonical fields:

```text
promiseToPayId
collectionCaseId
partyId
promisedAmount
currency
promisedDate
status
createdAt
fulfilledAt
brokenAt
```

---

## 75. Collection Strategy

Strategy may consider:

- amount;
- age;
- Policy status;
- payment history;
- customer segment;
- dispute;
- jurisdiction;
- broker relationship;
- risk of cancellation;
- vulnerability policy.

Decision Runtime may recommend strategy.

Collections owns the case and action decision.

---

## 76. Non-Payment Cancellation Request

Collections sends:

```text
RequestNonPaymentCancellation
- collectionCaseId
- policyId
- billingAccountId
- delinquencyEvidence
- noticeEvidence
- earliestEffectiveDate
- amountOutstanding
- currency
- idempotencyKey
```

Cancellation and Reinstatement validates and approves the cancellation process.

Collections cannot change Policy status directly.

---

## 77. Collection Resolution

Possible resolutions:

- full payment;
- partial payment and plan;
- promise fulfilled;
- dispute resolved;
- cancellation completed;
- account written off;
- manual settlement;
- external agency transfer.

---

# Part XII — Write-Off

---

## 78. Write-Off Definition

Write-Off is a controlled decision to stop treating part or all of a Receivable as collectible operationally.

It is not deletion.

---

## 79. Write-Off Record

Canonical fields:

```text
writeOffId
tenantId
billingAccountId
receivableId
amount
currency
reasonCode
approvedAt
approvedBy
accountingReference
status
```

---

## 80. Write-Off Controls

- authority threshold;
- separation of duties;
- source Collection Case;
- reason code;
- accounting handoff;
- reporting;
- possible future recovery;
- audit.

---

# Part XIII — Claims Payment Boundary

---

## 81. Claims Authorization

Claims owns Claim Payment Authorization.

Payment receives:

```text
ExecuteClaimPayment
- claimPaymentAuthorizationId
- claimId
- exposureId
- payeePartyId
- amount
- currency
- purpose
- authorizationHash
- paymentMethodReference
- idempotencyKey
```

---

## 82. Payment Responsibility

Payment owns:

- execution;
- provider interaction;
- status;
- reversal;
- reconciliation;
- payment evidence.

Claims updates authorization status after confirmation.

---

## 83. Premium and Claim Payment Separation

Premium collections and Claim payments may share technical Payment infrastructure.

They remain separate by:

- payment purpose;
- source context;
- authorization model;
- payee or payer role;
- reporting;
- permissions;
- reconciliation.

---

# Part XIV — Commission Boundary

---

## 84. Commission Inputs

Commission may consume:

- PolicyIssued;
- PolicyEndorsed;
- PolicyRenewed;
- PolicyCancelled;
- PaymentAllocated;
- RefundPaid;
- WriteOffApproved.

Commission owns:

- accrual;
- clawback;
- statement;
- settlement.

Billing does not calculate commission by default.

---

## 85. Commission Settlement

Commission Settlement may use Payment for money movement.

Payment purpose is:

```text
COMMISSION_SETTLEMENT
```

---

# Part XV — Accounting and Reconciliation

---

## 86. Accounting Boundary

Billing and Payment may publish accounting facts such as:

- invoice issued;
- receivable created;
- payment confirmed;
- payment allocated;
- credit created;
- refund paid;
- write-off approved;
- claim payment confirmed;
- commission settlement paid.

The accounting system owns final journal entries.

---

## 87. Reconciliation Types

Reconciliation includes:

- Billing-to-Policy;
- Billing-to-Payment;
- Payment-to-provider;
- Payment-to-bank settlement;
- Billing-to-accounting;
- Claims Authorization-to-Payment;
- Refund Obligation-to-Payment;
- Commission Settlement-to-Payment.

---

## 88. Reconciliation Record

Canonical fields:

```text
reconciliationId
tenantId
reconciliationType
businessDate
sourceCount
targetCount
sourceAmount
targetAmount
currency
differenceAmount
status
exceptions
createdAt
completedAt
```

---

## 89. Reconciliation Status

Recommended values:

```text
PENDING
MATCHED
MATCHED_WITH_TOLERANCE
EXCEPTION
FAILED
RESOLVED
```

---

## 90. Reconciliation Principles

- independent of ordinary transaction path;
- repeatable;
- tenant-scoped;
- currency-scoped;
- evidence-preserving;
- exception-driven;
- no silent balance correction;
- adjustments require owned commands.

---

# Part XVI — Workflow Architecture

---

## 91. Workflow Use Cases

Workflow Runtime may coordinate:

- installment scheduling;
- autopay retry;
- payment confirmation polling;
- refund approval and execution;
- delinquency progression;
- reminder delivery;
- Promise-to-Pay follow-up;
- non-payment cancellation;
- external agency handoff;
- reconciliation exception review.

---

## 92. Workflow Boundaries

Workflow Runtime shall not:

- own Invoice status;
- change Receivable directly;
- mark Payment confirmed;
- allocate Payment directly;
- cancel Policy;
- approve Write-Off;
- mark Refund paid;
- modify financial tables.

Every business transition occurs through owned commands.

---

## 93. Workflow Reliability

Temporal workflows shall:

- remain deterministic;
- perform I/O through Activities;
- use stable financial identifiers;
- support replay;
- version long-running processes;
- define retry policy;
- distinguish retryable and permanent payment failure;
- preserve correlation;
- avoid duplicate side effects.

---

# Part XVII — Documents and Notifications

---

## 94. Billing Documents

Possible documents:

- Invoice;
- installment schedule;
- statement;
- overdue notice;
- payment receipt;
- refund notice;
- final account statement;
- write-off notice where appropriate.

---

## 95. Collection Notifications

Possible notifications:

- payment reminder;
- overdue notice;
- Promise-to-Pay reminder;
- grace-period warning;
- cancellation warning;
- agency transfer notice;
- resolution confirmation.

---

## 96. Document Evidence

Every generated financial document references:

- Billing Account;
- Invoice or Collection Case;
- source transaction;
- template package;
- file hash;
- generation time;
- recipient snapshot;
- delivery record.

---

# Part XVIII — APIs

---

## 97. Billing Account APIs

Representative endpoints:

```text
POST /api/insurance-billing/v1/accounts
GET  /api/insurance-billing/v1/accounts/{billingAccountId}
GET  /api/insurance-billing/v1/accounts
GET  /api/insurance-billing/v1/accounts/{billingAccountId}/balance
GET  /api/insurance-billing/v1/accounts/{billingAccountId}/invoices
GET  /api/insurance-billing/v1/accounts/{billingAccountId}/receivables
GET  /api/insurance-billing/v1/accounts/{billingAccountId}/refund-obligations
```

---

## 98. Billing Command APIs

Representative endpoints:

```text
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/create-policy-obligation
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/create-endorsement-adjustment
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/create-renewal-obligation
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/create-cancellation-adjustment
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/change-plan
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/create-credit
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/create-charge
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/create-refund-obligation
POST /api/insurance-billing/v1/accounts/{billingAccountId}/commands/write-off
```

---

## 99. Invoice APIs

Representative endpoints:

```text
GET  /api/insurance-billing/v1/invoices/{invoiceId}
GET  /api/insurance-billing/v1/invoices/by-number/{invoiceNumber}
POST /api/insurance-billing/v1/invoices/{invoiceId}/commands/issue
POST /api/insurance-billing/v1/invoices/{invoiceId}/commands/cancel
POST /api/insurance-billing/v1/invoices/{invoiceId}/commands/create-adjustment
GET  /api/insurance-billing/v1/invoices/{invoiceId}/document
```

---

## 100. Payment APIs

Representative endpoints:

```text
POST /api/insurance-payment/v1/payments
GET  /api/insurance-payment/v1/payments/{paymentId}
GET  /api/insurance-payment/v1/payments
POST /api/insurance-payment/v1/payments/{paymentId}/commands/execute
POST /api/insurance-payment/v1/payments/{paymentId}/commands/query-status
POST /api/insurance-payment/v1/payments/{paymentId}/commands/allocate
POST /api/insurance-payment/v1/payments/{paymentId}/commands/reverse
POST /api/insurance-payment/v1/refunds/commands/execute
GET  /api/insurance-payment/v1/payments/{paymentId}/allocations
GET  /api/insurance-payment/v1/payments/{paymentId}/evidence
```

---

## 101. Collections APIs

Representative endpoints:

```text
POST /api/insurance-collections/v1/cases
GET  /api/insurance-collections/v1/cases/{collectionCaseId}
GET  /api/insurance-collections/v1/cases
POST /api/insurance-collections/v1/cases/{collectionCaseId}/commands/send-reminder
POST /api/insurance-collections/v1/cases/{collectionCaseId}/commands/record-promise
POST /api/insurance-collections/v1/cases/{collectionCaseId}/commands/escalate
POST /api/insurance-collections/v1/cases/{collectionCaseId}/commands/request-cancellation
POST /api/insurance-collections/v1/cases/{collectionCaseId}/commands/recommend-write-off
POST /api/insurance-collections/v1/cases/{collectionCaseId}/commands/resolve
```

---

## 102. API Requirements

All APIs require:

- authentication;
- tenant validation;
- object-level authorization;
- permission;
- correlation;
- idempotency;
- optimistic concurrency;
- standard errors;
- OpenAPI;
- audit;
- bounded pagination;
- financial-data masking;
- separation-of-duties checks.

---

## 103. Error Codes

Representative error codes:

```text
BILLING_ACCOUNT_NOT_FOUND
BILLING_ACCOUNT_INVALID_STATE
INVOICE_NOT_FOUND
INVOICE_INVALID_STATE
INVOICE_DUPLICATE_SOURCE
RECEIVABLE_NOT_FOUND
RECEIVABLE_ALREADY_SATISFIED
PAYMENT_NOT_FOUND
PAYMENT_INVALID_STATE
PAYMENT_PROVIDER_FAILURE
PAYMENT_DUPLICATE
PAYMENT_ALLOCATION_EXCEEDS_AVAILABLE
PAYMENT_ALLOCATION_EXCEEDS_RECEIVABLE
REFUND_OBLIGATION_NOT_FOUND
REFUND_ALREADY_PAID
COLLECTION_CASE_NOT_FOUND
COLLECTION_CASE_INVALID_STATE
NON_PAYMENT_CANCELLATION_NOT_PERMITTED
WRITE_OFF_AUTHORITY_EXCEEDED
RECONCILIATION_MISMATCH
TENANT_ACCESS_DENIED
```

---

# Part XIX — Events

---

## 104. Billing Events

Representative events:

```text
BillingAccountCreated
BillingPlanAssigned
PolicyBillingObligationCreated
InvoiceCreated
InvoiceIssued
InvoicePartiallyPaid
InvoicePaid
InvoiceOverdue
BillingChargeCreated
BillingCreditCreated
BillingAdjustmentCreated
RefundObligationCreated
RefundObligationApproved
BillingAccountBecameDelinquent
BillingAccountReturnedCurrent
WriteOffApproved
```

---

## 105. Payment Events

Representative events:

```text
PaymentCreated
PaymentExecutionRequested
PaymentAuthorized
PaymentConfirmed
PaymentFailed
PaymentCancelled
PaymentAllocationCreated
PaymentAllocationReversed
PaymentReversed
RefundPaymentRequested
RefundPaymentConfirmed
RefundPaymentFailed
PaymentReconciliationCompleted
```

---

## 106. Collections Events

Representative events:

```text
DelinquencyDetected
CollectionCaseOpened
CollectionReminderSent
PromiseToPayRecorded
PromiseToPayBroken
CollectionCaseEscalated
NonPaymentCancellationRequested
CollectionCaseResolved
CollectionWriteOffRecommended
CollectionCaseClosed
```

---

## 107. Event Content

Events include:

- event ID;
- event type;
- version;
- tenant ID;
- aggregate ID;
- Policy ID where relevant;
- Billing Account ID;
- Invoice ID;
- Payment ID;
- amount summary;
- currency;
- status;
- occurred time;
- effective time;
- correlation;
- causation;
- reason codes;
- limited references.

Events shall not contain:

- full payment credentials;
- bank-account numbers;
- card data;
- unrestricted customer data;
- full Invoice documents;
- secret connector data;
- full accounting payloads.

---

## 108. Event Ordering

Ordering should be preserved by:

- Billing Account ID for Billing events;
- Payment ID for Payment events;
- Collection Case ID for Collections events.

Consumers shall be idempotent.

---

# Part XX — Data Architecture

---

## 109. Persistence Ownership

Suggested PostgreSQL schemas:

```text
insurance_billing
insurance_payment
insurance_collections
```

---

## 110. Billing Tables

Core tables:

- billing_account;
- billing_plan;
- account_policy_reference;
- installment;
- invoice;
- invoice_line;
- receivable;
- billing_charge;
- billing_credit;
- billing_adjustment;
- refund_obligation;
- billing_balance_snapshot;
- billing_reconciliation;
- billing_transition;
- billing_idempotency;
- billing_outbox.

---

## 111. Payment Tables

Core tables:

- payment;
- payment_attempt;
- payment_method_reference;
- payment_confirmation;
- payment_allocation;
- payment_reversal;
- refund_payment;
- provider_transaction_reference;
- payment_reconciliation;
- payment_transition;
- payment_idempotency;
- payment_outbox.

---

## 112. Collections Tables

Core tables:

- delinquency;
- collection_case;
- collection_stage;
- collection_action;
- promise_to_pay;
- cancellation_request_reference;
- write_off_recommendation;
- collection_transition;
- collection_idempotency;
- collection_outbox.

---

## 113. Billing Account Table

Representative fields:

```text
billing_account_id
tenant_id
payer_party_id
currency
billing_method
status
current_balance
credit_balance
aggregate_version
created_at
updated_at
```

---

## 114. Invoice Table

Representative fields:

```text
invoice_id
tenant_id
invoice_number
billing_account_id
policy_id
policy_term_id
status
issue_date
due_date
currency
total_amount
outstanding_amount
aggregate_version
created_at
updated_at
```

---

## 115. Payment Table

Representative fields:

```text
payment_id
tenant_id
payment_reference
payment_purpose
payer_party_id
payee_party_id
amount
currency
status
payment_method_reference_id
provider_transaction_reference
aggregate_version
created_at
updated_at
```

---

## 116. Allocation Table

Representative fields:

```text
allocation_id
tenant_id
payment_id
receivable_id
amount
currency
status
allocated_at
reversal_reference
idempotency_key
```

---

## 117. JSON Use

JSON may be used for:

- immutable provider response evidence;
- reconciliation exception detail;
- statement presentation metadata;
- line-specific financial extensions.

JSON shall not replace:

- money;
- currency;
- status;
- identifiers;
- due dates;
- balances;
- allocation relationships;
- lifecycle transitions;
- tenant;
- source transaction references.

---

## 118. Constraints

Important constraints:

- Billing Account currency is explicit.
- Invoice Number unique by configured tenant scope.
- Invoice total equals line totals.
- Receivable outstanding amount never becomes negative.
- confirmed Payment allocation total cannot exceed Payment amount.
- allocation cannot exceed Receivable outstanding amount.
- Refund Payment cannot exceed approved Refund Obligation.
- duplicate source transaction cannot create duplicate Billing Obligation.
- one active Collection Case per configured delinquency scope.
- tenant immutable.
- idempotency unique by tenant and command.
- historical financial transactions immutable.

---

## 119. Indexes

Important indexes:

- tenant and Billing Account;
- payer Party;
- Policy;
- Invoice Number;
- Invoice status and due date;
- open Receivable by due date;
- Payment reference;
- provider transaction reference;
- Payment status;
- unallocated Payment amount;
- Refund Obligation status;
- Collection Case status and stage;
- outbox status and age;
- idempotency key.

---

## 120. Transaction Boundaries

One Billing transaction should include:

- Billing state change;
- Receivable update;
- lifecycle transition;
- idempotency result;
- outbox event.

One Payment transaction should include:

- Payment state change;
- Allocation record where local;
- transition;
- idempotency result;
- outbox event.

Cross-context coordination uses commands, events, and reconciliation.

---

# Part XXI — Security and Privacy

---

## 121. Authorization Permissions

Potential permissions:

```text
billing:account-read
billing:invoice-read
billing:invoice-create
billing:adjust
billing:credit
billing:write-off
billing:refund-approve
billing:evidence-read

payment:create
payment:execute
payment:read
payment:allocate
payment:reverse
payment:refund
payment:reconcile
payment:evidence-read

collections:create
collections:read
collections:remind
collections:promise
collections:escalate
collections:cancel-request
collections:write-off-recommend
collections:resolve

financial:support-read
financial:restricted-read
```

---

## 122. Separation of Duties

Examples:

- Invoice creator cannot approve high-value credit.
- Payment initiator cannot approve high-value refund.
- Collections user cannot approve Write-Off above threshold.
- support user cannot execute Payment.
- Claim adjuster cannot execute Claim Payment.
- broker cannot reverse Payment.

---

## 123. Object-Level Authorization

Access may depend on:

- tenant;
- payer relationship;
- Policy relationship;
- broker servicing authority;
- internal role;
- collection assignment;
- payment purpose;
- authority limit;
- jurisdiction;
- support session;
- data classification.

---

## 124. Payment Data Security

Controls include:

- tokenized payment methods;
- no raw card or bank credentials;
- encrypted provider references;
- masked display;
- restricted logs;
- connector isolation;
- key rotation;
- fraud and compliance checks;
- support controls;
- audit.

---

## 125. Financial Privacy

Financial records may contain:

- payment history;
- outstanding balances;
- delinquency;
- refunds;
- bank references;
- commission references.

Access follows purpose limitation and least privilege.

---

## 126. Support Access

Support access shall be:

- time-bound;
- tenant-scoped;
- reason-based;
- read-only by default;
- masked;
- audited;
- revocable.

---

# Part XXII — Observability and Operations

---

## 127. Billing Metrics

Recommended metrics:

```text
insurance_billing_accounts_total
insurance_invoices_issued_total
insurance_invoices_overdue_total
insurance_receivables_outstanding_amount
insurance_billing_adjustments_total
insurance_refund_obligations_total
insurance_billing_intake_failures_total
insurance_billing_outbox_backlog
```

---

## 128. Payment Metrics

Recommended metrics:

```text
insurance_payments_created_total
insurance_payments_confirmed_total
insurance_payments_failed_total
insurance_payment_duration_seconds
insurance_payment_allocations_total
insurance_payment_allocation_failures_total
insurance_refund_payments_total
insurance_payment_reconciliation_exceptions_total
insurance_payment_outbox_backlog
```

---

## 129. Collections Metrics

Recommended metrics:

```text
insurance_delinquencies_total
insurance_collection_cases_open
insurance_collection_promises_total
insurance_collection_promises_broken_total
insurance_nonpayment_cancellation_requests_total
insurance_writeoff_recommendations_total
insurance_collection_resolution_duration_seconds
```

---

## 130. Business Metrics

Measure:

- billed premium;
- outstanding receivables;
- collection rate;
- payment success rate;
- payment-failure reasons;
- average days overdue;
- refund cycle time;
- write-off rate;
- Promise-to-Pay success;
- non-payment cancellation rate;
- reconciliation exception value.

All metrics remain tenant and currency scoped.

---

## 131. Dashboards

Recommended dashboards:

- Billing Account Health;
- Invoice and Receivable;
- Payment Success and Failure;
- Allocation;
- Refunds;
- Delinquency;
- Collections Pipeline;
- Non-Payment Cancellation;
- Write-Off;
- Reconciliation;
- Tenant Impact;
- Security and Support Access.

---

## 132. Alerts

Alert on:

- duplicate Billing Obligation;
- Invoice generation failure;
- overdue spike;
- Payment failure spike;
- provider outage;
- allocation mismatch;
- Refund Payment backlog;
- duplicate refund attempt;
- reconciliation exception above threshold;
- Collection Case backlog;
- missed cancellation notice;
- outbox backlog;
- cross-tenant denial spike;
- sensitive-data logging detection.

---

## 133. Runbooks

Required runbooks:

- Billing intake failure;
- duplicate Invoice;
- incorrect balance;
- Payment provider unavailable;
- confirmed Payment not allocated;
- duplicate allocation;
- Payment reversal;
- refund mismatch;
- reconciliation exception;
- delinquency calculation issue;
- non-payment cancellation dispute;
- Write-Off correction;
- outbox backlog;
- cross-tenant access incident;
- migration discrepancy.

---

# Part XXIII — Testing Strategy

---

## 134. Billing Unit Tests

Test:

- Billing Account lifecycle;
- Invoice total;
- Receivable balance;
- installment schedule;
- charge;
- credit;
- adjustment;
- Refund Obligation;
- duplicate source prevention;
- Write-Off;
- reason-code requirements.

---

## 135. Payment Unit Tests

Test:

- Payment lifecycle;
- Payment Attempt;
- confirmation;
- failure;
- allocation;
- partial allocation;
- overpayment;
- reversal;
- refund;
- idempotency;
- provider-status normalization.

---

## 136. Collections Unit Tests

Test:

- delinquency detection;
- grace period;
- stage progression;
- reminder;
- Promise to Pay;
- escalation;
- cancellation request;
- write-off recommendation;
- resolution;
- idempotency.

---

## 137. Repository Tests

Use PostgreSQL through Testcontainers to verify:

- tenant predicates;
- unique Invoice Number;
- optimistic locking;
- Receivable non-negative constraints;
- Payment and Allocation constraints;
- Refund limits;
- idempotency;
- immutable history;
- outbox atomicity;
- migrations;
- indexes.

---

## 138. Contract Tests

Cover:

- Policy issuance intake;
- Endorsement adjustment;
- Renewal obligation;
- Cancellation adjustment;
- Payment provider connector;
- Claims payment request;
- Commission settlement;
- Cancellation request from Collections;
- Documents and Notifications;
- Accounting export;
- reconciliation input.

---

## 139. Security Tests

Attempt:

- cross-tenant Billing access;
- unauthorized refund;
- unauthorized Write-Off;
- Payment execution without permission;
- allocation to another tenant;
- forged provider confirmation;
- raw payment credential submission;
- duplicate refund;
- support-session abuse;
- sensitive financial event leakage.

---

## 140. Performance Tests

Measure:

- Invoice creation;
- installment schedule generation;
- Payment creation;
- provider confirmation ingestion;
- allocation;
- batch delinquency detection;
- Collection Case creation;
- reconciliation;
- concurrent payments;
- high-volume renewal billing;
- refund processing.

---

## 141. Resilience Tests

Simulate:

- Policy unavailable after obligation creation;
- Payment provider unavailable;
- bank settlement delay;
- Kafka unavailable;
- Redis unavailable;
- Search unavailable;
- workflow-worker restart;
- accounting unavailable;
- database failover;
- duplicate external callback.

Financial correctness shall not depend on Redis or Search.

---

## 142. End-to-End Motor Billing Scenario

1. Issue motor Policy.
2. Create Billing Account.
3. Create annual Invoice with monthly installments.
4. Issue first installment.
5. execute Payment.
6. confirm Payment.
7. allocate Payment to Receivable.
8. update Invoice and Billing Account.
9. simulate failed second Payment.
10. mark installment overdue.
11. open Collection Case.
12. send reminder.
13. record Promise to Pay.
14. confirm later Payment.
15. resolve Collection Case.
16. verify events, audit, logs, metrics, traces, and reconciliation.

---

## 143. End-to-End Cancellation Refund Scenario

1. Apply Policy cancellation.
2. receive Cancellation Billing Adjustment.
3. create credit.
4. calculate Refund Obligation.
5. approve refund.
6. execute Refund Payment.
7. confirm provider result.
8. mark Refund Obligation paid.
9. reconcile with provider.
10. verify duplicate refund prevention.

---

## 144. Architecture Fitness Functions

Automated controls should verify:

1. Rating Result cannot be persisted as Invoice.
2. Policy status and Billing status are separate.
3. Payment provider DTOs remain outside domain packages.
4. raw payment credentials are prohibited.
5. Payment Allocation cannot exceed Payment or Receivable.
6. Refund Obligation and Refund Payment are separate types.
7. Collections cannot change Policy status directly.
8. Billing cannot execute Payment directly.
9. Claims Payment Authorization and Payment are separate.
10. state and outbox commit atomically.
11. every command is idempotent.
12. Money includes currency.
13. Invoice total equals line totals.
14. historical financial transactions are immutable.
15. cross-context persistence types are not imported.
16. workflow cannot mutate financial tables.
17. Support access cannot execute financial commands.
18. tenant context is mandatory.
19. Accounting export does not become transaction authority.
20. reconciliation cannot silently alter balances.

---

# Part XXIV — Migration and Coexistence

---

## 145. Legacy Billing Migration

Legacy Billing data may include:

- account;
- Invoice;
- installment;
- receivable;
- payment;
- allocation;
- credit;
- refund;
- collection status;
- write-off;
- provider reference.

Migration shall map each concept explicitly.

---

## 146. Migration Modes

Possible modes:

- active receivables only;
- full financial history;
- summary history plus open items;
- read-only legacy history;
- coexistence;
- Policy-renewal-based migration.

---

## 147. Migration Reconciliation

Before cutover:

- compare open receivables;
- compare customer balances;
- compare unallocated payments;
- compare refunds;
- compare overdue items;
- compare collection cases;
- compare write-offs;
- compare provider settlement;
- classify differences.

---

## 148. Incomplete Legacy Data

When allocation or payment history is incomplete:

- preserve source totals;
- preserve source references;
- mark reconstruction confidence;
- avoid inventing allocations;
- create opening-balance adjustment under authority;
- document limitations.

---

## 149. Coexistence Rules

During coexistence:

- one system is authoritative per Billing Account or Policy Term;
- payment routing follows authority;
- duplicate callbacks are prevented;
- reconciliation spans both systems;
- migration cutover is auditable;
- customer statements identify source where needed.

---

# Part XXV — First Motor Insurance Financial Slice

---

## 150. Slice Objective

The first slice should prove issuance billing, installment collection, payment allocation, delinquency, and cancellation refund for one motor Policy.

---

## 151. Slice Scope

Support:

- one tenant;
- one motor Policy;
- one payer;
- one currency;
- one Billing Account;
- one annual premium;
- one monthly Billing Plan;
- one Invoice;
- twelve Installments;
- one successful Payment;
- one failed Payment;
- one partial or delayed Payment;
- one Collection Case;
- one cancellation credit;
- one Refund Obligation;
- one mock Refund Payment;
- one reconciliation job.

---

## 152. Initial Payment Methods

Pilot methods:

- tokenized card reference;
- mock bank transfer reference.

No raw credentials.

---

## 153. Initial Collection Strategy

Pilot stages:

```text
REMINDER
GRACE_PERIOD
FINAL_NOTICE
CANCELLATION_REQUESTED
RESOLVED
```

---

## 154. Initial Cancellation Coordination

Collections may request non-payment cancellation after:

- due date passed;
- grace period expired;
- required notice sent;
- outstanding amount remains;
- no active dispute;
- jurisdiction rule satisfied.

Cancellation Context remains the decision owner.

---

## 155. Pilot Exclusions

Exclude:

- multiple currencies;
- split payer arrangements;
- broker-billed accounts;
- complex tax reconciliation;
- production collection agency;
- cash and cheque operations;
- direct debit mandate lifecycle;
- complex write-offs;
- general ledger;
- commission settlement;
- autonomous AI collection strategy.

---

## 156. Pilot Exit Criteria

- Policy issuance creates one Billing Obligation.
- duplicate source event does not create duplicate Invoice.
- Installments sum to Invoice total.
- Payment confirmation is provider-evidenced.
- Allocation is idempotent.
- Invoice and Receivable balances are correct.
- failed Payment creates controlled delinquency.
- Collections cannot cancel Policy directly.
- Refund Obligation remains unpaid until Payment confirmation.
- reconciliation identifies mismatches.
- tenant isolation passes.
- security and separation-of-duties tests pass.
- observability and runbooks work.
- finance product owner accepts the result.

---

# Part XXVI — Risks and Trade-Offs

---

## 157. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-BPC-001 | Rating Result treated as Invoice | Financial inconsistency | explicit Billing Obligation |
| INS-BPC-002 | Payment provider becomes system of record | Vendor lock-in and missing allocation truth | Payment context ownership |
| INS-BPC-003 | Allocation occurs twice | Incorrect customer balance | idempotency and constraints |
| INS-BPC-004 | Refund Obligation marked paid prematurely | Financial loss | Payment confirmation requirement |
| INS-BPC-005 | Collections changes Policy directly | Ownership violation | cancellation request contract |
| INS-BPC-006 | Balance updated manually | Lost financial evidence | Charges, Credits, and Adjustments |
| INS-BPC-007 | Raw credentials stored internally | Security breach | tokenized references |
| INS-BPC-008 | Reconciliation omitted | Undetected financial drift | scheduled reconciliation |
| INS-BPC-009 | Claim and premium payments are merged semantically | Reporting and authority errors | explicit payment purpose |
| INS-BPC-010 | Write-Off deletes Receivable history | Audit failure | controlled Write-Off record |
| INS-BPC-011 | Cross-currency allocation is implicit | Financial error | explicit currency rules |
| INS-BPC-012 | Pilot expands into full accounting platform | Delivery delay | narrow operational finance scope |

---

## 158. Trade-Offs

### 158.1 Separate Billing and Payment Contexts versus Simplicity

Separation adds coordination.

It creates clear ownership between obligations and money movement.

### 158.2 Append-Only Financial History versus Storage

Financial history increases storage and reconciliation work.

It is required for audit, customer disputes, and accounting support.

### 158.3 Eventual Cross-Context Consistency versus Immediate Balance Updates

Commands and events reduce coupling.

Reconciliation and idempotency are required to maintain confidence.

### 158.4 Flexible Billing Plans versus Operational Complexity

Flexible plans improve product support.

The first release should use a small governed catalogue.

### 158.5 Automated Collections versus Customer and Regulatory Risk

Automation improves efficiency.

Policy cancellation, vulnerable-customer treatment, and write-off remain governed.

---

# Part XXVII — Confirmed Decisions

---

## 159. Architecture Decisions

This document confirms:

1. Billing owns financial obligations, invoices, receivables, charges, credits, and Refund Obligations.
2. Payment owns money movement, attempts, confirmations, allocations, reversals, and Refund Payments.
3. Collections owns delinquency and Collection Cases.
4. Premium Calculation, Written Premium, Invoice, Receivable, Payment, and Accounting Entry are separate.
5. Policy status is independent from Billing and Collections status.
6. Collections may request non-payment cancellation but cannot apply it.
7. Refund Obligation is not paid until Payment confirms execution.
8. Claim Payment Authorization is separate from Payment execution.
9. Payment purposes are explicit.
10. raw payment credentials are prohibited.
11. financial changes use append-only records, not manual balance edits.
12. idempotency is mandatory for all external and cross-context financial commands.
13. reconciliation is a first-class operational capability.
14. Accounting remains a separate boundary.
15. state changes and outbox events commit atomically.
16. Support access is read-only by default and cannot execute financial commands.
17. Billing, Payment, and Collections may begin as separate modules in one deployable application.
18. the first slice is one motor Billing Account with installments, payment, delinquency, and refund.
19. migration requires balance and allocation reconciliation.
20. The next document is Party, Broker, and Commission Architecture.

---

# Part XXVIII — Review and Approval

---

## 160. Review Questions

1. Are Billing, Payment, and Collections boundaries clear?
2. Are Premium, Invoice, Receivable, and Payment sufficiently separated?
3. Is Billing Account scope appropriate?
4. Are Installment and due-date rules sufficient?
5. Is Invoice and Receivable ownership correct?
6. Are Charge, Credit, and Adjustment controls adequate?
7. Is Payment-provider isolation sufficient?
8. Are allocation invariants complete?
9. Is Refund Obligation separated correctly?
10. Is non-payment cancellation ownership correct?
11. Are Write-Off and reconciliation adequately governed?
12. Are Claims and Commission payment boundaries clear?
13. Are APIs, events, and persistence aligned?
14. Are security and separation-of-duties controls sufficient?
15. Is the motor financial slice narrow enough?

---

## 161. Approval Criteria

This document may move from `Draft` to `Review` when:

- context boundaries;
- financial concept separation;
- Billing Account;
- Billing Plan;
- Installment;
- Invoice;
- Receivable;
- Charges and Credits;
- Billing intake;
- Payment;
- Allocation;
- Refund;
- Delinquency;
- Collections;
- Write-Off;
- Claims boundary;
- Commission boundary;
- Accounting;
- reconciliation;
- workflows;
- documents;
- APIs;
- events;
- data;
- security;
- operations;
- testing;
- migration;
- pilot;

are accepted.

This document may move from `Review` to `Approved` when:

- Billing Domain Architect approves;
- Payment Domain Architect approves;
- Collections Domain Architect approves;
- Insurance Domain Architect approves;
- Policy Administration Owner approves;
- Endorsement Owner approves;
- Renewal Owner approves;
- Cancellation Owner approves;
- Claims Owner approves;
- Commission Owner approves;
- Party and Intermediary Owner approves;
- Integration Hub Architect approves;
- Security Architect approves;
- Data Architect approves;
- Quality Architect approves;
- Finance and Reconciliation Owner approves;
- Program Delivery Lead approves.

---

## 162. References

### 162.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`
- `insurance-domain/07-endorsement-renewal-and-cancellation.md`
- `insurance-domain/08-claims-architecture.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 162.2 External Reference Areas

- insurance billing;
- receivables management;
- installment billing;
- payment orchestration;
- payment allocation;
- refund processing;
- collections;
- reconciliation;
- policy cancellation for non-payment;
- financial event-driven architecture.
