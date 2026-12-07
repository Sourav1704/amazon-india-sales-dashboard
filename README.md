# Amazon India — Executive Sales & Profit Dashboard (Jan 2024 – Aug 2026)

An end-to-end executive analytics dashboard built in **Google Sheets** to track revenue, profitability, product mix, order health, payment adoption, fulfillment performance, and state-wise distribution across **10,000 orders** in India.

## Executive KPIs
* **Total Sales:** ₹15,57,89,893.89 (₹15.58 Cr)
* **Total Profit:** ₹3,31,67,008.49 (₹3.32 Cr)
* **Total Orders:** 10,000
* **Total Units Sold:** 24,926
* **Average Order Value (AOV):** ₹15,578.99
* **Overall Profit Margin:** 21.29%

## Dashboard Preview

### Revenue Trajectory, Categories & Top Products
![Dashboard Overview Top](dashboard-top.png)<img width="3348" height="1835" alt="3FF2EB31-A5D6-4D3D-AA06-87250747EB53_1_201_a" src="https://github.com/user-attachments/assets/d856c635-d46f-4166-a092-93bf27aa7d5b" />


### Order Health, Payments, Fulfillment & Geography
![Dashboard Overview Bottom](dashboard-bottom.png)<img width="3360" height="1835" alt="AE2DFC75-DE14-4CC0-9016-62C4462432EA_1_201_a" src="https://github.com/user-attachments/assets/005c6e68-87d2-44cb-9262-9211744a70f4" />


## Workbook Structure
* **`Raw_Data`**: Cleaned transactional dataset (10,000 records) enriched with a standardized `Year_Month` helper field for time-series aggregation.
* **`Summary_Tables`**: Dynamic pivot tables and KPI summary formulas powering all dashboard metrics without manual hardcoding.
* **`Dashboard`**: Executive presentation layer featuring a 6-card KPI scorecard and 8 interactive visualizations.

## Key Business Insights
* **Category Dominance:** *Electronics & Mobiles* generates the highest revenue and profit contribution, anchored by top-selling SKUs such as *Laptop Backpack*, *Power Bank 20000mAh*, and *5G Smartphone*.
* **Order Fulfillment Health:** **90.15%** of orders are successfully delivered, while cancellations (**5.00%**) and returns (**4.85%**) are concentrated in *Electronics & Mobiles* and *Apparel & Fashion*.
* **Channel & Payment Mix:** *UPI* leads customer payment preference by a wide margin, and *Amazon (FBA)* handles the majority of order volume and profit.

## Files Included
* [`Amazon-India-Dashboard.pdf`](Amazon-India-Dashboard.pdf) — Print-ready executive PDF export of the dashboard.
* [`Amazon-India-Dashboard.xlsx`](Amazon-India-Dashboard.xlsx) — Full workbook with raw data, pivot summaries, formulas, and charts.
