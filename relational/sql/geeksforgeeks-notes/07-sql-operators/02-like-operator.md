# LIKE Operator
> Part of **SQL Operators** (GeeksforGeeks SQL tutorial, section 7). Notes are in my own words.

**LIKE** checks if text **matches a pattern**. Use it for partial text search ("starts with", "contains", "ends with").

## Syntax
```sql
-- no-run
SELECT column1, column2
FROM table_name
WHERE column_name LIKE pattern;
```
- **column_name** – the text column to search.
- **pattern** – the text to match; it can contain wildcards.

## Wildcards
| Wildcard | Meaning | Works in |
|---|---|---|
| `%` | zero or more characters | all databases |
| `_` | exactly one character | all databases |
| `[abc]` | any one character inside the brackets | SQL Server / MS Access only |
| `[a-f]` | `-` inside brackets = a range of characters | SQL Server / MS Access only |

## Pattern table
| Pattern | Matches values that ... |
|---|---|
| `'a%'` | start with **a** |
| `'%a'` | end with **a** |
| `'a%t'` | start with **a** and end with **t** |
| `'%wow%'` | contain **wow** anywhere |
| `'_wow%'` | have **wow** starting at position 2 |
| `'_a%'` | have **a** at position 2 |
| `'a__%'` | start with **a** and are at least 3 characters long |

Testing each pattern directly (each line returns `t` = true or `f` = false):
```sql
SELECT 'asha'   LIKE 'a%'     AS starts_a,     -- t
       'meera'  LIKE '%a'     AS ends_a,       -- t
       'artist' LIKE 'a%t'    AS a_to_t,       -- t
       'say wow now' LIKE '%wow%' AS has_wow,  -- t
       'xwow!'  LIKE '_wow%'  AS wow_at_2,     -- t
       'karan'  LIKE '_a%'    AS a_at_2,       -- t
       'ab'     LIKE 'a__%'   AS a_3plus;      -- f  (only 2 characters)
--  starts_a | ends_a | a_to_t | has_wow | wow_at_2 | a_at_2 | a_3plus
--  t        | t      | t      | t       | t        | t      | f
```

## Examples
```sql
DROP TABLE IF EXISTS supplier CASCADE;
CREATE TABLE supplier (supplier_id int PRIMARY KEY, name text, city text, address text);
INSERT INTO supplier VALUES
 (1,'Café Aroma','Pune','FC Road 12'),
 (2,'Cotton King','Mumbai','Linking Road 5'),
 (3,'Spice Hub','Delhi','Chandni Chowk 9'),
 (4,'Candle Co','Pune','MG Road 44'),
 (5,'Book Nook','Mumbai','MG Road 7'),
 (6,'Craft Corner','Delhi','Hauz Khas 3');

-- basic: names starting with C
SELECT name FROM supplier WHERE name LIKE 'C%' ORDER BY supplier_id;
--  Café Aroma
--  Cotton King
--  Candle Co
--  Craft Corner

-- 1) prefix with two letters, selected columns only
SELECT supplier_id, name FROM supplier WHERE name LIKE 'Co%';
--  2 | Cotton King

-- 2) text anywhere inside
SELECT name, address FROM supplier WHERE address LIKE '%MG Road%' ORDER BY supplier_id;
--  Candle Co | MG Road 44
--  Book Nook | MG Road 7

-- 3) one unknown first letter, then "afé" (non-English letters work too)
SELECT name FROM supplier WHERE name LIKE '_afé%';
--  Café Aroma

-- 4) two LIKE conditions with AND
SELECT name FROM supplier WHERE address LIKE '%Road%' AND name LIKE 'C%' ORDER BY supplier_id;
--  Café Aroma
--  Cotton King
--  Candle Co

-- 5) NOT LIKE: names that do not contain "Co"
SELECT name FROM supplier WHERE name NOT LIKE '%Co%' ORDER BY supplier_id;
--  Café Aroma
--  Spice Hub
--  Book Nook
```

## Case sensitivity
Whether `LIKE` cares about upper/lower case **depends on the database**:
- **MySQL**: usually case-insensitive (depends on the collation); use `BINARY` or a case-sensitive `COLLATE` to force exact case.
- **SQL Server**: depends on the column's `COLLATE` setting.
- **PostgreSQL**: `LIKE` **is case-sensitive**. Use **`ILIKE`** for case-insensitive matching.

```sql
DROP TABLE IF EXISTS supplier CASCADE;
CREATE TABLE supplier (supplier_id int PRIMARY KEY, name text);
INSERT INTO supplier VALUES (1,'Café Aroma'),(2,'cotton king'),(3,'Spice Hub');

SELECT name FROM supplier WHERE name LIKE 'c%';    -- case-sensitive
--  cotton king

SELECT name FROM supplier WHERE name ILIKE 'c%' ORDER BY supplier_id;   -- ignores case
--  Café Aroma
--  cotton king
```

## Bracket wildcards: SQL Server vs PostgreSQL
```sql
-- no-run
-- SQL Server only: names starting with B or S / with a letter from A to C
SELECT name FROM supplier WHERE name LIKE '[BS]%';
SELECT name FROM supplier WHERE name LIKE '[A-C]%';
```
```sql
DROP TABLE IF EXISTS supplier CASCADE;
CREATE TABLE supplier (supplier_id int PRIMARY KEY, name text);
INSERT INTO supplier VALUES (1,'Café Aroma'),(2,'Book Nook'),(3,'Spice Hub'),(4,'Dosa Den');

-- PostgreSQL: use SIMILAR TO or a regular expression (~)
SELECT name FROM supplier WHERE name SIMILAR TO '[BS]%' ORDER BY supplier_id;
--  Book Nook
--  Spice Hub
SELECT name FROM supplier WHERE name ~ '^[A-C]' ORDER BY supplier_id;
--  Café Aroma
--  Book Nook
```

**In short:** `%` = many characters, `_` = one character; in PostgreSQL use `ILIKE` to ignore case.

---
← [Logical Operators](01-logical-operators.md) | [Section overview](README.md) · [Quick view](notes.md) | [IN Operator](03-in-operator.md) →
