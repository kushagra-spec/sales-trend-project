# Sales Trend Analysis — InternCircle Project 03

Simulated e-commerce analysis: monthly revenue trend, category comparison and top-customer (Pareto) share.

![Dashboard](sales_overview.png)

**Data:** generated in the notebook with `numpy` seed 7 — 2,400 orders, 350 customers, 2025. No real customer data used.

## Files

- [sales_trend.ipynb](sales_trend.ipynb) — executed notebook with questions, date features, trend, categories, customers and recommendations.
- [sales_trend.html](sales_trend.html) — exported HTML report.
- [sales_overview.png](sales_overview.png) — 2×2 dashboard at 150 dpi.
- [business_brief.md](business_brief.md) — one-page brief a manager can read in two minutes.
- [suggestion_note.md](suggestion_note.md) — ready-to-paste submission text and improvement ideas.
- [Live demo](https://raw.githack.com/kushagra-spec/sales-trend-project/main/sales_trend.html) — rendered notebook preview.

## Headline numbers

1. Best month: October $303,824 (+39.0% MoM); worst: January $209,367; November -25.2%, December +28.7%.
2. Fashion $904,145 (30.8%) and Electronics $897,119 (30.6%) lead; Electronics has the highest average order ($1,272.51).
3. Top 10% of customers (35 of 350) bring 19.1% of revenue, not 80%; they spend about 1.9× the average.
