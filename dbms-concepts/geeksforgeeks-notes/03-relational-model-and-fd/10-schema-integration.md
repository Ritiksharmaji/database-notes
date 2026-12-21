# Schema Integration
> Part of **Relational Model and Functional Dependencies** (GeeksforGeeks DBMS tutorial, section 3). Notes are in my own words.

**Schema integration** = combining two or more schemas into **one unified (global) schema**, so users can access all the data in a **consistent** way.
- Most useful for **large databases**, systems used by **many applications**, and **data warehouses**.
- Usually each part is designed separately, then they are merged.
- Goal: simpler management, data sharing, consistency.

## Steps
1. **Find correspondences and conflicts** – which constructs mean the same real-world thing, and where the schemas disagree.
2. **Modify views to conform** – change some schemas so they line up and the conflicts are resolved.
3. **Merge and restructure**
   - merge into a **global conceptual schema**,
   - define **mappings** from each source schema to the global one,
   - expect a lot of **human judgment** for conflicts,
   - restructuring is optional – to remove redundancy or simplify.
4. **Practical checklist**
   1. Identify the source schemas.
   2. Analyse them for common attributes and structures.
   3. Define a target schema that meets the application needs.
   4. Map source attributes to the target.
   5. Merge into one schema.
   6. Resolve naming, type, domain and constraint conflicts.
   7. Test – does it meet requirements and return correct query results?

## Types of conflicts
| Conflict | Meaning | Example (my own) |
|---|---|---|
| **Naming – synonyms** | different names, same concept | `CUSTOMER` in sales schema, `BUYER` in billing schema |
| **Naming – homonyms** | same name, different concepts | `COURSE` = a subject in the college schema, a meal course in the canteen schema |
| **Type** | same concept modelled differently | `HOSTEL` is an entity in one schema, just an attribute `hostel_name` of Student in another |
| **Domain** | different data types or units | phone stored as BIGINT in one, VARCHAR in other; height in cm vs inches |
| **Constraint** | different keys / rules | one schema keys students by roll_no, another by email |

```sql
-- (my addition) resolving a synonym + domain conflict while merging two sources
DROP TABLE IF EXISTS sales_customer CASCADE;
DROP TABLE IF EXISTS billing_buyer CASCADE;
DROP TABLE IF EXISTS customer_global CASCADE;
CREATE TABLE sales_customer (cust_id INT PRIMARY KEY, name VARCHAR(30), height_cm INT);
CREATE TABLE billing_buyer  (buyer_code VARCHAR(10) PRIMARY KEY, full_name VARCHAR(30), height_in NUMERIC(5,1));
INSERT INTO sales_customer VALUES (1, 'Asha', 160);
INSERT INTO billing_buyer  VALUES ('B7', 'Ravi', 70.0);

-- global schema: one name, one unit (cm), source-tagged key
CREATE TABLE customer_global (src VARCHAR(10), src_key VARCHAR(10), name VARCHAR(30), height_cm INT,
                              PRIMARY KEY (src, src_key));
INSERT INTO customer_global
  SELECT 'sales', cust_id::text, name, height_cm FROM sales_customer
  UNION ALL
  SELECT 'billing', buyer_code, full_name, ROUND(height_in * 2.54)::int FROM billing_buyer;
SELECT * FROM customer_global ORDER BY name;
-- src     | src_key | name | height_cm
-- sales   | 1       | Asha |       160
-- billing | B7      | Ravi |       178
```

## Advantages
- **Unified view** of data from many sources.
- **Less redundancy** – better storage use and consistency.
- **Higher productivity** – simpler management, faster development and access.
- **Better analysis** – combined data gives better reports and patterns.

## Disadvantages
- **Complex** – slow work, needs deep knowledge of every source.
- **Inconsistencies** – a poor merge gives wrong data and query errors.
- **Performance** – an unoptimized global schema can slow queries.
- **Security** – controlling access across many sources is harder.

**In short:** find conflicts → make schemas conform → merge + map → test.

---
← [Strategies for Schema Design](09-strategies-for-schema-design.md) | [Section overview](README.md) · [Quick view](notes.md)
