# SQL Backup
> Part of **Advanced SQL and Databases** (GeeksforGeeks SQL tutorial, section 13). Notes are in my own words.

A **backup** is a **separate copy** of the database that can be used to **recover** after data loss, corruption or a failed change.

In **SQL Server** a backup can be taken in two ways:
- **SSMS** (SQL Server Management Studio) – the graphical tool: right-click database → Tasks → Back Up.
- **T-SQL** – the `BACKUP DATABASE` command in a query window.

## SQL Server syntax
```sql
-- no-run  (SQL Server)
BACKUP DATABASE database_name
TO backup_device [ ,...n ]          -- DISK = 'file' or TAPE = 'device'; 1 to 64 devices
[ WITH with_options [ ,...n ] ];
```

## SQL Server backup variations
```sql
-- no-run  (SQL Server)
-- 1. full backup to a file
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB_full.bak';

-- 2. differential (changes since the last full backup)
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB_diff.bak' WITH DIFFERENTIAL;

-- 3. one data file (needs the file's logical name)
BACKUP DATABASE CollegeDB FILE = 'CollegeDB_data' TO DISK = 'D:\backups\CollegeDB_file.bak';

-- 4. one filegroup
BACKUP DATABASE CollegeDB FILEGROUP = 'PRIMARY' TO DISK = 'D:\backups\CollegeDB_fg.bak';

-- 5. split (striped) across several smaller files – all are needed to restore
BACKUP DATABASE CollegeDB TO DISK = 'D:\b\part1.bak', DISK = 'E:\b\part2.bak', DISK = 'F:\b\part3.bak';

-- 6. password on the backup (needed again at restore; old feature, not real encryption)
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH PASSWORD = '<password>';

-- 7. progress messages: every 10% by default, or every 2%
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH STATS;
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH STATS = 2;

-- 8. a description (max 255 characters) shown when restoring
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak'
WITH DESCRIPTION = 'Full backup before the semester results import';

-- 9. mirrored backup: identical copies, ideally on different drives (Enterprise edition)
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak'
MIRROR TO DISK = 'E:\backups\CollegeDB.bak' WITH FORMAT;

-- 10. several options together
BACKUP DATABASE CollegeDB TO DISK = 'D:\backups\CollegeDB.bak' WITH FORMAT, STATS, PASSWORD = '<password>';

-- (my addition) transaction-log backup, for point-in-time restore
BACKUP LOG CollegeDB TO DISK = 'D:\backups\CollegeDB_log.trn';
```

Worked example (SQL Server):
```sql
-- no-run  (SQL Server)
CREATE DATABASE CollegeDB;
USE CollegeDB;
BACKUP DATABASE CollegeDB
TO DISK = 'D:\backups\CollegeDB.bak'
WITH FORMAT,                          -- start a fresh media set (overwrite headers)
     MEDIANAME = 'CollegeBackups',    -- name of the media set
     NAME = 'Full backup of CollegeDB';  -- name of this backup
```

| Option | Meaning |
|---|---|
| `FORMAT` | create a new media set, overwriting old backup headers |
| `MEDIANAME` | name for the media set |
| `NAME` | name for this backup set |
| `DIFFERENTIAL` | only changes since last full backup |
| `STATS [= n]` | progress every n percent (default 10) |
| `DESCRIPTION` | free text, up to 255 characters |

## The same in PostgreSQL
Postgres has **no `BACKUP DATABASE` SQL command**. Logical backups are made with command-line tools:

| Tool | What it does |
|---|---|
| `pg_dump` | backs up **one database** (as SQL text or an archive) |
| `pg_dumpall` | backs up **all databases** + global objects (roles, tablespaces) as SQL |
| `pg_restore` | restores **archive-format** dumps (custom `-Fc`, directory `-Fd`, tar `-Ft`) |
| `psql -f` | restores **plain SQL** dumps |
| `pg_basebackup` (my addition) | physical copy of the whole cluster; with WAL archiving gives point-in-time recovery |

```bash
# 1. plain SQL dump (readable text; restore with psql)
pg_dump -d collegedb -f collegedb.sql

# 2. custom-format archive (compressed; restore with pg_restore; can pick objects)
pg_dump -d collegedb -Fc -f collegedb.dump

# 3. directory format, 4 parallel jobs (fast for big databases)
pg_dump -d collegedb -Fd -j 4 -f collegedb_dir

# 4. one table only, or schema only, or data only
pg_dump -d collegedb -t student -f student.sql
pg_dump -d collegedb --schema-only -f schema.sql
pg_dump -d collegedb --data-only   -f data.sql

# 5. everything on the server, including roles
pg_dumpall -f all_databases.sql

# 6. see what is inside a custom-format archive
pg_restore -l collegedb.dump
```

I tested this by hand on a throwaway database:
```bash
createdb sqlnotes_tmp_backup
psql -X -q -d sqlnotes_tmp_backup -c "CREATE TABLE student(id INT PRIMARY KEY, name TEXT);
  INSERT INTO student VALUES (1,'Asha'),(2,'Ravi'),(3,'Neha');"
pg_dump -d sqlnotes_tmp_backup -Fc -f backup.dump
pg_restore -l backup.dump | grep TABLE
# 217; 1259 47026 TABLE public student postgres          <- ids and owner name differ per machine
# 3826; 0 47026 TABLE DATA public student postgres
dropdb sqlnotes_tmp_backup
```

| Same thing in | SQL Server | PostgreSQL |
|---|---|---|
| Full backup | `BACKUP DATABASE db TO DISK='x.bak'` | `pg_dump -Fc -d db -f x.dump` |
| All databases + logins | back up each DB + `master` | `pg_dumpall -f all.sql` |
| Differential / log backup | `WITH DIFFERENTIAL` / `BACKUP LOG` | `pg_basebackup` + WAL archiving (no logical differential) |
| Progress | `WITH STATS` | `pg_dump -v` (verbose) |
| Split / parallel | several `DISK =` targets | `-Fd -j N` |

**One line to remember:** SQL Server backs up with `BACKUP DATABASE`; Postgres uses `pg_dump` (one DB), `pg_dumpall` (all) and `pg_basebackup` (physical).

---
← [Database Recovery Techniques](14-database-recovery-techniques.md) | [Section overview](README.md) · [Quick view](notes.md) | [Restore a Database from a Backup](16-restore-a-database-from-a-backup.md) →
