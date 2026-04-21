# Architecture

How the Missoula Pro-Am Manager is put together. For the full design rulebook see [CLAUDE.md](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/CLAUDE.md); for flight-specific algorithm details see [FlightLogic.md](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/FlightLogic.md).

---

## Tech stack

| Component | Technology |
|---|---|
| Backend | **Python 3.10+** · Flask 3.0 |
| Database | **PostgreSQL** (Railway production) · SQLite (dev only) |
| ORM | Flask-SQLAlchemy 3.1 / SQLAlchemy 2.0 |
| Migrations | **Flask-Migrate 4.0.7 (Alembic)** — exclusive schema control |
| Forms / CSRF | Flask-WTF 1.2.2 (CSRFProtect active everywhere) |
| Auth | Flask-Login — 7 roles, before_request hook |
| Frontend | Jinja2 + Bootstrap 5 + vanilla JS + SortableJS |
| Excel I/O | pandas 2.1, openpyxl 3.1 |
| Deployment | **Railway** — auto-deploy on push to `main` |
| Design system | STRATHEX (`static/css/theme.css`) — dark theme, fire palette |

---

## Application factory

`app.py` contains **only** `create_app()`. It:

1. Loads config
2. Initializes the DB (`database.init_db()`)
3. Registers blueprints with their URL prefixes
4. Attaches the Flask-Login manager
5. Wires the `require_judge_for_management_routes` before_request hook
6. Initializes `CSRFProtect`
7. Injects `strings.NAV` and `strings.COMPETITION` into all templates via a context processor
8. Wires Northern Arapaho (arp) i18n via an `after_request` hook
9. Initializes the write-rate limiter (`_init_write_limiter(app)`)

No routes or DB logic live in `app.py`.

---

## Project structure

```
app.py                  # Application factory only
config.py               # Config constants + event catalog + stand configs
database.py             # SQLAlchemy db object + init_db()
strings.py              # Centralized UI text (NAV, COMPETITION, FLASH dicts)

models/                 # SQLAlchemy ORM models
    tournament.py       # Tournament — root entity
    team.py             # Team (college only)
    competitor.py       # CollegeCompetitor, ProCompetitor
    event.py            # Event, EventResult
    heat.py             # Heat, HeatAssignment, Flight
    user.py             # User — 7 roles
    audit_log.py        # AuditLog — immutable trail
    school_captain.py   # SchoolCaptain — per-school PIN account
    wood_config.py      # WoodConfig — Virtual Woodboss per-tournament config
    pro_event_rank.py   # ProEventRank — per-competitor ability rank
    payout_template.py  # PayoutTemplate — reusable payout configs

routes/                 # Flask blueprints
    main.py             # Dashboard, tournament CRUD
    registration.py     # College Excel import + pro manual/xlsx entry
    scheduling/         # Package — events, heats, flights, heat sheets
    scoring.py          # Heat result entry, position calc, payouts
    reporting.py        # Standings, event results, payout summary
    proam_relay.py      # Pro-Am Relay lottery + results
    partnered_axe.py    # Partnered Axe Throw prelims/finals
    validation.py       # Data integrity checks
    import_routes.py    # Pro xlsx upload → review → confirm
    auth.py             # Login, logout, bootstrap, user management
    portal.py           # Spectator + competitor + school captain portals
    api.py              # Public read-only REST API (/api/public + /api/v1)
    woodboss.py         # Virtual Woodboss (+ HMAC share public blueprint)
    strathmark.py       # STRATHMARK sync status page

services/               # Business logic — no Flask context
    excel_io.py         # College entry form import
    heat_generator.py   # Snake-draft heat generation
    flight_builder.py   # Greedy flight scheduling (+ FlightBuilder class)
    point_calculator.py # College placement points
    birling_bracket.py  # Double-elim bracket
    proam_relay.py      # ProAmRelay state machine
    partnered_axe.py    # PartneredAxeThrow state machine
    validation.py       # TeamValidator, CompetitorValidator, HeatValidator
    pro_entry_importer.py    # Basic xlsx parse + review flags
    registration_import.py   # Enhanced pipeline (dirty-file, fuzzy, cross-validation)
    audit.py            # log_action() helper
    background_jobs.py  # Thread-pool executor for async tasks
    report_cache.py     # In-memory TTL cache
    cache_invalidation.py    # invalidate_tournament_caches()
    upload_security.py  # Magic-byte validation, UUID filenames
    logging_setup.py    # JSON structured logs + Sentry SDK
    sms_notify.py       # Twilio SMS (graceful no-op)
    backup.py           # S3 or local SQLite backup
    woodboss.py         # Virtual Woodboss math
    handicap_export.py  # Chopping-event Excel export
    partner_matching.py # Auto-partner assignment
    preflight.py        # Pre-scheduling validation
    gear_sharing.py     # Parse/match/audit, bidirectional sync
    schedule_builder.py # Day schedule assembly
    scoring_engine.py   # Central scoring + tiebreak + finalization
    strathmark_sync.py  # STRATHMARK Supabase integration
    mark_assignment.py  # Handicap mark assignment

templates/              # Jinja2 templates mirroring route structure
static/                 # CSS, JS, images, service worker
tests/                  # Pytest — 37+ test files, smoke/integration/slow markers
migrations/             # Alembic migration scripts
docs/                   # Development docs, audits, plans
```

---

## Key design patterns

### Application factory

Single-point Flask app creation. Enables multiple instances for tests with different configs.

### Blueprints

Every concern has its own blueprint in `routes/`. Most declare their `url_prefix` at registration time in `app.py` for centralized URL namespace management.

### Service classes for complex state

`ProAmRelay`, `PartneredAxeThrow`, and `BirlingBracket` each serialize their state into the `Event.payouts` JSON field — **repurposing** the field rather than adding new tables. The `Event.uses_payouts_for_state` property blocks payout configuration on these events.

### JSON fields for lists and dicts

`competitors`, `stand_assignments`, `events_entered`, `partners`, `entry_fees`, `fees_paid`, `gear_sharing`, `payouts` — all stored as JSON text columns. Deliberate simplicity tradeoff — no join tables for these relationships.

All `.get_*()` methods on models wrap `json.loads()` in `try/except json.JSONDecodeError` — return `[]` or `{}` on corrupt data rather than propagating the error.

### Flexible competitor references

`EventResult.competitor_id` and `Heat.competitors` are **plain integers, not foreign keys** to competitor tables. A `competitor_type` discriminator (`'college'` or `'pro'`) tells the code which model to query.

This lets one Event/Heat/Result system serve both college and pro without polymorphic inheritance or abstract base classes.

### Centralized strings

All user-visible strings live in `strings.py` as `NAV`, `COMPETITION`, and `FLASH` dicts. Templates access `NAV` and `COMPETITION` via context processor. Flash messages use `.format(**kwargs)` for dynamic values. Enables Northern Arapaho translation via the `after_request` hook.

### Optimistic locking

`EventResult.version_id` + `Heat.version_id`. SQLAlchemy bumps on every update. Concurrent edit → `StaleDataError` → UI modal tells the second judge to reload.

---

## Data model overview

See [[Data Model]] for full field-level detail.

```
Tournament
  ├── Team (college only)
  │     └── CollegeCompetitor
  ├── CollegeCompetitor
  ├── ProCompetitor
  │     └── ProEventRank (per-event ability rank)
  ├── SchoolCaptain (one per school per tournament)
  ├── WoodConfig (Virtual Woodboss)
  └── Event
        ├── Heat
        │     └── HeatAssignment (shadow table; validation only)
        └── EventResult

Flight  (tournament-scoped; Heat.flight_id references)
PayoutTemplate  (tournament-independent)
User  (back-office; 7 roles)
AuditLog  (append-only sensitive-action trail)
```

---

## HTTP request lifecycle

1. Flask routes the request to the blueprint
2. `require_judge_for_management_routes` before_request hook checks auth for management blueprints
3. Route handler invokes services and model methods
4. Service returns data/status
5. Template renders response OR JSON response returned
6. `after_request` hook optionally translates HTML to Northern Arapaho based on session lang
7. CSRF token validated on POST (via CSRFProtect extension)

---

## Test suite

37+ test files under `tests/`:

- `conftest.py` — shared fixtures (app, client, db, seeded tournament)
- `fixtures/synthetic_data.py` — synthetic tournament/competitor/event generators
- Marker-based selection: `smoke`, `integration`, `slow` via `pytest.ini`
- Coverage: models, routes, services, scoring, gear sharing, flight builder, heat gen, templates, security, PostgreSQL compat, migration integrity

**Test isolation rule:** Tests MUST NEVER write to the production database. Fixtures use in-memory SQLite or transaction rollback.

### Critical test files

- `test_migration_integrity.py` — compares migration-produced schema to ORM model schema
- `test_pg_migration_safety.py` — scans all migrations for SQLite-specific patterns that break on PostgreSQL
- `test_css_modal_safety.py` — static analysis of theme.css to catch compositor-promoting properties on modal ancestors (see [[Lessons Learned]])
- `test_routes_smoke.py` — hits every route for HTTP 2xx/3xx

---

## CI pipeline

`.github/workflows/ci.yml` — 3 jobs:

1. **lint** — `py_compile` + `ruff check`
2. **test** — pytest on SQLite, with `--ignore` list for known-broken files
3. **postgres-smoke** — PG 15 service container; runs `flask db upgrade` + `tests/test_postgres_runtime_smoke.py`

Railway auto-deploys from `main` regardless of CI state. Pre-merge tests are the gate.

Ruff config in `pyproject.toml` ignores F401/F811/F841/E702/E711/E722/E741 — pragma for pre-existing long-tail. Tightening scheduled post-race-day.

---

## Deployment

**Platform:** Railway (`missoula-pro-am-manager-production.up.railway.app`)

**`railway.toml`** — `preDeployCommand = "flask db upgrade"` runs migrations before the new revision is active.

**Deploy trigger:** Automatic on push to `main`.

**Health check:** `GET /` and `GET /health` (+ diag at `/health/diag`).

---

## Related pages

- [[Data Model]] — Field-level schema
- [[Migration Protocol]] — Mandatory for any schema change
- [[Release Workflow]] — Branching, CI, deployment
- [[Known Gaps]] — Incomplete features and tech debt
- [[Lessons Learned]] — Production incidents and their lessons
