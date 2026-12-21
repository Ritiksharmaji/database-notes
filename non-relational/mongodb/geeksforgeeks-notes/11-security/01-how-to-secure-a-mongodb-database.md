# How to Secure a MongoDB Database
> Part of **Security** (GeeksforGeeks MongoDB tutorial, section 11). Notes are in my own words.

Securing MongoDB means combining **access control**, **encryption** and **network limits**, so that nobody can read or change data without permission.

The three core habits:
1. **Turn on authentication** — only verified users can connect and work.
2. **Use role-based access control (RBAC)** — each user gets only the actions they need.
3. **Use strong passwords** for every database user.

## Why securing MongoDB matters
- Stops **unauthorized logins** and break-in attempts.
- Protects **confidential** data of users and the organization.
- Lowers the risk of attacks such as **ransomware** (attackers have wiped open MongoDB servers and left a ransom note).
- Helps meet **laws and standards** such as **GDPR** (EU data privacy) and **HIPAA** (US health data).
- Keeps data **accurate** by blocking tampering and unauthorized changes.

## The layers of defence (my addition)
```
   internet
      │
 ┌────▼─────────────────────────────┐
 │ 1. Firewall / IP allow-list      │  who can even reach the port?
 ├──────────────────────────────────┤
 │ 2. bindIp + non-default port     │  which interfaces does mongod listen on?
 ├──────────────────────────────────┤
 │ 3. TLS encryption                │  can anyone read the traffic?
 ├──────────────────────────────────┤
 │ 4. Authentication (SCRAM / X.509)│  who are you?
 ├──────────────────────────────────┤
 │ 5. Authorization (RBAC roles)    │  what may you do?
 ├──────────────────────────────────┤
 │ 6. Auditing / logs, updates      │  what happened? are known holes patched?
 └──────────────────────────────────┘
          data
```

## Approaches for securing MongoDB

### 1. Change the default port
- MongoDB listens on **27017** by default, and automated attack bots scan that port all the time.
- Using another port makes the server a little **harder to find**.

Steps:
1. Open `mongod.conf`.
2. In the `net` section, change `port`.
3. Save, and restart the service.

```yaml
# mongod.conf
net:
  port: 28555        # any free port, instead of 27017
```
```bash
sudo service mongod restart          # Linux (older init)
# sudo systemctl restart mongod      # Linux with systemd (my addition)
# brew services restart mongodb-community   # macOS Homebrew (my addition)
```
This is only a **small** extra layer ("security by obscurity"). A port scan still finds it, so **never rely on it alone**.

### 2. Limit network exposure (bindIp)
- If `mongod` listens on **all** network interfaces, anyone who can reach the machine can try to connect.
- Since MongoDB 3.6, the default is already **localhost only**; it is often opened up by mistake with `bindIp: 0.0.0.0`. (my addition)
- Bind to localhost unless other machines really need access:

```yaml
# mongod.conf
net:
  bindIp: 127.0.0.1
```
Or on the command line:
```bash
mongod --bind_ip localhost
# allow localhost AND one private app-server address
mongod --bind_ip localhost,10.0.0.25
```

You can check what your running server uses (read-only) (my addition):
```javascript
const net = db.serverCmdLineOpts().parsed.net || {};
print("bindIp: " + (net.bindIp || "default (localhost)"));
// result: the server's bindIp setting, e.g. bindIp: 127.0.0.1, ::1  (my Homebrew server)
```

### 3. Turn on authentication and RBAC
- MongoDB does **not** enable authentication by default.

Steps:
1. Create an **admin user** with `db.createUser()` (while auth is still off, or via the localhost exception).
2. In `mongod.conf`, set `security.authorization` to `enabled`.
3. Restart `mongod`.
4. Give every user roles with the **least privilege** they need.

(Full walk-through in the next topic.)

### 4. Use TLS/SSL encryption
- By default, data **travelling** between app and server is **not encrypted**; anyone on the network path could read it.

Steps:
1. Get or generate **TLS certificates** (from a CA, or self-signed for tests).
2. Put the certificate paths in `mongod.conf`.
3. Restart.

```yaml
# mongod.conf (modern option names; old names were net.ssl.* — my addition)
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongodb/server.pem     # server certificate + private key
    CAFile: /etc/ssl/mongodb/ca.pem                     # CA that signed client/server certs
```
```bash
# client connects with TLS
mongosh "mongodb://db1.college.test:27017/?tls=true" --tlsCAFile /etc/ssl/mongodb/ca.pem
```
Encryption **at rest** (on disk) is a separate feature: MongoDB Enterprise/Atlas encrypted storage engine, or disk-level encryption. (my addition)

### 5. Firewalls and IP allow-listing
Let only **trusted IP addresses** reach the MongoDB port.
- **UFW** (Ubuntu's simple firewall) — allow the port only from trusted IPs.
- **iptables** — write your own detailed rules.
- **Cloud / Atlas IP access list** — MongoDB-side list of allowed networks.

```bash
# UFW: allow only the app server, deny the rest (my own example)
sudo ufw allow from 10.0.0.25 to any port 27017 proto tcp
sudo ufw deny 27017/tcp

# iptables equivalent
sudo iptables -A INPUT -p tcp -s 10.0.0.25 --dport 27017 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 27017 -j DROP
```

### 6. Keep MongoDB updated
- New releases **patch known security holes**.
- Check the official site for the latest **stable** release.
- Update with your package manager, then **restart**.

```bash
# Ubuntu / Debian (the package is "mongodb-org" for official MongoDB packages — my addition)
sudo apt update && sudo apt install --only-upgrade mongodb-org
# CentOS / RHEL
sudo yum update mongodb-org
# macOS Homebrew (my addition)
brew upgrade mongodb-community
# then restart the service
```

### 7. Turn on audit logging
- Logs show **who did what and when** → helps spot unauthorized access and investigate incidents.

Steps:
1. In `mongod.conf`, set where logs go (`destination`) and the file `path`.
2. Set `logAppend: true`, so a restart **adds** to the file instead of replacing it.
3. **Review** the logs regularly for anything unusual.

```yaml
# mongod.conf — the normal server log
systemLog:
  destination: file
  path: /var/log/mongodb/mongod.log
  logAppend: true
```
Note (my addition): this is the **diagnostic log**. A true **audit log** (a record of every auth event, user change, schema change, ...) is the `auditLog` section, available in **MongoDB Enterprise** and **Atlas** (and in Percona Server for MongoDB):
```yaml
# Enterprise only
auditLog:
  destination: file
  format: JSON
  path: /var/log/mongodb/audit.json
```

## Authentication methods
MongoDB supports **SCRAM-SHA-256**, **X.509 certificates**, and works with **RBAC** for permissions. (LDAP and Kerberos exist in Enterprise — covered in the RBAC topic.)

### SCRAM-SHA-256
- **Password-based**, using a **challenge–response** exchange (the password itself is never sent over the wire).
- The server stores only **salted, hashed** credentials, not the plain password.
- You create users with a **username and password**.
- It is used once authorization is **enabled** in the config (it is the default mechanism).
- The client gives the credentials in the **connection string** (or mongosh options).

```bash
# user in the "college" db, password asked interactively (safer than putting it in the URI)
mongosh "mongodb://127.0.0.1:27017/college?authSource=college&authMechanism=SCRAM-SHA-256" \
        --username nosqlnotes_user_app
```

### X.509 certificate authentication
- Uses **TLS digital certificates** to prove identity, for **clients** and **servers**.
- Needs TLS on in `mongod.conf` with the **server certificate** and **private key** paths.
- A client must show a **valid certificate** to connect.

```bash
# the user name is the certificate's subject; it is created in the special $external database
mongosh "mongodb://db1.college.test:27017/?tls=true&authMechanism=MONGODB-X509" \
        --tlsCertificateKeyFile /etc/ssl/clients/reportApp.pem \
        --tlsCAFile /etc/ssl/mongodb/ca.pem
```
```javascript
// no-run
// creating an X.509 user (needs a real certificate subject)
db.getSiblingDB("$external").createUser({
  user: "CN=reportApp,OU=Apps,O=College,C=IN",
  roles: [{ role: "read", db: "college" }]
});
```

### X.509 server authentication
- The **client checks the server's certificate**, which must be signed by a **trusted CA**.
- This prevents **man-in-the-middle** attacks and connecting to a **fake server**.

### X.509 client authentication
- The **client presents a certificate** when connecting.
- The server **checks it** before allowing access.
- Only **trusted clients** (that hold a valid certificate) get in.

### X.509 member authentication
- Secures traffic **inside** a cluster: replica set members, shards, config servers and `mongos` routers **prove themselves to each other** with certificates.
- Builds **mutual trust**: only verified cluster members can talk to each other.

```yaml
# mongod.conf on every member (my addition)
security:
  clusterAuthMode: x509
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongodb/member.pem
    CAFile: /etc/ssl/mongodb/ca.pem
```
(The simpler alternative for internal auth is a shared **keyFile**: `security.keyFile: /etc/mongodb/keyfile`. — my addition)

### Restrict member source IPs
- Allow-list the IPs of each cluster member (network config and firewall).
- Use **firewall rules or network ACLs** that allow only approved IP ranges.
- Cluster members should only talk to **trusted** sources.
- Block unknown devices from reaching the nodes.

MongoDB can also restrict **where a user may log in from** with `authenticationRestrictions` (my addition):
```javascript
if (db.getUser("nosqlnotes_user_report")) db.dropUser("nosqlnotes_user_report");
db.createUser({
  user: "nosqlnotes_user_report",
  pwd: "test-only-Pass-111",
  roles: [{ role: "read", db: db.getName() }],
  authenticationRestrictions: [{ clientSource: ["10.0.0.0/24"] }]   // may log in only from this subnet
});
printjson(db.getUser("nosqlnotes_user_report", { showAuthenticationRestrictions: true }).authenticationRestrictions);
// result: [ { clientSource: [ '10.0.0.0/24' ] } ]
db.dropUser("nosqlnotes_user_report");
```

### Role-based access control
- Enforces **least privilege**.
- Define roles such as **read-only**, **read-write** and **admin** with exact permissions.
- Give roles according to the person's **job**.
- Limit access to specific **databases, collections and actions**.
- Fewer extra privileges = less damage if an account is stolen.

## SQL ↔ MongoDB (my addition)
| PostgreSQL | MongoDB |
|---|---|
| `listen_addresses` in `postgresql.conf` | `net.bindIp` |
| `pg_hba.conf` (who may connect from where, how) | firewall + `bindIp` + `authenticationRestrictions` |
| `password_encryption = scram-sha-256` | SCRAM-SHA-256 (default) |
| `ssl = on`, `ssl_cert_file` | `net.tls.*` |
| `pgaudit` extension | `auditLog` (Enterprise/Atlas) |

## One line to remember
Security is **layers**: firewall + `bindIp` → **TLS** → **authentication** → **least-privilege roles** → **logs and updates**; changing the port alone is not security.

---
[Section overview](README.md) · [Quick view](notes.md) | [How to Enable Access Control and Authentication](02-how-to-enable-access-control-and-authentication.md) →
