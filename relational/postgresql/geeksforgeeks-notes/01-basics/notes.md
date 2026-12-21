# PostgreSQL Basics
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 1. Notes are in my own words.

## ===== My first query (walkthrough) =====
(my addition) Before the theory, here is the whole loop once: **make a database → connect → make a table → add rows → read them back**.

### Step 1: Create a database (from the shell)
```bash
createdb pgnotes_tmp_first          # makes an empty database
psql -d pgnotes_tmp_first           # opens the psql shell inside it
```
`createdb` is a small program that ships with PostgreSQL. It just sends `CREATE DATABASE ...` to the server for you.

### Step 2: Look around with psql meta-commands
Inside `psql`, commands that start with a **backslash** are **meta-commands**. They are handled by psql itself, not by the server, and they do **not** need a `;`.

| Command | What it shows |
|---|---|
| `\l` | list all databases |
| `\c dbname` | connect (switch) to another database |
| `\conninfo` | which database / user / port you are on now |
| `\dt` | list tables in the current database |
| `\d table` | describe one table (columns, types, indexes) |
| `\du` | list roles (users) |
| `\dn` | list schemas |
| `\di` | list indexes |
| `\df` | list functions |
| `\?` / `\h` | help for meta-commands / help for SQL commands (`\h CREATE TABLE`) |
| `\q` | quit psql |

### Step 3: Create a table, insert, select
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (
  id    serial PRIMARY KEY,      -- 1, 2, 3 ... filled in automatically
  name  text NOT NULL,
  city  text
);

INSERT INTO students (name, city)
VALUES ('Asha', 'Pune'), ('Ravi', 'Delhi')
RETURNING id, name;              -- Postgres can hand back the new rows at once
-- result:
--  id | name
-- ----+------
--   1 | Asha
--   2 | Ravi

SELECT * FROM students;
-- result:
--  id | name | city
-- ----+------+-------
--   1 | Asha | Pune
--   2 | Ravi | Delhi
```

### Step 4: Check the table from psql
```bash
psql -d pgnotes_tmp_first -c '\dt'
#          List of relations
#  Schema |   Name   | Type  | Owner
# --------+----------+-------+-------
#  public | students | table | apple
# (1 row)

psql -d pgnotes_tmp_first -c '\d students'
#  Column |  Type   | Collation | Nullable |               Default
# --------+---------+-----------+----------+--------------------------------------
#  id     | integer |           | not null | nextval('students_id_seq'::regclass)
#  name   | text    |           | not null |
#  city   | text    |           |          |
# Indexes:
#     "students_pkey" PRIMARY KEY, btree (id)

dropdb pgnotes_tmp_first            # clean up
```
Notice what `\d` tells us: `serial` is really an `integer` with a **default** that calls `nextval()` on a **sequence**, and `PRIMARY KEY` created a **btree index** called `students_pkey`.

### In short
`createdb` → `psql -d db` → `CREATE TABLE` → `INSERT ... RETURNING` → `SELECT` → check with `\dt` and `\d`.

## ===== Introduction to PostgreSQL =====
**PostgreSQL** (often just "Postgres") is a free, **open-source relational database management system (RDBMS)**. It keeps data in **tables** (rows and columns) and you talk to it with **SQL**.

Main points:
- It is built for **structured data** and cares a lot about **reliability** and **consistency** (data stays correct even after crashes).
- It supports advanced SQL: **transactions**, **indexes**, **views**, **stored procedures/functions**, **triggers**.
- Besides normal relational data it can hold **JSON**, **arrays** and **custom (user-made) data types**.
- It is used where data is large and must be safe: **banking, e-commerce, healthcare, big company (enterprise) systems**.

```
 Before a DBMS                          With PostgreSQL
 -------------                          ---------------
 app A -> file1.csv                     app A --\
 app B -> file2.xlsx   (copies, no      app B ----> PostgreSQL server --> tables, indexes,
 app C -> notes.txt     rules, no       app C --/    (one source of truth,  JSON, logs
                        safe sharing)                rules, many users)
```

### Common data types (quick view)
| Category | Example types | Used for |
|---|---|---|
| Numeric | `integer`, `bigint`, `decimal` | numbers |
| Character | `varchar`, `text` | strings |
| Date and time | `date`, `timestamp` | dates and moments in time |
| Boolean | `boolean` | `TRUE`, `FALSE` or `NULL` |
| JSON | `json`, `jsonb` | JSON documents |

(The full list is in the "Data Types" topic below.)

### Basic SQL operations
After installing, you work either in the **psql shell** or in a GUI SQL editor (pgAdmin, DBeaver, etc.). The three first steps are: **create a table, insert a row, query it**.

```sql
DROP TABLE IF EXISTS courses CASCADE;
-- 1. create a table
CREATE TABLE courses (
  course_id   int PRIMARY KEY,
  course_name varchar(100) NOT NULL,
  fee         numeric(8,2)
);

-- 2. insert data
INSERT INTO courses (course_id, course_name, fee) VALUES (1, 'Intro to SQL', 1499.00);

-- 3. query data
SELECT * FROM courses;
-- result:
--  course_id | course_name  |   fee
-- -----------+--------------+---------
--          1 | Intro to SQL | 1499.00
```

### How PostgreSQL works inside
- Data is stored in **row-based tables** (each row is stored together, a "heap" file per table).
- Data is organised with the **relational model** (tables, keys, relationships).
- **WAL (Write-Ahead Log):** every change is first written to a log file, and only later to the table files. After a crash, Postgres **replays the log**, so committed work is never lost (this gives **durability** and **recovery**).
- **MVCC (Multi-Version Concurrency Control):** when a row is updated, Postgres keeps the **old version** for readers who started earlier and writes a **new version** for the writer. So **readers don't block writers and writers don't block readers**.
- The aim of all this: **consistency, reliability and good performance**.

```
 Client  --UPDATE-->  1) write change to WAL (on disk, sequential, fast)
                      2) change the page in memory (shared buffers)
                      3) COMMIT returns "OK"
                      4) later a checkpoint writes the page to the table file
 Crash after 3? --> on restart, replay WAL --> the change is back.

 MVCC:  row v1 (Asha, 500)  <-- old transaction still reads this
        row v2 (Asha, 200)  <-- new transaction sees this after commit
        (VACUUM later removes v1 when nobody needs it)   (my addition)
```

A transaction either fully happens or not at all:
```sql
DROP TABLE IF EXISTS wallet CASCADE;
CREATE TABLE wallet (owner text PRIMARY KEY, balance numeric(10,2) CHECK (balance >= 0));
INSERT INTO wallet VALUES ('Asha', 500), ('Ravi', 200);

BEGIN;                                    -- move 300 from Asha to Ravi
UPDATE wallet SET balance = balance - 300 WHERE owner = 'Asha';
UPDATE wallet SET balance = balance + 300 WHERE owner = 'Ravi';
COMMIT;                                   -- both changes are saved together

BEGIN;
UPDATE wallet SET balance = 0 WHERE owner = 'Ravi';
ROLLBACK;                                 -- this change is thrown away

SELECT * FROM wallet ORDER BY owner;
-- result:
--  owner | balance
-- -------+---------
--  Asha  |  200.00
--  Ravi  |  500.00
```

### Why choose PostgreSQL over other SQL databases
1. **Open source and free**, with a large, active community.
2. **Advanced SQL**: complex queries, joins, subqueries, views, stored procedures, triggers.
3. **ACID compliant**: transactions are Atomic, Consistent, Isolated, Durable, so data stays correct.
4. **JSON support**: store and query JSON efficiently (`jsonb` can even be indexed).
5. **Extensible**: you can add your own functions, data types and **extensions** (e.g. PostGIS, pg_trgm).
6. **High performance** on big data sets and heavy, complex workloads.
7. **Many programming languages** can use it: Python, Java, C/C++, C#, Node.js, Go, Ruby, Perl, Tcl.

### Applications
1. **Enterprise applications** – large business systems that must not lose data.
2. **Data analytics and warehousing** – storing and crunching large volumes of data.
3. **Financial systems** – banking, where strong transaction handling is needed.
4. **GIS (Geographic Information Systems)** – maps and locations, through the **PostGIS** extension.
5. **Web applications** – back-end database for dynamic websites and web services.

### One line to remember
**PostgreSQL = free, ACID, relational + JSON/arrays/custom types; WAL keeps data safe, MVCC lets many users work at once.**

## ===== Installing PostgreSQL (Windows, Mac, Linux) =====
Installation steps are descriptive only (I could not test Windows/Linux here).

### Prerequisites (Windows)
1. **Windows 10 or 11**.
2. **Administrator rights** on the machine.
3. A working **internet connection** (to download the installer).
4. Enough **free disk space**.

### Windows: three big steps
**Step 1 – Download the installer**
- Get the **Windows x86-64** installer from the EDB (EnterpriseDB) download page linked from postgresql.org. Pick the **latest stable** version.

**Step 2 – Run the setup wizard**
1. Double-click the downloaded file. The **Setup Wizard** opens.
2. Click **Next**.
3. Choose the **installation folder** → Next.
4. Choose the **components** (PostgreSQL Server, pgAdmin, Stack Builder, Command Line Tools) → Next.
5. Choose the **data directory** (where database files will live) → Next.
6. Type a **password for the superuser `postgres`**. Remember it – you need it to log in.
7. Choose the **port**. Default is **5432**. Make sure no other program uses it; if unsure, keep 5432 → Next.
8. Choose the **default locale** (language/sort rules) → Next.
9. Click **Next** to start installing.
10. Wait until it finishes.
11. Click **Finish**.

**Optional – add the `bin` folder to PATH** (so `psql` works in any Command Prompt)
1. Search Windows for **"Environment Variables"** and open it.
2. Under **System variables**, pick **Path** → **Edit**.
3. Click **New** and add the bin folder, e.g. `C:\Program Files\PostgreSQL\17\bin`.
4. Click **OK** to save.
5. Open a **new** Command Prompt and run:
```bash
psql --version
# psql (PostgreSQL) 17.11      <- version number shows = PATH is correct
```

**Step 3 – Verify the installation**
1. Search Windows for **"SQL Shell (psql)"** and open it.
2. It asks for **Server, Database, Port, Username, Password** – press Enter to accept the defaults (`localhost`, `postgres`, `5432`, `postgres`) and type the password you chose.
3. Run:
```sql
SELECT version();
-- result (one row, text depends on your build), e.g.
-- PostgreSQL 17.11 (Homebrew) on aarch64-apple-darwin..., 64-bit
```
If you see a version string, the server is installed and running.

### Mac (Homebrew) (my addition)
```bash
brew install postgresql@17          # install server + psql + createdb + pg_dump...
brew services start postgresql@17   # start it now and at every login
psql -d postgres                    # connect; on Homebrew your Mac user is the superuser
brew services stop postgresql@17    # stop it when you don't need it
```
Notes:
- Homebrew creates a superuser **with your Mac user name** (not `postgres`) and no password for local connections.
- If `psql` is "not found", add `/opt/homebrew/opt/postgresql@17/bin` to your `PATH` (Apple Silicon).
- Other Mac options: **Postgres.app** (drag-and-drop app with a menu-bar icon) or the EDB installer.

### Linux (Debian/Ubuntu, apt) (my addition)
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib   # server + extra extensions
sudo systemctl status postgresql                 # is it running?
sudo -u postgres psql                            # log in as the 'postgres' OS user
# inside psql: create a role and DB for your own Linux user
#   CREATE ROLE ritik LOGIN CREATEDB;
#   CREATE DATABASE ritik OWNER ritik;
```
Notes:
- On Ubuntu, local login uses **peer authentication**: the Linux user name must match the database role name. That is why we use `sudo -u postgres`.
- For a newer version than the distro ships, add the official **PGDG apt repository** from postgresql.org first.
- Config files live in `/etc/postgresql/<version>/main/` (`postgresql.conf`, `pg_hba.conf`).

### Same thing on each OS (my addition)
| Task | Windows | Mac (Homebrew) | Ubuntu |
|---|---|---|---|
| Install | EDB installer wizard | `brew install postgresql@17` | `apt install postgresql` |
| Start server | runs as a Windows service | `brew services start postgresql@17` | `systemctl start postgresql` |
| Default superuser | `postgres` (password you set) | your Mac user | `postgres` (peer login) |
| Open psql | "SQL Shell (psql)" | `psql -d postgres` | `sudo -u postgres psql` |
| Check version | `psql --version` | `psql --version` | `psql --version` |

### In short
Install → (add `bin` to PATH) → open psql → `SELECT version();` If a version appears, you are ready.

## ===== Loading a Database =====
**Loading** a database means **filling a database from a file**: a backup (dump), a SQL script, or a data file like CSV.

Why we do it:
- **Restoring** a database from a backup.
- **Migrating** data to another server.
- **Filling tables** with an existing, often large, data set (e.g. a sample DB for practice).
- General **database maintenance** work.

### The four ways
| Method | File type | Tool |
|---|---|---|
| `pg_restore` | **custom** (`-Fc`) or **tar** (`-Ft`) or directory dump | command line |
| `psql` | **plain SQL** script (`.sql`) | command line (`psql -f`) or `\i` inside psql |
| CSV import | `.csv` | `COPY` / `\copy` |
| pgAdmin | same dump files | GUI "Restore..." dialog |

### My own sample database (my addition)
The tutorial uses a ready-made "DVD rental" sample. Here I build my own small **college** sample so every step can be tested.

`college.sql` (a plain SQL script):
```sql
DROP TABLE IF EXISTS enrollments, courses, students CASCADE;
CREATE TABLE students (
  student_id serial PRIMARY KEY,
  name       text NOT NULL,
  city       text
);
CREATE TABLE courses (
  course_id serial PRIMARY KEY,
  title     text NOT NULL,
  fee       numeric(8,2)
);
CREATE TABLE enrollments (
  student_id int REFERENCES students,
  course_id  int REFERENCES courses,
  PRIMARY KEY (student_id, course_id)
);
INSERT INTO students (name, city) VALUES ('Asha','Pune'), ('Ravi','Delhi'), ('Neha','Pune'), ('Karan','Mumbai');
INSERT INTO courses (title, fee) VALUES ('SQL Basics', 1500), ('PostgreSQL Admin', 2500);
INSERT INTO enrollments VALUES (1,1), (1,2), (2,1), (3,2);

SELECT count(*) AS students FROM students;
-- result: 4
```

```
 ER diagram of the sample
 +-----------+        +--------------+        +-----------+
 | students  | 1    * | enrollments  | *    1 | courses   |
 |-----------|--------|--------------|--------|-----------|
 | student_id|        | student_id FK|        | course_id |
 | name      |        | course_id  FK|        | title     |
 | city      |        | PK(both)     |        | fee       |
 +-----------+        +--------------+        +-----------+
```

### Method 1: Load a plain `.sql` file with psql
1. Create an empty database.
2. Run the script with `psql -f`.
3. Check with `\dt`.
```bash
createdb pgnotes_tmp_college
psql -d pgnotes_tmp_college -f college.sql
# NOTICE:  table "enrollments" does not exist, skipping   (from DROP ... IF EXISTS)
# ...
# CREATE TABLE
# CREATE TABLE
# CREATE TABLE
# INSERT 0 4
# INSERT 0 2
# INSERT 0 4

psql -d pgnotes_tmp_college -c '\dt'
#  Schema |    Name     | Type  | Owner
# --------+-------------+-------+-------
#  public | courses     | table | apple
#  public | enrollments | table | apple
#  public | students    | table | apple
# (3 rows)
```
Useful extras:
- `psql -v ON_ERROR_STOP=1 -f file.sql` → stop at the **first error** (otherwise psql keeps going).
- `psql -1 -f file.sql` → run the whole file as **one transaction** (all or nothing).
- Inside psql you can do the same with `\i college.sql`.

### Method 2: Restore a dump with pg_restore
`pg_restore` only reads **archive** dumps made by `pg_dump -Fc` (custom), `-Ft` (tar) or `-Fd` (directory). A plain `.sql` dump is loaded with `psql`, not `pg_restore`.

**Step 1 – Make (or get) a dump file**
```bash
pg_dump -Fc -d pgnotes_tmp_college -f college.dump   # custom format (compressed)
pg_dump -Ft -d pgnotes_tmp_college -f college.tar    # tar format
```

**Step 2 – Create a new, empty database**
```bash
createdb pgnotes_tmp_college_copy        # same as: CREATE DATABASE pgnotes_tmp_college_copy;
```

**Step 3 – Restore into it**
```bash
pg_restore -U apple -d pgnotes_tmp_college_copy college.dump
echo $?          # 0  = success, no output means no errors
```
| Option | Meaning |
|---|---|
| `-U apple` | connect as this **user** (on Windows usually `-U postgres`) |
| `-d pgnotes_tmp_college_copy` | the **target database** to load into |
| `college.dump` | the **backup file** to read |
| `-h host -p 5432` | (my addition) server host and port |
| `-C` | (my addition) **create** the database named in the dump first (connect `-d` to `postgres`) |
| `--clean --if-exists` | (my addition) drop existing objects before re-creating them |
| `-l` | (my addition) only **list** the contents of the archive |
| `-j 4` | (my addition) restore with 4 parallel jobs (custom/directory format) |

On Windows the tutorial's flow is: open Command Prompt, `cd` into `C:\Program Files\PostgreSQL\<ver>\bin`, then run `pg_restore -U postgres -d dvdrental C:\path\dvdrental.tar` and type the password when asked.

**Step 4 – Verify the load**
```bash
psql -d pgnotes_tmp_college_copy
# inside psql:
#   \c pgnotes_tmp_college_copy     -- connect (if you are elsewhere)
#   \dt                             -- the 3 tables are listed
#   SELECT count(*) FROM students;  -- 4
```

Things I saw when testing (my addition):
```bash
# restoring a second time into the same DB fails, objects already exist:
pg_restore -d pgnotes_tmp_college_copy college.dump
# pg_restore: error: could not execute query: ERROR:  relation "courses" already exists

# fix: drop-and-recreate the objects
pg_restore --clean --if-exists -d pgnotes_tmp_college_copy college.dump   # exit 0

# or let pg_restore create the database itself:
dropdb pgnotes_tmp_college
pg_restore -C -d postgres college.dump      # creates pgnotes_tmp_college, then loads it

# peek inside an archive without restoring:
pg_restore -l college.dump | head
# ;     dbname: pgnotes_tmp_college
# ;     Format: CUSTOM
# ;     Dumped from database version: 17.11 (Homebrew)
```

### Method 3: Import a CSV file
`\copy` (psql) reads a file on **your** machine. Server-side `COPY ... FROM '/path'` reads a file on the **server** and needs special rights.
```bash
# new_students.csv
# name,city
# Meera,Chennai
# Vikram,Jaipur
psql -d pgnotes_tmp_college -c "\copy students(name, city) FROM 'new_students.csv' WITH (FORMAT csv, HEADER true)"
# COPY 2
```
Runnable version (the same idea, data comes from `VALUES` instead of a file):
```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (student_id serial PRIMARY KEY, name text NOT NULL, city text);
INSERT INTO students (name, city) VALUES ('Asha','Pune'), ('Ravi','Delhi'), ('Neha','Pune'), ('Karan','Mumbai');
INSERT INTO students (name, city) VALUES ('Meera','Chennai'), ('Vikram','Jaipur');
SELECT * FROM students ORDER BY student_id;
-- result:
--  student_id |  name  |  city
-- ------------+--------+---------
--           1 | Asha   | Pune
--           2 | Ravi   | Delhi
--           3 | Neha   | Pune
--           4 | Karan  | Mumbai
--           5 | Meera  | Chennai
--           6 | Vikram | Jaipur
```

### Method 4: pgAdmin (GUI)
1. Open **pgAdmin**, connect to the server, and create an empty database: right-click **Databases → Create → Database**.
2. Type the database name and click **Save**.
3. Right-click the **new database** → **Restore...**.
4. Pick the backup file (e.g. a `.tar` or custom dump) and set the restore options.
5. Type or browse to the file path (e.g. `c:\sampledb\college.tar`) and click **Restore**.
6. Wait for the "Restoring backup ... completed" message.
7. Expand **Schemas → public → Tables** to check the tables were imported.

### About the tutorial's sample database
The tutorial's "DVD rental" sample models a **DVD rental shop** and contains: **15 tables, 1 trigger, 8 functions, 1 domain, 7 views, 13 sequences**. Loading it uses exactly the steps above:
1. Open **SQL Shell (psql)** and answer the prompts: `Server [localhost]`, `Database [postgres]`, `Port [5432]`, `Username [postgres]`, password.
2. `CREATE DATABASE dvdrental;`
3. Copy the `.tar` file to your machine, go to the PostgreSQL `bin` folder in Command Prompt, run `pg_restore -U postgres -d dvdrental <path>\dvdrental.tar`, enter the password.
4. Verify: `\c dvdrental` then `\dt`.

### Cleanup
```bash
dropdb pgnotes_tmp_college_copy
dropdb pgnotes_tmp_college
```

### One line to remember
**Plain `.sql` → `psql -f`; custom/tar dump → `pg_restore -d db`; CSV → `\copy`; then `\c db` + `\dt` to check.**

## ===== PostgreSQL Data Types =====
Every column has a **data type**. The type decides **what values are allowed**, **how much space** they use and **which operators work** on them. Good types = **accurate data** and **data integrity**. Postgres has the usual types **plus** advanced ones: **JSON, arrays, ranges, enums, user-defined types**.

(my addition) Tip: `pg_typeof(x)` tells you the type of any value, and `::` is the Postgres short form of `CAST`.
```sql
SELECT pg_typeof(1) AS t1, pg_typeof(1.5) AS t2, pg_typeof('hi'::text) AS t3, pg_typeof(now()) AS t4;
-- result:
--    t1    |   t2    |  t3  |            t4
-- ---------+---------+------+--------------------------
--  integer | numeric | text | timestamp with time zone

SELECT '42'::int + 8 AS cast_colon, CAST('2026-12-21' AS date) AS cast_std;
-- result:  50 | 2026-12-21
```

### 1. Numeric types
| Name | Size / kind | Range (PostgreSQL docs) |
|---|---|---|
| `smallint` (`int2`) | 2-byte integer | -32,768 to 32,767 |
| `integer` (`int`, `int4`) | 4-byte integer | -2,147,483,648 to 2,147,483,647 |
| `bigint` (`int8`) | 8-byte integer | about ±9.22 × 10^18 |
| `decimal(p,s)` | exact number, `p` total digits, `s` after the point | up to 131,072 digits before and 16,383 after the point |
| `numeric(p,s)` | **same type as decimal** | same as above |
| `real` (`float4`) | 4-byte floating point, ~6 digits precision | about 1E-37 to 1E+37 |
| `double precision` (`float8`) | 8-byte floating point, ~15 digits precision | about 1E-307 to 1E+308 |
| `serial` | auto-incrementing `integer` | 1 to 2,147,483,647 |
| `bigserial` | auto-incrementing `bigint` | 1 to 9,223,372,036,854,775,807 |

(my addition) Correction: the tutorial gives `decimal/numeric` a range of ±10^38; that is the SQL Server limit. In Postgres, `numeric` without `(p,s)` can be far larger (see table).

```sql
DROP TABLE IF EXISTS num_demo CASCADE;
CREATE TABLE num_demo (
  roll_no   smallint,
  marks     integer,
  views     bigint,
  fee       numeric(8,2),
  ratio     real,
  score     double precision
);
INSERT INTO num_demo VALUES (12, 456, 9000000000, 1234.567, 1.0/3, 1.0/3);
SELECT * FROM num_demo;
-- result:
--  roll_no | marks |   views    |   fee   |   ratio    |       score
-- ---------+-------+------------+---------+------------+--------------------
--       12 |   456 | 9000000000 | 1234.57 | 0.33333334 | 0.3333333333333333
--  (fee was rounded to 2 places; real keeps ~6-8 digits, double ~15-17)

SELECT 0.1::float8 + 0.2::float8 AS float_sum, 0.1::numeric + 0.2::numeric AS numeric_sum;
-- result:
--       float_sum      | numeric_sum
-- ---------------------+-------------
--  0.30000000000000004 |         0.3
-- Use numeric for money/marks; float is approximate.
```

Overflow errors (shown, not run):
```sql
-- no-run
SELECT 32767::smallint + 1::smallint;
-- ERROR:  smallint out of range
SELECT 1000.5::numeric(5,2);
-- ERROR:  numeric field overflow
-- DETAIL:  A field with precision 5, scale 2 must round to an absolute value less than 10^3.
```

**serial vs identity** (my addition): `serial` is old Postgres shorthand. The SQL-standard way is `GENERATED ... AS IDENTITY`.
```sql
DROP TABLE IF EXISTS id_demo CASCADE;
CREATE TABLE id_demo (
  a serial,                                  -- int + sequence + default nextval()
  b bigserial,                               -- bigint version
  c int GENERATED ALWAYS AS IDENTITY,        -- standard SQL, preferred today
  name text
);
INSERT INTO id_demo (name) VALUES ('Asha'), ('Ravi');
SELECT * FROM id_demo;
-- result:
--  a | b | c | name
-- ---+---+---+------
--  1 | 1 | 1 | Asha
--  2 | 2 | 2 | Ravi
```

### 2. Monetary type
| Name | Description | Range (8 bytes) |
|---|---|---|
| `money` | fixed-point currency amount; output uses the server's `lc_monetary` locale | -92,233,720,368,547,758.08 to +92,233,720,368,547,758.07 |

(my addition) Correction: the tutorial's ±2,147,483,647 range is too small; Postgres `money` is 8 bytes. Many people prefer `numeric(12,2)` because `money` formatting depends on locale.
```sql
SELECT '1500.5'::money AS fee, 99.999::numeric(5,2) AS rounded;
-- result (lc_monetary = en_US.UTF-8):
--     fee    | rounded
-- -----------+---------
--  $1,500.50 |  100.00
```

### 3. Character types
| Name | Description | Limit in Postgres |
|---|---|---|
| `char(n)` / `character(n)` | **fixed** length, padded with spaces up to `n` | `n` up to 10,485,760 |
| `varchar(n)` / `character varying(n)` | **variable** length, at most `n` characters | `n` up to 10,485,760 |
| `text` | variable length, **no declared limit** | any string up to about 1 GB |

(my addition) Correction: the tutorial's "1 to 8,000" limit is SQL Server's. In Postgres, `text` and `varchar` have the **same speed**; use `varchar(n)` only when you really want a max length.
```sql
DROP TABLE IF EXISTS char_demo CASCADE;
CREATE TABLE char_demo (
  grade   char(3),
  name    varchar(10),
  bio     text
);
INSERT INTO char_demo VALUES ('A', 'Neha', 'Likes databases and chess.');
SELECT grade, length(grade) AS grade_len, octet_length(grade) AS grade_bytes,
       name, bio FROM char_demo;
-- result:
--  grade | grade_len | grade_bytes | name |            bio
-- -------+-----------+-------------+------+----------------------------
--  A     |         1 |           3 | Neha | Likes databases and chess.
-- char(3) stores 'A  ' (3 bytes) but length() ignores the trailing spaces.

SELECT 'A'::char(3) || '|' AS char_concat, 'A '::varchar(3) || '|' AS varchar_concat;
-- result:
--  char_concat | varchar_concat
-- -------------+----------------
--  A|          | A |
-- (char drops its trailing spaces when converted to text, varchar keeps them)

SELECT 'Karan Malhotra'::varchar(5) AS cut;
-- result: Karan      (an explicit cast silently cuts the string)
```
```sql
-- no-run
INSERT INTO char_demo (name) VALUES ('Karan Malhotra');
-- ERROR:  value too long for type character varying(10)
```

### 4. Binary type
`bytea` ("byte array") stores **raw bytes**: images, audio, PDFs, other files.

| Name | Description | Limit |
|---|---|---|
| `bytea` | variable-length binary string | up to about 1 GB per value |

```sql
DROP TABLE IF EXISTS files CASCADE;
CREATE TABLE files (
  file_name text,
  content   bytea
);
INSERT INTO files VALUES ('hello.txt', 'Hi'::bytea), ('tiny.bin', '\xDEADBEEF');
SELECT file_name, content, octet_length(content) AS bytes FROM files;
-- result:
--  file_name |  content   | bytes
-- -----------+------------+-------
--  hello.txt | \x4869     |     2     ('H' = 0x48, 'i' = 0x69)
--  tiny.bin  | \xdeadbeef |     4
```
(my addition) For big files, many apps store the file in object storage (S3 etc.) and keep only the **path** in a `text` column.

### 5. Date/Time types
Used for scheduling, logging, history and time-based analysis.

| Name | Stores | Range |
|---|---|---|
| `date` | a calendar date | 4713 BC to 5874897 AD |
| `time` | time of day (no date) | 00:00:00 to 24:00:00 |
| `timestamp` | date + time, **without** time zone | 4713 BC to 294276 AD |
| `timestamptz` | date + time **with** time zone (stored as UTC, shown in your session zone) | 4713 BC to 294276 AD |
| `interval` | a **length of time** (e.g. 3 hours, 2 months) | -178,000,000 to 178,000,000 years |

(my addition) Corrections: `timestamp` ends at 294276 AD (only `date` goes to 5874897 AD), and `interval` is ±178 **million** years.

```sql
SET timezone = 'Asia/Kolkata';
DROP TABLE IF EXISTS exams CASCADE;
CREATE TABLE exams (
  subject     text,
  exam_date   date,
  start_time  time,
  created_at  timestamp,
  starts_at   timestamptz,
  duration    interval
);
INSERT INTO exams VALUES
  ('DBMS', '2026-12-28', '10:00', '2026-12-01 09:15:00', '2026-12-28 10:00+05:30', '3 hours'),
  ('Java', '2027-01-04', '14:30', '2026-12-02 18:40:00', '2027-01-04 14:30+05:30', '2 hours 30 minutes');

SELECT subject, exam_date, start_time, duration, start_time + duration AS end_time FROM exams;
-- result:
--  subject | exam_date  | start_time | duration | end_time
-- ---------+------------+------------+----------+----------
--  DBMS    | 2026-12-28 | 10:00:00   | 03:00:00 | 13:00:00
--  Java    | 2027-01-04 | 14:30:00   | 02:30:00 | 17:00:00

SELECT subject, starts_at, starts_at AT TIME ZONE 'UTC' AS utc_time FROM exams;
-- result:
--  subject |         starts_at         |      utc_time
-- ---------+---------------------------+---------------------
--  DBMS    | 2026-12-28 10:00:00+05:30 | 2026-12-28 04:30:00
--  Java    | 2027-01-04 14:30:00+05:30 | 2027-01-04 09:00:00

SELECT date '2027-01-04' - date '2026-12-28' AS days_between,
       date '2026-12-28' + interval '1 month' AS one_month_later,
       age(date '2026-12-21', date '2004-05-10') AS age;
-- result:
--  days_between |   one_month_later   |           age
-- --------------+---------------------+-------------------------
--             7 | 2027-01-28 00:00:00 | 22 years 7 mons 11 days
```

**Interval** in more detail (my addition):
```sql
SELECT interval '1 day 2 hours' * 3 AS tripled,
       interval '90 minutes' AS ninety_min,
       justify_hours(interval '50 hours') AS justified,
       extract(epoch FROM interval '1 hour') AS seconds_in_hour,
       timestamp '2026-12-21 10:00' + interval '2 weeks' AS two_weeks_later;
-- result:
--      tripled     | ninety_min |    justified    | seconds_in_hour |   two_weeks_later
-- -----------------+------------+-----------------+-----------------+---------------------
--  3 days 06:00:00 | 01:30:00   | 2 days 02:00:00 |     3600.000000 | 2027-01-04 10:00:00
```
Rule: **date − date = integer days**, **timestamp − timestamp = interval**, **timestamp + interval = timestamp**.

### 6. Boolean type
| Name | Values |
|---|---|
| `boolean` (`bool`) | `true`, `false`, or `NULL` (unknown) |

Postgres accepts many spellings as input: `true/false`, `'t'/'f'`, `'yes'/'no'`, `'on'/'off'`, `'1'/'0'`. Output is always `t` or `f`.
```sql
DROP TABLE IF EXISTS hostel_rooms CASCADE;
CREATE TABLE hostel_rooms (
  room_no   int,
  has_ac    boolean,
  is_booked boolean
);
INSERT INTO hostel_rooms VALUES (101, true, 'yes'), (102, 'f', '0'), (103, NULL, 't');
SELECT * FROM hostel_rooms;
-- result:
--  room_no | has_ac | is_booked
-- ---------+--------+-----------
--      101 | t      | t
--      102 | f      | f
--      103 |        | t

SELECT room_no FROM hostel_rooms WHERE has_ac;               -- 101
SELECT room_no FROM hostel_rooms WHERE has_ac IS NOT TRUE;   -- 102, 103  (NULL counts too)
```

### 7. Enumerated (enum) types
An **enum** is a type you create with a **fixed, ordered list of allowed values**. It keeps bad values out and makes data readable.

| Name | Description | Values |
|---|---|---|
| `enum` | user-defined type with a fixed set of labels | whatever you list, in that order |

```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP TYPE IF EXISTS order_status CASCADE;
CREATE TYPE order_status AS ENUM ('placed', 'packed', 'shipped', 'delivered');
CREATE TABLE orders (
  order_id int PRIMARY KEY,
  customer text,
  status   order_status
);
INSERT INTO orders VALUES (1, 'Asha', 'shipped'), (2, 'Ravi', 'placed'), (3, 'Neha', 'delivered');

SELECT * FROM orders ORDER BY status;       -- sorts by list order, not A-Z
-- result:
--  order_id | customer |  status
-- ----------+----------+-----------
--         2 | Ravi     | placed
--         1 | Asha     | shipped
--         3 | Neha     | delivered

SELECT customer FROM orders WHERE status > 'packed';   -- Asha, Neha

SELECT enum_range(NULL::order_status);
-- result: {placed,packed,shipped,delivered}

ALTER TYPE order_status ADD VALUE 'returned';           -- add a new label at the end
SELECT enum_range(NULL::order_status);
-- result: {placed,packed,shipped,delivered,returned}
```
```sql
-- no-run
INSERT INTO orders VALUES (4, 'Karan', 'lost');
-- ERROR:  invalid input value for enum order_status: "lost"
```
psql: `\dT+ order_status` lists the labels.

### 8. Geometric types
Two-dimensional shapes. Used in GIS-like work, graphics and geometric modelling. (Real maps usually use the **PostGIS** extension.)

| Name | What it is | Input form |
|---|---|---|
| `point` | a point (x, y) | `'(2,3)'` |
| `line` | an **infinite** line `Ax + By + C = 0` | `'{A,B,C}'` |
| `lseg` | a line **segment** (two end points) | `'((0,0),(3,4))'` |
| `box` | a rectangle (two opposite corners) | `'((0,0),(4,5))'` |
| `path` | open `[...]` or closed `(...)` list of points | `'[(0,0),(1,1),(2,0)]'` |
| `polygon` | closed shape of many points | `'((0,0),(4,0),(4,3))'` |
| `circle` | centre + radius | `'<(2,3),1>'` |

```sql
DROP TABLE IF EXISTS campus_map CASCADE;
CREATE TABLE campus_map (
  place   text,
  spot    point,
  area    box,
  zone    circle
);
INSERT INTO campus_map VALUES
  ('Library', '(2,3)', '((0,0),(4,5))', '<(2,3),1>'),
  ('Canteen', '(8,1)', '((6,0),(10,2))', '<(8,1),2>');
SELECT place, spot, area, zone FROM campus_map;
-- result:
--   place  | spot  |     area     |   zone
-- ---------+-------+--------------+-----------
--  Library | (2,3) | (4,5),(0,0)  | <(2,3),1>
--  Canteen | (8,1) | (10,2),(6,0) | <(8,1),2>

SELECT point '(2,3)' <-> point '(8,1)' AS distance,
       area(box '((0,0),(4,5))') AS box_area,
       box '((0,0),(4,5))' @> point '(2,3)' AS library_contains_point;
-- result:
--      distance      | box_area | library_contains_point
-- -------------------+----------+------------------------
--  6.324555320336759 |       20 | t

SELECT lseg '((0,0),(3,4))' AS segment, length(lseg '((0,0),(3,4))') AS seg_len,
       line '{1,-1,0}' AS line_y_eq_x,
       path '[(0,0),(1,1),(2,0)]' AS open_path,
       polygon '((0,0),(4,0),(4,3))' AS triangle,
       area(polygon '((0,0),(4,0),(4,3))'::path) AS tri_area;
-- result:
--     segment    | seg_len | line_y_eq_x |      open_path      |      triangle       | tri_area
-- ---------------+---------+-------------+---------------------+---------------------+----------
--  [(0,0),(3,4)] |       5 | {1,-1,0}    | [(0,0),(1,1),(2,0)] | ((0,0),(4,0),(4,3)) |        6
```
`<->` = distance, `@>` = contains, `&&` = overlaps.

### 9. Special-purpose types
| Name | Stores | Size |
|---|---|---|
| `uuid` | 128-bit universally unique identifier | 16 bytes |
| `json` | JSON kept **as text**, exactly as typed | variable |
| `jsonb` | JSON in a parsed **binary** form (fast to query, indexable) | variable |
| `inet` | one IPv4/IPv6 **host address** (optionally with netmask) | 7 or 19 bytes |
| `cidr` | an IPv4/IPv6 **network** block | 7 or 19 bytes |
| `macaddr` | a network card MAC address | 6 bytes |
| `tsvector` | a document prepared for **full-text search** | variable |

#### uuid, inet, cidr, macaddr
```sql
DROP TABLE IF EXISTS devices CASCADE;
CREATE TABLE devices (
  device_id uuid DEFAULT gen_random_uuid() PRIMARY KEY,   -- built-in since PG 13
  owner     text,
  ip        inet,
  network   cidr,
  mac       macaddr
);
INSERT INTO devices (device_id, owner, ip, network, mac) VALUES
  ('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'Asha', '192.168.1.25', '192.168.1.0/24', '08:00:2b:01:02:03'),
  ('b1ffcd88-1d1c-4ef8-aa6d-7cc0ce491b22', 'Ravi', '10.0.0.7/8',  '10.0.0.0/8',     '08-00-2b-0a-0b-0c');
SELECT owner, ip, network, mac FROM devices ORDER BY owner;
-- result:
--  owner |      ip      |    network     |        mac
-- -------+--------------+----------------+-------------------
--  Asha  | 192.168.1.25 | 192.168.1.0/24 | 08:00:2b:01:02:03
--  Ravi  | 10.0.0.7/8   | 10.0.0.0/8     | 08:00:2b:0a:0b:0c   (dashes normalised to colons)

SELECT owner FROM devices WHERE ip << cidr '192.168.1.0/24';   -- "is inside network"
-- result: Asha

SELECT length(gen_random_uuid()::text) AS uuid_text_length;
-- result: 36   (32 hex digits + 4 dashes; value is random each time)
```
```sql
-- no-run
SELECT '192.168.1.5/24'::cidr;
-- ERROR:  invalid cidr value: "192.168.1.5/24"
-- DETAIL:  Value has bits set to right of mask.     (cidr must be a network, use inet for hosts)
```

#### json vs jsonb
| | `json` | `jsonb` |
|---|---|---|
| Storage | text, as typed | parsed binary |
| Keeps spaces / key order / duplicate keys | yes | no (last duplicate wins, keys re-ordered) |
| Insert speed | a bit faster | a bit slower (parsing) |
| Query speed | slower (re-parsed each time) | faster |
| Indexing (GIN), `@>` and `?` operators | no | yes |

```sql
DROP TABLE IF EXISTS profiles CASCADE;
CREATE TABLE profiles (
  id      int PRIMARY KEY,
  raw     json,
  data    jsonb
);
INSERT INTO profiles VALUES
  (1, '{"name": "Karan", "city": "Pune", "name": "K"}', '{"name": "Karan", "city": "Pune", "name": "K"}'),
  (2, '{"name":"Asha","langs":["sql","java"],"address":{"pin":411001}}',
      '{"name":"Asha","langs":["sql","java"],"address":{"pin":411001}}');
SELECT id, raw, data FROM profiles WHERE id = 1;
-- result:
--  id |                      raw                       |             data
-- ----+------------------------------------------------+-------------------------------
--   1 | {"name": "Karan", "city": "Pune", "name": "K"} | {"city": "Pune", "name": "K"}

SELECT data->>'name' AS name, data->'langs' AS langs, data #>> '{address,pin}' AS pin
FROM profiles WHERE id = 2;
-- result:
--  name |      langs      |  pin
-- ------+-----------------+--------
--  Asha | ["sql", "java"] | 411001

SELECT id FROM profiles WHERE data @> '{"city": "Pune"}';   -- contains -> 1
SELECT id FROM profiles WHERE data ? 'langs';                -- has key  -> 2
SELECT jsonb_set(data, '{city}', '"Mumbai"') AS moved FROM profiles WHERE id = 1;
-- result: {"city": "Mumbai", "name": "K"}
```
`->` returns JSON, `->>` returns **text**, `#>>` follows a **path**.

#### tsvector (full-text search)
```sql
DROP TABLE IF EXISTS articles CASCADE;
CREATE TABLE articles (
  id    int PRIMARY KEY,
  title text,
  doc   tsvector
);
INSERT INTO articles VALUES
  (1, 'Indexes make queries fast', to_tsvector('english', 'Indexes make queries fast')),
  (2, 'Backup your database daily', to_tsvector('english', 'Backup your database daily'));
SELECT id, doc FROM articles;
-- result:
--  id |                  doc
-- ----+---------------------------------------
--   1 | 'fast':4 'index':1 'make':2 'queri':3
--   2 | 'backup':1 'daili':4 'databas':3
-- (words are reduced to stems, stop-words like "your" removed, positions kept)

SELECT title FROM articles WHERE doc @@ to_tsquery('english', 'query');
-- result: Indexes make queries fast      ('query' and 'queries' share the stem 'queri')
```

### 10. Arrays (my addition – the tutorial only names them)
Any type can be an **array**: `int[]`, `text[]`, even 2-D `int[][]`. Arrays are **1-based** (first element is `[1]`).
```sql
DROP TABLE IF EXISTS student_skills CASCADE;
CREATE TABLE student_skills (
  name    text,
  skills  text[],
  marks   int[]
);
INSERT INTO student_skills VALUES
  ('Asha',  ARRAY['sql', 'java'],          '{78, 91, 85}'),
  ('Ravi',  '{python}',                    ARRAY[66, 72]),
  ('Neha',  ARRAY['sql', 'python', 'go'],  '{88}');

SELECT name, skills[1] AS first_skill, cardinality(skills) AS n_skills, marks FROM student_skills;
-- result:
--  name | first_skill | n_skills |   marks
-- ------+-------------+----------+------------
--  Asha | sql         |        2 | {78,91,85}
--  Ravi | python      |        1 | {66,72}
--  Neha | sql         |        3 | {88}

SELECT name FROM student_skills WHERE 'sql' = ANY (skills);            -- Asha, Neha
SELECT name FROM student_skills WHERE skills @> ARRAY['sql', 'python']; -- Neha (has both)
SELECT name, unnest(skills) AS skill FROM student_skills WHERE name = 'Neha';
-- result: one row per element -> (Neha, sql) (Neha, python) (Neha, go)

SELECT array_append(ARRAY[1,2], 3) AS appended, array_length(ARRAY[[1,2],[3,4]], 1) AS rows_2d;
-- result:  {1,2,3} | 2
```
Use arrays for small lists that belong to one row (tags, phone numbers). For data you search or join a lot, a separate table is usually better.

### 11. Range types (my addition)
A **range** holds a start and an end in **one value**. Built-in: `int4range`, `int8range`, `numrange`, `daterange`, `tsrange`, `tstzrange`. Brackets: `[` = include, `(` = exclude. Default form is `[start, end)`.
```sql
DROP TABLE IF EXISTS room_bookings CASCADE;
CREATE EXTENSION IF NOT EXISTS btree_gist;       -- lets "room WITH =" join a gist index
CREATE TABLE room_bookings (
  room     int,
  guest    text,
  stay     daterange,
  age_band int4range,
  EXCLUDE USING gist (room WITH =, stay WITH &&)  -- same room may not have overlapping stays
);
INSERT INTO room_bookings VALUES
  (101, 'Asha', '[2026-12-20, 2026-12-23)', '[18,25)'),
  (101, 'Ravi', '[2026-12-23, 2026-12-26)', '[26,40)'),   -- starts the day Asha leaves: OK
  (102, 'Neha', '[2026-12-21, 2026-12-22)', '[18,25)');

SELECT room, guest, stay, lower(stay) AS check_in, upper(stay) AS check_out,
       upper(stay) - lower(stay) AS nights
FROM room_bookings ORDER BY room, check_in;
-- result:
--  room | guest |          stay           |  check_in  | check_out  | nights
-- ------+-------+-------------------------+------------+------------+--------
--   101 | Asha  | [2026-12-20,2026-12-23) | 2026-12-20 | 2026-12-23 |      3
--   101 | Ravi  | [2026-12-23,2026-12-26) | 2026-12-23 | 2026-12-26 |      3
--   102 | Neha  | [2026-12-21,2026-12-22) | 2026-12-21 | 2026-12-22 |      1

SELECT guest FROM room_bookings WHERE stay @> date '2026-12-21';   -- Asha, Neha

SELECT int4range(1, 10) @> 10 AS has_10, int4range(1, 10, '[]') AS closed_range,
       numrange(1.5, 2.5) && numrange(2.0, 3.0) AS overlap;
-- result:
--  has_10 | closed_range | overlap
-- --------+--------------+---------
--  f      | [1,11)       | t
```
```sql
-- no-run
INSERT INTO room_bookings VALUES (101, 'Karan', '[2026-12-22, 2026-12-24)', '[18,25)');
-- ERROR:  conflicting key value violates exclusion constraint "room_bookings_room_stay_excl"
-- DETAIL:  Key (room, stay)=(101, [2026-12-22,2026-12-24)) conflicts with existing key (room, stay)=(101, [2026-12-20,2026-12-23)).
```

### Choosing a type (my addition)
| Data | Good choice |
|---|---|
| IDs | `int`/`bigint GENERATED ... AS IDENTITY`, or `uuid` |
| Names, emails | `text` (or `varchar(n)` if a max is a real rule) |
| Money, marks | `numeric(p,s)` |
| Measurements, science | `double precision` |
| Moments in time | `timestamptz` |
| Fixed list of states | `enum` or a lookup table |
| Flexible extra fields | `jsonb` |

### One line to remember
**Exact numbers → `numeric`; text → `text`; time → `timestamptz`; fixed choices → `enum`; lists → arrays; start/end → ranges; flexible docs → `jsonb`.**

## ===== MySQL vs PostgreSQL =====
Both are **open-source RDBMSs** that use **SQL** to store, manage and read data. They differ in **features, performance style and typical use**.
- **MySQL** is known for being **simple, fast and easy to use**.
- **PostgreSQL** is known for **advanced features, extensibility** and **following the SQL standard** closely.

### Comparison table
| Point | MySQL | PostgreSQL |
|---|---|---|
| Who develops it | owned by **Oracle** (open-source edition) | the **PostgreSQL Global Development Group** (community) |
| Main focus | speed and simplicity | advanced features and extensibility |
| Learning curve | easier for beginners to set up and manage | more features and customisation to learn |
| Typical app size | simple web apps | complex, large-scale apps |
| Advanced SQL | more limited | rich set of advanced and standard features |
| JSON | `JSON` type, fewer operators | `json` and **`jsonb`** with powerful operators and indexes |
| Typical uses | websites, blogs, e-commerce | analytics, enterprise systems, geospatial apps |
| Well-known users | WordPress, Joomla, Drupal | data warehouses, GIS apps, financial systems |

### Syntax differences you will meet (my addition)
| Task | MySQL | PostgreSQL |
|---|---|---|
| Auto number | `id INT AUTO_INCREMENT` | `id int GENERATED ALWAYS AS IDENTITY` (or `serial`) |
| List databases | `SHOW DATABASES;` | `\l` or `SELECT datname FROM pg_database;` |
| Switch database | `USE shop;` | `\c shop` (new connection) |
| List tables | `SHOW TABLES;` | `\dt` |
| Describe table | `DESCRIBE t;` | `\d t` |
| Upsert | `INSERT ... ON DUPLICATE KEY UPDATE` | `INSERT ... ON CONFLICT (...) DO UPDATE` |
| Case-insensitive LIKE | `LIKE` (depends on collation) | `ILIKE` |
| Get inserted row back | `LAST_INSERT_ID()` | `RETURNING ...` |
| Identifier quotes | `` `name` `` | `"name"` |
| String concat | `CONCAT(a, b)` | `a || b` or `concat(a, b)` |
| Boolean | `TINYINT(1)` alias | real `boolean` type |

Postgres-only features in one runnable block (my addition):
```sql
DROP TABLE IF EXISTS signups CASCADE;
CREATE TABLE signups (
  email   text PRIMARY KEY,
  name    text,
  city    text,
  visits  int DEFAULT 1
);
INSERT INTO signups VALUES ('asha@mail.com', 'Asha', 'Pune', 1), ('ravi@mail.com', 'Ravi', 'Delhi', 3),
                           ('neha@mail.com', 'Neha', 'Pune', 4);

-- upsert + RETURNING
INSERT INTO signups (email, name, city) VALUES ('asha@mail.com', 'Asha', 'Pune')
ON CONFLICT (email) DO UPDATE SET visits = signups.visits + 1
RETURNING email, visits;
-- result:  asha@mail.com | 2

-- case-insensitive match
SELECT name FROM signups WHERE name ILIKE 'a%';
-- result: Asha

-- first row per group
SELECT DISTINCT ON (city) city, name, visits FROM signups ORDER BY city, visits DESC;
-- result:
--  city  | name | visits
-- -------+------+--------
--  Delhi | Ravi |      3
--  Pune  | Neha |      4

-- conditional count
SELECT count(*) AS total, count(*) FILTER (WHERE city = 'Pune') AS from_pune FROM signups;
-- result:  3 | 2

-- number generator
SELECT g AS day_no FROM generate_series(1, 3) AS g;
-- result: 1, 2, 3
```

### How to choose
The choice depends on **what the app needs**, **performance needs** and **how complex the data work is**.

**Pick MySQL when:**
1. You want a **simple, easy-to-manage** database.
2. The app is mostly **reads** (read-heavy).
3. You build **websites, blogs or e-commerce** platforms.
4. **Fast simple queries** matter most.
5. You want **wide hosting and community support** (almost every cheap host offers it).

**Pick PostgreSQL when:**
1. You need **advanced SQL** and **standards compliance**.
2. The app runs **complex queries and transactions**.
3. You work with **JSON, geospatial or analytical** data.
4. **Data integrity and reliability** are critical.
5. You build **enterprise, financial or data-heavy** applications.

### One line to remember
**MySQL = simple and fast for typical web apps; PostgreSQL = feature-rich, strict and extensible for complex, data-critical apps.**

See also: [SQL basics notes](../../../sql/geeksforgeeks-notes/01-sql-basics/notes.md)

## ===== Mini project: Library starter database =====
(my addition) A tiny library DB that uses the types from this section.
```sql
DROP TABLE IF EXISTS loans, books, members CASCADE;
DROP TYPE IF EXISTS book_format CASCADE;
CREATE TYPE book_format AS ENUM ('paperback', 'hardcover', 'ebook');

CREATE TABLE members (
  member_id  int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name       text NOT NULL,
  joined_on  date NOT NULL,
  is_active  boolean DEFAULT true
);
CREATE TABLE books (
  book_id  int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title    text NOT NULL,
  format   book_format NOT NULL,
  tags     text[],
  price    numeric(7,2),
  extra    jsonb
);
CREATE TABLE loans (
  member_id int REFERENCES members,
  book_id   int REFERENCES books,
  period    daterange NOT NULL
);
INSERT INTO members (name, joined_on, is_active) VALUES
  ('Asha', '2026-01-10', true), ('Ravi', '2026-03-05', true), ('Neha', '2026-06-20', false);
INSERT INTO books (title, format, tags, price, extra) VALUES
  ('Learning SQL',       'paperback', ARRAY['sql','beginner'],   450.00, '{"pages": 320}'),
  ('Postgres Internals', 'hardcover', ARRAY['postgres','advanced'], 899.50, '{"pages": 610, "signed": true}'),
  ('Data Modelling',     'ebook',     ARRAY['design','sql'],     299.00, '{"pages": 210}');
INSERT INTO loans VALUES
  (1, 1, '[2026-12-01, 2026-12-15)'), (1, 2, '[2026-12-10, 2026-12-24)'), (2, 3, '[2026-12-18, 2027-01-01)');

-- 1. books tagged 'sql'
SELECT title FROM books WHERE 'sql' = ANY (tags) ORDER BY title;
-- result: Data Modelling, Learning SQL

-- 2. loans active on 20 Dec 2026
SELECT m.name, b.title FROM loans l JOIN members m USING (member_id) JOIN books b USING (book_id)
WHERE l.period @> date '2026-12-20' ORDER BY m.name;
-- result:
--  name |       title
-- ------+--------------------
--  Asha | Postgres Internals
--  Ravi | Data Modelling

-- 3. page count from jsonb, longest first
SELECT title, (extra->>'pages')::int AS pages FROM books ORDER BY pages DESC;
-- result: Postgres Internals 610, Learning SQL 320, Data Modelling 210

-- 4. how many days each member has been a member (on 2026-12-21)
SELECT name, date '2026-12-21' - joined_on AS days_member FROM members ORDER BY member_id;
-- result: Asha 345, Ravi 291, Neha 184

-- 5. count by enum format, in enum order
SELECT format, count(*) FROM books GROUP BY format ORDER BY format;
-- result: paperback 1, hardcover 1, ebook 1

-- 6. signed books
SELECT title FROM books WHERE extra @> '{"signed": true}';
-- result: Postgres Internals

-- 7. active vs inactive members in one row
SELECT count(*) FILTER (WHERE is_active) AS active, count(*) FILTER (WHERE NOT is_active) AS inactive FROM members;
-- result: 2 | 1
```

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
