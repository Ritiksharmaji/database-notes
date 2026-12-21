# Installing PostgreSQL (Windows, Mac, Linux)
> Part of **PostgreSQL Basics** (GeeksforGeeks PostgreSQL tutorial, section 1). Notes are in my own words.

Installation steps are descriptive only (I could not test Windows/Linux here).

## Prerequisites (Windows)
1. **Windows 10 or 11**.
2. **Administrator rights** on the machine.
3. A working **internet connection** (to download the installer).
4. Enough **free disk space**.

## Windows: three big steps
**Step 1 – Download the installer**
- Get the **Windows x86-64** installer from the EDB (EnterpriseDB) download page linked from postgresql.org. Pick the **latest stable** version.

**Step 2 – Run the setup wizard**
1. Double-click the downloaded file. The **Setup Wizard** opens.
2. Click **Next**.
3. Choose the **installation folder** → Next.
4. Choose the **components** (PostgreSQL Server, pgAdmin, Stack Builder, Command Line Tools) → Next.
5. Choose the **data directory** (where database files will live) → Next.
6. Type a **password for the superuser `postgres`**. Remember it – you need it to log in.
7. Choose the **port**. Default is **5432**. Make sure no other program uses it; if unsure, keep 5432 → Next.
8. Choose the **default locale** (language/sort rules) → Next.
9. Click **Next** to start installing.
10. Wait until it finishes.
11. Click **Finish**.

**Optional – add the `bin` folder to PATH** (so `psql` works in any Command Prompt)
1. Search Windows for **"Environment Variables"** and open it.
2. Under **System variables**, pick **Path** → **Edit**.
3. Click **New** and add the bin folder, e.g. `C:\Program Files\PostgreSQL\17\bin`.
4. Click **OK** to save.
5. Open a **new** Command Prompt and run:
```bash
psql --version
# psql (PostgreSQL) 17.11      <- version number shows = PATH is correct
```

**Step 3 – Verify the installation**
1. Search Windows for **"SQL Shell (psql)"** and open it.
2. It asks for **Server, Database, Port, Username, Password** – press Enter to accept the defaults (`localhost`, `postgres`, `5432`, `postgres`) and type the password you chose.
3. Run:
```sql
SELECT version();
-- result (one row, text depends on your build), e.g.
-- PostgreSQL 17.11 (Homebrew) on aarch64-apple-darwin..., 64-bit
```
If you see a version string, the server is installed and running.

## Mac (Homebrew) (my addition)
```bash
brew install postgresql@17          # install server + psql + createdb + pg_dump...
brew services start postgresql@17   # start it now and at every login
psql -d postgres                    # connect; on Homebrew your Mac user is the superuser
brew services stop postgresql@17    # stop it when you don't need it
```
Notes:
- Homebrew creates a superuser **with your Mac user name** (not `postgres`) and no password for local connections.
- If `psql` is "not found", add `/opt/homebrew/opt/postgresql@17/bin` to your `PATH` (Apple Silicon).
- Other Mac options: **Postgres.app** (drag-and-drop app with a menu-bar icon) or the EDB installer.

## Linux (Debian/Ubuntu, apt) (my addition)
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib   # server + extra extensions
sudo systemctl status postgresql                 # is it running?
sudo -u postgres psql                            # log in as the 'postgres' OS user
# inside psql: create a role and DB for your own Linux user
#   CREATE ROLE ritik LOGIN CREATEDB;
#   CREATE DATABASE ritik OWNER ritik;
```
Notes:
- On Ubuntu, local login uses **peer authentication**: the Linux user name must match the database role name. That is why we use `sudo -u postgres`.
- For a newer version than the distro ships, add the official **PGDG apt repository** from postgresql.org first.
- Config files live in `/etc/postgresql/<version>/main/` (`postgresql.conf`, `pg_hba.conf`).

## Same thing on each OS (my addition)
| Task | Windows | Mac (Homebrew) | Ubuntu |
|---|---|---|---|
| Install | EDB installer wizard | `brew install postgresql@17` | `apt install postgresql` |
| Start server | runs as a Windows service | `brew services start postgresql@17` | `systemctl start postgresql` |
| Default superuser | `postgres` (password you set) | your Mac user | `postgres` (peer login) |
| Open psql | "SQL Shell (psql)" | `psql -d postgres` | `sudo -u postgres psql` |
| Check version | `psql --version` | `psql --version` | `psql --version` |

## In short
Install → (add `bin` to PATH) → open psql → `SELECT version();` If a version appears, you are ready.

---
← [Introduction to PostgreSQL](02-introduction-to-postgresql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Loading a Database](04-loading-a-database.md) →
