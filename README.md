# Task 23 - SQL Aggregation Basics

## Objective
Learn to summarize data in SQL using aggregation functions and GROUP BY.

## Tools Used
- Google Colab
- SQLite (Python)
- GitHub

## Dataset - Orders Table
Columns: OrderID, Customer, City, Category, Sales, Quantity, OrderDate
Total Rows: 8 (Row 8 Sales = NULL to test null behavior)

## Queries Practiced (10)

1. COUNT(*) - Total Orders
2. SUM(Sales) - Total Sales
3. AVG(Sales) - Average Sales (NULL ignored)
4. MIN & MAX - Lowest & Highest Sales
5. GROUP BY Category - Orders, Total, Avg per Category
6. GROUP BY City - Orders, Total per City
7. GROUP BY Customer - Total per Customer
8. COUNT with WHERE - Vizag Orders Count
9. Multiple Aggregates - Count, Sum, Avg, Min, Max together
10. GROUP BY + ORDER BY - Top Category by Sales

## Key Learnings
- COUNT counts rows, SUM adds values
- AVG ignores NULL values
- GROUP BY groups rows to calculate per-group summary
- Aggregation + GROUP BY = Summary Report


## Outcome
Successfully summarized Orders data using all SQL aggregation functions.
