# Reconciliation desk Operations: Business Analysis Case Study

## Purpose and scope

Reconciliation desk Operations is a portfolio prototype for analysing payment-reconciliation exceptions and routing them into a traceable human investigation workflow. It uses synthetic events and is not connected to Sportserve or any employer system.

This case study explains the business problem, users, process, rules, requirements, acceptance criteria and evaluation approach represented by the current pilot. It distinguishes implemented behaviour from recommendations for a future enterprise deployment.

## 1. Business problem

Payment operations teams may need to compare records from an internal ledger, a payment provider and supporting operational sources. When records do not align, staff need to identify the affected reference, understand the evidence, investigate the exception and record a reasoned outcome.

A fragmented process can create risks such as:
- Missing or duplicate records going unnoticed.
- Amount or status differences requiring manual investigation.
- Adjustments without readily available approval evidence.
- Cases being handled inconsistently or without clear ownership.
- Review decisions being difficult to reconstruct later.
- New evidence arriving after a case has already been reviewed.

These are problem scenarios the prototype is designed to explore; they are not claims about measured conditions at any named employer.

## 2. Stakeholders and users

| User / stakeholder | Need or responsibility |
|---|---|
| Payments operations analyst | Review evidence, investigate an exception, record notes and propose a disposition. |
| Reviewer / team lead | Independently review the analyst's evidence and close or return the case with a reason. |
| Auditor / control function | Inspect case history and application audit entries. |
| Data / integration operator | Import validated source events and monitor ingestion outcomes. |
| Operations manager | Understand exception volumes, categories, ownership and process performance. |
| Application / data team | Maintain source mappings, access controls, reliability and reporting. |

The prototype implements analyst, reviewer, auditor and ingest roles. The operations-manager reporting view is a stakeholder need for further design, not a claim that a complete management reporting module exists.

## 3. Process view

### Exception-management workflow

```mermaid
flowchart TD
    A[Receive ledger and provider records] --> B[Validate and normalize source events]
    B --> C[Match by provider and transaction reference]
    C --> D[Evaluate reconciliation rules]
    D --> E{Exception detected?}
    E -- No --> F[Retain matched event history]
    E -- Yes --> G[Create or refresh investigation case]
    G --> H[Analyst reviews evidence and records notes]
    H --> I[Submit proposed resolution for review]
    I --> J[Reviewer checks evidence]
    J --> K{Review decision}
    K -- Return --> H
    K -- Close --> L[Record disposition and audit entry]
    L --> M[Monitor outcomes and recurring patterns]
```

This is a process-level view of the implemented pilot. It does not imply that a closed case establishes fraud, authorizes a payment action or proves that a financial difference has been settled.

## 4. Business rules represented

| Rule | Current pilot behaviour | Operational meaning |
|---|---|---|
| Transaction matching | Uses provider plus reference as the reconciliation key. | Records must be associated with the same transaction before comparison. |
| Duplicate detection | Flags more than one ledger or provider record for a reference. | Ambiguous records are not silently added together. |
| Amount mismatch | Compares integer minor-unit amounts where exactly one record exists on each side. | Differences are surfaced for investigation. |
| Status mismatch | Compares final ledger and provider statuses. | Conflicting outcomes require review. |
| Missing counterpart | Flags an approved event when its counterpart is absent beyond a 24-hour grace period. | Delayed or missing records become visible. |
| Adjustment evidence | Flags staff adjustment events without an approval reference. | A missing reference is a control exception, not proof that approval never occurred. |
| Repeated complaints | Flags three or more complaint events for a provider/reference group. | Repeated customer issues can be prioritised. |
| Amount anomaly | Uses a demo-only Isolation Forest signal against a synthetic baseline. | An unusual amount is a low-severity review lead, not a fraud probability. |
| New evidence | Reopens a case when the evidence set changes. | Prior review should not suppress newly received information. |
| Human disposition | Analyst proposes; a separate reviewer closes or returns the case with a reason. | The system supports human review rather than an automated fraud verdict. |

The 24-hour threshold, KES-only scope and other rules are prototype assumptions. A real organisation would need stakeholder approval, documented service levels and source-specific lifecycle definitions before adopting them.

## 5. Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | The system shall accept events from defined source types using a documented data contract. |
| FR-02 | The system shall validate required identifiers, timestamps, status, currency and amount fields before ingestion. |
| FR-03 | The system shall reject unknown fields and invalid source/status combinations. |
| FR-04 | The system shall identify duplicate, missing, amount-mismatch and status-mismatch conditions using configured rules. |
| FR-05 | The system shall create a case containing the rule, severity and evidence identifiers for each detected signal. |
| FR-06 | An authorised analyst shall be able to inspect case evidence, claim a case and record an investigation note. |
| FR-07 | An analyst shall be able to submit a proposed resolution for independent review. |
| FR-08 | An authorised reviewer shall be able to close or return a case and provide a reason. |
| FR-09 | The system shall record case actions in an application audit history. |
| FR-10 | An auditor shall be able to inspect audit entries without performing analyst or reviewer actions. |
| FR-11 | The system shall detect replayed event identifiers and reject conflicting reuse of an identifier. |
| FR-12 | The system shall expose an operational snapshot and a bounded case export to authorised users. |

These are business-level requirements derived from the current code and operating guide. They are not a formally approved employer requirements specification.

## 6. Example acceptance criteria

### AC-01: Amount mismatch
- Given exactly one ledger record and one provider record share a provider/reference key,
- when their integer amounts differ,
- then the system creates an amount-mismatch case containing both event identifiers,
- and the case is available to an authorised analyst.

### AC-02: Duplicate records
- Given multiple ledger records share the same provider/reference key,
- when reconciliation runs,
- then the system flags the group as ambiguous,
- and does not silently sum the records into a single transaction.

### AC-03: Independent review
- Given an analyst has submitted a case for review,
- when a separate authorised reviewer examines it,
- then the reviewer can close or return the case with a reason,
- and the action is recorded in the audit history.

### AC-04: New evidence after review
- Given a case has already been reviewed,
- when a new relevant source event changes its evidence set,
- then the case is reopened for investigation,
- and the previous disposition remains visible in the audit history.

### AC-05: Ingestion replay
- Given an event identifier and canonical payload have already been accepted,
- when the same event is submitted again,
- then it is treated as a replay rather than a new transaction.
- If the same identifier is submitted with different content, the conflicting batch is rejected.

## 7. Data and integration considerations

The pilot's normalized event contract includes:
- Immutable event identifier.
- Source type and pseudonymous provider key.
- Pseudonymous transaction reference.
- Timezone-aware event timestamp.
- Source-specific status.
- Integer amount in minor currency units.
- Currency code.
- Optional pseudonymous actor and approval reference for staff adjustments.

The current pilot supports KES and expects one final snapshot record per reference per ledger/provider side. A production design would need lifecycle-aware event versioning, source provenance, late-arriving event handling, currency rules and formally agreed reconciliation keys.

No names, email addresses, account numbers, card numbers, device identifiers or raw support-ticket contents are required by the documented event contract.

## 8. Non-functional and control requirements

A production-oriented requirements discussion should cover:
- **Access control:** organisation identity, MFA, joiner/mover/leaver processes and least-privilege roles.
- **Auditability:** durable, independently protected audit records and clear retention rules.
- **Security:** encrypted transport and storage, managed secrets, rate limits and secure backups.
- **Reliability:** retry strategy, replay handling, failed-batch visibility and recovery procedures.
- **Performance:** agreed ingestion throughput and investigation-queue response targets.
- **Privacy:** lawful purpose, data minimisation, retention, deletion and access monitoring.
- **Operational governance:** documented ownership, escalation paths, service levels and human decision authority.

The current local pilot has role-based bearer-token access and an application-level audit view. It does not implement enterprise SSO/MFA, tamper-proof external audit, tenant isolation or production-grade security controls.

## 9. How success should be evaluated

No operational benefit is claimed from the synthetic demonstration. Before a pilot with authorised real data, stakeholders should agree a baseline and measure:

| Measure | Definition to agree |
|---|---|
| Reconciliation coverage | Share of eligible reference groups with exactly one matching record on both sides and aligned amount/status. |
| Exception rate | Share of eligible reference groups generating at least one review signal. |
| Investigation time | Median elapsed time from case creation to documented disposition. |
| First-review resolution | Share of reviewed cases resolved without being returned for more evidence. |
| False-positive rate | Share of reviewed signals judged not to represent an actionable exception, using an agreed label policy. |
| Backlog age | Age distribution of unresolved cases against the agreed service level. |
| Data completeness | Share of ingested records passing required-field and source-quality checks. |

Metrics must be segmented by source, exception type and period. Overlapping signal categories should not be added together as if they were unique transactions.

## 10. Verification and current limitations

The repository contains a runnable local pilot, role-restricted case workflow, synthetic fixture, operational tests and documentation. The operating guide describes the current data contract and limitations.

The pilot:
- Uses synthetic data in its public demonstration.
- Does not connect to Sportserve or any employer database.
- Does not execute, reverse or settle payments.
- Does not establish fraud or make disciplinary decisions.
- Does not provide a production-ready enterprise security boundary.
- Uses an experimental amount anomaly rule only as a low-severity review signal.

The public demo and automated tests demonstrate selected application behaviour, not production readiness or measured business impact.

## 11. Business Analysis skills demonstrated

This project provides evidence of:
- Framing an operational problem and identifying stakeholders.
- Mapping an exception-handling process and decision points.
- Translating business rules into functional requirements.
- Writing testable acceptance criteria.
- Considering data contracts, source quality and integration constraints.
- Separating user roles and control responsibilities.
- Defining measurable outcomes without inventing performance results.
- Documenting assumptions, exclusions and risks.

A real workplace Business Analyst would additionally validate these artefacts through stakeholder interviews, process observation, workshops, prioritisation, sign-off and iterative user acceptance testing.

## Related documentation

- [Project README](../README.md)
- [Operations manual and current pilot behaviour](OPERATIONS.md)
- [Data-source setup](DATA_SOURCES.md)
- [Integration boundaries](INTEGRATIONS.md)
- [Production readiness](PRODUCTION_READINESS.md)
