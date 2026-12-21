# Data Abstraction and Data Independence
> Part of **Miscellaneous DBMS Topics** (GeeksforGeeks DBMS tutorial, section 10). Notes are in my own words.

A DBMS holds huge amounts of data, so it must **hide the messy details**. **Data abstraction** = show each user **only what they need**. Abstraction is what makes **data independence** possible: a change at one level does not break the levels above it.

## Data abstraction
Goals: **simplify** database management and **achieve data independence**. Users work with data without knowing how it is stored inside, which cuts complexity.

There are **three levels** (this is the three-schema architecture):

```
          View level (external)     Asha's view   HR's view   Student portal view
                 ^                       \           |           /
                 | logical data independence
                 |                        \          |          /
       Logical level (conceptual)   tables, columns, keys, relationships
                 ^
                 | physical data independence
                 |
      Physical level (internal)     files, blocks, B+ trees, hashing, disk paths
```

### 1. Physical (internal) level
- **Lowest** level: **how** data is actually stored.
- Decides **file organization** (hashing, B+ tree, ...) and **access methods** (sequential or random).
- Handles **block size, memory allocation, storage paths**.
- Hidden from end users.
- Example: a clerk looking up employee records never needs to know how many disk blocks the `employees` table uses.

### 2. Logical (conceptual) level
- Describes **what** data is stored and **how it is related**.
- Shows the whole database as **tables, attributes, relationships**.
- Gives **physical data independence**: changes below do not affect it.
- **DBAs** mostly work here (defining schema and relationships).
- Example: `employees(emp_id, emp_name, dept, manager_id)`.

### 3. View (external) level
- **Highest** level, where users interact.
- **Different views** of the same data for different users → **security + simplicity**.
- Users reach it through a GUI or command line without seeing the complexity.
- Example: the reception desk sees only `emp_name` and `dept`, never salary.

## Data independence
**Data independence** = you can **change the schema at one level without changing the level above it**. It separates the data from the programs that use it → more flexibility, less maintenance.

Example with a customer database:
- Physical: data in files, memory blocks.
- Logical: `customers(customer_id, name, phone)`.
- View: a support agent sees only `name, phone`.
- If we change the storage method **or add an `email` column**, the agent's view keeps working.

### 1. Physical data independence
- Changing **physical storage** does **not** affect the **logical schema**.
- Examples: adding or changing an **index**, switching from **sequential to hashed** file organization, moving to a **new storage device**, changing **access paths**.
- Benefit: tune performance below without touching anything above.

### 2. Logical data independence
- Changing the **logical schema** does **not** affect **user views or application programs**.
- Examples: **adding/removing attributes**, **changing relationships** between entities.
- Benefit: the database can grow without breaking existing apps.
- It is **harder to achieve** than physical independence, because apps depend directly on the logical structure (my addition).

Both kinds shown in PostgreSQL: the view (external level) is unaffected by a new index (physical change) and a new column (logical change).
```sql
DROP VIEW IF EXISTS support_view CASCADE;
DROP TABLE IF EXISTS customers CASCADE;

CREATE TABLE customers (customer_id INT PRIMARY KEY, name VARCHAR(20), phone VARCHAR(15));
INSERT INTO customers VALUES (1, 'Neha', '98000-11111'), (2, 'Karan', '98000-22222');

-- external level: what the support team sees
CREATE VIEW support_view AS SELECT name, phone FROM customers;

-- physical change: new index (storage / access path)
CREATE INDEX idx_customers_name ON customers(name);

-- logical change: new column in the conceptual schema
ALTER TABLE customers ADD COLUMN email VARCHAR(40);
UPDATE customers SET email = 'neha@example.com' WHERE customer_id = 1;

-- the old view and the old query still work, unchanged
SELECT * FROM support_view ORDER BY name;
-- result:
--  name  | phone
--  Karan | 98000-22222
--  Neha  | 98000-11111
```

| Point | Physical data independence | Logical data independence |
|---|---|---|
| Change made at | Internal (physical) level | Conceptual (logical) level |
| Protects | Logical schema | Views and application programs |
| Typical change | New index, file organization, device | Add/remove column, change relationship |
| Difficulty | Easier | Harder |

**One line to remember:** abstraction hides details in 3 levels; independence means changing a lower level does not break the upper one.

---
← [Categories of End Users](02-categories-of-end-users.md) | [Section overview](README.md) · [Quick view](notes.md) | [Database Objects](04-database-objects.md) →
