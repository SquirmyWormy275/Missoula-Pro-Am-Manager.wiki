# User Roles

The application uses **Flask-Login** with 7 defined roles. Role-based access is enforced via the `require_judge_for_management_routes` before_request hook in `app.py` — management blueprints (the "back office") are gated to `is_judge` (admin or judge roles); auth and portal routes are public.

---

## The seven roles

| Role | Typical user | Management access | Portal access |
|---|---|---|---|
| `admin` | Tournament director | **Full** — including audit log, user management, bootstrap | All portals |
| `judge` | Head judge, event judges | **Full** management (same as admin minus user CRUD and audit) | All portals |
| `scorer` | Scoring stand operators | Score entry only | Competitor portal |
| `registrar` | Registration desk | Registration + team/competitor CRUD | — |
| `competitor` | Registered athlete | None | Competitor portal (their own data) |
| `spectator` | Public audience | None | Spectator portal (read-only standings) |
| `viewer` | Press, sponsors | None | Read-only spectator portal |

The `is_judge` property on `User` returns `True` for `admin` or `judge`.

---

## Bootstrap flow

The first user is created via `POST /auth/bootstrap`. Once any user exists in the DB, that endpoint **locks itself** — subsequent bootstrap attempts return an error. This prevents a rogue user from taking over a production tournament.

Never remove the bootstrap lock.

---

## Management blueprints (require `is_judge`)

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
- All `auth.*` routes
- All `portal.*` routes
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

Admin only. `/auth/users` — CRUD for user accounts, role assignment, password reset. School captain accounts are managed separately via `/portal/school-access`.

---

## Related pages

- [[Portals]] — Competitor, spectator, and school captain views
- [[Architecture]] — Flask-Login integration and the request hook
