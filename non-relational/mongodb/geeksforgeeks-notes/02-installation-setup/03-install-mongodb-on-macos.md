# Install MongoDB on macOS
> Part of **Installation and Setup** (GeeksforGeeks MongoDB tutorial, section 2). Notes are in my own words.

MongoDB is a popular NoSQL database that is **flexible**, **scalable** and **fast**, good for real-time data.
- Large companies use it (for example Adobe, Uber, IBM and Google).
- It stores data as **BSON documents**, so the schema is flexible.
- It fits **big data** and **real-time analytics**.

## System requirements
- **macOS 11 (Big Sur) or later** is recommended. (Newer MongoDB releases need newer macOS; check the release notes. — my addition)
- A **64-bit** processor. The source says x86_64 (Intel); MongoDB also ships native **arm64** builds for Apple Silicon (M1/M2/M3...) — my Mac uses one (my addition).
- The user that runs MongoDB needs **read and write access** to the **data** and **log** folders.

## Method 1 (from the source): the `.tgz` tarball
The plan: download MongoDB, then set up the command line.

### Step 1: Download MongoDB
1. Go to the **MongoDB Download Center → Community Server**.
2. Choose:
   - **Version:** the latest stable release.
   - **Platform:** macOS (**x64** for Intel, **arm64** for Apple Silicon — my addition).
   - **Package:** **tgz**.
3. Click **Download**. You get a file like `mongodb-macos-<arch>-<version>.tgz`.

### Step 2: Extract the `.tgz` file
1. Open **Terminal** and go to the folder with the file (usually `~/Downloads`).
2. Extract it:
   ```bash
   # no-run (descriptive)
   cd ~/Downloads
   tar -xvzf mongodb-macos-<arch>-<version>.tgz
   ```
   `-x` extract, `-v` show files, `-z` it is gzip-compressed, `-f` the file name. (my addition)
3. Look inside the new `bin` folder. Important programs:
   - **`mongod`** — the **server process** (the program that runs the database, not the data itself).
   - **`mongosh`** — the modern shell that replaces `mongo`. (In new releases `mongosh` and `mongodump` are separate downloads. — my addition)
   - **`mongodump`** — makes **backups**.

### Step 3: Put MongoDB on the PATH
To run `mongod` from any folder, add its `bin` folder to `PATH` in your **shell profile file**:
1. Which file?
   - macOS **Mojave or older** (default shell bash): **`~/.bash_profile`**.
   - macOS **Catalina or newer** (default shell zsh): **`~/.zprofile`** (or `~/.zshrc`).
2. Create the file if it is missing, then edit it:
   ```bash
   # no-run (descriptive)
   cd ~/                 # go to your home folder
   touch .zprofile       # create the file (use .bash_profile on old macOS)
   open -e .zprofile     # open it in TextEdit
   ```
   Tip: in Finder, **Command + Shift + .** shows hidden files (names that start with a dot).
3. Add one line that puts MongoDB's `bin` **in front of** the existing PATH. Keep `:$PATH` at the end, or your other commands stop working:
   ```bash
   # no-run (line inside ~/.zprofile)
   export PATH="$HOME/mongodb-macos-<arch>-<version>/bin:$PATH"
   ```
4. Save the file and reload it in the current terminal:
   ```bash
   # no-run (descriptive)
   source ~/.zprofile
   ```

**Gatekeeper note:** on Catalina and later, macOS may block the downloaded binaries ("cannot be opened because the developer cannot be verified"). Allow them in **System Settings → Privacy & Security → Allow Anyway**, then run the command again.

**Same idea for `mongod`:** the shell can only connect if the **`mongod` server is running** on your machine, so `mongod` must also be on the PATH.

### Step 4: Create a data folder
`mongod` needs a folder for its data files.
- **Mojave or older:** the default is **`/data/db`**.
- **Catalina or newer:** the root of the disk is **read-only**, so `/data/db` cannot be created. Use a folder in your home, for example **`~/data/db`**.

```bash
# no-run (descriptive)
mkdir -p ~/data/db      # -p also creates the parent folder "data"
```

### Step 5: Run the server
```bash
# no-run (descriptive) — start the server and tell it where the data lives
mongod --dbpath ~/data/db
```
- If you get **permission** errors, the source suggests `sudo mongod --dbpath ...`. Better fix (my addition): make sure **you own the folder** (`ls -ld ~/data/db`). Running a database as root is not a good habit, and it leaves root-owned files behind.
- Use the **same path** you created in step 4 (the source mixes `/data/db` and `~/MongoDB`; any folder works as long as it exists and you can write to it).

### Step 6: Connect with the shell
1. Keep the `mongod` terminal **open**.
2. Open a **new** terminal window and run **`mongosh`** (the source shows `mongo`, which is deprecated/removed).
3. You are connected and can start writing queries.

If you close the `mongod` window, the server stops and the shell loses its connection.

## Method 2: Homebrew — how my Mac is set up (my addition)
On a Mac, most developers use **Homebrew** instead of the tarball. It handles PATH, folders, config and the background service for you.

```bash
# no-run (descriptive — I did not re-run the install)
brew tap mongodb/brew                       # add MongoDB's own formula repository
brew install mongodb-community              # server + mongosh + database tools
brew services start mongodb-community       # run mongod in the background, also after reboot
```

Read-only checks on my Mac (real output):

```bash
$ mongod --version
db version v9.0.4
Build Info: {
    "version": "9.0.4",
    "gitVersion": "64ade602b836c9adeffba7fa038c887ffab56196",
    "modules": [],
    "allocator": "system",
    "javascriptEngine": "mozjs-wasm",
    "environment": {
        "distarch": "arm64",
        "target_arch": "arm64"
    }
}

$ mongosh --version
2.14.1

$ brew services list        # (only the MongoDB line shown)
Name              Status  User  File
mongodb-community started apple ~/Library/LaunchAgents/sh.brew.mongodb-community.plist

$ brew list --versions | grep -i mongo
mongodb-community 9.0.4
mongodb-database-tools 100.16.1
mongosh 2.14.1

$ which mongod mongosh mongodump
/opt/homebrew/bin/mongod
/opt/homebrew/bin/mongosh
/opt/homebrew/bin/mongodump
```

Homebrew's config file is **`/opt/homebrew/etc/mongod.conf`** (Apple Silicon). This is mine:

```bash
# no-run (contents of /opt/homebrew/etc/mongod.conf)
systemLog:
  destination: file
  path: /opt/homebrew/var/log/mongodb/mongo.log
  logAppend: true
storage:
  dbPath: /opt/homebrew/var/mongodb
net:
  bindIp: 127.0.0.1, ::1
  ipv6: true
```

| Setting | Meaning |
|---|---|
| `systemLog.path` | where the server writes its **log** |
| `logAppend: true` | add to the old log on restart instead of overwriting it |
| `storage.dbPath` | the **data folder** (instead of `/data/db`) |
| `net.bindIp` | only accept connections **from this machine** (IPv4 and IPv6 localhost) — safe default |

Quick check from inside mongosh that the server answers:

```javascript
print(db.version());
// result: 9.0.4
printjson(db.runCommand({ ping: 1 }));
// result: { ok: 1 }
```

One line to remember: **macOS: tarball + PATH + `~/data/db` + `mongod --dbpath`, or simply `brew install mongodb-community` + `brew services start`.**

---
← [Install MongoDB on Windows](02-install-mongodb-on-windows.md) | [Section overview](README.md) · [Quick view](notes.md) | [Install and Configure MongoDB on Ubuntu](04-install-and-configure-mongodb-on-ubuntu.md) →
