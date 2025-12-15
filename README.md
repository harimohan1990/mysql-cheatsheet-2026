# mysql-cheatsheet-2026

Here’s a **clean, interview-ready MySQL Cheat Sheet** from **Basic → Advanced**, structured so you can revise fast before interviews or use it as a daily reference.

---

# 🐬 MySQL Cheat Sheet (Basic → Advanced)

---

## 🔹 1. MySQL Basics

### Login

```bash
mysql -u root -p
```

### Show Databases

```sql
SHOW DATABASES;
```

### Create Database

```sql
CREATE DATABASE company;
```

### Use Database

```sql
USE company;
```

### Drop Database

```sql
DROP DATABASE company;
```

---

## 🔹 2. Tables (DDL – Data Definition Language)

### Create Table

```sql
CREATE TABLE employees (
  id INT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(100),
  email VARCHAR(100) UNIQUE,
  salary DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Show Tables

```sql
SHOW TABLES;
```

### Describe Table

```sql
DESC employees;
```

### Drop Table

```sql
DROP TABLE employees;
```

### Truncate Table

```sql
TRUNCATE TABLE employees;
```

---

## 🔹 3. CRUD Operations (DML)

### INSERT

```sql
INSERT INTO employees (name, email, salary)
VALUES ('Rahul', 'rahul@gmail.com', 50000);
```

### SELECT

```sql
SELECT * FROM employees;
SELECT name, salary FROM employees;
```

### WHERE

```sql
SELECT * FROM employees WHERE salary > 40000;
```

### UPDATE

```sql
UPDATE employees
SET salary = 60000
WHERE id = 1;
```

### DELETE

```sql
DELETE FROM employees WHERE id = 1;
```

---

## 🔹 4. Filtering & Sorting

### AND / OR

```sql
SELECT * FROM employees
WHERE salary > 40000 AND name = 'Rahul';
```

### ORDER BY

```sql
SELECT * FROM employees ORDER BY salary DESC;
```

### LIMIT

```sql
SELECT * FROM employees LIMIT 5;
```

### BETWEEN

```sql
SELECT * FROM employees
WHERE salary BETWEEN 30000 AND 60000;
```

### IN

```sql
SELECT * FROM employees
WHERE name IN ('Rahul', 'Amit');
```

### LIKE

```sql
SELECT * FROM employees WHERE name LIKE 'R%';
```

---

## 🔹 5. Aggregate Functions

```sql
SELECT COUNT(*) FROM employees;
SELECT SUM(salary) FROM employees;
SELECT AVG(salary) FROM employees;
SELECT MAX(salary), MIN(salary) FROM employees;
```

### GROUP BY

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department;
```

### HAVING

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

---

## 🔹 6. Constraints

```sql
PRIMARY KEY
FOREIGN KEY
UNIQUE
NOT NULL
DEFAULT
CHECK
```

### Foreign Key

```sql
CREATE TABLE orders (
  id INT PRIMARY KEY,
  employee_id INT,
  FOREIGN KEY (employee_id) REFERENCES employees(id)
);
```

---

## 🔹 7. Joins

### INNER JOIN

```sql
SELECT e.name, o.id
FROM employees e
INNER JOIN orders o ON e.id = o.employee_id;
```

### LEFT JOIN

```sql
SELECT e.name, o.id
FROM employees e
LEFT JOIN orders o ON e.id = o.employee_id;
```

### RIGHT JOIN

```sql
SELECT e.name, o.id
FROM employees e
RIGHT JOIN orders o ON e.id = o.employee_id;
```

---

## 🔹 8. Subqueries

```sql
SELECT * FROM employees
WHERE salary > (
  SELECT AVG(salary) FROM employees
);
```

---

## 🔹 9. Indexes

### Create Index

```sql
CREATE INDEX idx_salary ON employees(salary);
```

### Show Index

```sql
SHOW INDEX FROM employees;
```

### Drop Index

```sql
DROP INDEX idx_salary ON employees;
```

---

## 🔹 10. Views

### Create View

```sql
CREATE VIEW high_salary AS
SELECT name, salary FROM employees WHERE salary > 50000;
```

### Use View

```sql
SELECT * FROM high_salary;
```

---

## 🔹 11. Stored Procedures

```sql
DELIMITER //

CREATE PROCEDURE GetEmployees()
BEGIN
  SELECT * FROM employees;
END //

DELIMITER ;
```

### Call Procedure

```sql
CALL GetEmployees();
```

---

## 🔹 12. Functions

```sql
CREATE FUNCTION bonus(salary INT)
RETURNS INT
DETERMINISTIC
RETURN salary * 0.1;
```

---

## 🔹 13. Transactions

```sql
START TRANSACTION;

UPDATE employees SET salary = salary - 5000 WHERE id = 1;

COMMIT;
-- or
ROLLBACK;
```

---

## 🔹 14. Normalization (Quick)

* **1NF** → No repeating groups
* **2NF** → No partial dependency
* **3NF** → No transitive dependency

---

## 🔹 15. ACID Properties

* **A** – Atomicity
* **C** – Consistency
* **I** – Isolation
* **D** – Durability

---

## 🔹 16. Locks & Deadlocks

```sql
SHOW ENGINE INNODB STATUS;
```

Deadlock occurs when two transactions wait for each other.

---

## 🔹 17. Performance Tips (Interview Gold)

✅ Use proper indexes
✅ Avoid `SELECT *`
✅ Use `EXPLAIN`

```sql
EXPLAIN SELECT * FROM employees WHERE salary > 50000;
```

✅ Prefer `JOIN` over subqueries (when possible)

---

## 🔹 18. Common Interview Differences

| Topic              | Difference                                |
| ------------------ | ----------------------------------------- |
| DELETE vs TRUNCATE | DELETE is rollback-able, TRUNCATE is not  |
| CHAR vs VARCHAR    | CHAR is fixed, VARCHAR is variable        |
| UNION vs UNION ALL | UNION removes duplicates                  |
| WHERE vs HAVING    | WHERE filters rows, HAVING filters groups |
| InnoDB vs MyISAM   | InnoDB supports transactions              |



Perfect 👍
Here is a **🔥 VERY ADVANCED MySQL Cheat Sheet** — **Senior Backend / System Design / Production level**.
This goes **beyond interviews** into **real-world, scalable MySQL usage**.

---

# 🐬 MySQL Cheat Sheet — **Advanced → Expert**

---

## 🔹 1. Execution Order of SQL (VERY IMPORTANT)

```text
FROM
JOIN
WHERE
GROUP BY
HAVING
SELECT
ORDER BY
LIMIT
```

👉 Explains **WHY** aliases don’t work in `WHERE`.

---

## 🔹 2. Window Functions (MySQL 8+)

### ROW_NUMBER / RANK / DENSE_RANK

```sql
SELECT
  name,
  salary,
  ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
  RANK() OVER (ORDER BY salary DESC) AS rank_num
FROM employees;
```

### PARTITION BY

```sql
SELECT
  department,
  name,
  salary,
  RANK() OVER (
    PARTITION BY department
    ORDER BY salary DESC
  ) AS dept_rank
FROM employees;
```

### Running Total

```sql
SELECT
  date,
  amount,
  SUM(amount) OVER (ORDER BY date) AS running_total
FROM transactions;
```

---

## 🔹 3. Common Table Expressions (CTE)

### Basic CTE

```sql
WITH high_paid AS (
  SELECT * FROM employees WHERE salary > 50000
)
SELECT * FROM high_paid;
```

### Recursive CTE (Hierarchy / Tree)

```sql
WITH RECURSIVE emp_tree AS (
  SELECT id, manager_id, name
  FROM employees
  WHERE manager_id IS NULL

  UNION ALL

  SELECT e.id, e.manager_id, e.name
  FROM employees e
  JOIN emp_tree t ON e.manager_id = t.id
)
SELECT * FROM emp_tree;
```

👉 Used for **org charts, categories, comments tree**.

---

## 🔹 4. Indexing (DEEP)

### Types of Indexes

* PRIMARY
* UNIQUE
* INDEX
* FULLTEXT
* COMPOSITE (multi-column)

### Composite Index Rule (LEFT PREFIX)

```sql
CREATE INDEX idx_name_salary ON employees(name, salary);
```

✅ Used for:

```sql
WHERE name = 'Rahul';
WHERE name = 'Rahul' AND salary > 50000;
```

❌ NOT used:

```sql
WHERE salary > 50000;
```

---

### Covering Index

```sql
CREATE INDEX idx_cover ON employees(name, salary);

SELECT name, salary
FROM employees
WHERE name = 'Rahul';
```

👉 Query runs **without touching table data**.

---

## 🔹 5. EXPLAIN & Query Optimization

```sql
EXPLAIN ANALYZE
SELECT * FROM employees WHERE salary > 60000;
```

Key fields:

* `type` → ALL ❌ | index | range | ref | const ✅
* `rows` → scanned rows
* `Extra` → Using index, Using where

🚀 **Goal:** smallest rows + index usage

---

## 🔹 6. Transactions & Isolation Levels

### Isolation Levels

```sql
READ UNCOMMITTED
READ COMMITTED
REPEATABLE READ (MySQL default)
SERIALIZABLE
```

### Set Isolation Level

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

### Problems Solved

| Issue               | Solved By       |
| ------------------- | --------------- |
| Dirty Read          | READ COMMITTED  |
| Non-repeatable Read | REPEATABLE READ |
| Phantom Read        | SERIALIZABLE    |

---

## 🔹 7. Locks & Concurrency

### Row-Level Lock

```sql
SELECT * FROM employees
WHERE id = 1
FOR UPDATE;
```

### Shared Lock

```sql
SELECT * FROM employees
LOCK IN SHARE MODE;
```

👉 Used in **banking / inventory systems**.

---

## 🔹 8. Deadlocks (Real World)

```sql
SHOW ENGINE INNODB STATUS;
```

Best practices:

* Access tables in **same order**
* Keep transactions **short**
* Avoid user input inside transaction

---

## 🔹 9. Partitioning (Huge Tables)

### Range Partition

```sql
CREATE TABLE orders (
  id INT,
  order_date DATE
)
PARTITION BY RANGE (YEAR(order_date)) (
  PARTITION p2023 VALUES LESS THAN (2024),
  PARTITION p2024 VALUES LESS THAN (2025)
);
```

Benefits:

* Faster queries
* Easier archiving
* Reduced index size

---

## 🔹 10. JSON in MySQL (Modern Apps)

### JSON Column

```sql
CREATE TABLE users (
  id INT,
  profile JSON
);
```

### Insert JSON

```sql
INSERT INTO users VALUES (
  1,
  '{"name":"Rahul","skills":["Python","SQL"]}'
);
```

### Query JSON

```sql
SELECT profile->>'$.name' FROM users;
```

### JSON Index

```sql
CREATE INDEX idx_json_name
ON users ((profile->>'$.name'));
```

---

## 🔹 11. Stored Procedures (Advanced)

### With Parameters

```sql
CREATE PROCEDURE getBySalary(IN min_salary INT)
BEGIN
  SELECT * FROM employees WHERE salary > min_salary;
END;
```

```sql
CALL getBySalary(50000);
```

---

## 🔹 12. Triggers

### BEFORE INSERT

```sql
CREATE TRIGGER before_insert_emp
BEFORE INSERT ON employees
FOR EACH ROW
SET NEW.created_at = NOW();
```

Use cases:

* Audit logs
* Auto-calculated fields
* Validation

---

## 🔹 13. Replication (Production)

### Types

* Master → Replica
* Semi-sync
* Group Replication

Use cases:

* Read scaling
* Backup
* High availability

---

## 🔹 14. Backup & Restore

### Backup

```bash
mysqldump -u root -p dbname > backup.sql
```

### Restore

```bash
mysql -u root -p dbname < backup.sql
```

---

## 🔹 15. MySQL vs PostgreSQL (Interview Favorite)

| Feature     | MySQL    | PostgreSQL |
| ----------- | -------- | ---------- |
| JSON        | Good     | Excellent  |
| Index Types | Limited  | Advanced   |
| ACID        | Yes      | Stronger   |
| Analytics   | Moderate | Better     |

---

## 🔹 16. Anti-Patterns ❌

❌ Too many indexes
❌ `SELECT *`
❌ No foreign keys
❌ Long transactions
❌ Storing comma-separated values

---

## 🔹 17. Real-World Backend Patterns

✅ Pagination

```sql
SELECT * FROM employees
ORDER BY id
LIMIT 20 OFFSET 40;
```

✅ Cursor-based Pagination (better)

```sql
SELECT * FROM employees
WHERE id > 100
ORDER BY id
LIMIT 20;
```

---

## 🔹 18. Must-Know Interview Queries

✔ 2nd highest salary
✔ Remove duplicates
✔ Nth highest per group
✔ Find gaps in sequence
✔ Top N per category



