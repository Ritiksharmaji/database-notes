# Data Mining Process
> Part of **Data Warehouse and Data Mining** (GeeksforGeeks DBMS tutorial, section 9). Notes are in my own words.

**Data mining** uses **statistics, machine learning and AI** to find **hidden patterns, relationships and trends** in large data sets, and turns raw data into **insight for prediction and decisions**.

## Data mining and business intelligence (pyramid)
Value grows as data moves **up** the pyramid.
```
                     /\
                    /  \     Decision making          ← executives, managers
                   /----\
                  /      \   Data mining (patterns)   ← analysts
                 /--------\
                /          \  Data exploration         ← analysts (stats, queries, OLAP)
               /------------\
              /              \ Data preprocessing      ← data engineers
             /----------------\
            /  Data sources    \  (DBs, files, logs)   ← DBAs, data professionals
           /--------------------\
```

## Data mining is a mix of many fields
```
   Statistics      Machine learning      Database systems
          \               |                   /
           \              |                  /
            +------  DATA MINING  ----------+
           /              |                  \
          /               |                   \
 Visualization   Pattern recognition   High-performance / distributed computing
```
(Field names are the usual textbook list — the page shows this only as a picture.)

## Steps of the data mining process
1. **Define the problem**
   - Pick the key variables and make first **hypotheses** about how they relate.
   - **Domain experts and data-mining experts work together** from start to end.
2. **Collect the data**
   - Collect it in a **consistent** way.
   - **Training and test data should come from the same distribution**, otherwise the model won't generalize.
3. **Preprocess the data**
   - Data usually comes from databases, data warehouses and data marts.
   - **Outliers**: either (a) **detect and remove** them here, or (b) use **robust** modeling methods that are not hurt by them.
   - **Scaling**: bring features to a common range so each contributes fairly.
   - **Encoding**: turn categories into numbers (e.g. city → 0/1 columns).
   - **Feature selection**: keep only useful columns.
4. **Build and estimate the model**
   - Try **several** techniques, compare their results, choose the best.
5. **Interpret the model and draw conclusions**
   - The final model must be **understandable** and useful for decisions.

```
 Define problem → Collect data → Preprocess → Build models → Interpret → Decide
        ↑                                                          |
        └────────────── refine (the process is iterative) ─────────┘
```

Preprocessing in SQL (my addition): flag an outlier and min-max scale a column to 0..1.
```sql
DROP TABLE IF EXISTS student_score CASCADE;
CREATE TABLE student_score (name TEXT, study_hours INT, marks INT);
INSERT INTO student_score VALUES
  ('Asha', 2, 40), ('Ravi', 5, 65), ('Neha', 8, 90), ('Karan', 4, 55), ('Meera', 40, 60);

-- 1. Outlier check: flag values more than 1.5 standard deviations from the mean
SELECT name, study_hours,
       ABS(study_hours - AVG(study_hours) OVER ()) > 1.5 * STDDEV_POP(study_hours) OVER () AS is_outlier
FROM student_score ORDER BY name;
-- result:
--  name  | study_hours | is_outlier
--  Asha  |           2 | f
--  Karan |           4 | f
--  Meera |          40 | t      ← 40 hours is far from the others
--  Neha  |           8 | f
--  Ravi  |           5 | f

-- 2. Min-max scaling of marks to the range 0..1
SELECT name, marks,
       ROUND((marks - MIN(marks) OVER ())::numeric
             / (MAX(marks) OVER () - MIN(marks) OVER ()), 2) AS marks_scaled
FROM student_score ORDER BY name;
-- result:
--  name  | marks | marks_scaled
--  Asha  |    40 |         0.00
--  Karan |    55 |         0.30
--  Meera |    60 |         0.40
--  Neha  |    90 |         1.00
--  Ravi  |    65 |         0.50
```

## Major issues in data mining
- Supporting **different kinds of knowledge** for different users.
- Using **background (domain) knowledge** to guide mining.
- **Interactive** exploration and flexible querying.
- **Data cleaning**: noisy, missing and inconsistent records.
- **Pattern evaluation**: keep only patterns that are **interesting and useful**.
- **Efficiency and scalability** on big data.
- **Parallel, distributed and incremental** mining (update results when new data arrives).
- **Presenting results**: visualizations and summaries people understand.

## Other names for data mining
**Knowledge Discovery in Databases (KDD)**, knowledge extraction, data/pattern analysis, **data archaeology**, information harvesting.

**One line to remember:** define → collect → clean → model → interpret; mining is only as good as the cleaned data you give it.

---
← [Data Warehouse Design Approaches](02-data-warehouse-design-approaches.md) | [Section overview](README.md) · [Quick view](notes.md) | [Dimensional Data Modeling](04-dimensional-data-modeling.md) →
