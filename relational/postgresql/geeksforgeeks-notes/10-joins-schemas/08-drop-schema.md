# DROP SCHEMA
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


`DROP SCHEMA` removes a schema. By default it works **only if the schema is empty**. Three behaviours:
- **Default / RESTRICT**: refuse if anything is inside (protects you from deleting by accident).
- **CASCADE**: drop the schema **and everything inside it** (and anything elsewhere that depends on those objects, such as views or foreign keys in other schemas).

## Syntax

```sql
-- no-run
-- syntax templates
DROP SCHEMA schema_name;               -- empty schemas only (same as RESTRICT)
DROP SCHEMA schema_name CASCADE;       -- schema + all its objects
DROP SCHEMA schema_name RESTRICT;      -- explicit "only if empty"
DROP SCHEMA IF EXISTS schema_name;     -- no error if missing (my addition)
DROP SCHEMA s1, s2, s3 CASCADE;        -- several at once (my addition)
```

| Option | Meaning |
|---|---|
| `schema_name` | Schema to remove |
| `CASCADE` | Also remove all contained objects |
| `RESTRICT` | Refuse if it contains anything (this is the default) |

Only the **owner** of the schema (or a superuser) can drop it.

## Examples 1 to 4

```sql
DROP SCHEMA IF EXISTS canteen CASCADE;
DROP SCHEMA IF EXISTS sports_club CASCADE;

-- setup: one empty schema, one with a table
CREATE SCHEMA sports_club;
CREATE SCHEMA canteen;
CREATE TABLE canteen.menu (item TEXT PRIMARY KEY, price INT);

-- Example 1: empty schema drops fine
DROP SCHEMA sports_club;

-- Example 2: non-empty schema, no option -> error
DO $$
BEGIN
    DROP SCHEMA canteen;
EXCEPTION WHEN dependent_objects_still_exist THEN
    RAISE NOTICE '%', SQLERRM;
END $$;
-- NOTICE:  cannot drop schema canteen because other objects depend on it

-- Example 4: RESTRICT -> same error, schema untouched
DO $$
BEGIN
    DROP SCHEMA canteen RESTRICT;
EXCEPTION WHEN dependent_objects_still_exist THEN
    RAISE NOTICE 'RESTRICT: %', SQLERRM;
END $$;
-- NOTICE:  RESTRICT: cannot drop schema canteen because other objects depend on it

-- Example 3: CASCADE removes the schema and the menu table
DROP SCHEMA canteen CASCADE;
-- NOTICE:  drop cascades to table canteen.menu

SELECT count(*) AS left_over
FROM pg_namespace WHERE nspname IN ('canteen', 'sports_club');
-- result: 0
```

In psql (outside the `DO` wrapper) Example 2 prints:

```
ERROR:  cannot drop schema canteen because other objects depend on it
DETAIL:  table canteen.menu depends on schema canteen
HINT:  Use DROP ... CASCADE to drop the dependent objects too.
```

(my addition) `DROP SCHEMA` is **transactional** in Postgres. Inside `BEGIN ... ROLLBACK` you can drop with CASCADE and undo it.

**In short:** `DROP SCHEMA` refuses non-empty schemas unless you say `CASCADE`; `RESTRICT` makes that safety explicit.

---

---
← [CREATE SCHEMA](07-create-schema.md) | [Section overview](README.md) · [Quick view](notes.md) | [ALTER SCHEMA](09-alter-schema.md) →
