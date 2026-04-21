# Fee Tracker

Pro entry fee collection dashboard. Route: `/reporting/<tid>/fees`. Template: `templates/reporting/fee_tracker.html`.

---

## What it tracks

Pro competitors pay per-event entry fees. Each event has its own fee amount, set by the judge during event configuration (or directly on the competitor's entry via the registration UI — see [[Known Gaps]] for the per-event fee UI status).

Storage on `ProCompetitor`:

- `entry_fees` JSON — `{event_id: amount}`
- `fees_paid` JSON — `{event_id: bool}`
- Property `total_fees_owed` — sum of entry_fees values
- Property `total_fees_paid` — sum of entry_fees values where fees_paid is True
- Property `fees_balance` — owed − paid

---

## Dashboard view

| Column | Notes |
|---|---|
| Competitor | Name, click to expand |
| Events entered | Count |
| Total owed | `total_fees_owed` |
| Total paid | `total_fees_paid` |
| Balance | Red if > 0, green if 0 |
| Actions | Mark paid / Mark unpaid per event |

---

## Per-competitor expand

Clicking a competitor row expands to show the per-event breakdown:

- Event name
- Fee amount
- Paid status (toggle)
- Running total owed/paid

Toggle is a POST to `/reporting/<tid>/fees/toggle-paid/<competitor_id>/<event_id>`.

---

## Outstanding-only filter

Top-of-page filter chip toggles between "All competitors" and "Outstanding only" (balance > 0). Useful on race-day for the fee desk.

---

## Summary cards

Top of the page:

- **Total owed** across all competitors
- **Total paid**
- **Outstanding** (owed − paid)
- **Count** of competitors with any balance

Auto-refreshes on page load; not live-polled.

---

## Print view

Browser print renders a clean fee-collection printable for manual checklist use at a fee desk without a laptop. Strips the interactive toggles and filters.

---

## Related pages

- [[Pro Competition]] — Registration flow
- [[Scoring and Standings]] — Payout settlement (separate flow)
- [[Known Gaps]] — Per-event fee config UI
