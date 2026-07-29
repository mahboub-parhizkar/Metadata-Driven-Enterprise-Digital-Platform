# Insurance Data and Reporting Architecture
Version: 1.0.0  
Status: Draft  
Last Updated: 2026-07-29  
Author: Enterprise Platform Architecture Team  
Document ID: INS-DAR-014  
Owner: Insurance Data and Reporting Architecture Lead  
Review Date: 2026-10-29  

---

## 1. Purpose

This document defines the data and reporting architecture for the Insurance Domain of the Metadata-Driven Enterprise Digital Platform.

It establishes how operational insurance data becomes:

- governed analytical data;
- trusted business metrics;
- regulatory reports;
- financial and operational reconciliations;
- product-performance insight;
- underwriting insight;
- claims insight;
- billing and collections insight;
- broker and commission insight;
- customer and distribution insight;
- audit and compliance evidence;
- approved inputs for data science and AI-assisted capabilities.

The architecture covers data produced by Product and Coverage, Rating, Underwriting, Proposal and Quote, Policy Administration, policy-change contexts, Claims, Billing, Payment, Collections, Party and Intermediary, Commission, Insurance Documents, Regulatory Evidence, Integration Hub, Metadata Runtime, Workflow Runtime, and Audit.

The architecture separates:

- operational transaction state;
- operational read models;
- integration events;
- analytical facts and dimensions;
- regulatory evidence;
- business metrics;
- financial reconciliation;
- data-science features;
- machine-learning outputs;
- user-interface reports;
- enterprise data exports.

This separation is required because operational aggregates, event payloads, reporting tables, and data-science datasets serve different purposes and have different consistency, security, retention, and governance needs.

The architecture prevents common failures such as:

- running enterprise reporting directly on transactional databases;
- creating one shared reporting schema without ownership;
- treating events as the only source of analytical truth;
- losing historical meaning by joining current master data to past transactions;
- calculating the same metric differently across teams;
- exposing personal or medical data in general dashboards;
- using search indexes as authoritative reporting sources;
- allowing analysts to query production databases directly;
- creating pipelines without reconciliation;
- using current Product, Rating, or Underwriting versions to interpret historical business;
- building regulatory reports from ad hoc spreadsheets;
- allowing AI models to consume ungoverned data;
- mixing currencies without explicit policy;
- ignoring effective dates and transaction dates;
- treating data quality as a one-time migration activity;
- using dashboards as systems of record;
- deleting analytical data without checking Legal Hold.

This document defines:

- data principles;
- operational and analytical boundaries;
- domain and Data Product ownership;
- canonical facts and dimensions;
- effective-dated history;
- ingestion;
- Data Contracts;
- quality;
- lineage;
- reconciliation;
- semantic metrics;
- regulatory, financial, operational, and management reporting;
- self-service analytics;
- privacy and access;
- retention;
- AI and data-science boundaries;
- APIs and exports;
- observability;
- testing;
- migration;
- the first motor-insurance reporting slice.

---

## 2. Relationship to Other Documents

This document follows the Insurance Domain Architecture Pack through:

- `insurance-domain/13-regulatory-security-and-audit.md`

It precedes:

1. `insurance-domain/15-insurance-test-strategy.md`
2. `insurance-domain/16-insurance-delivery-roadmap.md`

It depends on PostgreSQL, Kafka, object storage, reporting services, Identity, Tenant Management, Audit, Integration Hub, Metadata Runtime, Workflow Runtime, Security, Privacy, OpenTelemetry, and platform deployment standards.

---

## 3. Audience

Primary readers include:

- Insurance Data and Reporting Architects;
- Domain Architects;
- product owners;
- actuarial and finance teams;
- underwriting and claims teams;
- billing and distribution teams;
- regulatory-reporting teams;
- data and analytics engineers;
- data scientists and AI engineers;
- backend engineers;
- security and privacy teams;
- QA and operations teams;
- internal audit;
- architecture review boards.

---

## 4. Scope

### 4.1 In Scope

- analytical data platform boundaries;
- facts and dimensions;
- event, batch, snapshot, and change ingestion;
- Data Products;
- semantic metrics;
- data quality;
- lineage;
- reconciliation;
- operational dashboards;
- management reporting;
- regulatory reporting;
- financial reporting support;
- self-service analytics;
- data-science datasets;
- access control;
- retention;
- APIs;
- testing;
- migration;
- the motor reporting slice.

### 4.2 Out of Scope

- final warehouse or lakehouse product;
- final visualization product;
- final accounting standards;
- final actuarial reserving methodology;
- final regulatory schemas;
- final machine-learning models;
- final enterprise master-data program;
- final retention periods;
- final production capacity values.

---

## 5. Architectural Objectives

The architecture shall:

1. Preserve domain ownership of operational data.
2. Prevent analytics from affecting transaction processing.
3. Create governed, reusable insurance Data Products.
4. Preserve historical meaning through snapshots and effective dating.
5. Standardize metric definitions.
6. Support tenant, jurisdiction, product, channel, and currency segmentation.
7. Support operational, management, financial, regulatory, and analytical reporting.
8. Reconcile source data and analytical outputs.
9. Preserve lineage from report to domain evidence.
10. Protect sensitive and regulated data.
11. Support Legal Hold and retention.
12. Support reliable quality and correction.
13. Support self-service analytics without production access.
14. Provide governed datasets for AI and data science.
15. Keep analytical predictions separate from authoritative state.
16. Support incremental delivery and migration.
17. Support modular-monolith and extracted-service deployments.
18. Support the first motor vertical slice.

---

# Part I — Principles and Boundaries

## 6. Domain Ownership

Each bounded context owns its operational database and business meaning.

| Domain Context | Operational Data |
|---|---|
| Product and Coverage | Product Definitions and Availability |
| Rating | Rating Results and Calculation Evidence |
| Underwriting | Cases and Decisions |
| Proposal and Quote | Proposals, Quotes, and Acceptances |
| Policy Administration | Policies, Terms, Versions, and Snapshots |
| Claims | Claims, Exposures, Reserves, and Settlements |
| Billing | Accounts, Invoices, Receivables, and Refund Obligations |
| Payment | Payments, Allocations, and Refund Payments |
| Collections | Delinquencies and Collection Cases |
| Party and Intermediary | Current Parties, Appointments, and Authority |
| Commission | Agreements, Accruals, Statements, and Settlements |
| Regulatory Evidence | Evidence Packages and Submissions |

Analytical platforms consume governed contracts and do not become transactional owners.

## 7. No Direct Production Reporting

General analytics shall not query production databases directly. Temporary exceptions require owner approval, read-only access, workload controls, tenant isolation, audit, and a retirement date.

## 8. Historical Meaning

Historical reports use the meaning that existed at the relevant time:

- Policy Version effective in the interval;
- Policy evidence effective at Claim loss time;
- Commission Schedule used for the Accrual;
- Rating and Underwriting evidence used for the decision;
- broker relationship effective for the transaction.

## 9. Multiple Time Dimensions

Insurance reporting distinguishes:

```text
event time
effective time
transaction time
recorded time
reporting date
accounting date
loss date
payment date
settlement date
```

Every report declares its time basis.

## 10. Data as a Product

Every Data Product defines:

- owner;
- purpose;
- consumers;
- source contracts;
- schema;
- quality rules;
- freshness;
- classification;
- retention;
- lineage;
- version;
- support expectations.

## 11. Reconciliation by Design

Material pipelines reconcile counts, amounts, identifiers, duplicates, rejects, tenants, currencies, and reporting periods.

## 12. Security by Design

Access follows least privilege, purpose limitation, tenant isolation, masking, audit, export controls, retention, and Legal Hold.

---

# Part II — Data Platform Layers

## 13. Layered Architecture

Recommended logical layers:

```text
Operational Sources
Integration and Event Transport
Raw Ingestion
Validated Canonical
Curated Insurance Data Products
Semantic Metrics
Reports, Exports, and Approved Data Science
```

```mermaid
flowchart TB
    Sources["Insurance Domain Databases and Events"]
    External["Integration Hub and External Sources"]
    Raw["Raw Ingestion Zone"]
    Validated["Validated Canonical Zone"]
    Curated["Curated Insurance Data Products"]
    Semantic["Semantic Metrics Layer"]
    Reports["Reports and Dashboards"]
    Regulatory["Regulatory and Financial Outputs"]
    Science["Approved Data Science Workspaces"]

    Sources --> Raw
    External --> Raw
    Raw --> Validated
    Validated --> Curated
    Curated --> Semantic
    Semantic --> Reports
    Curated --> Regulatory
    Curated --> Science
```

## 14. Operational Sources

Sources include context databases, domain events, approved APIs, immutable snapshots, audit records, external evidence, and legacy systems during coexistence.

## 15. Raw Ingestion Zone

The Raw Zone preserves source fidelity, source version, Tenant ID, ingestion metadata, hashes, and classification. Access is highly restricted.

## 16. Validated Canonical Zone

The Validated Zone applies:

- schema and source validation;
- deduplication;
- tenant checks;
- type and date normalization;
- currency validation;
- source-version preservation;
- quality status;
- quarantine handling.

## 17. Curated Data Products

Curated products provide business-ready datasets such as Policy Portfolio, Quote Funnel, Claims Performance, Billing and Collections, Broker and Commission, Product Performance, and Regulatory Evidence Index.

## 18. Semantic Metrics Layer

The Semantic Layer governs metric definitions so different tools do not redefine written premium, active policies, conversion, claim frequency, severity, collection rate, retention, or commission expense.

## 19. Consumption Layer

Consumption includes operational and management dashboards, finance extracts, regulatory reports, reporting APIs, scheduled reports, approved ad hoc analysis, and governed data science.

---

# Part III — Ingestion Patterns

## 20. Event Ingestion

Events support low-latency lifecycle and transaction facts. Event ID, version, Tenant ID, aggregate, aggregate version, occurred time, effective time, correlation, source topic, and ingestion time are preserved.

## 21. Event Limitations

Events are intentionally minimized and may require enrichment from approved snapshots or domain APIs.

## 22. Snapshot Ingestion

Snapshots support initial load, reconciliation, recovery, reference data, legacy migration, and historical reconstruction.

## 23. Change Capture

Infrastructure-level change capture may be used when approved by the source owner. It must preserve schema ownership, tenant controls, and operational safety. Domain events remain the preferred business contract.

## 24. Batch File Ingestion

Batch ingestion requires a batch ID, source, file hash, record count, schema, encryption, validation, rejection handling, reconciliation, and archive.

## 25. API Extraction

Approved APIs may support small dimensions, correction, evidence retrieval, or missing-event recovery. Polling must be bounded and documented.

## 26. Full and Incremental Loads

Every Data Product defines:

- initial load;
- incremental key;
- checkpoint;
- replay;
- late-arriving policy;
- correction policy;
- reconciliation.

---

# Part IV — Data Contracts

## 27. Source Data Contract

A source contract defines:

```text
contractId
sourceContext
sourceName
contractType
schemaVersion
owner
tenantBehavior
classification
primaryKeys
businessKeys
timeFields
currencyFields
qualityRules
compatibility
retention
```

## 28. Event Contract

Event contracts conform to the Insurance API and Event Catalogue.

## 29. Snapshot Contract

Snapshot contracts define extraction time, source schema, source version, record key, effective interval, deletion marker, tenant, and classification.

## 30. Contract Evolution

Compatible additions remain optional and preserve meaning. Breaking changes require a new version, consumer inventory, migration, dual support where required, and reconciliation.

---

# Part V — Canonical Analytical Model

## 31. Model Style

The analytical model combines:

- conformed dimensions;
- transaction facts;
- periodic snapshots;
- accumulating snapshots;
- event history;
- evidence references.

## 32. Conformed Dimensions

Recommended dimensions:

```text
DimTenant
DimDate
DimTime
DimProduct
DimProductVersion
DimCoverage
DimParty
DimIntermediary
DimChannel
DimJurisdiction
DimCurrency
DimPolicyStatus
DimClaimStatus
DimPaymentStatus
DimReasonCode
DimProvider
DimDocumentType
```

## 33. History-Preserving Dimensions

History is preserved for Product Version, intermediary Appointment, Party classification, jurisdiction mapping, channel, and organizational hierarchy.

## 34. Business Number Dimensions

Proposal, Quote, Policy, Claim, Invoice, and Statement numbers may be retained as tenant-scoped attributes. They do not become authorization mechanisms.

## 35. Currency

Every monetary fact contains original amount and currency.

Approved converted views add target currency, exchange rate, rate date, rate source, and conversion policy. Original values remain unchanged.

## 36. Reason Codes

Reason Codes form a governed dimension for decline, referral, cancellation, payment failure, Claim denial, adjustment, Write-Off, and override. Sensitive reasons may be grouped or masked.

---

# Part VI — Core Analytical Facts

## 37. Proposal Fact

Grain: one Proposal Version.

Attributes and measures include product, channel, broker, requested effective date, validation outcome, insured-object count, coverage count, status, time to Quote, and final outcome.

## 38. Quote Fact

Grain: one Quote Version.

Measures include quoted premium, tax, fee, discounts, loadings, validity, acceptance, expiry, time to acceptance, Rating reference, and Underwriting reference.

## 39. Rating Fact

Grain: one Rating Result.

Measures include total and coverage premium, discounts, loadings, taxes, fees, warnings, referrals, duration, package version, and input hash.

## 40. Underwriting Fact

Grain: one Underwriting Decision.

Measures include outcome, referral, manual review, conditions, duration, authority, override, and reason codes.

## 41. Policy Transaction Fact

Grain: one Policy Version transaction.

Measures include written premium, premium difference, tax, fee, transaction type, effective date, recorded date, coverage count, insured-object count, Product Version, and source transaction.

## 42. Policy Periodic Snapshot

Grain: one Policy or Term per reporting date.

Measures include active status, days in force, in-force premium, outstanding balance, open Claim count, broker-of-record, and renewal status.

## 43. Policy-Change Facts

Separate Endorsement, Renewal, and Cancellation facts preserve source Policy Version, effective date, outcome, premium impact, referral, backdating, notice, and completion duration.

## 44. Claim Fact

Grain: one Claim.

Measures include report delay, duration, exposure count, initial and current Reserve, paid amount, recovery, settlement, closure, reopening, fraud referral, loss date, and report date.

## 45. Claim Exposure Fact

Grain: one Exposure.

Measures include Reserve, Payment, Settlement, deductible, limit, assessment duration, Coverage outcome, liability percentage, and Recovery.

## 46. Reserve Movement Fact

Grain: one Reserve change.

Measures include prior amount, new amount, movement, authority, override, effective date, and reason.

## 47. Invoice and Receivable Facts

Invoice grain is one Invoice. Receivable grain is one Receivable.

Measures include original, paid, outstanding, overdue, credited, and written-off amounts, plus due dates and status.

## 48. Payment Fact

Grain: one Payment.

Measures include amount, confirmed amount, unallocated amount, attempt count, duration, failure, reversal, purpose, and provider.

## 49. Collection Fact

Grain: one Collection Case.

Measures include delinquent amount, days delinquent, reminders, Promises to Pay, cancellation request, Write-Off, and resolution duration.

## 50. Commission Facts

Accrual grain is one Commission Accrual. Settlement grain is one Commission Settlement.

Measures include basis, rate, accrued, adjusted, clawed back, settled, unpaid, gross, and net amounts.

---

# Part VII — Data Products

## 51. Quote and Conversion

Purpose:

- sales funnel;
- conversion;
- channel and broker performance;
- pricing distribution;
- underwriting impact.

## 52. Policy Portfolio

Purpose:

- policy count;
- active portfolio;
- written premium;
- product and channel mix;
- effective-dated exposure;
- renewal;
- cancellation.

## 53. Claims Performance

Purpose:

- frequency;
- severity;
- settlement speed;
- Reserve movement;
- Recovery;
- fraud referral;
- service-provider performance.

## 54. Billing and Collections

Purpose:

- receivable aging;
- collection rate;
- Payment success;
- refund cycle;
- delinquency;
- cancellation for non-payment;
- Write-Off.

## 55. Distribution and Commission

Purpose:

- broker portfolio;
- production;
- authority use;
- commission expense;
- clawback;
- Settlement;
- broker performance.

## 56. Product Performance

Purpose:

- Product Version performance;
- pricing distribution;
- conversion;
- referrals;
- loss indicators;
- cancellation;
- renewal;
- profitability support.

## 57. Regulatory Evidence Index

Purpose:

- evidence completeness;
- submission status;
- control exceptions;
- retention;
- Legal Hold;
- historical traceability.

---

# Part VIII — Semantic Metrics

## 58. Metric Definition

A governed metric defines:

```text
metricId
name
businessDefinition
formula
grain
timeBasis
currencyPolicy
filters
dimensions
owner
dataProduct
version
qualityRules
```

## 59. Written Premium

Sum of Policy Transaction written premium for included transaction types and reporting period, preserving original currency unless an approved converted view is requested.

## 60. Quote Conversion

```text
Accepted Quotes / Eligible Offered Quotes
```

The denominator explicitly handles expired, withdrawn, duplicate, superseded, declined, and test records.

## 61. Claim Frequency

```text
Registered Claims / Exposure Units
```

The exposure basis must be defined.

## 62. Claim Severity

```text
Incurred Claim Cost / Claim Count
```

The incurred definition declares paid, Reserve, expense, Recovery, and reopened-Claim treatment.

## 63. Loss Ratio

A supported definition may be:

```text
Incurred Claim Cost / Earned Premium
```

Earned premium requires an approved earning model. Early releases may use clearly labeled written-premium indicators.

## 64. Renewal Retention

```text
Renewed Policies / Eligible Expiring Policies
```

## 65. Collection Rate

```text
Allocated Premium Payments / Due Receivables
```

## 66. Commission Rate

```text
Commission Accrued / Commission Basis Amount
```

---

# Part IX — Effective-Dated Reporting

## 67. As-Was Reporting

As-was reporting answers what was known and effective at the historical time using historical Policy, Party relationship, Product, Commission, Rating, and Underwriting evidence.

## 68. As-Is Reporting

As-is reporting answers the current view. Reports label as-was and as-is explicitly.

## 69. Late-Arriving Data

Late data preserves original ingestion time and effective time. Pipelines update affected facts, record correction, rerun impacted metrics, and preserve prior published output where required.

## 70. Restatement

Restatement records the affected periods, original and revised values, source correction, reason, approval, report version, and audit.

---

# Part X — Data Quality

## 71. Quality Dimensions

```text
COMPLETENESS
VALIDITY
UNIQUENESS
CONSISTENCY
TIMELINESS
ACCURACY
REFERENTIAL_INTEGRITY
RECONCILIATION
```

## 72. Data Quality Rule

```text
qualityRuleId
dataProduct
dataset
fieldOrMeasure
ruleType
expression
severity
owner
threshold
effectiveInterval
```

## 73. Rule Examples

- every aggregate and analytical record has Tenant ID;
- every monetary record has currency;
- Policy Version intervals do not overlap;
- every Claim Exposure belongs to a Claim;
- every Allocation references a confirmed Payment;
- Invoice total equals line totals;
- Commission Accrual references its Schedule version;
- every regulatory submission references an approved Evidence Package.

## 74. Severity and Quarantine

Severity values:

```text
INFO
WARNING
ERROR
CRITICAL
```

Critical failures prevent or visibly flag publication. Invalid records may be rejected, quarantined, or routed for correction.

---

# Part XI — Lineage and Reconciliation

## 75. Lineage

Lineage tracks source system, contract, object, version, ingestion job, transformation, target dataset, metric, report, and export.

## 76. Business Lineage

Business lineage identifies which Policy, Claim, Payment, Agreement, package, or decision evidence contributed to a report value.

## 77. Technical Lineage

Technical lineage identifies the source table, event, job, mapping, transformation, and dataset.

## 78. Data Catalogue

The catalogue records owner, definition, classification, lineage, quality, retention, consumers, access, and version.

## 79. Source-to-Raw Reconciliation

Verify source count, event or file count, duplicates, rejects, amounts, Tenant ID, and date range.

## 80. Raw-to-Curated Reconciliation

Verify accepted and rejected counts, business keys, monetary totals, missing dimensions, late data, and unknown codes.

## 81. Domain-to-Report Reconciliation

Examples:

- Policy-issued count to Policy Portfolio;
- Invoice totals to Billing product;
- Payment-confirmed totals to Payment product;
- Claim Reserves to Claims product;
- Commission Settlements to Commission product.

## 82. Reconciliation Record

```text
reconciliationId
dataProduct
source
target
period
tenant
currency
sourceCount
targetCount
sourceAmount
targetAmount
difference
status
exceptions
createdAt
resolvedAt
```

## 83. No Silent Correction

Reconciliation never silently changes domain state. Corrections occur through source commands, governed pipeline corrections, or report restatement.

---

# Part XII — Reporting Categories

## 84. Operational Reporting

Examples:

- Underwriting queue;
- unassigned Claims;
- overdue Invoice queue;
- Payment failures;
- Renewal pipeline;
- notice deadlines;
- Commission disputes.

## 85. Management Reporting

Examples:

- conversion;
- policy growth;
- premium;
- Claim severity;
- cancellation;
- retention;
- Payment success;
- broker performance;
- commission expense.

## 86. Financial Reporting Support

The platform supports written premium, balances, collections, refunds, Claim payments, Commission expense, and reconciliation. It does not replace the general ledger.

## 87. Regulatory Reporting

Regulatory reports require approved definitions, source lineage, validation, reconciliation, approval, submission reference, and correction history.

## 88. Customer and Broker Reporting

Customer and broker reports use object-level authorization, masking, and data minimization.

## 89. Executive Reporting

Executive views may include growth, portfolio mix, conversion, loss indicators, cash collection, retention, service levels, regulatory exceptions, and security incidents.

---

# Part XIII — Read Models and Self-Service

## 90. Operational Read Models

Read Models optimize bounded queries such as Policy summary, Claim queue, Billing balance, broker portfolio, and Renewal queue. They are projections, not authoritative state.


## 91. Search

Search supports discovery but is not authoritative for Policy coverage, Claim financial state, Payment status, authority, or regulatory evidence.

## 92. Consistency and Rebuild

Read Models may be eventually consistent and should be rebuildable from events, snapshots, authoritative queries, and reconciliation checkpoints.

## 93. Self-Service Principle

Approved users explore curated Data Products rather than Raw data or production databases.

## 94. Workspace Controls

Workspaces define:

- tenant scope;
- purpose;
- approved Data Products;
- user or group;
- expiry;
- export policy;
- audit;
- resource limits.

## 95. Export Controls

Exports may require permission, purpose, row limit, masking, watermark, approval, expiry, encryption, and audit.

## 96. Governed versus Exploratory Metrics

Ad hoc metrics remain labeled exploratory until registered, reviewed, versioned, and approved.

---

# Part XIV — Privacy and Security

## 97. Analytical Classification

Classification is inherited from sources and may become stricter after combining datasets.

## 98. Tenant Isolation

Analytical isolation uses partitioning, tenant-aware views, row controls, access groups, tenant-scoped exports, and automated cross-tenant tests.

## 99. Pseudonymization

Pseudonymization may support portfolio analysis, testing, and model development. Re-identification keys remain separately protected.

## 100. Anonymization

Anonymization is used only when the result is reasonably irreversible. Removing direct names alone is not sufficient.

## 101. Sensitive Dimensions

Sensitive dimensions may include age, health, claims history, financial status, fraud signals, precise location, or legal status. Aggregation and access thresholds may apply.

## 102. Small-Cell Suppression

Reports may suppress or aggregate small groups to reduce re-identification risk.

## 103. Retention and Legal Hold

Analytical deletion and archive jobs check source retention, analytical retention, regulatory need, report reproducibility, and Legal Hold.

---

# Part XV — Data Science and AI Boundaries

## 104. Approved Workspace

A data-science workspace requires:

- purpose;
- owner;
- tenant scope;
- approved Data Products;
- classification;
- retention;
- export controls;
- reproducible environment;
- audit;
- model-governance integration.

## 105. Feature Dataset

```text
featureSetId
purpose
sourceDataProducts
featureDefinitions
observationTime
labelDefinition
tenantScope
jurisdiction
classification
version
qualityRules
```

## 106. Leakage Prevention

Training datasets prevent future-information leakage. Claim outcomes, later Payments, future Policy changes, and corrected facts must not appear in features before their observation time.

## 107. Authoritative State Boundary

Scores and recommendations remain analytical outputs. They become business state only after validation, governance, authorization, and application through an owning domain command.

## 108. Training Data Governance

Training data requires legal basis, minimization, lineage, quality, fairness review where applicable, retention, approval, deletion policy, and provider restrictions.

## 109. Model Monitoring Data

Monitoring may include drift, performance, calibration, fairness, override rate, data-quality failures, outcomes, and model version.

---

# Part XVI — Reporting APIs and Events

## 110. Reporting APIs

Representative endpoints:

```text
GET  /api/insurance-reporting/v1/metrics
GET  /api/insurance-reporting/v1/metrics/{metricId}
POST /api/insurance-reporting/v1/queries
GET  /api/insurance-reporting/v1/reports
GET  /api/insurance-reporting/v1/reports/{reportId}
POST /api/insurance-reporting/v1/reports/{reportId}/commands/generate
GET  /api/insurance-reporting/v1/data-products
GET  /api/insurance-reporting/v1/data-products/{dataProductId}
GET  /api/insurance-reporting/v1/reconciliations/{reconciliationId}
```

## 111. Export APIs

```text
POST /api/insurance-reporting/v1/exports
GET  /api/insurance-reporting/v1/exports/{exportId}
POST /api/insurance-reporting/v1/exports/{exportId}/commands/cancel
GET  /api/insurance-reporting/v1/exports/{exportId}/download-reference
```

## 112. Query Controls

Queries define the Data Product, measures, dimensions, filters, time range, currency view, tenant, and output format.

The platform applies authorization, row limits, cost controls, masking, classification, and audit.

## 113. Export Formats

Approved formats may include CSV, JSON, spreadsheets, signed archives, and regulatory fixed formats. Large exports are asynchronous and time-limited.

## 114. OpenAPI

Reporting APIs publish OpenAPI with measure and dimension definitions, tenant behavior, security, pagination, export lifecycle, errors, classification, and examples.

## 115. Data Product Events

```text
DataProductPublished
DataProductVersionCreated
DataProductQualityFailed
DataProductQualityRestored
DataProductReconciliationFailed
DataProductReconciliationResolved
DataProductAccessGranted
DataProductAccessRevoked
```

## 116. Reporting Events

```text
ReportGenerationRequested
ReportGenerated
ReportGenerationFailed
ReportRestated
ReportExportCreated
ReportExportDownloaded
ReportExportExpired
```

## 117. Event Restrictions

Events do not contain full reports, datasets, personal data, medical data, payment credentials, or unrestricted download links.

---

# Part XVII — Persistence and Physical Design

## 118. Logical Storage Categories

```text
Raw Object Storage
Validated Object Storage
Curated Analytical Tables
Semantic Metric Store
Operational Read Models
Search Indexes
Evidence Archive
Metadata Catalogue
```

## 119. Partitioning

Potential partition keys include tenant, reporting date, event date, business date, product line, jurisdiction, and currency.

## 120. Analytical Keys

Records preserve source aggregate ID, source version, Tenant ID, analytical surrogate key where useful, business date, and ingestion ID.

## 121. Schema Versioning

Every dataset records Schema Version. Breaking changes create a new dataset version or versioned view.

## 122. Corrections

Corrections preserve the original record, corrected record, reason, source, time, job or operator, and affected reports.

## 123. Deletion Marker

Where physical deletion is delayed, a marker may record source deletion, analytical restriction, pending purge, Legal Hold, or anonymized status.

---

# Part XVIII — Observability and Operations

## 124. Pipeline Metrics

```text
insurance_data_records_ingested_total
insurance_data_ingestion_failures_total
insurance_data_pipeline_duration_seconds
insurance_data_late_records_total
insurance_data_duplicate_records_total
insurance_data_quarantined_records_total
insurance_data_quality_failures_total
insurance_data_reconciliation_exceptions_total
insurance_data_product_freshness_seconds
```

## 125. Reporting Metrics

```text
insurance_reports_generated_total
insurance_report_failures_total
insurance_report_generation_duration_seconds
insurance_report_exports_total
insurance_report_export_failures_total
insurance_metric_query_duration_seconds
insurance_data_access_denials_total
```

## 126. Data Product Dashboard

Each Data Product dashboard shows freshness, volume, schema version, quality, reconciliation, consumer count, incidents, owner, last successful load, and retention status.

## 127. Alerts

Alert on:

- missed ingestion;
- incompatible schema;
- critical quality failure;
- reconciliation mismatch;
- stale Data Product;
- unexpected volume;
- currency mismatch;
- cross-tenant denial spike;
- report-generation failure;
- export anomaly;
- Legal Hold deletion attempt;
- sensitive-data leakage detection.

## 128. Runbooks

Required runbooks:

- ingestion gap;
- duplicate records;
- schema failure;
- quality failure;
- reconciliation mismatch;
- late data;
- incorrect metric;
- report restatement;
- export incident;
- tenant-isolation incident;
- retention failure;
- Legal Hold conflict;
- analytical-platform outage;
- legacy migration mismatch;
- contaminated model dataset.

---

# Part XIX — Testing Strategy

## 129. Contract Tests

Test event, snapshot, and file schemas, compatibility, Tenant ID, currency, effective dates, identifiers, and classification.

## 130. Pipeline Unit Tests

Test mapping, deduplication, late records, effective-date selection, currency preservation, reason codes, nulls, unknown values, corrections, and deletion markers.

## 131. Data Quality Tests

Verify completeness, uniqueness, referential integrity, amount totals, dates, statuses, tenant consistency, currency consistency, and source-version references.

## 132. Reconciliation Tests

Verify source-to-Raw, Raw-to-Curated, and domain-to-report counts and amounts, including duplicates, rejects, late records, corrections, and multiple currencies.

## 133. Metric Tests

Every governed metric requires formula, grain, filter, time-basis, currency, edge-case, restatement, historical-example, and owner-approval tests.

## 134. Security Tests

Attempt:

- cross-tenant access;
- restricted-column access;
- Raw Zone access;
- unapproved export;
- large-export abuse;
- small-cell re-identification;
- support-session misuse;
- direct production query;
- sensitive logging;
- unauthorized Data Product access.

## 135. Performance Tests

Measure ingestion throughput, event lag, batch duration, refresh time, report query, export generation, concurrent dashboard use, partition pruning, retention, and reconciliation.

## 136. Resilience Tests

Simulate delayed, duplicated, and missing events; source API failure; storage failure; analytical-store failure; catalogue failure; Kafka failure; partial batch; schema evolution; and pipeline restart.

## 137. Historical Reconstruction Test

1. select a Policy with multiple Versions;
2. select a Claim with loss between Policy changes;
3. reconstruct Policy facts at loss time;
4. reconstruct Reserve history;
5. reconstruct Payment and Settlement;
6. verify current Party changes do not alter history;
7. verify Product Version and Commission Schedule references;
8. compare source evidence and curated reports.

## 138. Architecture Fitness Functions

Automated controls verify:

1. analytical jobs cannot write transactional tables.
2. ordinary reporting does not query production databases directly.
3. every record includes Tenant ID.
4. every monetary measure includes currency.
5. historical reports preserve source versions and effective dates.
6. current Party data does not rewrite transaction history.
7. every Data Product has owner, contract, quality, lineage, and retention.
8. every governed metric has one registered definition.
9. Raw access is restricted.
10. sensitive fields are masked or excluded.
11. reconciliation failures are visible.
12. search is not an authoritative financial or coverage source.
13. Legal Hold is checked before deletion.
14. ungoverned exports are prohibited.
15. AI datasets require purpose, lineage, quality, and approval.
16. predictions cannot become state without domain command.
17. schema compatibility is tested.
18. pipeline retries are idempotent.
19. restatements preserve prior evidence.
20. data access and exports are audited.

---

# Part XX — Migration and Coexistence

## 139. Legacy Reporting Inventory

Inventory every report’s owner, purpose, sources, logic, frequency, consumers, regulatory status, fields, classification, known defects, and replacement plan.

## 140. Metric Rationalization

Legacy metrics are classified as:

```text
RETAIN
REDEFINE
MERGE
DEPRECATE
REGULATORY_FIXED
```

## 141. Historical Migration

Migration preserves source identifier, Tenant ID, reporting period, business date, currency, source version where available, source system, batch, quality status, and reconstruction confidence.

## 142. Parallel Reporting

Before cutover:

1. run legacy and new reports;
2. compare counts and amounts;
3. compare segmentation;
4. classify differences;
5. approve expected changes;
6. correct defects;
7. preserve evidence.

## 143. Coexistence

One authoritative metric definition is selected. Reports identify source, reconciliations span systems, duplicate extracts are controlled, and retirement dates are tracked.

## 144. Migration Constraints

Migration shall not silently change currency, invent unknown values, join current Party data to history without labeling, recalculate historical Commission or Rating with current rules, omit known limitations, or expose sensitive data in logs.

---

# Part XXI — First Motor Insurance Reporting Slice

## 145. Slice Objective

The first slice proves analytical lineage from Product and Proposal through Policy, Billing, Claims, Payment, Broker, Commission, and Regulatory Evidence.

## 146. Slice Scope

Support:

- one tenant;
- one motor Product Version;
- one broker channel;
- multiple Proposals and Quotes;
- accepted and expired Quotes;
- issued Policies;
- one Endorsement type;
- one Renewal flow;
- one cancellation type;
- motor vehicle-damage Claims;
- Invoices and Payments;
- one Collection Case;
- one Commission Schedule;
- one regulatory Evidence Package.

## 147. Initial Data Products

```text
Motor Quote Funnel
Motor Policy Portfolio
Motor Claims Performance
Motor Billing and Collections
Motor Broker and Commission
Motor Regulatory Evidence Index
```

## 148. Initial Metrics

```text
Proposal Count
Quote Count
Quote Conversion Rate
Policies Issued
Written Premium
Active Policy Count
Endorsement Premium Difference
Renewal Acceptance Rate
Cancellation Rate
Claim Count
Claim Frequency Indicator
Average Claim Reserve
Claim Paid Amount
Payment Success Rate
Outstanding Receivable
Commission Accrued
Commission Settled
```

## 149. Initial Dashboards

- Motor Sales Funnel;
- Motor Policy Portfolio;
- Motor Claims Operations;
- Motor Billing Health;
- Motor Broker and Commission;
- Motor Data Quality and Reconciliation.

## 150. Initial Reconciliation

Reconcile:

- accepted Quote to issued Policy;
- Policy premium to Billing Obligation;
- Invoice to Receivable;
- Payment to Allocation;
- Claim Payment Authorization to Payment;
- Policy transaction to Commission Accrual;
- domain record to analytical fact.

## 151. Pilot Exclusions

Exclude full actuarial earning, advanced profitability, catastrophe analytics, health data, multiple currencies, multiple jurisdictions, production regulatory schemas, autonomous model training, and unrestricted self-service.

## 152. Pilot Exit Criteria

- Data Products have owners and contracts;
- ingestion is repeatable;
- Tenant ID and currency are preserved;
- historical Policy meaning is preserved;
- core financial and Claim facts reconcile;
- metric definitions are approved;
- dashboards use curated products;
- sensitive data is masked;
- exports are audited;
- late data and corrections are tested;
- reconciliation failures are visible;
- lineage reaches source evidence;
- business, finance, and compliance owners accept the outputs.

---

# Part XXII — Risks and Trade-Offs

## 153. Risks

| Risk ID | Risk | Impact | Mitigation |
|---|---|---|---|
| INS-DAR-001 | Reports query transactional databases | operational impact and coupling | governed ingestion |
| INS-DAR-002 | current master data overwrites history | incorrect reporting | effective-dated snapshots |
| INS-DAR-003 | metrics differ by team | conflicting decisions | semantic registry |
| INS-DAR-004 | events are treated as complete records | missing attributes | enrichment and reconciliation |
| INS-DAR-005 | sensitive data spreads through analytics | privacy breach | minimization and masking |
| INS-DAR-006 | currency is mixed implicitly | financial error | explicit currency policy |
| INS-DAR-007 | reconciliation is omitted | undetected drift | mandatory reconciliation |
| INS-DAR-008 | dashboards become systems of record | incorrect actions | authoritative API boundary |
| INS-DAR-009 | AI datasets leak future data | invalid models | observation-time governance |
| INS-DAR-010 | late data changes reports silently | loss of trust | restatement policy |
| INS-DAR-011 | legacy metrics migrate unreviewed | inherited inconsistency | rationalization |
| INS-DAR-012 | pilot expands to enterprise transformation | delivery delay | focused motor products |

## 154. Trade-Offs

### 154.1 Near-Real-Time versus Complexity

Low-latency event pipelines improve operations, while periodic snapshots remain appropriate for financial and regulatory stability.

### 154.2 Historical Detail versus Storage

Versioned, effective-dated facts increase storage but preserve legal and financial meaning.

### 154.3 Central Metrics versus Team Flexibility

Central definitions reduce inconsistency. Exploratory measures remain possible but are labeled non-governed.

### 154.4 Self-Service versus Privacy

Self-service improves speed, but curated products, masking, row controls, and export governance are mandatory.

### 154.5 Shared Platform versus Domain Autonomy

A shared analytical platform improves reuse while Data Product ownership stays with insurance business and domain owners.

---

# Part XXIII — Confirmed Decisions

## 155. Architecture Decisions

This document confirms:

1. operational contexts remain authoritative.
2. ordinary reporting does not query production databases directly.
3. analytical data is delivered through governed Data Products.
4. historical reporting preserves effective time, transaction time, and source versions.
5. events support low-latency ingestion but are not always analytically complete.
6. snapshots and reconciliation are first-class.
7. every monetary measure preserves currency.
8. governed metrics have one registered definition.
9. current Party data does not rewrite historical context.
10. Raw data access is restricted.
11. search and dashboards are not systems of record.
12. reconciliation failures are governed and visible.
13. restatements preserve prior evidence.
14. sensitive data is minimized, masked, and access-controlled.
15. Legal Hold applies to analytical retention.
16. AI uses approved Feature Datasets.
17. predictions remain non-authoritative until applied through domain commands.
18. Data Products have owner, quality, lineage, retention, and support.
19. the first slice delivers six motor-insurance Data Products.
20. the next document is the Insurance Test Strategy.

---

# Part XXIV — Review and Approval

## 156. Review Questions

1. Are operational and analytical boundaries clear?
2. Is the layered architecture appropriate?
3. Are ingestion patterns governed?
4. Are Data Contracts complete?
5. Are facts and dimensions suitable?
6. Are Data Products correctly scoped?
7. Are metrics governed sufficiently?
8. Are effective dating and restatement clear?
9. Are quality and reconciliation complete?
10. Is lineage sufficient?
11. Are privacy and tenant controls adequate?
12. Are self-service controls practical?
13. Are Data Science boundaries safe?
14. Are testing and migration adequate?
15. Is the motor slice narrow enough?

## 157. Approval Criteria

This document may move from `Draft` to `Review` when principles, layers, ingestion, contracts, model, facts, dimensions, Data Products, metrics, effective dating, quality, lineage, reconciliation, reporting, read models, self-service, privacy, Data Science, APIs, events, physical design, operations, testing, migration, and pilot are accepted.

It may move to `Approved` when:

- Insurance Data Architect approves;
- Insurance Reporting Architect approves;
- Insurance Domain Architect approves;
- bounded-context owners approve source contracts;
- Finance approves financial measures;
- Claims approves Claims measures;
- Distribution and Commission approve broker measures;
- Regulatory Reporting approves evidence controls;
- Security and Privacy approve access and retention;
- Data Platform approves implementation;
- Quality approves tests and reconciliation;
- Operations approves runbooks;
- Program Delivery approves.

---

## 158. References

### 158.1 Repository References

- `insurance-domain/00-architecture-coverage-and-consistency-audit.md`
- `insurance-domain/01-insurance-domain-vision.md`
- `insurance-domain/02-capability-and-bounded-context-map.md`
- `insurance-domain/03-canonical-insurance-model.md`
- `insurance-domain/04-product-coverage-rating-and-underwriting.md`
- `insurance-domain/05-proposal-and-quote-architecture.md`
- `insurance-domain/06-policy-administration-architecture.md`
- `insurance-domain/07-endorsement-renewal-and-cancellation.md`
- `insurance-domain/08-claims-architecture.md`
- `insurance-domain/09-billing-payments-and-collections.md`
- `insurance-domain/10-party-broker-and-commission.md`
- `insurance-domain/11-insurance-api-and-event-catalogue.md`
- `insurance-domain/12-insurance-integration-map.md`
- `insurance-domain/13-regulatory-security-and-audit.md`
- Enterprise Platform Architecture;
- Product Studio Architecture;
- Metadata Runtime Architecture;
- Runtime Provider Architecture;
- Integration Hub Architecture;
- Platform Security, Data, API, Event, Workflow, Operations, and Testing documents.

### 158.2 External Reference Areas

- insurance data warehousing;
- Data Product architecture;
- effective-dated analytics;
- semantic metrics;
- regulatory reporting;
- data quality;
- data lineage;
- reconciliation;
- privacy-preserving analytics;
- machine-learning data governance.
