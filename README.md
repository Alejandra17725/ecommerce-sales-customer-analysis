# E-Commerce Sales, Cancellations & Customer Analysis

Analysis of 541,909 retail transaction records using SQL, SQLite, Python, pandas, and Matplotlib.

## Objective

Evaluate monthly sales performance, identify leading products, assess recorded cancellations, and compare first-observed and subsequent customer orders.

## Key Findings

- November 2011 recorded the highest monthly net merchandise-candidate sales among complete months: GBP 1.43 million.
- REGENCY CAKESTAND 3 TIER ranked first by net merchandise-candidate sales, generating GBP 164,762.19 across the full observation period.
- Subsequent orders accounted for 79.16% of positive merchandise sales from identified customers.
- Among 3,368 identified buyers with a complete 90-day observation window, 47.30% placed another qualifying order within 90 days.

## Technical Approach

- Profiled missing values, repeated rows, unusual stock codes, and non-positive prices.
- Used SQL joins and CASE expressions to separate merchandise candidates from delivery charges, fees, vouchers, and adjustments.
- Applied CTEs and window functions, including LAG, ROW_NUMBER, and DENSE_RANK.
- Compared first-observed and subsequent qualifying orders.
- Calculated repeat purchasing within a consistent 90-day observation window.
- Validated all 13 monthly sales totals independently with pandas; SQL and Python results agreed within GBP 0.01.
- Evaluated the sensitivity of results to removing exact repeated rows.

## Monthly Sales

![Monthly net merchandise-candidate sales](ecommerce_results-2/monthly_net_sales.png)

December 2011 is excluded from the trend chart and month-over-month comparisons because the dataset ends on December 9.

## Repository Contents

- Analysis notebook (.ipynb): data preparation, SQL queries, visualizations, and findings.
- ecommerce_results-2/: exported CSV summaries, validation results, classification rules, and chart.

## How to Run

1. Download the Online Retail dataset from the source below.
2. Open the analysis notebook in Google Colab.
3. Run the cells in order and upload the original dataset ZIP when prompted.
4. Run the final export cell to download the results.

## Data Source

Chen, D. (2015). Online Retail. UCI Machine Learning Repository.

https://doi.org/10.24432/C5BW33

License: Creative Commons Attribution 4.0 International.

The dataset covers December 1, 2010 through December 9, 2011. Monetary amounts are expressed in GBP.

## Assumptions and Limitations

- Merchandise classification is an analytical rule set, not an official product master.
- Net merchandise-candidate sales equal qualifying positive sales plus signed cancellations; this is not a measure of profit.
- Recorded cancellations do not establish that a physical return occurred.
- Exact repeated rows are retained in the main analysis because a unique transaction-line identifier is unavailable. A separate sensitivity analysis shows the effect of removing them.
- CustomerID is missing in 24.93% of source rows. Customer-level analysis excludes those records.
- First-observed orders do not necessarily represent newly acquired customers.
- Customer order values use positive qualifying merchandise lines and exclude cancellations.
- Findings are descriptive and do not establish causal relationships.
