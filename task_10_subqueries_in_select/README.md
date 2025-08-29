# Task 10: Subqueries in the `SELECT` List

## Prerequisites

Before attempting this task, you should be familiar with:
*   The `CREATE TABLE` statement with primary and foreign keys.
*   Subqueries, particularly correlated subqueries.
*   The concept of a scalar subquery: a subquery that returns exactly one row and one column.
*   Aggregate functions (`MAX()`, `COUNT()`, `AVG()`).
*   The `COALESCE` function or `CASE` statements to handle potential `NULL` results from a subquery.

## Objective

The objective of this task is to practice using scalar subqueries in the `SELECT` list. A scalar subquery is a subquery that returns a single value (one row, one column). It can be used in a `SELECT` list to compute a value for each row of the outer query's result set.

## Instructions

### 1. Create the tables

First, create two tables: `customers` and `orders`. Here is the DDL for the tables:

**`customers` table:**
```sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    name VARCHAR(50)
);
```

**`orders` table:**
```sql
CREATE TABLE orders (
    order_id INTEGER PRIMARY KEY,
    customer_id INTEGER REFERENCES customers(customer_id),
    order_date DATE,
    order_amount DECIMAL(10, 2)
);
```

### 2. Load the data

Load the data from the provided `customers.csv` and `orders.csv` files into their respective tables.

### 3. Subtasks

Perform the following operations using subqueries in the `SELECT` list.

#### Subtask 1: Show each customer's most recent order date

Write a query that returns each customer's `name` and the date of their most recent order. The result should have two columns: `name` and `last_order_date`.

**Hint:** The subquery in the `SELECT` list will find the `MAX(order_date)` from the `orders` table for the current `customer_id`.

#### Subtask 2: Show each customer's total order count

Write a query that returns each customer's `name` and the total number of orders they have placed. The result should have two columns: `name` and `order_count`. Customers who have placed no orders should have a count of 0.

**Hint:** The subquery will `COUNT(*)` from the `orders` table for the current `customer_id`. You may need to use `COALESCE` or a `CASE` statement to handle customers with no orders if the subquery returns `NULL`.

#### Subtask 3: Show each customer's average order amount

Write a query that returns each customer's `name` and the average amount of their orders. The result should have two columns: `name` and `average_order_amount`.
