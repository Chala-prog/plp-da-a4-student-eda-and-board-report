# Duka Electronics · H1 2026 dashboard


**Public Looker Studio link:** https://lookerstudio.google.com/reporting/0ba309f5-233e-4486-8cc6-c673a66defdd (Share → Manage access → *Anyone with the link* → Viewer)

## Build steps (about 20 minutes)
1. **Load the data.** Upload `looker_data/duka_sales_for_looker.csv` to Google Sheets (File → Import), or use Looker Studio's *File Upload* connector. It has 1,000 rows with `order_date`, `month`, `quarter`, `branch`, `product`, `channel`, `quantity`, `unit_price`, `revenue` and `price_band`.
2. **Create the report.** At lookerstudio.google.com choose Create → Report → add your sheet as the data source. Set `order_date` to *Date (YYYYMMDD)* and `revenue` to *Number → Currency (KES)*.
3. **Add a calculated field** `avg_order_value` = `SUM(revenue) / COUNT(order_id)`.
4. **Scorecards (top row):** `SUM(revenue)`, `COUNT(order_id)` (orders) and `avg_order_value`. Use large numbers and short labels.
5. **Trend:** a time series (or column chart) of `SUM(revenue)` by `month`, with a title that states the insight, for example "Q2 was flat on Q1: April peaked".
6. **Breakdowns:** three bar charts of `SUM(revenue)` by `branch`, by `product` and by `channel`, each sorted descending. Highlight one bar colour (blue) and keep the rest grey.
7. **Filter controls:** drop-down lists for `branch`, `channel` and `product`, and a date range control on `order_date`.
8. **Share:** Share → Manage access → *Anyone with the link* → Viewer; copy the link.
9. **Screenshots:** with the dashboard showing, take one full-page screenshot and one with a filter applied (for example Branch = Mombasa). Save them as `screenshots/looker_1_overview.png` and `screenshots/looker_2_filtered.png`.

## Screenshots (Looker Studio)
<img width="671" height="292" alt="screenshots_looker_1_overview" src="https://github.com/user-attachments/assets/abf1a770-9415-45f7-b6c1-6ed95635c286" />

<img width="675" height="289" alt="screenshots_looker_2_filtered" src="https://github.com/user-attachments/assets/23bda0bf-97e5-4372-8555-f8307274d6b3" />


## Numbers to check your build against
Total revenue KES 71,792,500; 1,000 orders; average order value KES 71,793. Filtered to Mombasa and Q2: KES 5,980,600 from 88 orders.
## Lab 4.7 requirements checklist
| Lab 4.7 requirement | How the Looker Studio dashboard meets it |
|---|---|
| At least three KPI scorecards | Total revenue, number of orders, average order value |
| A monthly trend | Time series of revenue by month, January to June 2026 |
| Two breakdowns | Revenue by branch and revenue by product (a channel breakdown is also included) |
| A date-range control | Date range control on `order_date` |
| One drop-down control | Drop-down filters for branch, channel and product |
| Sharing | Shared as "Anyone with the link can view" (link at the top of this file) |
| Same story as the one-page report | Big Idea: H1 sales held at KES 71.8M, but growth stalled in Q2 and the business leans on laptops, tablets and Nairobi; H2 should protect the core, fix Nakuru and Mombasa, and test phone orders |
