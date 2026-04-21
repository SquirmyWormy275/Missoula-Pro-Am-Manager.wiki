# Events Reference

The full event catalog for both divisions, including scoring type, gender segregation, partnering rules, stand allocation, and special scheduling rules.

The authoritative in-code source is `config.py` — `COLLEGE_OPEN_EVENTS`, `COLLEGE_CLOSED_EVENTS`, `PRO_EVENTS`, and `STAND_CONFIGS`.

---

## Scoring types

| Type | Meaning | Best = |
|---|---|---|
| `time` | Fastest completion | Lowest time |
| `score` | Points accumulated (e.g., Axe Throw) | Highest score |
| `distance` | Furthest throw (e.g., Caber Toss) | Greatest distance |
| `hits` | Fewest axe strikes (Hard Hit events) | Lowest hit count |
| `bracket` | Double-elimination tournament (Birling) | Last standing |

---

## College events (Friday)

College events are split into two classifications. **The Pro-Am sometimes runs traditionally OPEN events as CLOSED to save time** — the classification is configurable per tournament.

### OPEN events

Open come-and-go format. No heat list, no competitor cap, no 6-event limit applies.

| Event | Scoring |
|---|---|
| Axe Throw | score |
| Peavey Log Roll | time |
| Caber Toss | distance |
| Pulp Toss | time |

### CLOSED events

Athletes sign up specifically. **Maximum 6 CLOSED entries per athlete**, enforced via `closed_event_count`.

| Event | Scoring | Notes |
|---|---|---|
| Underhand Hard Hit | hits | |
| Underhand Speed | time | Handicap-eligible |
| Standing Block Hard Hit | hits | |
| Standing Block Speed | time | Handicap-eligible |
| Single Buck | time | Partnered: no — solo |
| Double Buck | time | Partnered, same gender |
| Jack & Jill Sawing | time | Partnered, mixed-gender (1M + 1F) |
| Stock Saw | time | |
| Speed Climb | time | 2 runs; swap Pole 2/Pole 4; **Run 2 on Saturday** |
| Obstacle Pole | time | 2 runs; swap Pole 1/Pole 2 |
| Chokerman's Race | time | 2 runs; swap Course 1/Course 2; **Run 2 on Saturday, end of last flight** |
| Birling | bracket | Gender-segregated double-elim; **always last** |
| 1-Board Springboard | time | Handicap-eligible |

Mixed-gender partnered events (exceptions to college gender segregation): **Pulp Toss, Peavey Log Roll, Jack & Jill Sawing**. Each pair is 1 man + 1 woman.

Same-gender partnered: **Double Buck** (two men, or two women, from the same team).

---

## Pro events (Saturday)

The pro event list is not fixed — events are selected each year based on wood availability. Each event is independently configurable; there is no requirement to run both men's and women's versions of every event.

| Event | Scoring | Notes |
|---|---|---|
| Springboard | time | 4 dummies, 3 uses each; left-handed grouping required; handicap-eligible |
| Pro 1-Board | time | Not gender segregated |
| 3-Board Jigger | time | |
| Underhand | time | Handicap-eligible |
| Standing Block | time | Shares 5 stands with Cookie Stack — mutually exclusive; handicap-eligible |
| Stock Saw | time | Stands 1-2 only |
| Hot Saw | time | Stands 1-4 only |
| Single Buck | time | Solo; shares 8 hand-saw stands |
| Double Buck | time | Partnered, same gender; shares 8 hand-saw stands |
| Jack & Jill | time | Partnered, mixed gender; shares 8 hand-saw stands; not gender segregated |
| Partnered Axe Throw | score | Prelims pre-show + finals during show; see [[Partnered Axe Throw]] |
| Obstacle Pole | time | **ONE run only** (pro rule); not gender segregated |
| Cookie Stack | time | Shares 5 stands with Standing Block; not gender segregated |
| Pole Climb | time | |

**Pro Birling is NOT hosted** — removed from `PRO_EVENTS` in `config.py` per the 2026-01-25 changelog. Birling runs on Friday as a college event only.

### Pro events not gender-segregated

- Jack & Jill Sawing (by definition mixed)
- Pro 1-Board Springboard
- Obstacle Pole
- Cookie Stack

All other pro events run separate men's and women's heats.

---

## Stand allocation

From `config.STAND_CONFIGS`:

| Event | Stands |
|---|---|
| Springboard | 4 dummies, 3 uses each, handedness-aware |
| Underhand | 5 stands |
| Standing Block | 5 stands (**shared with Cookie Stack**) |
| Cookie Stack | 5 stands (**shared with Standing Block**) |
| Obstacle Pole | 2 sides (Pole 1, Pole 2) |
| Speed Climb | 2 poles (Pole 2, Pole 4) |
| Stock Saw | 2 stands (stands 1-2) |
| Hot Saw | 4 stands (stands 1-4) |
| Single Buck / Double Buck / Jack & Jill | 8 stands (two groups of 4; one group runs while the other sets up) |
| Partnered Axe Throw | 1 target (finals only — prelims held pre-show) |
| Birling | 1 pond |

**Standing Block ↔ Cookie Stack mutual exclusion** is enforced in the flight builder via `_CONFLICTING_STANDS`. Heats from these two events cannot share a flight slot.

---

## Special event rules

### Chokerman's Race, Obstacle Pole, Speed Climb (college)

Two runs on nearly similar courses. Stands swap between runs. **Fastest of the two times scores.** Speed Climb Run 2 and Chokerman Run 2 both run on Saturday; Obstacle Pole is single-run in 2026 (`requires_dual_runs=False`).

### Birling

- **College:** Gender-segregated. Separate men's and women's double-elimination brackets, pre-seeded before the competition, run to determine positions 1-6. Always the **last college event** on Friday.
- **Pro:** Not hosted.

### Partnered Axe Throw (pro)

Two-stage. All prelim pairs throw pre-show. Top 4 pairs advance. Finals run one pair per flight during the show. Schedule must accommodate amendment when the finalists are known. See [[Partnered Axe Throw]].

### Springboard (pro)

- **4 dummies**, each usable 3 times per event (12 total heat slots).
- **Left-handed cutters** must be assigned to the same dummy, spread across heats/flights.
- **Slow cutters** (4+ minute times) should be grouped together via `springboard_slow_heat` on `ProCompetitor` to avoid four consecutive four-minute heats.
- Wood calculations in [[Virtual Woodboss]] account for dummy count.

### Hand sawing (Single, Double, Jack & Jill — pro)

Share 8 stands in **two groups of 4**. One heat runs while the other group of 4 stands is reset. Heat generator produces heats of 4 competitors.

### Power sawing

**Stock Saw (college and pro):** stands 1 & 2 only (2 stands).
**Hot Saw (pro):** stands 1-4.

Both run on the same physical saw stands as the other power-saw event, but never simultaneously.

### Pro Obstacle Pole

**ONE run only** (unlike college which is two runs on Friday).

### Standing Block / Cookie Stack

**Same 5 stands.** Heats from these two events cannot run simultaneously or share a flight slot. The flight builder enforces this — any code touching heat generation or flight scheduling must respect it.

---

## Handicap format

Three pro chopping event categories support Championship vs Handicap format per `config.HANDICAP_ELIGIBLE_STAND_TYPES`:

- Underhand Speed
- Standing Block Speed
- Springboard

Hard Hit events (scoring_type `hits`) are **always Championship** — handicap does not apply.

The toggle appears in tournament setup under each eligible event. Handicap marks are computed by [[STRATHMARK Integration]] and stored in `EventResult.handicap_factor`; the scoring engine subtracts the mark from raw time before computing position.

---

## Related pages

- [[College Competition]] — Friday scoring and team rules
- [[Pro Competition]] — Saturday flight format
- [[Heats and Flights]] — Generation mechanics
- [[Virtual Woodboss]] — Wood planning per event
