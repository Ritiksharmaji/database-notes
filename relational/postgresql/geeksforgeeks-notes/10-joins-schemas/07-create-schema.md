# CREATE SCHEMA
> Part of **Joins and Schemas** (GeeksforGeeks PostgreSQL tutorial, section 10). Notes are in my own words.


`CREATE SCHEMA` makes a new schema **in the database you are connected to**. It gives related objects their own namespace.

## Syntax

```sql
-- no-run
-- syntax templates
CREATE SCHEMA schema_name;
CREATE SCHEMA schema_name AUTHORIZATION role_name;     -- owner is role_name
CREATE SCHEMA AUTHORIZATION role_name;                 -- schema named after the role (my addition)
CREATE SCHEMA IF NOT EXISTS schema_name;               -- no error if it exists (my addition)
```

| Part | Meaning |
|---|---|
| `schema_name` | Name of the new schema (must not start with `pg_`) |
| `role_name` | The role that will **own** the schema |

Who may run it: a role with the **CREATE** privilege on the current database (database owners and superusers have it). To give the schema to another role with `AUTHORIZATION`, you must be a **member** of that role (or superuser).

## Examples 1 to 3: create, add a table, read

```sql
DROP SCHEMA IF EXISTS admissions CASCADE;

-- Example 1
CREATE SCHEMA admissions;

-- Example 2
CREATE TABLE admissions.applicants (
    applicant_id INT PRIMARY KEY,
    full_name    VARCHAR(50),
    city         VARCHAR(50)
);
INSERT INTO admissions.applicants VALUES
    (101, 'Asha Patil',  'Pune'),
    (102, 'Ravi Verma',  'Indore'),
    (103, 'Neha Sharma', 'Jaipur');

-- Example 3
SELECT * FROM admissions.applicants ORDER BY applicant_id;
-- result:
--  applicant_id |  full_name  |  city
-- --------------+-------------+--------
--           101 | Asha Patil  | Pune
--           102 | Ravi Verma  | Indore
--           103 | Neha Sharma | Jaipur

-- IF NOT EXISTS (my addition): just a notice, no error
CREATE SCHEMA IF NOT EXISTS admissions;
-- NOTICE:  schema "admissions" already exists, skipping

DROP SCHEMA admissions CASCADE;
```

## Example 4: CREATE SCHEMA ... AUTHORIZATION

The owner of a schema can create, alter and drop objects in it and can grant access to others. I use a throwaway role (roles are cluster-wide, so the block cleans it up).

```sql
DROP SCHEMA IF EXISTS hr CASCADE;
DROP ROLE IF EXISTS pgnotes_role_hr_lead;

CREATE ROLE pgnotes_role_hr_lead;                    -- no login, just an owner
CREATE SCHEMA hr AUTHORIZATION pgnotes_role_hr_lead;

SELECT nspname AS schema, pg_get_userbyid(nspowner) AS owner
FROM pg_namespace WHERE nspname = 'hr';
-- result:
--  schema |        owner
-- --------+----------------------
--  hr     | pgnotes_role_hr_lead

-- Short form: schema named after the role
CREATE SCHEMA AUTHORIZATION pgnotes_role_hr_lead;
SELECT nspname FROM pg_namespace WHERE nspname LIKE 'pgnotes_role_%';
-- result: pgnotes_role_hr_lead

-- clean up (schemas first, then the role)
DROP SCHEMA hr CASCADE;
DROP SCHEMA pgnotes_role_hr_lead CASCADE;
DROP ROLE pgnotes_role_hr_lead;
```

Note: a schema named after your role is picked up automatically by the `"$user"` entry of the default `search_path` (my addition).

## Create a schema and its objects in one statement (my addition)

`CREATE SCHEMA` can contain `CREATE TABLE`, `CREATE VIEW`, `CREATE INDEX`, `CREATE SEQUENCE`, `CREATE TRIGGER` and `GRANT` sub-commands. They are created inside the new schema.

```sql
DROP SCHEMA IF EXISTS sports CASCADE;

CREATE SCHEMA sports
    CREATE TABLE teams (team TEXT PRIMARY KEY, captain TEXT)
    CREATE VIEW captains AS SELECT captain FROM teams;

INSERT INTO sports.teams VALUES ('Cricket', 'Karan'), ('Football', 'Asha');
SELECT * FROM sports.captains ORDER BY captain;
-- result: Asha, Karan

DROP SCHEMA sports CASCADE;
```

**In short:** `CREATE SCHEMA name [AUTHORIZATION owner]` makes a new folder in the current database.

---

---
← [PostgreSQL Schema](06-postgresql-schema.md) | [Section overview](README.md) · [Quick view](notes.md) | [DROP SCHEMA](08-drop-schema.md) →
