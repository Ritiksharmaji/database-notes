# CONCAT()
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

**`CONCAT()`** joins **two or more strings** into one. Typical use: building a full name, an address line or a label from several columns.

## Syntax
```sql
-- no-run
SELECT CONCAT(string_1, string_2, ...);
```
`string_1, string_2, ...` can be text literals, columns, or any values (numbers and dates are turned into text automatically).

## Examples
```sql
DROP TABLE IF EXISTS employees CASCADE;
CREATE TABLE employees (
  emp_id     int PRIMARY KEY,
  first_name text NOT NULL,
  last_name  text NOT NULL,
  department text NOT NULL
);
INSERT INTO employees VALUES
  (1, 'Asha',  'Rao',   'Sales'),
  (2, 'Ravi',  'Kumar', 'IT'),
  (3, 'Neha',  'Singh', 'HR');

-- Example 1: first + last name
SELECT CONCAT(first_name, ' ', last_name) AS full_name
FROM employees ORDER BY emp_id;
--   full_name
-- -------------
--  Asha Rao
--  Ravi Kumar
--  Neha Singh

-- Example 2: several columns and literals
SELECT CONCAT(first_name, ' ', last_name, ' - ', department) AS employee_details
FROM employees ORDER BY emp_id;
--  employee_details
-- -------------------
--  Asha Rao - Sales
--  Ravi Kumar - IT
--  Neha Singh - HR
```

### Example 3: CONCAT with NULL
```sql
DROP TABLE IF EXISTS contacts CASCADE;
CREATE TABLE contacts (
  contact_id int PRIMARY KEY,
  name       varchar(50),
  email      varchar(100),
  phone      varchar(20)
);
INSERT INTO contacts VALUES
  (1, 'Karan Mehta', 'karan@mail.in', '98200 11111'),
  (2, 'Divya Shah',  'divya@mail.in', NULL),
  (3, 'Arjun Nair',  'arjun@mail.in', '98200 33333');

SELECT CONCAT(name, ' (', email, ') ', phone) AS contact_info
FROM contacts ORDER BY contact_id;
--                contact_info
-- -------------------------------------------
--  Karan Mehta (karan@mail.in) 98200 11111
--  Divya Shah (divya@mail.in)
--  Arjun Nair (arjun@mail.in) 98200 33333
```
`CONCAT` **treats NULL as an empty string**, so Divya's row is still built (just without the phone).

## CONCAT vs `||` vs CONCAT_WS (my addition)
| Way | NULL inside | Separator |
|---|---|---|
| `CONCAT(a, b, c)` | NULL is **ignored** | none, you add it yourself |
| `a \|\| b \|\| c` | **whole result becomes NULL** | none |
| `CONCAT_WS(sep, a, b, c)` | NULL is skipped **and so is its separator** | `sep` put **between** values |

```sql
SELECT CONCAT('Divya', ' ', NULL, 'Shah')       AS with_concat,
       'Divya' || ' ' || NULL || 'Shah'          AS with_pipes,
       CONCAT_WS(', ', 'Flat 4', NULL, 'Pune')   AS with_ws,
       'Order #' || 42                           AS pipes_number;
--  with_concat | with_pipes |   with_ws    | pipes_number
-- -------------+------------+--------------+--------------
--  Divya Shah  |            | Flat 4, Pune | Order #42
```
`with_pipes` is NULL (shown blank). Use `||` when you *want* NULL to spread; use `CONCAT`/`CONCAT_WS` when you want missing parts quietly dropped.

**One line to remember:** `CONCAT` ignores NULLs, `||` turns the whole thing NULL, `CONCAT_WS` adds a separator only between non-NULL parts.

---
← [EXTRACT()](09-extract.md) | [Section overview](README.md) · [Quick view](notes.md) | [FORMAT()](11-format.md) →
