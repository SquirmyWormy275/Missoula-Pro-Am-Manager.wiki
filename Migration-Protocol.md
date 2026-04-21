# Migration Protocol

**MANDATORY** — read every time you touch models or migrations.

This protocol exists because auto-generated migrations have repeatedly introduced silent schema drift — changing nullable flags, dropping indexes, and altering defaults on columns unrelated to the intended change. These bugs are expensive to diagnose and fix in production (a multi-hour Railway PostgreSQL outage in Session 24, 2026-03-24 was the catalyst).

---

## The five steps

### Step 1: Before generating a migration

- **Only modify model columns you intend to change.** Do not "clean up" nullable, defaults, or server_defaults on existing columns while adding a new column. Each concern gets its own migration with a descriptive name.
- **Check for existing drift first.** Run `flask db check` (or `flask db migrate --dry-run` if available). If Alembic detects changes you did NOT make, do NOT proceed. Investigate why the models and DB are already out of sync. Fix the root cause (wrong model definition or wrong migration) before generating anything new.

### Step 2: Generate the migration

```bash
flask db migrate -m "descriptive_name_of_what_changed"
```

### Step 3: Review the generated file (NEVER SKIP THIS)

Open the new file in `migrations/versions/` and verify **every line** of `upgrade()` and `downgrade()`:

1. **Only intended columns appear.** If the migration touches tables or columns you did not modify, **DELETE those lines.** They are Alembic detecting model/DB drift from a prior session — fixing that drift in an unrelated migration is how 90% of bugs get introduced.
2. **`nullable` matches the model.** If your model says `db.Column(db.Boolean, default=False)` (no `nullable=True`), the migration must say `nullable=False`. Alembic sometimes infers `nullable=True` for SQLite batch operations — correct it.
3. **`server_default` matches the model.** Boolean columns with `default=False` should have `server_default=sa.text('0')` (SQLite) or `server_default=sa.text('false')` (PostgreSQL). If the migration omits `server_default`, add it.
4. **No index drops unless intentional.** Search for `drop_index` in the generated file. If you did not intend to drop an index, remove that line.
5. **No type changes unless intentional.** Search for `alter_column` — if it changes `type_`, `nullable`, or `server_default` on a column you did not touch, remove it.
6. **`down_revision` is correct.** It must point to the current HEAD migration.

### Step 4: Apply and verify

```bash
flask db upgrade
pytest tests/test_migration_integrity.py -v
pytest tests/test_pg_migration_safety.py -v
```

The integrity tests compare migration-produced schema against ORM model schema:

- Missing tables or columns
- Column type mismatches (TEXT vs VARCHAR)
- Nullable mismatches
- Server default mismatches
- Missing or extra indexes

The PG safety tests scan all migration files for SQLite-specific patterns that break on PostgreSQL.

**If any test fails, fix the migration file (not the model) before committing.**

### Step 5: Update the migration chain

Record in MEMORY.md:

```
`new_revision` (description) ← `old_head` ← ...
```

---

## Common mistakes this protocol prevents

| Mistake | How this protocol catches it |
|---|---|
| `flask db migrate` silently alters unrelated columns | Step 3.1 — review shows unexpected `alter_column` lines |
| Boolean column becomes nullable in migration | Step 3.2 + `test_nullable_parity` |
| Index dropped in wrong migration | Step 3.4 — unexpected `drop_index` |
| Schema parity fix needed later | Step 1 — check for drift BEFORE generating |
| Migration applied without review | Step 3 is mandatory |
| Fresh DB missing indexes | `test_no_missing_indexes` |

---

## What NOT to do

- **Never commit a migration you haven't read line-by-line.** Auto-generated ≠ correct.
- **Never fix drift from a prior session inside a new feature migration.** Create a separate `fix_xyz_drift` migration.
- **Never use `_add_column_if_missing()` or similar idempotent hacks.** If a column is missing, the correct migration was wrong — fix it at the source.
- **Never alter `nullable` or `server_default` on an existing column** unless that is the explicit purpose of the migration.

---

## PostgreSQL compatibility (production runs on PG)

This project deploys to **Railway PostgreSQL**. SQLite is dev-only. Every migration MUST work on both. These rules exist because SQLite-specific migrations caused a multi-hour production outage.

### Banned patterns in `upgrade()` functions

| Banned | Why | Use instead |
|---|---|---|
| `batch_alter_table` | Reconstructs tables; fails on PG with FKs/indexes | `op.add_column()`, `op.create_index()`, `op.drop_index()` directly |
| `server_default='0'` on Boolean | PG rejects `0` as boolean | `server_default='false'` or `server_default=sa.false()` |
| `server_default=sa.text('0')` on Boolean | Same — `sa.text('0')` emits literal `0` | `server_default=sa.text('false')` |
| `PRAGMA table_info(...)` | SQLite-only | `information_schema.columns` query |
| `SET col = 0` in `op.execute()` on Boolean | PG rejects integer for boolean | `SET col = false` |
| `ALTER TABLE ... RENAME` via batch | PG doesn't need it; batch can corrupt | `op.alter_column()` directly |

### Dual-dialect pattern

Migration `e9f0a1b2c3d4` demonstrates the dual-dialect `information_schema.columns` pattern — portable across both dialects. Use it when you need to introspect existing schema.

### Run the scanner

```bash
pytest tests/test_pg_migration_safety.py -v
```

Fix any failures before committing. Catches problems in seconds, not after a 2-hour deploy debugging session.

---

## Model column declaration rules

Every `db.Column()` call must **explicitly** declare `nullable`. Omitting it defaults to `nullable=True`, which Alembic then bakes into auto-generated migrations — even when the column clearly should be NOT NULL.

### Required

```python
# CORRECT — explicit nullable + server_default for Alembic visibility
is_active = db.Column(db.Boolean, nullable=False, default=False, server_default=sa.text('0'))
status = db.Column(db.String(20), nullable=False, default='pending', server_default='pending')
notes = db.Column(db.Text, nullable=True)  # intentionally nullable
```

### Wrong

```python
# WRONG — implicit nullable, Alembic can't see Python-side default
is_active = db.Column(db.Boolean, default=False)
status = db.Column(db.String(20), default='pending')
```

### Rules

1. **Always declare `nullable=True` or `nullable=False`** — never rely on the implicit default.
2. **Add `server_default` alongside `default`** for non-NULL defaults. `default=` is Python-side only — raw SQL inserts, migrations, and PostgreSQL bypass it. `server_default=` is what Alembic and the database enforce.
3. **Foreign key columns** may be `nullable=True` — declare it explicitly.
4. **The `TestModelColumnDeclarations` test** in `test_migration_integrity.py` flags columns with a default but still nullable.

---

## Known drift allowlists (tech debt)

PR #7 introduced two allowlists to unblock CI:

- `KNOWN_NULLABLE_DRIFT` — 43 columns (now 40 after V2.8.0 Phase 1B retired 3)
- `KNOWN_SERVER_DEFAULT_DRIFT` — 16 columns

Both need real fix-up migrations to retire. Tracked as [[Known Gaps#8|tech debt #8]] in [[Known Gaps]].

---

## Tools already in place

- `tests/test_migration_integrity.py` — schema parity
- `tests/test_pg_migration_safety.py` — PG pattern scanner
- `tests/test_postgres_runtime_smoke.py` — runs `flask db upgrade` against real PG 15 in CI
- CI job `postgres-smoke` — runs the above on every push

---

## Related pages

- [[Architecture]] — Tech stack and database setup
- [[Data Model]] — Field-level schema
- [[Release Workflow]] — CI and deploy
- [[Known Gaps]] — Remaining allowlist entries
- [[Lessons Learned]] — Why this protocol exists
