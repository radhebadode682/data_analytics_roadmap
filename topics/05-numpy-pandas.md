# 05 — NumPy and Pandas

## Goal
Use arrays and DataFrames for efficient data manipulation and analysis.

## NumPy
- Arrays, dimensions, shape, dtype, and vectorization.
- Indexing, slicing, boolean masks, and broadcasting.
- Aggregations such as sum, mean, min, max, and standard deviation.
- Random number generation for reproducible practice.

## Pandas
- Series and DataFrames.
- read_csv, read_excel, head, tail, info, describe, shape.
- Selecting columns and rows with loc and iloc.
- Filtering, sorting, renaming, and changing data types.
- Missing values: isna, notna, fillna, dropna.
- Duplicates: duplicated and drop_duplicates.
- Grouping with groupby and aggregations.
- Combining data with merge, join, and concat.
- Reshaping with pivot_table and melt.
- Dates with to_datetime and .dt accessors.

## Example
```python
import pandas as pd

df = pd.read_csv("orders.csv")
df["order_date"] = pd.to_datetime(df["order_date"], errors="coerce")
df["revenue"] = df["quantity"] * df["unit_price"]

monthly = (
    df.dropna(subset=["order_date"])
      .groupby(df["order_date"].dt.to_period("M"))["revenue"]
      .sum()
)
print(monthly)
```

## Practice
Load a dataset, inspect types, standardize dates, check missing values and duplicates, calculate revenue, and summarize by month and category.

## Deliverable
A notebook demonstrating at least ten transformations and explaining why each one was needed.

## Quality checks
Check row counts before and after joins, inspect coercion failures, validate totals, and document every decision to drop or impute data.
