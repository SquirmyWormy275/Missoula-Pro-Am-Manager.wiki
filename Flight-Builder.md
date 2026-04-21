# Flight Builder

Deep-dive on the pro Saturday flight scheduling algorithm. For the higher-level summary see [[Heats and Flights]]. Source of truth: [`FlightLogic.md`](https://github.com/SquirmyWormy275/Missoula-Pro-Am-Manager/blob/main/FlightLogic.md).

Implementation: `services/flight_builder.py` → `FlightBuilder` class + helper functions.

---

## Inputs

- All pro Heat records for the tournament (run 1 only — dual-run events handled separately)
- `ProCompetitor` records (for spacing constraints)
- `Event` config (stand_type, event name)
- Optional: `saturday_college_event_ids` for overflow integration

---

## Outputs

- `Flight` records created per tournament
- `Heat.flight_id` and `Heat.flight_position` populated on each pro heat

---

## Default parameters

| Parameter | Default | Override |
|---|---|---|
| Heats per flight | **8** | `num_flights=None` → auto-calculate from heat count |
| Min spacing between a competitor's heats | 4 | Hardcoded |
| Target spacing | 5 | Heuristic target for the greedy algorithm |

---

## Algorithm (greedy)

For each flight slot in sequence, pick the next heat that:

1. **Maximizes event variety** — minimize consecutive heats from the same event
2. **Respects competitor spacing** — every competitor in the candidate heat must be ≥4 positions away from their most recent appearance
3. **Honors Standing Block ↔ Cookie Stack mutual exclusion** (`_CONFLICTING_STANDS`) — the two events share physical stands
4. **Preserves per-event sequential order** — heat N of an event must appear before heat N+1 of the same event

If no candidate satisfies all constraints, the algorithm relaxes spacing (≥3, then ≥2, then ≥1) before failing. This is a deliberate graceful degradation — better to have a sub-optimal flight than no flight.

---

## Springboard flight opener

`_promote_springboard_to_flight_start(flight)`:

- Scans each flight block for a springboard heat
- If found, promotes it to position 0 of the flight
- Rationale: springboard is visually distinctive and a good flight opener for the crowd

---

## Standing Block ↔ Cookie Stack conflict

```python
_CONFLICTING_STANDS = [
    ('standing_block', 'cookie_stack'),
]
```

Two heats whose event `stand_type` values are in the same conflict pair **cannot share a flight slot** — they'd need the same physical stands at the same time.

---

## `FlightBuilder` class

OO wrapper:

```python
fb = FlightBuilder(tournament)
fb.build(num_flights=None)
fb.integrate_spillover(saturday_college_event_ids=[12, 15, 18])
fb.spacing(event)  # returns {min, max, avg} gap between competitor appearances
```

---

## Saturday college overflow

`integrate_college_spillover_into_flights(tournament, saturday_college_event_ids)`:

1. **Chokerman's Race Run 2** — placed at the end of the last flight in heat-number order. Non-negotiable rule.
2. **Other overflow events** — distributed round-robin across flights

Wired to `event_list` POST actions on the Events & Schedule page.

---

## Ability grouping — the stub

`optimize_flight_for_ability()` (lines 196-213) is a **no-op stub**. Designed hook for:

- Pull STRATHMARK predicted completion times
- Group slow cutters (4+ minute springboard) into dedicated heats
- Avoid four consecutive slow heats diluting the flight pace

Manual workaround: [[Ability Rankings]] UI. Pro competitors hand-ranked per event category; heat generation uses the rank order.

---

## N+1 query fix

Historical bug: the builder queried heats per-event in a loop (N+1). Fixed in V2.0.0 — single batched query:

```python
Heat.query.filter(
    Heat.event_id.in_(event_ids),
    Heat.run_number == 1,
).all()
```

Then grouped by `event_id` via `defaultdict`.

---

## Drag-and-drop override

Judges can reorder heats within flights via SortableJS drag-and-drop on the Flight Builder page. The reorder endpoint updates `Heat.flight_position`.

---

## Related pages

- [[Heats and Flights]] — Higher-level view
- [[Pro Competition]] — Saturday format
- [[Preflight]] — Pre-generation validation
- [[STRATHMARK Integration]] — Planned ability-weighting
