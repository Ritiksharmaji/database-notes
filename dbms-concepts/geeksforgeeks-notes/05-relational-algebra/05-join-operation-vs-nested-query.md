# Join Operation vs Nested Query
> Part of **Relational Algebra and Calculus** (GeeksforGeeks DBMS tutorial, section 5). Notes are in my own words.

Normalization splits data across many tables. To get useful answers, we must bring the data back together. SQL gives two tools: **joins** and **nested queries (subqueries)**. Both can combine and filter data, but they differ in **speed, readability and best use**.

## Why each is used
**Joins**
- Combine rows of several tables on a shared key column.
- Return **one result set** with columns from all the tables.
- Work best when the relationships are clear and the join columns are **indexed**.

**Nested queries (subqueries)**
- A query **inside** another query.
- Logically, the **inner query runs first** and the outer query uses its result.
- Good for filtering on **computed values** (like an average) or conditions that are awkward as a join.

## Performance comparison
| Point | Joins | Subqueries |
|---|---|---|
| Local (single-server) DB | About the same speed | About the same speed |
| Distributed DB | Can be slow if whole tables must be shipped between nodes | Often better: each node sends back only what is needed |
| MySQL (older versions) | Uses indexes well; fast on big data | A correlated inner query may run once **per outer row** → slow |
| Optimizer support | Very well optimized in almost every RDBMS | Many optimizers **rewrite subqueries into joins** internally |
| Predictability | More predictable speed | Speed depends more on the query and the engine |

## Readability and design
- **Joins**: fast on large data, natural for indexed relational data, but hard to read when many tables are chained.
- **Subqueries**: easier to read and maintain. They allow **bottom-up design**: write the inner query (a small data set) first, then refine it with the outer query.

## Example
Tables (my own):
```
person                  address
id | name               id | city
 1 | Asha                1 | Pune
 2 | Ravi                2 | Delhi
 3 | Neha                4 | Goa
```

```sql
DROP TABLE IF EXISTS person CASCADE;
DROP TABLE IF EXISTS address CASCADE;
CREATE TABLE person  (id int PRIMARY KEY, name text);
CREATE TABLE address (id int PRIMARY KEY, city text);
INSERT INTO person  VALUES (1,'Asha'), (2,'Ravi'), (3,'Neha');
INSERT INTO address VALUES (1,'Pune'), (2,'Delhi'), (4,'Goa');

-- JOIN: name + city of people who have an address
SELECT p.name, a.city
FROM person p JOIN address a ON p.id = a.id
ORDER BY p.id;
-- result:
--  name | city
--  Asha | Pune
--  Ravi | Delhi
-- Neha (id 3) has no address and id 4 has no person, so both are left out.

-- NESTED QUERY: names of people who have an address
SELECT name FROM person
WHERE id IN (SELECT id FROM address)
ORDER BY id;
-- result: Asha, Ravi
-- Step 1: inner query gives ids {1, 2, 4}
-- Step 2: outer query keeps persons whose id is in that set → Asha, Ravi
```
Note: the join can show columns from **both** tables (city). The subquery version can only show columns of the **outer** table.

(my addition) In Postgres, `WHERE id IN (subquery)` is planned as a **semi-join**, so it is usually as fast as the join. Run `EXPLAIN` to see "Hash Semi Join" or similar.

## When to use which
| Use a **join** when | Use a **subquery** when |
|---|---|
| You combine several tables by their relationships | You filter on a calculated value or on another query's result |
| You need columns from more than one table | Nesting makes the logic easier to read |
| Performance on large data matters | You only need a small subset from remote/distributed nodes |
| The DBMS has good join algorithms | The condition is like "greater than the average" |

**Rule of thumb:** joins are usually faster on big data; subqueries are more flexible for complex conditions and small data.

---
← [Inner Join vs Outer Join](04-inner-join-vs-outer-join.md) | [Section overview](README.md) · [Quick view](notes.md) | [Relational Calculus and Tuple Relational Calculus (TRC)](06-relational-calculus-and-tuple-relational-calculus.md) →
