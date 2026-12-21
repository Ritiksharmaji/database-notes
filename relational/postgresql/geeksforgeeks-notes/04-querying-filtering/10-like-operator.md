# LIKE Operator
> Part of **Querying and Filtering Data** (GeeksforGeeks PostgreSQL tutorial, section 4). Notes are in my own words.

**LIKE** checks whether a text value **matches a pattern**. The pattern mixes normal characters with **wildcards**.

Key points:
- Matches text by a **pattern**, not by exact equality.
- Two wildcards: `%` and `_`.
- In Postgres, LIKE is **case-sensitive** (use `ILIKE` to ignore case).

## Syntax
```sql
-- no-run
SELECT column_name
FROM   table_name
WHERE  column_name LIKE pattern;
```
- `LIKE` - compares the column with the pattern.
- `pattern` - text plus wildcards.

## Wildcards
| Wildcard | Matches | Pattern | Matches | Does not match |
|---|---|---|---|---|
| `%` | **zero or more** characters | `'Ra%'` | Ra, Ravi, Rahul | Arav |
| `_` | **exactly one** character | `'R_vi'` | Ravi | Rvi, Raavi |

Common patterns:
| Pattern | Meaning |
|---|---|
| `'abc%'` | starts with abc |
| `'%abc'` | ends with abc |
| `'%abc%'` | contains abc anywhere |
| `'_b%'` | second character is b |
| `'____'` | exactly 4 characters |
| `'a%z'` | starts with a and ends with z |

## Examples
```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text, last_name text);
INSERT INTO customers VALUES
  (1, 'Jenna',    'Kapoor'),
  (2, 'Jennifer', 'Rao'),
  (3, 'Wesley',   'Dsouza'),
  (4, 'Ravi',     'Kumar'),
  (5, 'Neha',     'Singh'),
  (6, 'Agnes',    'Paul'),
  (7, 'Leo',      'Mathew'),
  (8, 'jenny',    'Fernandes');

-- Example 1: starts with 'Jen' (case-sensitive, so 'jenny' is not included)
SELECT first_name, last_name FROM customers WHERE first_name LIKE 'Jen%';
--  first_name | last_name
-- ------------+-----------
--  Jenna      | Kapoor
--  Jennifer   | Rao

-- Example 2: contains 'es' anywhere
SELECT first_name, last_name FROM customers WHERE first_name LIKE '%es%';
--  first_name | last_name
-- ------------+-----------
--  Wesley     | Dsouza
--  Agnes      | Paul

-- Example 3: _ and % together: any 1st character, 'e' as the 2nd, anything after
SELECT first_name, last_name FROM customers WHERE first_name LIKE '_e%';
--  first_name | last_name
-- ------------+-----------
--  Jenna      | Kapoor
--  Jennifer   | Rao
--  Wesley     | Dsouza
--  Neha       | Singh
--  Leo        | Mathew
--  jenny      | Fernandes

-- Example 4: NOT LIKE - names that do not start with 'Jen'
SELECT first_name, last_name FROM customers WHERE first_name NOT LIKE 'Jen%';
--  first_name | last_name
-- ------------+-----------
--  Wesley     | Dsouza
--  Ravi       | Kumar
--  Neha       | Singh
--  Agnes      | Paul
--  Leo        | Mathew
--  jenny      | Fernandes

-- exactly four characters
SELECT first_name FROM customers WHERE first_name LIKE '____';
--  first_name
-- ------------
--  Ravi
--  Neha
```

How `'_e%'` is read against `Wesley`:
```
pattern:  _     e     %
text:     W     e     sley
          any   'e'   anything (even nothing)   -> match
```

## ILIKE: case-insensitive LIKE (my addition)
**ILIKE** is Postgres-only. It works like LIKE but **ignores upper/lower case**.

```sql
DROP TABLE IF EXISTS customers CASCADE;
CREATE TABLE customers (customer_id int PRIMARY KEY, first_name text);
INSERT INTO customers VALUES (1, 'Jenna'), (2, 'Jennifer'), (3, 'Wesley'), (4, 'jenny'), (5, 'JENSON');

SELECT first_name FROM customers WHERE first_name ILIKE 'jen%';
--  first_name
-- ------------
--  Jenna
--  Jennifer
--  jenny
--  JENSON

-- portable alternative (works in every database): lower() both sides
SELECT first_name FROM customers WHERE lower(first_name) LIKE 'jen%';
--  first_name
-- ------------
--  Jenna
--  Jennifer
--  jenny
--  JENSON

-- match against several patterns at once
SELECT first_name FROM customers WHERE first_name ILIKE ANY (ARRAY['%ley', 'jens%']);
--  first_name
-- ------------
--  Wesley
--  JENSON
```

## Searching for a real % or _ (my addition)
To match a literal `%` or `_`, put the **escape character** `\` before it (Postgres default), or choose your own with `ESCAPE`.

```sql
DROP TABLE IF EXISTS coupons CASCADE;
CREATE TABLE coupons (code text);
INSERT INTO coupons VALUES ('SAVE_10'), ('SAVE10'), ('FLAT50%'), ('FLAT50');

SELECT code FROM coupons WHERE code LIKE '%\_%';              -- contains a real underscore
--   code
-- ---------
--  SAVE_10

SELECT code FROM coupons WHERE code LIKE '%!%' ESCAPE '!';    -- ends with a real %
--   code
-- ---------
--  FLAT50%
```

## Operator forms and regex (my addition)
| Keyword | Operator | Meaning |
|---|---|---|
| `LIKE` | `~~` | matches, case-sensitive |
| `NOT LIKE` | `!~~` | does not match, case-sensitive |
| `ILIKE` | `~~*` | matches, ignore case |
| `NOT ILIKE` | `!~~*` | does not match, ignore case |
| (regex) | `~` / `~*` | POSIX regular expression, case-sensitive / not |

```sql
SELECT 'Postgres' ~~ 'Post%'  AS like_op,
       'Postgres' ~~* 'post%' AS ilike_op,
       'Postgres' ~ '^P.*s$'  AS regex_op;
--  like_op | ilike_op | regex_op
-- ---------+----------+----------
--  t       | t        | t
```

**Performance note (my addition):** `LIKE 'abc%'` (fixed start) can use a B-tree index (with `text_pattern_ops` in non-C collations). A leading `%` (`'%abc'`) cannot, so Postgres scans the whole table. For "contains" searches on big tables, use the `pg_trgm` extension with a GIN index.

One line to remember: `%` = any number of characters, `_` = exactly one; LIKE is case-sensitive, ILIKE is not.

---
← [IS NULL Operator](09-is-null-operator.md) | [Section overview](README.md) · [Quick view](notes.md) | [NOT LIKE Operator](11-not-like-operator.md) →
