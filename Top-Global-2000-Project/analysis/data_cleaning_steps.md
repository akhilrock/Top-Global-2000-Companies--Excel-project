# Data Cleaning Steps (Top 2000 Companies)

1. Parse currency strings and convert to numeric (billions USD).
2. Handle missing values: used IFERROR/IFNA analogues in Excel; flagged blanks.
3. Standardized column headers and trimmed whitespace.
4. Added derived columns: MarketShare_%, Asset_to_Sales_Ratio, Profit_Margin_%.
