# Scoring and Standings

Score entry, position calculation, tiebreaks, throwoffs, handicap adjustment, payouts, and settlement. Core logic lives in `services/scoring_engine.py` — a centralized engine with per-type tiebreak strategies and strict finalization semantics.

---

## Score entry

### Standard events (single-value)

Example: Underhand Hard Hit (hits), Axe Throw (score), Caber Toss (distance).

Judge enters a single value into `EventResult.result_value`. Position and points follow from `calculate_positions()`.

### Dual-run events

Example: Speed Climb, Chokerman's Race, Obstacle Pole (college).

Judge enters `run1_value` and `run2_value`. `calculate_best_run()` stores the lower (time) or higher (score/distance) of the two in `best_run` and mirrors to `result_value`.

### Dual-judge timer events

Speed events use **two timers per run** (`t1_run1`, `t2_run1`, `t1_run2`, `t2_run2`) — the average is stored. Migration `f0a1b2c3d4e5` added these columns; Phase 2 UI (`templates/scoring/enter_heat.html`) captures both inputs.

### Triple-run events (`requires_triple_runs=True`)

Cumulative scoring — `result_value = run1 + run2 + run3`. `calculate_cumulative_score()` handles the sum. Used for Pro 3-Board Jigger and configurable per event.

### Optimistic locking

Every `EventResult` and `Heat` row has `version_id` — SQLAlchemy bumps it on every update. If two scorers edit the same heat concurrently, the second save raises `StaleDataError` and the UI shows a modal: *"Another judge edited this — reload."* Prevents lost updates.

### Rate limiting

`write_limit()` decorator:

- `enter_heat_results` — 60/min per user
- `finalize_event` — 10/min per user

Applied via `_init_write_limiter(app)` in `create_app()`.

---

## Position calculation

`scoring_engine.calculate_positions(event)`:

1. Load all `EventResult` rows for the event (excluding scratched/DNF).
2. Compute a sortable metric via `_metric(result, event)`:
   - `scoring_type='time'` + `event.is_handicap=True` → `raw_time - handicap_factor` (scratch if factor ≤ 0)
   - `scoring_type='time'` otherwise → `raw_time`
   - `scoring_type='score'` → `-score` (higher = better; negate for ascending sort)
   - `scoring_type='distance'` → `-distance`
   - `scoring_type='hits'` → `hits` (lower = better)
3. Sort results by metric + tiebreak key.
4. Detect ties; if present, route to appropriate tiebreak strategy.
5. Assign `final_position`, `points_awarded` (college), `payout_amount` (pro).

### Placement points (college)

`PLACEMENT_POINTS_DECIMAL = {1: 10, 2: 7, 3: 5, 4: 3, 5: 2, 6: 1}`. Stored as `Decimal` to preserve fractional split-tie points. Positions 7+ get 0.

Team points = sum of all member individual points. `Team.recalculate_points()` is called after every score finalization touching a team member.

### Handicap scoring

When `event.is_handicap=True` and `scoring_type='time'`:

- `_metric()` returns `raw_time - handicap_factor`
- `handicap_factor=0.0` → scratch (no mark)
- `handicap_factor=1.0` → real 1-second mark
- Marks are assigned by [[STRATHMARK Integration]] via `services/mark_assignment.py`

Hard Hit events (`scoring_type='hits'`) are always Championship — handicap does not apply.

---

## Tiebreak strategies

### Hard Hit events (`scoring_type='hits'`)

**Multi-key tiebreak:** primary = hit count; secondary = elapsed time captured during the hit event. Tied hit counts broken by faster time.

### Axe Throw events (`scoring_type='score'`, stand_type `'axe_throw'`)

**Bull/Belle multi-key:** primary = total score; secondary = bullseye count; tertiary = closest-to-center distance. UI shows tie indicator badge until resolved.

### Time / distance / default

**Split the points** — two competitors tied for 1st each get `(10 + 7) / 2 = 8.5`. Requires `Decimal` arithmetic to preserve fractional cents.

### Throwoff workflow

When a tie cannot be algorithmically broken and the judge wants a runoff:

1. Set `EventResult.throwoff_pending=True` on all tied competitors
2. Run the throwoff on the stand
3. `record_throwoff_result(result_id, tiebreak_value)` stores the runoff time/score in `tiebreak_value`
4. Position calculation re-runs, now using `tiebreak_value` as secondary sort key
5. `throwoff_pending` clears on the winners

Finalization is **blocked** while `throwoff_pending=True` exists on any result.

---

## Finalization

`Event.is_finalized=True` locks scoring. Call path:

1. Judge presses "Finalize Event" on the event results page
2. `validate_finalization()` checks:
   - No missing payouts on awarded positions
   - No unassigned handicap marks (if `event.is_handicap=True`)
   - No pending throwoffs
3. `calculate_positions()` runs one last time
4. `points_awarded` and `payout_amount` written to every result
5. `event.is_finalized=True`
6. `invalidate_tournament_caches(tournament_id)` flushes report/portal/API caches
7. `_push_strathmark_results()` (non-blocking) pushes to STRATHMARK if eligible

**Post-finalize payout edit:** If payouts are re-saved on a finalized event, `calculate_positions()` re-runs with the new payout table — results stay consistent.

### Audit trail

Every finalize, undo, and repair action writes an immutable row to `AuditLog` via `services/audit.py`. Admin-only audit viewer at `/auth/audit` with pagination and filtering.

---

## Outlier flagging

`_flag_score_outliers()` during position calculation:

- Computes event-wide mean + stddev of completed results
- Flags any result > 3 standard deviations from the mean as `is_flagged=True`
- UI shows a ⚠ badge on the event results page
- Does not block scoring — advisory only

---

## Standings

### College — Bull of the Woods / Belle of the Woods

- Top 5 individual men by `individual_points` DESC → Bull of the Woods
- Top 5 individual women by `individual_points` DESC → Belle of the Woods
- Top 5 teams by `total_points` DESC

Live polling on the spectator portal — 30-second refresh via `/portal/spectator/<tid>/standings-poll`.

### Pro — payout summary

No show-wide points for pros. The reporting blueprint surfaces:

- Per-event full results (all positions)
- Pro payout summary with settlement toggle (Paid / Pending)
- Settlement stats (total awarded, total settled, outstanding)
- ALA membership report (email-deliverable to ALA via SMTP)

---

## Payouts

### Per-event configuration

`Event.payouts` JSON — dict `{position: dollar_amount}`. Configurable up to 10th place. UI: `templates/scoring/configure_payouts.html`.

### Reusable templates

`PayoutTemplate` (tournament-independent):

- Name, payouts dict, total purse calculation
- Apply to multiple events across any tournament via `/scoring/<tid>/tournament-payouts`
- Bulk template application with distribution visualization bars

### Settlement

`ProCompetitor.payout_settled` + per-event mark-paid toggle on the payout summary. The old separate payout-settlement template was removed in V2.8.0 — all settlement UX is integrated into the summary.

### State-event guard

`Event.uses_payouts_for_state` property — returns `True` for Pro-Am Relay, Partnered Axe Throw, and Birling events. Payout configuration is **blocked** for these because those events repurpose the `payouts` JSON field to store state (bracket, prelim/final round data, relay teams).

---

## Reports

Accessible from the reporting blueprint:

| Report | Path | Format |
|---|---|---|
| All event results | `/reporting/<tid>/all-results` | Screen + printable |
| Single event results | `/reporting/<tid>/event/<eid>` | Screen + printable |
| College standings | `/reporting/<tid>/college-standings` | Screen + printable |
| Pro payout summary | `/reporting/<tid>/payout-summary` | Screen + printable |
| Fee tracker | `/reporting/<tid>/fees` | Screen |
| ALA membership | `/reporting/<tid>/ala-report` | PDF + email |

Async Excel export job wrapper exists at `/reporting/<tid>/export-results/async`; direct synchronous download is a [[Known Gaps|known gap]].

---

## Related pages

- [[Heats and Flights]] — Generation prerequisite
- [[Events Reference]] — Scoring type per event
- [[STRATHMARK Integration]] — Handicap mark assignment
- [[Portals]] — Spectator standings views
