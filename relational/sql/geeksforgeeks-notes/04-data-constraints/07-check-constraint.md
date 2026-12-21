# CHECK Constraint
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

A **CHECK** constraint holds a **condition** (a true/false test). A row is accepted only if the condition is **not false**.

Key points:
- Define it in `CREATE TABLE` or add it later with `ALTER TABLE`.
- Works **together with** PRIMARY KEY, FOREIGN KEY, NOT NULL, etc.
- Can look at **one column** or at **several columns of the same row**.
- **(my addition)** If the condition gives `NULL` (because a value is NULL), the row is **accepted**. Add NOT NULL if you need a value.

## Syntax
```sql
-- no-run
-- column level
CREATE TABLE table_name (
    col data_type CHECK (condition)
);

-- table level (can use several columns)
CREATE TABLE table_name (
    col1 data_type,
    col2 data_type,
    CHECK (condition using col1 and col2)
);

-- existing table, with a name
ALTER TABLE table_name ADD CONSTRAINT constraint_name CHECK (condition);
```

## Intro example: salary range, and a multi-row insert fails as a whole
```sql
DROP TABLE IF EXISTS staff CASCADE;
CREATE TABLE staff (
    staff_id  INT PRIMARY KEY,
    full_name VARCHAR(40),
    salary    NUMERIC(10,2) CHECK (salary > 0 AND salary <= 50000)
);
INSERT INTO staff VALUES (1, 'Asha', 32000), (2, 'Ravi', 48000);

-- one bad row inside a 3-row insert: the WHOLE statement is cancelled
DO $$
BEGIN
    INSERT INTO staff VALUES (3, 'Neha', 30000),
                             (4, 'Karan', -100),
                             (5, 'Meera', 75000);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "staff" violates check constraint "staff_salary_check"

SELECT count(*) FROM staff;     -- Neha was NOT added either
-- result: 2
```

## Example 1: single-column check (age 18 to 120)
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(40),
    age         INT CHECK (age >= 18 AND age <= 120)
);
INSERT INTO customers VALUES (1, 'Ravi', 25);
INSERT INTO customers VALUES (2, 'Neha', NULL);   -- (my addition) NULL passes the check

DO $$
BEGIN
    INSERT INTO customers VALUES (3, 'Kid', 15);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "customers" violates check constraint "customers_age_check"
```

Real error (tested by hand):
```sql
-- no-run
INSERT INTO customers VALUES (3, 'Kid', 15);
-- ERROR:  new row for relation "customers" violates check constraint "customers_age_check"
-- DETAIL:  Failing row contains (3, Kid, 15).
```

## Example 2: multi-column (row-level) check
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    name        VARCHAR(40),
    age         INT,
    salary      NUMERIC(10,2),
    CHECK (age >= 18 AND salary > 0)
);
INSERT INTO employee VALUES (1, 'Asha', 26, 40000), (2, 'Karan', 35, 65000);

DO $$
BEGIN
    INSERT INTO employee VALUES (3, 'Intern', 16, 8000);
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "employee" violates check constraint "employee_check"
```

## Example 3: add a named check later, then drop it
```sql
DROP TABLE IF EXISTS employee CASCADE;
CREATE TABLE employee (employee_id INT PRIMARY KEY, name VARCHAR(40), salary NUMERIC(10,2));
INSERT INTO employee VALUES (1, 'Asha', 40000), (2, 'Ravi', 35000);

ALTER TABLE employee ADD CONSTRAINT chk_salary CHECK (salary >= 30000);

DO $$
BEGIN
    UPDATE employee SET salary = 20000 WHERE employee_id = 2;
EXCEPTION WHEN check_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  new row for relation "employee" violates check constraint "chk_salary"

-- (my addition) remove it again
ALTER TABLE employee DROP CONSTRAINT chk_salary;
UPDATE employee SET salary = 20000 WHERE employee_id = 2;
SELECT salary FROM employee WHERE employee_id = 2;
-- result: 20000.00
```

**(my addition)** In PostgreSQL, `ADD CONSTRAINT ... CHECK` first tests all **existing rows**; if one fails, the ALTER fails. Add `NOT VALID` to skip old rows and check only new ones.

## In short
CHECK = "the value must pass this test". Name it when you add it, so errors and DROP are easy.

---
← [Alternate Key](06-alternate-key.md) | [Section overview](README.md) · [Quick view](notes.md) | [DEFAULT Constraint](08-default-constraint.md) →
