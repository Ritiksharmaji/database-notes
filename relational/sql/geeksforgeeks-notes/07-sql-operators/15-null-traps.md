# NULL traps (my addition)
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

NULL means "unknown". Any normal comparison with an unknown value gives **UNKNOWN**, not TRUE or FALSE. `WHERE` keeps a row **only if the condition is TRUE**, so UNKNOWN rows are dropped silently.

## Three-valued logic truth tables
```
 AND     | TRUE    FALSE   UNKNOWN        OR      | TRUE   FALSE    UNKNOWN
 --------+-------------------------       --------+-------------------------
 TRUE    | TRUE    FALSE   UNKNOWN        TRUE    | TRUE   TRUE     TRUE
 FALSE   | FALSE   FALSE   FALSE          FALSE   | TRUE   FALSE    UNKNOWN
 UNKNOWN | UNKNOWN FALSE   UNKNOWN        UNKNOWN | TRUE   UNKNOWN  UNKNOWN

 NOT TRUE = FALSE     NOT FALSE = TRUE     NOT UNKNOWN = UNKNOWN
```
Easy rule: **FALSE wins in AND, TRUE wins in OR**; otherwise UNKNOWN spreads.

```sql
-- PostgreSQL shows UNKNOWN as an empty (NULL) boolean
SELECT (TRUE  AND NULL) IS NULL AS t_and_u,   -- t  (UNKNOWN)
       (FALSE AND NULL)         AS f_and_u,   -- f  (FALSE wins)
       (TRUE  OR  NULL)         AS t_or_u,    -- t  (TRUE wins)
       (FALSE OR  NULL) IS NULL AS f_or_u,    -- t  (UNKNOWN)
       (NOT NULL::boolean) IS NULL AS not_u;  -- t  (UNKNOWN)
--  t_and_u | f_and_u | t_or_u | f_or_u | not_u
--  t       | f       | t       | t      | t
```

## Trap 1: `= NULL` vs `IS NULL`
```sql
DROP TABLE IF EXISTS people CASCADE;
CREATE TABLE people (name text, phone text);
INSERT INTO people VALUES ('Asha','98000'),('Ravi',NULL),('Neha',NULL);

SELECT COUNT(*) FROM people WHERE phone = NULL;     -- NULL = NULL is UNKNOWN, never TRUE
--  0
SELECT COUNT(*) FROM people WHERE phone IS NULL;    -- correct test
--  2
SELECT COUNT(*) FROM people WHERE phone <> '98000'; -- NULL rows are NOT counted
--  0
SELECT COUNT(*) FROM people WHERE phone IS DISTINCT FROM '98000';  -- NULL-safe "not equal"
--  2
```

## Trap 2: `NOT IN` with a NULL in the list returns nothing
`x NOT IN (1, 2, NULL)` means `x <> 1 AND x <> 2 AND x <> NULL`. The last part is UNKNOWN, so the whole thing can never be TRUE.
```sql
DROP TABLE IF EXISTS blocked, users CASCADE;
CREATE TABLE users (id int, name text);
CREATE TABLE blocked (user_id int);
INSERT INTO users VALUES (1,'Asha'),(2,'Ravi'),(3,'Neha');
INSERT INTO blocked VALUES (2), (NULL);

-- Expected Asha and Neha, but we get NOTHING
SELECT name FROM users WHERE id NOT IN (SELECT user_id FROM blocked);
-- (0 rows)

-- Fix 1: NOT EXISTS (NULL-safe)
SELECT name FROM users AS u
WHERE NOT EXISTS (SELECT 1 FROM blocked AS b WHERE b.user_id = u.id)
ORDER BY id;
--  Asha
--  Neha

-- Fix 2: remove NULLs inside the subquery
SELECT name FROM users WHERE id NOT IN (SELECT user_id FROM blocked WHERE user_id IS NOT NULL)
ORDER BY id;
--  Asha
--  Neha

-- IN is fine: 2 IN (2, NULL) is TRUE because one match is enough
SELECT name FROM users WHERE id IN (SELECT user_id FROM blocked);
--  Ravi
```

**One line to remember:** NULL compared with anything is UNKNOWN; use `IS NULL`, `IS DISTINCT FROM` and `NOT EXISTS`.

---
← [CASE Statement](14-case-statement.md) | [Section overview](README.md) · [Quick view](notes.md) | [Mini project: E-Commerce Customer Analysis](16-mini-project-e-commerce-customer-analysis.md) →
