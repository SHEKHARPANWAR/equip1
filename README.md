# Syrma SGS – Equipment Tracker (v3)

A plain **HTML + CSS + JS** app (no build step, no Node, no React) — ready
to drop straight into a GitHub repo and serve with **GitHub Pages**, or
just open `index.html` after uploading the files to any static host.

This version: mandatory login (Supabase Auth, no public sign-up), every
signed-in user has identical full access (no roles/admin area), document
uploads attached to each machine (manuals, warranty cards, etc.), and
multi-user safe cloud sync. The MTTR/MTBF engine, QR scanning, dashboards,
charts, and exports are unchanged from earlier versions.

## Files

```
index.html             ← markup + script tags for libraries (Chart.js, jsQR, xlsx, qrcode, Supabase)
style.css               ← all styling
script.js                ← all app logic (auth, MTTR/MTBF engine, QR scanning, charts, Supabase sync, document uploads)
supabase-schema.sql      ← run once in Supabase SQL Editor — creates everything, safe to re-run
```

## One-time setup (in order)

### 1. Run the database schema
Open your Supabase project's **SQL Editor** (project `oqjotrbrwjqwdevicmec`)
and run the entire contents of `supabase-schema.sql`. It is safe to run
multiple times.

This creates:

| Table                 | Purpose                                                         |
|------------------------|------------------------------------------------------------------|
| `machines`             | One row per machine (master data + status)                      |
| `breakdown_events`     | One row per failure → repair cycle                                |
| `machine_documents`    | Metadata for files uploaded against a machine                     |
| Storage bucket `machine-documents` | The actual uploaded files (manuals, warranty cards, etc.) |

There are no `profiles`, `audit_logs`, `password_change_requests`, or
`master_list_items` tables in this version — see "What changed" below.

### 2. Create logins for your team
Supabase Auth manages password hashing itself. Creating a login is a
one-time manual step per person, done by whoever administers the
Supabase project:

1. Supabase Dashboard → **Authentication → Users → Add user**
2. Email: anything email-shaped works, e.g. `shekharpanwar@syrmasgs.local`
   (there's no real mailbox involved — it's just an identifier)
3. Set a password
4. Tick **Auto Confirm User** → Create

The person then signs in to the app with whatever you put before the
`@` as their **User ID** (e.g. `shekharpanwar`) and the password you set.
Every signed-in user has the same full access — add as many logins this
way as you need.

There is intentionally no in-app "Sign Up" page or self-service password
reset — accounts are created and managed entirely from the Supabase
dashboard, consistent with this being an internal factory tool.

## Deploy on GitHub Pages

1. Push `index.html`, `style.css`, `script.js` to your repo's root (or a `docs/` folder).
2. Repo → **Settings → Pages** → **Build and deployment → Source** → **Deploy from a branch**.
3. Pick the branch and folder, then **Save**.
4. GitHub gives you a live URL: `https://<your-username>.github.io/<repo-name>/`
5. Open it — login, dashboard, QR scanner (HTTPS required, provided automatically by GitHub Pages), charts, document uploads, and Supabase cloud sync all work as-is.

## What's in this version

- **Mandatory login** — nothing is visible or usable until signing in.
- **Sessions persist** — closing the browser and coming back later keeps you signed in until you explicitly log out.
- **Logging out returns you to the login screen** — the sidebar Logout button signs out of Supabase and shows the sign-in form again immediately.
- **No roles, no admin area** — every signed-in user can see and do everything. There is no separate Admin/Supervisor/Operator distinction, no Requests page, and no Audit Log page.
- **No Master Data / "Setup" page** — Area, Production Line, and Customer dropdown options are no longer a separately editable admin page. They're derived automatically from whatever values already exist on your machines, and grow naturally as you type a new Area/Line/Customer while adding or editing a machine. There's nothing in the UI that can be used to wipe or corrupt shared configuration.
- **Document uploads** — open **Machines → Edit** on any machine to upload a file (manual, warranty card, datasheet, etc.). Uploaded documents are listed right there with a clickable link, and the Machines table shows a file count per machine. Files are stored in Supabase Storage and visible to any signed-in user immediately — no separate viewer or download step needed.
- **No "Reset All Data" or "Load Sample Data"** — still permanently absent from the UI and the code, as in the previous version.
- **Safer multi-user sync** — the sync logic never deletes a cloud row just because it's "missing" from the current browser's local copy. Deletes are only ever explicit (you click Delete).

## Cloud data (Supabase)

Connection details are already set inside `script.js`
(`SUPABASE_URL` / `SUPABASE_KEY` near the top of the Supabase section,
pointing at project `oqjotrbrwjqwdevicmec`). The Supabase **publishable**
key is safe to ship in client-side code — access control is enforced by
the Row Level Security policies in the schema (every table and the
document storage bucket require a signed-in Supabase Auth user to write;
reading uploaded documents is public so links work directly in the
browser, similar to how a shared drive link would work).

If Supabase is ever unreachable, the app falls back to a local browser
cache so the UI doesn't go blank — but write actions (adding a machine,
recording a failure/repair, uploading a document) need connectivity to
actually save to the shared database.

## Notes

- QR camera scanning requires the page to be served over **HTTPS** — GitHub Pages does this by default.
- No `.env`, no API keys to manage at build time.
- If you ever want roles or an audit trail back, those are straightforward to re-add as a future iteration — they were removed in this version specifically because you asked for a simpler, single-tier app.
