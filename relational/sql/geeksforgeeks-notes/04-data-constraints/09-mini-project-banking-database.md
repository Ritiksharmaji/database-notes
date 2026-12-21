# Mini project: Banking Database
> Part of **Data Constraints** (GeeksforGeeks SQL tutorial, section 4). Notes are in my own words.

My own small bank schema that uses **every constraint** from this section, then tries bad data and runs some analysis.

```
 customer (1) ----< account (1) ----< txn
 customer_id PK     account_no PK        txn_id PK
 email  UNIQUE      customer_id FK       account_no FK
 pan_no UNIQUE      acc_type CHECK       txn_type CHECK
                    balance CHECK >= 0   amount CHECK > 0
                    opened_on DEFAULT    txn_time DEFAULT
```

All queries below run in **one block** so the data is shared.
```sql
DROP TABLE IF EXISTS txn, account, customer CASCADE;

CREATE TABLE customer (
    customer_id INT PRIMARY KEY,                          -- primary key
    full_name   VARCHAR(50) NOT NULL,                     -- not null
    email       VARCHAR(100) NOT NULL UNIQUE,             -- alternate key
    pan_no      CHAR(10) UNIQUE,                          -- alternate key
    phone       VARCHAR(15),
    city        VARCHAR(30) DEFAULT 'Pune'                -- default
);

CREATE TABLE account (
    account_no  INT PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customer (customer_id),  -- foreign key
    acc_type    VARCHAR(10) NOT NULL CHECK (acc_type IN ('SAVINGS', 'CURRENT')),
    balance     NUMERIC(12,2) NOT NULL DEFAULT 0 CHECK (balance >= 0),
    opened_on   DATE NOT NULL DEFAULT DATE '2026-01-01',
    UNIQUE (customer_id, acc_type)          -- one account of each type per customer
);

CREATE TABLE txn (
    txn_id     INT PRIMARY KEY,
    account_no INT NOT NULL REFERENCES account (account_no),
    txn_type   VARCHAR(10) NOT NULL CHECK (txn_type IN ('DEPOSIT', 'WITHDRAW')),
    amount     NUMERIC(12,2) NOT NULL CHECK (amount > 0),
    txn_date   DATE NOT NULL
);

INSERT INTO customer VALUES
    (1, 'Asha Rao',    'asha@mail.com',  'AAAPR1111A', '9000000001', 'Pune'),
    (2, 'Ravi Kumar',  'ravi@mail.com',  'BBBPK2222B', '9000000002', 'Delhi'),
    (3, 'Neha Gupta',  'neha@mail.com',  NULL,         '9000000003', 'Delhi');
INSERT INTO customer (customer_id, full_name, email) VALUES
    (4, 'Karan Mehta', 'karan@mail.com');                 -- city takes DEFAULT

INSERT INTO account VALUES
    (1001, 1, 'SAVINGS', 52000, '2026-01-10'),
    (1002, 1, 'CURRENT', 150000, '2026-02-01'),
    (1003, 2, 'SAVINGS', 8000,  '2026-03-15'),
    (1004, 3, 'SAVINGS', 23000, '2026-03-20');
INSERT INTO account (account_no, customer_id, acc_type) VALUES (1005, 4, 'SAVINGS');

INSERT INTO txn VALUES
    (1, 1001, 'DEPOSIT',  10000, '2026-04-01'),
    (2, 1001, 'WITHDRAW',  2000, '2026-04-03'),
    (3, 1002, 'DEPOSIT',  50000, '2026-04-05'),
    (4, 1003, 'WITHDRAW',  1500, '2026-04-06'),
    (5, 1003, 'DEPOSIT',   3000, '2026-04-10'),
    (6, 1004, 'DEPOSIT',   7000, '2026-04-12'),
    (7, 1002, 'WITHDRAW', 20000, '2026-04-15');

-- Q1. Try every kind of bad data; each one is caught and reported
DO $$
BEGIN
    BEGIN INSERT INTO customer VALUES (5, 'Copy', 'asha@mail.com', NULL, NULL, 'Goa');
    EXCEPTION WHEN unique_violation THEN RAISE NOTICE 'Q1a %', SQLERRM; END;

    BEGIN INSERT INTO account VALUES (1006, 99, 'SAVINGS', 100, '2026-05-01');
    EXCEPTION WHEN foreign_key_violation THEN RAISE NOTICE 'Q1b %', SQLERRM; END;

    BEGIN INSERT INTO account VALUES (1007, 2, 'SAVINGS', 100, '2026-05-01');
    EXCEPTION WHEN unique_violation THEN RAISE NOTICE 'Q1c %', SQLERRM; END;

    BEGIN UPDATE account SET balance = balance - 9000 WHERE account_no = 1003;
    EXCEPTION WHEN check_violation THEN RAISE NOTICE 'Q1d %', SQLERRM; END;

    BEGIN INSERT INTO txn VALUES (8, 1001, 'LOAN', 500, '2026-05-02');
    EXCEPTION WHEN check_violation THEN RAISE NOTICE 'Q1e %', SQLERRM; END;

    BEGIN DELETE FROM customer WHERE customer_id = 1;
    EXCEPTION WHEN foreign_key_violation THEN RAISE NOTICE 'Q1f %', SQLERRM; END;
END $$;
-- NOTICE:  Q1a duplicate key value violates unique constraint "customer_email_key"
-- NOTICE:  Q1b insert or update on table "account" violates foreign key constraint "account_customer_id_fkey"
-- NOTICE:  Q1c duplicate key value violates unique constraint "account_customer_id_acc_type_key"
-- NOTICE:  Q1d new row for relation "account" violates check constraint "account_balance_check"
-- NOTICE:  Q1e new row for relation "txn" violates check constraint "txn_txn_type_check"
-- NOTICE:  Q1f update or delete on table "customer" violates foreign key constraint "account_customer_id_fkey" on table "account"

-- Q2. Rows filled by DEFAULT values
SELECT c.full_name, c.city, a.balance, a.opened_on
FROM customer c JOIN account a USING (customer_id)
WHERE c.customer_id = 4;
--   full_name  | city | balance | opened_on
-- -------------+------+---------+------------
--  Karan Mehta | Pune |    0.00 | 2026-01-01

-- Q3. Total money held by each customer
SELECT c.full_name, SUM(a.balance) AS total_balance
FROM customer c JOIN account a USING (customer_id)
GROUP BY c.full_name
ORDER BY total_balance DESC;
--   full_name  | total_balance
-- -------------+---------------
--  Asha Rao    |     202000.00
--  Neha Gupta  |      23000.00
--  Ravi Kumar  |       8000.00
--  Karan Mehta |          0.00

-- Q4. Number of accounts and total balance per account type
SELECT acc_type, COUNT(*) AS accounts, SUM(balance) AS total
FROM account GROUP BY acc_type ORDER BY acc_type;
--  acc_type | accounts |   total
-- ----------+----------+-----------
--  CURRENT  |        1 | 150000.00
--  SAVINGS  |        4 |  83000.00

-- Q5. Deposits vs withdrawals per account
SELECT account_no,
       SUM(amount) FILTER (WHERE txn_type = 'DEPOSIT')  AS deposits,
       SUM(amount) FILTER (WHERE txn_type = 'WITHDRAW') AS withdrawals
FROM txn GROUP BY account_no ORDER BY account_no;
--  account_no | deposits | withdrawals
-- ------------+----------+-------------
--        1001 | 10000.00 |     2000.00
--        1002 | 50000.00 |    20000.00
--        1003 |  3000.00 |     1500.00
--        1004 |  7000.00 |

-- Q6. Accounts with no transactions at all
SELECT a.account_no, c.full_name
FROM account a JOIN customer c USING (customer_id)
WHERE NOT EXISTS (SELECT 1 FROM txn t WHERE t.account_no = a.account_no);
--  account_no |  full_name
-- ------------+-------------
--        1005 | Karan Mehta

-- Q7. Customers per city
SELECT city, COUNT(*) AS customers FROM customer GROUP BY city ORDER BY customers DESC, city;
--  city  | customers
-- -------+-----------
--  Delhi |         2
--  Pune  |         2

-- Q8. Biggest single transaction with owner name
SELECT t.txn_id, t.txn_type, t.amount, c.full_name
FROM txn t
JOIN account a  USING (account_no)
JOIN customer c USING (customer_id)
ORDER BY t.amount DESC LIMIT 1;
--  txn_id | txn_type |  amount  | full_name
-- --------+----------+----------+-----------
--       3 | DEPOSIT  | 50000.00 | Asha Rao

-- Q9. List all constraints of the account table
SELECT conname,
       CASE contype WHEN 'p' THEN 'PRIMARY KEY' WHEN 'f' THEN 'FOREIGN KEY'
                    WHEN 'u' THEN 'UNIQUE'      WHEN 'c' THEN 'CHECK' END AS kind
FROM pg_constraint
WHERE conrelid = 'account'::regclass AND contype IN ('p','f','u','c')
ORDER BY kind, conname;
--               conname              |    kind
-- -----------------------------------+-------------
--  account_acc_type_check            | CHECK
--  account_balance_check             | CHECK
--  account_customer_id_fkey          | FOREIGN KEY
--  account_pkey                      | PRIMARY KEY
--  account_customer_id_acc_type_key  | UNIQUE
```

---
← [DEFAULT Constraint](08-default-constraint.md) | [Section overview](README.md) · [Quick view](notes.md)
