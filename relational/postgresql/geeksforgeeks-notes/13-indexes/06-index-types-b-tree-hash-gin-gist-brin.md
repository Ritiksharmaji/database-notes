# Index types: B-tree, Hash, GIN, GiST, BRIN (my addition)
> Part of **Indexes** (GeeksforGeeks PostgreSQL tutorial, section 13). Notes are in my own words.

Postgres has several **index methods** (`USING ...`). Each is good at different operators. List them with:
```sql
SELECT amname FROM pg_am WHERE amtype = 'i' ORDER BY amname;
--  amname
-- --------
--  brin
--  btree
--  gin
--  gist
--  hash
--  spgist
```

| Type | Good for | Operators | Typical use |
|---|---|---|---|
| **B-tree** (default) | Sorted data, equality and ranges | `=  <  <=  >  >=  BETWEEN  IN  IS NULL`, `LIKE 'abc%'` (with `C` collation or `text_pattern_ops`), `ORDER BY` | Almost everything: ids, names, dates, prices |
| **Hash** | **Equality only** | `=` | Long values compared only with `=` (tokens, hashes) |
| **GIN** (Generalized Inverted) | Values that **contain many items** | `@>  <@  &&  ?` and full-text `@@` | Arrays, `jsonb`, full-text search |
| **GiST** (Generalized Search Tree) | Geometry, ranges, "nearest" | `&&  <@  @>  <->` (distance) | Points/boxes, range types, PostGIS, exclusion constraints |
| **BRIN** (Block Range) | **Huge** tables where the value grows with insert order | `<  <=  =  >=  >` | Log/event timestamps, append-only tables |
| SP-GiST | Unbalanced trees (quadtree, radix) | like GiST | Phone prefixes, IP ranges, points |

## Hash
```sql
DROP TABLE IF EXISTS sessions CASCADE;
CREATE TABLE sessions (token text, user_id int);
INSERT INTO sessions SELECT md5(g::text), g FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_sessions_token_hash ON sessions USING hash (token);
ANALYZE sessions;

EXPLAIN (COSTS OFF) SELECT user_id FROM sessions WHERE token = md5('777');
--  Index Scan using idx_sessions_token_hash on sessions
--    Index Cond: (token = 'f1c1592588411002af340cbaedd6fc33'::text)

-- A hash index cannot do ranges:
EXPLAIN (COSTS OFF) SELECT user_id FROM sessions WHERE token > 'ff';
--  Seq Scan on sessions
--    Filter: (token > 'ff'::text)
```
Hash indexes can't be `UNIQUE`, can't be multicolumn and can't sort. A B-tree handles `=` almost as well, so use hash only when values are long and you only ever use `=`.

## GIN (arrays and jsonb)
```sql
DROP TABLE IF EXISTS docs CASCADE;
CREATE TABLE docs (id int, tags text[], info jsonb);
INSERT INTO docs
SELECT g,
       ARRAY['t' || (g % 100), 't' || (g % 7 + 200)],
       jsonb_build_object('lang', CASE WHEN g % 50 = 0 THEN 'hi' ELSE 'en' END)
FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_docs_tags ON docs USING gin (tags);
CREATE INDEX idx_docs_info ON docs USING gin (info);
ANALYZE docs;

EXPLAIN (COSTS OFF) SELECT count(*) FROM docs WHERE tags @> ARRAY['t42'];
--  Aggregate
--    ->  Bitmap Heap Scan on docs
--          Recheck Cond: (tags @> '{t42}'::text[])
--          ->  Bitmap Index Scan on idx_docs_tags
--                Index Cond: (tags @> '{t42}'::text[])
SELECT count(*) FROM docs WHERE tags @> ARRAY['t42'];
--  count
-- -------
--   1000

EXPLAIN (COSTS OFF) SELECT count(*) FROM docs WHERE info @> '{"lang":"hi"}';
--  Aggregate
--    ->  Bitmap Heap Scan on docs
--          Recheck Cond: (info @> '{"lang": "hi"}'::jsonb)
--          ->  Bitmap Index Scan on idx_docs_info
--                Index Cond: (info @> '{"lang": "hi"}'::jsonb)
SELECT count(*) FROM docs WHERE info @> '{"lang":"hi"}';
--  count
-- -------
--   2000
```
GIN stores **each element** (each tag, each json key/value) with the list of rows that contain it — like a book index pointing one word to many pages. GIN scans are always **bitmap** scans.

## GiST (points, nearest neighbour)
```sql
DROP TABLE IF EXISTS places CASCADE;
CREATE TABLE places (id int, pos point);
INSERT INTO places SELECT g, point(g % 1000, g / 1000) FROM generate_series(1, 100000) AS g;
CREATE INDEX idx_places_pos ON places USING gist (pos);
ANALYZE places;

-- 3 places nearest to (500.2, 50.1)
EXPLAIN (COSTS OFF) SELECT id FROM places ORDER BY pos <-> point(500.2, 50.1) LIMIT 3;
--  Limit
--    ->  Index Scan using idx_places_pos on places
--          Order By: (pos <-> '(500.2,50.1)'::point)
SELECT id, pos FROM places ORDER BY pos <-> point(500.2, 50.1) LIMIT 3;
--   id   |   pos
-- -------+----------
--  50500 | (500,50)
--  50501 | (501,50)
--  51500 | (500,51)

-- points inside a box
SELECT count(*) FROM places WHERE pos <@ box(point(10,10), point(12,12));
--  count
-- -------
--      9
```
The `Order By:` line under the Index Scan means the index itself returns rows **nearest first** — no sort needed.

## BRIN (big, naturally ordered tables)
```sql
DROP TABLE IF EXISTS logs CASCADE;
CREATE TABLE logs (id bigint, logged_at timestamp, msg text);
INSERT INTO logs
SELECT g, timestamp '2026-01-01' + g * interval '1 minute', 'm'
FROM generate_series(1, 500000) AS g;
CREATE INDEX idx_logs_brin ON logs USING brin (logged_at);
ANALYZE logs;

EXPLAIN (COSTS OFF)
SELECT count(*) FROM logs WHERE logged_at >= '2026-03-01' AND logged_at < '2026-03-02';
--  Aggregate
--    ->  Bitmap Heap Scan on logs
--          Recheck Cond: ((logged_at >= '2026-03-01 00:00:00'::timestamp without time zone) AND (logged_at < '2026-03-02 00:00:00'::timestamp without time zone))
--          ->  Bitmap Index Scan on idx_logs_brin
--                Index Cond: ((logged_at >= '2026-03-01 00:00:00'::timestamp without time zone) AND (logged_at < '2026-03-02 00:00:00'::timestamp without time zone))
SELECT count(*) FROM logs WHERE logged_at >= '2026-03-01' AND logged_at < '2026-03-02';
--  count
-- -------
--   1440

CREATE INDEX idx_logs_btree ON logs (logged_at);
SELECT relname, pg_size_pretty(pg_relation_size(oid)) AS size
FROM pg_class WHERE relname IN ('logs', 'idx_logs_brin', 'idx_logs_btree') ORDER BY relname;
--     relname     | size
-- ----------------+-------
--  idx_logs_brin  | 24 kB
--  idx_logs_btree | 11 MB
--  logs           | 25 MB
```
BRIN stores only the **min and max per block range** (128 pages by default). It is tiny (24 kB vs 11 MB here) but only works when the column's value **follows the physical order** of rows. On randomly ordered data it is useless.

**In short:** B-tree by default; Hash for pure `=`; GIN for "contains" (arrays, jsonb, full text); GiST for geometry/ranges/nearest; BRIN for huge time-ordered tables.

---
← [Multicolumn Indexes](05-multicolumn-indexes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Partial, expression and covering indexes (my addition)](07-partial-expression-and-covering-indexes.md) →
