# Regular Expressions in SQL
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

A **regular expression (regex)** is a pattern that describes text. With regex you can **search, match, pull out and replace** text in ways that `LIKE` and simple string functions cannot.

## The three regex functions on the page (Oracle / MySQL 8 style)
| Function | What it does | PostgreSQL |
|---|---|---|
| `REGEXP_LIKE(s, 'pat')` | TRUE/FALSE — does it match? (used in WHERE) | `s ~ 'pat'` or `regexp_like(s, 'pat')` (PG 15+) |
| `REGEXP_REPLACE(s, 'pat', 'new')` | replace matches | `regexp_replace(s, 'pat', 'new', 'g')` |
| `REGEXP_SUBSTR(s, 'pat', start, occurrence, flags)` | return the matching part | `regexp_substr(...)` (PG 15+) or `substring(s FROM 'pat')` |

```sql
-- no-run
-- Oracle style from the page
SELECT * FROM products WHERE REGEXP_LIKE(product_name, '^A');
SELECT REGEXP_REPLACE(phone, '[^0-9]', '') FROM contacts;
SELECT REGEXP_SUBSTR(email, '@[^.]+', 1, 1) FROM users;
```
Note: Oracle's `REGEXP_REPLACE` replaces **all** matches by default; Postgres replaces only the **first** unless you add the `'g'` flag.

## Postgres regex operators (my addition, but used everywhere)
| Operator | Meaning |
|---|---|
| `~` | matches (case-sensitive) |
| `~*` | matches (case-insensitive) |
| `!~` | does not match |
| `!~*` | does not match (case-insensitive) |
| `SIMILAR TO` | SQL-standard mix of LIKE and regex |

## Basic regex syntax
| Symbol | Meaning | Example pattern | Matches |
|---|---|---|---|
| `.` | any one character (not newline) | `r.m` | ram, rim |
| `^` | start of string | `^A` | Asha |
| `$` | end of string | `a$` | Neha |
| `\|` | OR | `cat\|dog` | cat, dog |
| `*` | 0 or more of previous | `ab*` | a, ab, abbb |
| `+` | 1 or more of previous | `ab+` | ab, abbb |
| `?` | 0 or 1 of previous | `colou?r` | color, colour |
| `{n}` | exactly n | `[0-9]{6}` | 411001 |
| `{n,}` | n or more | `[0-9]{3,}` | 999, 12345 |
| `{n,m}` | between n and m | `[a-z]{2,4}` | in, com |
| `[abc]` | one of these | `[aeiou]` | any vowel |
| `[^abc]` | none of these | `[^0-9]` | a non-digit |
| `[a-z]` | range | `[A-Z]` | a capital letter |
| `\` | escape a special char | `\.` | a real dot |
| `\b` | word boundary (Postgres: `\y`, or `\m` start / `\M` end) | `\ycat\y` | "cat" not "catalog" |
| `\B` | not a word boundary (Postgres: `\Y`) | | |
| `(abc)` | group | `(ab)+` | abab |
| `\1` | back-reference to group 1 | `(\w)\1` | "aa", "bb" |

## Common patterns
| Purpose | Pattern |
|---|---|
| Email | `^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$` |
| Digits only | `^[0-9]+$` |
| http/https URL | `https?://[^ ]+` |
| Letters and digits only | `^[A-Za-z0-9]+$` |

## Use cases
1. **Validation** — check data has the right format (email, PIN code).
2. **Cleaning** — remove unwanted characters or extra spaces.
3. **Extraction** — pull out a domain, a URL, a number.

## Examples (one table for all)
```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (id int, name text, email text, phone text, note text);
INSERT INTO contacts VALUES
 (1, 'Asha',   'asha.rao@mail.com',     '+91 98765-43210', 'see https://shop.example.com/offer now'),
 (2, 'Ravi',   'ravi@@mail',            '(022) 2345 6789', 'no link'),
 (3, 'Neha',   'neha_k@college.edu.in', '98765 11111',     'docs at http://docs.example.org and https://x.io'),
 (4, 'karan',  'Karan99@mail.com',      '12345',           'call me'),
 (5, 'Arjun2', 'arjun@mail',            '999',             'ok');

-- 1. Validate emails
SELECT name, email FROM contacts
WHERE email ~ '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'
ORDER BY id;
--  name  |         email
-- -------+-----------------------
--  Asha  | asha.rao@mail.com
--  Neha  | neha_k@college.edu.in
--  karan | Karan99@mail.com

-- 2. Names starting with A (case-sensitive) and with k/K (case-insensitive)
SELECT name FROM contacts WHERE name ~ '^A' ORDER BY id;
--   name
-- --------
--  Asha
--  Arjun2
SELECT name FROM contacts WHERE name ~* '^k' ORDER BY id;
--  name
-- -------
--  karan

-- 3. Names that contain a digit / do not contain a digit
SELECT name FROM contacts WHERE name ~ '[0-9]' ORDER BY id;
--   name
-- --------
--  Arjun2
SELECT name FROM contacts WHERE name !~ '[0-9]' ORDER BY id;
--  name
-- -------
--  Asha
--  Ravi
--  Neha
--  karan
```

```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (id int, name text, email text, phone text, note text);
INSERT INTO contacts VALUES
 (1, 'Asha',   'asha.rao@mail.com',     '+91 98765-43210', 'see https://shop.example.com/offer now'),
 (2, 'Ravi',   'ravi@@mail',            '(022) 2345 6789', 'no link'),
 (3, 'Neha',   'neha_k@college.edu.in', '98765 11111',     'docs at http://docs.example.org and https://x.io'),
 (4, 'karan',  'Karan99@mail.com',      '12345',           'call me'),
 (5, 'Arjun2', 'arjun@mail',            '999',             'ok');

-- 4. Clean phone numbers: [^0-9] = any non-digit, replace with '' everywhere ('g')
SELECT name, regexp_replace(phone, '[^0-9]', '', 'g') AS digits_only
FROM contacts ORDER BY id;
--   name  | digits_only
-- --------+--------------
--  Asha   | 919876543210
--  Ravi   | 02223456789
--  Neha   | 9876511111
--  karan  | 12345
--  Arjun2 | 999

-- 5. Domain part after @ (up to the first dot)
SELECT name, substring(email FROM '@[^.]+')       AS with_at,
             (regexp_match(email, '@([^.]+)'))[1] AS group_only
FROM contacts ORDER BY id;
--   name  | with_at  | group_only
-- --------+----------+-----------
--  Asha   | @mail    | mail
--  Ravi   | @@mail   | @mail
--  Neha   | @college | college
--  karan  | @mail    | mail
--  Arjun2 | @mail    | mail

-- 6. First URL in a note (NULL when none)
SELECT name, regexp_substr(note, 'https?://[^ ]+') AS first_url
FROM contacts ORDER BY id;
--   name  |           first_url
-- --------+--------------------------------
--  Asha   | https://shop.example.com/offer
--  Ravi   |
--  Neha   | http://docs.example.org
--  karan  |
--  Arjun2 |

-- 7. ALL URLs, one per row
SELECT name, m[1] AS url
FROM contacts, regexp_matches(note, '(https?://[^ ]+)', 'g') AS m
ORDER BY id, 2;
--  name |              url
-- ------+--------------------------------
--  Asha | https://shop.example.com/offer
--  Neha | http://docs.example.org
--  Neha | https://x.io

-- 8. Phone values that are digits only
SELECT name, phone FROM contacts WHERE regexp_like(phone, '^[0-9]+$') ORDER BY id;
--   name  | phone
-- --------+-------
--  karan  | 12345
--  Arjun2 | 999

-- 9. Text before the first dot (like a subdomain)
SELECT substring('shop.example.com' FROM '^[^.]+') AS subdomain;
--  subdomain
-- -----------
--  shop
```

## More Postgres regex tools (my addition)
```sql
SELECT regexp_replace('Asha  Rao   Kumar', '\s+', ' ', 'g')                     AS one_space,
       regexp_replace('2026-03-15', '(\d+)-(\d+)-(\d+)', '\3/\2/\1')              AS swapped,
       regexp_count('banana', 'a')                                               AS a_count,
       regexp_replace('cat catalog', '\ycat\y', 'dog', 'g')                      AS whole_word,
       'aa bb' ~ '(\w)\1'                                                        AS has_double;
--     one_space   |  swapped   | a_count | whole_word  | has_double
-- ----------------+------------+---------+-------------+-----------
--  Asha Rao Kumar | 15/03/2026 |       3 | dog catalog | t
```

## SIMILAR TO
`SIMILAR TO` uses `%` and `_` like LIKE, plus regex pieces like `|`, `()`, `[]`, `{n}`. It must match the **whole** string.
```sql
SELECT 'abc'  SIMILAR TO 'a%'        AS starts_a,
       'abc'  SIMILAR TO '(a|x)bc'   AS alt,
       'abc'  SIMILAR TO 'b%'        AS starts_b,
       '2026' SIMILAR TO '[0-9]{4}'  AS four_digits;
--  starts_a | alt | starts_b | four_digits
-- ----------+-----+----------+------------
--  t        | t   | f        | t
```

| Need | LIKE | SIMILAR TO | `~` regex |
|---|---|---|---|
| whole string must match? | yes | yes | no (anywhere, use `^ $`) |
| `%` / `_` wildcards | yes | yes | no (`.*` / `.`) |
| alternatives `a\|b` | no | yes | yes |

**In short:** `~` to test, `regexp_replace(..., 'g')` to clean, `substring(s FROM pat)` / `regexp_substr` to extract.

---
← [SQL RTRIM() Function](09-sql-rtrim-function.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: Bookstore Analysis](11-mini-project-bookstore-analysis.md) →
