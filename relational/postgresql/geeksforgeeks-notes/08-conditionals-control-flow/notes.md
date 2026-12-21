# Conditionals and Control Flow
> Source topics: GeeksforGeeks PostgreSQL tutorial, section 8. Notes are in my own words.

This section has two halves:

| Half | Where it runs | Topics |
|---|---|---|
| **Conditional expressions** | inside normal SQL (`SELECT`, `WHERE`, `UPDATE` ...) | `CASE`, `COALESCE`, `NULLIF`, `CAST` / `::` |
| **Control flow** | inside **PL/pgSQL** code (a `DO` block, function, procedure or trigger) | `IF`, `LOOP`, `WHILE`, `FOR`, `EXIT`, `CONTINUE` |

The first group gives back a **value**. The second group decides **which statements run** and **how many times**.

## ===== CASE =====
**`CASE`** is the **if / else of SQL**. It checks conditions one by one and **returns a value** for the first one that is true. Because it is an **expression**, you can use it almost anywhere a value is allowed.

Where you can use it:
- in the `SELECT` list (make a new computed column),
- in `WHERE`, `ORDER BY`, `GROUP BY` and `HAVING`,
- inside aggregates like `SUM(CASE ...)` and `COUNT(CASE ...)`,
- in `UPDATE ... SET col = CASE ... END`. (my addition)

### Syntax
There are two forms.

**1. General (searched) CASE** — every `WHEN` has its **own condition**:
```sql
-- no-run
CASE
    WHEN condition_1 THEN result_1
    WHEN condition_2 THEN result_2
    ...
    ELSE default_result
END
```

**2. Simple CASE** — **one expression** is compared with a list of values (only `=` checks):
```sql
-- no-run
CASE expression
    WHEN value_1 THEN result_1
    WHEN value_2 THEN result_2
    ...
    ELSE default_result
END
```

How it works:
1. The `WHEN`s are checked **from top to bottom**.
2. The **first** true one wins; the rest are not checked.
3. If none is true, the `ELSE` value is returned.
4. If there is **no `ELSE`**, the result is **`NULL`**. (my addition)
5. All `THEN` / `ELSE` results must be of **compatible types** (you cannot mix `INT` and `'text'` without a cast). (my addition)

### Working: sample table
```sql
DROP TABLE IF EXISTS team CASCADE;
CREATE TABLE team (
    emp_id   INT PRIMARY KEY,
    emp_name TEXT,
    dept     TEXT,
    salary   NUMERIC(10,2)
);
INSERT INTO team VALUES
 (1, 'Asha',  'IT',      82000),
 (2, 'Ravi',  'HR',      38000),
 (3, 'Neha',  'FIN',     56000),
 (4, 'Karan', 'IT',      47000),
 (5, 'Meera', 'OPS',     29000),
 (6, 'Arjun', 'FIN',     91000);

-- Example 1: general CASE -> put every employee in a salary band
SELECT emp_name, salary,
       CASE
           WHEN salary < 40000 THEN 'Low'
           WHEN salary < 70000 THEN 'Medium'
           ELSE 'High'
       END AS salary_band
FROM team
ORDER BY emp_id;
--  emp_name |  salary  | salary_band
-- ----------+----------+-------------
--  Asha     | 82000.00 | High
--  Ravi     | 38000.00 | Low
--  Neha     | 56000.00 | Medium
--  Karan    | 47000.00 | Medium
--  Meera    | 29000.00 | Low
--  Arjun    | 91000.00 | High
-- (6 rows)

-- Example 2: CASE inside SUM -> count employees in each band, in ONE row
SELECT SUM(CASE WHEN salary < 40000 THEN 1 ELSE 0 END)                       AS low_count,
       SUM(CASE WHEN salary >= 40000 AND salary < 70000 THEN 1 ELSE 0 END)   AS medium_count,
       SUM(CASE WHEN salary >= 70000 THEN 1 ELSE 0 END)                      AS high_count
FROM team;
--  low_count | medium_count | high_count
-- -----------+--------------+------------
--          2 |            2 |          2
-- (1 row)

-- Example 3: simple CASE -> turn department codes into full names
SELECT emp_name, dept,
       CASE dept
           WHEN 'HR'  THEN 'Human Resources'
           WHEN 'IT'  THEN 'Information Technology'
           WHEN 'FIN' THEN 'Finance'
           ELSE 'Other'
       END AS dept_name
FROM team
ORDER BY emp_id;
--  emp_name | dept |       dept_name
-- ----------+------+------------------------
--  Asha     | IT   | Information Technology
--  Ravi     | HR   | Human Resources
--  Neha     | FIN  | Finance
--  Karan    | IT   | Information Technology
--  Meera    | OPS  | Other
--  Arjun    | FIN  | Finance
-- (6 rows)

-- Example 4: simple CASE inside SUM -> head count per department
SELECT SUM(CASE dept WHEN 'IT'  THEN 1 ELSE 0 END) AS it,
       SUM(CASE dept WHEN 'HR'  THEN 1 ELSE 0 END) AS hr,
       SUM(CASE dept WHEN 'FIN' THEN 1 ELSE 0 END) AS fin
FROM team;
--  it | hr | fin
-- ----+----+-----
--   2 |  1 |   2
-- (1 row)
```

Why Example 1 works with only `< 70000` in the second `WHEN`: rows below 40000 were already caught by the first `WHEN`, so the second one only sees 40000 and above.

Examples 2 and 4 turn **rows into columns** (a small **pivot**). The `ELSE 0` matters: without it, non-matching rows give `NULL`, and `SUM` ignores `NULL`s, so you get the same totals — but if **no** row matches you would get `NULL` instead of `0`. (my addition)

### CASE in WHERE, ORDER BY, GROUP BY and HAVING (my addition)
```sql
DROP TABLE IF EXISTS team CASCADE;
CREATE TABLE team (emp_id INT PRIMARY KEY, emp_name TEXT, dept TEXT, salary NUMERIC(10,2));
INSERT INTO team VALUES
 (1, 'Asha', 'IT', 82000), (2, 'Ravi', 'HR', 38000), (3, 'Neha', 'FIN', 56000),
 (4, 'Karan', 'IT', 47000), (5, 'Meera', 'OPS', 29000), (6, 'Arjun', 'FIN', 91000);

-- GROUP BY a CASE (group by the band) + HAVING with a CASE-based count
SELECT CASE WHEN salary < 50000 THEN 'below 50k' ELSE '50k and above' END AS band,
       count(*) AS people,
       round(avg(salary)) AS avg_salary
FROM team
GROUP BY 1
HAVING count(CASE WHEN dept = 'FIN' THEN 1 END) >= 1   -- keep bands that contain someone from FIN
ORDER BY band;
--      band      | people | avg_salary
-- ---------------+--------+------------
--  50k and above |      3 |      76333
-- (1 row)

-- ORDER BY a CASE: custom sort order (IT first, then FIN, then the rest)
SELECT emp_name, dept FROM team
ORDER BY CASE dept WHEN 'IT' THEN 1 WHEN 'FIN' THEN 2 ELSE 3 END, emp_name;
--  emp_name | dept
-- ----------+------
--  Asha     | IT
--  Karan    | IT
--  Arjun    | FIN
--  Neha     | FIN
--  Meera    | OPS
--  Ravi     | HR
-- (6 rows)
```

Only the `50k and above` band has FIN people (Neha, Arjun), so `HAVING` drops the other band. `count(CASE WHEN ... THEN 1 END)` counts only rows where the CASE is not `NULL` (no `ELSE` => `NULL` for the others).

### Postgres shortcut: FILTER (my addition)
Postgres has a cleaner way to write "aggregate only some rows": `aggregate(...) FILTER (WHERE condition)`.

```sql
DROP TABLE IF EXISTS team CASCADE;
CREATE TABLE team (emp_id INT PRIMARY KEY, emp_name TEXT, dept TEXT, salary NUMERIC(10,2));
INSERT INTO team VALUES
 (1, 'Asha', 'IT', 82000), (2, 'Ravi', 'HR', 38000), (3, 'Neha', 'FIN', 56000),
 (4, 'Karan', 'IT', 47000), (5, 'Meera', 'OPS', 29000), (6, 'Arjun', 'FIN', 91000);

SELECT count(*) FILTER (WHERE salary < 40000)                      AS low_count,
       count(*) FILTER (WHERE salary >= 40000 AND salary < 70000)  AS medium_count,
       count(*) FILTER (WHERE salary >= 70000)                     AS high_count,
       sum(salary) FILTER (WHERE dept = 'IT')                      AS it_payroll
FROM team;
--  low_count | medium_count | high_count | it_payroll
-- -----------+--------------+------------+------------
--          2 |            2 |          2 |  129000.00
-- (1 row)
```

### A NULL trap with simple CASE (my addition)
Simple CASE uses `=`, and `NULL = NULL` is not true. So `WHEN NULL` **never** matches. Use the general form with `IS NULL`.

```sql
SELECT x,
       CASE x WHEN NULL THEN 'is null' ELSE 'not matched' END AS simple_case,
       CASE WHEN x IS NULL THEN 'is null' ELSE 'has value' END AS general_case
FROM (VALUES (1), (NULL)) AS t(x);
--  x | simple_case | general_case
-- ---+-------------+--------------
--  1 | not matched | has value
--    | not matched | is null
-- (2 rows)
```

### One line to remember
`CASE WHEN cond THEN a ... ELSE b END` returns the value of the first true branch (or `NULL` with no `ELSE`); combine it with `SUM`/`COUNT` (or Postgres `FILTER`) to count by category.

See also: [SQL notes — CASE Statement](../../../sql/geeksforgeeks-notes/07-sql-operators/notes.md)

## ===== COALESCE =====
**`COALESCE`** takes a list of values and returns the **first one that is not `NULL`**. It is the standard way to **replace `NULL` with a fallback value**.

Why it helps:
- Query results become **cleaner** (no surprise `NULL`s).
- Queries are **easier to read and maintain** than long `CASE ... IS NULL` checks.
- Working with **nullable columns** (columns that may be empty) becomes simple.

### Syntax
```sql
-- no-run
COALESCE(expression_1, expression_2, ..., expression_n)
```

| Argument | Role |
|---|---|
| `expression_1` | checked first; if it is not `NULL`, it is the answer |
| `expression_2` ... | checked **only if** everything before it was `NULL` |
| `expression_n` | the last fallback; returned only if all earlier ones are `NULL` (if it is `NULL` too, the result is `NULL`) |

Postgres stops at the first non-`NULL` argument and **does not evaluate the rest** (short-circuit). (my addition)

### Working: sample table
A `bills` table. Some items have a discount, one has **no discount recorded** (`NULL`).

```sql
DROP TABLE IF EXISTS bills CASCADE;
CREATE TABLE bills (
    bill_id  INT PRIMARY KEY,
    item     TEXT,
    amount   NUMERIC(8,2),
    discount NUMERIC(8,2)
);
INSERT INTO bills VALUES
 (1, 'Laptop bag', 1500, 200),
 (2, 'Headphones', 2400, 300),
 (3, 'Tea',          80, NULL),
 (4, 'Mouse',       650,  50);

-- Example 1: final bill WITHOUT COALESCE -> the NULL discount ruins one row
SELECT item, amount, discount, amount - discount AS final_bill
FROM bills ORDER BY bill_id;
--     item    | amount  | discount | final_bill
-- ------------+---------+----------+------------
--  Laptop bag | 1500.00 |   200.00 |    1300.00
--  Headphones | 2400.00 |   300.00 |    2100.00
--  Tea        |   80.00 |          |
--  Mouse      |  650.00 |    50.00 |     600.00
-- (4 rows)

-- Example 2: final bill WITH COALESCE -> treat a missing discount as 0
SELECT item, amount, discount, amount - COALESCE(discount, 0) AS final_bill
FROM bills ORDER BY bill_id;
--     item    | amount  | discount | final_bill
-- ------------+---------+----------+------------
--  Laptop bag | 1500.00 |   200.00 |    1300.00
--  Headphones | 2400.00 |   300.00 |    2100.00
--  Tea        |   80.00 |          |      80.00
--  Mouse      |  650.00 |    50.00 |     600.00
-- (4 rows)

-- Example 3: the same result written with CASE
SELECT item,
       amount - CASE WHEN discount IS NULL THEN 0 ELSE discount END AS final_bill
FROM bills ORDER BY bill_id;
--     item    | final_bill
-- ------------+------------
--  Laptop bag |    1300.00
--  Headphones |    2100.00
--  Tea        |      80.00
--  Mouse      |     600.00
-- (4 rows)
```

What we learn:
1. **Any arithmetic with `NULL` gives `NULL`** — `80 - NULL` is `NULL`, so "Tea" had no final bill in Example 1.
2. `COALESCE(discount, 0)` swaps the `NULL` for `0`, so every row has a bill.
3. `CASE WHEN discount IS NULL THEN 0 ELSE discount END` does exactly the same; `COALESCE` is just **shorter and easier to read**. In fact Postgres treats `COALESCE(a, b)` like that `CASE`.

### More COALESCE patterns (my addition)
```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (name TEXT, mobile TEXT, office_phone TEXT, email TEXT);
INSERT INTO contacts VALUES
 ('Asha',  '98100-11111', NULL,          'asha@mail.com'),
 ('Ravi',  NULL,          '0120-555123', NULL),
 ('Neha',  NULL,          NULL,          'neha@mail.com'),
 ('Karan', NULL,          NULL,          NULL);

-- first available way to reach each person (more than two arguments)
SELECT name, COALESCE(mobile, office_phone, email, 'no contact') AS reach_by
FROM contacts ORDER BY name;
--  name  |   reach_by
-- -------+---------------
--  Asha  | 98100-11111
--  Karan | no contact
--  Neha  | neha@mail.com
--  Ravi  | 0120-555123
-- (4 rows)
```

All arguments must be of **one common type**. `COALESCE(some_int, 'none')` fails because `'none'` is not a number — cast the number to text first:

```sql
-- no-run
SELECT COALESCE(NULL::int, 'none');
-- ERROR: invalid input syntax for type integer: "none"
-- LINE 1: SELECT COALESCE(NULL::int, 'none');
--                                    ^
```
```sql
SELECT COALESCE(NULL::int::text, 'none') AS fixed;
--  fixed
-- -------
--  none
-- (1 row)
```

| Database | "first non-NULL" function |
|---|---|
| PostgreSQL | `COALESCE` (standard) |
| MySQL | `COALESCE`, `IFNULL(a, b)` |
| SQL Server | `COALESCE`, `ISNULL(a, b)` |
| Oracle | `COALESCE`, `NVL(a, b)` |

### One line to remember
`COALESCE(a, b, c)` returns the first non-`NULL` argument — use it to give `NULL`s a sensible default before doing maths or display.

## ===== NULLIF =====
**`NULLIF(a, b)`** compares two values:
- if they are **equal**, it returns **`NULL`**;
- if they are **different**, it returns the **first value `a`**.

It is like the opposite of `COALESCE`: `COALESCE` turns `NULL` **into** a value, `NULLIF` turns a value **into** `NULL`.

Where it is useful:
- replacing a special value (like `0` or an empty string `''`) with `NULL` in the output,
- **avoiding "division by zero"** errors,
- keeping conditional logic short and readable.

### Syntax
```sql
-- no-run
NULLIF(argument_1, argument_2)
```

| Argument | Role |
|---|---|
| `argument_1` | the value that is returned when the two are **not** equal |
| `argument_2` | the value it is compared with |

It is the same as `CASE WHEN argument_1 = argument_2 THEN NULL ELSE argument_1 END`. (my addition)

### Examples 1–3: numbers and strings
```sql
SELECT NULLIF(25, 25) AS same_numbers,          -- equal     -> NULL
       NULLIF(25, 10) AS different_numbers,     -- different -> first value
       NULLIF('Asha', 'Asha') AS same_text,
       NULLIF('Asha', 'Ravi') AS different_text;
--  same_numbers | different_numbers | same_text | different_text
-- --------------+-------------------+-----------+----------------
--               |                25 |           | Asha
-- (1 row)
```

(psql shows `NULL` as an empty cell.)

### Example 4: avoid division by zero
Average price per unit = revenue / units. One product sold **0 units**, which would crash the query.

```sql
-- no-run
DROP TABLE IF EXISTS product_sales CASCADE;
CREATE TABLE product_sales (product TEXT, revenue NUMERIC(10,2), units INT);
INSERT INTO product_sales VALUES ('Pen', 500, 50), ('Ink', 0, 0), ('Bag', 3600, 4);
SELECT product, revenue / units AS per_unit FROM product_sales;
-- ERROR: division by zero
```

With `NULLIF(units, 0)`, a zero becomes `NULL`, and dividing by `NULL` just gives `NULL` (no error):

```sql
DROP TABLE IF EXISTS product_sales CASCADE;
CREATE TABLE product_sales (product TEXT, revenue NUMERIC(10,2), units INT);
INSERT INTO product_sales VALUES ('Pen', 500, 50), ('Ink', 0, 0), ('Bag', 3600, 4);

SELECT product, revenue, units,
       revenue / NULLIF(units, 0) AS per_unit
FROM product_sales ORDER BY product;
--  product | revenue | units |       per_unit
-- ---------+---------+-------+----------------------
--  Bag     | 3600.00 |     4 | 900.0000000000000000
--  Ink     |    0.00 |     0 |
--  Pen     |  500.00 |    50 |  10.0000000000000000
-- (3 rows)

-- (my addition) combine with COALESCE to show 0 instead of an empty cell
SELECT product,
       COALESCE(revenue / NULLIF(units, 0), 0) AS per_unit
FROM product_sales ORDER BY product;
--  product |       per_unit
-- ---------+----------------------
--  Bag     | 900.0000000000000000
--  Ink     |                    0
--  Pen     |  10.0000000000000000
-- (3 rows)
```

### Example 5: show zero bonuses as NULL
```sql
DROP TABLE IF EXISTS bonuses CASCADE;
CREATE TABLE bonuses (emp_name TEXT, bonus NUMERIC(8,2));
INSERT INTO bonuses VALUES ('Asha', 5000), ('Ravi', 0), ('Neha', 2500), ('Karan', 0);

SELECT emp_name, bonus, NULLIF(bonus, 0) AS bonus_or_null
FROM bonuses ORDER BY emp_name;
--  emp_name |  bonus  | bonus_or_null
-- ----------+---------+---------------
--  Asha     | 5000.00 |       5000.00
--  Karan    |    0.00 |
--  Neha     | 2500.00 |       2500.00
--  Ravi     |    0.00 |
-- (4 rows)

-- why it is useful: AVG ignores NULLs, so this is the average of REAL bonuses only
SELECT avg(bonus) AS avg_all, avg(NULLIF(bonus, 0)) AS avg_non_zero FROM bonuses;
--         avg_all        |     avg_non_zero
-- -----------------------+-----------------------
--  1875.0000000000000000 | 3750.0000000000000000
-- (1 row)
```

### Empty strings to NULL (my addition)
Forms often save `''` instead of `NULL`. `COALESCE` alone does not help because `''` is not `NULL`:

```sql
SELECT COALESCE('', 'n/a')          AS coalesce_only,
       COALESCE(NULLIF('', ''), 'n/a') AS nullif_then_coalesce;
--  coalesce_only | nullif_then_coalesce
-- ---------------+----------------------
--                | n/a
-- (1 row)
```

### One line to remember
`NULLIF(a, b)` = `NULL` if `a = b`, else `a`; the classic use is `x / NULLIF(y, 0)` to avoid division by zero.

## ===== CAST and the :: operator =====
**Casting** means **converting a value from one data type to another**, for example the text `'250'` to the integer `250`.

Why you need it:
- to do **calculations** on values stored as text,
- to **format** results in the type you want (for example a whole number, a date),
- to make two values of **different types compatible** (compare, join, `UNION`, `COALESCE`).
- It also makes the query **clear**: the reader sees exactly which type you expect.

### Syntax
Two ways, same result:

```sql
-- no-run
CAST(expression AS data_type)      -- SQL standard, works in every database
expression::data_type              -- PostgreSQL shorthand
```

| Part | Meaning |
|---|---|
| `expression` | the value or column to convert |
| `data_type` | the type you want: `INTEGER`, `NUMERIC`, `TEXT`, `DATE`, `BOOLEAN` ... |

### Working: sample table
A `gadgets` table where the **price was stored as text** (a common real-world mistake).

```sql
DROP TABLE IF EXISTS gadgets CASCADE;
CREATE TABLE gadgets (
    gadget_id   INT PRIMARY KEY,
    gadget_name TEXT,
    price       TEXT
);
INSERT INTO gadgets VALUES
 (1, 'Keyboard', '1200'),
 (2, 'Webcam',   '2750'),
 (3, 'USB Hub',  '899');

-- Example 1: basic CAST -> text to integer
SELECT gadget_name, CAST(price AS INTEGER) AS price_int
FROM gadgets ORDER BY gadget_id;
--  gadget_name | price_int
-- -------------+-----------
--  Keyboard    |      1200
--  Webcam      |      2750
--  USB Hub     |       899
-- (3 rows)

-- Example 2: CAST, then do arithmetic (add 500 delivery charge)
SELECT gadget_name, CAST(price AS INTEGER) + 500 AS price_with_delivery
FROM gadgets ORDER BY gadget_id;
--  gadget_name | price_with_delivery
-- -------------+---------------------
--  Keyboard    |                1700
--  Webcam      |                3250
--  USB Hub     |                1399
-- (3 rows)

-- Example 3: the same with the :: operator
SELECT gadget_name, price::INTEGER + 500 AS price_with_delivery
FROM gadgets ORDER BY gadget_id;
--  gadget_name | price_with_delivery
-- -------------+---------------------
--  Keyboard    |                1700
--  Webcam      |                3250
--  USB Hub     |                1399
-- (3 rows)
```

In Example 2 the **cast happens first**, then `+ 500`. Without the cast, `price + 500` would mean "text + number", which Postgres refuses:

```sql
-- no-run
DROP TABLE IF EXISTS gadgets CASCADE;
CREATE TABLE gadgets (gadget_id INT PRIMARY KEY, gadget_name TEXT, price TEXT);
INSERT INTO gadgets VALUES (1, 'Keyboard', '1200');
SELECT price + 500 FROM gadgets;
-- ERROR: operator does not exist: text + integer
-- LINE 1: SELECT price + 500 FROM gadgets;
--                      ^
-- HINT: No operator matches the given name and argument types. You might need to add explicit type casts.
```

### More casts you will meet (my addition)
```sql
SELECT '2026-12-21'::date              AS a_date,
       '2026-12-21'::date + 10         AS ten_days_later,
       '19.6'::numeric::int            AS rounded,      -- numeric -> int ROUNDS
       19.6::int                       AS also_rounded,
       7 / 2                           AS int_division,
       7::numeric / 2                  AS real_division,
       'yes'::boolean                  AS a_bool,
       42::text || ' items'            AS text_join,
       pg_typeof('3.5'::numeric)       AS type_name;
--    a_date   | ten_days_later | rounded | also_rounded | int_division |   real_division    | a_bool | text_join | type_name
-- ------------+----------------+---------+--------------+--------------+--------------------+--------+-----------+-----------
--  2026-12-21 | 2026-12-31     |      20 |           20 |            3 | 3.5000000000000000 | t      | 42 items  | numeric
-- (1 row)
```

Watch out:
- `int / int` is **integer division** (`7 / 2 = 3`). Cast one side to `numeric` for `3.5`.
- Casting a decimal **number** to `int` **rounds**; but casting decimal **text** straight to `int` is an error:

```sql
-- no-run
SELECT '19.6'::int;
-- ERROR: invalid input syntax for type integer: "19.6"
-- LINE 1: SELECT '19.6'::int;
--                ^
SELECT 'abc'::int;
-- ERROR: invalid input syntax for type integer: "abc"
-- LINE 1: SELECT 'abc'::int;
--                ^
```

- `pg_typeof(x)` tells you the type of any value — handy when debugging casts.
- For **formatted** text like `'21/12/2026'`, use `to_date('21/12/2026', 'DD/MM/YYYY')` instead of a cast; `to_char(value, format)` goes the other way.

```sql
SELECT to_date('21/12/2026', 'DD/MM/YYYY') AS parsed,
       to_char(DATE '2026-12-21', 'DD Mon YYYY') AS formatted,
       to_char(1234567.5, 'FM9,999,999.00') AS money_text;
--    parsed   |  formatted  |  money_text
-- ------------+-------------+--------------
--  2026-12-21 | 21 Dec 2026 | 1,234,567.50
-- (1 row)
```

| | PostgreSQL | MySQL | SQL Server |
|---|---|---|---|
| Standard cast | `CAST(x AS INTEGER)` | `CAST(x AS SIGNED)` | `CAST(x AS INT)` |
| Shorthand | `x::integer` | — | `CONVERT(INT, x)` |
| Safe cast (NULL on failure) | none built in | — | `TRY_CAST(x AS INT)` |

### One line to remember
`CAST(x AS type)` and `x::type` do the same conversion; cast **before** doing maths on text, and cast to `numeric` to avoid integer division.

See also: [SQL notes — Data Type Conversion](../../../sql/geeksforgeeks-notes/08-sql-functions/notes.md)

## ===== PL/pgSQL basics for this section (my addition) =====
`IF`, `LOOP`, `WHILE`, `FOR`, `EXIT` and `CONTINUE` are **not plain SQL**. They belong to **PL/pgSQL**, Postgres's built-in procedural language. You can run PL/pgSQL in:
- an **anonymous block**: `DO $$ ... $$;` (runs once, returns nothing),
- a **function** (`CREATE FUNCTION ... LANGUAGE plpgsql`), a **procedure**, or a **trigger** function.

Block structure. The code body is written between `$$` and `$$`: this is a **dollar-quoted string**, so you do not need to double every single quote inside the body.
```sql
DO $$                       -- the body between the two dollar-dollar marks is a dollar-quoted string
DECLARE                     -- optional: declare variables here
    counter INT := 1;       -- := assigns a value
    r       RECORD;         -- RECORD holds one row of any shape
BEGIN
    -- statements; every statement ends with ;
    RAISE NOTICE 'counter is %', counter;   -- % is replaced by the value
END
$$;
-- NOTICE: counter is 1
```

`RAISE NOTICE` prints a message. **psql prints notices on stderr**, like this:

```
psql:file.sql:7: NOTICE:  counter is 1
```

In these notes I write them as `-- NOTICE: ...` comments under each block.

To read a value from a table into a variable, use `SELECT ... INTO variable`.

## ===== IF statement =====
The **`IF`** statement runs a group of statements **only when a condition is true**. It is used inside PL/pgSQL **blocks, functions, procedures and triggers** to control the flow of the program.

Differences from `CASE`: `CASE` (in SQL) **returns a value**; `IF` **chooses which statements to run**. (my addition)

### Syntax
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

### Working: sample table and three examples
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

### IF inside a function (my addition)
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

### One line to remember
`IF ... THEN ... ELSIF ... ELSE ... END IF;` runs the first branch whose condition is true — only inside PL/pgSQL.

## ===== LOOP statement =====
**`LOOP`** repeats a group of statements **forever, until an `EXIT` stops it**. It is the most basic loop in PL/pgSQL; you build your own stop rule.

Why use it:
- to do **repetitive work** without copy-pasting statements,
- to write **custom loop logic** (stop in the middle, stop on any condition),
- to end the loop with a **Boolean condition** using `EXIT WHEN`.

### Syntax
```sql
-- no-run
LOOP
    statements;
    EXIT WHEN condition;    -- or: IF condition THEN EXIT; END IF;
END LOOP;
```

| Part | Meaning |
|---|---|
| `statements` | the SQL / PL/pgSQL statements run on every pass |
| `condition` | a Boolean expression; when it becomes true, the loop stops |

If there is **no** `EXIT` (or it is never true), the loop **never ends** — you must cancel it (Ctrl+C in psql). (my addition)

```
   +-----------------+
   |   statements    |<----+
   +-----------------+     |
            |              |
     EXIT WHEN cond? --no--+
            |
           yes
            v
       after END LOOP
```

### Example 1: basic counter 1 to 5
```sql
DO $$
DECLARE
    i INT := 1;
BEGIN
    LOOP
        RAISE NOTICE 'Count: %', i;
        i := i + 1;
        EXIT WHEN i > 5;
    END LOOP;
END
$$;
-- NOTICE: Count: 1
-- NOTICE: Count: 2
-- NOTICE: Count: 3
-- NOTICE: Count: 4
-- NOTICE: Count: 5
```

### Example 2: LOOP with EXIT WHEN — ticket numbers
Start at ticket 201, add 1 each pass, stop **after** printing 204.

```sql
DO $$
DECLARE
    ticket INT := 201;
BEGIN
    LOOP
        RAISE NOTICE 'Ticket number: %', ticket;
        EXIT WHEN ticket = 204;
        ticket := ticket + 1;
    END LOOP;
END
$$;
-- NOTICE: Ticket number: 201
-- NOTICE: Ticket number: 202
-- NOTICE: Ticket number: 203
-- NOTICE: Ticket number: 204
```

Step by step:
1. `ticket` starts at **201** (start value).
2. Each pass prints it, then checks `EXIT WHEN ticket = 204`.
3. If not yet 204, it adds **1** (the increment) and goes round again.
4. When 204 is printed, the condition is true and the loop ends (stop point).

### Example 3: LOOP with IF and a plain EXIT
Print years from 2021; an `IF` decides when to leave.

```sql
DO $$
DECLARE
    yr INT := 2021;
BEGIN
    LOOP
        IF yr > 2024 THEN
            EXIT;               -- plain EXIT, no WHEN
        END IF;
        RAISE NOTICE 'Batch year: %', yr;
        yr := yr + 1;
    END LOOP;
END
$$;
-- NOTICE: Batch year: 2021
-- NOTICE: Batch year: 2022
-- NOTICE: Batch year: 2023
-- NOTICE: Batch year: 2024
```

`IF cond THEN EXIT; END IF;` and `EXIT WHEN cond;` mean the same thing; `EXIT WHEN` is shorter.

### One line to remember
`LOOP ... END LOOP` runs until an `EXIT` fires — always make sure the exit condition can become true.

## ===== WHILE loop =====
A **`WHILE`** loop repeats its body **as long as a condition is true**. The condition is checked **before every pass**, so if it is false at the start, the body runs **zero times**.

Why use it:
- the loop is **controlled by a Boolean expression** you can read at the top,
- it **automates repetitive tasks** in PL/pgSQL,
- it keeps code **short and readable** (no repeated statements, no separate `EXIT`).

### Syntax
```sql
-- no-run
WHILE condition LOOP
    statements;
END LOOP;
```

| Part | Meaning |
|---|---|
| `condition` | Boolean expression, tested **before** each pass; loop stops when it is false (or `NULL`) |
| `statements` | the SQL / PL/pgSQL statements run on each pass |

### Example 1: count 1 to 5
```sql
DO $$
DECLARE
    i INT := 1;
BEGIN
    WHILE i <= 5 LOOP
        RAISE NOTICE 'i = %', i;
        i := i + 1;
    END LOOP;
END
$$;
-- NOTICE: i = 1
-- NOTICE: i = 2
-- NOTICE: i = 3
-- NOTICE: i = 4
-- NOTICE: i = 5
```

### Example 2: multiplication table of 7
```sql
DO $$
DECLARE
    n INT := 1;
BEGIN
    WHILE n <= 10 LOOP
        RAISE NOTICE '7 x % = %', n, 7 * n;
        n := n + 1;
    END LOOP;
END
$$;
-- NOTICE: 7 x 1 = 7
-- NOTICE: 7 x 2 = 14
-- NOTICE: 7 x 3 = 21
-- NOTICE: 7 x 4 = 28
-- NOTICE: 7 x 5 = 35
-- NOTICE: 7 x 6 = 42
-- NOTICE: 7 x 7 = 49
-- NOTICE: 7 x 8 = 56
-- NOTICE: 7 x 9 = 63
-- NOTICE: 7 x 10 = 70
```

### Example 3: room numbers 301 to 304
```sql
DO $$
DECLARE
    room INT := 301;
BEGIN
    WHILE room <= 304 LOOP
        RAISE NOTICE 'Room: %', room;
        room := room + 1;
    END LOOP;
END
$$;
-- NOTICE: Room: 301
-- NOTICE: Room: 302
-- NOTICE: Room: 303
-- NOTICE: Room: 304
```

### Zero passes when the condition starts false
```sql
DO $$
DECLARE
    i INT := 10;
BEGIN
    WHILE i <= 5 LOOP
        RAISE NOTICE 'this never prints';
    END LOOP;
    RAISE NOTICE 'loop body ran 0 times';
END
$$;
-- NOTICE: loop body ran 0 times
```

| | `LOOP` + `EXIT WHEN` at the end | `WHILE` |
|---|---|---|
| When is the condition checked | wherever you put `EXIT` (often after the body) | **before** each pass |
| Minimum passes | 1 (if `EXIT` is after the body) | 0 |
| Condition meaning | "stop when true" | "continue while true" |

### One line to remember
`WHILE cond LOOP ... END LOOP;` checks first, so it may run zero times; do not forget to change the variable inside the loop.

## ===== FOR loop =====
The **`FOR`** loop is the most used loop in PL/pgSQL. It comes in two main kinds:
1. **Numeric FOR** — runs over a **range of integers**.
2. **Query FOR** — runs **once for every row** a query returns.

Typical uses: processing records one by one, walking through a number range, automating repeated work.

### Syntax
```sql
-- no-run
-- 1. numeric range
FOR counter IN [REVERSE] start_value .. end_value [BY step] LOOP
    statements;
END LOOP;

-- 2. rows of a query
FOR record_var IN query LOOP
    statements;
END LOOP;
```

| Part | Meaning |
|---|---|
| `counter` | the loop variable; it is **declared automatically** as an integer and exists only inside the loop |
| `start_value .. end_value` | the range, both ends **included** |
| `REVERSE` | count **downwards**; then write the **bigger** number first (`5 .. 1`) |
| `BY step` | jump size (default 1) (my addition) |
| `record_var` | a `RECORD` (or row-type) variable that holds the current row |
| `query` | any `SELECT`; its rows are handled one at a time |
| `statements` | what runs on each pass |

The loop **ends by itself** when the range or the rows run out — no `EXIT` needed.

### Working: sample table
```sql
DROP TABLE IF EXISTS courses CASCADE;
CREATE TABLE courses (course_id INT PRIMARY KEY, course_name TEXT, instructor TEXT);
INSERT INTO courses VALUES
 (1, 'Database Systems', 'Asha'),
 (2, 'Operating Systems', 'Ravi'),
 (3, 'Computer Networks', 'Neha');

-- Example 1: basic numeric FOR, 1 to 5
DO $$
BEGIN
    FOR i IN 1..5 LOOP
        RAISE NOTICE 'Step %', i;
    END LOOP;
END
$$;
-- NOTICE: Step 1
-- NOTICE: Step 2
-- NOTICE: Step 3
-- NOTICE: Step 4
-- NOTICE: Step 5

-- Example 2: REVERSE, 5 down to 1
DO $$
BEGIN
    FOR i IN REVERSE 5..1 LOOP
        RAISE NOTICE 'Countdown %', i;
    END LOOP;
END
$$;
-- NOTICE: Countdown 5
-- NOTICE: Countdown 4
-- NOTICE: Countdown 3
-- NOTICE: Countdown 2
-- NOTICE: Countdown 1

-- Example 3: FOR over a SELECT, using a RECORD variable
DO $$
DECLARE
    c RECORD;
BEGIN
    FOR c IN SELECT course_name, instructor FROM courses ORDER BY course_id LOOP
        RAISE NOTICE '% is taught by %', c.course_name, c.instructor;
    END LOOP;
END
$$;
-- NOTICE: Database Systems is taught by Asha
-- NOTICE: Operating Systems is taught by Ravi
-- NOTICE: Computer Networks is taught by Neha
```

Notes:
- In Example 1 the variable `i` was **not declared** — the numeric `FOR` creates it.
- In Example 2, `REVERSE 1..5` would run **zero** times. With `REVERSE`, write the high number first.
- In Example 3 the rows come in the order of the query's `ORDER BY`; without `ORDER BY` the order is not guaranteed.

### BY step and FOREACH over an array (my addition)
```sql
DO $$
DECLARE
    names TEXT[] := ARRAY['Asha', 'Ravi', 'Neha'];
    n TEXT;
BEGIN
    FOR i IN 0..20 BY 5 LOOP
        RAISE NOTICE 'every 5th: %', i;
    END LOOP;

    FOREACH n IN ARRAY names LOOP       -- loop over array elements
        RAISE NOTICE 'hello %', n;
    END LOOP;
END
$$;
-- NOTICE: every 5th: 0
-- NOTICE: every 5th: 5
-- NOTICE: every 5th: 10
-- NOTICE: every 5th: 15
-- NOTICE: every 5th: 20
-- NOTICE: hello Asha
-- NOTICE: hello Ravi
-- NOTICE: hello Neha
```

**Performance tip (my addition):** a `FOR ... IN SELECT` loop that runs one `UPDATE` per row is much slower than **one** set-based `UPDATE` statement. Use loops for logic that SQL cannot express easily, not for bulk changes.

### One line to remember
`FOR i IN 1..n LOOP` for numbers (add `REVERSE` for countdown), `FOR r IN SELECT ... LOOP` for rows — both stop on their own.

## ===== EXIT statement =====
**`EXIT`** ends a loop **early**, before all passes are done. Control jumps to the first statement **after** `END LOOP`. It works in **every loop type**: `LOOP`, `WHILE`, `FOR` and `FOREACH`.

Why use it:
- to **stop when a condition is met** (found what you were looking for),
- to get **better control** over loops in PL/pgSQL blocks,
- to **skip useless passes** and save work.

### Syntax
```sql
-- no-run
EXIT;                    -- leave the loop now
EXIT WHEN condition;     -- leave the loop only if condition is true
EXIT label [WHEN condition];   -- (my addition) leave an OUTER loop by its label
```

| Part | Meaning |
|---|---|
| `condition` | a Boolean expression; when true, the loop ends |

### Working: sample table
```sql
DROP TABLE IF EXISTS trains CASCADE;
CREATE TABLE trains (train_id INT PRIMARY KEY, route TEXT);
INSERT INTO trains VALUES
 (12001, 'Pune - Mumbai'),
 (12002, 'Delhi - Agra'),
 (12003, 'Indore - Bhopal'),
 (12004, 'Chennai - Madurai');

-- Example 1: plain EXIT inside IF, stop once the counter reaches 5
DO $$
DECLARE
    i INT := 1;
BEGIN
    LOOP
        RAISE NOTICE 'Counter: %', i;
        IF i >= 5 THEN
            EXIT;
        END IF;
        i := i + 1;
    END LOOP;
    RAISE NOTICE 'Left the loop at %', i;
END
$$;
-- NOTICE: Counter: 1
-- NOTICE: Counter: 2
-- NOTICE: Counter: 3
-- NOTICE: Counter: 4
-- NOTICE: Counter: 5
-- NOTICE: Left the loop at 5

-- Example 2: EXIT WHEN, checked on every pass, stop at 4
DO $$
DECLARE
    i INT := 1;
BEGIN
    LOOP
        RAISE NOTICE 'Counter: %', i;
        EXIT WHEN i = 4;
        i := i + 1;
    END LOOP;
END
$$;
-- NOTICE: Counter: 1
-- NOTICE: Counter: 2
-- NOTICE: Counter: 3
-- NOTICE: Counter: 4

-- Example 3: EXIT from a FOR loop over table rows, stop at train 12003
DO $$
DECLARE
    t RECORD;
BEGIN
    FOR t IN SELECT train_id, route FROM trains ORDER BY train_id LOOP
        RAISE NOTICE 'Checking train % (%)', t.train_id, t.route;
        EXIT WHEN t.train_id = 12003;
    END LOOP;
    RAISE NOTICE 'Search finished';
END
$$;
-- NOTICE: Checking train 12001 (Pune - Mumbai)
-- NOTICE: Checking train 12002 (Delhi - Agra)
-- NOTICE: Checking train 12003 (Indore - Bhopal)
-- NOTICE: Search finished
```

In Example 3 the row for 12004 is **never processed**: the loop ended as soon as 12003 was reached.

### EXIT with a label (my addition)
In nested loops, a plain `EXIT` leaves only the **innermost** loop. Put a label `<<name>>` on the outer loop and `EXIT name` to leave both.

```sql
DO $$
BEGIN
    <<outer_loop>>
    FOR r IN 1..3 LOOP
        FOR c IN 1..3 LOOP
            EXIT outer_loop WHEN r * c = 4;
            RAISE NOTICE 'r=% c=%', r, c;
        END LOOP;
    END LOOP outer_loop;
    RAISE NOTICE 'done';
END
$$;
-- NOTICE: r=1 c=1
-- NOTICE: r=1 c=2
-- NOTICE: r=1 c=3
-- NOTICE: r=2 c=1
-- NOTICE: done
```

### One line to remember
`EXIT` (or `EXIT WHEN cond`) leaves the current loop immediately; `EXIT label` leaves an outer loop.

## ===== CONTINUE statement =====
**`CONTINUE`** **skips the rest of the current pass** and jumps to the **next pass** of the loop. The loop itself keeps running. It works in `LOOP`, `WHILE`, `FOR` and `FOREACH`.

Why use it:
- to **skip** some values and **move on** to the next one,
- to run statements **only for some** passes,
- to keep loop code **readable** (no deep `IF` nesting).

### Syntax
```sql
-- no-run
CONTINUE;                     -- skip to the next pass now
CONTINUE WHEN condition;      -- skip only if condition is true
CONTINUE label [WHEN ...];    -- go to the next pass of the labelled (outer) loop
```

| | `CONTINUE` | `EXIT` |
|---|---|---|
| What it ends | only the **current pass** | the **whole loop** |
| What happens next | next pass starts (in `WHILE`/`FOR`, the condition/range is checked again) | first statement after `END LOOP` |

```
pass:     1      2      3      4      5
CONTINUE  run    run    skip   run    run     -> loop finishes normally
EXIT      run    run    stop                  -> passes 4, 5 never happen
```

### Example 1: basic CONTINUE in a LOOP (skip 3)
```sql
DO $$
DECLARE
    i INT := 0;
BEGIN
    LOOP
        i := i + 1;
        EXIT WHEN i > 5;
        IF i = 3 THEN
            CONTINUE;
        END IF;
        RAISE NOTICE 'Value: %', i;
    END LOOP;
END
$$;
-- NOTICE: Value: 1
-- NOTICE: Value: 2
-- NOTICE: Value: 4
-- NOTICE: Value: 5
```

Important: in a plain `LOOP`, **increase the counter before `CONTINUE`**. If the `i := i + 1` were after the `CONTINUE`, then at `i = 3` the increment would be skipped forever — an endless loop.

### Example 2: CONTINUE WHEN — print only odd numbers
```sql
DO $$
DECLARE
    i INT := 0;
BEGIN
    WHILE i < 9 LOOP
        i := i + 1;
        CONTINUE WHEN i % 2 = 0;     -- even -> skip
        RAISE NOTICE 'Odd: %', i;
    END LOOP;
END
$$;
-- NOTICE: Odd: 1
-- NOTICE: Odd: 3
-- NOTICE: Odd: 5
-- NOTICE: Odd: 7
-- NOTICE: Odd: 9
```

### Example 3: CONTINUE in a FOR loop (skip 5)
```sql
DO $$
BEGIN
    FOR i IN 1..7 LOOP
        CONTINUE WHEN i = 5;
        RAISE NOTICE 'Number: %', i;
    END LOOP;
END
$$;
-- NOTICE: Number: 1
-- NOTICE: Number: 2
-- NOTICE: Number: 3
-- NOTICE: Number: 4
-- NOTICE: Number: 6
-- NOTICE: Number: 7
```

A `FOR` loop moves its counter by itself, so there is no endless-loop risk here.

### Example 4: CONTINUE with a loop label (nested loops)
`CONTINUE outer_label` jumps straight to the **next pass of the outer loop**, skipping the rest of the inner loop.

```sql
DO $$
BEGIN
    <<rows_loop>>
    FOR r IN 1..3 LOOP
        FOR c IN 1..3 LOOP
            CONTINUE rows_loop WHEN c > r;   -- go to next r
            RAISE NOTICE 'r=%, c=%', r, c;
        END LOOP;
    END LOOP rows_loop;
END
$$;
-- NOTICE: r=1, c=1
-- NOTICE: r=2, c=1
-- NOTICE: r=2, c=2
-- NOTICE: r=3, c=1
-- NOTICE: r=3, c=2
-- NOTICE: r=3, c=3
```

The output is a "triangle": for each `r`, only columns `c <= r` print, because as soon as `c > r` we jump to the next row.

### One line to remember
`CONTINUE` / `CONTINUE WHEN cond` skips the rest of this pass and starts the next one; `CONTINUE label` does it for an outer loop.

## ===== Mini project: exam result processor =====
A coaching centre stores marks. We use **SQL conditionals** to build a report, and a **PL/pgSQL function with loops** to award scholarships — practising everything in this section.

```
 students                       marks
 +------------+------+          +------------+---------+-------+
 | student_id | name |--1---N---| student_id | subject | score |   score NULL = absent
 +------------+------+          +------------+---------+-------+   score stored as TEXT
                                                                   in an old import table
```

```sql
DROP TABLE IF EXISTS marks CASCADE;
DROP TABLE IF EXISTS students CASCADE;
DROP TABLE IF EXISTS old_import CASCADE;
DROP FUNCTION IF EXISTS award_scholarships(INT);

CREATE TABLE students (student_id INT PRIMARY KEY, name TEXT, city TEXT);
CREATE TABLE marks (
    student_id INT REFERENCES students,
    subject    TEXT,
    score      INT,                 -- NULL = absent
    PRIMARY KEY (student_id, subject)
);
CREATE TABLE old_import (student_id INT, subject TEXT, score_text TEXT);

INSERT INTO students VALUES
 (1, 'Asha', 'Pune'), (2, 'Ravi', NULL), (3, 'Neha', 'Indore'),
 (4, 'Karan', 'Delhi'), (5, 'Meera', NULL);
INSERT INTO marks VALUES
 (1, 'Maths', 92), (1, 'Science', 85),
 (2, 'Maths', 38), (2, 'Science', NULL),
 (3, 'Maths', 74), (3, 'Science', 81),
 (4, 'Maths', 55), (4, 'Science', 47),
 (5, 'Maths', 0),  (5, 'Science', 66);
INSERT INTO old_import VALUES (4, 'English', '68'), (5, 'English', ''), (1, 'English', '90');

-- Q1. Grade every mark with CASE; COALESCE shows absentees clearly.
SELECT s.name, m.subject,
       COALESCE(m.score::text, 'absent') AS score,
       CASE
           WHEN m.score IS NULL THEN '-'
           WHEN m.score >= 75   THEN 'A'
           WHEN m.score >= 50   THEN 'B'
           WHEN m.score >= 40   THEN 'C'
           ELSE 'F'
       END AS grade
FROM marks m JOIN students s USING (student_id)
ORDER BY s.student_id, m.subject;
--  name  | subject | score  | grade
-- -------+---------+--------+-------
--  Asha  | Maths   | 92     | A
--  Asha  | Science | 85     | A
--  Ravi  | Maths   | 38     | F
--  Ravi  | Science | absent | -
--  Neha  | Maths   | 74     | B
--  Neha  | Science | 81     | A
--  Karan | Maths   | 55     | B
--  Karan | Science | 47     | C
--  Meera | Maths   | 0      | F
--  Meera | Science | 66     | B
-- (10 rows)

-- Q2. Load the old text import: '' -> NULL with NULLIF, then CAST to int.
INSERT INTO marks (student_id, subject, score)
SELECT student_id, subject, CAST(NULLIF(score_text, '') AS INT)
FROM old_import;
SELECT * FROM marks WHERE subject = 'English' ORDER BY student_id;
--  student_id | subject | score
-- ------------+---------+-------
--           1 | English |    90
--           4 | English |    68
--           5 | English |
-- (3 rows)

-- Q3. One row per student: subjects sat, absences, average (absent not counted),
--     and the city with a default.
SELECT s.name,
       COALESCE(s.city, 'not given') AS city,
       count(m.score)                              AS sat,
       count(*) FILTER (WHERE m.score IS NULL)     AS absent,
       round(avg(m.score), 1)                      AS avg_score
FROM students s JOIN marks m USING (student_id)
GROUP BY s.student_id, s.name, s.city
ORDER BY s.student_id;
--  name  |   city    | sat | absent | avg_score
-- -------+-----------+-----+--------+-----------
--  Asha  | Pune      |   3 |      0 |      89.0
--  Ravi  | not given |   1 |      1 |      38.0
--  Neha  | Indore    |   2 |      0 |      77.5
--  Karan | Delhi     |   3 |      0 |      56.7
--  Meera | not given |   2 |      1 |      33.0
-- (5 rows)

-- Q4. Pass rate per subject; NULLIF guards against a subject where nobody sat.
SELECT subject,
       count(*) FILTER (WHERE score >= 40)  AS passed,
       count(score)                         AS sat,
       round(100.0 * count(*) FILTER (WHERE score >= 40) / NULLIF(count(score), 0), 1) AS pass_pct
FROM marks
GROUP BY subject
ORDER BY subject;
--  subject | passed | sat | pass_pct
-- ---------+--------+-----+----------
--  English |      2 |   2 |    100.0
--  Maths   |      3 |   5 |     60.0
--  Science |      4 |   4 |    100.0
-- (3 rows)

-- Q5. A zero is suspicious (probably not entered). Average with and without zeros.
SELECT round(avg(score), 2) AS avg_with_zero,
       round(avg(NULLIF(score, 0)), 2) AS avg_ignoring_zero
FROM marks;
--  avg_with_zero | avg_ignoring_zero
-- ---------------+-------------------
--          63.27 |             69.60
-- (1 row)

-- Q6. A PL/pgSQL function: walk students by average (FOR over a query),
--     skip anyone with an absence (CONTINUE), stop when the budget runs out (EXIT),
--     and choose the amount with IF/ELSIF.
CREATE FUNCTION award_scholarships(budget INT) RETURNS INT
LANGUAGE plpgsql AS $$
DECLARE
    st     RECORD;
    amount INT;
    given  INT := 0;
BEGIN
    FOR st IN
        SELECT s.name, avg(m.score) AS avg_score,
               count(*) FILTER (WHERE m.score IS NULL) AS absences
        FROM students s JOIN marks m USING (student_id)
        GROUP BY s.student_id, s.name
        ORDER BY avg(m.score) DESC
    LOOP
        CONTINUE WHEN st.absences > 0;          -- rule: no absences allowed

        IF st.avg_score >= 85 THEN
            amount := 5000;
        ELSIF st.avg_score >= 70 THEN
            amount := 3000;
        ELSE
            amount := 0;
        END IF;

        EXIT WHEN amount = 0;                   -- sorted by avg, so nobody below qualifies
        IF given + amount > budget THEN
            RAISE NOTICE 'Budget over before %', st.name;
            EXIT;
        END IF;

        given := given + amount;
        RAISE NOTICE '% (avg %) gets %', st.name, round(st.avg_score, 1), amount;
    END LOOP;
    RETURN given;
END
$$;

SELECT award_scholarships(10000) AS total_given;
-- NOTICE: Asha (avg 89.0) gets 5000
-- NOTICE: Neha (avg 77.5) gets 3000
--  total_given
-- -------------
--         8000
-- (1 row)
SELECT award_scholarships(6000) AS total_given;
-- NOTICE: Asha (avg 89.0) gets 5000
-- NOTICE: Budget over before Neha
--  total_given
-- -------------
--         5000
-- (1 row)

-- Q7. WHILE loop: how many years of 10% fee rise until the fee crosses 1,00,000?
DO $$
DECLARE
    fee  NUMERIC := 60000;
    yrs  INT := 0;
BEGIN
    WHILE fee <= 100000 LOOP
        fee := round(fee * 1.10);
        yrs := yrs + 1;
    END LOOP;
    RAISE NOTICE 'After % years the fee is %', yrs, fee;
END
$$;
-- NOTICE: After 6 years the fee is 106294
```

What each query practised:

| Query | Feature |
|---|---|
| Q1 | searched `CASE`, `COALESCE`, `::text` cast |
| Q2 | `NULLIF('', ...)` + `CAST` while loading text data |
| Q3 | `COALESCE` default, `count(col)` vs `FILTER` |
| Q4 | `NULLIF(x, 0)` against division by zero |
| Q5 | `NULLIF(score, 0)` to ignore suspicious zeros |
| Q6 | `FOR` over a query, `CONTINUE WHEN`, `IF/ELSIF`, `EXIT WHEN`, `EXIT` |
| Q7 | `WHILE` loop |

### One line to remember
In SQL use `CASE`, `COALESCE`, `NULLIF` and `CAST` to shape values; in PL/pgSQL use `IF` to choose, `LOOP`/`WHILE`/`FOR` to repeat, `EXIT` to stop and `CONTINUE` to skip.

## Practice questions

**Practice question 1:** What does this return? `SELECT COALESCE(NULLIF(0, 0), NULLIF(5, 0), 9);`
<details><summary>Answer</summary>

```sql
SELECT COALESCE(NULLIF(0, 0), NULLIF(5, 0), 9) AS answer;
--  answer
-- --------
--       5
-- (1 row)
```
`NULLIF(0, 0)` is `NULL` (equal), `NULLIF(5, 0)` is `5` (different), so `COALESCE` returns the first non-NULL: **5**.
</details>

**Practice question 2:** Why does `SELECT CASE NULL WHEN NULL THEN 'yes' ELSE 'no' END;` return `no`?
<details><summary>Answer</summary>

Simple `CASE` compares with `=`, and `NULL = NULL` is `NULL` (unknown), not true. So the `WHEN` does not match and `ELSE` is used. Write `CASE WHEN x IS NULL THEN ...` instead.
</details>

**Practice question 3:** This block never finishes. Why, and how do you fix it?
```sql
-- no-run
DO $$
DECLARE i INT := 0;
BEGIN
    LOOP
        EXIT WHEN i >= 5;
        CONTINUE WHEN i = 2;
        RAISE NOTICE '%', i;
        i := i + 1;
    END LOOP;
END $$;
```
<details><summary>Answer</summary>

When `i` reaches 2, `CONTINUE` jumps back to the top **before** `i := i + 1` runs, so `i` stays 2 forever. Move the increment before the `CONTINUE` (or use `FOR i IN 0..4 LOOP`, which increments by itself):

```sql
DO $$
DECLARE i INT := 0;
BEGIN
    LOOP
        i := i + 1;
        EXIT WHEN i > 5;
        CONTINUE WHEN i = 3;
        RAISE NOTICE '%', i - 1;
    END LOOP;
END $$;
-- NOTICE: 0
-- NOTICE: 1
-- NOTICE: 3
-- NOTICE: 4
```
</details>

**Practice question 4:** `SELECT 7 / 2, CAST(7 AS NUMERIC) / 2;` — what are the two results and why are they different?
<details><summary>Answer</summary>

```sql
SELECT 7 / 2 AS int_div, CAST(7 AS NUMERIC) / 2 AS num_div;
--  int_div |      num_div
-- ---------+--------------------
--        3 | 3.5000000000000000
-- (1 row)
```
`7 / 2` is integer division, so the fraction is dropped (**3**). Casting one side to `NUMERIC` gives exact decimal division (**3.5000000000000000**).
</details>
