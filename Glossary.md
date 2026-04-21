# Glossary

Domain terms that show up across the app, docs, and wiki.

---

## Competition terms

**ALA** — American Lumberjack Association. Pro competitors self-report membership on the entry form; an annual ALA report is generated and emailed.

**Belle of the Woods** — The top individual woman across all college events. See [[College Competition]].

**Birling** — Log rolling. Two competitors on a floating log; last standing wins. College-only, double-elimination, pre-seeded, always the last event on Friday. See [[Birling]].

**Bull of the Woods** — The top individual man across all college events. See [[College Competition]].

**Bullseye** — Highest-scoring ring on an axe throw target. Used as secondary tiebreaker for Axe Throw events.

**Cookie Stack** — Pro event. Stack sliced wood rounds (cookies) on a standing block target. Shares 5 stands with Standing Block — mutually exclusive. Not gender-segregated.

**Chokerman's Race** — College timed event on a logging-courses simulation. Two runs required; **Run 2 is always on Saturday**, end of last flight. Stands swap between runs (Course 1 / Course 2).

**Double Buck** — Partnered hand-sawing event. Two competitors, same gender, cutting one log with a two-person saw.

**Hard Hit** — College chopping event variant scored by **number of axe strikes** (fewest wins). Always Championship format — never Handicap. Applies to Underhand, Standing Block, 1-Board.

**Hot Saw** — Pro event on modified chainsaws (often custom-built). Uses 4 stands (1-4).

**Jack & Jill** — Partnered hand-sawing event. One man + one woman. Mixed-gender by definition. Not gender-segregated in pro division.

**Obstacle Pole** — Timed event on a course with varying obstacles. College: two runs. Pro: **one run only.**

**Peavey Log Roll** — College OPEN event. Peavey is the pike-like tool; competitors roll a log down a course with it. Mixed-gender partnered event.

**Pro-Am Relay** — The event the show is named for. See [[Pro-Am Relay]].

**Pulp Toss** — College OPEN event. Competitors toss pulp logs over a bar. Mixed-gender partnered.

**Scratch** — A competitor who didn't start the event. In handicap scoring, `handicap_factor=0.0` means scratch (no mark); result is excluded from positional sorting.

**Single Buck** — Hand-sawing event. One competitor, two-person saw. Shares 8 stands with Double Buck and Jack & Jill.

**Speed Climb** — College timed climbing event. Two runs; Pole 2 ↔ Pole 4 swap; **Run 2 is always on Saturday**.

**Springboard** — Chopping event where the competitor cuts notches into a vertical post, inserts boards, stands on them, and chops a block at the top. Categories: 1-board, 2-board, 3-board. 4 dummies, 3 uses each.

**Standing Block** — Chopping event on a vertical block. Shares 5 stands with Cookie Stack — mutually exclusive.

**Stock Saw** — Unmodified production chainsaw event. Uses 2 stands (1-2).

**Timbersports** — Umbrella term for competitive events derived from logging trades. All events at the Pro-Am are timbersports events.

**Throwoff** — A runoff round between tied competitors when the tiebreak rules don't resolve. Judge records `tiebreak_value` on each tied `EventResult`. Finalization is blocked while `throwoff_pending=True`.

**Underhand** — Chopping event where the competitor stands on top of a horizontal log and chops downward between their feet.

---

## Format and scheduling terms

**Championship** — Format where every competitor starts simultaneously, no time adjustment. The default for all events. Contrast with Handicap.

**CLOSED event** — College event an athlete must pre-register for. **6-event cap per athlete applies.**

**Day 1 / Day 2** — Friday = college, Saturday = pro. See [[Tournament Format]].

**Dual-run** — Events with two runs on swap stands/poles/courses. Best time wins.

**Flight** — An ordered sequence of heats forming a block of the pro Saturday show. Default 8 heats. Enables crowd-variety pacing.

**Friday Night Feature** — Optional Friday evening session for special or spillover events. See [[Friday Night Feature]].

**Gender-segregated** — Men's and women's heats run separately. Default for both divisions. Five pro events are exceptions (Jack & Jill, Pro 1-Board, Obstacle Pole, Cookie Stack, + Pro Birling which isn't hosted).

**Handicap** — Format where competitors receive staggered start times based on predicted performance. Goal: all finish near the same moment. Supported for Underhand Speed, Standing Block Speed, Springboard (not Hard Hit variants). See [[STRATHMARK Integration]].

**Heat** — One run of one event on a specific set of stands. See [[Heats and Flights]].

**Heat sheet** — Printable document listing the heats of one event or one flight, with competitors and stand assignments.

**Lottery** — Random draw for the Pro-Am Relay. $5 entry regardless of selection. See [[Pro-Am Relay]].

**OPEN event** — College event with no pre-registration. Come-and-go at start of day. 6-event cap doesn't apply. Sometimes reconfigured as CLOSED. See [[College Competition]].

**Partnered event** — Event that requires two competitors working together (sawing, throwing, rolling).

**Run 1 / Run 2** — In dual-run events, the first and second runs on swapped stands/courses.

**Saturday overflow** — College events that spill onto Saturday when Friday runs long. Priority-ordered list. See [[Tournament Format]].

**Scratch / DNF** — Statuses on `EventResult`. Scratch = didn't start. DNF = started but didn't complete. Both excluded from positional sorting.

**Throwoff** — See [[#Throwoff|Throwoff above]].

---

## Software terms

**Blueprint** — Flask's modular routing mechanism. Each concern has its own blueprint in `routes/`.

**Bootstrap** — First-run admin creation. Locks itself once any user exists. See [[User Roles]].

**Bull/Belle poll** — Live 30-second polling of the college standings via `/api/public/standings-poll/<tid>`.

**CSRF** — Cross-Site Request Forgery protection via Flask-WTF. All POST templates include `{{ csrf_token() }}`.

**Dual-judge timer** — Two timers per run, averaged. Used for speed events. Columns: `t1_run1`, `t2_run1`, `t1_run2`, `t2_run2`.

**Finalized** — `Event.is_finalized=True`. Scoring locked. Payouts distributed. Blocks further edits.

**Flight builder** — `services/flight_builder.py`. Greedy algorithm that orders pro heats into flights. See [[Heats and Flights]].

**Gear sharing** — See [[Gear Sharing]].

**HeatAssignment vs Heat.competitors** — Two representations of heat composition. `Heat.competitors` JSON is authoritative. `HeatAssignment` rows are a shadow table used only by validation. Call `heat.sync_assignments(type)` to keep them consistent.

**Kiosk** — `/portal/kiosk/<tid>` — 4-panel rotating TV display for the venue.

**Management blueprint** — A blueprint gated to `is_judge` via the `require_judge_for_management_routes` hook.

**Optimistic locking** — `version_id` column. Concurrent edit → `StaleDataError` → "reload" modal.

**Outlier flagging** — Results >3σ from mean get `is_flagged=True` with a ⚠ badge.

**Portal** — Public-facing unauthenticated view for spectators, competitors, and school captains. See [[Portals]].

**Preflight** — Pre-scheduling validation via `services/preflight.py`. See [[Heats and Flights]].

**School captain** — One PIN-protected account per school per tournament, covering all teams from that school. See [[Portals]].

**Service worker** — `static/sw.js`. Offline cache + IDB queue + Background Sync.

**Snake draft** — Heat distribution algorithm: competitors ranked, then alternately assigned to heats in forward-then-reverse order to balance heat strength.

**Snake-draft with ability ranking** — Snake-draft ordered by `ProEventRank` rank values instead of registration order.

**STRATHEX** — The parent Tournament Management System platform. This app is the pilot.

**STRATHMARK** — Handicap calculator and prediction engine. See [[STRATHMARK Integration]].

**Stand** — Physical cut station. Stand count per event is in `STAND_CONFIGS` (see [[Events Reference]]).

**Throwoff workflow** — Tie-resolution runoff. Sets `throwoff_pending=True` until judge records `tiebreak_value`.

**Version ID** — Optimistic locking sentinel. See [[#Optimistic locking]].

**Virtual Woodboss** — Material planning tool. See [[Virtual Woodboss]].

---

## Related pages

- [[Home]]
- [[Events Reference]]
- [[Tournament Format]]
