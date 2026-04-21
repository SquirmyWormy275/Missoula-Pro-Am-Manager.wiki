# Gear Sharing

Pro competitors often share expensive or hard-to-travel equipment — Springboards, Hot Saws, Single Saws. Two competitors who share the same Hot Saw cannot be placed in the same heat, or they'd be competing on the same piece of equipment at the same time.

The Gear Sharing Manager is the service that parses, audits, and resolves these relationships across the pro entry flow.

---

## The business rules

From the original requirements doc:

> There needs to be an option to indicate whether or not you are sharing gear with another competitor and what events you will be sharing the equipment. Some competitors share expensive gear or gear that is difficult to travel with like Springboards, hotsaws, or single saws. **This is to prevent two competitors that are sharing from being put in the same heat.**

Two semantic variants exist on the entry form:

| Keyword | Meaning | Heat-split behavior |
|---|---|---|
| `SHARING` | Two distinct competitors share one piece of gear | **Must split into different heats** |
| `USING` | One competitor confirmed as partnered (partner pair) | **Must stay together in same heat** |

`USING` was introduced in V2.9.1 to fix a race-day blocker where partnered-pair confirmation was incorrectly treated as gear-sharing and split across heats.

Storage: `gear_sharing_details` free-text field on the entry form parses into `gear_sharing` JSON on `ProCompetitor` as `{event_id: partner_name}` or `{event_id: 'group:<name>'}` or `{event_id: 'using:<name>'}`.

---

## Pipeline

### 1. Parse

`services/gear_sharing.py` → `parse_gear_sharing_details(text, event_pool, name_index, self_name, entered_event_names)`:

- Tokenizes free-text input from the entry form
- Matches tokens against the tournament event pool
- Resolves partner names via fuzzy first-name match, Levenshtein ≤ 2, full-name exact match, 3+ token sliding-window fallback
- Returns `(gear_map, warnings)` for review

Equipment vocabulary scrubber recognizes "OP Saw," "Cookie Stack," "Single," "Double," "Hot Saw," "Jill," etc. so dirty form input doesn't leave noise tokens that no fuzzy match can resolve.

### 2. Review

`build_parse_review(tournament)` produces a judge-facing review page: each row is a candidate sharing or using relationship with resolution status.

- `/registration/pro/<tid>/gear-parse-review` — review page
- `pro_gear_parse_confirm` POST route — commit all confirmed parses

### 3. Audit

`build_gear_report(tournament)` returns:

```python
{
  'pro_pairs': [...],           # resolved sharing partners
  'pro_unresolved': [...],      # competitors with parse warnings still unresolved
  'pro_conflicts': [...],       # partners currently in the same heat (broken constraint)
  'unparsed_count': int,
  'college_constraints': [...], # college-side gear sharing
  'stats': {...}
}
```

Rendered on `templates/pro/gear_sharing.html` — judge UI with inline resolution controls.

### 4. Heat conflict auto-fix

`fix_heat_gear_conflicts(tournament)` runs **after** heat generation. Multi-pass algorithm:

- For each conflicting pair, attempt a swap with another competitor in the same run
- Preserve heat size, gender, handedness, other gear-sharing constraints
- Returns `{fixed: N, failed: [...]}`

Failed conflicts are surfaced to the judge for manual resolution.

---

## Gear groups

Multiple competitors sharing one saw (not just pairs). Value stored as `'group:<group_name>'`. Union-find connected-component grouping (V2.8.0) replaces pair-by-pair treatment:

- `create_gear_group(competitors, event_key, group_name)` — establishes the group
- Display aggregates groups rather than enumerating every pair
- Heat-conflict detection treats the group as a single mutual-exclusion unit

---

## Category keys

For cases where the sharing is event-category-wide (e.g., "I share my hot saw for any hot saw event"):

- `'category:crosscut'`
- `'category:chainsaw'`
- `'category:springboard'`

These match against `event.stand_type` rather than a specific event name.

---

## Bidirectional sync

If A declares sharing with B, the system **auto-mirrors** the relationship onto B's record. Prevents the asymmetry where A is split but B isn't. Same pattern for partnered events.

---

## Auto-populate from partners

If two competitors are registered as partners for a partnered event (Double Buck, Jack & Jill), gear sharing is **inferred** — partners by definition share the saw. Auto-applied at registration import time via `services/registration_import.py`.

---

## Known scope

Documented in `docs/GEAR_SHARING_DOMAIN.md` in the repo. The V2.9.1 overhaul closed a race-day blocker:

- The partner-segment scrub regex was missing equipment vocabulary; dirty input left 3+ tokens no fuzzy fallback could resolve
- `USING` keyword distinction prevented partnered pairs from being split across heats
- `competitors_share_gear_for_event` and `build_gear_conflict_pairs` now skip `using:` values

---

## College side

Simpler model — college gear sharing is rare (teams generally travel with their own equipment). Surfaced as "college constraints" in the gear report but does not typically drive heat swaps.

---

## Related pages

- [[Heats and Flights]] — Generation respects gear constraints
- [[Pro Competition]] — Registration flow
- [[Preflight]] — Pre-scheduling audit
