# Tournament Format

The Missoula Pro-Am is a uniquely formatted timbersports competition held over two consecutive days:

| Day | Division | Format |
|---|---|---|
| **Friday** | College | Heats run in solid, sequential batches (all men's single buck, then all women's single buck, etc.) |
| **Saturday** | Professional | Flight system — heats from different events are interleaved for crowd variety |

The two days use the same stand infrastructure but different scheduling philosophies.

---

## Why the formats differ

The college show prioritizes **efficient adjudication** — running a full event block lets judges, wood crew, and timekeepers focus on one rule set at a time.

The pro show prioritizes **crowd engagement** — a spectator never watches the same event twice in a row. Flights rotate underhand, springboard, sawing, and climbing heats so the audience always has something new happening.

---

## Tournament lifecycle

A `Tournament` record progresses through four states:

```
setup → college_active → pro_active → completed
```

| State | What happens |
|---|---|
| `setup` | Teams imported, pro competitors registered, events configured, heats generated, flights built |
| `college_active` | Friday is live — score entry open on college heats |
| `pro_active` | Saturday is live — score entry open on pro flights |
| `completed` | All events finalized, payouts settled, final standings published |

The tournament detail page surfaces a workflow stepper and phase-based action panels (Before Show / Game Day / After Show) keyed to this state.

---

## Dates stored per tournament

Three separate date fields — each independently editable during setup:

- `college_date` — Friday (main college day)
- `pro_date` — Saturday (main pro day)
- `friday_feature_date` — Optional evening session for special or spillover events (see [[Friday Night Feature]])

---

## Two competitor pools, one schema

Every scheduling primitive — `Event`, `Heat`, `EventResult` — uses a `competitor_type` discriminator (`'college'` or `'pro'`) rather than separate tables. The type tells the code which competitor model to query.

This lets the same heat generator, flight builder, scoring engine, and heat-sheet templates serve both divisions without polymorphic inheritance. See [[Architecture]] for the rationale.

---

## Day-split events

Two events straddle both days by rule:

| Event | Run 1 | Run 2 | Day-2 placement |
|---|---|---|---|
| **Chokerman's Race** | Friday, end of day, **before Birling** | **Saturday (non-negotiable)** | End of last flight |
| **Speed Climb** | Friday, normal position | **Saturday** | Round-robin via college-overflow integration |

Stands swap between Run 1 and Run 2 (Chokerman: Course 1 ↔ Course 2; Speed Climb: Pole 2 ↔ Pole 4) so no competitor runs the same course twice. The heat generator handles the swap automatically.

**Caber Toss** has `requires_dual_runs=True` but does NOT split — both runs run on Friday. The day-split rule applies only to Chokerman and Speed Climb.

See [[Heats and Flights]] for dual-run scheduling mechanics.

---

## Saturday college overflow

When Friday scheduling runs long, a predetermined priority list governs which college events can roll to Saturday. The list is ordered by preference (top = most likely to roll first):

1. Men's Standing Block Speed
2. Men's Standing Block Hard Hit
3. Women's Standing Block Speed
4. Women's Standing Block Hard Hit
5. Men's Obstacle Pole

Overflow events are **judged and scored as normal college events** — points count toward college individual and team standings. The flight builder's `integrate_college_spillover_into_flights()` places them round-robin across Saturday flights, or at a judge-selected position.

---

## Related pages

- [[College Competition]] — Full Friday ruleset
- [[Pro Competition]] — Full Saturday ruleset
- [[Friday Night Feature]] — Optional evening session
- [[Events Reference]] — Event catalog with scoring types
