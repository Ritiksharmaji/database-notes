# Kinds of built-in functions (quick start)
> Part of **Built-in Functions** (GeeksforGeeks PostgreSQL tutorial, section 12). Notes are in my own words.

PostgreSQL ships with hundreds of ready-made functions. In this section they fall into four groups:

| Group | Works on | Returns | Examples here |
|---|---|---|---|
| **Aggregate** | **many rows** (a group) | **one value per group** | `AVG`, `COUNT`, `MAX`, `MIN`, `SUM`, `string_agg`, `array_agg` |
| **Window** | many rows, but **keeps every row** | one value **per row** | `ROW_NUMBER` |
| **Date/time** | dates, times, timestamps | date/number/interval | `CURRENT_DATE`, `EXTRACT`, `date_trunc`, `age` |
| **String** | text | text | `CONCAT`, `FORMAT`, `UPPER`, `LOWER`, `REPLACE` |

How an aggregate fits into a query (order Postgres follows):
```
FROM / JOIN  ->  WHERE (filter rows)  ->  GROUP BY (make groups)
             ->  aggregate per group  ->  HAVING (filter groups)  ->  SELECT  ->  ORDER BY
```
So: **`WHERE` cannot use an aggregate** (groups don't exist yet); **`HAVING` can**.

## Finding functions from psql (my addition)
```bash
psql -d mydb -c '\df upper'          # show the function signature(s): name, result type, argument types
psql -d mydb -c '\df *trunc*'        # pattern search: date_trunc, trunc, ...
psql -d mydb -c '\dfa avg'           # \dfa = aggregate functions only (one row per input type)
```
`\df` shows **result data type** and **argument data types**, e.g. `upper | text | text`.

---
[Section overview](README.md) · [Quick view](notes.md) | [AVG()](02-avg.md) →
