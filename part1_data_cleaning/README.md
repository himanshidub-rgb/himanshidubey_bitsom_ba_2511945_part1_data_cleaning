Business Data Cleaning and Excel Reporting
Problem Summary
For this assignment, I cleaned and validated messy retail sales data to create an analysis-ready dataset and business summary reports.

Dataset Description
Source: Provided Google Drive link
Raw File: data/raw_orders.xlsx
Cleaned File: data/cleaned_orders.xlsx
Contents: Order details, customer segments, shipping, and financial metrics

Tools Used
Microsoft Excel (Formulas, Pivot Tables)
Terminal on my MacBook Air (for directory setup)
Markdown

Cleaning Steps Performed
Fixed text formatting using TRIM, PROPER, and SUBSTITUTE.

Standardized dates and calculated shipping delays.

Identified duplicates and applied business rules for missing data.

Added calculated columns for sales, profit, and margins.

Business Rules Applied
Missing regions and ship modes were marked as "Unknown". Cancelled and failed orders were excluded from final sales summaries. Invalid discounts and impossible shipping dates were flagged instead of deleted.

Summary of Data Quality Issues Found
The main issues I found and flagged were inconsistent text entries, impossible shipping dates (shipping before ordering), negative discounts, and conflicting duplicate order IDs. Full details are in the quality report.

Summary of Final Pivot Reports
My pivot summaries include sales and profit broken down by region and category, order counts by ship mode, profit margins by segment, and a monthly sales trend analysis.

Key Business Insights
The data shows distinct peak periods for sales, Standard Class shipping is responsible for the most delays, and certain customer segments are highly profitable despite having lower sales volume.

Assumptions and Limitations
I assumed profit margin is simply Profit divided by Sales. A major limitation is that I could not resolve conflicting duplicate order IDs without access to the original backend database, so I flagged them for review rather than deleting them.

Screenshots Included
screenshots/raw_data_preview.png: Raw dataset
screenshots/cleaned_data_preview.png: Cleaned dataset
screenshots/pivot_summary_1.png: Sales and profit pivot
screenshots/pivot_summary_2.png: Monthly trend pivot