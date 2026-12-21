# ALTER TABLE
> Part of **Table Management** (GeeksforGeeks PostgreSQL tutorial, section 3). Notes are in my own words.

`ALTER TABLE` changes the **structure** of an existing table and **keeps its data**:
- add, change, drop or rename **columns**, or rename the **table**;
- add or remove **constraints** (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`).

## Syntax
```sql
-- no-run
ALTER TABLE table_name action;
```
| Part | Meaning |
|---|---|
| `table_name` | the existing table |
| `action` | what to do: `ADD COLUMN`, `DROP COLUMN`, `ALTER COLUMN`, `RENAME COLUMN`, `RENAME TO`, `ADD CONSTRAINT`, `DROP CONSTRAINT`, ... |

## The six examples in one block
Start from a small `staff` table, then change it step by step.
```sql
DROP TABLE IF EXISTS staff, staff_members CASCADE;
CREATE TABLE staff (
  staff_id   int PRIMARY KEY,
  first_name varchar(50) NOT NULL,
  dept       varchar(50),
  salary     numeric(10,2)
);
INSERT INTO staff VALUES (1, 'Asha', 'HR', 42000), (2, 'Ravi', 'Finance', 58000), (3, 'Neha', 'IT', 71000);

ALTER TABLE staff ADD COLUMN email varchar(100);                    -- 1. add a column (NULL in old rows)
ALTER TABLE staff RENAME COLUMN dept TO department;                 -- 2. rename a column
ALTER TABLE staff ALTER COLUMN first_name TYPE varchar(100);        -- 3. change a column's type
ALTER TABLE staff RENAME TO staff_members;                          -- 4. rename the table
ALTER TABLE staff_members ADD CONSTRAINT chk_min_salary CHECK (salary >= 30000);  -- 5. add a CHECK
ALTER TABLE staff_members DROP COLUMN email;                        -- 6. drop a column

SELECT column_name, data_type, character_maximum_length
FROM information_schema.columns
WHERE table_name = 'staff_members'
ORDER BY ordinal_position;
-- result:
--  column_name |     data_type     | character_maximum_length
-- -------------+-------------------+--------------------------
--  staff_id    | integer           |
--  first_name  | character varying |                      100
--  department  | character varying |                       50
--  salary      | numeric           |
```
Each statement answers `ALTER TABLE`. After step 5 the new rule is enforced:
```sql
-- no-run
INSERT INTO staff_members VALUES (4, 'Karan', 'IT', 25000);
-- ERROR:  new row for relation "staff_members" violates check constraint "chk_min_salary"
-- DETAIL:  Failing row contains (4, Karan, IT, 25000.00).
```

## More ALTER TABLE actions (my addition)
Several actions can go into **one** `ALTER TABLE`, separated by commas.
```sql
DROP TABLE IF EXISTS products CASCADE;
CREATE TABLE products (
  sku    text,
  title  text,
  price  text,          -- stored as text by mistake
  stock  int
);
INSERT INTO products VALUES ('P1', 'Pen', '20', 100), ('P2', 'Notebook', '55.50', 40);

ALTER TABLE products
  ADD COLUMN category text DEFAULT 'stationery',                    -- old rows get the default
  ALTER COLUMN price TYPE numeric(8,2) USING price::numeric,        -- USING converts old values
  ALTER COLUMN title SET NOT NULL,
  ALTER COLUMN stock SET DEFAULT 0,
  ADD CONSTRAINT products_pkey PRIMARY KEY (sku);

ALTER TABLE products ALTER COLUMN category DROP DEFAULT;
ALTER TABLE products ADD CONSTRAINT price_positive CHECK (price > 0);
ALTER TABLE products DROP CONSTRAINT price_positive;
ALTER TABLE IF EXISTS no_such_table ADD COLUMN x int;   -- NOTICE: relation "no_such_table" does not exist, skipping

SELECT * FROM products ORDER BY sku;
-- result:
--  sku |  title   | price | stock |  category
-- -----+----------+-------+-------+------------
--  P1  | Pen      | 20.00 |   100 | stationery
--  P2  | Notebook | 55.50 |    40 | stationery
```
Errors I hit (real messages):
```sql
-- no-run
ALTER TABLE products ALTER COLUMN title TYPE int;
-- ERROR:  column "title" cannot be cast automatically to type integer
-- HINT:  You might need to specify "USING title::integer".

ALTER TABLE products ADD CONSTRAINT stock_big CHECK (stock > 50);
-- ERROR:  check constraint "stock_big" of relation "products" is violated by some row
--   (existing rows are checked; add NOT VALID to skip old rows)
```

| Action | Statement |
|---|---|
| add column | `ADD COLUMN c type [constraint]` |
| drop column | `DROP COLUMN c [CASCADE]` |
| rename column | `RENAME COLUMN a TO b` |
| change type | `ALTER COLUMN c TYPE t [USING expr]` |
| set / drop default | `ALTER COLUMN c SET DEFAULT v` / `DROP DEFAULT` |
| set / drop not null | `ALTER COLUMN c SET NOT NULL` / `DROP NOT NULL` |
| add constraint | `ADD CONSTRAINT name CHECK/UNIQUE/PRIMARY KEY/FOREIGN KEY ...` |
| drop constraint | `DROP CONSTRAINT name` |
| rename table | `RENAME TO new_name` |
| move to schema | `SET SCHEMA s` |

## One line to remember
**`ALTER TABLE t ADD/DROP/RENAME COLUMN`, `ALTER COLUMN ... TYPE/SET DEFAULT/SET NOT NULL`, `ADD/DROP CONSTRAINT`, `RENAME TO` – the data stays.**

---
← [CREATE TABLE](01-create-table.md) | [Section overview](README.md) · [Quick view](notes.md) | [DROP TABLE](03-drop-table.md) →
