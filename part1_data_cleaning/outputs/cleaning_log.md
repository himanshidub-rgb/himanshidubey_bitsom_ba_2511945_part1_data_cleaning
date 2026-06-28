# Data Cleaning Log

## 1. Issues Found
- Text Formatting: Inconsistent casing and extra spaces found in region, category, and order status (e.g., "COMPLETED", "completed", "  Furniture ").
- Dates: Many date fields were stored as unparseable text instead of standard date formats. 
- Duplicates: Found 20 exact duplicate rows and 44 records with conflicting order IDs.
- Missing Values: 26 missing regions, 22 missing ship modes, and 18 missing discounts.
- Calculations: Discovered negative discounts and missing dates causing calculation errors.

## 2. Cleaning Actions Performed
- Applied TRIM, PROPER, and UPPER to standardize text fields across all categorical columns.
- Converted order_date and ship_date to standard date formats using Text-to-Columns.
- Created calculated columns for shipping_delay_days, calculated_sales, calculated_profit, profit_margin, order_month, and order_year.
- Removed 20 exact duplicate rows using the Remove Duplicates tool.

## 3. Business Rules Applied
- Missing Region/Ship Mode: Filled blank cells with "Unknown".
- Missing Discount: Set to 0.
- Invalid Discount: Flagged negative discounts as "Invalid" and treated as 0 for calculations.
- Order Status: Filtered out Cancelled and Failed payments from final completed sales summaries.
- Ship Dates: Flagged records where ship_date was earlier than order_date.

## 4. Assumptions & Limitations
- Assumptions: Assumed that missing discounts on otherwise valid orders were intended to be zero.
- Limitations: Conflicting duplicate order_id records (44 rows) could not be verified against an external system, so they were flagged with a "Warning" rather than deleted.