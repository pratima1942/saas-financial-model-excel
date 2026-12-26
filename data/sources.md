# Data Sources & Lineage

## 1. Real-World Financial & Operating Dataset: HubSpot, Inc. (`NYSE: HUBS`)
* **Purpose:** Powers the Week 4, 3-Year SaaS Financial & Cohort Model (`model/hubspot-financial-model.xlsx`) and Gate 1 Executive KPI Dashboard (`model/kpi-dashboard.xlsx`).
* **Source Type:** Audited SEC Filings & Official Investor Relations Presentations (Public Record)
* **Official Portals:**
  * HubSpot Investor Relations — SEC Filings: `https://hubspot.com`
  * HubSpot Investor Relations — Quarterly Results & Events: `https://hubspot.com`
* **Download Date:** `24-12-2026`
* **Date Standard Used in Workbooks:** `dd-mm-yyyy`
* **Filings & Presentations Extracted:**
  1. **FY 2025 Form 10-K (`.xls`)** — Filed `11-02-2026` (Covers audited full-year FY 2023, FY 2024, and FY 2025 Consolidated Statements of Operations and FY 2024–FY 2025 Consolidated Balance Sheets; used alongside Q1–Q3 2025 10-Q figures to derive Q4 2025 quarterly metrics).
  2. **Q1 2026 Form 10-Q (`.xls`)** — Filed `07-05-2026` (Covers Q1 2026 and prior-year Q1 2025 quarterly Income Statements plus Q1 2026 ending Balance Sheet).
  3. **Q2 2026 Form 10-Q (`.xls`)** — Filed `05-08-2026` (Covers Q2 2026 and prior-year Q2 2025 quarterly Income Statements plus Q2 2026 ending Balance Sheet).
  4. **Q3 2026 Form 10-Q (`.xls`)** — Filed `04-11-2026` (Covers Q3 2026 and prior-year Q3 2025 quarterly Income Statements plus Q3 2026 ending Balance Sheet).
  5. **Q3 2026 Investor Presentation (`.pdf`)** — Released `04-11-2026` (Extracted Q3 2026 ending Total Customers [`311,000`, Slide 14], Calculated Billings [`$925M`, Slide 10], TTM Free Cash Flow [`$718,978k`, Slide 24], Q4/FY 2026 Revenue Guidance midpoints [`$946M` / `$3,686M`, Slides 11–12], and Non-GAAP Operating Margin target [`21%` FY26e, Slide 17]).
* **Transformation & Scope Notes:**
  * SEC financial tables reported in `$ in thousands` (and weighted-average share counts in thousands) are normalised to full units (`× 1,000`) inside Power Query (`Clean_Financials`, `399` non-null data rows), while per-share EPS rows (`Unit_Scale = "Exact"`) remain unscaled (`1x`).
  * Presentation benchmarks are staged in `tbl_IR_Benchmarks` (`IR_Benchmarks` tab) in normalised full units; implied annualised ASRPC (`$11,964.53` in Q3 2026) is derived from Subscription Revenue and ending Total Customers.
  * Because public SEC filings and the Q3 2026 slide deck do not publish quarterly tables for Net Revenue Retention (`NRR`) or Customer Dollar Retention (`C$R` / GRR), `NRR`, `GRR`, and Logo Churn are modelled using documented **Blue** assumptions in `docs/assumptions-log.pdf`.

---

## 2. Transactional ETL Dataset: RavenStack SaaS Subscription & Churn Analytics Dataset
* **Purpose:** Powers multi-table Power Query ETL, cohort date logic, and Pivot Table slicing (`model/saas-model-v1.xlsx` & `model/kpi-dashboard.xlsx`).
* **Source URL:** `https://kaggle.com`
* **Kaggle Dataset Slug (CLI/API reference):** `rivalytics/saas-subscription-and-churn-analytics-dataset`
* **Author / Publisher:** River @ Rivalytics
* **Licence:** MIT Licence (educational and portfolio use with attribution)
* **Download Date:** `19-12-2026`
* **Date Standard Used in Workbooks:** `dd-mm-yyyy`
* **Tables Included:**
  * `accounts.csv` — 500 customer account rows (loaded in Week 2 `BA-24`)
  * `subscriptions.csv` — 5,000 subscription rows (loaded in Week 2 `BA-24`)
  * `churn_events.csv` — 600 churn event rows (merged in Week 3 Power Query pipeline)
  * `support_tickets.csv` — 2,000 support ticket rows (supplementary reference)
  * `feature_usage.csv` — 25,000 usage rows (supplementary reference)

---

## 3. Sandbox Baseline Dataset
* **Workbook:** `model/saas-sandbox-v1.xlsx`
* **Description:** 13-row synthetic baseline dataset (`Accounts_Dim` = 10 rows, `Subscriptions_Fact` = 13 rows, `FX_Rates` = 3 rows) used in Week 2 (`BA-19`, `BA-20`, `BA-24`) to verify edge-case quarantine rules (`SUB-512` orphan `ACC-999`, `SUB-513` invalid date `31/02/2026`) and lock headline KPI logic before scaling to RavenStack and HubSpot.
