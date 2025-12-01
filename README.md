# Superstore Sales & Profit Performance Dashboard

**Project:** Power BI dashboard built on the Sample Superstore dataset.  
**Author:** Yasodha Lakshmi

## Overview
Analyzes sales, profit and customer behaviour across categories and regions.

## Files
- `Superstore.pbix` — Power BI report (if included)
- `Sample - Superstore.csv` — dataset
- `screenshots/` — dashboard screenshots
- `README.md` — this file

## Key Visuals
- KPI cards: Total Sales, Total Profit, Total Quantity, Total Orders
- Monthly Sales and Profit trends
- Sales by Category & Sub-Category (bar / treemap)
- Sales by Region (map)
- Top 10 Products table
- Segment-wise sales (donut)

## Data Model
Star schema: `FACT_SALES` linked to `DIM_CUSTOMER`, `DIM_PRODUCT`, and `DIM_DATE`.

## How to open
1. Download `Superstore.pbix` (if present).  
2. Open with Power BI Desktop (recommended version: [mention your version]).  
3. If dataset is included, load `Sample - Superstore.csv` into Power BI data view.

## Notes
If `Superstore.pbix` is not in this repo (file >100MB), download it from: [link or cloud location]

## License
MIT
