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

1. Create a **public** repository, e.g. `nabd-registration`, and upload everything in this folder (including `.nojekyll`).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save.**
3. After about a minute it's live at `https://<second-account>.github.io/nabd-registration/`.

## Link the two sites

In `assets/demo-link.js`, set **the same three values in this repo and in the dashboard repo**:

```js
dashboardUrl: 'https://nxr-s.github.io/NABD/',
registerUrl:  'https://<second-account>.github.io/nabd-registration/',
topic:        'nabd-demo-303bb4860f17',   // must be identical in both repos
```

The header shows **Linked to dashboard (relay OK)** when it can reach the relay.
If it shows *Relay unreachable*, the network is blocking ntfy.sh, so try another network or a phone hotspot.

## Using it

1. Pick a course (the same 8 as nielitahmedabad.in, with the next open batch).
2. Enter made-up details, or click **🎲 Fill random demo details**.
3. **Submit application** (or **Only register** to create a "Registered, not applied" entry).
4. Under **My demo applications**, move it along: **seat confirmed** or **Withdraw**. Each step shows up on the dashboard.
