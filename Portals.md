# Portals

Three public-facing portals let competitors, spectators, and school captains interact with tournament data without a back-office login. All under the `/portal/*` prefix, all whitelisted from the management auth hook.

---

## Spectator portal

`/portal/spectator/<tid>/...`

Read-only tournament view for the public audience. Mobile-first with a desktop toggle.

### Views

- **Dashboard** — tournament overview, current status, today's schedule
- **College standings** — Bull, Belle, team standings; **30-second live polling**
- **Pro standings** — per-event results, payout summary (no show-wide totals)
- **Event results** — all events, all positions
- **Relay results** — Pro-Am Relay standings
- **Kiosk mode** (`/portal/kiosk/<tid>`) — 4-panel rotating TV display; 15-second rotation; zero interaction required

Live polling uses `/api/public/tournaments/<tid>/standings-poll` — GET JSON, cache-aware, ETag-based.

### Onboarding

First-time visitors see a dismissible onboarding popup (localStorage-tracked) explaining the standings and live-refresh behavior. Skippable, re-openable from the help icon.

---

## Competitor portal

`/portal/competitor/<tid>/...`

Individual athlete self-service. PIN-gated.

### Access flow

1. Competitor types their name into the search field on `/portal/competitor/<tid>/access`
2. An administrator verifies the person in person and uses **Manage Users → Provision competitor or school PIN** to issue an eight-digit PIN.
3. The competitor enters that PIN to unlock their profile. Public pages cannot create a PIN.
4. Existing PINs remain valid. Older Boolean personal-results sessions must unlock once after 2.14.18; replacing a PIN revokes sessions across both personal portal entry paths.
5. Replacing the PIN revokes earlier portal sessions. The stored credential remains hashed.

### Dashboard (`/portal/competitor/<tid>/<type>/<id>/my-results`)

Shows:

- Events entered (with classification — OPEN/CLOSED for college, paid/unpaid for pro)
- Heat assignments (heat number, stand, flight, run number)
- Personal results (position, points, payout if pro)
- Gear-sharing partners
- SMS opt-in for flight start/complete alerts (via Twilio, graceful no-op if not configured)

Mobile view toggle. Print-friendly layout.

---

## School captain portal

`/portal/school/...`

One PIN-protected account per school per tournament. **One login covers all teams from that school** (UM-A, UM-B, UM-C are all visible to one UM captain login).

### Access flow

1. Captain visits `/school-access`
2. Types their school name (fuzzy-matched against existing teams)
3. An administrator verifies the captain's identity and authority, then issues the school PIN from **Manage Users → Provision competitor or school PIN**.
4. The public claim page verifies the issued PIN; it cannot create an account.
5. Replacement revokes prior sessions. Existing stored PINs continue to work after deployment.

### Dashboard (`/school/dashboard`)

Four tabs:

- **Overview** — all teams from this school, member counts per gender, validation status
- **Teams / Members** — per-team rosters, events entered, partner assignments
- **Schedule** — all heat assignments for all members across all teams
- **Bull & Belle** — current top 5 individuals from this school

Print-friendly PDF export via browser print.

### Data model

`SchoolCaptain` — `(tournament_id, school_name)` unique. Fields: `id`, `pin_hash`, `created_at`. Methods: `has_pin` (property), `set_pin(pin)`, `check_pin(pin)`.

---

## In-app user guide

`/portal/guide` — public, no login required.

Six-role guide with sticky sidebar navigation:

1. Tournament director
2. Judge / scorer
3. Registrar
4. School captain
5. Competitor
6. Spectator

Each section covers:

- What that role can see and do
- Common workflows
- Edge cases and known gaps

The guide is linked from:

- Role-entry landing page
- All three portals' help icons
- Auth login page

---

## First-time onboarding popups

Spectators, pro competitors, and school captains see a role-specific onboarding popup on their **first visit**. Controlled by the `ProAmOnboarding.show/reopen` engine in `static/js/onboarding.js`.

- `localStorage.setItem('onboarded:<role>:<tid>', '1')` marks completion
- Skippable via "Skip" button
- Re-openable from the help icon in portal headers

---

## Offline support

Service worker (`static/sw.js`) + offline queue UI (`static/offline_queue.js`):

- Prepare pages online for the account and tournament before going offline.
- New scores use the shared local queue; original issuer and schedule bindings remain required for replay.
- Logout/account changes retire prepared HTML and hide other accounts' pending scores.
- Pending scores remain on the device for their original account. Sign back in as that account to sync or export them; never clear site data before reconciliation.
- The older IndexedDB queue can be reconciled only for its bound account; unbound entries remain for manual recovery.
- After 2.14.18, prepare offline pages again while online. Existing queued scores are retained.

Served from `/sw.js` (route in `app.py`, not `/static/sw.js`) for proper scope.

---

## Related pages

- [[Security Maintenance]] — PIN issuance, reset, throttling and rollout
- [[User Roles]] — Back-office role definitions
- [[College Competition]] — School captain structure
- [[Scoring and Standings]] — What the standings views show


## Public handicap history (2.14.19)

The public handicap-input API returns completed chopping events and completed
result rows only. Provisional scores, positions, points and payouts remain out
of that historical feed. Staff exports retain their complete operational data;
this publication rule does not rewrite stored results.
