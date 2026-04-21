# Preflight

Pre-scheduling validation. Runs before heat generation to catch issues that would otherwise cause silent failures or broken heats.

Service: `services/preflight.py`. Route: `/scheduling/<tid>/preflight`. JSON API: `/scheduling/<tid>/preflight/json`.

---

## What it checks

### Heat ↔ HeatAssignment sync

`Heat.competitors` (JSON, authoritative) and `HeatAssignment` rows can diverge if a code path updates one without calling `heat.sync_assignments()`. Preflight detects drift and flags it.

### Odd partner pools

Partnered events need even-count pools per gender constraint. If a gender pool has an odd count (one competitor with no possible partner), preflight flags it before heat generation tries to distribute and fails silently.

### Saturday overflow conflicts

If the Saturday college overflow priority list includes events that don't exist in the tournament, or events that are already fully scheduled on Friday, preflight flags the conflict.

### Stand capacity violations

If an event's competitor count exceeds `stand_count × max_heats_allowed`, preflight surfaces the overflow so the judge can split runs or reassign competitors.

### Gear sharing unresolved

Unresolved gear-sharing parse rows that would cause heat conflicts at generation time. See [[Gear Sharing]].

---

## When to run it

**Before every generate-heats action.** The Events & Schedule page (`/scheduling/<tid>/events`) links to preflight at the top; the async generation job also runs preflight as its first stage.

---

## JSON endpoint

`GET /scheduling/<tid>/preflight/json` returns:

```json
{
  "status": "ok" | "warn" | "error",
  "checks": [
    {"name": "heat_sync", "status": "ok"},
    {"name": "partner_pools", "status": "warn", "details": [...]},
    ...
  ],
  "blocking": false
}
```

Used by the Events & Schedule page's pre-generation check + any automated caller.

---

## Related pages

- [[Heats and Flights]] — What preflight gates
- [[Gear Sharing]] — One of the preflight checks
- [[Pro Competition]] — Partner pool context
