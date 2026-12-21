# String Functions in SQL
> Part of **SQL Functions** (GeeksforGeeks SQL tutorial, section 8). Notes are in my own words.

**String functions** clean, format, compare and cut text inside a query. The page splits them into **basic** and **advanced** ones.

## Basic string functions

### CONCAT — join strings
```sql
SELECT concat('Asha', ' ', 'Rao')        AS with_concat,
       'Asha' || ' ' || 'Rao'           AS with_pipes,
       concat('x', NULL, 'y')           AS concat_skips_null,
       ('x' || NULL || 'y') IS NULL     AS pipes_give_null;
--  with_concat | with_pipes | concat_skips_null | pipes_give_null
-- -------------+------------+-------------------+----------------
--  Asha Rao    | Asha Rao   | xy                | t
```
Trap (my addition): `concat()` **ignores NULL**, but `||` with a NULL gives **NULL**.

### CHAR_LENGTH / CHARACTER_LENGTH / LENGTH — number of characters
```sql
SELECT char_length('Neha')       AS a,
       length('Neha')            AS b,
       character_length('naïve') AS chars,
       octet_length('naïve')     AS bytes;
--  a | b | chars | bytes
-- ---+---+-------+------
--  4 | 4 |     5 |     6
```
In Postgres all three count **characters**. `octet_length` counts **bytes** (ï takes 2 bytes in UTF-8). In MySQL, `LENGTH()` counts bytes — a common surprise. (my addition)

### UPPER / LOWER
```sql
SELECT upper('ravi kumar')   AS up,
       lower('RAVI Kumar')   AS low,
       initcap('ravi kumar') AS title_case;   -- initcap is Postgres-only (my addition)
--      up     |    low     | title_case
-- ------------+------------+-----------
--  RAVI KUMAR | ravi kumar | Ravi Kumar
```

### REPLACE — swap every match
```sql
SELECT replace('2026-03-15', '-', '/') AS slashed;
--   slashed
-- ------------
--  2026/03/15
```

### SUBSTRING / SUBSTR — part of a string
Positions start at **1**, not 0.
```sql
SELECT substring('Database' FROM 1 FOR 4) AS a,
       substr('Database', 5)              AS b,   -- from position 5 to the end
       substring('Database', 5, 2)        AS c;
--   a   |  b   | c
-- ------+------+----
--  Data | base | ba
```

### LEFT / RIGHT — n characters from one end
```sql
SELECT left('Karan Mehta', 5) AS first5, right('Karan Mehta', 5) AS last5;
--  first5 | last5
-- --------+------
--  Karan  | Mehta
```

### INSTR → strpos / position
MySQL `INSTR(str, sub)` gives the 1-based position of the first match, 0 if none. Postgres uses `strpos` or `position`.
```sql
SELECT strpos('karan@mail.com', '@')        AS at_pos,
       position('@' IN 'karan@mail.com')    AS same_thing,
       strpos('karan', 'z')                 AS not_found;
--  at_pos | same_thing | not_found
-- --------+------------+----------
--       6 |          6 |         0
```

### TRIM — remove spaces or chosen characters from both ends
```sql
SELECT '[' || trim('   hi   ') || ']'      AS both_spaces,
       trim(BOTH '*' FROM '**sale**')       AS stars,
       trim(LEADING '0' FROM '000450')      AS no_lead_zero,
       trim(TRAILING '.' FROM 'end...')     AS no_dots;
--  both_spaces | stars | no_lead_zero | no_dots
-- -------------+-------+--------------+--------
--  [hi]        | sale  | 450          | end
```

### REVERSE
```sql
SELECT reverse('level') AS palindrome, reverse('Ravi') AS backwards;
--  palindrome | backwards
-- ------------+----------
--  level      | ivaR
```

### RTRIM — right side only (full topic below)

### SPACE(n) → repeat(' ', n)
Postgres has no `SPACE()`; use `repeat`.
```sql
SELECT '[' || repeat(' ', 3) || ']' AS three_spaces;
--  three_spaces
-- --------------
--  [   ]
```

## Advanced string functions

### ASCII — code of a character
```sql
SELECT ascii('A') AS upper_a, ascii('a') AS lower_a, chr(66) AS back_to_char;
--  upper_a | lower_a | back_to_char
-- ---------+---------+-------------
--       65 |      97 | B
```

### CONCAT_WS — join with a separator ("with separator")
It also **skips NULLs**, so you don't get double commas.
```sql
SELECT concat_ws(', ', 'Pune', NULL, 'Maharashtra', 'India') AS address;
--          address
-- --------------------------
--  Pune, Maharashtra, India
```

### FORMAT (number formatting) → to_char
In SQL Server `FORMAT(1234567.891, 'N2')` gives `1,234,567.89`. In Postgres, `format()` is a **printf-style** function, so for numbers use `to_char`.
```sql
-- no-run
-- SQL Server
SELECT FORMAT(1234567.891, 'N2');   -- 1,234,567.89
```
```sql
SELECT to_char(1234567.891, 'FM9,999,999.00') AS money_style,
       to_char(5, 'FM000')                      AS zero_padded,
       format('%s scored %s', 'Asha', 91)       AS printf_style;   -- (my addition)
--  money_style  | zero_padded |   printf_style
-- --------------+-------------+-----------------
--  1,234,567.89 | 005         | Asha scored 91
```

### LOCATE — find with a start position
MySQL `LOCATE(sub, str, start)` starts searching from `start`. Postgres has no start argument, so we search in a `substr` and add the offset back.
```sql
-- no-run
-- MySQL
SELECT LOCATE('-', 'a-b-c-d', 3);   -- 4  (second dash)
```
```sql
SELECT strpos(substr('a-b-c-d', 3), '-') + 2 AS second_dash;
--  second_dash
-- -------------
--            4
```

### LPAD / RPAD — pad to a fixed length
```sql
SELECT lpad('42', 5, '0')   AS invoice_no,
       rpad('Asha', 8, '.') AS dotted,
       lpad('Ravi', 2)      AS cut_when_too_long;
--  invoice_no |  dotted  | cut_when_too_long
-- ------------+----------+------------------
--  00042      | Asha.... | Ra
```
If the string is already longer than the length, it is **cut**.

### POSITION — standard SQL form
`position(sub IN str)` — shown above with INSTR.

### REPEAT
```sql
SELECT repeat('ab', 3) AS repeated;
--  repeated
-- ----------
--  ababab
```

### STRCMP — compare two strings
MySQL `STRCMP(a, b)` returns **0** if equal, **-1** if a sorts first, **1** if a sorts after. Postgres has no STRCMP; compare with `<`, `=`, `>` or write a CASE.
```sql
-- no-run
-- MySQL
SELECT STRCMP('apple', 'banana');   -- -1
```
```sql
SELECT CASE WHEN 'apple' < 'banana' THEN -1
            WHEN 'apple' > 'banana' THEN  1
            ELSE 0 END                  AS strcmp_style,
       'Apple' = 'apple'                AS case_sensitive_equal;
--  strcmp_style | case_sensitive_equal
-- --------------+---------------------
--            -1 | f
```
Note: Postgres compares text **case-sensitively** by default. MySQL (default collation) does not. (my addition)

## Same thing in MySQL / SQL Server / PostgreSQL
| Task | MySQL | SQL Server | PostgreSQL |
|---|---|---|---|
| join | `CONCAT(a,b)` | `CONCAT(a,b)` / `a + b` | `concat(a,b)` / `a \|\| b` |
| length | `CHAR_LENGTH(s)` | `LEN(s)` | `length(s)` |
| find | `INSTR(s, x)` | `CHARINDEX(x, s)` | `strpos(s, x)` |
| spaces | `SPACE(n)` | `SPACE(n)` | `repeat(' ', n)` |
| compare | `STRCMP(a,b)` | — | `a < b` / CASE |

**In short:** Postgres has almost all of them; the missing ones (SPACE, STRCMP, INSTR, LOCATE) are one-liners with `repeat`, `strpos` and `substr`.

---
← [Date Functions in SQL](01-date-functions-in-sql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Numeric Functions in SQL](03-numeric-functions-in-sql.md) →
