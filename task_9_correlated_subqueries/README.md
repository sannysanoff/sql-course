# Task 9: Correlated Subqueries

## Prerequisites

Before attempting this task, you should have a strong understanding of:
*   The `CREATE TABLE` statement.
*   Standard (non-correlated) subqueries.
*   The key difference between a standard and a correlated subquery: the inner query's dependency on the outer query.
*   Table aliasing (e.g., `SELECT ... FROM employees AS e1`), which is crucial for referring to the outer query's row from within the inner query.
*   Aggregate functions like `AVG()` and `MAX()`.
*   The `GROUP BY` and `HAVING` clauses for comparison.

## Objective

The objective of this task is to practice writing correlated subqueries. A correlated subquery is a subquery that depends on the outer query for its values. It is evaluated once for each row processed by the outer query.

## Instructions

### 1. Create the `employees` table

First, create a table named `employees`. Here is the DDL for the table:

```sql
CREATE TABLE employees (
    employee_id INTEGER PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    salary DECIMAL(10, 2)
);
```

### 2. Load the data

Load the data from the provided `employees.csv` file into the `employees` table.

### 3. Subtasks

Perform the following operations using correlated subqueries.

#### Subtask 1: Employees earning more than their department's average salary

Write a query to find all employees who earn more than the average salary of their respective departments. The result should show the employee's `name`, `department`, and `salary`.

**Hint:** The inner query will calculate the average salary for the department of the employee in the current row of the outer query's scan.

#### Subtask 2: Employees with the highest salary in their department

Write a query to find the employee(s) with the highest salary in each department. The result should show the `department`, `name`, and `salary`.

**Hint:** The correlated subquery will find the maximum salary for the department being considered by the outer query.

#### Subtask 3: Departments with average salary above company average

Write a query to find all departments where the average salary is greater than the overall average salary of the entire company. The result should show the `department` and its `average_salary`.

**Hint:** This can be solved with a correlated subquery, but it might be simpler with a `GROUP BY` and a `HAVING` clause that contains a non-correlated subquery. Try to solve it both ways if you can.
