# PRD: Patient Readmission Risk & Hospital Ops Analytics Pipeline

## 1. Overview

**Project name:** Patient Readmission Risk & Hospital Ops Analytics
**Owner:** [Your name]
**Purpose:** A portfolio project simulating the end-to-end Data Engineering pipeline , built on synthetic healthcare data, using Databricks
**Status:** Planning

## 2. Problem Statement

Hospitals face financial penalties under CMS's Hospital Readmissions Reduction Program (HRRP) when patients are readmitted within 30 days of discharge for certain conditions. Care teams need visibility into which patients are at high risk of readmission so they can intervene early — but this requires clean, governed, well-modeled data pulled together from multiple clinical sources (encounters, conditions, medications, procedures, payers).

This project builds that data pipeline end-to-end: from raw synthetic EHR data to a governed Gold layer that powers a readmission-risk dashboard.

## 3. Business Impact / Value Proposition

- Reducing 30-day readmissions by even 1–2% avoids six-figure CMS penalties for a mid-size hospital and improves patient outcomes.
- A unified, trusted Gold layer lets clinical and finance teams answer questions (readmission rate by diagnosis/provider/payer, cost per encounter) without manual data wrangling.
- Demonstrates the full skill set a hiring manager expects from a mid-level DE: ingestion, transformation, modeling, orchestration, governance, and cost-aware design.

## 4. Goals

| Goal | Success Criteria |
|---|---|
| Build a working Bronze → Silver → Gold pipeline | All layers populated as Delta tables in Unity Catalog |
| Model data using a star schema | `fact_admissions` + 5 dimension tables queryable via SQL |
| Implement data quality checks | DLT expectations catching and quarantining >90% of injected bad records |
| Automate the pipeline | Scheduled Databricks Workflow runs Bronze→Silver→Gold without manual triggers |
| Support incremental loads | A second batch of synthetic data merges into existing tables without full reloads |
| Produce a business-facing output | A Databricks SQL dashboard showing readmission rate trends and cost-avoidance estimate |
| Document decisions | README covering architecture, modeling rationale, and assumptions |

## 5. Non-Goals (Out of Scope)

- Real-time/streaming ingestion (batch only, to stay within Free Edition compute quotas)
- Multi-cloud ingestion (Azure Blob as an external source is deferred — see prior discussion; sticking to Unity Catalog Volumes to avoid data silos)
- Production-grade ML model tuning — a baseline model is a stretch goal, not a core deliverable
- Multi-tenant or row-level security simulation (nice-to-have, not required for v1)

## 6. Data Source

- **Tool:** Synthea (MITRE's open-source synthetic patient generator)
- **Format:** CSV export (simpler for Delta ingestion than FHIR/JSON for v1)
- **Volume:** Start at 5,000–10,000 synthetic patients; scale up only after validating the pipeline logic, to avoid burning Free Edition compute quotas on buggy self-joins
- **Tables generated:** patients, encounters, conditions, medications, procedures, payers, immunizations, care plans

## 7. Architecture

**Ingestion (Bronze)**
Synthea output uploaded to a Unity Catalog Volume → batch read job lands raw files as Bronze Delta tables with ingestion metadata (`_ingested_at`, `_source_file`).

**Cleansing & Conformance (Silver)**
Type standardization, deduplication, patient ID resolution across tables. Data quality enforced via Lakeflow Declarative Pipelines (DLT) expectations (e.g., non-null admission dates, valid ICD-10 codes, valid date ranges). Bad records quarantined, not dropped.

**Business/Dimensional Layer (Gold)**
Star schema: `fact_admissions`, `dim_patient`, `dim_provider`, `dim_diagnosis`, `dim_payer`, `dim_date`. Derived metrics: 30-day readmission flag, length-of-stay, cost per encounter, readmission rate by diagnosis/provider/payer.

**Orchestration**
Databricks Workflows chaining Bronze → Silver → Gold, scheduled on a batch cadence (daily/weekly). Optional GitHub Actions for notebook linting/smoke tests.

**Incremental Loads**
A second Synthea batch simulates new data arriving; Silver/Gold layers handle merge/upsert (`MERGE INTO`) rather than full reloads.

**Consumption**
Databricks SQL dashboard: readmission trends, high-risk patient list, cost-avoidance estimate, provider/diagnosis breakdowns.

**Governance**
Unity Catalog schema/table permissions simulating role-based access (clinical vs. finance schemas).

**ML (stretch goal only)**
MLflow-tracked baseline model (logistic regression) predicting readmission risk, registered in UC Model Registry, batch-scored nightly.

## 8. Timeline (Mid-Range Scope, ~3–4 Weeks Part-Time)

| Week | Focus |
|---|---|
| 1 | Environment setup, Synthea data generation, Bronze ingestion |
| 2 | Silver transformations + DLT data quality rules |
| 3 | Gold star schema + Workflows orchestration + incremental load handling |
| 4 | SQL dashboard, README/architecture doc, (optional) ML scoring |

## 9. Risks & Constraints

| Risk | Mitigation |
|---|---|
| Free Edition daily/monthly compute quota exhaustion | Start with small patient volume; avoid always-on streaming; test logic on small data before scaling |
| Self-join for readmission flag is compute-heavy | Validate on 5K patients before scaling to 50K |
| No external cloud storage support in Free Edition | Use Unity Catalog Volumes as the single source of truth (avoids the data-silo problem entirely) |
| Scope creep from ML stretch goal | Treat ML as optional; core deliverable is pipeline + modeling + orchestration |

## 10. Deliverables

1. Working Databricks workspace with Bronze/Silver/Gold catalogs and schemas
2. DLT pipeline with documented data quality expectations
3. Star schema Gold layer with derived readmission/cost metrics
4. Scheduled Databricks Workflow (with incremental load support)
5. Databricks SQL dashboard
6. README with architecture diagram, modeling rationale, and assumptions
7. (Stretch) MLflow-tracked readmission risk model

*Initial setup steps are tracked separately in `Initial_Setup_Checklist.md`.*
