# PRIMARY KEY Constraint
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

A **primary key (PK)** is the column (or group of columns) that **uniquely identifies every row**.

Rules:
- **No duplicates** – two rows can never have the same PK value.
- **No NULLs** – every row must have a PK value.
- **Only one PK per table** – but that one PK may contain **several columns**.
- The database **automatically builds a unique index** on the PK, so searching by PK is fast.

## Types of primary key
| Type | Columns | Example |
|---|---|---|
| **Simple** | one column | `account_no` |
| **Composite** | two or more columns | `(order_id, product_id)` |

## Syntax
```sql
-- no-run
-- 1) column level (simple key only)
CREATE TABLE table_name (
    col1 data_type PRIMARY KEY,
    col2 data_type
);

-- 2) table level (works for simple and composite keys)
CREATE TABLE table_name (
    col1 data_type,
    col2 data_type,
    PRIMARY KEY (col1, col2)
);

-- 3) on an existing table, with a name for the constraint
ALTER TABLE table_name
    ADD CONSTRAINT constraint_name PRIMARY KEY (col1);
```

## Example 1: PK while creating the table, plus the two errors
```sql
DROP TABLE IF EXISTS persons CASCADE;
CREATE TABLE persons (
    person_id  INT PRIMARY KEY,
    last_name  VARCHAR(30) NOT NULL,
    first_name VARCHAR(30),
    age        INT
);

INSERT INTO persons VALUES (1, 'Sharma', 'Asha', 24);
INSERT INTO persons VALUES (2, 'Verma',  'Ravi', 29);

-- duplicate id
DO $$
BEGIN
    INSERT INTO persons VALUES (1, 'Gupta', 'Neha', 22);
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE 'Duplicate rejected: %', SQLERRM;
END $$;
-- NOTICE:  Duplicate rejected: duplicate key value violates unique constraint "persons_pkey"

-- NULL id
DO $$
BEGIN
    INSERT INTO persons VALUES (NULL, 'Mehta', 'Karan', 30);
EXCEPTION WHEN not_null_violation THEN
    RAISE NOTICE 'NULL rejected: %', SQLERRM;
END $$;
-- NOTICE:  NULL rejected: null value in column "person_id" of relation "persons" violates not-null constraint

SELECT * FROM persons ORDER BY person_id;
--  person_id | last_name | first_name | age
-- -----------+-----------+------------+-----
--          1 | Sharma    | Asha       |  24
--          2 | Verma     | Ravi       |  29
```

Real error text when not caught (tested by hand):
```sql
-- no-run
INSERT INTO persons VALUES (1, 'Gupta', 'Neha', 22);
-- ERROR:  duplicate key value violates unique constraint "persons_pkey"
-- DETAIL:  Key (person_id)=(1) already exists.
```
Notice the automatic name: PostgreSQL calls the PK constraint `<table>_pkey`.

## Example 2: Adding a named PK to an existing table
A table can have only one PK, so this works only on a table that does **not** already have one.
```sql
DROP TABLE IF EXISTS persons CASCADE;
CREATE TABLE persons (
    person_id  INT,
    last_name  VARCHAR(30),
    first_name VARCHAR(30)
);
INSERT INTO persons VALUES (1, 'Sharma', 'Asha'), (2, 'Verma', 'Ravi');

ALTER TABLE persons ADD CONSTRAINT pk_person PRIMARY KEY (person_id);

DO $$
BEGIN
    INSERT INTO persons VALUES (2, 'Gupta', 'Neha');
EXCEPTION WHEN unique_violation THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  duplicate key value violates unique constraint "pk_person"

-- (my addition) a second PK is not allowed
DO $$
BEGIN
    ALTER TABLE persons ADD CONSTRAINT pk_second PRIMARY KEY (last_name);
EXCEPTION WHEN invalid_table_definition THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  multiple primary keys for table "persons" are not allowed

-- (my addition) see the index the PK created
SELECT indexname FROM pg_indexes WHERE tablename = 'persons';
-- result: pk_person
```

## Benefits of a primary key
- **Fast lookup** – the automatic index makes `WHERE person_id = ...` quick.
- **Relationships** – a foreign key in another table points to it.
- **Clean data** – no duplicate or missing ids.

## In short
PK = NOT NULL + UNIQUE + only one per table + automatic index.

---
← [NOT NULL Constraint](01-not-null-constraint.md) | [Section overview](README.md) · [Quick view](notes.md) | [FOREIGN KEY Constraint](03-foreign-key-constraint.md) →
