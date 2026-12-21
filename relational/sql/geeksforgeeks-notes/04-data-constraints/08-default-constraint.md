# DEFAULT Constraint
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

A **DEFAULT** gives a column a **preset value** that is used when an INSERT **does not provide** a value for it.

Key points:
- Fills the column automatically when you leave it out.
- Keeps data **consistent** (everyone gets the same starting value).
- Makes INSERTs **shorter** (fewer values to type).

## Syntax
```sql
-- no-run
CREATE TABLE table_name (
    col1 data_type DEFAULT default_value,
    col2 data_type DEFAULT default_value
);
```

## Example: DEFAULT keyword vs explicit value
You can **omit** the column, or write the keyword `DEFAULT` in the VALUES list.
```sql
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (
    id       INT NOT NULL,
    name     VARCHAR(30),
    age      INT,
    location VARCHAR(30) DEFAULT 'Mumbai'
);
INSERT INTO member VALUES (1, 'Asha',  24, 'Chennai');   -- explicit value wins
INSERT INTO member VALUES (2, 'Ravi',  31, DEFAULT);     -- keyword DEFAULT
INSERT INTO member VALUES (3, 'Neha',  27, 'Kolkata');
INSERT INTO member (id, name, age) VALUES (4, 'Karan', 29);  -- column left out

SELECT * FROM member ORDER BY id;
--  id | name  | age | location
-- ----+-------+-----+----------
--   1 | Asha  |  24 | Chennai
--   2 | Ravi  |  31 | Mumbai
--   3 | Neha  |  27 | Kolkata
--   4 | Karan |  29 | Mumbai
```

Note **(my addition)**: an explicit `NULL` is a value, so it does **not** trigger the default. `INSERT ... VALUES (5, 'X', 20, NULL)` stores NULL even while the default exists.

## Dropping a DEFAULT
After `DROP DEFAULT`, a missing value becomes `NULL`. Rows already stored **do not change**.
```sql
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (
    id       INT NOT NULL,
    name     VARCHAR(30),
    location VARCHAR(30) DEFAULT 'Mumbai'
);
INSERT INTO member (id, name) VALUES (1, 'Asha');          -- gets Mumbai

ALTER TABLE member ALTER COLUMN location DROP DEFAULT;

INSERT INTO member VALUES (2, 'Ravi', 'Chennai');          -- explicit value
INSERT INTO member VALUES (3, 'Neha', NULL);               -- stored as NULL
INSERT INTO member (id, name) VALUES (4, 'Karan');         -- no default now: NULL

SELECT * FROM member ORDER BY id;
--  id | name  | location
-- ----+-------+----------
--   1 | Asha  | Mumbai
--   2 | Ravi  | Chennai
--   3 | Neha  |
--   4 | Karan |
```

## Adding a default later, and function defaults (my addition)
```sql
DROP TABLE IF EXISTS member CASCADE;
CREATE TABLE member (
    id        INT PRIMARY KEY,
    name      VARCHAR(30),
    status    VARCHAR(10),
    joined_on DATE DEFAULT CURRENT_DATE           -- a function as default
);
ALTER TABLE member ALTER COLUMN status SET DEFAULT 'active';

INSERT INTO member (id, name) VALUES (1, 'Asha');
SELECT name, status, joined_on = CURRENT_DATE AS joined_today FROM member;
--  name | status | joined_today
-- ------+--------+--------------
--  Asha | active | t
```

| Database | Add default to existing column | Drop default |
|---|---|---|
| PostgreSQL | `ALTER COLUMN c SET DEFAULT v` | `ALTER COLUMN c DROP DEFAULT` |
| MySQL | `ALTER COLUMN c SET DEFAULT v` | `ALTER COLUMN c DROP DEFAULT` |
| SQL Server | `ADD CONSTRAINT df_c DEFAULT v FOR c` | `DROP CONSTRAINT df_c` |

```sql
-- no-run
-- SQL Server: defaults are named constraints
ALTER TABLE member ADD CONSTRAINT df_location DEFAULT 'Mumbai' FOR location;
ALTER TABLE member DROP CONSTRAINT df_location;
```

## In short
DEFAULT does not block anything; it fills a value only when the column is **left out** (or written as `DEFAULT`).

---
← [CHECK Constraint](07-check-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Banking Database](09-mini-project-banking-database.md) →
