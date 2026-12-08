# Employee & Project Management Database – T-SQL Programming

A Microsoft SQL Server script that adds business logic to an employee, department, and project database. It includes stored procedures, scalar and table-valued functions, transaction handling, window-function analytics, and a recursive organizational-hierarchy query.

> Developed for **INFO-5052** (Fall 2026), Fanshawe College.

---

## Overview

The database models a small organization: **Departments**, **Employees** (with a self-referencing manager relationship), **Projects**, and a **ProjectsEmployees** junction table for project assignments and rates. On top of this schema, the project adds reusable database objects and reports for common HR and management tasks: onboarding employees, analyzing compensation, and mapping reporting structures.

The whole script runs from start to finish without errors. It rebuilds the database, loads the seed data, creates every object, and runs its own test cases.

## Features

| # | Feature | Technique |
|---|---|---|
| 1 | `InsertDepartment` adds a new department | Parameterized stored procedure |
| 2 | Seeds four new departments and verifies the inserts | Procedure execution |
| 3 | `GetDepartmentID` looks up a department ID by name, returning `NULL` if not found | Scalar user-defined function |
| 4 | `InsertEmployee` onboards an employee in one call | Transactional stored procedure |
| 5 | `GetEmployeesByCommission` lists employee and department details above a commission threshold | Multi-statement table-valued function |
| 6 | Compensation ranking report | Window functions |
| 7 | Organizational hierarchy with file paths | Recursive CTE |

### Highlights

**Transactional onboarding (`InsertEmployee`)**
- Accepts the employee, department, project, and manager details, with default values for salary and commission.
- Creates the department, manager, or project automatically if it doesn't already exist, then inserts the employee and their project assignment.
- Wraps everything in `BEGIN TRY / BEGIN TRANSACTION`, with a `ROLLBACK` and re-`THROW` on failure. If the employee insert fails, none of the related records are kept.

**Compensation analytics (window functions)**
- Ranks employees within each department by total compensation (salary + commission) using `RANK()`.
- Shows the name and compensation of the next-higher-ranked colleague.
- Compares each person to the department average and the company-wide average, with salary, commission, and monthly project-rate columns so HR can check the figures.

**Reporting hierarchy (recursive CTE)**
- Walks the manager → employee chain from the top-level managers down.
- Builds a Windows-style folder path for each employee (e.g. `SarahCampbell\SamanthaJonus\FredLudd`) to support a hierarchical performance-review file structure.

## Technologies

- Microsoft SQL Server (T-SQL)
- SQL Server Management Studio (SSMS)

## Getting Started

1. Open the script in SQL Server Management Studio, connected to a SQL Server instance.
2. Run the whole script. It drops and recreates the `Project3` database, loads the seed data, creates all objects, and runs every test.
3. Check the result grids for each requirement's verification queries.

> **Note:** The script begins by dropping any existing database named `Project3`. Run it only on a development instance.

## Skills Demonstrated

- Designing reusable stored procedures and user-defined functions
- Transaction management and error handling for data integrity
- Analytical SQL with window functions (`RANK`, `ROW_NUMBER`, partitioned `AVG`)
- Hierarchical queries with recursive common table expressions
- Working with an existing relational schema (identity keys, foreign keys, check constraints)

## Acknowledgements

This project was completed as a course assignment. The **initial database script was provided by the course instructor**. It includes the table definitions, constraints, seed data, and the helper functions `GetEmployeeID` and `GetProjectID`.

**My contributions:** all seven requirements, including the `InsertDepartment` and `InsertEmployee` stored procedures, the `GetDepartmentID` and `GetEmployeesByCommission` functions, the window-function compensation report, the recursive-CTE hierarchy query, and all test executions.

## Author

**Arian Rrafshi**
