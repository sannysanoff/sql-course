# Task 2: Filtering and Sorting

## Prerequisites

Before attempting this task, you should be familiar with the following SQL concepts:
*   The `CREATE TABLE` statement to define a new table.
*   The `SELECT` statement.
*   The `WHERE` clause for filtering rows.
*   Comparison operators (`=`, `>`, `<`, `>=`, `<=`) and the `BETWEEN` operator.
*   The `AND` logical operator.
*   The `ORDER BY` clause for sorting results.
*   `ASC` (ascending) and `DESC` (descending) order.

## Objective

The objective of this task is to practice filtering and sorting data using the `WHERE` and `ORDER BY` clauses in SQL.

## Instructions

### 1. Create the `products` table

First, create a table named `products`. Here is the DDL for the table:

```sql
CREATE TABLE products (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10, 2),
    stock_quantity INTEGER
);
```

### 2. Load the data

Load the data from the provided `products.csv` file into the `products` table.

### 3. Subtasks

Perform the following operations:

#### Subtask 1: Select products by category

Select all products that belong to the 'Electronics' category.

#### Subtask 2: Select products by price range

Select all products with a price between $50 and $100.

#### Subtask 3: Order products by price

Select all products and order them by price in descending order.

#### Subtask 4: Filter and order

Select all products from the 'Books' category with a stock quantity greater than 5, and order them by name in ascending order.
