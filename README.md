# PLP DA A4 — Student EDA and Board Report

This repository combines two analytics engagements: student-performance EDA for a county education office and a one-page sales story for the Duka Electronics board.

## Contents
- `generate_data.py` — the supplied student generator (seed 55) plus the uploaded generator source, including the Duka generator (seed 2026).
- `student_performance.csv`, `duka_sales.csv` — generated datasets.
- `student_eda.ipynb` — five-stage student analysis.
- `board_report.ipynb` — board storyboard, chart code and makeover comparison.
- `duka_sales_exploration.ipynb` — the supplied Week 3 Duka exploration notebook.
- `reports/duka_board_report.png` — single-page visual report.
- `figures/` — EDA charts and before/after chart makeover.
- `dashboard.md` — dashboard build and publication checklist.

## Run locally
Use Python 3.10 or later.

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python generate_data.py
jupyter notebook
```

Open `student_eda.ipynb` and `board_report.ipynb` from the repository root and run each from top to bottom. The fixed random seeds make the generated data reproducible.

## Five key EDA insights
1. **99 learners (8.2%) are At Risk**, using the assignment threshold of average_score below 60.
2. **Nairobi has the highest At Risk share (9.2%)**; check the county's learner count as well as its rate.
3. The strongest correlation with average_score is **english (r=0.827)**, followed by **science (r=0.815)** and **math (r=0.814)**; these are associations, not causal effects.
4. Average score differs by school type: Private averages 76.0 points and Public averages 70.5; stratified pivot tables examine whether the gap persists within attendance and study-hour groups.
5. The study-hours regression slope is 2.12 score points per additional weekly hour (R²=0.495); this is a descriptive fit and should not be used as a causal prediction.

## One-page Duka board report
![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)

## Board Summary (150 words)
Duka Electronics generated KES 71.8 million in revenue from 1,000 orders during the first 180 days of 2026. Nairobi was the strongest branch by revenue, while Laptop was the leading product category. In-store sales contributed the largest channel revenue; online represented 31.7% of total revenue. Monthly results provide a useful view of the sales run-rate, but the dataset does not include costs, margins, inventory, targets or customer-level repeat behaviour. The board should protect availability and service in the leading branch and ensure the leading product remains appropriately stocked. For the second half, management should run focused growth tests in lower-revenue branches and improve online conversion through measurable campaigns. Review revenue, order volume and gross margin together each month, because revenue alone does not show profitability. These results describe generated order data, not audited company performance, and should be validated against finance records before investment decisions. Management should review results monthly.

## Dashboard
See [`dashboard.md`](dashboard.md). The public Looker Studio URL and two genuine screenshots still need to be added after publishing from your Google account.

## Data notes
Both datasets are synthetic. The student data are cross-sectional and contain no dates. The Duka date generator spans 180 days from 1 January 2026 (through 29 June inclusive); the report states this coverage rather than claiming the full six calendar months. Revenue is quantity multiplied by unit price; costs and margins are not included.
