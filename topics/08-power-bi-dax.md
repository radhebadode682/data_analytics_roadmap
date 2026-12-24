# 08 — Power BI and DAX

## Goal
Build reliable interactive reports using a well-designed data model and meaningful measures.

## Power BI workflow
1. Connect to files or databases.
2. Use Power Query to inspect and transform data.
3. Set correct data types and data categories.
4. Build a star schema with fact and dimension tables.
5. Create one-to-many relationships with appropriate filter direction.
6. Add explicit DAX measures.
7. Design report pages, slicers, drill-through, and tooltips.
8. Validate totals against source data and publish appropriately.

## DAX concepts
- Measures versus calculated columns.
- Row context and filter context.
- CALCULATE, FILTER, ALL, REMOVEFILTERS.
- SUM, AVERAGE, COUNTROWS, DISTINCTCOUNT.
- DIVIDE, IF, SWITCH, SELECTEDVALUE.
- Time intelligence after creating and marking a proper date table.

## Example measures
```dax
Total Revenue = SUM(Sales[Revenue])

Total Orders = DISTINCTCOUNT(Sales[OrderID])

Average Order Value =
DIVIDE([Total Revenue], [Total Orders], 0)

Previous Year Revenue =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR('Date'[Date])
)

YoY Revenue Change % =
DIVIDE(
    [Total Revenue] - [Previous Year Revenue],
    [Previous Year Revenue]
)
```
Ensure the Date table has a continuous date range and a valid relationship to the fact table. Time-intelligence results depend on model design and date coverage.

## Dashboard checklist
- A clear title and business purpose.
- A small set of relevant KPI cards.
- Trend and category comparisons.
- Useful slicers, not excessive filters.
- Consistent labels, units, and number formats.
- Accessible contrast and readable layouts.

## Deliverable
A Power BI report with a documented model, DAX measures, business questions, and validated insights.
