# FMCG Supply Chain & S&OP Demand Planning Analysis

Built a robust, data-driven demand planning framework to support S&OP decision-making, understand market dynamics by SKU, country, and channel, and build executive dashboards for supply chain leaders.

**Tools being used:** Excel, Power BI, SQL Server

## Analysis Process
* Cleaned and prepared the data using Excel (`XLOOKUP`/`VLOOKUP`) and Power Query.
* Performed exploratory data analysis (EDA) on sales trends, top SKUs, and country performance.
* Conducted **ABC and XYZ analysis** to assess product revenue contribution and demand variability.
* Used correlation analysis to examine relationships between price, promotions, and sales volume.
* Built an interactive Power BI S&OP dashboard to visualize key business metrics.

## Key Findings
* **Seasonality:** July recorded the highest monthly sales, while February was the lowest; Week 1 had the highest weekly sales.
* **Top Product:** `SKU 0018` recorded the highest overall sales/revenue.
* **ABC Analysis:** A-class SKUs were concentrated in **Beverages, Dairy, Home Care, Personal Care, and Snacks**.
* **Demand Variability:** Demand showed substantial variation across the periods analyzed.
* **Correlation:** Price had a very weak negative relationship with units sold ($r = -0.0785$), while promotions had a weak positive relationship ($r = 0.2985$).

## Insights & Recommendations
* **Prepare for Seasonal Peaks:** Align inventory and supply plans ahead of peak demand periods such as July.
* **Protect Top Revenue Drivers:** Closely monitor high-contribution A-class SKUs and top performers like `SKU 0018` to prevent stockouts.
* **Segment Inventory Policies:** Use ABC-XYZ demand variability insights to tailor safety stock and SKU prioritization.
* **Optimize Promotional Campaigns:** Monitor promotional periods and compare sales performance to better understand their true impact on demand.
