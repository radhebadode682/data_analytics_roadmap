# 02 — SQL for Data Analytics

## Goal
Retrieve and summarize data from relational databases accurately.

## Learn in order
1. SELECT, DISTINCT, aliases, WHERE, ORDER BY, LIMIT.
2. AND, OR, NOT, IN, BETWEEN, LIKE, IS NULL.
3. Aggregates: COUNT, SUM, AVG, MIN, MAX.
4. GROUP BY and HAVING.
5. Joins: INNER, LEFT, RIGHT, FULL (where supported), CROSS.
6. CASE expressions, NULL handling, COALESCE, string/date functions.
7. Subqueries and Common Table Expressions (CTEs).
8. Window functions: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, running totals.
9. Basic data modelling, primary/foreign keys, and indexes.

## Example schema
- customers(customer_id, customer_name, city)
- orders(order_id, customer_id, order_date, status, total_amount)
- order_items(order_id, product_id, quantity, unit_price)

## Example query
```sql
SELECT
    DATE_TRUNC('month', order_date) AS order_month,
    COUNT(*) AS order_count,
    SUM(total_amount) AS revenue
FROM orders
WHERE status = 'Completed'
GROUP BY DATE_TRUNC('month', order_date)
ORDER BY order_month;
```
This syntax is PostgreSQL-oriented; date functions vary by database.

## Practice questions
- What is total revenue by month?
- Which customers placed more than five orders?
- Which products generate the most revenue?
- What percentage of orders are cancelled?
- Rank customers by lifetime spend.
- Compare each month's revenue with the previous month.

## Deliverable
A folder of readable SQL scripts, each with a business question, query, and short interpretation.

## Good habits
Use explicit JOIN conditions, qualify ambiguous column names, test row counts after joins, handle NULLs intentionally, and avoid SELECT * in final analysis.
