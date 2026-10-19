# User Roles

The application uses **Flask-Login** with 7 defined roles. Role-based access is enforced via the `require_judge_for_management_routes` before_request hook in `app.py` — management blueprints use explicit role capabilities; sensitive money changes have additional checks. Auth and portal entry routes remain public and enforce their own credential checks.

---

## The seven roles

| Role | Typical user | Management access | Portal access |
|---|---|---|---|
| `admin` | Tournament director | **Full** — including audit log, user management and portal PIN issuance | All portals |
| `judge` | Head judge, event judges | Registration, scheduling, scoring, reports, fee handling and payout configuration; administrator-only controls stay restricted | PIN-protected personal portals |
| `scorer` | Scoring stand operators | Score entry, scheduling and reports; no fee or payout changes | PIN-protected personal portals |
| `registrar` | Registration desk | Registration, team/competitor CRUD, entry fees and payment tracking | PIN-protected personal portals |
| `competitor` | Registered athlete | None | Competitor portal (their own data) |
| `spectator` | Public audience | None | Spectator portal (read-only standings) |
| `viewer` | Press, sponsors | None | Read-only spectator portal |

The `is_judge` property on `User` returns `True` for `admin` or `judge`.

---

## Bootstrap flow

The first administrator is created from the trusted server console with `flask auth create-admin` after `flask db upgrade`. The command requires an empty user table. HTTP bootstrap cannot create accounts. Existing installations retain their administrator credentials.

See [[Security Maintenance]] for setup, portal PIN issuance and the active-account checks.

---

## Management blueprints (role capabilities)

Listed in the `MANAGEMENT_BLUEPRINTS` set in `app.py`. The `require_judge_for_management_routes` before_request hook redirects unauthenticated requests to `/auth/login?next=...`.

Current members:

- `main` (tournament CRUD)
- `registration`
- `scheduling`
- `scoring`
- `reporting`
- `proam_relay`
- `partnered_axe`
- `validation`
- `import_pro`
- `woodboss`
- `strathmark` (status page)

When adding a new management blueprint, **add its name to `MANAGEMENT_BLUEPRINTS`** or it will be publicly accessible.

---

## Public routes (whitelist)

Always accessible without login:

- Static files
- `main.index` (landing page)
- `main.set_language` (i18n toggle)
- Authentication and portal entry pages; protected auth/portal actions enforce their own role or PIN checks
- `/sw.js` service worker

---

## Audit trail

Every sensitive action — role changes, tournament deletes, user deletes, payout edits, finalization, undo, repair — writes an immutable row to `AuditLog` via `services/audit.py`.

Admin-only viewer: `/auth/audit` with pagination and per-column filtering.

---

## Role-entry landing page

`templates/role_entry.html` — the unauthenticated landing page presents three doors:

1. **Judge** — redirects to `/auth/login`
2. **Competitor** — redirects to competitor portal access
3. **Spectator** — redirects to spectator portal

Design review (V2.6.0) refined this with staggered card-enter animations, 44px minimum touch targets, and `prefers-reduced-motion` support.

---

## User management

Admin only. `/auth/users` — CRUD for user accounts, role assignment, password reset. Use **Provision competitor or school PIN** for the selected tournament after verifying identity and authority. Public school/competitor routes only verify PINs. Team validation overrides require a judge or administrator and an audited reason; registrars cannot apply or remove them.

---

## Related pages

- [[Portals]] — Competitor, spectator, and school captain views
- [[Architecture]] — Flask-Login integration and the request hook

## Money and offline accounts

Entry-fee changes require admin, judge or registrar. Payout configuration requires admin or judge; settlement toggles remain admin-only. Offline queues belong to the account that recorded the scores. Logging out retains those scores for that account and invalidates prepared pages. See [[Security Maintenance]] before preparing devices for an event.


## Tournament assignments (2.14.19)

A staff account assigned to a tournament can access management pages and actions
only for that tournament, within its role. A null assignment remains global.
The same boundary is checked before shadow requests are signed or sent. Existing
assignments and roles are preserved. Relay payout editing, like other payout
configuration, requires a judge or administrator; scorers may read the amounts.
