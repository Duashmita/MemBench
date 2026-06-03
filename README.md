# Memory Benchmarks — 6-Week Study Guide

A two-person study guide for working through the canonical memory-benchmark literature, with live progress sync between you and a partner.

## Quick start (local-only, no setup)

1. Open `index.html` in a browser.
2. Pick your role (Person A or B).
3. Start Week 1.

Your progress saves locally. The other person can do the same on their machine, but you won't see each other's progress until you set up sync.

## Live sync setup (5 minutes, free, Firebase)

To see each other's progress, notes, and cross-check answers in real time:

### 1. Create a Firebase project

- Go to https://console.firebase.google.com
- Click **Add project**, name it anything (e.g. `memory-study`).
- Skip Google Analytics (not needed).

### 2. Enable Realtime Database

- In the left sidebar, click **Build → Realtime Database**.
- Click **Create database**.
- Pick a region near you.
- Choose **Start in test mode** (allows read/write for 30 days — fine for a 6-week study).
- Click **Enable**.

### 3. Add a web app & copy config

- Project Overview → click the **`</>` web icon** to "Add app".
- Name it anything. **Do NOT** enable Firebase Hosting.
- Copy the `firebaseConfig` object it shows you.

### 4. Paste config into `index.html`

Open `index.html`, find this near the top of the first `<script type="module">` block:

```js
const firebaseConfig = {
  apiKey: "",
  authDomain: "",
  databaseURL: "",
  ...
};
```

Replace with the object Firebase gave you. Make sure `databaseURL` is included — if Firebase didn't show one, find it in **Realtime Database → Data tab** (the URL at the top, like `https://your-project-default-rtdb.firebaseio.com`).

### 5. Tighten security rules (optional but recommended)

Default test-mode rules expire in 30 days. To keep things working without auth, paste this into **Realtime Database → Rules**:

```json
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

This is fine for a 2-person low-stakes study group — your room code acts as a soft password. Don't put anything sensitive in there.

### 6. Pick a shared room code

- Both you and your partner open the page.
- Type the **same room code** into the Room field (e.g. `ash-friend-2026`).
- That's it. Tasks, notes, and answers now sync live.

## Deploy to GitHub Pages

1. Push `index.html` and `README.md` to a new GitHub repo (public or private).
2. Repo **Settings → Pages → Source: Deploy from a branch → main / root**.
3. Wait ~1 minute. Site goes live at `https://<your-username>.github.io/<repo-name>/`.
4. Share that URL with your partner.

That's the whole deployment. No build step.

## How the study guide works

- **6 weeks, ~1 hour solo prep + ~45 min meeting each.**
- **Two tracks per week** — you and your partner split the reading so you cover more ground without each of you reading everything.
- **Each task has WHY (ROI) and CONFIRM (deliverable)** so you know what to put in your notes to prove you actually did it.
- **Cross-check questions** at the end of each week. Both answer independently; click Reveal to compare and discuss disagreements.
- **Shared discussion section** is the meeting agenda — 5–6 questions to work through together.

## File layout

```
/
├── index.html      # The entire app — HTML, CSS, JS, content
└── README.md       # This file
```

That's it. Single-file webapp.

## Troubleshooting

- **"Local only" badge stuck:** Firebase config is empty or `databaseURL` missing.
- **"Sync error":** open browser console (Cmd+Opt+J), check for Firebase permission or URL errors. Likely your security rules are too restrictive or the room path doesn't match.
- **Friend can't see my updates:** confirm both browsers show the same room code and the green "Synced" badge.
- **Cross-check answers showing as blinded forever:** the friend hasn't typed anything yet, OR they haven't selected the right role (A vs B).

## Customizing

All week content lives in the `WEEKS` array near the top of the `<script>` block in `index.html`. Each week is a plain JS object — edit the text, add tasks, tweak motivations. No build step, just save and reload.
