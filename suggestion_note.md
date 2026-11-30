# Suggestion note

## Ready-to-paste submission text

I analysed a simulated e-commerce order table (2,400 orders, 350 customers, 2025) to answer three business questions: which months and categories earn most, who the best customers are, and what to do next. I created month, quarter and weekday features from the order date, calculated monthly revenue and month-over-month growth, compared categories with groupby and a month-by-category pivot table, and tested the 80/20 idea by computing the revenue share of the top 10% of customers. October was the best month at $303,824 (+39.0% month over month), Fashion and Electronics each brought about 31% of revenue, and the top 35 customers brought 19.1% of revenue, not 80%. I recommended a loyalty offer for those top customers, an Electronics bundle to lift basket value, and a November campaign to smooth the Q4 swing. The notebook runs top to bottom without errors and the one-page business brief is linked here.

## What is already strong

- The business question and the simulated-data assumption are written before any analysis.
- Data checks (shape, types, missing values, duplicates, date range) come before calculations.
- Monthly growth uses `pct_change()` and the best and worst months are marked on the chart.
- Categories use both `groupby` and `pivot_table`, and the top-customer share includes counts (35 of 350).
- Every recommendation cites specific numbers and the 80/20 result is reported honestly rather than forced.

## Suggestions to strengthen it further

1. **Add a repeat-purchase view.** Group orders per customer and compare revenue from repeat buyers vs one-time buyers; for churn analysis this is the closest proxy available in an order table.
2. **Break the Q4 spike down by category using the pivot table.** Show which categories drove October and December so the inventory advice names products, not just months.
3. **Add a simple forecast or baseline.** Compare 2025 months with an overall monthly average (~$244k) so "best" and "worst" are relative to a reference, not just to each other.
4. **Test customer concentration with a 20/40/60 split.** Top 10% = 19.1% and top 20% = 33.8%; showing several cut-offs makes the diffuse-revenue conclusion more convincing.
5. **Keep the simulated-data caveat visible.** State it in the brief and in the submission text, and never present these numbers as real company performance.

## Demo

Rendered notebook: https://raw.githack.com/kushagra-spec/sales-trend-project/main/sales_trend.html

Dashboard image: https://raw.githubusercontent.com/kushagra-spec/sales-trend-project/main/sales_overview.png
