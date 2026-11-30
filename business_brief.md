# Business Brief — 2025 Sales Trend & Best Customers

**Question:** Which months and categories earn most? Who are our best customers? What should we do next?

**Data note:** Simulated order table generated in the notebook (numpy seed 7): **2,400 orders, 350 customers, 1 Jan–31 Dec 2025, $2,933,564 revenue**. No missing values or duplicate rows. All amounts are USD. This is practice data, not real customer data.

## What the numbers say

| Finding | Number |
| --- | --- |
| Best month | October — $303,824 (+39.0% vs September) |
| Worst month | January — $209,367 |
| Volatility | November -25.2%, then December +28.7%; Q4 = 28.1% of annual revenue |
| Top categories | Fashion $904,145 (30.8%), Electronics $897,119 (30.6%) |
| Highest average order | Electronics — $1,272.51 |
| Top 10% of customers | 35 of 350 bring **19.1%** of revenue; top 20% bring 33.8% |
| Top-customer spend | $15,982 vs $8,382 average (about 1.9×) |

## Three recommendations

1. **Protect the top 35 customers with a loyalty offer and a named contact.** They generate 19.1% of revenue (~$560k) and spend about 1.9× the average buyer. Losing a few of them hurts more than losing many occasional buyers.
2. **Bundle Electronics to lift basket value.** It already has the highest average order ($1,272.51) and almost leads total revenue ($897,119 vs Fashion's $904,145). Pair it with Home or Books and retarget its 705 buyers with accessories.
3. **Plan for the Q4 swing.** October (+39.0%) and December (+28.7%) peak while November falls 25.2%; Q4 supplies 28.1% of the year. Stock and staff the peaks, and run a November campaign to smooth the dip.

**Caveat:** Findings describe this simulated dataset only. The 80/20 pattern does **not** hold here — the top 10% bring 19.1%, not 80% — so the loyalty action is about protecting above-average buyers, not a tiny elite.

**Charts and method:** [Notebook](sales_trend.ipynb) · [Live demo](https://raw.githack.com/kushagra-spec/sales-trend-project/main/sales_trend.html) · [2×2 dashboard](sales_overview.png)
