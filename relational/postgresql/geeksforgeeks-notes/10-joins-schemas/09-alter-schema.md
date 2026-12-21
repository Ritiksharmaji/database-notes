# ALTER SCHEMA
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


`ALTER SCHEMA` changes a schema's **name** or **owner** without touching the objects inside it.

What you can do:
- rename a schema,
- give it a new owner,
- change these properties without recreating anything,
- keep admin work simple.

## Syntax

```sql
-- no-run
-- syntax templates
ALTER SCHEMA old_schema_name RENAME TO new_schema_name;
ALTER SCHEMA schema_name OWNER TO new_owner;      -- new_owner can be CURRENT_USER / CURRENT_ROLE / SESSION_USER
```

| Part | Meaning |
|---|---|
| `old_schema_name` | Current name |
| `new_schema_name` | New name |
| `schema_name` | Schema whose owner changes |
| `new_owner` | Role that becomes the owner |

Privileges needed: to **rename**, you must own the schema and have CREATE on the database. To **change owner**, you must own the schema, be a member of the new owner role, and that role needs CREATE on the database (superusers skip all of this).

## Examples 1 to 4

```sql
DROP SCHEMA IF EXISTS store CASCADE;
DROP SCHEMA IF EXISTS sales CASCADE;
DROP ROLE IF EXISTS pgnotes_role_store_admin;

CREATE SCHEMA sales;
CREATE TABLE sales.invoices (invoice_id INT PRIMARY KEY, amount NUMERIC);
INSERT INTO sales.invoices VALUES (1, 500);

-- Example 1: rename sales -> store
ALTER SCHEMA sales RENAME TO store;

-- Example 2: check the list of schemas
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name IN ('sales', 'store');
-- result: store         (sales is gone)

SELECT * FROM store.invoices;           -- the table moved with the schema
-- result:
--  invoice_id | amount
-- ------------+--------
--           1 |    500

-- Example 3: change the owner (throwaway role)
CREATE ROLE pgnotes_role_store_admin;
ALTER SCHEMA store OWNER TO pgnotes_role_store_admin;
SELECT nspname, pg_get_userbyid(nspowner) AS owner FROM pg_namespace WHERE nspname = 'store';
-- result:
--  nspname |          owner
-- ---------+--------------------------
--  store   | pgnotes_role_store_admin

-- Example 4: the renamed schema still holds new objects
CREATE TABLE store.products (
    product_id INT PRIMARY KEY,
    name       TEXT,
    price      NUMERIC
);
INSERT INTO store.products VALUES (1, 'Notebook', 60);
SELECT count(*) FROM store.products;
-- result: 1

-- clean up
ALTER SCHEMA store OWNER TO CURRENT_USER;
DROP SCHEMA store CASCADE;
DROP ROLE pgnotes_role_store_admin;
```

Note (my addition): changing a schema's owner does **not** change the owners of the tables inside it. Each table keeps its own owner. Also, renaming a schema breaks any SQL text that hard-codes the old name (app queries, `search_path` settings), but views and foreign keys keep working because Postgres stores them by internal id (OID), not by name.

**In short:** `ALTER SCHEMA ... RENAME TO` and `ALTER SCHEMA ... OWNER TO` change the folder's label and owner; the contents stay as they are.

---

---
← [DROP SCHEMA](08-drop-schema.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Multi-schema College Database](10-mini-project-multi-schema-college-database.md) →
