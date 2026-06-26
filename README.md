# Part 1: Business Data Cleaning, Validation & Excel Reporting

**Student:** Jinesh R Jain | **ID:** 2511270 | **Module:** 6

---

## Problem Summary
As a business analyst for a retail company, the task is to clean and validate raw order-level sales data exported from multiple internal systems, and produce analysis-ready reports for business review.

## Dataset Description
- **File:** raw_orders.xlsx
- **Rows:** 932 | **Columns:** 21
- **Key columns:** order_id, customer_name, segment, region, category, sub_category, ship_mode, payment_status, order_status, order_date, ship_date, quantity, unit_price, cost, discount, sales, profit

## Tools Used
Python (pandas, openpyxl, matplotlib), Excel, Claude AI

## Cleaning Steps Performed
1. Text standardisation — stripped whitespace, normalised casing
2. Multi-format date parsing — handled 4 date formats
3. Discount cleaning — converted %-strings to decimals, clipped invalid values
4. Deduplication — removed 20 exact duplicates
5. Missing value handling — filled region/ship_mode with 'Unknown'
6. Created calculated columns: cleaned_discount, calculated_sales, calculated_profit, profit_margin, shipping_delay_days, order_month, order_year, data_quality_flag

## Business Rules Applied
- Missing region/ship_mode → 'Unknown'
- Discount > 50% → flagged invalid; clipped in cleaned_discount
- Ship date before order date → flagged Invalid
- Cancelled/Failed orders excluded from pivot summaries

## Data Quality Summary
| Metric | Count |
|--------|-------|
| Raw records | 932 |
| After cleaning | 912 |
| Clean records | 876 |
| Warning records | 15 |
| Invalid records | 21 |
| Exact duplicates removed | 20 |
| Missing order_date | 0 |
| Ship date before order date | 22 |

## Pivot Reports Summary
1. **Sales by Region** — Total sales and profit across 5 regions, sorted descending
2. **Category Breakdown** — Sales and profit by category and sub-category
3. **Ship Mode Orders** — Order count per shipping mode
4. **Profit Margin by Segment** — Consumer, Corporate, Home Office, Small Business
5. **Returns & Cancellations** — By region and order status
6. **Monthly Sales Trend** — Month-by-month sales progression

## Key Business Insights
- Regions with highest sales can guide inventory and staffing decisions.
- High invalid record count (missing dates) suggests the data export process needs improvement.
- Discount standardisation reveals several orders had incorrectly formatted discount entries.

## Assumptions
- Discount values > 1 are interpreted as percentages (70 = 70%).
- Invalid records (missing dates) are retained in cleaned file for audit but excluded from pivots.
- 'Small Business' is treated as a valid segment.

## Limitations
- Ambiguous dates (e.g. 06/08) may be parsed as June 8 or August 6.
- calculated_sales may differ from original sales due to cleaned discount applied.

## Screenshots
- `screenshots/raw_data_preview.png` — Raw dataset before cleaning
- `screenshots/cleaned_data_preview.png` — Cleaned dataset with calculated columns
- `screenshots/pivot_summary_1.png` — Sales by Region pivot
- `screenshots/pivot_summary_2.png` — Monthly Sales Trend pivot
