# College Competition (Friday)

The college day runs as a **solid sequential batch of heats**. All of men's Single Buck runs before any women's Single Buck; Birling closes the day. This contrasts with the pro flight format — see [[Pro Competition]].

---

## Team structure

Teams are organized **by school**. A school can enter as many teams as it wants, lettered A/B/C:

- Example: University of Montana sends `UM-A` (6M 2F), `UM-B` (4M 4F), `UM-C` (3M 2F).
- Example: Colorado State sends `CSU-A` (2M 6F), `CSU-B` (5M 3F), `CSU-C` (4M 4F).

**Roster requirements per team:**

| Rule | Value |
|---|---|
| Minimum competitors per gender | 2 |
| Maximum total competitors | 8 |

A team that violates either rule is flagged as `status='invalid'` with structured errors stored in `Team.validation_errors`. The team still imports (partial-success pattern) so the operator can fix it via the team detail page.

### Team codes

Generated as `{SchoolAbbreviation}-{Letter}`. A built-in abbreviation dict covers common schools (UM, MSU, CSU, UI, OSU, UW, HSU, CP); others are generated from initials. Abbreviations can be overridden per team after import.

### One school, one captain

A `SchoolCaptain` PIN-protected account covers **all teams from that school** automatically (UM-A, UM-B, UM-C share one captain login). See [[Portals]] for the captain dashboard.

---

## Gender segregation

Men's and women's events run **separately** — there is a men's Underhand Hard Hit heat set and a women's Underhand Hard Hit heat set.

### Exceptions (mixed-gender partnered events)

Three events field one man + one woman per pair:

- Pulp Toss
- Peavey Log Roll
- Jack & Jill Sawing

**Double Buck** is partnered but **gender-segregated** — two men, or two women, from the same team.

---

## Partnered events

Partners are **deliberately assigned during the entry process**, not randomly drawn. The Excel college entry form captures partner pairings. For any pairing that is missing at import time, the registration import pipeline flags it as `unresolved` and the team detail page lets the judge assign or reassign.

Partner relationships are stored as `partners` JSON on `CollegeCompetitor` (`{event_id: partner_name}`), mirrored on the partner's record for bidirectional integrity.

---

## OPEN vs CLOSED events

College events are split into two classifications — the Pro-Am sometimes reclassifies traditionally OPEN events as CLOSED to save time.

| Classification | Cap per athlete | Schedule style |
|---|---|---|
| OPEN | Unlimited | Come-and-go at start of day; no fixed heat list |
| CLOSED | **6 events max** | Pre-generated heat list; athletes must be present |

Defaults (from `config.py`):

- **OPEN:** Axe Throw, Peavey Log Roll, Caber Toss, Pulp Toss
- **CLOSED:** everything else on the college side

Each tournament's setup page exposes a per-event toggle so traditionally-OPEN events can be flipped to CLOSED for that year's show.

**6-event cap enforcement:** `CollegeCompetitor.closed_event_count` filters the athlete's `events_entered` list against the set of CLOSED event names for the tournament. (This property was historically buggy — fixed 2026-04-10 in V2.8.2 after a name-vs-ID mismatch silently returned 0 for every athlete.)

---

## Scoring

### Individual placement points

The placement points table:

| Position | Points |
|---|---|
| 1st | **10** |
| 2nd | **7** |
| 3rd | **5** |
| 4th | **3** |
| 5th | **2** |
| 6th | **1** |
| 7th+ | 0 |

Fractional points occur in split ties — if two athletes tie for 1st, each gets `(10 + 7) / 2 = 8.5`.

### Team points

Team total = **sum of individual points** for all team members.

Example from the original requirements doc:

> Bill (UM-A) 24 + Steve (UM-A) 11 = **UM-A: 35**
> Sally (UM-B) 31 + Mary (UM-B) 19 = **UM-B: 50**
> Susan (UM-C) 9 = **UM-C: 9**

### Bull and Belle of the Woods

At the end of both days, the top 5 individual men and top 5 individual women across all college events are published:

- Top man = **Bull of the Woods**
- Top woman = **Belle of the Woods**

Also published: top 5 college teams overall.

The spectator portal includes a dedicated Bull & Belle view with live 30-second polling. See [[Portals]].

---

## Friday event order

1. **OPEN events first** — Axe Throw, Peavey Log Roll, Caber Toss, Pulp Toss (come-and-go)
2. **CLOSED events** — in configured order
3. **Chokerman's Race Run 1** — end of day, **before** Birling
4. **Birling** — always last (double-elimination bracket until complete)

Chokerman's Race Run 2 and Speed Climb Run 2 run on **Saturday** — see [[Tournament Format]].

---

## Birling (college)

- **Gender-segregated** — separate men's and women's brackets
- **Double-elimination** — top 6 positions determined
- **Pre-seeded** before the competition, with per-school ordering stored as `pre_seedings` in `Event.payouts` JSON
- Runs **last** on Friday
- Bracket viewer template: `birling_bracket.html`
- Blank bracket printable available for judges at the pond

Full bracket advance logic lives in `services/birling_bracket.py` — winners' bracket, losers' bracket, grand finals with possible reset. See [[Birling]].

---

## Final outputs

At the end of Friday and again at end of Saturday, printable reports:

- **Top 5 college teams** overall
- **Top 5 individual men** (Bull)
- **Top 5 individual women** (Belle)
- **Every single event's full results** (all positions)

Accessible from the reporting blueprint (`/reporting/<tid>/...`) with browser-printable and screen views.

---

## Related pages

- [[Events Reference]] — Full event catalog
- [[Scoring and Standings]] — Tiebreak rules, handicap, throwoffs, payouts
- [[Birling]] — Bracket mechanics
- [[Portals]] — Spectator and school captain views
