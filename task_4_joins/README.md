# Task 4: Joins

## Prerequisites

Before attempting this task, you should be familiar with the following SQL concepts:
*   The `CREATE TABLE` statement, including how to define primary and foreign keys.
*   The `SELECT` statement.
*   The concept of primary and foreign keys to relate tables.
*   The `INNER JOIN` clause (often written as just `JOIN`) to combine rows from two tables based on a related column.
*   Using `ON` to specify the join condition.
*   Table aliasing to make queries shorter and more readable.
*   The `DISTINCT` keyword to remove duplicate rows from a result set.

## Objective

The objective of this task is to practice joining two tables together to retrieve related data.

## Instructions

### 1. Create the tables

First, create two tables: `customers` and `orders`. Here is the DDL for the tables:

**`customers` table:**
```sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(50)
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

Perform the following operations:

#### Subtask 1: List all orders with customer information

Write a query to list all orders. For each order, show the `order_id`, `order_date`, `order_amount`, and the `name` of the customer who placed the order.

#### Subtask 2: Find orders for a specific customer

Write a query to find all orders placed by the customer with `customer_id` = 2. The result should include the customer's name and all their order details.

#### Subtask 3: List customers who have placed orders

Write a query to list the names of all customers who have placed at least one order. Ensure that each customer name appears only once in the result.
