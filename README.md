# Canada-B2B-Revenue-Pipeline-Analytics
Multi-table SQL data modeling and interactive executive reporting in Databricks AI/BI

## Architecture & Data Model
- **Source:** Simulated Canada Sales and Opportunities Data (Databricks Marketplace; synthetic data for demos).
- **Tables:** `customers`, `orders`, and `opportunities` linked by `customerid`.
- **SQL Layer:** Curated CTEs/views standardizing province names, order totals, and opportunity phases before dashboarding.

## Key Views & Metrics
- **Revenue & Orders:** Total revenue, order count, AOV, and YoY growth by province and rep.
- **Customer Coverage:** Active buyers per region and top-performing accounts.
- **Sales Rep Coverage:** Top performers per region and top-performing accounts.


## AI/BI Setup Notes
- Add clear column descriptions and business glossary notes so Genie/self-service users don't mix `orders.amount` with `opportunities.amount`.

[SQL_Notebook.html](https://github.com/user-attachments/files/36989673/SQL_Notebook.html)

[Canadian Sales Insights 2021–2024.pdf](https://github.com/user-attachments/files/36989779/Canadian.Sales.Insights.2021.2024.pdf)

