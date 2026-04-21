# Heats and Flights

The core scheduling primitives. Heats are runs of an event on specific stands. Flights are ordered sequences of heats that structure the pro Saturday show. The authoritative source-of-truth for all logic is [`FlightLogic.md`](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/FlightLogic.md) in the repo.

---

## Heat generation (`services/heat_generator.py`)

### Inputs per event

- Competitor pool filtered by gender + events_entered
- `stand_type` → `STAND_CONFIGS[stand_type]` for capacity and grouping rules
- `partner_gender_requirement` for partnered events
- `is_left_handed_springboard` flag for handedness clustering
- `gear_sharing` dict to avoid putting sharing partners in the same heat
- `ProEventRank` ordering for pro events (ability grouping)

### Distribution algorithm

**Snake-draft** — balances competitor count across the minimum number of heats allowed by stand capacity. Pro events with ability rankings order the draft by rank; unranked competitors fall to the end.

### Two-run events (`requires_dual_runs=True`)

Events: Chokerman's Race, Obstacle Pole (college), Speed Climb, Caber Toss.

The generator produces **two heat sets** — Run 1 and Run 2. Stand assignments **swap** between runs:

- Chokerman: Course 1 ↔ Course 2
- Speed Climb: Pole 2 ↔ Pole 4
- Obstacle Pole (college): Pole 1 ↔ Pole 2

`EventResult.best_run` automatically holds the faster of the two times.

### Day-split rule

For **Chokerman's Race** and **Speed Climb**, Run 2 is mandatory on Saturday even though they are college events. The heat generator produces both runs on the Friday event; the flight builder moves Run 2 onto a Saturday flight via `integrate_college_spillover_into_flights()`. See [[Tournament Format]].

**Caber Toss** has `requires_dual_runs=True` but both runs run Friday — it does NOT split.

### Three-run events

`Event.requires_triple_runs=True` engages cumulative scoring. The scoring engine sums all three run values into `EventResult.result_value` rather than taking best-of.

### Springboard specifics

- **4 dummies × 3 uses = 12 slots per springboard heat set**
- Left-handed cutters assigned to the same dummy, spread across heats (same dummy, different heats)
- `springboard_slow_heat=True` cutters grouped into a dedicated slow heat to avoid pace-diluting the flight

### Gear-sharing avoidance

For each competitor with `gear_sharing[event_id]` set to a partner or group, the generator ensures that sharing competitors never land in the same heat. Parsed via `services/gear_sharing.py`. See [[Gear Sharing]].

### Heat data model

- `Heat.competitors` (JSON list of competitor IDs) — **authoritative** source of heat composition
- `Heat.stand_assignments` (JSON dict competitor_id → stand_number)
- `HeatAssignment` rows — shadow table used by validation service only

**After modifying `Heat.competitors`, always call `heat.sync_assignments(event.event_type)`** (after `db.session.flush()` so `heat.id` is populated) to keep `HeatAssignment` rows consistent.

### Heat locking

For concurrent score entry by multiple judges: `Heat.locked_by_user_id` + `Heat.locked_at`. `acquire_lock(user_id)`, `release_lock()`, `is_locked()`.

---

## Flight building (`services/flight_builder.py`)

Pro Saturday only. The college day doesn't use flights — heats run in sequential batches.

### Default

**8 heats per flight**, configurable via schedule options.

### Optimization objectives (greedy)

1. **Event variety** — avoid consecutive heats from the same event
2. **Competitor spacing** — minimum 4 heats between a competitor's own appearances (target: 5)
3. **Springboard opener** — place a springboard heat at position 0 of each flight block via `_promote_springboard_to_flight_start`
4. **Standing Block ↔ Cookie Stack exclusion** — never schedule both in the same flight slot (`_CONFLICTING_STANDS`)
5. **Per-event sequential order** — heats within any event appear in ascending heat_number order

### `FlightBuilder` class

OO wrapper over the module functions:

```python
fb = FlightBuilder(tournament)
fb.build(num_flights=None)          # auto-calc from heat count
fb.integrate_spillover(saturday_college_event_ids)
fb.spacing(event)                   # min/max/avg gap between a competitor's appearances
```

### College Saturday overflow integration

`integrate_college_spillover_into_flights()`:

- **Chokerman's Race Run 2** → placed at the end of the **last flight** in heat-number order (non-negotiable rule)
- Other overflow events → distributed round-robin across flights

Wired to `event_list` POST actions on the Events & Schedule page.

### Manual overrides

Drag-and-drop (SortableJS) UI on the Events & Schedule page and Flight Builder page:

- Reorder events within the day schedule
- Reorder heats within flights
- Swap competitors between heats (`/scheduling/<tid>/heats/swap`)

---

## Preflight checks (`services/preflight.py`)

Run before generating heats. Surfaces issues that would cause scheduling to fail downstream:

- Heat ↔ HeatAssignment table sync drift
- Odd partner pools (one competitor with no partner)
- Saturday overflow conflicts
- Stand capacity violations

Accessible at `/scheduling/<tid>/preflight` with both HTML and JSON (`preflight_json`) endpoints.

---

## Async generation

Heat and flight generation for a full tournament can take 10+ seconds. The async path:

- `POST /scheduling/<tid>/events/generate-async` → 202 response with `job_id`
- `GET /scheduling/<tid>/events/job-status/<job_id>` → poll for status + progress
- Background thread runs `generate_all()` under a per-request app context (`current_app._get_current_object()`)

Submission uses `services/background_jobs.py` — persistent job state across restarts.

---

## Show Day Dashboard

`/scheduling/<tid>/show-day` — live operational view:

- Flight status cards: completed, live, pending
- Current heat CTA
- Upcoming heats preview
- College event progress bars
- 60-second auto-refresh

Useful during the show for announcers and stage managers.

---

## Related pages

- [[Flight Builder]] — algorithm deep-dive
- [[Gear Sharing]] — heat-conflict avoidance
- [[Ability Rankings]] — manual pro ranking UI
- [[STRATHMARK Integration]] — planned ability-weighted heat generation
- [[Preflight]] — pre-scheduling validation
