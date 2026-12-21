# IF statement
> Part of **Conditionals and Control Flow** (GeeksforGeeks PostgreSQL tutorial, section 8). Notes are in my own words.

The **`IF`** statement runs a group of statements **only when a condition is true**. It is used inside PL/pgSQL **blocks, functions, procedures and triggers** to control the flow of the program.

Differences from `CASE`: `CASE` (in SQL) **returns a value**; `IF` **chooses which statements to run**. (my addition)

## Syntax
Three forms:

```sql
-- no-run
-- 1. IF ... THEN
IF condition THEN
    statements;
END IF;

-- 2. IF ... THEN ... ELSE
IF condition THEN
    statements;
ELSE
    other_statements;
END IF;

-- 3. IF ... THEN ... ELSIF ... ELSE
IF condition_1 THEN
    statements_1;
ELSIF condition_2 THEN
    statements_2;
ELSE
    statements_else;
END IF;
```

| Part | Meaning |
|---|---|
| `condition` | a Boolean expression — `TRUE` or `FALSE` (`NULL` counts as not true) |
| `statements` | SQL or PL/pgSQL statements to run when the condition is true |
| `ELSIF` | another condition, checked only if every one above was false (also spelled `ELSEIF`) |
| `ELSE` | runs when **no** condition was true |

Conditions are checked **in order**; the first true one runs and the rest are skipped.

## Working: sample table and three examples
A small `shelf` table of books and how many copies the library has.

```sql
DROP TABLE IF EXISTS shelf CASCADE;
CREATE TABLE shelf (book_id INT PRIMARY KEY, title TEXT, copies INT);
INSERT INTO shelf VALUES
 (1, 'River Song',   4),
 (2, 'Night Market', 0),
 (3, 'Paper Kites',  2);

-- Example 1: plain IF -> message only when copies are available
DO $$
DECLARE
    n INT;
BEGIN
    SELECT copies INTO n FROM shelf WHERE book_id = 1;
    IF n > 0 THEN
        RAISE NOTICE 'River Song: % copies available', n;
    END IF;
END
$$;
-- NOTICE: River Song: 4 copies available

-- Example 2: IF ... ELSE -> the ELSE branch runs when copies = 0
DO $$
DECLARE
    n INT;
BEGIN
    SELECT copies INTO n FROM shelf WHERE book_id = 2;
    IF n > 0 THEN
        RAISE NOTICE 'Night Market: % copies available', n;
    ELSE
        RAISE NOTICE 'Night Market is currently unavailable';
    END IF;
END
$$;
-- NOTICE: Night Market is currently unavailable

-- Example 3: IF ... ELSIF ... ELSE -> sort every book into a stock level
DO $$
DECLARE
    b RECORD;
BEGIN
    FOR b IN SELECT title, copies FROM shelf ORDER BY book_id LOOP
        IF b.copies = 0 THEN
            RAISE NOTICE '% -> out of stock', b.title;
        ELSIF b.copies < 3 THEN
            RAISE NOTICE '% -> limited stock', b.title;
        ELSE
            RAISE NOTICE '% -> available', b.title;
        END IF;
    END LOOP;
END
$$;
-- NOTICE: River Song -> available
-- NOTICE: Night Market -> out of stock
-- NOTICE: Paper Kites -> limited stock
```

## IF inside a function (my addition)
The same logic is reusable as a function:

```sql
DROP FUNCTION IF EXISTS grade_of(INT);
CREATE FUNCTION grade_of(marks INT) RETURNS TEXT
LANGUAGE plpgsql AS $$
BEGIN
    IF marks IS NULL THEN
        RETURN 'absent';
    ELSIF marks >= 75 THEN
        RETURN 'distinction';
    ELSIF marks >= 40 THEN
        RETURN 'pass';
    ELSE
        RETURN 'fail';
    END IF;
END
$$;

SELECT m AS marks, grade_of(m) FROM (VALUES (88), (52), (17), (NULL)) AS t(m);
--  marks |  grade_of
-- -------+-------------
--     88 | distinction
--     52 | pass
--     17 | fail
--        | absent
-- (4 rows)
DROP FUNCTION grade_of(INT);
```

PL/pgSQL also has a **`CASE` statement** (`CASE ... WHEN ... THEN statements; END CASE;`) that picks statements like `IF/ELSIF`. Unlike SQL `CASE`, if no branch matches and there is no `ELSE`, it raises `CASE_NOT_FOUND`. (my addition)

## One line to remember
`IF ... THEN ... ELSIF ... ELSE ... END IF;` runs the first branch whose condition is true — only inside PL/pgSQL.

---
← [PL/pgSQL basics for this section (my addition)](05-pl-pgsql-basics-for-this-section.md) | [Section overview](README.md) · [Quick view](notes.md) | [LOOP statement](07-loop-statement.md) →
