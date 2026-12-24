# 04 — Python for Data Analytics

## Goal
Write readable Python code to automate analysis and work with datasets.

## Core concepts
- Variables, data types, operators, and type conversion.
- Strings, lists, tuples, sets, and dictionaries.
- Conditions, loops, and comprehensions.
- Functions, parameters, return values, and scope.
- Exceptions and basic debugging.
- Reading and writing CSV and JSON files.
- Modules, packages, virtual environments, and notebooks.

## Analyst-focused libraries
Start with pandas and NumPy, then learn Matplotlib and Seaborn for charts. Use pathlib for file paths and the standard library where practical.

## Example
```python
from pathlib import Path
import csv

path = Path("orders.csv")
with path.open(newline="", encoding="utf-8") as file:
    rows = list(csv.DictReader(file))

print(f"Rows loaded: {len(rows)}")
```

## Practice
- Read a CSV and inspect its headers.
- Write a function that validates required columns.
- Count orders by status using a dictionary.
- Handle a missing or incorrectly formatted input file.
- Create a reusable script that produces a summary report.

## Deliverable
A Jupyter Notebook or Python script with clear comments, reproducible steps, and a short explanation of findings.

## Good habits
Use meaningful names, small functions, consistent formatting, and version control. Keep raw data unchanged and store outputs separately.
