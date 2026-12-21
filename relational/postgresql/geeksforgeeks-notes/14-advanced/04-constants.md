# Constants
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

A **constant** is a variable whose value is **fixed once** at declaration and **cannot be changed** later in the block. Why use one:
- the value must stay the same for the whole run
- a meaningful name (`gst_rate`) replaces a "magic number" (`0.18`)
- code is easier to read and maintain
- if the value changes in future, you edit **one place**

## Syntax
```sql
-- no-run
DECLARE
  constant_name CONSTANT data_type := value;
```
- **constant_name** – its name
- **CONSTANT** – the keyword that makes it read-only
- **data_type** – its type
- **value** – the fixed value; it is **required** (a constant without a value is an error)

## Example 1: Use a constant in a calculation
```sql
DO $$
DECLARE
  gst_rate   CONSTANT numeric := 0.18;
  course_fee numeric := 12000;
BEGIN
  RAISE NOTICE 'Fee with GST: %', course_fee * (1 + gst_rate);
END
$$;
-- NOTICE:  Fee with GST: 14160.00
```

## Example 2: Trying to change a constant
The error is found when the block is **compiled**, before any line runs.

```sql
-- no-run   (deliberate error)
DO $$
DECLARE
  gst_rate CONSTANT numeric := 0.18;
BEGIN
  gst_rate := 0.12;
END
$$;
-- ERROR:  variable "gst_rate" is declared CONSTANT
-- LINE 5:   gst_rate := 0.12;
--           ^
```

## Example 3: A constant set from the clock
The value of a constant is fixed **when the block starts** (when the declaration runs), even if it comes from a function. Below, `started_at` keeps the start time while the real clock moves on by 2 seconds.

```sql
DO $$
DECLARE
  started_at CONSTANT timestamptz := clock_timestamp();
BEGIN
  PERFORM pg_sleep(2);
  RAISE NOTICE 'clock now - started_at = % seconds',
               round(extract(epoch FROM clock_timestamp() - started_at));
END
$$;
-- NOTICE:  clock now - started_at = 2 seconds
```
If you print both timestamps, the "now" value is 2 seconds after `started_at` (exact values depend on when you run it).

`now()` vs `clock_timestamp()` (my addition):

| Function | Returns |
|---|---|
| `now()` / `CURRENT_TIMESTAMP` | the start time of the **current transaction** – the same value for every call in it |
| `clock_timestamp()` | the **real** time at the moment of the call – changes even inside one statement |

So if the example used `now()` instead of `clock_timestamp()` in the `RAISE`, the difference would be 0, because `now()` does not move inside one transaction.

**One line to remember:** `name CONSTANT type := value;` – set once, assignment later is a compile error.

---
← [Variables](03-variables.md) | [Section overview](README.md) · [Quick view](notes.md) | [Stored Procedures](05-stored-procedures.md) →
