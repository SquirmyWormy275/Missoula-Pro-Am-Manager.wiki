# Missoula Pro-Am Manager

A purpose-built tournament management web application for the **Missoula Pro-Am**, a uniquely formatted timbersports competition held annually over two days: a **college competition on Friday** and a **professional competition on Saturday**.

This software is the first real-world pilot deployment of the **STRATHEX Tournament Management System**, and is built around the specific rules, traditions, and operational quirks of the Missoula event.

---

## What the program does

It handles the full operational lifecycle of the tournament:

- **Registration** — College team import from Excel, individual pro registration, gear-sharing declarations, Pro-Am relay lottery opt-in
- **Event configuration** — OPEN/CLOSED designation, Championship/Handicap format, payouts, ability rankings
- **Heat generation** — Snake-draft distribution with stand-capacity, handedness, gear-conflict, and ability-group constraints
- **Flight scheduling** — Greedy competitor-spacing algorithm optimized for crowd variety on the pro day
- **Score entry** — Standard, dual-run, and triple-run events; dual-judge timer inputs; outlier flagging; optimistic locking
- **Standings** — Bull/Belle of the Woods, team standings, live spectator polling
- **Payouts** — Per-event payout configuration, reusable templates, settlement tracking
- **Portals** — Spectator kiosk/mobile, competitor self-service, school captain dashboard
- **Virtual Woodboss** — Per-tournament wood species/size planning and block/saw-log count calculation

---

## Start here

| If you are a… | Start at |
|---|---|
| Tournament director / judge using the software | [[Getting Started]] |
| Competitor / school captain / spectator | [[Portals]] |
| Developer / contributor | [[Architecture]] · [[Migration Protocol]] |
| Reviewer reading the spec | [[Tournament Format]] · [[Events Reference]] |

---

## Core domain pages

- [[Tournament Format]] — The Pro-Am's two-day structure from first principles
- [[Events Reference]] — Full college and pro event catalog with scoring types, stand allocation, and special rules
- [[College Competition]] — Friday rules: teams, OPEN/CLOSED events, scoring, Bull/Belle
- [[Pro Competition]] — Saturday rules: flight format, gendered exceptions, stand constraints
- [[Pro-Am Relay]] — Lottery, team composition, and why it matters
- [[Friday Night Feature]] — Optional evening session for special or spillover events
- [[Birling]] — Double-elimination bracket, day-end placement
- [[Partnered Axe Throw]] — Prelim/final state machine

## Operations pages

- [[Heats and Flights]] — Generation rules, stand constraints, dual-run day-split events, ability grouping
- [[Scoring and Standings]] — Placement points, handicap format, tiebreaks, throwoffs, payouts
- [[Gear Sharing]] — Domain rules, parse/review workflow, heat-conflict auto-fix
- [[Virtual Woodboss]] — Material planning, wood presets, Pro-Am relay blocks
- [[User Roles]] — The seven roles and what each can do
- [[Security Maintenance]] — Administrator setup, portal PINs, resource limits and rollout
- [[Portals]] — Spectator, competitor, school captain, in-app guide
- [[STRATHMARK Integration]] — Handicap marks and AI predictions

## Reference

- [[Architecture]] — Tech stack, data model, design patterns, project layout
- [[Data Model]] — Tournament → Team → Competitor → Event → Heat → Result
- [[Getting Started]] — Install, initialize, create a tournament
- [[Migration Protocol]] — MANDATORY for any model or schema change
- [[Release Workflow]] — Branching, CI, Railway auto-deploy
- [[Glossary]] — Domain terms (OPEN/CLOSED, Bull/Belle, scratch, throwoff, etc.)

---

## Ecosystem

This app is one component of the **STRATHEX** platform:

- **Missoula Pro-Am Manager** (this repo) — tournament logistics
- **STRATHMARK** — handicap calculator add-on (XGBoost + Ollama LLM); live integration as of V2.3.0
- **KYTHEREX** — predictive engine add-on (planned)

See [[STRATHMARK Integration]] for what's wired live and what remains on the roadmap.
