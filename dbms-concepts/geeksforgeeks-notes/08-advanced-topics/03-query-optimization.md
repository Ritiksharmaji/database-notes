# Query Optimization (in Relational Algebra)
> Part of **Advanced DBMS Topics** (GeeksforGeeks DBMS tutorial, section 8). Notes are in my own words.

One SQL query can be run in **many different ways**. The **query optimizer** compares these ways (**execution plans**) and picks the **cheapest** one. Goal: use **fewer system resources** and return the **same correct result faster**.

**Why it matters:**
- Faster answers → the application feels quicker.
- More queries can be served in the same time.
- Less disk wear, less power and memory used.

## What an optimizer does
| Feature | Meaning |
|---|---|
| **Cost estimation** | Estimates each plan's cost (disk I/O, CPU) and takes the lowest |
| **Plan exploration** | Searches the possible plans; the number grows very fast with many joins |
| **Query rewriting** | Changes the query into an **equivalent** cheaper form (reorder joins, filter early) |
| **Statistics** | Uses row counts, value distribution, index info |
| **Index selection** | Decides which indexes help |
| **Caching** | Frequently run queries/plans may be cached |

Two families (my framing): **cost-based** optimization (estimate costs with statistics, choose the minimum) and **heuristic / rule-based** optimization (apply rules that are almost always good, like "do selections early"). The equivalence rules below are the heuristic part.

## Equivalence rules
Notation: σ = selection (WHERE), π = projection (columns), ⋈ = join, × = Cartesian product, θ = a condition, E = any expression, L = a list of columns.

### Selection rules
**Rule 1: Cascade of selections.** An AND condition can be split into two selections one after another. Put the **more selective** one inside, so the outer one sees fewer rows.
```
σ θ1 ∧ θ2 (E)  =  σ θ1 ( σ θ2 (E) )
```
**Rule 2: Selections are commutative.** Order does not change the result, so apply the one that keeps **fewer rows** first.
```
σ θ1 ( σ θ2 (E) )  =  σ θ2 ( σ θ1 (E) )
```
**Rule 7: Push selection through a join.**
- (a) If θ0 uses only columns of E1, filter E1 **before** the join:
```
σ θ0 (E1 ⋈θ E2)  =  (σ θ0 (E1)) ⋈θ E2
```
- (b) If θ1 uses only E1 and θ2 uses only E2, filter each side first:
```
σ θ1 ∧ θ2 (E1 ⋈θ E2)  =  (σ θ1 (E1)) ⋈θ (σ θ2 (E2))
```
**Rule 11: Selection over set operations.** Selection can go inside union, intersection and difference. Fewer rows → fewer comparisons.
```
σ θ (E1 − E2)  =  σ θ (E1) − σ θ (E2)        (same for ∪ and ∩)
σ θ (E1 − E2)  =  σ θ (E1) − E2              (also valid for − and ∩)
```

### Projection rules
**Rule 3: Cascade of projections.** Only the **outermost** projection matters (when L1 ⊆ L2 ⊆ … ⊆ Ln).
```
π L1 ( π L2 ( ... ( π Ln (E) ) ) )  =  π L1 (E)
```
**Rule 8: Push projection through a theta join.**
- (a) If L1 has only E1 columns, L2 only E2 columns, and the join condition uses only L1 ∪ L2:
```
π L1 ∪ L2 (E1 ⋈θ E2)  =  (π L1 (E1)) ⋈θ (π L2 (E2))
```
- (b) If the join needs extra columns L3 (from E1) and L4 (from E2), keep them during the inner projection:
```
π L1 ∪ L2 (E1 ⋈θ E2)  =  π L1 ∪ L2 ( (π L1 ∪ L3 (E1)) ⋈θ (π L2 ∪ L4 (E2)) )
```
**Rule 12: Projection over union.**
```
π L (E1 ∪ E2)  =  (π L (E1)) ∪ (π L (E2))
```

### Join rules
**Rule 4: Selection on a Cartesian product = theta join.** Never build the huge m × n product and filter later.
```
σ θ (E1 × E2)            =  E1 ⋈θ E2
σ θ1 (E1 ⋈θ2 E2)         =  E1 ⋈ θ1 ∧ θ2 E2
```
**Rule 5: Theta join is commutative.** Which side is "outer" and which is "inner" changes the cost (indexes, blocks), not the result.
```
E1 ⋈θ E2  =  E2 ⋈θ E1
```
**Rule 6: Joins are associative.**
```
Natural join:  (E1 ⋈ E2) ⋈ E3  =  E1 ⋈ (E2 ⋈ E3)      → join the pair with the smaller result first
Theta join:    (E1 ⋈θ1 E2) ⋈ θ2 ∧ θ3 E3  =  E1 ⋈ θ1 ∧ θ3 (E2 ⋈θ2 E3)
               (θ2 uses only E2 and E3 columns)
```

### Set operation rules
**Rule 9: Union and intersection are commutative.** `E1 ∪ E2 = E2 ∪ E1`, `E1 ∩ E2 = E2 ∩ E1`.
**Rule 10: Union and intersection are associative.** `(E1 ∪ E2) ∪ E3 = E1 ∪ (E2 ∪ E3)`, same for ∩.

## Minimality
A set of equivalence rules is **minimal** if **no rule can be derived** from the other rules. (The source also says a query is "optimal when it is minimal"; treat that as a loose statement: a minimal rule set is smaller to search, but it does not guarantee the cheapest plan.)

## Worked examples (my own schema)
```
teacher(id, name, dept, salary)
timetable(teacher_id, course_id, sem, year)
course(course_id, title, dept, credits)
```
**Query 1: names of Physics teachers and the titles of courses they teach.**
```
Before:  π name, title ( σ dept='Physics' ( teacher ⋈ ( timetable ⋈ π course_id, title (course) ) ) )

After (Rule 7a, push σ down to teacher):
         π name, title ( ( σ dept='Physics' (teacher) ) ⋈ ( timetable ⋈ π course_id, title (course) ) )
```
Only Physics teachers enter the join, so the join input is much smaller.

**Query 2: Maths teachers who taught in 2024, with course titles.**
```
Before:  π name, title ( σ dept='Maths' ∧ year=2024 ( teacher ⋈ ( timetable ⋈ π course_id, title (course) ) ) )

Step 1 (Rule 6, regroup the joins):
         π name, title ( σ dept='Maths' ∧ year=2024 ( ( teacher ⋈ timetable ) ⋈ π course_id, title (course) ) )
Step 2 (Rule 7a, push the whole σ onto teacher ⋈ timetable — it only uses their columns):
         π name, title ( ( σ dept='Maths' ∧ year=2024 ( teacher ⋈ timetable ) ) ⋈ π course_id, title (course) )
Step 3 (Rule 7b, split: dept belongs to teacher, year to timetable):
         π name, title ( ( σ dept='Maths' (teacher) ⋈ σ year=2024 (timetable) ) ⋈ π course_id, title (course) )
```

Expression trees for Query 2 (my addition — trees are read bottom-up):
```
        BEFORE                                  AFTER
     π name,title                            π name,title
          |                                       |
   σ dept=Maths ∧ year=2024                       ⋈
          |                                   /       \
          ⋈                                  ⋈      π course_id,title
      /       \                           /     \           |
  teacher      ⋈                  σ dept=Maths σ year=2024 course
             /    \                    |           |
      timetable  π course_id,title  teacher    timetable
                      |
                    course
```
**Heuristic summary:** do **selections first**, then **projections**, turn **× + σ into joins**, and join the **smallest results first**.

## Seeing it in PostgreSQL (my addition)
We write the filters **after** the join, but the optimizer **pushes them below the join** (Rule 7b). `COSTS OFF` hides the numbers so only the **plan shape** shows.
```sql
DROP TABLE IF EXISTS teacher, timetable CASCADE;
CREATE TABLE teacher   (id INT PRIMARY KEY, name TEXT, dept TEXT);
CREATE TABLE timetable (teacher_id INT REFERENCES teacher(id), course TEXT, year INT);

INSERT INTO teacher
SELECT g, 'Teacher ' || g, CASE WHEN g % 10 = 0 THEN 'Physics' ELSE 'Maths' END
FROM generate_series(1, 1000) AS g;
INSERT INTO timetable
SELECT (g % 1000) + 1, 'C' || g, 2020 + (g % 5)
FROM generate_series(1, 5000) AS g;
ANALYZE teacher;
ANALYZE timetable;

-- We write both filters AFTER the join (in WHERE) ...
EXPLAIN (COSTS OFF)
SELECT t.name, tt.course
FROM teacher t
JOIN timetable tt ON tt.teacher_id = t.id
WHERE t.dept = 'Physics' AND tt.year = 2023;

-- result (plan shape):
--  Hash Join
--    Hash Cond: (tt.teacher_id = t.id)
--    ->  Seq Scan on timetable tt
--          Filter: (year = 2023)
--    ->  Hash
--          ->  Seq Scan on teacher t
--                Filter: (dept = 'Physics'::text)
```
How to read it: each `Filter:` line sits **under** its own table scan, **below** the Hash Join. So each table is filtered first and only the surviving rows are joined. That is exactly σ pushed down through ⋈. The exact join method (hash, merge, nested loop) can change with data size; the pushed-down filters do not.

**One line to remember:** the optimizer rewrites a query into an equivalent, cheaper form — filter early, project early, join small results first.

---
← [Distributed Database System](02-distributed-database-system.md) | [Section overview](README.md) · [Quick view](notes.md) | [RDBMS vs HBase](04-rdbms-vs-hbase.md) →
