# UNIQUE Constraint
> Part of **Constraints** (GeeksforGeeks PostgreSQL tutorial, section 9). Notes are in my own words.


A **UNIQUE** constraint says no two rows may have the same value in a column (or the same **combination** in a group of columns).

Differences from PRIMARY KEY:

| | PRIMARY KEY | UNIQUE |
|---|---|---|
| How many per table | One | Many |
| NULL allowed? | No | **Yes** (and by default several NULLs are allowed) |
| Index created | Yes, `<table>_pkey` | Yes, `<table>_<col>_key` |
| Can be target of a FOREIGN KEY | Yes | Yes |

What it does:
- Stops duplicate values in one or more columns.
- Keeps "natural" identifiers (email, username, roll number) clean.
- Can be declared in `CREATE TABLE` or added later with `ALTER TABLE`.

## Syntax

```sql
-- no-run
-- syntax template
CREATE TABLE table_name (
    column1 data_type UNIQUE,                         -- inline
    column2 data_type,
    column3 data_type,
    CONSTRAINT constraint_name UNIQUE (column2, column3)   -- table-level, combination
);

ALTER TABLE table_name
ADD CONSTRAINT constraint_name UNIQUE (column_name);
```

## Example 1 and 2: UNIQUE at CREATE time, then a duplicate

```sql
DROP TABLE IF EXISTS app_users CASCADE;

CREATE TABLE app_users (
    user_id  INT PRIMARY KEY,
    username VARCHAR(30),
    CONSTRAINT uq_username UNIQUE (username)
);

-- Example 1: two different usernames, both go in
INSERT INTO app_users VALUES (1, 'asha_k'), (2, 'ravi99');

-- Example 2: 'asha_k' is taken
DO $$
BEGIN
    INSERT INTO app_users VALUES (3, 'asha_k');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "uq_username"

SELECT * FROM app_users ORDER BY user_id;
-- result:
--  user_id | username
-- ---------+----------
--        1 | asha_k
--        2 | ravi99
```

## Example 3 and 4: add UNIQUE later, then a duplicate

```sql
DROP TABLE IF EXISTS vendors CASCADE;

CREATE TABLE vendors (
    vendor_id   INT PRIMARY KEY,
    vendor_name VARCHAR(50),
    email       VARCHAR(80)
);
INSERT INTO vendors VALUES (1, 'Fresh Farms', 'orders@freshfarms.test');

-- Example 3
ALTER TABLE vendors ADD CONSTRAINT uq_vendor_email UNIQUE (email);

-- Example 4
DO $$
BEGIN
    INSERT INTO vendors VALUES (2, 'Green Basket', 'orders@freshfarms.test');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "uq_vendor_email"
```

## NULLs in a UNIQUE column (my addition)

By default NULLs are **not equal to each other**, so many NULLs are allowed. Since PostgreSQL 15 you can say **`UNIQUE NULLS NOT DISTINCT`** to allow at most one NULL.

```sql
DROP TABLE IF EXISTS phones_a CASCADE;
DROP TABLE IF EXISTS phones_b CASCADE;

CREATE TABLE phones_a (name TEXT, phone TEXT UNIQUE);
CREATE TABLE phones_b (name TEXT, phone TEXT UNIQUE NULLS NOT DISTINCT);

INSERT INTO phones_a VALUES ('Asha', NULL), ('Ravi', NULL);   -- both accepted
SELECT count(*) AS rows_a FROM phones_a;
-- result: 2

INSERT INTO phones_b VALUES ('Asha', NULL);
DO $$
BEGIN
    INSERT INTO phones_b VALUES ('Ravi', NULL);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "phones_b_phone_key"
```

## Multi-column UNIQUE (my addition)

```sql
DROP TABLE IF EXISTS timetable CASCADE;
CREATE TABLE timetable (
    room    TEXT,
    day     TEXT,
    period  INT,
    subject TEXT,
    UNIQUE (room, day, period)          -- one class per room per period
);
INSERT INTO timetable VALUES
    ('R1', 'Mon', 1, 'DBMS'),
    ('R1', 'Mon', 2, 'OS'),             -- same room/day, different period: OK
    ('R2', 'Mon', 1, 'Maths');          -- same day/period, different room: OK
SELECT count(*) FROM timetable;
-- result: 3
```

**In short:** UNIQUE = "no repeats", many per table, NULLs allowed unless you add `NOT NULL` or `NULLS NOT DISTINCT`.

---

---
← [CHECK Constraint](03-check-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [NOT NULL Constraint](05-not-null-constraint.md) →
