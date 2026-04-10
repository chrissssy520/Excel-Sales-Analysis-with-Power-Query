# Excel Sales Analysis with Power Query

Project covering the full data workflow — from raw messy data 
to a clean interactive dashboard using Power Query and Excel Pivot Tables.

## Overview
Working with a 20-row retail sales dataset containing common real-world 
data quality issues such as inconsistent formatting, null values, duplicate 
entries, and outliers.

## Workflow
1. **Data Cleaning** — Power Query
   - Standardized date formats and customer names
   - Replaced null dimensions with "For Review" placeholder
   - Excluded unverified outlier (Order 1020) with documented reasoning
   - Trimmed and normalized text columns

2. **Analysis** — Pivot Tables
   - Revenue by product, category, and region
   - Month-over-month performance
   - Customer segment breakdown (New vs Returning)
   - Average order value by segment
   - Sales rep performance

3. **Dashboard** — Excel
   - KPI cards: Total Revenue, Total Orders, AOV
   - Interactive slicers by category and region
   - Visualizations with insight summaries

## Key Findings
- Visayas leads revenue at 44% of grand total
- Returning customers generate 69% of revenue with a higher AOV
- February was the strongest month; March saw a -34.70% dip
- J. Reyes is the top sales rep at 38% of total revenue

## Tools
- Microsoft Excel
- Power Query
