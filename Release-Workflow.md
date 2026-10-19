# Release Workflow

Branching, commits, CI, and deployment.

---

## Branching

**`main`** is the single long-lived branch. All feature work happens on short-lived topic branches:

- `feat/<short-name>` — new features
- `fix/<short-name>` — bug fixes
- `chore/<short-name>` — maintenance (CI, deps, tooling)
- `docs/<short-name>` — documentation-only
- `security/<short-name>` — security fixes
- `design/<short-name>` — visual/UX-only
- `ops/<short-name>` — ops and deploy config
- `migration/<short-name>` — schema migration fixes

After merging, branches are auto-deleted on GitHub (most recent PRs used squash-merge).

---

## Commit conventions

Imperative mood, short summary, detail in body:

```
feat: hand-saw stand block alternation (V2.10.0)

Double Buck and Jack & Jill now alternate the two 4-stand groups
per heat so neither group is set up continuously.

- services/heat_generator.py — group alternation
- tests/test_hand_saw_alternation.py — coverage
```

Prefix conventions: `feat:`, `fix:`, `chore:`, `docs:`, `security:`, `refactor:`, `test:`, `perf:`.

For patch-level work (e.g., V2.9.0 → V2.9.1), see the `COMMIT PATCH` standing order in the project's `MEMORY.md` — handled locally, not a release protocol step.

---

## Pull requests

- Opened from the topic branch to `main`
- **Tests pass** — pytest on SQLite + PG smoke test
- **Ruff passes** — with the configured long-tail ignores
- **Migrations reviewed** per [[Migration Protocol]]
- **Codex review** is the independent QA reviewer (per CLAUDE.md workflow framework)
- Squash-merge by default

Check the [repository pull requests](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/pulls) for current review and merge status.

---

## CI pipeline

`.github/workflows/ci.yml` requires eight checks before a security release merges:

- `lint` — repository static checks.
- `test` — SQLite regressions and the installed STRATHMARK shadow contract rehearsal.
- `unit-postgres` — PostgreSQL regressions, including migration repair and concurrent delivery.
- `postgres-smoke` — fresh PostgreSQL migration and runtime smoke.
- `migration-safety` — migration integrity checks.
- `pip-audit` — declared dependency vulnerability audit.
- `Synthetic PostgreSQL recovery core` — three recovery drills with disposable data in a loopback-only namespace.
- `Immutable backup toolchain rehearsal` — pinned dump/encryption/restore tools against synthetic data.

The optional production tournament audit is a separately requested, read-only workflow on `main`; it is not part of the automatic eight checks. The [source workflow](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/.github/workflows/ci.yml) defines the current commands and prerequisites.

**Railway auto-deploys from `main` regardless of CI state.** Pre-merge tests are the gate. Don't merge a red PR.

---

## Versioning

Semantic-ish:

- **Major** (V2 → V3) — breaking schema or behavior change
- **Minor** (V2.9 → V2.10) — new feature set
- **Patch** (V2.9.0 → V2.9.1) — bug fix only, no schema changes

Security update: **V2.14.19**. Verify `/health` reports the expected version and merge revision after Railway finishes deployment. See [[Security Maintenance]] for tournament assignments, relay payout permissions and completed-only public handicap history. The earlier portal and offline rollout guidance still applies to devices upgrading from older releases. This patch adds no schema migration.

Version lives in:

- `pyproject.toml` — `version` field
- `README.md` — header
- `DEVELOPMENT.md` — changelog entry
- `routes/main.py` `/health` and `/health/diag` payloads
- `MEMORY.md` — session memory

The `PREPARE FOR COMMIT` standing order handles version bumps across all these locations.

---

## Deployment

### Platform

**Railway** — `missoula-pro-am-manager-production.up.railway.app`

### Trigger

**Automatic on push to `main`.** Railway watches the GitHub repo.

### `railway.toml`

```toml
preDeployCommand = "flask db upgrade"
```

Runs migrations BEFORE the new revision is active. If migrations fail, deploy aborts and the old revision keeps serving.

**Note:** This was previously `releaseCommand` but was renamed in PR #15 — `releaseCommand` doesn't actually run on Railway, migrations silently skipped. Always use `preDeployCommand`.

### Health checks

- `GET /` — root; expect 200
- `GET /health` — basic version/status
- `GET /health/diag` — extended diagnostic (DB connection, migration head, STRATHMARK config state)

### Rollback

See `docs/ROLLBACK_SOP.md` for the full procedure. Summary:

1. Identify the last-known-good commit
2. Create a `revert/<commit>` branch
3. `git revert <commit>` or hand-construct the fix
4. Open PR, merge, deploy as usual
5. **Do NOT** push `--force` to `main` — it's a shared branch

---

## Environment variables

All optional — the app runs without any. See [[Getting Started]] for the full list.

Set via Railway dashboard for production; `.env` file (gitignored) for dev.

---

## Backup

`services/backup.py` triggered from the tournament detail page:

- **S3** if `BACKUP_S3_BUCKET` + AWS creds set
- **Local** fallback to `LOCAL_BACKUP_DIR` (default `instance/backups/`)

Backups are snapshots of the SQLite DB (dev) or pg_dump output (production). No automated schedule — on-demand only.

---

## Incident response

1. **Check production health** — `GET /health/diag`
2. **Check Railway logs** — dashboard > deployments > latest
3. **Check Sentry** if `SENTRY_DSN` configured — `services/logging_setup.py` wires it
4. **Restore from backup** if DB is corrupted (see `docs/ROLLBACK_SOP.md`)
5. **Hotfix** — open a `fix/` branch, deploy via standard workflow

A production incident in V2.7 (2026-04-08) cost ~2 weeks of schemaless operation because a Railway volume detached during race-day-week. See [[Lessons Learned]] for context.

---

## Related pages

- [[Migration Protocol]] — MANDATORY before any schema change
- [[Architecture]] — Tech stack
- [[Known Gaps]] — Tracked tech debt
- [[Lessons Learned]] — Past incidents
