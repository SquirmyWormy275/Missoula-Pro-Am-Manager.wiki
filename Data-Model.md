# Data Model

Field-level schema reference. For architectural patterns and rationale see [[Architecture]]. Authoritative source: the `models/` directory.

---

## Tournament

Root entity for one year's competition.

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `name` | String | e.g. `"Missoula Pro Am"` |
| `year` | Integer | e.g. `2026` |
| `college_date` | Date | Friday |
| `pro_date` | Date | Saturday |
| `friday_feature_date` | Date, nullable | See [[Friday Night Feature]] |
| `status` | String | `setup` / `college_active` / `pro_active` / `completed` |
| `providing_shirts` | Boolean | Controls shirt_size collection on pro entry |
| `schedule_config` | Text (JSON) | Helper: `get_schedule_config()` / `set_schedule_config()` |
| `created_at` / `updated_at` | DateTime | |

Relationships cascade-delete to Team, CollegeCompetitor, ProCompetitor, SchoolCaptain, WoodConfig, Event.

---

## Team (college only)

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `tournament_id` | FK | |
| `team_code` | String | e.g. `UM-A`. Unique with tournament_id |
| `school_name` | String | |
| `school_abbreviation` | String | |
| `total_points` | Float | Sum of member individual_points; updated via `recalculate_points()` |
| `status` | String | `active` or `invalid` |
| `validation_errors` | Text (JSON) | Structured error list — see `TeamValidator` |

Properties: `member_count`, `male_count`, `female_count`, `is_valid`.

Rules enforced: minimum 2 per gender, maximum 8 total.

---

## CollegeCompetitor

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `tournament_id` | FK | |
| `team_id` | FK | |
| `name` | String(100) | `@validates` truncates at `MAX_NAME_LENGTH` |
| `gender` | String(1) | `M` or `F` |
| `individual_points` | Float | |
| `events_entered` | Text (JSON list) | Stores event **names** (strings), not IDs. Resolvers must fall back from ID → name |
| `partners` | Text (JSON dict) | `{event_id: partner_name}` |
| `gear_sharing` | Text (JSON dict) | `{event_id: partner_name}` or `{event_id: 'group:<name>'}` |
| `strathmark_id` | String(50), nullable, indexed | Populated by [[STRATHMARK Integration]] when a global name match exists |
| `portal_pin_hash` | String, nullable | For competitor portal PIN gate |
| `status` | String | `active` or `scratched` |

Properties: `closed_event_count` (name-set intersection against CLOSED event names — enforces 6-event cap).

---

## ProCompetitor

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `tournament_id` | FK | |
| `name` | String(100) | |
| `gender` | String(1) | |
| `address`, `phone`, `email`, `shirt_size` | String | |
| `is_ala_member` | Boolean | Self-reported |
| `pro_am_lottery_opt_in` | Boolean | |
| `is_left_handed_springboard` | Boolean | |
| `springboard_slow_heat` | Boolean | Dedicated slow-cutter heat |
| `events_entered` | Text (JSON) | Stores event names (strings) |
| `entry_fees` | Text (JSON dict) | `{event_id: amount}` |
| `fees_paid` | Text (JSON dict) | `{event_id: bool}` |
| `gear_sharing` | Text (JSON dict) | Supports `'group:<name>'` and `'using:<name>'` prefixes |
| `partners` | Text (JSON dict) | |
| `total_earnings` | Float | |
| `payout_settled` | Boolean | |
| `strathmark_id` | String(50), nullable, indexed | Generated at registration |
| `portal_pin_hash` | String, nullable | |
| `status` | String | |
| **Import tracking:** `submission_timestamp`, `gear_sharing_details`, `waiver_accepted`, `waiver_signature`, `notes`, `total_fees`, `import_timestamp` | | Populated by `registration_import.py` |

Properties: `total_fees_owed`, `total_fees_paid`, `fees_balance`.

---

## Event

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `tournament_id` | FK | |
| `name` | String | |
| `event_type` | String | `college` or `pro` |
| `gender` | String, nullable | `M`, `F`, or NULL (not segregated) |
| `scoring_type` | String | `time` / `score` / `distance` / `hits` / `bracket` |
| `scoring_order` | String | `lowest_wins` or `highest_wins` |
| `is_open` | Boolean | College OPEN/CLOSED |
| `is_handicap` | Boolean | Championship vs Handicap (Speed events only) |
| `is_partnered` | Boolean | |
| `partner_gender_requirement` | String | `same` / `mixed` / `any` |
| `requires_dual_runs` | Boolean | |
| `requires_triple_runs` | Boolean | |
| `stand_type` | String | Keys into `STAND_CONFIGS` |
| `max_stands` | Integer | |
| `has_prelims` | Boolean | |
| `payouts` | Text (JSON) | Normally `{position: amount}`; **repurposed for state** by relay/axe/birling |
| `status` | String | |
| `is_finalized` | Boolean | Scoring locked; payouts distributed |

Property: `uses_payouts_for_state` — blocks payout UI for relay/axe/birling.

---

## EventResult

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `event_id` | FK | |
| `competitor_id` | Integer | **NOT a FK** — polymorphic via `competitor_type` |
| `competitor_type` | String | `college` or `pro` |
| `competitor_name` | String | Denormalized for performance |
| `partner_name` | String, nullable | |
| `result_value` | Float | Primary sort value |
| `result_unit` | String | |
| `run1_value`, `run2_value` | Float, nullable | Dual-run events |
| `run3_value` | Float, nullable | Triple-run cumulative events |
| `best_run` | Integer | Which run scored |
| `t1_run1`, `t2_run1`, `t1_run2`, `t2_run2` | Float, nullable | Dual-judge timer inputs |
| `tiebreak_value` | Float, nullable | Throwoff result |
| `throwoff_pending` | Boolean | Blocks finalization |
| `handicap_factor` | Float, default 0.0 | STRATHMARK start mark; 0.0=scratch |
| `predicted_time` | Float, nullable | STRATHMARK predicted completion |
| `final_position` | Integer | |
| `points_awarded` | Numeric | College placement points (supports fractional) |
| `payout_amount` | Numeric | Pro payout |
| `is_flagged` | Boolean | Statistical outlier |
| `status` | String | `pending` / `completed` / `scratched` / `dnf` |
| `status_reason` | Text, nullable | Scratch/DNF reason |
| `version_id` | Integer | Optimistic locking |

---

## Heat

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `event_id` | FK | |
| `heat_number` | Integer | 1-indexed within event |
| `run_number` | Integer | 1 or 2 (dual-run events) |
| `competitors` | Text (JSON list) | **Authoritative** list of competitor IDs |
| `stand_assignments` | Text (JSON dict) | `{competitor_id: stand_number}` |
| `status` | String | |
| `version_id` | Integer | Optimistic locking |
| `locked_by_user_id` | FK users, nullable | Concurrent score entry exclusion |
| `locked_at` | DateTime, nullable | |
| `flight_id` | FK flights, nullable | |
| `flight_position` | Integer, nullable | 1-based display order within flight |

Methods: `get_competitors()`, `set_competitors()`, `add_competitor()`, `remove_competitor()`, `sync_assignments(competitor_type)` (keeps `HeatAssignment` rows in sync), `acquire_lock(user_id)`, `release_lock()`, `is_locked()`.

---

## HeatAssignment

Shadow table — read by validation service only. `Heat.competitors` is authoritative.

| Field | Type |
|---|---|
| `id` | Integer PK |
| `heat_id` | FK |
| `competitor_id` | Integer |
| `competitor_type` | String |
| `stand_number` | Integer |

---

## Flight

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `tournament_id` | FK | |
| `flight_number` | Integer | |
| `name` | String | |
| `status` | String | |
| `notes` | Text | |

Properties: `heat_count`, `event_variety`. The flight builder assigns `heat.flight_id` directly.

---

## User

| Field | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `username` | String unique | |
| `password_hash` | String | |
| `role` | String | See [[User Roles]] |
| `created_at` | DateTime | |

Properties: `is_admin`, `is_judge`, `can_score`, `can_register`, etc.

---

## AuditLog

Immutable append-only trail.

| Field | Type |
|---|---|
| `id` | Integer PK |
| `user_id` | FK users, nullable |
| `action` | String |
| `target_type` | String |
| `target_id` | Integer |
| `details` | Text (JSON) |
| `ip_address` | String |
| `user_agent` | String |
| `created_at` | DateTime |

Writer: `services/audit.log_action()` — best-effort; never blocks the caller.

---

## SchoolCaptain

| Field | Type |
|---|---|
| `id` | Integer PK |
| `tournament_id` | FK |
| `school_name` | String |
| `pin_hash` | String |
| `created_at` | DateTime |

Unique constraint on `(tournament_id, school_name)`. Methods: `has_pin`, `set_pin()`, `check_pin()`.

---

## WoodConfig

Per-tournament, per-event-category wood species/size. See [[Virtual Woodboss]] for key conventions.

| Field | Type |
|---|---|
| `id` | Integer PK |
| `tournament_id` | FK |
| `config_key` | String |
| `species` | String |
| `size_value` | Float |
| `size_unit` | String, default `'in'` |
| `notes` | Text |
| `count_override` | Integer, nullable |

Unique constraint: `uq_wood_config_tournament_key` on `(tournament_id, config_key)`.

---

## ProEventRank

| Field | Type |
|---|---|
| `id` | Integer PK |
| `tournament_id` | FK |
| `competitor_id` | FK pro_competitors |
| `event_category` | String |
| `rank` | Integer (1 = best) |

Unique on `(tournament_id, competitor_id, event_category)`. Nine categories: `springboard`, `pro_1board`, `3board_jigger`, `underhand`, `standing_block`, `obstacle_pole`, `singlebuck`, `doublebuck`, `jack_jill`.

---

## PayoutTemplate

**Tournament-independent.** Reusable payout configuration.

| Field | Type |
|---|---|
| `id` | Integer PK |
| `name` | String unique |
| `payouts` | Text (JSON dict) |
| `created_at` | DateTime |

Methods: `get_payouts()`, `set_payouts(d)`, `total_purse()`.

---

## Key relationships summary

```
Tournament
  ├── Team (1:many, cascade)
  │     └── CollegeCompetitor (via team_id)
  ├── CollegeCompetitor (1:many, cascade)
  ├── ProCompetitor (1:many, cascade)
  │     └── ProEventRank (1:many)
  ├── SchoolCaptain (1:many, cascade)
  ├── WoodConfig (1:many, cascade-orphan)
  └── Event (1:many, cascade)
        ├── Heat (1:many, cascade)
        │     └── HeatAssignment (1:many; shadow)
        └── EventResult (1:many, cascade)

Flight                     # tournament-scoped; Heat.flight_id FK
PayoutTemplate             # standalone; tournament-independent
User                       # back-office auth
AuditLog                   # append-only trail
```

---

## Related pages

- [[Architecture]] — Patterns and rationale
- [[Migration Protocol]] — Mandatory for schema changes
- [[Events Reference]] — Event-level details
