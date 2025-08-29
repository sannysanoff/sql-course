# Task 11: Common Table Expressions (CTEs) with the `WITH` Clause

## Prerequisites

Before attempting this task, you should be familiar with:
*   The `CREATE TABLE` statement with primary and foreign keys.
*   Joins, aggregate functions, and subqueries.
*   The basic syntax of the `WITH` clause to define a Common Table Expression.
*   How to reference a CTE in a `SELECT` statement.
*   How to define and use multiple CTEs in a single query.

## Objective

The objective of this task is to practice using Common Table Expressions (CTEs) to simplify complex queries, improve readability, and organize long queries. CTEs are temporary, named result sets that you can reference within a `SELECT`, `INSERT`, `UPDATE`, or `DELETE` statement.

## Instructions

### 1. Create the tables

First, create two tables: `products` and `sales`. Here is the DDL for the tables:

**`products` table:**
```sql
CREATE TABLE products (
    product_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10, 2)
);
```

**`sales` table:**
```sql
CREATE TABLE sales (
    sale_id INTEGER PRIMARY KEY,
    product_id INTEGER REFERENCES products(product_id),
    customer_id INTEGER,
    quantity INTEGER,
    sale_date DATE
);
```

### 2. Load the data

Load the data from the provided `products.csv` and `sales.csv` files into their respective tables.

### 3. Subtasks

Perform the following operations using CTEs.

#### Subtask 1: Top-selling products by revenue

Write a query to find the top 3 best-selling products by total revenue.
Use a CTE to first calculate the total revenue for each product (`price` * `quantity`). Then, the main query can select from this CTE, order by the calculated revenue, and limit the result to 3. The final result should show the product `name` and its `total_revenue`.

#### Subtask 2: Sales per category

Write a query to find the total number of units sold in each product category.
Use a CTE to join the `sales` and `products` tables. The main query can then group the results from the CTE by `category` and sum the `quantity`. The result should show `category` and `total_units_sold`.

#### Subtask 3: Customers with high spending

Write a query to find all customers who have spent more than the average total spending per customer.
This will likely require two CTEs:
1.  A CTE to calculate the total spending for each `customer_id`.
2.  A second CTE (or a subquery in the `WHERE` clause) to calculate the average of these total spending amounts.
The final query will then select the `customer_id` and their `total_spending` from the first CTE where their spending is greater than the overall average.
