# Joins and Schemas — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 10. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [PostgreSQL Joins (overview)](01-postgresql-joins.md) | INNER, LEFT, RIGHT, FULL, NATURAL, CROSS and SELF joins on one sample. |
| 02 | [LEFT JOIN](02-left-join.md) | All left rows plus matches; `WHERE right.key IS NULL` finds rows with no match. |
| 03 | [INNER JOIN](03-inner-join.md) | Only pairs that match on both sides; `JOIN` alone means INNER. |
| 04 | [FULL OUTER JOIN](04-full-outer-join.md) | Everything from both sides, matched where possible. |
| 05 | [SELF JOIN](05-self-join.md) | One table under two aliases (employee → manager); recursive CTE for all levels. |
| 06 | [PostgreSQL Schema](06-postgresql-schema.md) | A schema is a folder inside a database; `search_path` finds unqualified names. |
| 07 | [CREATE SCHEMA](07-create-schema.md) | Makes a new schema in the current database, optionally with an owner. |
| 08 | [DROP SCHEMA](08-drop-schema.md) | Refuses a non-empty schema unless you add `CASCADE`. |
| 09 | [ALTER SCHEMA](09-alter-schema.md) | Renames a schema or changes its owner; the contents stay. |
| 10 | [Mini project: Multi-schema College Database](10-mini-project-multi-schema-college-database.md) | One database, four department schemas, cross-schema joins and reports. |

## Joins: which rows survive

```
 INNER            LEFT             RIGHT            FULL
 ┌───┬─┬───┐      ┌───┬─┬───┐      ┌───┬─┬───┐      ┌───┬─┬───┐
 │   │█│   │      │███│█│   │      │   │█│███│      │███│█│███│
 └───┴─┴───┘      └───┴─┴───┘      └───┴─┴───┘      └───┴─┴───┘
```

| Join | Returns | Unmatched rows |
|---|---|---|
| `INNER JOIN` (`JOIN`) | matches in both | dropped |
| `LEFT [OUTER] JOIN` | all left + matches | right columns NULL |
| `RIGHT [OUTER] JOIN` | all right + matches | left columns NULL |
| `FULL [OUTER] JOIN` | all rows from both | NULL on the missing side |
| `NATURAL JOIN` | joins on all same-named columns | like INNER |
| `CROSS JOIN` | every pair | no condition |
| SELF JOIN | table with itself | depends on join type |

## Where schemas sit

```
 Cluster (one Postgres server)
 ├── Roles                 -- cluster-wide
 └── Database: college
     ├── Schema: public    -- default folder
     ├── Schema: academics -> tables, views, functions ...
     └── Schema: finance
```

Full name `database.schema.table`; in practice `schema.table`. One query can join schemas of the **same** database, not two databases (that needs `postgres_fdw` / `dblink`).

## Syntax cheat sheet (PostgreSQL)

```sql
-- no-run  (templates)
SELECT ... FROM a JOIN b ON a.id = b.a_id;                 -- INNER
SELECT ... FROM a JOIN b USING (student_id);               -- names the column, safer than NATURAL
SELECT ... FROM a LEFT JOIN b ON a.id = b.a_id
WHERE b.a_id IS NULL;                                      -- anti-join
SELECT ... FROM a FULL JOIN b ON a.id = b.a_id
WHERE a.id IS NULL OR b.id IS NULL;                        -- only the leftovers (test PKs)
SELECT ... FROM a JOIN b ON ... JOIN c ON ...;             -- three tables
SELECT e.name, m.name FROM staff e
LEFT JOIN staff m ON m.staff_id = e.manager_id;            -- self join, keeps the top boss
SELECT a.name, b.name FROM s a JOIN s b
ON a.city = b.city AND a.id < b.id;                        -- pairs, no duplicates

CREATE SCHEMA hr;
CREATE SCHEMA IF NOT EXISTS hr AUTHORIZATION hr_lead;      -- owned by a role
CREATE TABLE hr.employees (...);
SELECT * FROM hr.employees;
ALTER SCHEMA hr RENAME TO people;
ALTER SCHEMA people OWNER TO new_owner;
DROP SCHEMA hr;                                            -- empty only (RESTRICT)
DROP SCHEMA IF EXISTS hr CASCADE;                          -- and everything inside

SHOW search_path;                                          -- default: "$user", public
SET search_path TO hr, public;                             -- this session
ALTER ROLE r SET search_path TO hr, public;                -- default for new sessions
SELECT current_schema();
```

psql: `\dn` (schemas), `\dn+` (with privileges), `\dt hr.*` (tables in one schema).

## Traps to remember

- **Filter on the right table in WHERE** turns a LEFT JOIN into an INNER JOIN; put it in `ON` to keep every left row.
- **NATURAL JOIN is fragile:** a new same-named column (`name`, `created_at`) silently joins too. Use `USING` or `ON`.
- **Any RIGHT JOIN** can be a LEFT JOIN with the tables swapped.
- **For leftovers after a FULL JOIN,** test the primary key, not a nullable FK column.
- **Self join needs aliases,** else `table name specified more than once`. A self join goes one level; use `WITH RECURSIVE` for all.
- **Aggregating after joins double-counts;** aggregate each table first.
- **Since PG 15** ordinary users cannot create objects in `public` by default (it is owned by `pg_database_owner`).
- **search_path security:** never put a schema others can write to before your own.
- **DROP SCHEMA** without CASCADE fails on a non-empty schema; it is transactional, so `BEGIN ... ROLLBACK` can undo it.
- **Changing a schema's owner does not change table owners;** renaming breaks code that hard-codes the old name.
- **Schema names cannot start with `pg_`.**

### Practice questions

1. Table `a` has 4 rows, table `b` has 3 rows, and exactly 2 rows match one-to-one. How many rows do INNER, LEFT, RIGHT and FULL joins return?
<details><summary>Answer</summary>

- INNER: 2 (only matches)
- LEFT: 4 (2 matches + 2 unmatched from `a`)
- RIGHT: 3 (2 matches + 1 unmatched from `b`)
- FULL: 5 (2 matches + 2 from `a` + 1 from `b`)
</details>

2. Write a query that lists students who have **no** enrollment, using a LEFT JOIN.
<details><summary>Answer</summary>

```sql
DROP TABLE IF EXISTS enrollments CASCADE;
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name TEXT);
CREATE TABLE enrollments (enroll_id INT PRIMARY KEY, student_id INT, course_id TEXT);
INSERT INTO students VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha');
INSERT INTO enrollments VALUES (11,1,'DBMS');

SELECT s.student_name
FROM students s
LEFT JOIN enrollments e ON e.student_id = s.student_id
WHERE e.enroll_id IS NULL
ORDER BY s.student_name;
-- result: Neha, Ravi
```
</details>

3. `search_path` is `term2, term1, public`. Both `term1` and `term2` have a table `timetable`. Which one does `SELECT * FROM timetable` read, and where does `CREATE TABLE x (...)` put the new table?
<details><summary>Answer</summary>

Both go to `term2`, the first schema in the path. The lookup picks the first schema that has a `timetable`, and new objects go into the first existing schema in the path (`current_schema()`).
</details>

4. `DROP SCHEMA shop;` fails. Give two ways to remove it and say which one is safer.
<details><summary>Answer</summary>

(a) Drop or move the objects inside first, then `DROP SCHEMA shop;` (safer, you see exactly what goes). (b) `DROP SCHEMA shop CASCADE;` removes everything inside and anything that depends on it, in one go. Run `\dt shop.*` before using CASCADE.
</details>

### One line to remember
**Joins put related rows side by side (INNER = matches only, LEFT/RIGHT/FULL = keep the unmatched side(s), SELF = a table with itself), and schemas are folders inside a database that Postgres searches in `search_path` order, starting with `public` by default.**
