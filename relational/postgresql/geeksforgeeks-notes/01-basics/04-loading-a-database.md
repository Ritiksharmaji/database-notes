# Loading a Database
> Part of **PostgreSQL Basics** (GeeksforGeeks PostgreSQL tutorial, section 1). Notes are in my own words.

**Loading** a database means **filling a database from a file**: a backup (dump), a SQL script, or a data file like CSV.

Why we do it:
- **Restoring** a database from a backup.
- **Migrating** data to another server.
- **Filling tables** with an existing, often large, data set (e.g. a sample DB for practice).
- General **database maintenance** work.

## The four ways
| Method | File type | Tool |
|---|---|---|
| `pg_restore` | **custom** (`-Fc`) or **tar** (`-Ft`) or directory dump | command line |
| `psql` | **plain SQL** script (`.sql`) | command line (`psql -f`) or `\i` inside psql |
| CSV import | `.csv` | `COPY` / `\copy` |
| pgAdmin | same dump files | GUI "Restore..." dialog |

## My own sample database (my addition)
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

## Method 1: Load a plain `.sql` file with psql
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

## Method 2: Restore a dump with pg_restore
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

## Method 3: Import a CSV file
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

## Method 4: pgAdmin (GUI)
1. Open **pgAdmin**, connect to the server, and create an empty database: right-click **Databases → Create → Database**.
2. Type the database name and click **Save**.
3. Right-click the **new database** → **Restore...**.
4. Pick the backup file (e.g. a `.tar` or custom dump) and set the restore options.
5. Type or browse to the file path (e.g. `c:\sampledb\college.tar`) and click **Restore**.
6. Wait for the "Restoring backup ... completed" message.
7. Expand **Schemas → public → Tables** to check the tables were imported.

## About the tutorial's sample database
The tutorial's "DVD rental" sample models a **DVD rental shop** and contains: **15 tables, 1 trigger, 8 functions, 1 domain, 7 views, 13 sequences**. Loading it uses exactly the steps above:
1. Open **SQL Shell (psql)** and answer the prompts: `Server [localhost]`, `Database [postgres]`, `Port [5432]`, `Username [postgres]`, password.
2. `CREATE DATABASE dvdrental;`
3. Copy the `.tar` file to your machine, go to the PostgreSQL `bin` folder in Command Prompt, run `pg_restore -U postgres -d dvdrental <path>\dvdrental.tar`, enter the password.
4. Verify: `\c dvdrental` then `\dt`.

## Cleanup
```bash
dropdb pgnotes_tmp_college_copy
dropdb pgnotes_tmp_college
```

## One line to remember
**Plain `.sql` → `psql -f`; custom/tar dump → `pg_restore -d db`; CSV → `\copy`; then `\c db` + `\dt` to check.**

---
← [Installing PostgreSQL (Windows, Mac, Linux)](03-installing-postgresql.md) | [Section overview](README.md) · [Quick view](notes.md) | [PostgreSQL Data Types](05-postgresql-data-types.md) →
