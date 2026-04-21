# Known Gaps

Incomplete features and tech debt. Tracked here so they don't get lost and so judges using the software know what to expect.

For completed features see [[Architecture]] and the [CHANGELOG](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/DEVELOPMENT.md) in the repo.

---

## Functional gaps

### Friday Night Feature heat generation and flight integration

Has a route, config storage, and UI template. Missing:

- Dedicated heat generation logic
- Dedicated flight integration

Workaround: manage heats manually or via the standard event/heat flow.

See [[Friday Night Feature]].

### Excel results export direct download

Async background export job exists at `/reporting/<tid>/export-results/async`. No route triggers a **direct synchronous** Excel download. The async approach is the recommended path — completing the status/download endpoint would close this gap.

### Pro event fee configuration UI

No route or template exists for setting fee amounts per event per tournament. `entry_fees` and `fees_paid` fields exist on `ProCompetitor` but fees must currently be set directly in the database or via the edit competitor form.

### `optimize_flight_for_ability()`

Stub function in `services/flight_builder.py` (lines 196–213). Designed hook for STRATHMARK predicted completion times to enable ability-grouped heats for Springboard and other time-based events.

Manual workaround: [[Ability Rankings]] UI lets judges hand-rank pro competitors per event category, and heat generation respects rank order.

See [[STRATHMARK Integration#What's still stub]].

### `_generate_event_heats()` ability weighting

Current snake-draft in `services/heat_generator.py` has no ability-weighting. STRATHMARK predictions should feed a pre-sorted competitor list.

Same workaround as above — `ProEventRank` manual ranking.

### Pro entry form redesign

Scope pending. Current import flow:

- `services/pro_entry_importer.py` — basic parsing
- `services/registration_import.py` — enhanced pipeline (dirty-file support, fuzzy matching, cross-validation, structured report)
- `routes/import_routes.py` — upload → review → confirm workflow

A ground-up entry form redesign is planned but not yet specced.

---

## Tech debt

### #8 — Retire migration drift allowlists

PR #7 introduced:

- `KNOWN_NULLABLE_DRIFT` — 43 cols (now 40 after V2.8.0 Phase 1B retired 3)
- `KNOWN_SERVER_DEFAULT_DRIFT` — 16 cols

Located in `tests/test_migration_integrity.py`. Both need real fix-up migrations to retire.

**Partial progress V2.8.0 Phase 1B** (2026-04-08) — migration `f0a1b2c3d4e6` retired 3 entries:

- `(event_results, points_awarded)`
- `(college_competitors, individual_points)`
- `(teams, total_points)`

Remaining: 40 nullable + 16 server_default entries.

### #9 — `migrations/env.py` `_compare_server_default` signature

**Resolved** — PR #21 updated the signature to 6 args. Migration chain unblocked.

### Ruff long-tail ignores

`pyproject.toml` ignores F401/F811/F841/E702/E711/E722/E741 to keep the lint gate meaningful but achievable. Scheduled to tighten after April 25 (post-race-day).

### Virtual Woodboss deferred audit items

- M7 — Multi-tenant ownership
- M8 — Share-route rate limit

From `docs/WOODBOSS_AUDIT.md`.

### Pro Birling references

`config.py` PRO_EVENTS correctly excludes Birling (removed 2026-01-25). **Verify** that no templates, database records, or service code contain hardcoded references to a pro Birling event that could create phantom data.

---

## Resolved / completed since V2.0.0

For the full list see [DEVELOPMENT.md](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/DEVELOPMENT.md). High-impact completions:

- **V2.0.0** — 20 quality improvements batch
- **V2.1.0** — STRATHMARK Phase 1 (Championship/Handicap flag)
- **V2.2.0** — STRATHMARK Phase 2 (live enrollment + result push)
- **V2.3.0** — STRATHMARK Phase 3 (handicap scoring math + mark assignment)
- **V2.4.0** — STRATHMARK prediction residuals (`predicted_time`)
- **V2.5.0** — STRATHEX design system + comprehensive test suite
- **V2.6.0** — Design review accessibility + visual polish
- **V2.7.0** — Batched STRATHMARK pipeline + offline CSV paths
- **V2.8.0** — Scoring phases 1-5 (schema, dual-judge, split-tie, integrity, Bull/Belle tiebreak)
- **V2.8.1-V2.8.3** — Virtual Woodboss audit sweep
- **V2.9.0** — Race-Day Integrity (scratch cascade, relay payouts, ops dashboard)
- **V2.9.1** — Race-day UI hardening (gear sharing + modal stacking + regression guards)
- **V2.10.0** — Hand-saw stand block alternation

---

## Related pages

- [[Architecture]]
- [[Migration Protocol]]
- [[Release Workflow]]
- [[STRATHMARK Integration]]
