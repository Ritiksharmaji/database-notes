# Unique Index
> Part of **SQL Indexes** (GeeksforGeeks SQL tutorial, section 11). Notes are in my own words.

A **unique index** makes sure no two rows have the same value (or the same **combination** of values) in the indexed columns. It protects **data integrity** and, like any index, also makes lookups faster.

```sql
-- no-run
CREATE UNIQUE INDEX index_name ON table_name (column1, column2, ..., columnN);
```

## Example 1 and 2: unique on one column, and on a combination
```sql
DROP TABLE IF EXISTS people CASCADE;
CREATE TABLE people (
    person_id INT PRIMARY KEY,
    name      TEXT,
    age       INT,
    city      TEXT,
    salary    INT
);
INSERT INTO people VALUES
 (1, 'Asha',  24, 'Pune',   50000),
 (2, 'Ravi',  31, 'Delhi',  42000),
 (3, 'Neha',  27, 'Mumbai', 50000),
 (4, 'Karan', 29, 'Jaipur', 61000);

-- 1) one column: no two people with the same name
CREATE UNIQUE INDEX uq_people_name ON people (name);

-- 2) a combination: the PAIR (city, age) must be unique;
--    the same city alone may repeat, the same age alone may repeat
CREATE UNIQUE INDEX uq_people_city_age ON people (city, age);

INSERT INTO people VALUES (5, 'Pooja', 24, 'Delhi', 47000);  -- OK: (Delhi, 24) is a new pair
SELECT count(*) FROM people;   -- result: 5
```

## Example 3: you cannot build a unique index on a column that already has duplicates
Asha and Neha both earn 50000, so this fails:

```sql
-- no-run
CREATE UNIQUE INDEX uq_people_salary ON people (salary);
-- ERROR:  could not create unique index "uq_people_salary"
-- DETAIL:  Key (salary)=(50000) is duplicated.
```

Fix the data first, then create the index.

## Example 4: check the indexes
```sql
DROP TABLE IF EXISTS people CASCADE;
CREATE TABLE people (person_id INT PRIMARY KEY, name TEXT, age INT, city TEXT, salary INT);
CREATE UNIQUE INDEX uq_people_name ON people (name);
CREATE UNIQUE INDEX uq_people_city_age ON people (city, age);

SELECT indexname, indexdef FROM pg_indexes
WHERE tablename = 'people' ORDER BY indexname;
-- result:
--      indexname      |                                    indexdef
-- --------------------+---------------------------------------------------------------------------------
--  people_pkey        | CREATE UNIQUE INDEX people_pkey ON public.people USING btree (person_id)
--  uq_people_city_age | CREATE UNIQUE INDEX uq_people_city_age ON public.people USING btree (city, age)
--  uq_people_name     | CREATE UNIQUE INDEX uq_people_name ON public.people USING btree (name)
```

(MySQL: `SHOW INDEX FROM people;`)

## Example 5: an UPDATE that would create a duplicate is also rejected
```sql
-- no-run
-- table people, with a unique index on city
CREATE UNIQUE INDEX uq_people_city ON people (city);
UPDATE people SET city = 'Delhi' WHERE city = 'Mumbai';
-- ERROR:  duplicate key value violates unique constraint "uq_people_city"
-- DETAIL:  Key (city)=(Delhi) already exists.
```

A unique index checks **every** write: INSERT and UPDATE.

## NULLs and unique indexes (my addition)
By default, PostgreSQL treats every NULL as **different**, so many rows can have NULL in a unique column. From PostgreSQL 15 you can say `NULLS NOT DISTINCT` to allow only one NULL.

```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (id INT PRIMARY KEY, phone TEXT);
CREATE UNIQUE INDEX uq_contacts_phone ON contacts (phone);

INSERT INTO contacts VALUES (1, NULL), (2, NULL), (3, '98765');   -- two NULLs are fine
SELECT count(*) FROM contacts WHERE phone IS NULL;                 -- result: 2

DROP INDEX uq_contacts_phone;
DELETE FROM contacts WHERE id = 2;
CREATE UNIQUE INDEX uq_contacts_phone ON contacts (phone) NULLS NOT DISTINCT;
-- now a second NULL is rejected:
-- INSERT INTO contacts VALUES (2, NULL);
-- ERROR:  duplicate key value violates unique constraint "uq_contacts_phone"
-- DETAIL:  Key (phone)=(null) already exists.
```

## UNIQUE constraint vs unique index (my addition)
| | `UNIQUE` constraint | `CREATE UNIQUE INDEX` |
|---|---|---|
| Written in | `CREATE TABLE` / `ALTER TABLE ... ADD CONSTRAINT` | separate statement |
| Index created? | yes, automatically | yes, it *is* the index |
| Can be a foreign key target | yes | yes (if on plain columns, no WHERE) |
| Partial (`WHERE`) or expression (`lower(email)`) | no | yes |

Rule of thumb: use a **constraint** to express a business rule; use a **unique index** when you need extras like `WHERE` or expressions.

---
← [Viewing / Showing Indexes](04-viewing-showing-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dropping an Index (DROP INDEX)](06-dropping-an-index.md) →
