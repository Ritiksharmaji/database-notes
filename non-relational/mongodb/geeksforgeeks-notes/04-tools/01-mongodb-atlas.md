# MongoDB Atlas
> Part of **MongoDB Tools and Interfaces** (GeeksforGeeks MongoDB tutorial, section 4). Notes are in my own words.

**MongoDB Atlas** is MongoDB as a **fully managed cloud database service**. It **automates** deployment, scaling, backups and security, and runs on **AWS**, **Google Cloud** and **Azure**. It gives **high availability** (every cluster is a replica set) and **low latency** (you pick a region near your users).

Key features:
- **Global clusters** — deploy in many regions; data can live close to users (and in a required country).
- **Advanced security** — **encryption** (at rest and in transit), **access control** (database users, roles), network isolation.
- **Automated backups and recovery** — scheduled snapshots and restore.
- **Real-time performance monitoring** — charts of operations, connections, slow queries, plus index suggestions.
- **Easy integration** — connect from **Compass**, the **Shell** and every **driver** with one connection string.

```
              MongoDB Atlas (managed by MongoDB)
  +----------------------------------------------------------+
  | Organization                                             |
  |  └── Project  (Database Access, Network Access, alerts)  |
  |        └── Cluster0  (M0 free / M10+ paid)               |
  |              replica set on AWS / GCP / Azure            |
  |              +---------+  +-----------+  +-----------+   |
  |              | PRIMARY |->| SECONDARY |->| SECONDARY |   |
  |              +---------+  +-----------+  +-----------+   |
  +----------------------------------------------------------+
        ^ allowed IPs only (IP access list) + database user/password
        |
   mongosh / Compass / your app
```

## 1. Getting started
### Step 1: Create an Atlas account
1. Open the **MongoDB Atlas** website.
2. Register with an **email**, a **Google** account or a **GitHub** account.

### Step 2: Create a new cluster
1. Choose a **cloud provider**: **AWS**, **Google Cloud** or **Azure**, and a region.
2. Choose the tier:
   - **M0 (free)** — for learning and practice (512 MB storage, shared resources).
   - **Paid tiers** (Flex / M10 and above) — for production. (tier names are my addition)

## 2. Set up a database user
The **database user** is the username/password your apps and tools log in with. (It is **not** the same as your Atlas website login. — my addition)

### Step 1: Open Database Access
1. In the left menu, under **Security**, click **Database Access**.
2. Click **Add New Database User** (top right).

### Step 2: Configure the user
1. Enter a **username** and a **password** (Atlas can auto-generate a strong one).
2. Scroll to **Database User Privileges**.
3. Pick a **role**: for example **Read and write to any database**, or **Only read any database**. You can also make the user **temporary** (deleted automatically after 6 hours, 1 day or 1 week).
4. Click **Add User**.

**Note:** keep the username and password somewhere safe (a password manager). You need them to connect **Compass**, **mongosh** or your **application**. Never commit them to Git (my addition).

## 3. Configure the IP access list (whitelisting)
Atlas blocks every connection by default. You must allow the IP addresses that may connect.

### Step 1: Open Network Access
1. In the left menu, under **Security**, click **Network Access**.
2. Click **Add IP Address**.

### Step 2: Add an entry
1. Click **Add Current IP Address** to allow **your own** IP.
2. Or choose **Allow Access from Anywhere** (`0.0.0.0/0`). This is **not recommended for production** — anyone on the internet can try to log in.
3. Optionally make the entry **temporary** (expires after a few hours, a day or a week) — handy for a café or a friend's network.
4. Click **Confirm**. The entry is added to the access list.

```
  Request from 49.36.x.x  ──>  [ IP access list ]  ──yes──>  [ user + password ]  ──ok──>  cluster
                                     │ no                            │ wrong
                                     v                               v
                                 timeout / refused              auth failed
```

## 4. Connect to Atlas
### Step 1: Open your cluster
1. In the left menu, under **Database**, click **Clusters**.
2. Click **Connect** on your cluster. Atlas shows all connection methods.

### Step 2: Choose a connection method
- **Drivers** ("Connect your application") — copy a connection string for **Node.js, Python, Java**, etc.
- **Compass** — copy the string into the GUI.
- **Shell** — Atlas gives you a ready `mongosh` command.

The shapes of what Atlas gives you (placeholders, not real values):

```bash
# no-run (shell command shape from the Connect dialog)
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/" --apiVersion 1 --username <username>
```

```javascript
// no-run
// Node.js application — keep the URI in an environment variable (my addition)
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);
// MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.abcde.mongodb.net/?retryWrites=true&w=majority
```

What the `mongodb+srv://` string means (my addition):

| Part | Meaning |
|---|---|
| `mongodb+srv://` | look up the cluster's hosts through **DNS SRV** records, so you do not list every node |
| `<username>:<password>@` | the **database user** (special characters in the password must be URL-encoded) |
| `cluster0.abcde.mongodb.net` | your cluster's host name |
| `?retryWrites=true` | retry a write once if a failover happens |
| `&w=majority` | default **write concern**: wait until most nodes have the write |

## 5. MongoDB (self-managed) vs MongoDB Atlas
| Point | MongoDB Community / Enterprise | MongoDB Atlas |
|---|---|---|
| What it is | database software you **run yourself** | a **fully managed** cloud database **service** |
| Where it runs | your laptop, your servers, or cloud VMs you manage | on **AWS, GCP or Azure**, managed by MongoDB |
| Who does the work | **you**: install, configure, upgrade, patch, maintain | **automated** setup, scaling, patching, backups |
| Scaling | by hand (add servers, configure shards) | a few clicks or **auto-scaling**, depending on tier |
| Monitoring | needs extra tools (Ops Manager or third-party) | **built-in** dashboards and alerts |
| Backups | you set them up | automated, continuous, with **point-in-time recovery** (paid tiers) |
| Security | you configure auth, TLS, encryption, firewall | built in: encryption, network isolation, access control |
| Cost | Community **free**; Enterprise needs a **licence** | **pay as you go** (M0 free tier) |
| Best for | people who need **full control** and customisation | teams who want a **scalable managed** cloud database |

The same queries work on both. Only the **connection string** changes. (my addition)

One line to remember: **Atlas = MongoDB run for you in the cloud; to connect you need a cluster, a database user, an allowed IP and the connection string.**

---
[Section overview](README.md) · [Quick view](notes.md) | [MongoDB Compass](02-mongodb-compass.md) →
