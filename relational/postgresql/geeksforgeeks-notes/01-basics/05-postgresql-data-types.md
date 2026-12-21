# PostgreSQL Data Types
> Part of **PostgreSQL Basics** (GeeksforGeeks PostgreSQL tutorial, section 1). Notes are in my own words.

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

## 1. Numeric types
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

## 2. Monetary type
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

## 3. Character types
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

## 4. Binary type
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

## 5. Date/Time types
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

## 6. Boolean type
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

## 7. Enumerated (enum) types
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

## 8. Geometric types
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

## 9. Special-purpose types
| Name | Stores | Size |
|---|---|---|
| `uuid` | 128-bit universally unique identifier | 16 bytes |
| `json` | JSON kept **as text**, exactly as typed | variable |
| `jsonb` | JSON in a parsed **binary** form (fast to query, indexable) | variable |
| `inet` | one IPv4/IPv6 **host address** (optionally with netmask) | 7 or 19 bytes |
| `cidr` | an IPv4/IPv6 **network** block | 7 or 19 bytes |
| `macaddr` | a network card MAC address | 6 bytes |
| `tsvector` | a document prepared for **full-text search** | variable |

### uuid, inet, cidr, macaddr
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

### json vs jsonb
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

### tsvector (full-text search)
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

## 10. Arrays (my addition – the tutorial only names them)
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

## 11. Range types (my addition)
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

## Choosing a type (my addition)
| Data | Good choice |
|---|---|
| IDs | `int`/`bigint GENERATED ... AS IDENTITY`, or `uuid` |
| Names, emails | `text` (or `varchar(n)` if a max is a real rule) |
| Money, marks | `numeric(p,s)` |
| Measurements, science | `double precision` |
| Moments in time | `timestamptz` |
| Fixed list of states | `enum` or a lookup table |
| Flexible extra fields | `jsonb` |

## One line to remember
**Exact numbers → `numeric`; text → `text`; time → `timestamptz`; fixed choices → `enum`; lists → arrays; start/end → ranges; flexible docs → `jsonb`.**

---
← [Loading a Database](04-loading-a-database.md) | [Section overview](README.md) · [Quick view](notes.md) | [MySQL vs PostgreSQL](06-mysql-vs-postgresql.md) →
