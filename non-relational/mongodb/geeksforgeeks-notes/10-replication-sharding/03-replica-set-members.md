# Replica Set Members
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

A **replica set** is a group of `mongod` instances that keep **the same data**. Each member has a **role**.

Benefits:
- **Redundancy** — several copies, so more reliable.
- **Automatic failover** — a secondary becomes primary if the primary fails.
- **Read scaling** — more secondaries can share read traffic.

## How the members work together
```
   client app ──── reads/writes ────▶ PRIMARY ──── records change in ────▶ oplog
                                         │
                       secondaries copy the oplog and apply it
                     ┌───────────────────┴───────────────────┐
                     ▼                                       ▼
                SECONDARY                                SECONDARY            ARBITER
            (can serve reads)                         (can serve reads)     (no data,
                                                                            votes only)
   failover: primary down ──▶ voting members elect a new primary ──▶ clients reconnect to it
```

| Element | Role |
|---|---|
| **Client application** | sends reads and writes |
| **Primary** | receives and applies all writes |
| **Replication** | the primary writes changes to the **oplog**; secondaries copy them |
| **Secondaries** | apply the oplog to stay in sync; can serve reads if configured |
| **Arbiter** | holds **no data**; only **votes** in elections |
| **Failover** | when the primary is down, the remaining voting members elect a new one, and clients switch to it |

## 1. Primary member
- **One** primary is elected at startup, or when the old one fails.
- Handles **every write** (insert, update, delete).
- Records changes in the **oplog** for the secondaries.
- Reads go to the primary **by default**; **read preference** can send them to secondaries.
- There is **only one** primary at a time.

## 2. Secondary member
- Copies data by **applying the primary's oplog**.
- Can be **elected primary** if the primary becomes unavailable.
- Can serve reads (via read preference) to **scale reads**.
- Replication is **continuous and automatic**.

## 3. Arbiter
- Stores **no data**, so it needs very little CPU, RAM and disk.
- **Votes** in elections.
- Helps keep an **odd number of voters**, so there is always a clear majority (quorum).
- A **cheap** option when you don't want another full data copy.

Note (my addition): MongoDB now advises **against** arbiters when you can afford a real third data-bearing member, because with an arbiter a `w: "majority"` write may not be possible while one data node is down.

## Adding members
General steps:
1. Connect to the **primary** with mongosh.
2. If the set is new, run `rs.initiate()` first.

All of these change the set's configuration, so they are `// no-run` here.

### Add a normal member
```javascript
// no-run
rs.add("db2.college.test:27017");
```

### Add an arbiter
```javascript
// no-run
rs.addArb("arb1.college.test:27017");
```

### Add a hidden member
A **hidden** member keeps a full copy but is **invisible to clients**: it never serves app reads and can never become primary (`priority: 0`). Typical use: **backups** or reporting. (A hidden member **can still vote**, unless you also set `votes: 0` — my correction/addition.)
```javascript
// no-run
const cfg = rs.conf();
cfg.members.push({ _id: 3, host: "backup1.college.test:27017", priority: 0, hidden: true });
rs.reconfig(cfg);
```

### Add a delayed member
A **delayed** member stays **behind the primary on purpose** (for example one hour). If someone deletes data by mistake, you can still recover it from the delayed copy — a "rolling backup" for **disaster recovery**. It must be `priority: 0` and should be `hidden: true`.

The page uses the option `slaveDelay`. That name was **removed**; since MongoDB 5.0 it is **`secondaryDelaySecs`**. (my addition)
```javascript
// no-run
// OLD (does not work in MongoDB 5.0+ / 9.0):
// cfg.members.push({ _id: 4, host: "delayed1.college.test:27017", priority: 0, hidden: true, slaveDelay: 3600 });

// CURRENT:
const cfg = rs.conf();
cfg.members.push({ _id: 4, host: "delayed1.college.test:27017",
                   priority: 0, hidden: true, secondaryDelaySecs: 3600 });
rs.reconfig(cfg);
```

### Add a non-voting member
It **copies data** but has **no vote** in elections (`votes: 0`, which also needs `priority: 0`). Useful because a replica set can have up to 50 members but only **7 voters**. (the limits are my addition)
```javascript
// no-run
const cfg = rs.conf();
cfg.members.push({ _id: 5, host: "reader9.college.test:27017", priority: 0, votes: 0 });
rs.reconfig(cfg);
```

### Summary of member types (my addition)
| Type | Has data | Votes | Can be primary | Serves reads |
|---|---|---|---|---|
| primary | yes | yes | is primary | yes |
| secondary | yes | yes | yes | yes (with read pref) |
| arbiter | **no** | yes | no | no |
| hidden | yes | yes (default) | no (`priority: 0`) | no |
| delayed | yes (old) | yes (default) | no | no (should be hidden) |
| non-voting | yes | **no** | no | yes |

You can check each member's settings with the read-only `rs.conf()` block shown earlier.

## Configuration and troubleshooting
| Problem | What to check |
|---|---|
| **No primary gets elected** | enough voting members must be up to form a **majority**, and they must be able to **reach each other** on the network |
| **Replication lag** (secondaries behind) | watch the **oplog size** and the **network**; big lag hurts consistency of secondary reads. `rs.printSecondaryReplicationInfo()` shows the lag (my addition) |
| **Arbiter confusion** | never send reads to an arbiter — it has **no data** |

## One line to remember
Primary **writes**, secondaries **copy and may read**, arbiters **only vote**; hidden, delayed and non-voting members are special secondaries set up with `rs.reconfig()`.

---
← [Listening for Changes to a Collection](02-listening-for-changes-to-a-collection.md) | [Section overview](README.md) · [Quick view](notes.md) | [Replica Set Deployment](04-replica-set-deployment.md) →
