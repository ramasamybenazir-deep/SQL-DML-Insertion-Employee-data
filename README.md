# SQL-DML-Insertion-Employee-data
Employee Database – SQL Queries Assignment
📌 Project Overview

This project is a MySQL SQL assignment based on an Employee Database. The objective is to demonstrate practical knowledge of SQL clauses, operators, aggregate functions, joins, grouping, filtering, and window functions.

The assignment uses three related tables — Departments, Location, and Employees — to perform employee data analysis and retrieve meaningful business information using SQL queries.

🎯 Objectives

The main objectives of this assignment are to:

Retrieve and filter employee data using SQL.
Use DISTINCT to identify unique values.
Use AS to create column aliases.
Apply WHERE clauses and comparison operators.
Sort data using ORDER BY.
Restrict results using LIMIT.
Perform calculations using aggregate functions.
Group records using GROUP BY.
Filter grouped results using HAVING.
Understand and apply different types of SQL joins.
Use self-joins to compare employees within the same department.
Apply window functions for ranking and running totals.
🛠️ Technologies Used
Database: MySQL
Tool: MySQL Workbench
Language: SQL
Version Control: GitHub
🗄️ Database Structure

The project contains three tables.

1. Departments
Column	Description	Key
department_id	Unique department identifier	Primary Key
department_name	Name of the department	—
2. Location
Column	Description	Key
location_id	Unique location identifier	Primary Key
location_name	Name of the location	—
3. Employees
Column	Description	Key
employee_id	Unique employee identifier	Primary Key
employee_name	Name of the employee	—
gender	Employee gender	—
age	Employee age	—
hire_date	Date employee was hired	—
designation	Employee job designation	—
salary	Employee salary	—
department_id	Department assigned to employee	Foreign Key
location_id	Location assigned to employee	Foreign Key
Relationships
Departments
    │
    │ department_id
    │
    ▼
Employees
    │
    │ location_id
    │
    ▼
Location
📚 SQL Concepts Covered


📁 Project Structure
Employee-SQL-Assignment/
│
├── Employee_SQL_Assignment.sql
├── Employee_SQL_Assignment_Output.pdf
└── README.md
Files Description
File	Description
Employee_SQL_Assignment.sql	Contains all SQL queries used in the assignment
Employee_SQL_Assignment_Output.pdf	Contains execution screenshots and query outputs
README.md	Documentation of the project
📸 Execution Output

The PDF document contains screenshots of the executed SQL queries and their corresponding outputs from MySQL Workbench.

The screenshots demonstrate:

DISTINCT results
Filtered employee records
Sorted records
Aggregate results
GROUP BY results
HAVING results
INNER JOIN results
LEFT JOIN results
RIGHT JOIN results
CROSS JOIN results
SELF JOIN results
RANK results
DENSE_RANK results
Running salary totals
🎓 Skills Demonstrated

This assignment demonstrates practical knowledge of:

SQL Fundamentals
SELECT
DISTINCT
AS
WHERE
Comparison operators
AND
IS NULL
LIKE
Sorting & Grouping
ORDER BY
LIMIT
GROUP BY
HAVING
Aggregate Functions
SUM()
MIN()
MAX()
AVG()
COUNT()
Joins
INNER JOIN
LEFT JOIN
RIGHT JOIN
CROSS JOIN
SELF JOIN
Window Functions
RANK()
DENSE_RANK()
SUM() OVER()
PARTITION BY
ORDER BY within window functions
Database Concepts
Primary Keys
Foreign Keys
Table Relationships
Data Filtering
Data Aggregation
Relational Database Queries
📌 Deliverables

The completed project contains:

✅ MySQL .sql script
✅ SQL queries for clauses and operators
✅ Sorting using ORDER BY
✅ Grouping using GROUP BY
✅ Filtering grouped data using HAVING
✅ INNER JOIN
✅ LEFT JOIN
✅ RIGHT JOIN
✅ CROSS JOIN
✅ SELF JOIN
✅ Window functions
✅ Execution screenshots
✅ PDF output documentation
✅ GitHub README documentation


Technical Skills

SQL • MySQL • Excel • Power BI • Tableau • Python • Data Analysis

⭐ Project Status

Completed – Employee Database SQL Assignment
