# NABD · Demo Student Registration site

A **demo** student registration page for the NIELIT Ahmedabad dashboard prototype.
It is **not** the official portal ([nielitahmedabad.in](https://nielitahmedabad.in)). It has no passwords and
should only ever be given made-up details.

When a "student" submits an application here, it appears live on the dashboard site
(`https://nxr-s.github.io/NABD/`), which is hosted from a different GitHub account.

```
index.html            the registration page
assets/demo-link.js   sends registrations to the dashboard through the ntfy.sh relay
assets/style.css      shared look with the dashboard
data/courses.json     fallback copy; the page first reads the live list from the dashboard site
data/batches.json     fallback copy
```

## Host it (second GitHub account)

1. Create a **public** repository, `NABD-REGISTRATION` (account souradeepdatt), and upload everything in this folder (including `.nojekyll`).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save.**
3. After about a minute it's live at `https://souradeepdatt.github.io/NABD-REGISTRATION/`.

## Link the two sites

In `assets/demo-link.js`, set **the same three values in this repo and in the dashboard repo**:

```js
dashboardUrl: 'https://nxr-s.github.io/NABD/',
registerUrl:  'https://souradeepdatt.github.io/NABD-REGISTRATION/',
topic:        'nabd-demo-303bb4860f17',   // must be identical in both repos
```

The header shows **Linked to dashboard (relay OK)** when it can reach the relay.
If it shows *Relay unreachable*, the network is blocking ntfy.sh, so try another network or a phone hotspot.

## Using it

1. Pick a course (the same 8 as nielitahmedabad.in, with the next open batch).
2. Enter made-up details, or click **🎲 Fill random demo details**.
3. **Submit application** (or **Only register** to create a "Registered, not applied" entry).
4. Under **My demo applications**, move it along: **seat confirmed** or **Withdraw**. Each step shows up on the dashboard.

## Firebase setup for the live registration link (one time, about 3 minutes)

The two sites share a free **Firebase Realtime Database**: the registration site writes to it and the dashboard listens to it.

1. Open https://console.firebase.google.com and choose **Create a project** (e.g. `nabd-demo`). Analytics can be switched off.
2. In the left menu: **Build → Realtime Database → Create Database**. Location: **Singapore (asia-southeast1)**. Choose **Start in test mode** and click **Enable**.
3. Copy the database URL shown at the top, e.g. `https://nabd-demo-default-rtdb.asia-southeast1.firebasedatabase.app`.
4. Open the **Rules** tab, replace everything with the rules below, and click **Publish**. This opens only the demo folder and keeps the rules from expiring after 30 days:
   ```json
   {
     "rules": {
       ".read": false,
       ".write": false,
       "nabd-demo-303bb4860f17": { ".read": true, ".write": true }
     }
   }
   ```
5. In **both** repos, edit `assets/demo-link.js` and paste the URL:
   `firebaseUrl: 'https://nabd-demo-default-rtdb.asia-southeast1.firebasedatabase.app',`

The registration page header then says **Linked to dashboard (firebase)** and the dashboard's Live activity says
**Registration site linked (firebase)**. To wipe all demo registrations: dashboard → Live activity → *delete all (staff)*,
or delete the `nabd-demo-303bb4860f17` node in the Firebase console.

> Anyone who knows the database URL can read and write the demo folder, so it is for **made-up data only**.
