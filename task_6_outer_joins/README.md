# Task 6: Outer Joins

## Prerequisites

Before attempting this task, you should be familiar with:
*   The `CREATE TABLE` statement.
*   `INNER JOIN`.
*   The concept of `NULL` values.
*   `LEFT JOIN` (also known as `LEFT OUTER JOIN`), which returns all records from the left table, and the matched records from the right table.
*   How to filter for `NULL` values in a `WHERE` clause (e.g., `WHERE column_name IS NULL`).

## Objective

The objective of this task is to practice using outer joins (`LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`) to query data from two tables, including cases where there are no matching records in one of the tables.

## Instructions

### 1. Create the tables

First, create two tables: `departments` and `employees`. Here is the DDL for the tables:

**`departments` table:**
```sql
CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name VARCHAR(50)
);
```

**`employees` table:**
```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(50),
    department_id INTEGER -- Note: No foreign key constraint to allow for employees without a valid department
);
```

### 2. Load the data

Load the data from the provided `departments.csv` and `employees.csv` files into their respective tables.

### 3. Subtasks

Perform the following operations:

#### Subtask 1: List all departments and their employees

Write a query to list all departments and the names of the employees in each department. The result should include `department_name` and employee `name`. **Crucially, departments with no employees should also be included in the list.**

#### Subtask 2: List all employees and their department

Write a query to list all employees and the name of the department they belong to. **Include any employees who are not currently assigned to a department.**

#### Subtask 3: Find departments without employees

Write a query to find all departments that have no employees. The result should only show the `department_name`.
