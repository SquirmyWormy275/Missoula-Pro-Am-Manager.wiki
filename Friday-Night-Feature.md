# Friday Night Feature

An **optional evening session** on Friday — hosted only when the Pro-Am has special events to showcase or scheduling needs spillover capacity.

From the original requirements doc:

> The Friday Night Feature is run whenever there is either a set of special events, or there needs to be spillover due to scheduling. When we are designing the schedule, we will build this separately.

---

## Typical events

If hosted, the session usually includes:

- **Collegiate 1-Board Springboard**
- **Pro 1-Board Springboard**
- **Pro 3-Board Jigger**

Each event is configured independently — no requirement to host all three.

---

## When it's hosted

- When a tournament registers special events that don't fit the main Friday/Saturday flow
- When the Friday schedule runs long and some events need an evening slot

The `Tournament.friday_feature_date` field records the date. If NULL, no Friday Night Feature is hosted that year.

---

## Scheduling

Configured **separately** from both the main college and pro schedules. The Friday Feature is its own block — neither a college solid-batch nor a pro flight.

Accessible at `/scheduling/<tid>/friday-feature`.

Configuration is persisted as JSON in `instance/friday_feature_{tournament_id}.json` (gitignored).

### Known gap

The Friday Night Feature has:

- ✅ Route (`routes/scheduling/friday_feature.py`)
- ✅ Config storage (JSON in instance/)
- ✅ UI template (`templates/scheduling/friday_feature.html`)
- ✅ Springboard dummy day-split in Virtual Woodboss (V2.8.0 — 2-board / 1-board / 3-board buckets per day)

But does NOT yet have:

- ❌ Dedicated heat generation logic
- ❌ Dedicated flight integration

Heats and flights for Friday Feature events must currently be managed manually or via the standard event/heat flow.

See [[Known Gaps]] for the full tracker.

---

## Wood planning

Virtual Woodboss (V2.8.3) correctly splits springboard dummies into `2-board`, `1-board`, and `3-board` buckets **per day** to prevent double-counting. A Saturday Pro 1-Board cutter doesn't consume the same dummy as a Friday Feature 1-Board cutter — they're counted separately.

See [[Virtual Woodboss]] for the `_detect_friday_feature_springboard` helper that powers this.

---

## Related pages

- [[Tournament Format]] — Three date fields on Tournament
- [[Events Reference]] — Event scoring types
- [[Virtual Woodboss]] — Springboard dummy count
- [[Known Gaps]] — Heat generation and flight integration pending
