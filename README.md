# Customer Segmentation using the RFM Model

## Objective
Segment customers using Recency, Frequency and Monetary value to support targeted marketing and retention decisions.

## Dataset
The Excel and CSV files contain synthetic sample transactions for 30 customers across more than six months. They are not actual Amazon, Flipkart or BigBasket customer records.

## Metrics
- Recency: days since latest purchase (lower is better).
- Frequency: distinct invoice count.
- Monetary: total spend.
- Each metric is scored 1–5; 5 is strongest. RFM Score = R + F + M (3–15).
- Illustrative bands: 13–15 Loyal; 10–12 Active; 7–9 At Risk; 3–6 Lost.

## Power BI steps
1. Home → Get data → Excel workbook → select `data/rfm_customer_transactions.xlsx`.
2. Load the `Transactions` sheet.
3. Modeling → New table; paste the RFM table expression from `powerbi/RFM_DAX_Measures.dax`.
4. Add each calculated column and measure separately from the same DAX file.
5. Build visuals using `docs/dashboard_build_guide.md`.
6. Save your actual report as `powerbi/Customer_Segmentation_RFM.pbix`.

The ZIP includes sample data, DAX and documentation, but not a completed PBIX. You must build and save the report in Power BI Desktop.
