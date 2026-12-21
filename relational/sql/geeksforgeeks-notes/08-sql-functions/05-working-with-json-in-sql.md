# Working With JSON in SQL
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

**JSON** is a light text format for sending and storing data (very common in web and mobile apps). Databases now let you keep JSON in a column and query inside it.

## How SQL Server stores JSON (the page's dialect)
- SQL Server has **no special JSON type** (before 2025): JSON lives in an **NVARCHAR** column, usually `NVARCHAR(MAX)` (up to 2 GB).
- It is handled as **plain text** that built-in functions can parse.
- It works together with normal tables, **OLTP**, **temporal** tables and **columnstore** indexes.
- On the client side JSON is just a **JavaScript object**.
- JSON functions are available from **SQL Server 2016**.
- Useful when moving data from NoSQL stores (like MongoDB) into SQL Server.

**Postgres is different:** it has real types — `json` (keeps the text as typed) and **`jsonb`** (binary, parsed, can be indexed). Use `jsonb` almost always. (my addition)

```sql
SELECT '{"b":1, "a":2, "a":3}'::json  AS as_json,
       '{"b":1, "a":2, "a":3}'::jsonb AS as_jsonb;
--          as_json        |     as_jsonb
-- ------------------------+------------------
--  {"b":1, "a":2, "a":3}  | {"a": 3, "b": 1}
```
`jsonb` removes duplicate keys (last one wins) and reorders keys.

## JSON path basics
| Path | Meaning |
|---|---|
| `$` | the whole document |
| `$.name` | the `name` property |
| `$.skills[0]` | first array element (0-based) |
| `$.address.city` | nested property |

## SQL Server JSON functions (no-run)
```sql
-- no-run
-- SQL Server (T-SQL)
CREATE TABLE students (
  id   INT IDENTITY NOT NULL PRIMARY KEY,
  info NVARCHAR(MAX)
);

SELECT ISJSON('{"a":1}');                                  -- 1 = valid, 0 = not valid
SELECT JSON_VALUE(info, '$.address.city') FROM students;   -- one scalar value
SELECT JSON_QUERY(info, '$.skills')       FROM students;   -- an object or array
UPDATE students SET info = JSON_MODIFY(info, '$.address.city', 'Mumbai') WHERE id = 2;

SELECT id, name FROM students FOR JSON AUTO;               -- rows -> JSON (auto nesting)
SELECT id AS 'student.id', name AS 'student.name'
FROM students FOR JSON PATH, ROOT('students');             -- you control the shape

-- import a JSON file, check it, then split it into rows
DECLARE @j NVARCHAR(MAX);
SELECT @j = BulkColumn FROM OPENROWSET(BULK 'C:\data\students.json', SINGLE_CLOB) AS f;
IF ISJSON(@j) = 1
  SELECT * FROM OPENJSON(@j) WITH (name VARCHAR(100) '$.name', age INT '$.age');
```
- `FOR JSON AUTO` builds nesting from the tables in the query; `FOR JSON PATH` lets you choose the shape with dotted aliases.
- `OPENROWSET(BULK ..., SINGLE_CLOB)` reads a file as one text value (`SINGLE_NCLOB` = Unicode text, `SINGLE_BLOB` = binary). It is OPENROWSET that **reads the file**; OPENJSON then **parses** it.
- `OPENJSON` without `WITH` returns `key`, `value`, `type` columns. Type codes: **1** string, **2** number, **3** boolean, **4** array, **5** object (0 = null). By default it only looks at the **top level**.
- `JSON_MODIFY` can **update, insert or delete** (set to NULL) one value without rewriting the document yourself.

**Azure SQL Database** has the same native JSON support (`JSON_VALUE`, `JSON_QUERY`, `JSON_MODIFY`, `OPENJSON`). Benefits listed: simpler handling (no extra parsing layer), easy query/update with built-ins, faster than doing string work yourself, and mixing relational with semi-structured data.

## The same ideas in PostgreSQL
| SQL Server | PostgreSQL |
|---|---|
| `ISJSON(x)` | `x IS JSON` / `pg_input_is_valid(x, 'jsonb')` |
| `JSON_VALUE(j, '$.a')` | `j->>'a'` or `JSON_VALUE(j, '$.a')` (PG 17) |
| `JSON_QUERY(j, '$.a')` | `j->'a'` or `JSON_QUERY(j, '$.a')` (PG 17) |
| `JSON_MODIFY(j, '$.a', v)` | `jsonb_set(j, '{a}', v)` |
| `FOR JSON` | `jsonb_agg`, `jsonb_build_object`, `row_to_json` |
| `OPENJSON(j) WITH (...)` | `jsonb_to_recordset` / `JSON_TABLE` (PG 17) |

### Operators: `->`, `->>`, `#>>`
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","age":21,"skills":["SQL","Java"],"address":{"city":"Pune","pin":"411001"}}'),
 (2, '{"name":"Ravi","age":23,"skills":["Python"],"address":{"city":"Delhi","pin":"110001"}}'),
 (3, '{"name":"Neha","age":22,"skills":["SQL","React","Go"],"address":{"city":"Pune","pin":"411045"}}');

SELECT id,
       info->'name'              AS as_json,     -- -> returns jsonb
       info->>'name'             AS as_text,     -- ->> returns text
       info->'address'->>'city'  AS city,
       info#>>'{address,pin}'    AS pin,         -- path in one go
       info->'skills'->>0        AS first_skill
FROM student_profiles ORDER BY id;
--  id | as_json | as_text | city  |  pin   | first_skill
-- ----+---------+---------+-------+--------+------------
--   1 | "Asha"  | Asha    | Pune  | 411001 | SQL
--   2 | "Ravi"  | Ravi    | Delhi | 110001 | Python
--   3 | "Neha"  | Neha    | Pune  | 411045 | SQL
```

### Filtering: `@>` (contains) and `?` (key exists)
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","age":21,"skills":["SQL","Java"],"address":{"city":"Pune","pin":"411001"}}'),
 (2, '{"name":"Ravi","age":23,"skills":["Python"],"address":{"city":"Delhi","pin":"110001"}}'),
 (3, '{"name":"Neha","age":22,"skills":["SQL","React","Go"],"address":{"city":"Pune","pin":"411045"}}');

-- who knows SQL?
SELECT info->>'name' AS knows_sql
FROM student_profiles
WHERE info @> '{"skills":["SQL"]}'
ORDER BY 1;
--  knows_sql
-- -----------
--  Asha
--  Neha

-- older than 21 (cast text to int first)
SELECT info->>'name' AS older
FROM student_profiles
WHERE info ? 'age' AND (info->>'age')::int > 21
ORDER BY 1;
--  older
-- -------
--  Neha
--  Ravi
```

### Arrays to rows: `jsonb_array_elements`
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","skills":["SQL","Java"]}'),
 (2, '{"name":"Ravi","skills":["Python"]}');

SELECT p.info->>'name' AS name, s.skill
FROM student_profiles p,
     jsonb_array_elements(p.info->'skills') AS s(skill)
ORDER BY 1, 2;
--  name |  skill
-- ------+----------
--  Asha | "Java"
--  Asha | "SQL"
--  Ravi | "Python"
```
Use `jsonb_array_elements_text` if you want plain text without quotes.

### Building JSON (like FOR JSON)
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha"}'), (2, '{"name":"Ravi"}'), (3, '{"name":"Neha"}');

SELECT jsonb_build_object('id', 7, 'name', 'Karan',
                          'tags', jsonb_build_array('new', 'sql')) AS one_object;
--                     one_object
-- ----------------------------------------------------
--  {"id": 7, "name": "Karan", "tags": ["new", "sql"]}

SELECT jsonb_agg(jsonb_build_object('id', id, 'name', info->>'name') ORDER BY id) AS all_rows
FROM student_profiles;
--                                      all_rows
-- -----------------------------------------------------------------------------------
--  [{"id": 1, "name": "Asha"}, {"id": 2, "name": "Ravi"}, {"id": 3, "name": "Neha"}]
```

### Changing JSON (like JSON_MODIFY)
```sql
DROP TABLE IF EXISTS student_profiles CASCADE;
CREATE TABLE student_profiles (id int PRIMARY KEY, info jsonb);
INSERT INTO student_profiles VALUES
 (1, '{"name":"Asha","age":21}'),
 (2, '{"name":"Ravi","address":{"city":"Delhi"}}'),
 (3, '{"name":"Neha"}');

UPDATE student_profiles SET info = jsonb_set(info, '{address,city}', '"Mumbai"') WHERE id = 2; -- update
UPDATE student_profiles SET info = info || '{"verified": true}' WHERE id = 3;                  -- insert key
UPDATE student_profiles SET info = info - 'age' WHERE id = 1;                                  -- delete key

SELECT id, info FROM student_profiles ORDER BY id;
--  id |                     info
-- ----+----------------------------------------------
--   1 | {"name": "Asha"}
--   2 | {"name": "Ravi", "address": {"city": "Mumbai"}}
--   3 | {"name": "Neha", "verified": true}
```

### Validating and parsing (like ISJSON / OPENJSON)
```sql
SELECT '{"a":1}' IS JSON         AS valid,
       '{a:1}'   IS JSON         AS invalid,
       '[1,2]'   IS JSON ARRAY   AS is_array;
--  valid | invalid | is_array
-- -------+---------+---------
--  t     | f       | t

SELECT * FROM jsonb_to_recordset('[{"name":"Asha","age":21},{"name":"Ravi","age":23}]')
         AS x(name text, age int);
--  name | age
-- ------+-----
--  Asha |  21
--  Ravi |  23

SELECT key, jsonb_typeof(value) AS kind
FROM jsonb_each('{"name":"Asha","age":21,"ok":true,"skills":["SQL"],"addr":{"c":"Pune"}}')
ORDER BY key;
--   key   |  kind
-- --------+---------
--  addr   | object
--  age    | number
--  name   | string
--  ok     | boolean
--  skills | array
```

### SQL/JSON standard functions in PostgreSQL 17 (my addition)
PG 17 added the same names SQL Server uses, so the page's style works here too.
```sql
SELECT JSON_VALUE(j, '$.name')          AS name,
       JSON_VALUE(j, '$.skills[1]')     AS second_skill,
       JSON_QUERY(j, '$.address')       AS address,
       JSON_EXISTS(j, '$.age')          AS has_age
FROM (SELECT '{"name":"Asha","age":21,"skills":["SQL","Java"],"address":{"city":"Pune"}}'::jsonb AS j) t;
--  name | second_skill |     address      | has_age
-- ------+--------------+------------------+--------
--  Asha | Java         | {"city": "Pune"} | t

SELECT jt.*
FROM JSON_TABLE('[{"name":"Asha","age":21},{"name":"Ravi","age":23}]'::jsonb, '$[*]'
       COLUMNS (name text PATH '$.name', age int PATH '$.age')) AS jt;
--  name | age
-- ------+-----
--  Asha |  21
--  Ravi |  23
```

**In short:** `->` gives JSON, `->>` gives text, `@>` tests "contains", `jsonb_set` edits, `jsonb_array_elements` turns an array into rows.

---
← [Statistical Functions in SQL](04-statistical-functions-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Data Type Conversion in SQL](06-data-type-conversion-in-sql.md) →
