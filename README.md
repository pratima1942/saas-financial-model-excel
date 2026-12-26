# B2B SaaS Financial Model, Data Cleaning & Executive KPI Dashboard

## 1. Business Context & Problem Statement
Early-stage and scaling B2B SaaS companies often struggle with fragmented subscription exports that include duplicate customer records, trailing whitespace on foreign keys, mixed date formats, and more. Without a standardised reconciliation pipeline, leadership cannot accurately track **Monthly Recurring Revenue (MRR)**, **Net Revenue Retention (NRR)**, or **Unit Economics (CAC / LTV)**.

This repository houses an end-to-end Microsoft Excel financial modelling and analytics workflow that transforms raw, multi-table SaaS subscription data into an audit-ready financial model and executive KPI dashboard.

---

## 2. Repository Structure

```text
saas-financial-model-excel/
├── README.md
├── charter/mini-charter.pdf
├── model/
│   ├── saas-sandbox-v1.xlsx
│   ├── saas-model-v1.xlsx
│   └── kpi-dashboard.xlsx
│   ├── hubspot-financial-model.xlsx
├── data/
│   ├── data-dictionary.md
│   └── sources.md            (filings, URLs, dates)
├── docs/
│   ├── assumptions-log.pdf
│   ├── kpi-definitions.pdf
│   └── scenario-notes.md     (base, upside, downside)
└── assets/screenshots/
```

---

## 3. Technical Workflow & Key Features

### Phase 1: Data Hygiene, Lookups & Base Model (`model/saas-model-v1.xlsx`)
* **Non-Destructive Architecture:** Raw data is isolated in `Raw_Data` Excel Tables (`Ctrl + T`), with all transformations executed dynamically in `Cleaned_Data`.
* **Data Standardisation:** Eliminated invisible whitespace and casing inconsistencies using `TRIM()`, `CLEAN()`, `PROPER()`, and `UPPER()`; standardised mixed international date strings into true Excel serial dates (`DD-MM-YYYY`).
* **Customer & Account Classification:** Extracted email domains via `TEXTAFTER()` to segment B2B corporate accounts from personal domains (`gmail.com`, `yahoo.com`) and quarantined duplicate primary keys without deleting raw rows, while preserving legitimate multi-subscription accounts.
* **Relational Lookups & Error Handling:** Built multi-attribute lookups using `XLOOKUP`, `INDEX/XMATCH` and `INDEX/MATCH` with explicit fallback flags (`"Invalid Plan"`, `"Orphan Customer"`) to catch referential integrity breaks without `#N/A` errors.
* **Audit Reconciliation:** Implemented `COUNTA`, `COUNTIF`, and `SUMIFS` control checks in the `KPI_Dashboard` Data Governance Control Box (`Raw Records Imported = Verified Clean Records + Quarantined Anomalies`, e.g., `13 = 11 + 2` → `Pass`) using row-level `Data _issue_flag` statuses (`"OK"` vs. `"<>OK"`).
* **Helper-Column Cleaning & Value Freezing:** Standardised text, dates, and duplicates using staged formula helper columns (`TRIM`, `CLEAN`, `PROPER`, `DATEVALUE`), then converted the finalised outputs to static values (`Paste Special > Values`) and removed temporary helper columns to keep the production table lightweight, fast, and immune to broken formula chains.


### Phase 2 (Week 3): Power Query ETL & Dynamic Aggregation
* **Automated ETL Pipeline:** Built repeatable Power Query transformations (`Append`, `Merge`, `Unpivot`) to clean and reshape multi-table SaaS subscription data with one-click refresh (`Data > Refresh All`).
* **Multidimensional Slicing:** Configured Pivot Tables with calculated fields and connected Slicers to analyse MRR and active seats across customer tiers, regions, and billing cycles.

### Phase 3 (Week 4 — Gate 1): 3-Year SaaS Financial Model & Executive Dashboard (`model/`)
* **Financial & Cohort Modelling (`model/saas-model-v1.xlsx`):** Built a 3-year revenue forecast, cohort retention matrix, and sensitivity analysis (`Goal Seek` & `Data Tables`) across **Base, Upside, and Downside** cases (`docs/scenario-notes.md`).
* **Unit Economics & Executive Dashboard (`model/kpi-dashboard.xlsx`):** Tracked core SaaS KPIs (**ARR, MRR Movements, GRR, NRR, CAC, LTV:CAC, Payback Period**) with conditional variance alerts and governance documentation (`charter/mini-charter.pdf`, `docs/assumptions-log.pdf`).
---

## 4. Core SaaS KPI Definitions Used

| Metric | Formula / Logic | Business Purpose |
| :--- | :--- | :--- |
| **MRR (Monthly Recurring Revenue)** | `Σ (Active Base Plan Price + Seat Overage) × (1 - Discount %)` | Measures predictable monthly subscription run-rate |
| **ARR (Annual Recurring Revenue)** | `MRR × 12` | Standardizes top-line SaaS scale for annual valuation |
| **GRR (Gross Revenue Retention)** | `(Starting MRR - Contraction - Churn) ÷ Starting MRR` | Measures core product stickiness (capped at 100%) |
| **NRR (Net Revenue Retention)** | `(Starting MRR + Expansion - Contraction - Churn) ÷ Starting MRR` | Measures organic revenue growth from existing customers |
| **LTV : CAC Ratio** | `[(ARPA × Gross Margin %) ÷ Logo Churn Rate] ÷ CAC` | Evaluates long-term customer profitability vs. acquisition cost |

---

## 5. How to Inspect & Use
1. Download the `.xlsx` workbooks from the `/model` directory and open them in **Microsoft Excel 365/2024** (required for dynamic array functions such as `TEXTAFTER`, `UNIQUE`, and `XLOOKUP`).
2. Review `data/data-dictionary.md` and `docs/assumptions-log.pdf` for schema definitions, modelling assumptions, and colour-coding conventions (**Blue font** = hardcoded inputs, **Black font** = same-sheet formulas, **Green font** = cross-sheet links).
   * **Regional Number Formatting (`en-IN`):** Workbooks authored on Windows India (`en-IN`) regional settings display USD figures using OS-level lakh/crore digit grouping (for example, `$4,60,968.00` instead of `$460,968.00`) even when `[$-409]` currency formatting is applied. Underlying numeric values are unaffected and automatically render with international thousand separators when opened on a US-locale system.

3. On the `KPI_Reconciliation` tab inside each workbook, verify that all **Audit Check** cells display `0` / `PASS`.

---

*Part of the 22-Week B2B SaaS Business Analyst Portfolio Roadmap (Gate 1 Deliverable).*
