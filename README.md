# Manufacturing Quality & Defect Root-Cause Tracker

An interactive Power BI report analyzing First Pass Yield (FPY %), defect rates, supplier and shift performance, and 80/20 Pareto scrap costs in INR.

## Dashboard Preview
![Dashboard Preview](dashboard_preview.png)

## Data Model & Power Query
- **Star Schema:** Connected `suppliers` and `defect_codes` (dimension tables) to `production_logs` (fact table) using one-to-many (`1:*`) relationships.
- **Power Query Cleaning:** Replaced blank `defect_code` entries on zero-defect batches with `NONE` and enforced proper date, text, and whole-number data types.

## Key DAX Measures
- `First Pass Yield %`: `DIVIDE([Total Units Produced] - [Total Defective Units], [Total Units Produced], 0)`
- `Defect Rate %`: `DIVIDE([Total Defective Units], [Total Units Produced], 0)`
- `Total Scrap Cost INR`: `SUM(production_logs[scrap_cost_inr])` (formatted in `₹`)
- `Cumulative Scrap Cost INR` & `Scrap Pareto %`: Running cost and cumulative share across defect types to pinpoint 80/20 scrap drivers.

## Key Takeaways
- Identifies high-scrap defect types, line/shift bottlenecks, and supplier defect patterns so quality and operations teams can target root causes first.