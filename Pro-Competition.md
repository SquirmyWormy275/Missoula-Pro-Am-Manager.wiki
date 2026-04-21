# Pro Competition (Saturday)

The pro show runs on a **flight system** — heats from different events are interleaved to maintain crowd variety. This is the defining contrast with Friday's solid-batch college format (see [[College Competition]]).

---

## Why flights exist

The original requirements doc states:

> The Professional show runs on a "Flight" system, where a heat from each event is worked in to give the crowd a variety of events to watch at a fast pace.

A well-built flight cycles through Springboard → Women's Single Buck → Men's Underhand → Cookie Stack → ... so the audience always has something new happening. Flights don't have to contain exactly one heat from each event — a fast-paced, popular event like Obstacle Pole (two competitors per heat, many heats total) can appear 2 or 3 times in a single flight.

---

## Registration

Pro competitors register **individually**, unlike college where schools submit team rosters.

**Captured fields:**

- Name, gender, address, phone, email
- Shirt size (only if `tournament.providing_shirts=True` — the show decides each year)
- ALA (American Lumberjack Association) self-reported membership status
- Pro-Am Relay lottery opt-in ($5 entry regardless of selection)
- Left-handed springboard flag
- Springboard slow-heat flag (4+ minute cutter)
- Events entered (each with its own entry fee)
- Partner names for partnered events
- Gear-sharing partner + event list (see [[Gear Sharing]])
- Waiver acceptance + signature

**Entry fees:** per-event, variable amounts. Stored as `entry_fees` JSON on `ProCompetitor`; payment status in `fees_paid` JSON. The [[Fee Tracker]] dashboard lists outstanding balances per competitor with mark-paid toggles.

**Entry sources:**

- **Manual form** (`routes/registration.py` → `new_pro_competitor`)
- **Excel upload** from Google Form export — parsed by `services/pro_entry_importer.py` with upload → review → confirm workflow
- **Enhanced importer** (`services/registration_import.py`) handles dirty files: garbage partner detection, first-name fuzzy matching, gear text parsing, timestamp dedup, gender-event cross-validation, gear inference from partnerships

---

## Gender segregation

Men's and women's events run separately — e.g. separate men's Underhand and women's Underhand heats.

### Pro exceptions (NOT gender-segregated)

Five events field competitors regardless of gender:

- **Jack & Jill Sawing** (mixed by definition)
- **Pro 1-Board Springboard**
- **Obstacle Pole**
- **Cookie Stack**
- Pro **Birling** would be not-segregated — but pro Birling is not hosted (see [[Events Reference]])

The `partner_gender_requirement` field on `Event` controls partnering rules: `'same'`, `'mixed'`, or `'any'`.

---

## Partnered events

Three pro partnered events:

| Event | Gender rule |
|---|---|
| Double Buck | Same gender |
| Partnered Axe Throw | Any combination |
| Jack & Jill Sawing | Mixed (1M + 1F) |

Partners are listed on the entry form. If a partner is not explicitly listed, the system **auto-assigns** via `services/partner_matching.py` — bidirectional validation, gender rule enforcement, and fallback logic for odd-count pools flagged via [[Preflight]].

---

## Scoring

There is **no show-wide point tracking** for pro competitors — unlike college, pros don't accumulate individual or team points across events.

What IS tracked:

- **Per-event results and placing**
- **Payouts** per placing per event (configurable up to 10th place)
- **Settlement status** — which payouts have been handed out (`payout_settled` on `ProCompetitor` + Mark Paid toggle on the payout summary page)

**End-of-show output:** printable full results for every event, and a full payout summary report with settlement status.

See [[Scoring and Standings]] for payout configuration and the [[Fee Tracker]] for entry-fee collection.

---

## Flight mechanics

Default: **8 heats per flight**.

The greedy algorithm in `services/flight_builder.py` optimizes for:

- **Event variety** — no two consecutive heats from the same event unless the event is Obstacle-Pole-scale fast
- **Competitor spacing** — minimum 4 heats between a competitor's own appearances (target: 5)
- **Springboard flight opener** — a springboard heat is promoted to position 0 of each flight block (`_promote_springboard_to_flight_start`)
- **Standing Block ↔ Cookie Stack mutual exclusion** (shared stands; enforced via `_CONFLICTING_STANDS`)
- **Per-event sequential ordering** — heats within any event appear in ascending heat_number order

See [[Heats and Flights]] for the full algorithm.

### Ability grouping

Critical for Springboard. Slow cutters (4+ minute times) should be grouped together to avoid four consecutive four-minute heats diluting the flight pace. The `optimize_flight_for_ability()` hook in `flight_builder.py` is the designated integration point for [[STRATHMARK Integration]] predictions — currently a no-op stub.

`ProEventRank` (per-tournament, per-competitor, per-event-category) supports manual ability ranking via the `/scheduling/<tid>/ability-rankings` drag-and-drop UI. Nine categories: springboard, pro_1board, 3board_jigger, underhand, standing_block, obstacle_pole, singlebuck, doublebuck, jack_jill.

---

## Stand constraints

See [[Events Reference]] for the full table. Key pro-specific notes:

- **Springboard** — 4 dummies, 3 uses each; left-handed cutters assigned to same dummy spread across heats
- **Hand saws** (Single, Double, Jack & Jill) — 8 stands, two groups of 4; one heat runs while the other group sets up
- **Stock Saw** — stands 1-2 only (both pro and college)
- **Hot Saw** — stands 1-4
- **Pro Obstacle Pole** — one run only (college has two)
- **Cookie Stack + Standing Block** — same 5 stands; cannot run concurrently

---

## Gear sharing

Competitors who share expensive equipment (springboards, hotsaws, single saws) declare gear-sharing partners and the events involved. The heat generator prevents sharing pairs from landing in the same heat. See [[Gear Sharing]] for the parse → review → audit → auto-fix workflow.

---

## Partnered Axe Throw

Split into pre-show prelims and in-show finals. Top 4 pairs from prelims advance. Finals run **one pair per flight**, which means the schedule must be amendable once finalists are known. Full state machine: prelims → finals → completed. See [[Partnered Axe Throw]].

---

## Pro-Am Relay

Fit into **one flight** on Saturday. Two 8-competitor teams, cross-division, cross-gender, no fixed roles. See [[Pro-Am Relay]].

---

## Related pages

- [[Flight Builder]] — Algorithm deep-dive
- [[Heats and Flights]] — Generation mechanics
- [[Events Reference]] — Full event catalog
- [[Gear Sharing]] — Heat-conflict avoidance
- [[Fee Tracker]] — Entry fee collection
- [[Partnered Axe Throw]] — Prelim/final state machine
- [[Pro-Am Relay]] — Cross-division showcase
