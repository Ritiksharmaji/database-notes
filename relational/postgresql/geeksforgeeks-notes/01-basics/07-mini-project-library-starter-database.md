# Mini project: Library starter database
> Part of **PostgreSQL Basics** (GeeksforGeeks PostgreSQL tutorial, section 1). Notes are in my own words.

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

---
← [MySQL vs PostgreSQL](06-mysql-vs-postgresql.md) | [Section overview](README.md) · [Quick view](notes.md)
