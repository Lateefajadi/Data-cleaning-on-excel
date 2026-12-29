# Data cleaning in Excel

Cleaning a messy sales file of 40 orders in Excel, documenting every change so the result can be checked.

## The problem
The raw file had mixed date formats, prices stored as text, a duplicate order, inconsistent capitalization, blank fields, and a negative amount.

## What I did
- Removed the duplicate order ORD-1004
- Standardized all dates, reading ambiguous dates as day-first
- Converted prices from text to numbers
- Standardized capitalization for names, regions, categories, and statuses
- Changed ORD-1012's amount from -65,000 to 65,000, treating the negative sign as an error (to be confirmed)

The full list of 13 changes, with the reason for each, is on the Cleaning_Log tab of `sales_clean_final.xlsx`.

## Files
- `rough_sales.csv`: original data, unchanged
- `sales_clean_final.xlsx`: cleaned data (CLEANED tab) and cleaning log (Cleaning_Log tab)

## Revenue rule
Completed orders count as revenue. Refunded and Cancelled orders are excluded. Pending orders are reported separately.

## Note
This is synthetic practice data.
