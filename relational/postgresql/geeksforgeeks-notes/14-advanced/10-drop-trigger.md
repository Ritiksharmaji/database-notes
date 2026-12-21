# DROP TRIGGER
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

Triggers are callbacks that run a function automatically on `INSERT`, `UPDATE` or `DELETE`. When you no longer want that behaviour, **`DROP TRIGGER`** removes the trigger from its table, so the function stops being called automatically. (The **function itself is not dropped** – my addition; drop it separately with `DROP FUNCTION`.)

## Syntax
```sql
-- no-run
DROP TRIGGER [ IF EXISTS ] trigger_name ON table_name [ CASCADE | RESTRICT ];
```
| Part | Meaning |
|---|---|
| **trigger_name** | name of the trigger to remove |
| **IF EXISTS** | if the trigger is not there, give a **NOTICE** instead of an **ERROR** |
| **ON table_name** | the table it belongs to (add the schema if needed: `hr.staff`). Required, because trigger names are unique only **per table** (my addition) |
| **CASCADE** | also drop objects that depend on the trigger, and objects depending on those |
| **RESTRICT** | refuse to drop if anything depends on it. **This is the default.** |

## Worked example
**Step 1 – create the trigger function.** It checks that a new member's username is present and at least 8 characters long.

**Step 2 – create the trigger** on the table: `BEFORE INSERT OR UPDATE`, `FOR EACH ROW`.

**Step 3 – drop the trigger.** After that, short usernames are accepted again.

```sql
DROP TABLE IF EXISTS club_members CASCADE;
CREATE TABLE club_members (id int PRIMARY KEY, username text);

-- Step 1: trigger function
DROP FUNCTION IF EXISTS check_username() CASCADE;
CREATE FUNCTION check_username() RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
  IF NEW.username IS NULL THEN
    RAISE EXCEPTION 'username cannot be empty';
  END IF;
  IF length(NEW.username) < 8 THEN
    RAISE EXCEPTION 'username "%" is shorter than 8 characters', NEW.username;
  END IF;
  RETURN NEW;
END;
$$;

-- Step 2: trigger
CREATE TRIGGER username_check
  BEFORE INSERT OR UPDATE ON club_members
  FOR EACH ROW EXECUTE FUNCTION check_username();

INSERT INTO club_members VALUES (1, 'asha_iyer');            -- 9 chars: OK
DO $$
BEGIN
  INSERT INTO club_members VALUES (2, 'ravi');
EXCEPTION WHEN raise_exception THEN
  RAISE NOTICE 'blocked: %', SQLERRM;
END $$;
-- NOTICE:  blocked: username "ravi" is shorter than 8 characters

-- Step 3: drop the trigger
DROP TRIGGER IF EXISTS username_check ON club_members;
INSERT INTO club_members VALUES (2, 'ravi');                  -- now allowed

DROP TRIGGER IF EXISTS username_check ON club_members;        -- already gone
-- NOTICE:  trigger "username_check" for relation "club_members" does not exist, skipping

SELECT * FROM club_members ORDER BY id;
--  id | username
-- ----+-----------
--   1 | asha_iyer
--   2 | ravi
```

Without `IF EXISTS`, dropping a missing trigger is an error:
```sql
-- no-run   (deliberate error, output from a real run)
DROP TRIGGER username_check ON club_members;
-- ERROR:  trigger "username_check" for table "club_members" does not exist
```

## Important points
- `DROP TRIGGER` removes **one trigger from one table**.
- Be careful with **`CASCADE`** – it can remove more objects than you expect.
- **`IF EXISTS`** makes deployment and clean-up scripts safe to run twice.
- It is common during **development and testing**: drop and re-create a trigger to change its behaviour, before the change goes to production.
- To stop a trigger only for a while (e.g. during a bulk load), prefer `ALTER TABLE ... DISABLE TRIGGER` – the definition stays (my addition).
- Dropping the **table** also drops all its triggers (my addition).

**One line to remember:** `DROP TRIGGER IF EXISTS name ON table;` – the table name is required, the function stays, `RESTRICT` is the default.

---
← [Triggers: Creating Them (my addition)](09-triggers-creating-them.md) | [Section overview](README.md) · [Quick view](notes.md) | [Errors and Messages](11-errors-and-messages.md) →
