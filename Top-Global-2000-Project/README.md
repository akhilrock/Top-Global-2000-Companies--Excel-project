# Top Global 2000 Companies — Financial Analysis (2024)

## Overview
This project analyzes financial data for the top 2000 global companies in 2024. It contains sales, profit, assets, and market value among other fields, and supports analysis such as profitability, market share, and company segmentation.

## Dataset
- Source file: `data/Top 2000 Companies Financial Data 2024.csv`
- Rows: 2001 | Columns: 7

## Data Cleaning & Preprocessing
- Converted currency strings like `$123.4B` into numeric values representing **billions USD**.
- Created `Top2000_Companies_Processed.xlsx` with cleaned numeric columns appended as `(... (Billions USD))`.
- Identified missing or inconsistent values; see `analysis/` for details.

## Analysis & Calculations
- Market share calculated using Market Value (in billions USD) and reported as `MarketShare_%`.
- Asset-to-sales ratio computed and categorized into High/Medium/Low ranges.
- Profit margin (%) computed where Sales & Profit are available.
- Top 10 profitable companies exported to `data/Top2000_Companies_Processed.xlsx` sheet `Top10_By_Profit` (if Profit data present).

## Dashboard & Visualization
The provided dashboard (`dashboard/company_Dashboard.xlsx`) can be used to create:
- Bar charts comparing Sales, Profit, Assets for top companies.
- Pie charts for country distribution.
- Line charts for aggregated market value trends by country.
- Slicers and dropdowns for interactive filtering.

## Author
**Thakur Akhil Singh**
