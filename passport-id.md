# App Passport (one ID for all apps)

One place for: who you are, how you sign in, where things are saved.
Every app follows this. If an app is different, write why under "Differences".

---

## 1. The idea

- One **ID** (e.g. `DF123456`) = your passport
- Just for **Darren** (each person's passport would sit in their own Drive anyway)
- **Same sign-in** on every app: Google + 6-digit passcode
- **10 backup codes** to get back in if locked out
- **Same login steps** on every app, but each app keeps **its own look**
- Drive folder per ID, with one folder per app inside

Why: stop re-explaining sign-in to every app. Build it once, copy it everywhere.

---

## 2. Two places (each has one job)

| Place | Holds | Why |
|---|---|---|
| **Google Drive** `App data - DON'T DELETE/DF123456/` | `passport.json` (ID, name, email, scrambled passcode + backup codes) and app data | Yours, free, protected by your Google login |
| **GitHub** (this repo) | Shared Passport code + instructions | One master copy |

**No Firebase.** An app that needs it for its own stuff (like FT) keeps its own.

**API keys are out of scope.** They stay in each app's Cloudflare Worker, as now.

**Rules:** no API keys in Drive. Passcodes only ever **scrambled**. Drive holds data, never code.

**The hidden key** 🔑
- One random key per passport. It locks private stuff (TaskNotes Secrets, WMM backups).
- `passport.json` only holds **locked copies** of it: one opened by the passcode, one by each backup code.
- The plain key is never saved. It's in memory only while unlocked with the passcode.
- Fingerprint opens the app, but private stuff still asks for the passcode.
- Reset with Google = a **new** key (old private stuff can't be opened).

The phone keeps a copy of the passport, so the lock screen is fast and works offline.

---

## 3. Drive folders

Everything sits in **one** top folder:

```
App data - DON'T DELETE/
  DF123456/
    passport.json   ← the passport
    WMM/
    FT/
    Todo/
```

Use the Google account that has your Drive and Sheets.

---

## 4. Sign in (same steps on every app)

**First time (any app):**
1. Sign in with Google (this picks the account and the Drive)
2. Type full name + make a 6-digit passcode
3. Save your 10 backup codes
4. "Turn on fingerprint?" → Yes (optional)

**Every time after:** lock screen → fingerprint 👆, or type the 6-digit passcode.

**Fingerprint (built into Passport, not each app):**
- Uses the phone's own fingerprint / face unlock (passkeys / WebAuthn)
- The fingerprint never leaves the phone; the app only gets "yes, it's them"
- Linked to one phone + one app's web address, so turn it on once per app, per phone
- Passcode always works as the fallback

**Second app / new phone:** sign in with Google, Passport finds `passport.json` in Drive, "Welcome back". No sign-up again.

**Locked out:**
1. Forgot passcode → use 1 of 10 backup codes (each works once)
2. No backup codes left → **Reset with Google** (sign in again with the same Google account, make a new passcode)

---

## 5. Look: same steps, own theme

Every login screen has the same parts:

- **App section** (each app fills this in): logo, app name, tagline
- Welcome back + first name (the ID stays hidden: it links apps behind the scenes)
- 6-digit passcode (or fingerprint button)
- "Forgot? Use a backup code"
- Main button (each app writes its own text)
- "Saves to Drive: DF123456 / app"
- "Use another Google account"

Each app's **Settings** page shows: "Your passport: DF123456".

Each app has a `theme.json` holding its logo, colours, font and button text.

| App | Colours | Logo | Button |
|---|---|---|---|
| WMM | dark green, teal button | £ magnifier | Open my money |
| FT | black, mint | fridge | Open my fridge |
| TaskNotes | navy, blue | "TN" | Open my notes |

Mock: https://claude.ai/artifact/CA6YdkBh7zcfVAgyzxiZRW

---

## 6. How an app gets Passport

This repo is the **master copy**. Never delete it.

In an app, say: **"Add Passport ID from Passport-ID"**. Claude follows [PASSPORT.md](PASSPORT.md) and adds:

```
passport/
  passport.js     ← shared code, copied from here
  theme.json      ← this app's logo + colours
  PASSPORT.md     ← "this app uses Passport vX, update from passport-id"
```

Each app keeps its **own copy**, so it doesn't need this repo to run.

---

## 7. Updates (choice: copy + version number, one chat)

- This repo has a version: **v1, v2 …**
- Each app records which version it has in `PASSPORT.md`
- One Claude chat with all app repos added. Darren says: **"update Passport in all apps"**
- Claude copies the new version into each app repo and pushes
- The apps run on **GitHub Pages**, so the push makes them live. No bot needed.
- Why copy, not a live link: each app is updated on purpose, so one bad change doesn't silently hit every app.

---

## 8. Safety rules

- No API keys in Drive, in the page, or in GitHub
- No DOB in the ID (not needed)
- No real personal data in public repos
- Passcodes + backup codes stored scrambled only
- **Lock for 5 minutes after 5 wrong passcode tries** (makes a short code safe)
- Google login is the real lock. The passcode guards the screen on your phone.
- Passport only gets `drive.file`: it sees the files it made, nothing else in Drive

---

## 9. Why Drive, not Firebase

- It's just Darren, so no shared server is needed
- Google sign-in already protects Drive
- One less thing to set up, pay for or keep safe
- Trade-off: the 5-tries lock is per phone (Google login still guards Drive)

One-time setup: a Google client ID. See [SETUP.md](SETUP.md).

How an app adds it: [PASSPORT.md](PASSPORT.md).

---

## 10. Apps

| App | Login now | Data now | Moves to passport? |
|---|---|---|---|
| WMM Lite | **Passport v0.4.1** ✅ | phone + Drive backup | done (v0.78 live + demo, default Every time) |
| FT (Food-Tracker) | Google (Firebase) | Firestore | yes (closest already) |
| TaskNotes (`tasknotes-mcp`) | **Passport v0.4.1** ✅ | Sheet in DF/Todo | done (v2.02 live, default 7 days; /old/ look keeps v0.3.3) |

---

## 11. v0.4 plan (not built yet)

### a. Security levels (per app) ✅ built (v0.4.1)

| Level | What happens | Good for |
|---|---|---|
| 🟢 **Open** | No lock screen. Google sign-in once, then it just opens | Food Tracker |
| 🟡 **Remember me** | Unlock once, device stays unlocked for 7 days | TaskNotes, everyday apps |
| 🔴 **Locked** | Fingerprint or passcode every time (like now) | Secrets |

- Each app has a **default** level in its `theme.json` (e.g. WMM = 🔴, FT = 🟢)
- The **user** can change it per app in Passport settings (e.g. Darren's WMM = 🟡)

### b. "Remember me" token ✅ built (v0.4.1)

- After unlocking, the device saves a **token** that lasts **7 days** (fixed)
- Each time the app opens: token still in date → straight in
- **Lock now** and **Sign out** delete the token straight away

### c. Private stuff always asks (hard rule)

- The **hidden key** is never kept for days. Not in the token, not anywhere
- Whatever the level, private stuff (TaskNotes Secrets, opening WMM backups) **always** asks for passcode or fingerprint
- The **app** says what is private. **Passport** does the asking and the locking (one safe way for every app)

### d. Lock all devices 🚨

- Button in Passport settings: **Lock all devices**
- Writes a "locked from" time stamp into `passport.json` in Drive
- Every app checks it when it opens. Token older than the stamp → locked
- Needs the device to be **online** to see the stamp. Fine, because private stuff needs Drive anyway
- Backup if a phone is stolen: sign that phone out at myaccount.google.com (cuts Drive at once)
- Can be pressed from **any** device: open any app, sign in, Settings → Lock all devices
- Optional: "Change your passcode too?" → old passcode stops working on the lost phone

**Getting back in after Lock all** (on each device):
1. Open any app → lock screen
2. Sign in with **Google** again
3. Type the **passcode** (fingerprint not accepted for this one)
4. New token → back to normal on that device

### e. Own number pad for the passcode 🔢 ✅ built (v0.4.0)

- Big on-screen buttons 1–9, 0, ⌫ and 👆 fingerprint, like a phone lock screen
- **No text box**, so the phone can't pop up saved passwords. Ever
- Typing numbers on a laptop keyboard still works
- 6 dots fill in. Wrong code shakes + "X tries left"
- Google sign-in is unchanged (saved passwords still fine there)
- Mock: [mocks/pin-pad.html](mocks/pin-pad.html) (try 123456)

### Build order

1. Number pad ✅ v0.4.0 (lock screen, setup, new passcode, "type your passcode")
2. Security levels + Remember me token ✅ v0.4.1 (Settings → "Ask for passcode": Open | 7 days | Every time)
3. Lock all devices (add the stamp field to `passport.json` in step 2, so no app needs changing again)

## ✅ To-do next time (Darren, 28 Nov: "leave as a to-do list")

1. **Lock all devices** (plan 11d). The token already checks `lockAllAt`, so only these are left:
   - Settings button "Lock all devices" → writes `lockAllAt` into passport.json → Drive
   - Each app pulls passport.json when it opens (online) and locks if its token is older
   - Back in = Google sign-in + passcode (not fingerprint)
   - Optional: "Change your passcode too?"
   - "Open" apps should lock too after Lock all
2. **TaskNotes Secrets** has its own passcode box → may still pop up saved passwords. Use the number pad there too
3. **WMM fingerprint bug**: phone says "No passkeys available" when this device never made the passkey (WMM CLAUDE.md issue list)
4. **TaskNotes old look** (`/old/`) still has Passport v0.3.3 (old passcode box). Update or retire it
5. **Food Tracker**: not on Passport yet (theme default = Open)

Note: the lockout is **5 minutes** on the real apps. The 30 seconds seen in testing was pretend mode only.

## Differences (write here if an app breaks a rule, and why)

- **WMM (Where's My Money Lite, v0.67 live + demo)**
  - Backups must save after a **fingerprint** unlock (no hidden key then). So WMM locks each backup with a *public* key
    (can lock, can't open); its private key is stored locked by the hidden key. Opening still needs the passcode.
  - After the passcode, WMM keeps **its own derived key** (not the hidden key) in sessionStorage for that tab, because WMM
    reloads the page after every change. Gone on Lock now, the 5-minute lock, Sign out, or closing the tab.
  - Old WMM backups (before Passport) still open with the **old WMM passcode**; WMM's old master key is kept, locked by the hidden key.
  - theme.json logo is an `<img>` (the Lite icon) inside `"type": "svg"` (ui.js puts the value in as HTML).
  - WMM's own Google sign-in for Drive is still there as a fallback; with a passport it uses the passport's Google account.

---

## Open questions

- ID format: `DF` + 6 numbers? (`DF` for everyone, or each person's initials?)
- v0.4: should a 🟡 app act 🔴 on a new device until it's been unlocked once?

## Decided

- Just Darren, passport lives in Drive, no Firebase
- Google accounts: **df.ai.lab.hq@gmail.com = demos/testing**, **darrenfawcett1980@gmail.com = real use**. Each gets its own passport.
- ONE Google key for every app (project "Wheres My Money Lite"), so all apps see the same Drive files
- Google sign-in links everything (no separate username)
- API keys out of scope (stay in Cloudflare)
- Each app keeps its own look; login steps are the same
- Updates: copy + version number, pushed from one chat (apps run on GitHub Pages)
- Fingerprint login is part of Passport (every app gets it the same way)
- v0.4: 3 security levels, app sets the default, user can change it
- v0.4: hidden key never kept for days; Passport (not the app) guards private stuff
- v0.4: Lock all devices via a stamp in `passport.json`; back in with Google + passcode
- v0.4: Remember me is a fixed 7 days
- v0.4: own number pad for the passcode (no keyboard, no saved-password pop-ups)

## Change log

- 1 Nov 2026: first version (written in app-assistant)
- 1 Nov 2026: moved here to its own repo
- 1 Nov 2026: Google sign-in, open to anyone, per-app themes, how apps get it, updates
- 1 Nov 2026: fingerprint login added
- 1 Nov 2026: ID hidden on login, shown in Settings only
- 2 Nov 2026: Drive instead of Firebase, just Darren, Reset with Google, v0.2 built
- 2 Nov 2026: switched to WMM's Google key, so every app shares one key
- 2 Nov 2026: hidden key added (v0.3)
- 2 Nov 2026: v0.3.1 (change passcode, back to app); TaskNotes is the first app with Passport
- 2 Nov 2026: one top folder "App data - DON'T DELETE" holds the ID folder and all app data
- 2 Nov 2026: v0.3.2 lock screen shows the full Drive path; v0.3.3 Sign out button
- 2-3 Nov 2026: v0.3.4 sign out keeps the Drive permission; v0.3.5 settings on one screen
- 8 Nov 2026: v0.3.5 merged to main. WMM Lite v0.67 (Passport lock, live + demo) merged to main. WMM tests all pass (124 node + 275 browser)
- 28 Nov 2026: v0.4 plan: security levels, Remember me token, Lock all devices, own number pad (mock in `mocks/`)
- 28 Nov 2026: v0.4.0 built: number pad on every passcode screen (no text box, no saved-password pop-ups). Theme `button` text no longer shown on the lock screen
- 28 Nov 2026: lockout message reads "Locked: too many wrong tries…". v0.4.0 copied into WMM Lite (v0.76) and TaskNotes (v2.01), both live
- 28 Nov 2026: v0.4.1 built: security levels. theme.json "security" = default; Settings picker saved in passport.json (`levels`), so every device follows. 7-day token in localStorage `passport-remember-<app>` (email, at, exp), never the hidden key. Lock now / Sign out delete it. Token checks `lockAllAt` ready for Lock all devices. "Open" hides Lock now
- 28 Nov 2026: v0.4.1 copied into WMM (v0.78: 5-min idle lock only on Every time) and TaskNotes (v2.02: default 7 days, old stay-open-forever removed). Both live
