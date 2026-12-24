# 06 — Data Cleaning and Exploratory Data Analysis

## Goal
Turn raw data into a trustworthy analysis-ready dataset and discover useful patterns.

## Cleaning checklist
1. Preserve an untouched raw copy.
2. Understand the business meaning and grain of each row.
3. Inspect shape, columns, types, and summary statistics.
4. Standardize column names, whitespace, spelling, and category labels.
5. Parse dates and numbers; record conversion failures.
6. Investigate missing values before choosing to remove or impute.
7. Detect exact duplicates and business-key duplicates.
8. Check impossible values, invalid ranges, and inconsistent units.
9. Validate relationships across tables and detect join multiplication.
10. Record each transformation and its reason.

## EDA questions
- What does one row represent?
- How do values vary over time, geography, and segment?
- Are there trends, seasonality, outliers, or unusual groups?
- Which variables move together?
- What limitations or biases affect the dataset?

## Example pandas checks
```python
import pandas as pd

df = pd.read_csv("raw_data.csv")
print(df.shape)
print(df.dtypes)
print(df.isna().sum())
print(df.duplicated().sum())
print(df.describe(include="all"))
```

## EDA sequence
Business context → data audit → univariate analysis → segment comparisons → time trends → relationships → findings → recommendations.

## Deliverable
A reproducible notebook with a cleaning log, before/after checks, visual exploration, findings, and limitations.

## Important
A dataset with zero blanks is not automatically clean. Check validity, consistency, uniqueness, accuracy, and whether missingness itself carries meaning.
