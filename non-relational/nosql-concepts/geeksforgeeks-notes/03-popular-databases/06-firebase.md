# Firebase
> Part of **Popular NoSQL Databases** (GeeksforGeeks NoSQL tutorial, section 3). Notes are in my own words.

**Firebase** is Google's **Backend-as-a-Service (BaaS)**. It gives web and mobile apps a ready backend, so you do not build or run servers yourself.

Core services:
| Service | What it does |
|---|---|
| **Realtime Database** | a NoSQL **JSON tree** that **syncs live** to all connected clients |
| **Cloud Firestore** | a scalable NoSQL **document database** (collections → documents) |
| **Authentication** | sign-in with email/password, Google, phone OTP and more |
| **Cloud Functions** | server-side code that runs **in response to events** |
| **Cloud Messaging (FCM)** | **push notifications** across Android, iOS and web |
| **Hosting** | fast, secure web hosting with **SSL built in** |

```text
Firestore data model (my addition)
  collection "students"
     document "S1"  { name: "Asha", city: "Pune" }
         subcollection "marks"
             document "DBMS"  { score: 82 }
     document "S2"  { name: "Ravi", city: "Delhi" }
```

## Setting up Firebase
1. **Create a project** in the **Firebase Console**: give it a name and follow the wizard. Google Analytics is **optional**.
2. **Add the SDK** for your platform (**Web**, **Android** or **iOS**). For the web, the page uses the old **v8** script tags for the app and Firestore.
3. **Initialise** Firebase with your project's **config object** (API key, auth domain, project id, storage bucket, messaging sender id, app id).
4. **Use the services**: Authentication, Firestore, Storage, Cloud Functions and so on.

(my addition) The page's code uses **SDK v8** (the "namespaced" `firebase.firestore()` style). Current projects use the **modular SDK (v9+)**, which imports only what you use. Below is my own example in the modular style.

```javascript
// no-run (browser/Node app code, needs the "firebase" npm package and a real project)
import { initializeApp } from "firebase/app";
import { getFirestore, collection, addDoc } from "firebase/firestore";

const app = initializeApp({
  apiKey: "<your-api-key>",
  authDomain: "<project>.firebaseapp.com",
  projectId: "<project>",
  storageBucket: "<project>.appspot.com",
  messagingSenderId: "<sender-id>",
  appId: "<app-id>"
});

const db = getFirestore(app);
try {
  const ref = await addDoc(collection(db, "students"), { name: "Neha", email: "neha@example.com" });
  console.log("Saved with id:", ref.id);
} catch (err) {
  console.error("Save failed:", err);
}
```

## A complete web example (Auth + Firestore)
The page builds one HTML page that loads the app, auth and Firestore scripts, then: sets the config, initialises Firebase, **adds a user document**, and **signs in** with email and password, logging success or errors. My own version:

```html
<!-- no-run (needs a real Firebase project) -->
<!DOCTYPE html>
<html>
<head><title>Firebase demo</title></head>
<body>
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
  import { getFirestore, collection, addDoc } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";
  import { getAuth, signInWithEmailAndPassword } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";

  const app = initializeApp({ apiKey: "<your-api-key>", projectId: "<project>", appId: "<app-id>" });

  // 1. write a document
  addDoc(collection(getFirestore(app), "students"), { name: "Karan", city: "Jaipur" })
    .then(r => console.log("doc id", r.id))
    .catch(e => console.error(e));

  // 2. sign in (the user types these; never hard-code real credentials)
  const email = prompt("Email"), password = prompt("Password");
  signInWithEmailAndPassword(getAuth(app), email, password)
    .then(c => console.log("signed in as", c.user.email))
    .catch(e => console.error("sign-in failed", e.code));
</script>
</body>
</html>
```

(my addition) The Firebase **API key is not a secret** (it only identifies the project). Real protection comes from **Security Rules**, which decide who may read or write each path.

## Firebase architecture
- **Backend-as-a-Service**: backend features come as **APIs**; there are **no servers** for you to manage.
- **Event-driven**: events (a new user, a new document) can **trigger Cloud Functions** automatically.
- **Real-time sync**: a change reaches **all connected clients instantly**.
- Runs on **Google Cloud** and is **serverless**.

```text
  Android / iOS / Web clients
         |   live sync (websocket)
         v
  +-----------------------------------------------+
  |  Firebase (on Google Cloud)                   |
  |  Auth   Firestore / Realtime DB   Storage     |
  |              | onCreate event                 |
  |              v                                |
  |        Cloud Functions  --> FCM push          |
  +-----------------------------------------------+
```

## Advantages
1. **Serverless**: nothing to manage or scale by hand.
2. **Simpler development**: auth, databases, storage, hosting and functions are built in.
3. **Real-time sync** across all devices.
4. **Cross-platform**: one API for Android, iOS and web.
5. **Built-in security**: authentication plus **security rules**.
6. **Automatic scaling** with traffic.

## Use cases
- **Social and chat apps**: real-time messages and notifications.
- **Collaborative apps**: live editing, shared data.
- **E-commerce**: user accounts, product catalogues, orders.
- **Games**: backend services, analytics and performance monitoring.

### Real-time sync, compared with MongoDB change streams (my addition)
Firestore's `onSnapshot` pushes changes to clients. The MongoDB equivalent on the server side is a **change stream** (needs a replica set):

```javascript
// replset
db.messages.drop()
db.createCollection("messages")
const cs = db.messages.watch([], { maxAwaitTimeMS: 1000 })

db.messages.insertOne({ _id: 1, from: "Asha", text: "Class at 10?" })
db.messages.insertOne({ _id: 2, from: "Ravi", text: "Yes, room 204" })

const seen = []
while (seen.length < 2) {
  const ev = cs.tryNext()
  if (ev) seen.push(ev.operationType + " " + ev.fullDocument.from)
}
cs.close()
printjson(seen)
// result: [ 'insert Asha', 'insert Ravi' ]
```

**One line to remember:** Firebase is a serverless Google backend whose NoSQL databases (Firestore, Realtime Database) sync data live to every client.

---
← [Neo4j](05-neo4j.md) | [Section overview](README.md) · [Quick view](notes.md) | [Top NoSQL Databases for Data Science](07-top-nosql-databases-for-data-science.md) →
