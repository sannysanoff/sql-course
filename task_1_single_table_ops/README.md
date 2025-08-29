# Task 1: Basic Single-Table Operations

## Prerequisites

Before attempting this task, you should be familiar with the following SQL concepts:
*   Basic understanding of what a SQL table is (columns and rows).
*   The `CREATE TABLE` statement to define a new table and its columns.
*   The `INSERT INTO` statement to add new rows of data to a table.
*   The `UPDATE` statement to modify existing rows.
*   The `DELETE FROM` statement to remove rows.
*   The basic `SELECT * FROM ...` statement to view all data in a table.

## Objective

The objective of this task is to practice basic SQL operations on a single table. You will create a table, insert data into it, and then perform `UPDATE` and `DELETE` operations.

## Instructions

### 1. Create the `users` table

First, create a table named `users`. Here is the DDL for the table:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name VARCHAR(50),
    email VARCHAR(50)
);
```

### 2. Load the data

Load the data from the provided `users.csv` file into the `users` table.

### 3. Subtasks

Perform the following operations:

#### Subtask 1: Insert a new user

Insert a new user into the `users` table with the following details:
*   `id`: 4
*   `name`: 'David'
*   `email`: 'david@example.com'

#### Subtask 2: Update an existing user's email

Update the email address for the user with `id` = 2 to 'jane.d@example.com'.

#### Subtask 3: Delete a user

Delete the user with `id` = 1 from the `users` table.

#### Subtask 4: Verify your changes

Write a `SELECT` query to view all the data in the `users` table to verify that your changes have been applied correctly.
