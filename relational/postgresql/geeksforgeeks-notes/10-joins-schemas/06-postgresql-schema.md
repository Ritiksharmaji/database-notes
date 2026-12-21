# PostgreSQL Schema
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


A **schema** is a **named container inside a database** that holds tables, views, indexes, sequences, functions, types and so on. Think of it as a **folder**.

Why use schemas:
- **Group** related objects in one **namespace** (`sales.orders`, `hr.employees`).
- The same table name can live in two schemas without a clash (`sales.orders` vs `archive.orders`).
- **Permissions** can be given per schema (for example, the accounts team can use only `finance`).

## Where schemas sit (Postgres hierarchy)

```
 Cluster (one running Postgres server)
 ├── Roles (users/groups)  -- cluster-wide, shared by all databases
 ├── Database: college
 │   ├── Schema: public        (default, made for you)
 │   │   └── table: notices
 │   ├── Schema: academics
 │   │   ├── table: students
 │   │   └── table: courses
 │   ├── Schema: finance
 │   │   └── table: fees
 │   └── Schema: pg_catalog    (system tables, always searched)
 └── Database: postgres
     └── Schema: public ...
```

- A query can use tables from **different schemas of the same database** in one statement.
- It **cannot** directly join tables from **two different databases** (that needs extensions like `postgres_fdw` or `dblink`) (my addition).
- Full name of a table: `database.schema.table`, but in practice you write `schema.table`.

## Syntax

```sql
-- no-run
-- syntax templates
CREATE SCHEMA schema_name;                                   -- make a schema
CREATE TABLE schema_name.table_name (column_name data_type); -- table inside it
DROP SCHEMA schema_name;                                     -- remove (must be empty)
DROP SCHEMA schema_name CASCADE;                             -- remove with everything inside
```

| Word | Meaning |
|---|---|
| `schema_name` | Name of the schema |
| `table_name` | A table created inside that schema |
| `CASCADE` | Also drop everything the schema contains |

## Examples 1 to 4: create, add a table, read, drop

```sql
DROP SCHEMA IF EXISTS shop CASCADE;

-- Example 1: create a schema
CREATE SCHEMA shop;

-- Example 2: a table inside it (schema-qualified name)
CREATE TABLE shop.orders (
    order_id      INT PRIMARY KEY,
    customer_name VARCHAR(50),
    amount        NUMERIC
);
INSERT INTO shop.orders VALUES
    (101, 'Asha', 1200),
    (102, 'Ravi',  850),
    (103, 'Neha', 2300);

-- Example 3: read it, again with the schema prefix
SELECT * FROM shop.orders ORDER BY order_id;
-- result:
--  order_id | customer_name | amount
-- ----------+---------------+--------
--       101 | Asha          |   1200
--       102 | Ravi          |    850
--       103 | Neha          |   2300

-- Example 4: drop the schema and the table inside
DROP SCHEMA shop CASCADE;
-- NOTICE:  drop cascades to table shop.orders

SELECT count(*) AS shop_schemas FROM pg_namespace WHERE nspname = 'shop';
-- result: 0
```

Without `CASCADE`, Example 4 would fail because the schema is not empty (shown in the DROP SCHEMA topic).

## The `public` schema (my addition, Postgres angle)

- Every new database has a schema named **`public`**. If you create a table without a schema name, it usually lands there.
- Since **PostgreSQL 15**, `public` is owned by the role **`pg_database_owner`** (= whoever owns the database), and ordinary users **can no longer create** objects in it by default. They can still **use** (read through) it. Older versions let everyone create there.
- You may drop or rename `public`; it is just a normal schema made for convenience.

```sql
SELECT n.nspname AS schema,
       pg_get_userbyid(n.nspowner) AS owner,
       has_schema_privilege('public', n.oid, 'USAGE')  AS everyone_can_use,
       has_schema_privilege('public', n.oid, 'CREATE') AS everyone_can_create
FROM pg_namespace n
WHERE n.nspname = 'public';
-- result:
--  schema |       owner       | everyone_can_use | everyone_can_create
-- --------+-------------------+------------------+---------------------
--  public | pg_database_owner | t                | f
```

Here `has_schema_privilege('public', ...)` asks about the special pseudo-role **PUBLIC** (= every role).

## search_path: how Postgres finds an unqualified name (my addition)

When you write `SELECT * FROM orders` with **no** schema, Postgres looks through the **`search_path`**, a list of schemas, **in order**, and uses the first `orders` it finds.

- Default: `"$user", public`. `"$user"` means "a schema with the same name as my role, if it exists".
- `pg_catalog` (system objects) is always searched first, even though it is not shown.
- New objects created without a schema go into the **first schema in the path that exists** (this is `current_schema()`).
- `SET search_path TO ...` changes it for the current session. `ALTER ROLE ... SET search_path` or `ALTER DATABASE ... SET search_path` make it the default for new sessions.

```sql
DROP SCHEMA IF EXISTS term1 CASCADE;
DROP SCHEMA IF EXISTS term2 CASCADE;
CREATE SCHEMA term1;
CREATE SCHEMA term2;
CREATE TABLE term1.timetable (subject TEXT);
CREATE TABLE term2.timetable (subject TEXT);
INSERT INTO term1.timetable VALUES ('Maths');
INSERT INTO term2.timetable VALUES ('Physics');

SHOW search_path;
-- result: "$user", public

SET search_path TO term1, public;
SELECT current_schema(), subject FROM timetable;      -- finds term1.timetable
-- result:
--  current_schema | subject
-- ----------------+---------
--  term1          | Maths

SET search_path TO term2, term1, public;
SELECT subject FROM timetable;                         -- term2 comes first now
-- result: Physics

CREATE TABLE notes_tmp (x INT);                        -- lands in term2 (first in path)
SELECT schemaname FROM pg_tables WHERE tablename = 'notes_tmp';
-- result: term2

RESET search_path;                                     -- back to the default
DROP SCHEMA term1 CASCADE;
DROP SCHEMA term2 CASCADE;
```

Security tip (my addition): never put a schema that untrusted users can write to **before** your own schemas in `search_path`. They could create a fake table or function with the same name and your queries would use it. Functions marked `SECURITY DEFINER` should always set their own `search_path`.

## Listing schemas: `\dn` (my addition)

In psql:

| Command | Shows |
|---|---|
| `\dn` | All user schemas with owner |
| `\dn+` | Same plus access privileges and description |
| `\dn pattern` | Only schemas matching the pattern, e.g. `\dn hr*` |
| `\dt schema.*` | Tables inside one schema |
| `\dt *.*` | Tables in all schemas (including system ones) |

```sql
DROP SCHEMA IF EXISTS lab_a CASCADE;
DROP SCHEMA IF EXISTS lab_b CASCADE;
CREATE SCHEMA lab_a;
CREATE SCHEMA lab_b;
CREATE TABLE lab_a.kits (kit TEXT);

\dn lab_*
-- result:
--    List of schemas
--  Name  | Owner
-- -------+-------
--  lab_a | apple
--  lab_b | apple
-- (Owner is the role that ran CREATE SCHEMA; yours will differ.)

\dt lab_a.*
-- result:
--         List of relations
--  Schema | Name | Type  | Owner
-- --------+------+-------+-------
--  lab_a  | kits | table | apple

-- Same information with plain SQL (works in any client):
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name LIKE 'lab\_%'
ORDER BY schema_name;
-- result: lab_a, lab_b

DROP SCHEMA lab_a CASCADE;
DROP SCHEMA lab_b;
```

**In short:** a schema is a folder inside a database; write `schema.table`, or let `search_path` find it; `public` is the default folder.

---

---
← [SELF JOIN](05-self-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [CREATE SCHEMA](07-create-schema.md) →
