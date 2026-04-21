# STRATHMARK Integration

STRATHMARK is the handicap calculator and AI prediction add-on in the [[STRATHEX]] ecosystem. It's a separate Python package (XGBoost + Ollama LLM) living in its own repo. The Missoula Pro-Am Manager integrates with it live as of **V2.3.0**.

---

## Division of responsibilities

| This app handles | STRATHMARK handles |
|---|---|
| Tournament logistics (registration, heats, flights, results, payouts) | Handicap start-mark calculation from competitor history |
| Heat generation snake-draft + stand constraints | AI-predicted completion times for ability-grouping |
| Scoring engine (positions, tiebreaks, payouts) | Prediction residual learning (actual − predicted) |
| STRATHMARK sync cache, status page, mark display | Global Supabase competitor/result DB |

---

## What's live (V2.3.0 – V2.7.0)

### 1. Championship vs Handicap format flag

`Event.is_handicap` (Boolean, default False). Toggle appears in tournament setup for eligible stand types:

```python
config.HANDICAP_ELIGIBLE_STAND_TYPES = {'underhand', 'standing_block', 'springboard'}
```

Hard Hit events (`scoring_type='hits'`) are excluded — always Championship.

Migration: `j7k8l9m0n1o2_add_is_handicap_to_events.py`.

### 2. Handicap scoring math

Scoring engine `_metric()` (in `services/scoring_engine.py`) subtracts start mark from raw time when `event.is_handicap=True` and `scoring_type='time'`:

```python
if event.is_handicap and event.scoring_type == 'time':
    factor = result.handicap_factor or 0.0
    if factor <= 0:
        return None  # scratch
    return raw_time - factor
```

`handicap_factor=0.0` → scratch (no mark). `handicap_factor=1.0` → real 1-second mark. Default is `0.0` (changed from `1.0` in V2.8.0).

### 3. Portable competitor IDs

`ProCompetitor.strathmark_id` (String(50), nullable, indexed). Deterministic format: `{FirstInitial}{LastName}{GenderCode}` — e.g. `AKAPERM`. Collision-safe; generated at registration.

`CollegeCompetitor.strathmark_id` — same column, populated **only if** a name match is found against the global STRATHMARK Supabase `competitors` table. College-only competitors without a global profile stay NULL and are listed in `instance/strathmark_skipped.json`.

Migration: `k8l9m0n1o2p3_add_strathmark_id.py`.

### 4. Live enrollment

`routes/registration.py` → `new_pro_competitor` calls `enroll_pro_competitor(competitor)` after `db.session.commit()`. Non-blocking — if STRATHMARK is unreachable, registration still succeeds.

`services/strathmark_sync.py` wraps all calls with try/except + logging + return False/None. **STRATHMARK outages never block app operations.**

### 5. Result push on finalization

`routes/scoring.py` → `finalize_event` calls `_push_strathmark_results()` after `invalidate_tournament_caches()`.

Dispatches by event type:

- **Pro SB/UH Speed events** → `push_pro_event_results()`
- **College SB Speed / UH Speed** (via `is_college_sb_uh_speed()`) → `push_college_event_results()` with name-match ID resolution

Wood species + diameter looked up from [[Virtual Woodboss|WoodConfig]] using existing key conventions; inches converted to mm.

Local state:

- `instance/strathmark_sync_cache.json` — last push timestamp, counts
- `instance/strathmark_skipped.json` — college competitors skipped due to no global profile

### 6. Status page

`/strathmark/status` — judge-only. Shows:

- Env-var config state (green/red indicators)
- Last push timestamp
- Global result count for `Missoula Pro-Am` (via `pull_results()` filtered by `show_name`)
- Table of skipped college competitors

Template: `templates/strathmark/status.html` (moved from inline HTML in V2.5.0).

### 7. Mark assignment (V2.3.0)

Route: `GET/POST /scheduling/<tid>/events/<eid>/assign-marks`.

Service: `services/mark_assignment.py`:

- `is_mark_assignment_eligible(event)` guards against ineligible events
- `assign_handicap_marks()` queries STRATHMARK's `HandicapCalculator`, stores start marks on `EventResult.handicap_factor`
- Non-blocking; graceful no-op if STRATHMARK package missing or env vars unset
- Audit-logged

Template: `templates/scheduling/assign_marks.html` — shows eligible events, mark assignment status, trigger button. STRATHMARK logo (V2.4.0) inside a `background: #000` container div.

### 8. Prediction residuals (V2.4.0)

`EventResult.predicted_time` (Float, nullable) — HandicapCalculator's predicted completion time in seconds. Populated by `assign_handicap_marks()` alongside the start mark.

`_record_prediction_residuals_for_pro_event()` in `strathmark_sync.py` — after pro SB/UH finalization, computes per-competitor residual (actual − predicted) and pushes to STRATHMARK Supabase bias-learning table. Non-blocking.

Migration: `d8d4aa7bdb45`.

### 9. Batched pipeline (V2.7.0, PR #6)

`HandicapCalculator.calculate()` now receives batched input:

- `wood_df` — WoodConfig data per event
- `results_df` — prior pro/college results for the competitor pool
- Per-competitor `CompetitorRecord` history

`predicted_time` is populated end-to-end. Offline CSV upload/preview + manual/bulk-paste mark entry paths added for Railway deployments without Ollama network reach.

---

## What's still stub (planned)

### `optimize_flight_for_ability()`

In `services/flight_builder.py` (lines 196–213). No-op stub. Designed hook for STRATHMARK predictions to drive ability-grouped springboard heats — group 4+ minute cutters together so the flight doesn't stall.

### `_generate_event_heats()` ability weighting

In `services/heat_generator.py`. Current snake-draft is ability-agnostic. STRATHMARK predictions should feed a pre-sorted competitor list so heat 1 has the projected podium, heat 2 has the next tier, etc.

[[Ability Rankings]] (manual UI) is the stopgap — pro competitors are hand-ranked per event category via the drag-and-drop UI, and heat generation respects rank order. STRATHMARK would automate this.

---

## Configuration

Environment variables (all optional — app works without any):

- `STRATHMARK_SUPABASE_URL`
- `STRATHMARK_SUPABASE_KEY`
- `STRATHMARK_SHOW_NAME` (default: `"Missoula Pro-Am"`)
- `STRATHMARK_OLLAMA_HOST` (for local prediction runs)

Package installation:

```bash
pip install strathmark
```

If not installed, all sync functions log a warning and return. No crashes.

---

## Operational flow

### During registration

1. Pro registers via form or Excel import
2. `enroll_pro_competitor()` generates ID, pushes to Supabase
3. Failure is logged, registration still commits

### Before an event (judge action)

1. Judge opens `/scheduling/<tid>/events/<eid>/assign-marks`
2. Service pulls competitor history + wood config
3. `HandicapCalculator.calculate()` returns `{competitor_id: (start_mark, predicted_time)}`
4. Marks stored on `EventResult.handicap_factor`, predictions on `EventResult.predicted_time`
5. Heat sheets print with start marks

### During the event

1. Judge records raw time in score entry UI
2. Scoring engine computes `raw_time - handicap_factor` when event is Handicap
3. Positions calculated normally

### After finalization

1. `finalize_event` triggers `_push_strathmark_results()`
2. Results pushed to Supabase
3. Per-competitor residuals computed and pushed to bias-learning table
4. Global model improves for next event

---

## Related pages

- [[Events Reference]] — Handicap-eligible events
- [[Scoring and Standings]] — Handicap metric math
- [[Heats and Flights]] — Ability-grouping stub
- [[Ability Rankings]] — Manual ranking UI (stopgap)
