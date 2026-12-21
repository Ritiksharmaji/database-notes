# Creating and Deploying an Atlas Cluster
> Part of **Replication and Sharding** (GeeksforGeeks MongoDB tutorial, section 10). Notes are in my own words.

**MongoDB Atlas** is MongoDB's **fully managed cloud database**. You get replica sets and sharded clusters without running servers yourself.

- **Fully managed** — MongoDB takes care of provisioning, scaling, backups and maintenance.
- **Cloud providers** — runs on **AWS**, **Google Cloud** and **Microsoft Azure**.
- **Developer-friendly** — you focus on your app, not on servers.

## Types of clusters
| Type | What it is |
|---|---|
| **Replica set** | a group of nodes holding copies of the same data → high availability and redundancy (every Atlas cluster is at least a 3-member replica set — my addition) |
| **Sharded cluster** | data split over several shards → bigger data and better performance |

## Setup overview
1. Create the cluster.
2. Allow your IP address (network access).
3. Create a database user.
4. Connect your app or tool with the connection string.

## Step 1: Create an Atlas cluster
1. **Sign up** or log in at the Atlas website.
2. Fill in your profile and **project** details, and accept the terms.
3. Choose a **cluster tier** — the free **M0** tier is enough for learning.
4. Choose a **cloud provider and region** close to you (for example an Indian region such as Mumbai).
5. Optionally rename the cluster (default name `Cluster0`), then click **Create**.

## Step 2: Allow your IP address (IP access list)
1. On the Atlas home page, open the **Database** (clusters) area in the left menu and find your cluster.
2. Open the network access settings and choose **add your current IP address**; Atlas detects it automatically.
3. Confirm with **Add IP Address**.

Tip (my addition): avoid `0.0.0.0/0` (allow everyone) except for short tests — it exposes the cluster to the whole internet.

## Step 3: Create a database user
1. Click **Connect** next to the cluster.
2. Choose to create a **database user**.
3. Enter a **username and password**, or use **Autogenerate Secure Password**.
4. Save the password somewhere safe — Atlas will **not show it again** — then create the user.

## Step 4: Connect with MongoDB Compass
**Compass** is MongoDB's GUI tool. Download and install it.
1. In Atlas, open the cluster → **Connect** → choose **Compass**.
2. **Copy the connection string**, and replace the password placeholder with your user's password.
3. Open Compass, **paste** the string, click **Connect**.
4. Compass now shows your cloud databases and collections.

The same string works in mongosh and in app code (my addition):
```bash
# the SRV string looks up all replica set members through DNS
mongosh "mongodb+srv://cluster0.abcde.mongodb.net/college" --username studentApp
# mongosh asks for the password, so it is not saved in your shell history
```
```javascript
// no-run
// Node.js driver
const { MongoClient } = require("mongodb");
const client = new MongoClient(process.env.MONGODB_URI);   // keep the URI in an env variable
await client.connect();
```

## Conclusion
Your app is now connected to a cloud database through Atlas. For more, read the official MongoDB documentation.

## Self-hosted vs Atlas (my addition)
| Task | Self-hosted | Atlas |
|---|---|---|
| start `mongod`, `rs.initiate()` | you | automatic |
| backups | you (`mongodump`, snapshots) | built in |
| scaling | add servers, shard by hand | change tier / enable sharding in the UI |
| security (TLS, auth, IP list) | you configure it | on by default; you add IPs and users |
| cost | servers + your time | pay per cluster tier (free M0 to learn) |

---
← [Replica Set Read and Write Semantics](09-replica-set-read-and-write-semantics.md) | [Section overview](README.md) · [Quick view](notes.md)
