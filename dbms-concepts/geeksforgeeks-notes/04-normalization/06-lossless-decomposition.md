# Lossless Decomposition
> Part of **Normalization** (GeeksforGeeks DBMS tutorial, section 4). Notes are in my own words.


A decomposition of R is **lossless** (lossless-join) when joining the pieces gives back **exactly** R:
- **no rows missing**, and
- **no extra (spurious) rows**.

If extra rows appear, the decomposition is **lossy** - we "lose" information because we can no longer tell real rows from fake ones.

```
         R                    R1 = πX(R)      R2 = πY(R)
  +-------------+   split   +---------+     +---------+
  |  original   |  ------>  |  part1  |     |  part2  |
  +-------------+           +---------+     +---------+
        ^                          \           /
        |       lossless:           \  JOIN   /
        +------- R1 ⋈ R2 = R  --------+------+
```

## Conditions (binary split of R into R1 and R2)
1. **Attribute coverage:** attributes(R1) ∪ attributes(R2) = attributes(R).
2. **Common attribute:** attributes(R1) ∩ attributes(R2) ≠ ∅.
3. **Key condition:** the common attributes are a **superkey of R1 or of R2**, i.e.
   `(R1 ∩ R2) -> R1` **or** `(R1 ∩ R2) -> R2` (check with the closure of R1 ∩ R2).

Caution: just "moving to 1NF/2NF/3NF/BCNF" does not automatically make a split lossless. You must **check** it (or use the standard 3NF / BCNF decomposition algorithms, which are designed to be lossless).

## How to check - worked example 1 (lossless)
R(A, B, C, D), F = {A -> B, B -> C, C -> D}. Split into R1(A, B, C), R2(C, D).
1. R1 ∪ R2 = ABCD = R. ✓
2. R1 ∩ R2 = {C} ≠ ∅. ✓
3. C+ = {C, D} ⊇ R2. ✓ So C is a key of R2.

-> **Lossless.**

## Worked example 2 (lossy)
R(A, B, C), F = {A -> B}. Split into R1(A, B), R2(B, C).
1. Union = ABC ✓. 2. Intersection = {B} ✓.
3. B+ = {B}. It covers neither R1 (needs A) nor R2 (needs C). ✗

-> **Lossy.** Data example below.

## Employee example (lossless)
EMPLOYEE(emp_id, ename, salary, dept_id, dname), FDs: emp_id -> ename, salary, dept_id; dept_id -> dname.
- R1 = EMP_DESC(emp_id, ename, salary, dept_id)
- R2 = DEPT_DESC(dept_id, dname)
- Common attribute: `dept_id`. dept_id+ = {dept_id, dname} = R2 -> it is a key of R2 -> **lossless**.

```sql
DROP TABLE IF EXISTS employee_full, emp_desc, dept_desc, order_ship, order_city, city_courier CASCADE;

-- Lossless split (common attribute dept_id is a key of dept_desc)
CREATE TABLE employee_full (emp_id INT PRIMARY KEY, ename TEXT, salary INT, dept_id INT, dname TEXT);
INSERT INTO employee_full VALUES
 (1,'Asha',50000,10,'Sales'),
 (2,'Ravi',42000,10,'Sales'),
 (3,'Neha',61000,20,'HR');

CREATE TABLE emp_desc  AS SELECT emp_id, ename, salary, dept_id FROM employee_full;
CREATE TABLE dept_desc AS SELECT DISTINCT dept_id, dname FROM employee_full;

SELECT 'employee' AS test,
       (SELECT COUNT(*) FROM (TABLE employee_full EXCEPT
          SELECT e.emp_id, e.ename, e.salary, e.dept_id, d.dname
          FROM emp_desc e JOIN dept_desc d USING (dept_id)) x) AS missing_rows,
       (SELECT COUNT(*) FROM (
          SELECT e.emp_id, e.ename, e.salary, e.dept_id, d.dname
          FROM emp_desc e JOIN dept_desc d USING (dept_id)
          EXCEPT TABLE employee_full) y) AS extra_rows;
-- result:
--    test   | missing_rows | extra_rows
-- ----------+--------------+------------
--  employee |            0 |          0

-- Lossy split: ORDER_SHIP(order_id, city, courier) with only order_id -> city.
-- Split on city, which is a key of neither part.
CREATE TABLE order_ship (order_id INT, city TEXT, courier TEXT);
INSERT INTO order_ship VALUES
 (101,'Pune','BlueDart'),
 (102,'Pune','DTDC');

CREATE TABLE order_city   AS SELECT DISTINCT order_id, city FROM order_ship;
CREATE TABLE city_courier AS SELECT DISTINCT city, courier FROM order_ship;

SELECT oc.order_id, oc.city, cc.courier
FROM order_city oc JOIN city_courier cc USING (city)
ORDER BY 1, 3;
-- result: 4 rows instead of 2
--  order_id | city | courier
-- ----------+------+----------
--       101 | Pune | BlueDart
--       101 | Pune | DTDC      <- spurious
--       102 | Pune | BlueDart  <- spurious
--       102 | Pune | DTDC
```

## Armstrong's axioms and lossless join
Armstrong's axioms don't prove losslessness by themselves. They are the rules used to compute **closures**, and the closure of (R1 ∩ R2) is what tells us if the split is lossless.

| Axiom | Rule |
|---|---|
| **Reflexivity** | If Y ⊆ X then X -> Y |
| **Augmentation** | If X -> Y then XZ -> YZ |
| **Transitivity** | If X -> Y and Y -> Z then X -> Z |

## Splitting into 3 or more tables (my addition)
The binary test works step by step: if R is split losslessly into R1 and R2, and R2 is then split losslessly into R3 and R4, then {R1, R3, R4} is lossless. For a split given all at once, use the **chase (tableau) test**:

1. Make a table with one row per Ri and one column per attribute of R.
2. In row i, write `a` (distinguished) in the columns of Ri, and `b_i` in the others.
3. For each FD X -> Y: if two rows agree on all X columns, make them agree on Y (prefer `a`).
4. Repeat until nothing changes. If some row becomes **all `a`**, the split is **lossless**.

Example: R(A, B, C, D), F = {A -> B, B -> C, C -> D}, split into (A, B), (B, C), (C, D).

```
start:              A    B    C    D
  R1 (A,B)          a    a    b1   b1
  R2 (B,C)          b2   a    a    b2
  R3 (C,D)          b3   b3   a    a

B -> C: rows R1, R2 agree on B (a)  -> R1.C becomes a
  R1                a    a    a    b1
C -> D: rows R1, R2, R3 agree on C (a) -> D becomes a for all
  R1                a    a    a    a     <- all a  => LOSSLESS
```

## Algorithms that give lossless results
- **BCNF decomposition** - always lossless (may lose dependencies).
- **3NF synthesis** - always lossless **and** dependency preserving.

## Advantages of lossless decomposition
- **Less redundancy** - repeated data removed, storage saved.
- **Easier maintenance** - small tables are simpler to update.
- **Better integrity** - only related attributes stay together.
- **Flexibility** - one relation can change without touching the others.

(The page lists no disadvantages. My addition: more tables means more joins at read time.)

**One line to remember:** Lossless = join the pieces and you get exactly the original - the common columns must be a key of at least one piece.

---

---
← [Dependency Preserving Decomposition](05-dependency-preserving-decomposition.md) | [Section overview](README.md) · [Quick view](notes.md) | [How to Find the Highest Normal Form of a Relation](07-how-to-find-the-highest-normal-form-of-a-relation.md) →
