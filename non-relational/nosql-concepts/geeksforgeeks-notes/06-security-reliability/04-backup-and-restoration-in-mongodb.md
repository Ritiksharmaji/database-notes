# Backup and Restoration in MongoDB
> Part of **NoSQL Security and Reliability** (GeeksforGeeks NoSQL tutorial, section 6). Notes are in my own words.

**Backup** = a copy of the data kept for later. **Restore** = bringing data back from that copy. Together they keep data **available** and **reliable**, and protect against data loss from:
- **hardware failures** (a dead disk),
- **software problems** (bugs, corruption),
- **human error** (a wrong `deleteMany({})`, a dropped collection),
- **accidental deletion** and **cyberattacks** (ransomware).

They also support **disaster recovery** and reduce **downtime**.

Note (my addition): a **replica set is not a backup**. If someone drops a collection, the drop is copied to every member within seconds. You still need real backups.

## Backup methods

| Method | What it copies | Pros | Cons |
|---|---|---|---|
| **Full** | the whole database: all collections and data | simplest restore (one copy) | slowest, biggest |
| **Incremental** | only what changed since the **last backup** (of any kind) | fastest, smallest | restore needs the full + **every** increment in order |
| **Differential** | everything changed since the **last full** backup | restore needs only full + latest differential | grows each day until the next full |

```
 Sun        Mon        Tue        Wed
 FULL       inc(Mon)   inc(Tue)   inc(Wed)      incremental: restore Wed = FULL + Mon + Tue + Wed
 FULL       diff(Mon)  diff(Mon..Tue) diff(Mon..Wed)  differential: restore Wed = FULL + diff(Mon..Wed)
```

Choose by **data size**, how fast you must **recover**, and how much **storage** you have.

In MongoDB terms (my addition): `mongodump` gives **full logical** backups; **incremental/point-in-time** backups come from saving the **oplog** (`mongodump --oplog`, then `mongorestore --oplogReplay`), from **filesystem snapshots**, or from managed tools (Atlas Cloud Backup, Ops Manager).

## Backing up with mongodump
**`mongodump`** reads data from a running MongoDB and writes it as **BSON** files (plus a `.metadata.json` per collection with its indexes and options).
- With **no arguments** it dumps **every database** of the local server on port **27017**.
- **Default output folder:** `dump/` in the current directory.
- `--out <folder>` writes somewhere else.
- `--db` and `--collection` pick one database / one collection.

Note: `mongodump` and `mongorestore` are **command-line tools**, run from the OS terminal, **not inside mongosh**. Exit the shell first. Since 4.4 they are installed separately as the **MongoDB Database Tools** (`brew install mongodb-database-tools`). (my addition: install detail)

```bash
# no-run (templates)
mongodump                                                     # all databases  -> ./dump
mongodump --db <database> --collection <collection>           # one collection -> ./dump
mongodump --db <database> --collection <collection> --out <folder>
```

### Example 1: back up all databases

```bash
# no-run
mongodump --out ./backup_all          # Windows: mongodump --out C:\backup_all
# creates ./backup_all/<database>/<collection>.bson + .metadata.json for every database
```

### Example 2: back up one collection
My own test, run by hand on a throw-away database `nosqlnotes_tmp_nc04` with a `students` collection (3 documents and an index on `course`). Real output (timestamps shortened):

```bash
$ mongodump --db nosqlnotes_tmp_nc04 --collection students --out ./bk
...  writing `nosqlnotes_tmp_nc04.students` to `bk/nosqlnotes_tmp_nc04/students.bson`
...  done dumping `nosqlnotes_tmp_nc04.students` (3 documents)

$ find bk
bk
bk/nosqlnotes_tmp_nc04
bk/nosqlnotes_tmp_nc04/prelude.json
bk/nosqlnotes_tmp_nc04/students.metadata.json
bk/nosqlnotes_tmp_nc04/students.bson
```

- `students.bson`: the documents in BSON.
- `students.metadata.json`: indexes and collection options.
- `prelude.json`: information about the server/tool version (written by newer tools versions). (my addition)

## Restoring with mongorestore
**`mongorestore`** loads a `mongodump` backup back into MongoDB.
- It restores a **whole backup** or **one collection**.
- It also **recreates the indexes** stored in the metadata.
- By default it reads from the **`dump/`** folder (the same default `mongodump` writes to).
- It **inserts** documents; it does **not** overwrite existing documents with the same `_id` (they are reported as failures) unless you add **`--drop`**. (my addition)

```bash
# no-run (templates)
mongorestore dump/                                                         # restore everything in dump/
mongorestore --db <database> --collection <collection> <folder>/<database>/<collection>.bson
mongorestore --nsInclude '<database>.<collection>' <folder>               # modern way to pick one (my addition)
```

## Example: back up, drop, restore one collection
1. **Back up** the collection (`mongodump`, shown above).
2. **Drop** it, to simulate an accident:

```javascript
// no-run
db.students.drop()          // run in mongosh on the throw-away database
// true
db.students.countDocuments()
// 0
```

3. **Restore** it. Real output from my test (timestamps shortened):

```bash
$ mongorestore --db nosqlnotes_tmp_nc04 --collection students ./bk/nosqlnotes_tmp_nc04/students.bson
...  checking for collection data in `bk/nosqlnotes_tmp_nc04/students.bson`
...  reading metadata for `nosqlnotes_tmp_nc04.students` from `bk/nosqlnotes_tmp_nc04/students.metadata.json`
...  restoring `nosqlnotes_tmp_nc04.students` from `bk/nosqlnotes_tmp_nc04/students.bson`
...  finished restoring `nosqlnotes_tmp_nc04.students` (3 documents, 0 failures)
...  restoring indexes for collection `nosqlnotes_tmp_nc04.students` from metadata
...  index: &idx.IndexDocument{Options:bson.M{"name":"course_1", "v":2}, Key:bson.D{bson.E{Key:"course", Value:1}}, ...}
...  3 document(s) restored successfully. 0 document(s) failed to restore.
```

Afterwards, in mongosh: `countDocuments()` returned **3** and `getIndexes()` listed **`_id_`** and **`course_1`**, so the index came back too.

More useful options I tested (my addition):

```bash
# restore one collection with --nsInclude, dropping the existing one first
$ mongorestore --nsInclude 'nosqlnotes_tmp_nc04.students' --drop ./bk
...  dropping collection `nosqlnotes_tmp_nc04.students` before restoring
...  3 document(s) restored successfully. 0 document(s) failed to restore.

# one compressed archive file instead of a folder
$ mongodump --db nosqlnotes_tmp_nc04 --archive=./bk.gz --gzip
...  done dumping `nosqlnotes_tmp_nc04.students` (3 documents)

# restore that archive into a DIFFERENT database name (handy for testing a backup)
$ mongorestore --archive=./bk.gz --gzip --nsFrom 'nosqlnotes_tmp_nc04.*' --nsTo 'nosqlnotes_tmp_nc04b.*'
...  restoring `nosqlnotes_tmp_nc04b.students` from "archive `./bk.gz`"
...  3 document(s) restored successfully. 0 document(s) failed to restore.
```

Other options worth knowing (my addition):

| Option | Tool | Use |
|---|---|---|
| `--uri "mongodb://user@host/?authSource=admin"` | both | connect to a remote / secured server |
| `--query '{"course":"DBMS"}'` | mongodump | dump only matching documents |
| `--oplog` / `--oplogReplay` | dump / restore | consistent point-in-time copy of a replica set |
| `--gzip`, `--archive` | both | compress / single file |
| `--drop` | mongorestore | drop each collection before restoring it |
| `--dryRun` | mongorestore | check without writing |

The user that runs them needs the **`backup`** role (mongodump) and **`restore`** role (mongorestore) when auth is on. (my addition)

## Backup and restore workflow

### Backup process
1. **Start**: by hand or on a **schedule** (cron, Windows Task Scheduler).
2. **Copy data**: the whole database or chosen collections.
3. **Store**: in a **safe place**: another disk, another server, or **cloud storage** (ideally off-site, and encrypted).
4. **Verify**: make sure the backup is **complete** and **can really be restored**.

### Restore process
1. **Select** the backup that holds the data you need.
2. **Start** the restore with the right tool and options.
3. **Recover**: the tool writes the data back into the database or collection.
4. **Verify**: check the restored data is **correct** (counts, sample documents, indexes) and the app works.

A small verification script you can run after a restore (my addition): it compares document counts and index names with what you expect.

```javascript
db.students.drop();
db.students.insertMany([
  { _id: 1, name: "Asha", course: "DBMS" },
  { _id: 2, name: "Ravi", course: "Java" },
  { _id: 3, name: "Neha", course: "DBMS" }
]);
db.students.createIndex({ course: 1 });

// expected values written down at backup time
const expected = { count: 3, indexes: [ "_id_", "course_1" ] };

const actual = {
  count: db.students.countDocuments(),
  indexes: db.students.getIndexes().map(i => i.name).sort()
};
printjson(actual);
// result: { count: 3, indexes: [ '_id_', 'course_1' ] }
print(JSON.stringify(actual) === JSON.stringify(expected) ? "restore verified" : "MISMATCH - check the backup");
// result: restore verified
```

A simple nightly backup script with rotation (my addition):

```bash
# no-run
#!/bin/bash
# nightly-mongo-backup.sh  - run from cron: 0 2 * * * /opt/scripts/nightly-mongo-backup.sh
STAMP=$(date +%F)
mongodump --uri "$MONGO_BACKUP_URI" --oplog --gzip --archive="/backups/mongo-$STAMP.gz"
find /backups -name 'mongo-*.gz' -mtime +14 -delete   # keep 14 days
```

---
← [Encrypting MongoDB Data](03-encrypting-mongodb-data.md) | [Section overview](README.md) · [Quick view](notes.md)
