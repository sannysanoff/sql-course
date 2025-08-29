# Task 8: Subqueries with `IN`

## Prerequisites

Before attempting this task, you should be familiar with:
*   The `CREATE TABLE` statement with primary and foreign keys.
*   The basic `SELECT ... FROM ... WHERE ...` structure.
*   The concept of a subquery (a query nested inside another query).
*   The `IN` operator, used to determine if a specified value matches any value in a subquery or a list.
*   The `NOT IN` operator, which is the opposite of `IN`.
*   Using `JOIN`s, as some of these problems can also be solved with joins, and it's good to compare the approaches.

## Objective

The objective of this task is to practice using subqueries with the `IN` operator to filter data based on the results of another query.

## Instructions

### 1. Create the tables

First, create three tables: `students`, `courses`, and `enrollments`. Here is the DDL for the tables:

**`students` table:**
```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name VARCHAR(50),
    major VARCHAR(50)
);
```

**`courses` table:**
```sql
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY,
    course_name VARCHAR(100),
    department VARCHAR(50)
);
```

**`enrollments` table:**
```sql
CREATE TABLE enrollments (
    enrollment_id INTEGER PRIMARY KEY,
    student_id INTEGER REFERENCES students(student_id),
    course_id INTEGER REFERENCES courses(course_id)
);
```

### 2. Load the data

Load the data from the provided CSV files (`students.csv`, `courses.csv`, `enrollments.csv`) into their respective tables.

### 3. Subtasks

Perform the following operations using subqueries with the `IN` or `NOT IN` operators.

#### Subtask 1: Find students in a specific department's courses

Write a query to find the names of all students who are enrolled in any course offered by the 'Computer Science' department.

**Hint:** You will need a subquery to get the `course_id`s for all 'Computer Science' courses.

#### Subtask 2: Find courses with enrollments

Write a query to find the names of all courses that have at least one student enrolled.

**Hint:** Use a subquery to get the list of `course_id`s from the `enrollments` table.

#### Subtask 3: Find students not enrolled in any course

Write a query to find the names of all students who are not enrolled in any course.
