# Girl Stats

Each girl has two persistent stats that govern her behavior and what interactions are available: **Mood** and **Affection**.

> **Note:** The former **Excitement** stat has been removed. Its role — an axis that scaled the effectiveness of interactions and could be manipulated in advance — is now handled by ordinary **statuses/buffs**, which the various interaction calculations read from.

---

## Mood

- Functionally identical to Guy's Mood system: 0/100 bar with Mood Levels
- Uses the same **status (buff/debuff)** system with durations
- **Affected by**: Gifts, conversations, interactions with Guy, in-game events
- **Gates interactions**: Some interactions require the girl to be in a certain mood state
- Cannot drop below Level 0

### Two Ceilings (outside-date vs. date)

Mood has two effective maximums:

- **Outside-date cap** — the highest Mood the girl reaches in normal daily life.
- **Date-only cap (higher)** — during a **Date**, Mood can climb **past the outside cap** into elevated "date levels," representing a heightened emotional state. These levels unlock special Date-only actions/events.
- The player can **pre-elevate** her Mood before a date (up to the outside cap) to start on a higher note; Mood manipulation *inside* the date pushes into the elevated range.
- **On date end, Mood is clamped back down to the outside-date cap.**

See [`date.md`](date.md) for how Mood drives a date.

---

## Affection

- **What it is**: How much the girl loves Guy
- **Representation**: 0/100 bar with **5 levels** (Level 1–5), shared by all girls
- **Leveling up** requires **both** conditions, achieved within a **single Date**:
  1. The **Affection bar at 100/100** (filled by the small Affection gains from interactions over time), and
  2. The date's **Enjoyment counter** reaching that level's required threshold (see [`date.md`](date.md))
- → At most **one Affection level per date**.
- **Overflow (TBD)**: Affection gains may convert directly into Guy's **Motivation** when the bar is already full — decided later.
- **Effect**: Each new level unlocks new interaction options AND triggers an event scene that deepens the bond and expands the girl's personality
- Level names are intentionally absent — levels are referred to numerically

| Level | Unlocks |
|---|---|
| 1 | Starting level — basic interactions available |
| 2 | New interactions + event scene (conditions TBD per girl) |
| 3 | New interactions + event scene (conditions TBD per girl) |
| 4 | New interactions + event scene (conditions TBD per girl) |
| 5 | New interactions + event scene (conditions TBD per girl) |

The per-level Enjoyment threshold and any additional per-girl conditions are covered in [`story-progression.md`](story-progression.md).

---
*[Status: Affection level count (5) and structure confirmed. Excitement removed (folded into statuses). Per-level thresholds, unlock conditions, and event scene content TBD per girl.]*
