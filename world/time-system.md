# Time System

## Time Stages
The day is divided into 4 distinct time stages:

| Stage   | Order |
|---------|-------|
| Morning | 1st   |
| Noon    | 2nd   |
| Evening | 3rd   |
| Night   | 4th   |

## Progression Rules
- Time does **not** advance in real-time
- Transition between stages happens only when:
  1. The **player chooses** to advance time, or
  2. A **specific in-game trigger** causes it (e.g., finishing work, a story event)

## Effects of Time Stages
- **Action Points reset** on every time stage transition
- Girl availability, **cravings**, and mood **statuses** are set/updated at stage boundaries (carried into any Date started that stage — see [`../girls/date.md`](../girls/date.md))
- Some mood statuses track duration in time sections (e.g., "Happy talk lasts 2 time sections")
- Some statuses persist "till end of the day" and are removed at day rollover
- A **Date** consumes an entire Time Stage and advances time on conclusion; it may extend into further stages (see [`../girls/date.md`](../girls/date.md))

## Day Rollover
- After Night ends, a new day begins (Morning)
- Day-scoped statuses (e.g., "Well Rested") are cleared at day start

## Weekly Calendar
- Days follow a **Monday–Sunday** cycle, repeating indefinitely (sandbox, no end date)
- The current weekday affects what is available in the world:
  - Girl **schedules** — where a girl is found and when varies by weekday
  - **Location availability** — e.g., certain venues may be closed on specific days
  - **Events and routines** — e.g., pay day, weekly gym class, recurring story triggers
- Specific per-day rules are defined per-girl and per-location (TBD as content is designed)

---
*[Status: Incomplete — per-location and per-girl weekly schedules not yet defined]*
