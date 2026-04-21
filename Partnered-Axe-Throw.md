# Partnered Axe Throw

A pro-side event split into **pre-show prelims** and **in-show finals**. Two-stage state machine.

---

## Format

From the original requirements doc:

> Partnered Axe throw will be split into two parts: pre show preliminaries and the finals held during the show. All teams will throw off prior to the show, and the top 4 teams will throw at some point during the show. One team will throw off at some point during each flight. This means there needs to be a way to easily amend the schedule with the teams that made the finals.

### Stage 1 — Prelims (pre-show)

- All registered partner pairs throw
- Scores recorded per pair (sum of individual hits)
- Top 4 pairs advance to finals
- Everyone else gets their prelim score as their final placement (5th through Nth)

### Stage 2 — Finals (during show)

- 4 finalist pairs throw during the pro show
- **One pair per flight** — schedule must be amendable once finalists are known
- Finals score overrides prelim score for the advancing pairs
- Final positions 1-4 determined by finals results

### Stage 3 — Completed

Full standings combine:

- **Positions 1-4** from finals
- **Positions 5+** from prelim standings (sorted by prelim score)

---

## State machine

Implementation: `services/partnered_axe.py` → `PartneredAxeThrow` class.

```
registered → prelims_active → prelims_complete → finals_active → finals_complete → completed
```

State stored in `Event.payouts` JSON — same pattern as [[Pro-Am Relay]] and [[Birling]] (payout field repurposed for state; `Event.uses_payouts_for_state` blocks payout configuration UI for these events).

### State transitions

- `registered → prelims_active` — judge opens prelim scoring
- `prelims_active → prelims_complete` — all prelim scores entered, advance-to-finals triggered
- `prelims_complete → finals_active` — finalist pairs are determined, schedule amended to place them in flights
- `finals_active → finals_complete` — all 4 finals matches scored
- `finals_complete → completed` — final standings computed and published

---

## Scoring integration (V2.8.0)

Prelim scores sync to `EventResult` records — they're not just transient bracket state. This means:

- Prelim results appear on the event results page alongside final results
- Prelim scoring is inline on the event results page (not a separate modal)
- Audit trail captures prelim entries same as any other score

---

## Routes

| Route | Purpose |
|---|---|
| `/partnered-axe/<tid>/<eid>/` | Dashboard — state, progress, action buttons |
| `/partnered-axe/<tid>/<eid>/prelims` | Prelim scoring UI |
| `/partnered-axe/<tid>/<eid>/finals` | Finals scoring UI |
| `/partnered-axe/<tid>/<eid>/results` | Full combined standings |

---

## Schedule amendment

When finalists are known:

1. Judge opens the flight builder
2. Drags one finalist pair into one flight each (4 finals matches × 4 flights if 4 flights exist)
3. Heat sheets reprint with finals matches added

The requirements doc makes this non-negotiable:

> One team will throw off at some point during each flight.

---

## Related pages

- [[Pro Competition]] — Saturday flight format
- [[Events Reference]] — Event catalog
- [[Heats and Flights]] — Flight builder drag-and-drop
