# Dashboard

**Tableau Public link:** [Telco Churn & Revenue at Risk](https://public.tableau.com/app/profile/noah.fighter/viz/TelcoChurnRevenueatRisk/Dashboard1)

**HTML version:** [Churn Revenue Risk](https://claude.ai/artifact/GKzGFjvjCnXpR52oUMoPGf) — same charts and numbers, built as an interactive web page.

## What it shows

Built from the CSVs in `data/processed/` (see [sql/08_export_dashboard_extracts.sql](../sql/08_export_dashboard_extracts.sql)):

1. **KPI header** — overall churn rate, current MRR, MRR lost to churn (`overview_kpis.csv`)
2. **Churn by tenure bucket** — bar chart showing churn is highest in the first few months (`churn_by_tenure_bucket.csv`)
3. **Churn by contract / internet service / payment method** — three small breakdowns side by side, so a viewer can see which single factor correlates most with churn (`churn_by_contract.csv`, `churn_by_internet_service.csv`, `churn_by_payment_method.csv`)
4. **Revenue at risk by segment** — the main chart: combined segments ranked by projected annual revenue at risk, not raw churn rate — this is the chart that should drive the "where do we act first" conversation (`revenue_at_risk_by_segment.csv`)

Two more analyses exist in the SQL pipeline but aren't charted here (they're tabular, not visual, and belong more in the write-up than a dashboard) — see [analysis/findings.md](../analysis/findings.md):
- **Significance checks** — are the churn gaps for electronic check and fiber optic real, or could they be noise? (`significance_checks.csv`)
- **Retention ROI scenario** — what would it cost to run a retention campaign on the top segment, and at what point does it pay for itself? (`retention_roi_scenario.csv`)

## Building the Tableau Public version

Tableau Public only supports authoring in the desktop app — there's no web-based builder — so this part has to be done by hand. Install [Tableau Public Desktop](https://public.tableau.com/en-us/s/download) (free), then:



![dashboard](dashboard-screenshot.png)
