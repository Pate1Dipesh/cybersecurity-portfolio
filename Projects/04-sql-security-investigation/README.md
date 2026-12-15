# SQL Filtering for Security Investigations

## Project Overview

This project involved using SQL queries to investigate potential security issues within an organization's employee and login activity databases. The objective was to retrieve targeted records from the `log_in_attempts` and `employees` tables using filtering operators to examine suspicious login activity and identify employee machines requiring security updates.

The activity focused on applying `WHERE`, `AND`, `OR`, `NOT`, and `LIKE` operators to filter records based on login times, dates, countries, departments, and office locations.

## Scenario

As part of the organization's security team, I was responsible for reviewing login activity and retrieving employee information to support security investigations and endpoint updates.

Using SQL filters, I examined failed after-hours login attempts, reviewed activity on specific dates, excluded login attempts originating from Mexico, and identified employees based on their departments and office locations.

## Tasks Performed

### 1. Retrieve After-Hours Failed Login Attempts

**Objective:** Identify failed login attempts that occurred after 18:00.

```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00'
  AND success = FALSE;
```

**Explanation:**

- `SELECT *` retrieves all columns from the table.
- `FROM log_in_attempts` specifies the login activity table.
- `login_time > '18:00'` filters attempts made after 6:00 PM.
- `AND success = FALSE` ensures that only failed login attempts are returned.

### 2. Retrieve Login Attempts on Specific Dates

**Objective:** Review login activity from May 8 and May 9, 2022.

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
   OR login_date = '2022-05-08';
```

**Explanation:**

- Retrieves all columns from the `log_in_attempts` table.
- Uses the `OR` operator to include records matching either date.
- Returns login attempts from both specified dates.

### 3. Retrieve Login Attempts Outside Mexico

**Objective:** Identify login attempts that did not originate from Mexico.

```sql
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```

**Explanation:**

- `LIKE` searches for values matching a specified pattern.
- `'MEX%'` matches country values beginning with `MEX`, including `MEX` and `MEXICO`.
- `NOT` excludes records matching that pattern.
- Returns login attempts from countries other than the matching Mexican entries.

### 4. Retrieve Employees in Marketing

**Objective:** Identify Marketing employees working in offices located in the East building.

```sql
SELECT *
FROM employees
WHERE department = 'Marketing'
  AND office LIKE 'East%';
```

**Explanation:**

- Retrieves employee records from the `employees` table.
- `department = 'Marketing'` selects employees in Marketing.
- `office LIKE 'East%'` identifies offices beginning with `East`.
- `AND` ensures both conditions must be satisfied.

### 5. Retrieve Employees in Finance or Sales

**Objective:** Identify employees in the Finance and Sales departments for a security update.

```sql
SELECT *
FROM employees
WHERE department = 'Finance'
   OR department = 'Sales';
```

**Explanation:**

- Retrieves employee records from the `employees` table.
- Uses `OR` to include employees belonging to either Finance or Sales.
- Returns records matching at least one of the two department conditions.

### 6. Retrieve Employees Not in IT

**Objective:** Identify employees outside the Information Technology department.

```sql
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```

**Explanation:**

- Retrieves employee records from the `employees` table.
- `NOT` excludes employees whose department is Information Technology.
- Returns employees from all other departments.

## SQL Concepts and Commands Used

| SQL Concept | Purpose |
|---|---|
| `SELECT` | Retrieves data from database tables. |
| `FROM` | Specifies the table being queried. |
| `WHERE` | Filters records based on conditions. |
| `AND` | Returns records where all specified conditions are true. |
| `OR` | Returns records where at least one condition is true. |
| `NOT` | Excludes records matching a specified condition. |
| `LIKE` | Searches for values matching a specified pattern. |
| `%` wildcard | Matches zero or more characters in a pattern. |
| Date and time filters | Retrieve records within specified dates or time conditions. |

## Key Learnings

Through this activity, I gained practical experience with:

- Querying relational database tables using SQL.
- Filtering login records to identify failed after-hours attempts.
- Reviewing login activity across specific dates.
- Excluding records using `NOT` and pattern matching with `LIKE`.
- Combining multiple conditions using `AND` and `OR`.
- Retrieving employee records based on departments and office locations.
- Applying SQL filtering techniques to support security investigations and operational requirements.

## Tools and Technologies

- **Query Language:** SQL
- **Database Tables:** `log_in_attempts`, `employees`
- **SQL Operators:** `AND`, `OR`, `NOT`, `LIKE`
- **Security Concepts:** Login Monitoring, Security Investigation, Data Filtering, Employee Access Analysis

## Project Evidence

The accompanying portfolio document contains the SQL queries used in the activity, screenshots of query execution, and explanations of the filtering conditions applied.

## Disclaimer

This project was completed as part of the Google Cybersecurity Certificate portfolio activities using a simulated organizational scenario and dataset. It demonstrates SQL querying and data-filtering skills developed through practical exercises.
