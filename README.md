# SQL Table Relations: Joins and Subqueries

Flatiron School Data Science lab. SQL queries against a customer relationship management (CRM) database (the Northwind-style "classicmodels" schema) in SQLite, run from a Jupyter notebook with pandas.

## What's covered
- Inner joins and left joins, and when to use each
- Finding unmatched records (offices with no employees, customers with no orders)
- `GROUP BY` with `COUNT`, `SUM`, `AVG`, and `HAVING`
- `COUNT(DISTINCT ...)` to count unique customers
- Joins across three to five tables
- `CAST` to fix a numeric column stored as text
- A subquery with `IN` to find employees who sold low-reach products

## Highlights
- 24 customers have never placed an order
- 4 sales reps have customers averaging over $90k in credit limit
- Paris has the most customers of any office (29)
- 15 employees sold at least one product ordered by fewer than 20 customers

## Files
- `SQLJoinsSubQueriesLab.ipynb`: the notebook with all queries and results
- `data.sqlite`: the database
- `ERD.png`: the entity relationship diagram

## Run it
Open the notebook in Jupyter or VS Code from this folder (so `data.sqlite` is found) and run all cells. Requires Python with `pandas`; `sqlite3` is built in.