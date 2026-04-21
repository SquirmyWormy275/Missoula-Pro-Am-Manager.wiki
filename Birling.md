# Birling

Log rolling. Two competitors on a floating log, last one standing wins. Historically the crowd favorite — always the **last college event on Friday**.

---

## College only

Pro Birling has been **removed** from the pro event list (`config.py` PRO_EVENTS does not include birling, per the 2026-01-25 changelog). `services/birling_bracket.py` remains in the codebase for college use.

---

## Format

- **Double-elimination bracket**
- **Gender-segregated** — separate men's and women's brackets
- **Pre-seeded** — judge sets seedings before the competition begins
- **Runs to top 6** positions
- **Always the last event** on Friday

Pre-seedings are stored per-school in `Event.payouts` JSON as `pre_seedings` (reusing the JSON field pattern common to state-events like [[Pro-Am Relay]] and [[Partnered Axe Throw]]).

---

## Bracket mechanics

Implementation: `services/birling_bracket.py` → `BirlingBracket` class.

### Winners' bracket

Standard single-elim. Winner of each match advances; loser drops to the losers' bracket.

### Losers' bracket

Losers from winners' rounds enter the losers' bracket. One more loss = eliminated. Winners of each losers' round advance through that side.

### Grand finals

Winners' bracket champion vs losers' bracket champion. If the losers' bracket champion wins the first grand final match, a **reset match** is played — the winners' bracket champion's first loss. If they win, they're the overall champion. If they lose again, the losers' bracket champion takes it.

### Position determination

By elimination order:

- 1st = last standing
- 2nd = runner-up in grand finals
- 3rd = losers' bracket losing semifinalist
- 4th, 5th, 6th = further back in losers' bracket elimination order

---

## Naming convention

Match IDs follow `W{r}_{m}` for winners' round, `L{r}_{m}` for losers' round:

- `W0_0` = first winners' round, first match
- Advance rule: `W{r}_{m}` → `W{r+1}_{m//2}` (next round, halved match index)
- Losers drop: `W{r}` losers → `L{r-1}_...` (losers' round index `r-1`)

The advance logic lives in `_advance_winner`, `_drop_to_losers`, `_advance_loser_winner` methods.

---

## Routes

| Route | Purpose |
|---|---|
| `/scoring/<tid>/birling/<eid>/bracket` | Bracket viewer (screen) |
| `/scoring/<tid>/birling/<eid>/print` | Blank bracket printable for the pond judge (V2 — PR #44) |
| `/scoring/<tid>/birling/<eid>/advance` | POST: record match result, advance bracket |
| `/scoring/<tid>/birling/<eid>/undo` | POST: undo most recent match (V2.8.0) |

Templates: `birling_bracket.html`, `birling_print.html`.

---

## On heat sheets

V2.8.0 added rendered bracket display to heat sheet print pages:

- Winners' bracket
- Losers' bracket
- Grand finals
- Placement table (1st through 6th)

So the judge at the pond has the full visual context without switching between screens.

---

## Pro-side note

Any codebase reference to "pro birling" should be treated as suspect. The event was removed from `PRO_EVENTS` intentionally. Verify no templates, database records, or service code contain hardcoded references that could create phantom data.

---

## Related pages

- [[College Competition]] — Friday event order
- [[Events Reference]] — Full event catalog
- [[Tournament Format]] — Day structure
