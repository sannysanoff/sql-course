# Task 3: Aggregation and Grouping

## Prerequisites

Before attempting this task, you should be familiar with the following SQL concepts:
*   The `CREATE TABLE` statement to define a new table.
*   The `SELECT` statement.
*   SQL aggregate functions: `SUM()`, `AVG()`, `COUNT()`.
*   The `GROUP BY` clause to group rows that have the same values into summary rows.
*   Giving a new name to a column in the result set using the `AS` keyword (aliasing).

## Objective

The objective of this task is to practice using aggregation functions (`SUM`, `AVG`, `COUNT`) and the `GROUP BY` clause in SQL.

## Instructions

### 1. Create the `sales` table

First, create a table named `sales`. Here is the DDL for the table:

```sql
CREATE TABLE sales (
    sale_id INTEGER PRIMARY KEY,
    product_id INTEGER,
    product_category VARCHAR(50),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);
```

### 2. Load the data

Load the data from the provided `sales.csv` file into the `sales` table.

### 3. Subtasks

Perform the following operations:

#### Subtask 1: Calculate total revenue

Calculate the total revenue from all sales. The result should be a single value.

#### Subtask 2: Calculate the average sale amount

Calculate the average sale amount for all sales.

#### Subtask 3: Count sales per product

Count the number of sales for each `product_id`. The result should show `product_id` and the count of sales for that product.

#### Subtask 4: Total revenue per category

Calculate the total revenue for each `product_category`. The result should show the `product_category` and the total revenue for that category.
