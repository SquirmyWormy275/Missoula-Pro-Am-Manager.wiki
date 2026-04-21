# Lessons Learned

Production incidents and postmortems. Each one has a standing rule now embedded in the codebase (tests, protocols, CI gates) so the same mistake can't ship twice.

---

## 1. SQLite migrations breaking PostgreSQL (2026-03-24)

**Incident:** A migration using `batch_alter_table` and `server_default=sa.text('0')` on a Boolean column worked in dev SQLite, passed CI (SQLite-only), and broke Railway PostgreSQL on deploy. Production ran **schemaless for ~2 weeks**. On race-day-week the Railway volume detached during a failed deploy, requiring a full rebuild from backup.

**Root cause:** Alembic's `batch_alter_table` reconstructs entire tables — fine on SQLite, catastrophic on PG with FKs and indexes. `server_default='0'` is rejected by PG (`0` isn't a boolean literal; use `'false'`).

**Rules now in place:**

- **[[Migration Protocol]]** has a full PostgreSQL compatibility section with banned patterns.
- `tests/test_pg_migration_safety.py` scans every migration for SQLite-specific patterns.
- CI job `postgres-smoke` runs `flask db upgrade` against a real PG 15 service container on every push.
- **`preDeployCommand = "flask db upgrade"`** in `railway.toml` (previously `releaseCommand`, which doesn't actually run on Railway).

---

## 2. The env.py 6-arg callback (2026-04-08 — discovered pre-race-day)

**Incident:** `flask db migrate` crashed with `TypeError: _compare_server_default() takes 5 positional arguments but 6 were given`. Hand-written migrations were the workaround (which the protocol requires anyway), but auto-generation was broken.

**Root cause:** Modern Alembic (≥1.5) passes 6 positional arguments to user-defined `compare_server_default` callbacks: `context, inspected_column, metadata_column, inspected_default, metadata_default, rendered_metadata_default`. The signature in `migrations/env.py:31` accepted only 5.

**Fix:** PR #21 updated the signature to accept 6 args.

**Rule:** If you encounter unfamiliar errors in Alembic callbacks, check the Alembic changelog for API signature changes. Don't "fix" auto-generation by disabling it — fix the root cause.

---

## 3. CSS modal stacking — the in-page link reload trap (2026-04-19 V2.9.1)

**Incident:** A CSS-only fix was shipped **twice** (commits c50ceb2 + 488d912) with the judge reporting DONE while modals stayed broken in production. X/Cancel/Save buttons were unclickable on every modal in the app.

**Root cause:** `animation: fade-in` on `#main-content` kept the element on its own composited GPU layer in Chrome, trapping every Bootstrap modal below the modal-backdrop. Only Escape worked.

**The verification mistake:** Using `link.href = '/static/css/theme.css?v='+Date.now()` to force a stylesheet reload in DevTools then claiming the modal was fixed. Hot-swapping a stylesheet this way triggers a full style recompute that **destroys Chrome's compositor-layer state** — the verification accidentally fixes the bug for that one in-memory session, while real users with cached CSS stay broken.

**Rules now in place:**

- **CLAUDE.md CSS Verification Protocol** (6-step procedure ending with the static guard test).
- `tests/test_css_modal_safety.py` parses `theme.css` and rejects any compositor-promoting property on modal-ancestor selectors.
- `static/css/theme.css` link in `base.html` uses `?v={{ STATIC_VERSION }}` from `_static_version_token` in `app.py` for deploy-time cache-busting.

**Generalized rule:** Never use a JavaScript DOM mutation as the final verification of a CSS fix. Hard-navigate, inspect rendered HTML, then verify.

---

## 4. Tests polluting the production database (pre-V2.0)

**Incident:** A test run wiped production tournament data.

**Root cause:** Test config shared the production DB URL; fixtures committed directly.

**Rules now in place:**

- Global `CLAUDE.md` rule: **Tests MUST NEVER write to or pollute the production database.**
- All pytest fixtures use in-memory SQLite or transaction rollback (`conftest.py`).
- Before writing any test, verify the test config uses an isolated DB connection.

---

## 5. The college `events_entered` name-vs-ID bug (V2.8.2, 2026-04-10)

**Incident:** Block counts for college events were entirely missing from Virtual Woodboss By-Species view on the day before the tournament. Silent failure — no error, just 0 counts.

**Root cause:** `CollegeCompetitor.events_entered` stores event **names** (strings), not IDs. `_count_competitors` and `_list_competitors` in Virtual Woodboss built only an ID-keyed lookup — every lookup failed via `if not event: continue`.

The pro path was fine because `_get_pro_event_map` already had a name fallback. The college path silently returned 0 for everyone.

**Same bug also affected `CollegeCompetitor.closed_event_count`** — the 6-CLOSED-events-per-athlete cap was never actually being enforced for years; it always returned 0.

**Fix:** `_count_competitors` and `_list_competitors` now build `college_id_map` + `college_name_map`; try ID first, then name.

**Rules now in place:**

- Documented in CLAUDE.md: `events_entered` stores event **names** on both `CollegeCompetitor` and `ProCompetitor`; resolvers must fall back from ID to name via `Event.name` / `Event.display_name`.
- Test coverage for both ID and name resolution paths.

---

## 6. Stale `__pycache__` masking source changes

**Incident:** Python code looked correct; behavior was the pre-edit behavior. Hours lost debugging phantom state.

**Root cause:** Stale `.pyc` files.

**Rule now in place:**

- Global `CLAUDE.md` stale-cache diagnostic: *"When debugging Python import errors or unexpected behavior where source code looks correct, check for stale `__pycache__/.pyc` files first. Run `find . -type d -name __pycache__ -exec rm -rf {} +` as an early diagnostic step."*
- SessionStart hook clears `__pycache__` at the start of every session.

---

## 7. Gear sharing USING vs SHARING (V2.9.1, 2026-04-19)

**Incident:** Partnered pairs were being split across heats on race-day-week. A competitor who confirmed their partner on the entry form ("I'm USING my saw with Alex") was treated as gear-sharing (which split them) instead of partnered confirmation (which should keep them together).

**Root cause:** The entry form parser had no distinction between:

- **SHARING** — two distinct competitors share one piece of gear (split into different heats)
- **USING** — partnered pair confirmation (stay together in same heat)

**Fix:** New `using:` value prefix in `gear_sharing` JSON. `competitors_share_gear_for_event` and `build_gear_conflict_pairs` now skip `using:` values.

**Rule:** When building parsers for free-text user input, make semantic distinctions explicit in the domain vocabulary before writing the regex. Test edge cases that look similar on the surface.

See [[Gear Sharing]] for the full parser architecture.

---

## 8. Allowlist-driven tech debt (V2.8.0, ongoing)

**Incident:** Migration integrity tests failed on 59 pre-existing columns (43 nullable + 16 server_default). Fixing all in one PR would be too large to review safely.

**Decision:** Add `KNOWN_NULLABLE_DRIFT` and `KNOWN_SERVER_DEFAULT_DRIFT` allowlists in `tests/test_migration_integrity.py`. New violations are blocked; old violations are explicitly tracked.

**Rule:** Allowlists are fine for draining pre-existing drift, but **each entry must have a plan to retire it**. Tracked in [[Known Gaps]] as tech debt #8.

Progress: V2.8.0 Phase 1B retired 3 entries; 56 remaining.

---

## 9. Auto-generated migrations silently altering unrelated columns

**Incident:** `flask db migrate` detected model/DB drift from a prior session and baked those changes into a new feature migration — changing `nullable` on columns unrelated to the feature. Multiple sessions of debugging traced phantom schema changes back to this pattern.

**Rule now in place:**

- **[[Migration Protocol]] Step 3:** Review every line of the generated file. If the migration touches tables or columns you did not modify, DELETE those lines.
- **Step 1:** Check for drift BEFORE generating. If Alembic detects unintended changes, stop and fix the root cause first.
- Separate `fix_<xyz>_drift` migrations for drift cleanup.

---

## Recurring themes

Across all of the above, three patterns show up:

1. **"It works in dev"** is not a verification. Every assumption about the dev environment must have a test that runs in CI against the production environment (or its closest analog).
2. **Silent failures are the worst kind.** Prefer loud errors, visible warnings, or explicit guards over defensive fallbacks that mask problems.
3. **Verification via the same mechanism that caused the bug is suspect.** If CSS is the problem, don't verify the fix by reloading the CSS. If migrations are the problem, don't verify by re-running the migration.

---

## Related pages

- [[Migration Protocol]]
- [[Architecture]]
- [[Known Gaps]]
- [[Release Workflow]]
