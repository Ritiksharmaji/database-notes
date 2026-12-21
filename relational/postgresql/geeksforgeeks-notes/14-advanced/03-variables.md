# Variables
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

A **variable** is a named, temporary storage place inside a block. It has a **data type** and holds one value at a time. Variables let you:
- declare values and give them a start value
- keep the result of a query for later steps
- do calculations and change data step by step
- write cleaner code (a name instead of a repeated expression)

## Syntax
```sql
-- no-run
DECLARE
  variable_name [ CONSTANT ] data_type [ NOT NULL ] [ { := | = | DEFAULT } initial_value ];
```
- **variable_name** – the name you will use in the block
- **data_type** – any Postgres type: `integer`, `varchar(50)`, `numeric(10,2)`, `date`, `jsonb`, `text[]` ...
- **initial_value** – optional. If you leave it out, the variable starts as **NULL** (my addition)
- `NOT NULL` – the variable must always have a value, so you must give an initial value (my addition)
- `:=`, `=` and `DEFAULT` all mean the same in a declaration (my addition)

## Example 1: Declare and initialise
```sql
DO $$
DECLARE
  roll_no     integer       := 101;
  full_name   text          := 'Neha Sharma';
  cgpa        numeric(3,1)  := 8.7;
  joined_on   date          DEFAULT DATE '2025-07-15';
  nickname    text;                          -- no start value → NULL
BEGIN
  RAISE NOTICE 'Roll %: %, CGPA %, joined %, nickname %',
               roll_no, full_name, cgpa, joined_on, nickname;
END
$$;
-- NOTICE:  Roll 101: Neha Sharma, CGPA 8.7, joined 2025-07-15, nickname <NULL>
```
Note: a NULL argument prints as `<NULL>` in a `RAISE` message.

## Example 2: Assign a value later
Two ways to put a value into a variable after the declaration:
1. **`:=`** (or `=`) with an expression
2. **`SELECT ... INTO var`** with a query (my addition)

```sql
DROP TABLE IF EXISTS students CASCADE;
CREATE TABLE students (id int PRIMARY KEY, name text, city text, marks int);
INSERT INTO students VALUES (1,'Asha','Pune',88),(2,'Ravi','Delhi',72),(3,'Karan','Pune',91);

DO $$
DECLARE
  campus_city text;
  top_marks   int;
  top_name    text;
BEGIN
  campus_city := 'Pune';                                   -- way 1
  SELECT name, marks INTO top_name, top_marks              -- way 2
  FROM students WHERE city = campus_city
  ORDER BY marks DESC LIMIT 1;
  RAISE NOTICE 'Topper in %: % (%)', campus_city, top_name, top_marks;
END
$$;
-- NOTICE:  Topper in Pune: Karan (91)
```
If the query returns **no rows**, the target variables become NULL. If it returns **more than one row**, only the first is kept. Add `STRICT` (`SELECT ... INTO STRICT`) to raise an error in both cases instead (my addition).

## Example 3: Copy a column's type with `%TYPE`
`variable table.column%TYPE` gives the variable **the same type as that column**. If the column type changes later, the code still works.

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, emp_name varchar(40), salary numeric(10,2));
INSERT INTO employees VALUES (7,'Asha',65000),(8,'Ravi',52000);

DO $$
DECLARE
  who  employees.emp_name%TYPE;      -- varchar(40)
  pay  employees.salary%TYPE;        -- numeric(10,2)
BEGIN
  SELECT emp_name, salary INTO who, pay FROM employees WHERE emp_id = 8;
  RAISE NOTICE '% earns %', who, pay;
END
$$;
-- NOTICE:  Ravi earns 52000.00
```

## `%ROWTYPE` and `RECORD` (my addition)
| Declaration | Holds | Shape known when? |
|---|---|---|
| `v employees%ROWTYPE` | one whole row of `employees` | at declare time (fixed columns) |
| `v record` | one row of **any** query | when you assign to it |

```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (emp_id int PRIMARY KEY, emp_name varchar(40), salary numeric(10,2));
INSERT INTO employees VALUES (7,'Asha',65000),(8,'Ravi',52000);

DO $$
DECLARE
  e   employees%ROWTYPE;
  r   record;
BEGIN
  SELECT * INTO e FROM employees WHERE emp_id = 7;
  RAISE NOTICE 'rowtype: % / %', e.emp_name, e.salary;

  FOR r IN SELECT emp_name, salary * 12 AS yearly FROM employees ORDER BY emp_id LOOP
    RAISE NOTICE 'record: % → %', r.emp_name, r.yearly;
  END LOOP;
END
$$;
-- NOTICE:  rowtype: Asha / 65000.00
-- NOTICE:  record: Asha → 780000.00
-- NOTICE:  record: Ravi → 624000.00
```

## Example 4: Variables in nested blocks (scope)
- A variable is visible in its own block **and all inner blocks**.
- If an inner block declares a variable with the **same name**, the inner one **hides** (shadows) the outer one.
- To reach the hidden outer one, give the outer block a **label** and write `label.variable`.

```sql
DO $$
<<outer_blk>>
DECLARE
  batch text := '2025-A';
BEGIN
  RAISE NOTICE 'outer sees: %', batch;
  DECLARE
    batch text := '2025-B';               -- same name, hides the outer one
  BEGIN
    RAISE NOTICE 'inner sees: %', batch;
    RAISE NOTICE 'inner reaches outer: %', outer_blk.batch;
  END;
  RAISE NOTICE 'back in outer: %', batch;
END outer_blk
$$;
-- NOTICE:  outer sees: 2025-A
-- NOTICE:  inner sees: 2025-B
-- NOTICE:  inner reaches outer: 2025-A
-- NOTICE:  back in outer: 2025-A
```

```
outer_blk scope:  batch = '2025-A'
  └─ inner scope:  batch = '2025-B'   (outer_blk.batch still = '2025-A')
```

**One line to remember:** declare with `name type := value`; use `%TYPE` / `%ROWTYPE` to follow the table's types; use labels to reach a shadowed outer variable.

---
← [Block Structure](02-block-structure.md) | [Section overview](README.md) · [Quick view](notes.md) | [Constants](04-constants.md) →
