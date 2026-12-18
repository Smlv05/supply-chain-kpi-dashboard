# Supply Chain KPI Dashboard (Power BI)

A Power BI report that tracks service level and inventory for a simulated FMCG distribution network: 4 warehouses, 24 stores (in-store and online) and 25 products, January 2025 – November 2026.

> The dataset is simulated. I generated it to practise data cleaning, modelling and supply chain KPIs; it contains deliberate data-quality issues.

## What it shows
- **Service level:** OTIF, fill rate and on-time delivery by month, warehouse, channel and category
- **Lost sales:** value of ordered but undelivered quantity
- **Inventory:** stock over time, stock-out weeks and weeks below safety stock per warehouse

## How I built it
- **Power Query:** removed 35 duplicate order lines (20,196 → 20,161), unified two date formats after Power BI's automatic type detection failed on them, found 40 lines with a missing delivery date, and cleaned inconsistent product names
- **Data model:** star schema with two fact tables (`orders`, `inventory_weekly`) and dimension tables for products, stores, warehouses and dates
- **DAX:** measures for OTIF, fill rate, on-time %, lost sales and stock-outs (see `DAX_measures.txt`)

## Key findings
- **Fill rate is 98.5%, but OTIF is only 79.8%:** products are almost always delivered in full, so the main service problem is late delivery, not missing stock.
- **Gdansk is the weakest warehouse:** OTIF of 68.9% versus 89.2% in Warsaw, and 265 stock-out weeks, more than four times the next-worst warehouse (Warsaw, 62).
- **Service drops before holidays:** OTIF dips in April 2025, December 2025 and April 2026, the Easter and Christmas peaks.
- **Household products lose the most sales:** about 67,600 PLN of ordered but undelivered value.

## Screenshots
![Service level](screenshots/service_level.png)
![Inventory](screenshots/inventory.png)

## Files
- `data/` — source CSV files
- `supply_chain_kpi.pbix` — Power BI report
- `DAX_measures.txt` — all measures
