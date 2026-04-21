# Virtual Woodboss

The Virtual Woodboss is the material planning tool. It answers the question: **"How much wood do we need to cut, and in what sizes, for every event in the show?"**

Routes: `routes/woodboss.py` + `routes/woodboss_public_bp` (HMAC-signed share link). Service: `services/woodboss.py`. Config model: `models/wood_config.py`.

---

## What it produces

A printable Wood Count Report with two views:

1. **By Species** — how many blocks, by wood species and size, across all events
2. **By Event** — event-by-event breakdown so the wood crew can bundle cuts

Plus:

- **Saw log linear footage** — for Single Buck, Double Buck, Jack & Jill, Stock Saw, Hot Saw
- **Pro-Am Relay blocks** — counted separately (judge enters team/cut count via lottery result)
- **Friday Feature springboard dummies** — split 2-board / 1-board / 3-board buckets to prevent double-counting

---

## Data model

### WoodConfig

Per-tournament wood species and size configuration. One row per event category.

Fields: `tournament_id`, `config_key`, `species`, `size_value`, `size_unit` (`'in'` or `'mm'`, default `'in'`), `notes`, `count_override`.

Unique constraint: `(tournament_id, config_key)` named `uq_wood_config_tournament_key`.

### Config key conventions

| Pattern | Example | Meaning |
|---|---|---|
| `block_{category}_{type}_{gender}` | `block_underhand_college_M` | Standard block event |
| `block_relay_underhand` | — | Relay underhand block |
| `block_relay_standing` | — | Relay standing block |
| `log_general` | — | General saw log species/size |
| `log_stock` | — | Stock Saw (falls back to `log_general` if unset) |
| `log_relay_doublebuck` | — | Relay double buck (falls back to `log_general` if unset) |

`count_override` on relay keys = judge-entered team/cut count (determined by the relay lottery draw).

### Wood presets

Species + size combinations saved as reusable presets:

- Built-in presets — common regional species (Western Red Cedar, Aspen, Birch)
- Custom presets — user-defined per season

Preset format V2 (2026-04-11, V2.8.3) uses `blocks_by_key` — per-category dict for targeted application. V1 `blocks` broadcast format still supported for backward compatibility.

Atomic preset writes: tmpfile + `os.replace()`; corrupt preset files log a warning and load empty rather than crashing the page.

### Delete workflow

Custom preset deletion wired via the "Manage custom presets" UI — `delete_preset` route.

---

## How counts are computed

### Block events

For each block event in the tournament:

1. Count competitors per `(competitor_type, gender)` bucket
2. Multiply by blocks per competitor (usually 1, but Birling and some Hard Hit variants differ)
3. Group by `(species, size_value, size_unit)` from WoodConfig lookup
4. Aggregate across all events for the "By Species" view

Springboard dummies split by board height and day (V2.8.0) — 2-board, 1-board, 3-board buckets counted separately so the Friday Feature doesn't double-count Saturday dummies.

### Saw logs

Linear footage = number of heats × log length per heat × 2 (one log per stand group).

Stock Saw falls back to the general log species/size if `log_stock` is not configured explicitly. Same pattern for `log_relay_doublebuck`.

### Relay blocks

Lottery-determined. Judge enters team/cut count via `count_override` on `block_relay_underhand` and `block_relay_standing`. A negative `count_override` flashes a warning rather than crashing.

---

## Share link (HMAC)

`routes/woodboss_public_bp` publishes a read-only printable report via an HMAC-signed URL — no login required. Useful for handing to the wood crew or scan-printing from a mobile device at the wood yard.

Rate-limit protection for the share route is a known gap (M8 in the audit).

---

## Cross-tournament history

The "History" view aggregates wood counts across every tournament in the DB — useful for multi-year wood orders and identifying demand patterns.

---

## Lottery view

Secondary view showing relay block counts after the lottery draw. Counts dynamically update as lottery results are recorded.

---

## Routes

| Route | Purpose |
|---|---|
| `/woodboss/<tid>/` | Main dashboard |
| `/woodboss/<tid>/config` | Wood species/size editor |
| `/woodboss/<tid>/report` | Full wood count report (print + screen) |
| `/woodboss/<tid>/report-print` | Standalone print-styled report |
| `/woodboss/<tid>/lottery` | Relay block lottery view |
| `/woodboss/<tid>/history` | Cross-tournament history |
| `/woodboss/public/<token>` | HMAC share link (public) |
| `/woodboss/<tid>/presets/*` | Preset CRUD |

---

## Audit history

V2.8.3 completed a full audit sweep:

- H1 — `apply_preset` skips `None` writes so species-only presets don't wipe diameters
- H2 — `save_config` writes `None` through for existing rows when the user blanks every field
- H3 — Delete UI wired to existing `delete_preset` route
- M1 — Preset format V2 with `blocks_by_key`
- M2 — `log_relay_doublebuck` roundtrips through presets
- M3/M4 — Relay `size_unit` and `count_override` consistent across branches
- M5 — `WoodConfig.size_unit` gains `server_default`
- M6 — Atomic preset writes via tmpfile + `os.replace`
- L1 — Negative `count_override` flashes warning
- L4 — `save_custom_preset` raises on built-in name collision
- L5 — Friday-Feature IO extracted into `_detect_friday_feature_springboard` helper
- L6 — Dropped `_PRESET_FILE` module global

Remaining deferred: M7 (multi-tenant ownership), M8 (share-route rate limit).

Full audit status table: `docs/WOODBOSS_AUDIT.md`.

---

## Related pages

- [[Events Reference]] — Event catalog drives wood demand
- [[Pro-Am Relay]] — Relay block counts
- [[Friday Night Feature]] — Springboard dummy splits
