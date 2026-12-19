# Data Sources & Lineage

## Primary Dataset: RavenStack SaaS Subscription & Churn Analytics Dataset
* **Source URL:** https://kaggle.com
* **Kaggle Dataset Slug (CLI/API reference):** `rivalytics/saas-subscription-and-churn-analytics-dataset`
* **Author / Publisher:** River @ Rivalytics
* **License:** MIT License (educational and portfolio use with attribution)
* **Download Date:** 19-12-2026
* **Date Standard Used in Workbooks:** `dd-mm-yyyy`
* **Tables Included:**
  * `accounts.csv` — 500 customer account rows (loaded in Week 2 `BA-24`)
  * `subscriptions.csv` — 5,000 subscription rows (loaded in Week 2 `BA-24`)
  * `churn_events.csv` — 600 churn event rows (deferred to Week 3 Power Query merge)
  * `support_tickets.csv` — 2,000 support ticket rows (supplementary reference)
  * `feature_usage.csv` — 25,000 usage rows (supplementary reference)

## Sandbox Baseline Dataset
* **Workbook:** `model/saas-sandbox-v1.xlsx`
* **Description:** 13-row synthetic baseline dataset (`Accounts_Dim` = 10 rows, `Subscriptions_Fact` = 13 rows, `FX_Rates` = 3 rows) used in Week 2 to verify edge-case quarantine rules (`SUB-512` orphan `ACC-999`, `SUB-513` invalid date `31/02/2026`) and lock headline KPI logic prior to scaling to RavenStack.
