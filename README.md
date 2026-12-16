# Retail Profitability Analysis - Task 01: Clean Transaction Records

Data Analyst Internship task for SWYNEX Technologies. The goal is to clean a synthetic retail dataset (`retail-sales-raw.csv`), isolate invalid entries, calculate net revenue for non-returned orders, and verify row counts.

## Files in this Repository
- `retail-sales-raw.csv` - Original input dataset (525 rows, 8 columns)
- `retail-sales-clean.csv` - Cleaned dataset ready for analysis (483 rows)
- `quarantined-records.csv` - Rows removed due to invalid dates or missing prices (17 rows)
- `quality-log.txt` - Row reconciliation and summary metrics
- `validation-results.csv` - Test results for normal, empty, and constraint violation cases
- `SWYNEX_Task01_Data_Cleaning.ipynb` - Python notebook used for cleaning and validation

## Tools Used
- Python 3 (Google Colab)
- Pandas & NumPy

## Cleaning Steps & Assumptions
1. **Preserving Raw Data:** Loaded `retail-sales-raw.csv` without modifying the original file. Kept `order_id` as a string so formatting stays intact.
2. **Deduplication:** Removed 25 exact duplicate rows while keeping the first occurrence. Verified that no duplicate `order_id` values remained afterward (500 rows).
3. **Text Cleanup:** Stripped extra trailing spaces and standardized capitalization for `category` and `region` (e.g., `"home "` and `"office "` changed to `"Home"` and `"Office"`).
4. **Quarantining Bad Records:** Checked `date` against strict `YYYY-MM-DD` format and checked `unit_price` for missing or non-positive values. Instead of guessing missing prices or dates, moved 17 defective rows into `quarantined-records.csv` with the specific issue noted.
5. **Revenue Calculation:** Calculated `net_revenue = quantity * unit_price` only for valid orders where `returned == 0`. Returned orders (`returned == 1`) were kept in the clean dataset with `net_revenue` set to `0.0`.

## Reconciliation Summary
- **Raw input rows:** 525
- **Exact duplicates removed:** 25
- **Quarantined rows:** 17 (10 invalid dates, 8 missing unit prices; 1 row had both issues)
- **Clean rows accepted:** 483 (444 non-returned, 39 returned)
- **Check:** `483 + 25 + 17 = 525` (100% accounted for)
- **Total Net Revenue:** $699,180.00

## Limitations
- The dataset is synthetic practice data, so revenue and return numbers do not reflect actual store performance.
- Missing `unit_price` rows were quarantined rather than filled with category averages because prices vary widely within each category ($80 to $900).
