# Restore a Database from a Backup
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

**Restoring** means rebuilding a database from a backup file, after accidental deletion, corruption or a system failure. In SQL Server it can be done in **SSMS** or with **T-SQL**. SQL Server backup files usually end in **`.bak`**.

## Walk-through: create, back up, drop, restore
**Steps 1–5: build some data** (shown in Postgres; the SQL Server version uses `CREATE DATABASE` + `USE`).
```sql
-- no-run  (SQL Server: database-level part)
CREATE DATABASE college;
USE college;
```
```sql
DROP TABLE IF EXISTS demo_student CASCADE;
CREATE TABLE demo_student (first_name VARCHAR(20), last_name VARCHAR(20), gender VARCHAR(10), age INT);
INSERT INTO demo_student VALUES
 ('Asha','Rao','Female',22), ('Ravi','Kumar','Male',23), ('Neha','Shah','Female',22),
 ('Karan','Mehta','Male',23), ('Isha','Patel','Female',23);
SELECT * FROM demo_student;
--  first_name | last_name | gender | age
-- ------------+-----------+--------+-----
--  Asha       | Rao       | Female |  22
--  Ravi       | Kumar     | Male   |  23
--  Neha       | Shah      | Female |  22
--  Karan      | Mehta     | Male   |  23
--  Isha       | Patel     | Female |  23
```

**Step 6: drop the database** – a database **cannot be dropped while someone is connected to it / using it**. Switch to another database first.
```sql
-- no-run  (SQL Server)
USE master;
DROP DATABASE college;
```

**Step 7: restore in SSMS (GUI)**
1. In Object Explorer, right-click **Databases** → **Restore Database...**
2. Choose **Device**, click **...**, **Add** the `.bak` file.
3. Click **OK**.
4. A message says the database was **restored successfully** → OK.
5. Refresh Object Explorer – the database is back.

## Restore with T-SQL (my addition, SQL Server)
```sql
-- no-run  (SQL Server)
-- what is inside the backup?
RESTORE HEADERONLY   FROM DISK = 'D:\backups\college.bak';
RESTORE FILELISTONLY FROM DISK = 'D:\backups\college.bak';   -- logical file names

-- simple full restore
RESTORE DATABASE college FROM DISK = 'D:\backups\college.bak' WITH RECOVERY;

-- restore under a new name / new file locations, overwriting if it exists
RESTORE DATABASE college_copy FROM DISK = 'D:\backups\college.bak'
WITH MOVE 'college'     TO 'D:\data\college_copy.mdf',
     MOVE 'college_log' TO 'D:\data\college_copy_log.ldf',
     REPLACE, STATS = 10;

-- full + differential + log, stop at a moment in time
RESTORE DATABASE college FROM DISK = 'D:\backups\college_full.bak' WITH NORECOVERY;
RESTORE DATABASE college FROM DISK = 'D:\backups\college_diff.bak' WITH NORECOVERY;
RESTORE LOG      college FROM DISK = 'D:\backups\college_log.trn'
WITH STOPAT = '2026-12-01 09:35:00', RECOVERY;
```
`NORECOVERY` = "more backups are coming, keep the DB closed"; `RECOVERY` = "finished, open the DB".

## The PostgreSQL equivalent
Also a database-level operation, so it runs from the shell. I tested this flow by hand with throwaway databases (all dropped afterwards):
```bash
# make a database with data and back it up
createdb sqlnotes_tmp_college
psql -X -q -d sqlnotes_tmp_college -c "CREATE TABLE demo_student(first_name TEXT, age INT);
  INSERT INTO demo_student VALUES ('Asha',22),('Ravi',23),('Neha',22);"
pg_dump -d sqlnotes_tmp_college -Fc -f college.dump     # custom format
pg_dump -d sqlnotes_tmp_college -f college.sql          # plain SQL

# "disaster": drop it (must not be connected to it)
dropdb sqlnotes_tmp_college

# restore A: custom format → pg_restore  (-C creates the DB; connect to postgres first)
pg_restore -C -d postgres college.dump
psql -X -d sqlnotes_tmp_college -c "SELECT count(*) FROM demo_student;"
#  count
# -------
#      3
# (1 row)

# restore B: into a new, empty database
createdb sqlnotes_tmp_college_copy
pg_restore -d sqlnotes_tmp_college_copy college.dump

# restore C: plain SQL dump → psql
createdb sqlnotes_tmp_college_sql
psql -X -q -d sqlnotes_tmp_college_sql -f college.sql     # prints one empty set_config row – that is normal
psql -X -d sqlnotes_tmp_college_sql -c "SELECT first_name FROM demo_student ORDER BY age, first_name;"
#  first_name
# ------------
#  Asha
#  Neha
#  Ravi
# (3 rows)

# overwrite an existing DB: drop objects first, then recreate them
pg_restore --clean --if-exists -d sqlnotes_tmp_college college.dump

# clean up
dropdb sqlnotes_tmp_college; dropdb sqlnotes_tmp_college_copy; dropdb sqlnotes_tmp_college_sql
```

| Same thing in | SQL Server | PostgreSQL |
|---|---|---|
| See backup contents | `RESTORE FILELISTONLY` / `HEADERONLY` | `pg_restore -l file.dump` |
| Restore full | `RESTORE DATABASE db FROM DISK='x.bak'` | `pg_restore -C -d postgres x.dump` or `psql -d db -f x.sql` |
| Restore under new name | `WITH MOVE ...` to new files | `createdb newname` + `pg_restore -d newname` |
| Overwrite existing | `WITH REPLACE` | `pg_restore --clean --if-exists` |
| Point-in-time | `RESTORE LOG ... WITH STOPAT` | base backup + WAL with `recovery_target_time` |

**One line to remember:** restore = take the backup file and rebuild the DB – `RESTORE DATABASE` in SQL Server, `pg_restore` / `psql -f` in Postgres – and always test your restores.

---

---
← [SQL Backup](15-sql-backup.md) | [Section overview](README.md) · [Quick view](notes.md) | [Object-Relational Mapping (ORM)](17-object-relational-mapping.md) →
