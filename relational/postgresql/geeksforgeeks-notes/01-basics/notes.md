# PostgreSQL Basics — quick view
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 1. Notes are in my own words.

A one-page summary of this section for revision. The full notes, with runnable PostgreSQL examples, are in the topic files listed in [README.md](README.md).

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 01 | [My first query](01-my-first-query.md) | The whole loop once: `createdb` → `psql` → create table → insert → select → check with `\dt` / `\d`. |
| 02 | [Introduction to PostgreSQL](02-introduction-to-postgresql.md) | A free, ACID, open-source RDBMS with JSON, arrays and custom types; WAL for safety, MVCC for concurrency. |
| 03 | [Installing PostgreSQL](03-installing-postgresql.md) | EDB installer on Windows, Homebrew on Mac, apt on Ubuntu; verify with `SELECT version();`. |
| 04 | [Loading a database](04-loading-a-database.md) | `.sql` → `psql -f`, custom/tar dump → `pg_restore`, CSV → `\copy`, or pgAdmin's Restore dialog. |
| 05 | [Data types](05-postgresql-data-types.md) | Numbers, money, text, bytes, dates, boolean, enum, geometry, uuid/json/inet, arrays and ranges. |
| 06 | [MySQL vs PostgreSQL](06-mysql-vs-postgresql.md) | MySQL = simple and fast for web apps; Postgres = feature-rich, strict and extensible. |
| 07 | [Mini project: library starter](07-mini-project-library-starter-database.md) | A tiny library database that uses the types from this section. |

## psql meta-commands

Backslash commands are handled by **psql itself**, not the server, and need **no `;`**.

| Command | Shows |
|---|---|
| `\l` | all databases |
| `\c dbname` | connect to another database |
| `\conninfo` | current database, user, port |
| `\dt` / `\d table` | tables / one table's columns, types, indexes |
| `\du` / `\dn` / `\di` / `\df` | roles / schemas / indexes / functions |
| `\dT+ type` | labels of an enum type |
| `\i file.sql` | run a SQL file |
| `\?` / `\h CMD` | help for meta-commands / for an SQL command |
| `\q` | quit |

## Command cheat sheet

```bash
createdb college                               # make a database
psql -d college                                # connect
psql -d college -f college.sql                 # load a plain SQL script
psql -v ON_ERROR_STOP=1 -1 -f college.sql      # stop at first error, all in one transaction
pg_dump -Fc -d college -f college.dump         # make a custom-format dump
pg_restore -d college_copy college.dump        # load an archive dump (custom/tar/dir)
pg_restore -l college.dump                     # list what is inside
psql --version                                 # check the install
```

```sql
-- no-run  (templates)
SELECT version();                                       -- is the server running?
CREATE TABLE students (id int GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text);
INSERT INTO students (name) VALUES ('Asha') RETURNING id;
\copy students(name) FROM 'students.csv' WITH (FORMAT csv, HEADER)
SELECT pg_typeof(1.5), '42'::int;                       -- type of a value; :: = CAST
```

## Which type when

| Data | Good choice |
|---|---|
| IDs | `int` / `bigint GENERATED ... AS IDENTITY`, or `uuid` |
| Names, emails | `text` (`varchar(n)` only if the max is a real rule) |
| Money, marks | `numeric(p,s)` — exact |
| Measurements | `double precision` |
| Moments in time | `timestamptz` (stored as UTC) |
| Fixed list of states | `enum` or a lookup table |
| Small list in one row | array (`text[]`, 1-based) |
| Start and end | range (`daterange`, default `[start, end)`) |
| Flexible extra fields | `jsonb` |

| | `json` | `jsonb` |
|---|---|---|
| Stored as | text, exactly as typed | parsed binary |
| Keeps spaces / key order / duplicates | yes | no (last duplicate wins) |
| Query speed, GIN index, `@>` `?` | slower, no | faster, yes |

Date maths: **date − date = integer days**, **timestamp − timestamp = interval**, **timestamp + interval = timestamp**.

## MySQL → PostgreSQL

| Task | MySQL | PostgreSQL |
|---|---|---|
| Auto number | `AUTO_INCREMENT` | `GENERATED ALWAYS AS IDENTITY` (or `serial`) |
| List databases / tables | `SHOW DATABASES;` / `SHOW TABLES;` | `\l` / `\dt` |
| Switch database | `USE shop;` | `\c shop` (new connection) |
| Describe | `DESCRIBE t;` | `\d t` |
| Upsert | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT (...) DO UPDATE` |
| Inserted row back | `LAST_INSERT_ID()` | `RETURNING ...` |
| Identifier quotes | `` `name` `` | `"name"` |
| Case-insensitive LIKE | `LIKE` (collation) | `ILIKE` |

## Traps to remember

- **`pg_restore` cannot read a plain `.sql` dump** — use `psql -f` for that.
- **`\copy` reads a file on your machine**; server-side `COPY ... FROM '/path'` reads on the server and needs special rights.
- **Floats are not exact** (`0.1 + 0.2` ≠ `0.3`); use `numeric` for money and marks.
- **`serial` is old shorthand** — an `integer` with a sequence default; identity columns are the standard way.
- **`text` and `varchar` are equally fast** in Postgres; limits like "8,000 characters" are SQL Server's.
- **`money` output depends on the locale**; many prefer `numeric(12,2)`.
- **Homebrew's superuser is your Mac user**, not `postgres`; Ubuntu uses peer login (`sudo -u postgres psql`).

### One line to remember
**Postgres basics = install, connect with psql, load data (`psql -f` / `pg_restore`), pick the right type (it has many more than MySQL), and use `\l \c \dt \d` to look around.**

## Practice questions
1. Which tool loads a file made by `pg_dump -Fc`, and which loads a plain `.sql` file?
<details><summary>Answer</summary>

`pg_restore` reads custom/tar/directory archives (`pg_restore -d db file.dump`). A plain SQL script is loaded with `psql -d db -f file.sql` (or `\i file.sql` inside psql).
</details>

2. Why does `SELECT 0.1::float8 + 0.2::float8` not print exactly `0.3`, and what type should hold exam fees?
<details><summary>Answer</summary>

`float8` (double precision) is binary floating point, so 0.1 and 0.2 can't be stored exactly; the sum is `0.30000000000000004`. Fees should use `numeric(p,s)`, which is exact.
</details>

3. Give two differences between `json` and `jsonb`.
<details><summary>Answer</summary>

`json` stores the exact text (spaces, key order, duplicate keys kept) and is re-parsed on each query. `jsonb` stores a parsed binary form (duplicates removed, last wins), is faster to query, and supports GIN indexes and operators like `@>` and `?`.
</details>

4. What do WAL and MVCC each give PostgreSQL?
<details><summary>Answer</summary>

WAL (write-ahead log) gives durability and crash recovery: changes are logged first and replayed after a crash. MVCC keeps several row versions so readers and writers don't block each other.
</details>
