# PL/pgSQL and the DO Block (my addition)
> Part of **Advanced PostgreSQL** (GeeksforGeeks PostgreSQL tutorial, section 14). Notes are in my own words.

Plain SQL has no variables, no `IF`, no loops. **PL/pgSQL** is PostgreSQL's built-in **procedural language** that adds them. You use it inside:
- **anonymous blocks** (`DO $$ ... $$;`) – run once, not saved, cannot return a value
- **functions** (`CREATE FUNCTION`)
- **procedures** (`CREATE PROCEDURE`)
- **trigger functions**

The body is a **string**. Writing it with single quotes is painful (every `'` inside must be doubled), so we use **dollar quoting**: `$$ ... $$` (or with a tag, `$body$ ... $body$`). Everything between the two markers is taken as-is.

```sql
DO $$
BEGIN
  RAISE NOTICE 'It''s easy with dollar quotes';
END
$$;
-- NOTICE:  It's easy with dollar quotes
```

`DO` uses `LANGUAGE plpgsql` by default, so you don't need to write it.

**In short:** PL/pgSQL = SQL + variables + control flow. `DO $$ ... $$` runs a block once.

---
[Section overview](README.md) · [Quick view](notes.md) | [Block Structure](02-block-structure.md) →
