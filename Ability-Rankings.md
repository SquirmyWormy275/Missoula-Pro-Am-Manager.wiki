# Ability Rankings

Manual per-tournament, per-competitor, per-event-category ranking for pro competitors. Drives heat generation order so faster cutters land in the same heat and slower cutters don't dilute the flight pace.

The manual stopgap for the AI-driven ability grouping that [[STRATHMARK Integration]] will eventually provide via `optimize_flight_for_ability()`.

---

## Model

`ProEventRank` — one row per competitor per event category per tournament.

| Field | Type |
|---|---|
| `id` | Integer PK |
| `tournament_id` | FK |
| `competitor_id` | FK pro_competitors |
| `event_category` | String |
| `rank` | Integer (1 = best) |

Unique on `(tournament_id, competitor_id, event_category)`.

---

## Nine event categories

1. `springboard` — covers all springboard events; heat generator differentiates by event name when grouping
2. `pro_1board`
3. `3board_jigger`
4. `underhand`
5. `standing_block`
6. `obstacle_pole`
7. `singlebuck`
8. `doublebuck`
9. `jack_jill`

Unranked competitors are placed **after** ranked ones during heat generation.

---

## UI

`/scheduling/<tid>/ability-rankings`

Drag-and-drop (SortableJS) — two zones per event category:

- **Ranked** (ordered list, 1 at top)
- **Unranked** (pool)

Drag between zones; order within Ranked determines rank.

Template: `templates/scheduling/ability_rankings.html`.

---

## College Birling pre-seeding

The same UI also captures **College Birling pre-seedings** per school, stored as `pre_seedings` in the Birling event's `payouts` JSON. See [[Birling]].

---

## How it affects heat generation

`services/heat_generator.py` → `_generate_event_heats()` queries `ProEventRank` for the event category, orders competitors by `rank`, unranked last. The snake-draft then distributes in rank order so heat 1 has the projected podium.

---

## Related pages

- [[Heats and Flights]] — Heat generation mechanics
- [[STRATHMARK Integration]] — Planned AI replacement
- [[Pro Competition]] — Saturday flight format
- [[Birling]] — College pre-seedings share this UI
