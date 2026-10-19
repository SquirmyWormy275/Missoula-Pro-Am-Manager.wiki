# Getting Started

How to install, initialize, and run your first tournament. For the full operator user guide see [USER_GUIDE.md](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/USER_GUIDE.md) in the repo.

---

## Installation

```bash
# Clone
git clone https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager.git
cd Missoula-Pro-Am-Manager

# Install
pip install -r requirements.txt

# Initialize DB (creates instance/proam.db in dev)
flask db upgrade

# Create the first administrator on the trusted server console
flask auth create-admin

# Run
python app.py
```

Then open `http://localhost:5000`.

If your terminal is one folder above the repo:

```bash
python Missoula-Pro-Am-Manager/app.py
```

---

## First-run bootstrap

For an empty database, run `flask auth create-admin` on the trusted server console after `flask db upgrade`. Enter a username and a password of at least twelve characters at the prompts. The command refuses to create another initial administrator once any user exists.

HTTP `/auth/bootstrap` cannot create accounts. Existing installations keep their administrator credentials; do not rerun setup. See [[Security Maintenance]] for the deployment and portal access notes.

Log in with the admin credentials. You're now at the dashboard.

---

## Create a tournament

1. Click **"New Tournament"** on the dashboard
2. Enter name (default: `Missoula Pro Am`) and year
3. Click **"Create Tournament"**

You land on the tournament detail page. Three phase panels show what to do next.

---

## The three phases

### 1. Before the Show (setup)

Status: `setup`

**College side:**

1. **Import Teams** — upload Excel entry forms. One form per team. The parser handles the flexible column naming and partial-success imports.
2. **Configure events** — toggle OPEN/CLOSED classification, set Championship vs Handicap on eligible events, configure payouts.
3. **Resolve validation issues** — any team flagged `invalid` (missing gender minimums, exceeds max 8) shows fix options on the team detail page.

**Pro side:**

1. **Register pros** — either manual entry OR Excel import from Google Form export OR the enhanced pipeline importer.
2. **Configure pro events** — year-dependent list; toggle per-event; set payouts; Championship/Handicap.
3. **Partner matching** — auto-assign missing partners via `partner_matching` service; review via [[Preflight]].
4. **Gear sharing** — run the parse review at `/pro/gear-sharing/parse-review` to resolve any unresolved partner references.
5. **Pro-Am Relay** — enable the opt-in if hosting the relay; see [[Pro-Am Relay]].

**Both sides:**

1. **Ability rankings** — drag-and-drop pro event category ranks at `/scheduling/<tid>/ability-rankings` (see [[Ability Rankings]]).
2. **[[Virtual Woodboss]] config** — wood species, sizes, relay counts.
3. **[[Preflight]]** — run at `/scheduling/<tid>/preflight` to catch partner-pool issues, heat sync drift, stand capacity problems.
4. **Generate heats** — one click at `/scheduling/<tid>/events` does all college heats + pro heats + college Saturday overflow integration. Async version available for large tournaments.
5. **Build flights** — Saturday only. Drag-and-drop reorder if needed.
6. **Print heat sheets** — per-flight or day-schedule print views.

### 2. Game Day (active)

Set status to `college_active` on Friday morning, `pro_active` on Saturday morning.

- **Score entry** — `/scoring/<tid>/event/<eid>/enter-heat/<hid>` per heat
- **Show Day Dashboard** — `/scheduling/<tid>/show-day` for live ops view
- **Spectator kiosk** — `/portal/kiosk/<tid>` for TV display
- **Finalize events** — as each event completes, finalize to lock scoring, award points/payouts, push to STRATHMARK

### 3. After the Show (completed)

Set status to `completed`.

- **Print reports** — all events, college standings (Bull/Belle/teams), pro payouts
- **Settle payouts** — mark paid via the payout summary toggle
- **ALA report** — generate + email to ALA
- **Backup** — cloud backup triggered from tournament detail

---

## Recommended setup sequence (quick checklist)

1. `[ ]` Create tournament
2. `[ ]` Import all college teams
3. `[ ]` Resolve invalid teams
4. `[ ]` Configure college events (OPEN/CLOSED, handicap)
5. `[ ]` Configure Saturday college overflow priority
6. `[ ]` Register all pros (manual + xlsx)
7. `[ ]` Resolve pro entry review flags
8. `[ ]` Configure pro events
9. `[ ]` Auto-match pro partners
10. `[ ]` Parse + review gear sharing
11. `[ ]` Set up ability rankings
12. `[ ]` Configure Virtual Woodboss
13. `[ ]` Run preflight
14. `[ ]` Generate all heats
15. `[ ]` Build pro flights
16. `[ ]` Assign handicap marks (if any handicap events)
17. `[ ]` Print heat sheets
18. `[ ]` Print [[Virtual Woodboss]] wood count report for the wood crew

---

## Key URLs

| Role | URL |
|---|---|
| Judge/admin back office | `/auth/login` |
| Spectator portal | `/portal/spectator/<tid>/` |
| Competitor portal access | `/portal/competitor/<tid>/access` |
| School captain access | `/school-access` |
| In-app user guide | `/portal/guide` |
| TV kiosk | `/portal/kiosk/<tid>` |
| Show Day Dashboard | `/scheduling/<tid>/show-day` |
| STRATHMARK status | `/strathmark/status` |

---

## Environment variables (optional)

```bash
# STRATHMARK integration (see STRATHMARK Integration page)
STRATHMARK_SUPABASE_URL=...
STRATHMARK_SUPABASE_KEY=...
STRATHMARK_SHOW_NAME="Missoula Pro-Am"
STRATHMARK_OLLAMA_HOST=http://localhost:11434

# SMS notifications (Twilio)
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_FROM_NUMBER=...

# Cloud backup (S3 — falls back to local if unset)
BACKUP_S3_BUCKET=...
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
LOCAL_BACKUP_DIR=instance/backups

# ALA report email (SMTP)
SMTP_HOST=...
SMTP_PORT=...
SMTP_USER=...
SMTP_PASSWORD=...
ALA_EMAIL=...

# Error reporting
SENTRY_DSN=...
```

All are optional. The app runs fully without any external integrations — services detect missing config and gracefully no-op.

---

## Related pages

- [[Tournament Format]] — Understand the two-day structure
- [[User Roles]] — Who can do what
- [[Architecture]] — How the system is put together
