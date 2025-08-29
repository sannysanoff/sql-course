# Task 7: Time-series and Window Functions

## Prerequisites

Before attempting this task, you should have a good understanding of:
*   The `CREATE TABLE` statement.
*   The basic `SELECT` statement and aggregate functions.
*   The concept of window functions and the `OVER()` clause.
*   `PARTITION BY` to divide the rows into partitions.
*   `ORDER BY` within the `OVER()` clause to order rows within a partition.
*   Window frames (e.g., `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`) for defining a subset of rows for the function to operate on.
*   Specific window functions like `AVG()`, `SUM()`, and `LAG()`.

## Objective

The objective of this task is to practice using window functions in PostgreSQL for time-series analysis. Window functions are a powerful tool for calculations that span multiple rows, such as moving averages and running totals.

## Instructions

### 1. Create the `stock_prices` table

First, create a table named `stock_prices`. Here is the DDL for the table:

```sql
CREATE TABLE stock_prices (
    ticker VARCHAR(10),
    trade_date DATE,
    price DECIMAL(10, 2),
    volume INTEGER,
    PRIMARY KEY (ticker, trade_date) -- Composite primary key
);
```

### 2. Load the data

Load the data from the provided `stock_prices.csv` file into the `stock_prices` table.

### 3. Subtasks

Perform the following operations. For all subtasks, the calculations should be partitioned by `ticker`.

#### Subtask 1: 3-day moving average price

Write a query to calculate the 3-day moving average of the stock `price` for each ticker. The result should show the `ticker`, `trade_date`, original `price`, and the calculated `moving_average`. A 3-day moving average is the average of the current day's price and the prices of the two preceding days.

#### Subtask 2: Running total of trading volume

Write a query to calculate the running total of the trading `volume` for each ticker, ordered by `trade_date`. The result should show `ticker`, `trade_date`, `volume`, and the `running_total_volume`.

#### Subtask 3: Daily price change

Write a query to find the change in price from the previous day for each stock. The result should show the `ticker`, `trade_date`, `price`, and `price_change` (which can be `NULL` for the first day of data for each ticker).
