# Pro-Am Relay

The Pro-Am Relay is the event that gives the show its name.

> One of the main purposes of the Missoula Pro-Am is to create an environment that breaks down the divide between college athletes and professional athletes. One of the best ways we do this is with a "Pro-Am" relay.
>
> *— Original requirements doc*

---

## Team composition

Two teams are drawn by lottery prior to the start of the show. Each team consists of **exactly 8 competitors**:

| Composition | Count |
|---|---|
| Professional men | 2 |
| Professional women | 2 |
| College men | 2 |
| College women | 2 |

The lottery enforces **strict gender balance** when drawing — exactly 2 male + 2 female from each division per team.

---

## Events (run in this order)

1. **Partnered Sawing** (any gender combination)
2. **Standing Butcher Block**
3. **Underhand Butcher Block**
4. **Team Axe Throw** — timer stops when the balloon is popped

Teams arrange themselves **however they see fit** across all 4 events. There is no fixed competitor order or required role assignment — each team decides internally how to allocate their 8 members.

The full relay fits into **one flight** on Saturday.

---

## Entry and eligibility

| Rule | Value |
|---|---|
| Lottery entry fee | **$5** (per competitor, regardless of whether drawn) |
| Pro opt-in | Via `pro_am_lottery_opt_in` on pro entry form |
| College eligibility | **All college competitors are eligible** by default |
| Participation guarantee | **Not guaranteed** — teams are drawn from the pool |

Pros must actively opt in. College athletes are implicitly in the draw unless excluded.

---

## Money rule

> **This is the ONLY event where college competitors are eligible to win prize money.**

Every other event at the Missoula Pro-Am:

- College events → placement points only (Bull/Belle, team standings)
- Pro events → payouts only for pros

The Pro-Am Relay inverts this: college athletes can win cash on the winning team. Results **do not count** toward college team or individual standings — this is a showcase event, not a scoring event.

---

## Implementation

`services/proam_relay.py` (`ProAmRelay` class) manages state via `Event.payouts` JSON, same pattern as [[Birling]] and [[Partnered Axe Throw]] — no extra tables.

### Core capabilities

- **Lottery draw** — gender-balanced random selection from the opt-in pools
- **Manual team builder** — drag-and-drop UI (`/proam-relay/<tid>/manual-teams`) for judge override
- **Results entry** — per-event finishing times; team total determined by sum or by balloon-pop time depending on event
- **Standings** — final placement across the 4-event sequence

### Routes

| Route | Purpose |
|---|---|
| `/proam-relay/<tid>/` | Dashboard — lottery status, team overview, draw action |
| `/proam-relay/<tid>/teams` | View drawn teams |
| `/proam-relay/<tid>/manual-teams` | Judge-override team builder |
| `/proam-relay/<tid>/results` | Result entry per event |
| `/proam-relay/<tid>/standings` | Final team standings |

---

## Related pages

- [[Pro Competition]] — Saturday flight format (the relay fits into one flight)
- [[Events Reference]] — Event catalog
- [[Portals]] — Spectator view includes relay results
