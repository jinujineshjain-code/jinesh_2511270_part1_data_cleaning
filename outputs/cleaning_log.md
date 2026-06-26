# Cleaning Log — Part 1: Business Data Cleaning, Validation & Excel Reporting
**Student:** Jinesh R Jain | **ID:** 2511270

---
## Issues Found
| # | Issue | Count |
|---|-------|-------|
| 1 | Mixed date formats (DD MMM YYYY / MM-DD-YYYY / DD-MM-YYYY / ISO) | 4 formats detected |
| 2 | Discount stored as text with % symbol (e.g. "70%") | 8 records |
| 3 | Exact duplicate rows | 20 |
| 4 | Conflicting order_id duplicates | 31 |
| 5 | Missing order_date | 0 |
| 6 | Missing ship_date | 0 |
| 7 | Ship date before order date | 22 |
| 8 | Missing region | 26 |
| 9 | Missing ship_mode | 22 |
| 10 | Inconsistent text casing & extra spaces in segment/category | Multiple |

---
## Cleaning Actions Performed
1. **Text standardisation**: `.strip().str.title()` + `re.sub` for multiple spaces across all text fields.
2. **Date parsing**: Multi-format parser tried 4+ formats (DD MMM YYYY, MM/DD/YYYY, DD-MM-YYYY, YYYY-MM-DD) before falling back to `dateutil.parser`.
3. **Discount cleaning**: Stripped `%` symbol; divided values > 1 by 100; clipped to [0, 0.5] for `cleaned_discount`.
4. **Deduplication**: Removed 20 exact duplicate rows (kept first occurrence).
5. **Missing region / ship_mode**: Filled with 'Unknown'.
6. **Missing discount** (where other sales fields valid): Set to 0.

---
## Business Rules Applied
| Rule | Action |
|------|--------|
| Missing region | Filled 'Unknown'; documented in quality report |
| Missing ship_mode | Filled 'Unknown'; documented in quality report |
| Missing discount (valid record) | Set to 0 |
| Discount above 50% | Flagged invalid; clipped in cleaned_discount |
| Ship date before order date | Flagged as 'Invalid' in data_quality_flag |
| Cancelled / Failed orders | Excluded from pivot summaries |
| Refunded / Returned orders | Separately summarised in pivot tab |

---
## Records Summary
| Category | Count |
|----------|-------|
| Raw records | 932 |
| After deduplication | 912 |
| Clean | 876 |
| Warning | 15 |
| Invalid | 21 |

---
## Assumptions
- Discount values above 1 are assumed to be percentages (e.g. 70 = 70%).
- Records with missing order_date/ship_date are flagged Invalid (not deleted — preserved for audit).
- 'Small Business' is a valid segment alongside Consumer, Corporate, Home Office.
- Completed, Shipped, Processing orders are used for sales analysis pivots.

---
## Limitations
- Multi-format date parsing may incorrectly interpret ambiguous dates (e.g. 06/08 = June 8 or Aug 6).
- calculated_sales uses cleaned_discount; original sales column retained for comparison.
