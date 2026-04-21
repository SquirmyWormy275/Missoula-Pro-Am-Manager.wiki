# STRATHEX

STRATHEX is the parent **Tournament Management System platform** built by Alex Kaper. The Missoula Pro-Am Manager is its **first real-world pilot deployment**, demonstrating the platform's capabilities against a live annual competition.

---

## Ecosystem components

| Component | Role | Status |
|---|---|---|
| **Missoula Pro-Am Manager** (this repo) | Tournament logistics — registration, heats, flights, results, payouts | V2.10.0, live |
| **STRATHMARK** (separate repo) | Handicap Calculator add-on (XGBoost + Ollama LLM) | Integrated live as of V2.3.0 |
| **KYTHEREX** | Predictive Engine add-on | Planned |

---

## Why this app exists

The Missoula Pro-Am has run for years on a patchwork of Excel sheets, manual heat sheets, and hand-tallied placement points. The operational overhead of running two days of competition — college on Friday, pro on Saturday, each with 15+ events, partnered events, gear-sharing, and cross-division Pro-Am Relay — had grown past what spreadsheets could handle.

This app was built as:

1. A **purpose-built manager** for the specific rules and traditions of the Missoula event
2. A **proof point** for STRATHEX as a platform — if it works here, it works anywhere
3. The **integration target** for STRATHMARK handicap calculations and KYTHEREX predictions

The long-term vision is to **generalize** this app's event list (currently hardcoded in `config.py`) into a per-tournament configurable system — enabling STRATHEX to serve any timbersports event, not just Missoula.

---

## Design philosophy

**Functionality first, then simplicity.** Every architectural decision in this app leans toward the smallest-reasonable-implementation — JSON fields where a join table would be overkill, polymorphic integers where a full ORM hierarchy would be premature, service classes where business state is complex but stable.

The goal is a **small surface area** that a single maintainer can fully load into context, plus a **test suite + migration protocol** that catches the narrow set of mistakes that actually bite in production.

---

## Relationship to STRATHMARK

STRATHMARK handles:

- Competitor performance history aggregation
- Handicap start-mark calculation
- Predicted completion time
- Global Supabase DB for cross-tournament competitor identity

This app handles:

- Everything else (registration, heats, flights, scoring, payouts, reporting)
- **Hook points** for STRATHMARK enrollment, result push, mark assignment

Integration boundaries are deliberately narrow: `services/strathmark_sync.py` is the single entry point, and every call is wrapped in try/except + non-blocking — STRATHMARK outages never block tournament operations.

See [[STRATHMARK Integration]] for the full wired surface.

---

## Relationship to KYTHEREX

KYTHEREX is described as a Predictive Engine add-on but is not yet integrated. No hook points exist in this codebase for it.

---

## Brand

STRATHEX (logo, color palette, typography) is the design system. Implementation:

- `static/css/theme.css` — STRATHEX design tokens (dark theme, fire palette)
- `static/img/` — STRATHEX and Pro-Am brand logos
- Dual-logo lockup on login page (V2.5.0)

The design system was extracted from inline CSS in `base.html` as a first-class standalone stylesheet in V2.5.0.

---

## Related pages

- [[Home]]
- [[Architecture]]
- [[STRATHMARK Integration]]
