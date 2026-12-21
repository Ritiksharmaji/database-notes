# LOWER()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`LOWER(string)`** returns the string with every uppercase letter turned into **lowercase**, following the database's **locale** rules.

Uses: the same two as `UPPER` — making text consistent (emails, usernames) and **case-insensitive** searches.

## Syntax
```sql
-- no-run
LOWER(string)      -- string can be char, varchar or text (literal or column)
```

### Example
```sql
SELECT LOWER('PostgreSQL') AS lower_text;
--  lower_text
-- ------------
--  postgresql
```

## Working: with a table
```sql
DROP TABLE IF EXISTS books CASCADE;
CREATE TABLE books (
  book_id    int PRIMARY KEY,
  book_title text NOT NULL,
  category   text NOT NULL
);
INSERT INTO books VALUES
  (1, 'Learning SQL',         'Programming'),
  (2, 'The Alchemist',        'Fiction'),
  (3, 'Clean Code',           'PROGRAMMING'),
  (4, 'Python Crash Course',  'programming'),
  (5, 'Wings of Fire',        'Biography');

-- Convert book titles to lowercase
SELECT LOWER(book_title) AS lower_book_title
FROM books ORDER BY book_title;
--   lower_book_title
-- ---------------------
--  clean code
--  learning sql
--  python crash course
--  the alchemist
--  wings of fire

-- LOWER in WHERE: case-insensitive category search
SELECT book_title, category
FROM books
WHERE LOWER(category) = 'programming'
ORDER BY book_id;
--      book_title      |  category
-- ---------------------+-------------
--  Learning SQL        | Programming
--  Clean Code          | PROGRAMMING
--  Python Crash Course | programming
```

## Keep data clean at insert time (my addition)
Instead of lowering on every search, store the normalised value and enforce it:
```sql
DROP TABLE IF EXISTS app_users CASCADE;
CREATE TABLE app_users (
  user_id int PRIMARY KEY,
  email   text NOT NULL
);
CREATE UNIQUE INDEX idx_app_users_email_ci ON app_users (LOWER(email));   -- unique ignoring case

INSERT INTO app_users VALUES (1, 'Asha.Rao@Mail.in');
INSERT INTO app_users VALUES (2, 'asha.rao@mail.in') ON CONFLICT DO NOTHING;  -- same email, other case
SELECT COUNT(*) AS users FROM app_users;
--  users
-- -------
--      1
```

**One line to remember:** `LOWER` turns letters into small letters; pair `LOWER(col)` with an expression index for fast case-insensitive search.

---
← [UPPER()](12-upper.md) | [Section overview](README.md) · [Quick view](notes.md) | [REPLACE()](14-replace.md) →
