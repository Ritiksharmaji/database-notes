# Mini project: Database lifecycle script
> Part of **Database Management** (GeeksforGeeks PostgreSQL tutorial, section 2). Notes are in my own words.

(my addition) One script that walks a database through its whole life: create → configure → rename → inspect → drop. Every step is checked with a catalog query.
```sql
DROP DATABASE IF EXISTS pgnotes_tmp_hostel;
DROP DATABASE IF EXISTS pgnotes_tmp_hostel_2027;
DROP ROLE IF EXISTS pgnotes_role_warden;
CREATE ROLE pgnotes_role_warden LOGIN;

-- 1. create with options
CREATE DATABASE pgnotes_tmp_hostel WITH OWNER = pgnotes_role_warden ENCODING = 'UTF8' CONNECTION LIMIT = 10;
COMMENT ON DATABASE pgnotes_tmp_hostel IS 'Hostel rooms and students';

-- 2. inspect it
SELECT datname, pg_get_userbyid(datdba) AS owner, datconnlimit,
       shobj_description(oid, 'pg_database') AS comment
FROM pg_database WHERE datname = 'pgnotes_tmp_hostel';
-- result:
--       datname       |        owner        | datconnlimit |          comment
-- --------------------+---------------------+--------------+---------------------------
--  pgnotes_tmp_hostel | pgnotes_role_warden |           10 | Hostel rooms and students

-- 3. configure default settings for every new session in it
ALTER DATABASE pgnotes_tmp_hostel SET timezone = 'Asia/Kolkata';
ALTER DATABASE pgnotes_tmp_hostel SET statement_timeout = '30s';
SELECT unnest(setconfig) AS setting FROM pg_db_role_setting
WHERE setdatabase = (SELECT oid FROM pg_database WHERE datname = 'pgnotes_tmp_hostel')
ORDER BY 1;
-- result:
--          setting
-- -------------------------
--  TimeZone=Asia/Kolkata
--  statement_timeout=30s

-- 4. new academic year: rename, raise the limit
ALTER DATABASE pgnotes_tmp_hostel RENAME TO pgnotes_tmp_hostel_2027;
ALTER DATABASE pgnotes_tmp_hostel_2027 CONNECTION LIMIT 50;

-- 5. is anyone using it?
SELECT count(*) AS sessions FROM pg_stat_activity WHERE datname = 'pgnotes_tmp_hostel_2027';
-- result: 0

-- 6. all databases owned by the warden
SELECT datname, datconnlimit FROM pg_database
WHERE datdba = (SELECT oid FROM pg_roles WHERE rolname = 'pgnotes_role_warden');
-- result:
--          datname         | datconnlimit
-- -------------------------+--------------
--  pgnotes_tmp_hostel_2027 |           50

-- 7. drop it and the role; the settings row disappears too
DROP DATABASE pgnotes_tmp_hostel_2027;
DROP ROLE pgnotes_role_warden;
SELECT count(*) AS leftover_settings FROM pg_db_role_setting
WHERE setdatabase NOT IN (SELECT oid FROM pg_database) AND setdatabase <> 0;
-- result: 0
```

---
← [DROP DATABASE](05-drop-database.md) | [Section overview](README.md) · [Quick view](notes.md)
