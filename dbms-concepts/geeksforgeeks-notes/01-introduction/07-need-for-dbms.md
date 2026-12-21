# Need for DBMS
> Part of **Introduction to DBMS** (GeeksforGeeks DBMS tutorial, section 1). Notes are in my own words.

A DBMS stores and manages **large amounts of data** while keeping it **consistent, accurate and secure**, and lets **many users** read and change it.

Main benefits:
1. **Organizing and managing data** → indexes and fast search make data easy to find.
2. **Security and privacy** → logins, encryption, strict access rules.
3. **Better insights** → raw data turns into useful information for quicker decisions.
4. **Saves time and money** → less duplicate data, more efficient than old file systems.

## Traditional file systems
Before a DBMS, data was kept as **separate files**.
- Example: a small shop keeps `staff.xlsx`, `customers.xlsx` and `daily_sales.txt` as three separate files.
- Files can be text files, spreadsheets, or even paper records in a cabinet.
- Easy to create; **no special software or training** needed.
- Users open the files **directly** from the disk.

The problem: the same customer may be typed in two files with two different phone numbers, nobody controls who opens the salary file, and there is no easy way to "join" files.

## Advantages of DBMS over a file system
| # | Advantage | Meaning | My example |
|---|---|---|---|
| 1 | **Less redundancy** | Data is kept once, centrally | Customer Neha's details live in one `customers` table used by billing, delivery and support |
| 2 | **Integrity and consistency** | A change shows up everywhere it is used | Neha moves house; one UPDATE and all her orders show the new address |
| 3 | **Better security** | Role-based access | Only HR can see the `salary` column |
| 4 | **Relationships** | Related data is linked | `orders.customer_id` points to `customers.id` |
| 5 | **Data independence** | Change storage/schema without changing programs | Add an index on `customer_id`; app queries stay the same but get faster |
| 6 | **Query optimization** | A cost-based optimizer picks the cheapest plan | Uses the index on `customer_id` instead of scanning every order |

Point 2 and 4 in action, with one shared customer row:
```sql
DROP TABLE IF EXISTS orders CASCADE;
DROP TABLE IF EXISTS customers CASCADE;

CREATE TABLE customers (id INT PRIMARY KEY, name VARCHAR(20), city VARCHAR(20));
CREATE TABLE orders (order_id INT PRIMARY KEY, customer_id INT REFERENCES customers(id), item VARCHAR(20));

INSERT INTO customers VALUES (1, 'Neha', 'Pune');
INSERT INTO orders VALUES (101, 1, 'Laptop'), (102, 1, 'Mouse');

UPDATE customers SET city = 'Mumbai' WHERE id = 1;   -- change in ONE place

SELECT o.order_id, o.item, c.city
FROM orders o JOIN customers c ON c.id = o.customer_id
ORDER BY o.order_id;
-- result:
--  order_id | item   | city
--  101      | Laptop | Mumbai
--  102      | Mouse  | Mumbai
```

## Role of a DBMS
- Stores and retrieves data **efficiently**.
- Gives a **simple query language** (SQL).
- Keeps data **consistent** with many users at once, using **transactions**.
- Enforces **security** with built-in access control.

## Where plain file systems are still fine
A file system just stores raw files. It has no advanced queries and no relationships, so it suits **simple, low-concurrency** use.
1. **Personal computing** → your photos, documents, videos. Example: NTFS on Windows, ext4 on Linux.
2. **Embedded systems** → small devices that just log data. Example: a router or IoT sensor writing logs to flash memory, with no SQL engine.
3. **Content delivery** → serving static images/videos. Example: NFS sharing media files to a few web servers.

**One line to remember:** use a file system for "just files"; use a DBMS when data is shared, related, large or must be correct.

---
← [Applications of DBMS](06-applications-of-dbms.md) | [Section overview](README.md) · [Quick view](notes.md) | [DBMS Architecture (1-tier, 2-tier, 3-tier)](08-dbms-architecture.md) →
