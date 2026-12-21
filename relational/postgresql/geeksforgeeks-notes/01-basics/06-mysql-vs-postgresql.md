# MySQL vs PostgreSQL
> Part of **PostgreSQL Basics** (GeeksforGeeks PostgreSQL tutorial, section 1). Notes are in my own words.

Both are **open-source RDBMSs** that use **SQL** to store, manage and read data. They differ in **features, performance style and typical use**.
- **MySQL** is known for being **simple, fast and easy to use**.
- **PostgreSQL** is known for **advanced features, extensibility** and **following the SQL standard** closely.

## Comparison table
| Point | MySQL | PostgreSQL |
|---|---|---|
| Who develops it | owned by **Oracle** (open-source edition) | the **PostgreSQL Global Development Group** (community) |
| Main focus | speed and simplicity | advanced features and extensibility |
| Learning curve | easier for beginners to set up and manage | more features and customisation to learn |
| Typical app size | simple web apps | complex, large-scale apps |
| Advanced SQL | more limited | rich set of advanced and standard features |
| JSON | `JSON` type, fewer operators | `json` and **`jsonb`** with powerful operators and indexes |
| Typical uses | websites, blogs, e-commerce | analytics, enterprise systems, geospatial apps |
| Well-known users | WordPress, Joomla, Drupal | data warehouses, GIS apps, financial systems |

## Syntax differences you will meet (my addition)
| Task | MySQL | PostgreSQL |
|---|---|---|
| Auto number | `id INT AUTO_INCREMENT` | `id int GENERATED ALWAYS AS IDENTITY` (or `serial`) |
| List databases | `SHOW DATABASES;` | `\l` or `SELECT datname FROM pg_database;` |
| Switch database | `USE shop;` | `\c shop` (new connection) |
| List tables | `SHOW TABLES;` | `\dt` |
| Describe table | `DESCRIBE t;` | `\d t` |
| Upsert | `INSERT ... ON DUPLICATE KEY UPDATE` | `INSERT ... ON CONFLICT (...) DO UPDATE` |
| Case-insensitive LIKE | `LIKE` (depends on collation) | `ILIKE` |
| Get inserted row back | `LAST_INSERT_ID()` | `RETURNING ...` |
| Identifier quotes | `` `name` `` | `"name"` |
| String concat | `CONCAT(a, b)` | `a || b` or `concat(a, b)` |
| Boolean | `TINYINT(1)` alias | real `boolean` type |

Postgres-only features in one runnable block (my addition):
```sql
DROP TABLE IF EXISTS signups CASCADE;
CREATE TABLE signups (
  email   text PRIMARY KEY,
  name    text,
  city    text,
  visits  int DEFAULT 1
);
INSERT INTO signups VALUES ('asha@mail.com', 'Asha', 'Pune', 1), ('ravi@mail.com', 'Ravi', 'Delhi', 3),
                           ('neha@mail.com', 'Neha', 'Pune', 4);

-- upsert + RETURNING
INSERT INTO signups (email, name, city) VALUES ('asha@mail.com', 'Asha', 'Pune')
ON CONFLICT (email) DO UPDATE SET visits = signups.visits + 1
RETURNING email, visits;
-- result:  asha@mail.com | 2

-- case-insensitive match
SELECT name FROM signups WHERE name ILIKE 'a%';
-- result: Asha

-- first row per group
SELECT DISTINCT ON (city) city, name, visits FROM signups ORDER BY city, visits DESC;
-- result:
--  city  | name | visits
-- -------+------+--------
--  Delhi | Ravi |      3
--  Pune  | Neha |      4

-- conditional count
SELECT count(*) AS total, count(*) FILTER (WHERE city = 'Pune') AS from_pune FROM signups;
-- result:  3 | 2

-- number generator
SELECT g AS day_no FROM generate_series(1, 3) AS g;
-- result: 1, 2, 3
```

## How to choose
The choice depends on **what the app needs**, **performance needs** and **how complex the data work is**.

**Pick MySQL when:**
1. You want a **simple, easy-to-manage** database.
2. The app is mostly **reads** (read-heavy).
3. You build **websites, blogs or e-commerce** platforms.
4. **Fast simple queries** matter most.
5. You want **wide hosting and community support** (almost every cheap host offers it).

**Pick PostgreSQL when:**
1. You need **advanced SQL** and **standards compliance**.
2. The app runs **complex queries and transactions**.
3. You work with **JSON, geospatial or analytical** data.
4. **Data integrity and reliability** are critical.
5. You build **enterprise, financial or data-heavy** applications.

## One line to remember
**MySQL = simple and fast for typical web apps; PostgreSQL = feature-rich, strict and extensible for complex, data-critical apps.**

See also: [SQL basics notes](../../../sql/geeksforgeeks-notes/01-sql-basics/notes.md)

---
← [PostgreSQL Data Types](05-postgresql-data-types.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Library starter database](07-mini-project-library-starter-database.md) →
