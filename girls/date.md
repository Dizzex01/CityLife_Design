# Date

The **Date** is the flagship interaction — the only large-scale, self-contained activity Guy performs with a girl. Where Talk, Gift, and Small Gestures are quick overworld actions, a Date is a **planned session** played against an Action Point budget, with its own goals, UI, and reward loop.

Inside a Date, Guy interacts with the girl **only** through Date-specific actions (see [Actions](#actions)). Talk, Gift, and Small Gestures are **not** available during a Date.

---

## Core Loop

A Date is a two-phase engine:

1. **Build** — spend AP on **Date Location Actions** to raise the girl's **Mood** and fulfill her **cravings**, manufacturing an elevated emotional state.
2. **Cash** — spend AP on **Play Actions** while her Mood/state is favorable to fill the **Enjoyment** bar.

Every full Enjoyment bar pays out (Affection, Motivation, items) and resets, feeding an **Enjoyment counter** for the date. **Maximizing Enjoyment within the AP budget is the primary goal**, and it is the engine of relationship progression.

```
SCOUT her state (cravings + statuses, set before the date)
  → ASK OUT (lightly gated — you almost always get in)
    → BUILD: Location Actions raise Mood / fulfill cravings
      → CASH: Play Actions aligned to her state fill Enjoyment
        → Enjoyment bar full → payout + reset → counter +1 tier
          → repeat until AP runs out (or the date extends)
```

---

## Starting a Date (Ask Out)

- The girl can **accept or decline**, but the decline is **lightly gated** — the player should rarely have trouble getting into a date.
- **Requirements:**
  - Affection **above a specific level** (exact level TBD by numeric tuning)
  - Mostly the girl's current **Mood** and/or specific **statuses**
  - She must be present/available at that time and place
- **Limit:** **One date per day** initially. This cap is **removed at higher Affection levels**.

---

## Time & Action Points

- A Date lasts the **entire Time Stage** by default. When the date concludes, **time advances to the next stage**.
- **Movement is free during a date** — Guy and the girl move between locations at no resource cost.
- **AP is the only in-date time currency.** Actions cost AP; when **AP reaches 0 the date ends automatically**, and time advances to the next stage.
- **Extension:** under specific conditions a date can **continue into the next Time Stage** instead of ending. When it does, **AP refreshes** and the date continues; time still shifts forward afterward (potentially by more than one stage).
- **Special endings:** some specific date outcomes may be **exceptions** to these time rules. Flagged as possible; defined later.

---

## The Girl's Date Trackers (UI)

During a date the girl's two key trackers are shown as the main progress indicators.

### Mood — two ceilings

Mood is the **same persistent stat** from [`girl-stats.md`](girl-stats.md), carried into the date, but the date raises its ceiling:

- **Outside-date cap** — the maximum Mood the girl can reach in normal daily life.
- **Date-only cap (higher)** — during a date, Mood can climb **past the outside cap** into elevated "date levels," representing an especially heightened emotional state.
- The player can **pre-elevate** her Mood (or catch it already high) *before* the date to start on a higher note — up to the outside cap. Mood manipulation stays relevant *inside* the date to push into the date-only range.
- Reaching the elevated date levels **unlocks special beneficial actions/events** available only in that state.
- **On date end, Mood is clamped back down to the outside-date cap.**
- Mood **scales Enjoyment gains** and **gates actions** (see below).

### Enjoyment

- A **bar** tracking how much the girl is enjoying the date.
- When the bar **fills completely** → a **reward payout** is granted and the **bar resets** to empty.
- Each fill increments the date's **Enjoyment counter**.
- The bar **can be filled many times** in one date — **there is no cap on fills**; the only limit is the player's AP.
- Fill cost is **constant for now** (subject to balance tuning).

---

## Cravings & Statuses (carried in)

- The girl accumulates **cravings** and **mood statuses**, assigned **at the normal Time-Stage switch** — they are **not** tied to the date, but are **carried into** it.
- **Cravings** can be **fulfilled during the date** (typically via Location Actions), swinging her **Mood** greatly.
- **Statuses** feed the per-action calculations (this absorbs the role previously held by the removed *Excitement* stat — see [`girl-stats.md`](girl-stats.md)).
- Reading her carried-in cravings and statuses **before** committing to a date is core to planning it.

---

## Actions

Inside a date there are exactly **two categories of action**, both of which cost **AP**. Guy interacts with the girl only through them.

### Date Location Actions

- The general category for actions that are **available only during a date**, present in **specific places** and under **specific conditions**.
- Each action has its own **name, conditions, and effect on the girl** (individual actions defined later).
- Typical role: the **Build** phase — raise Mood, apply date-specific buffs, fulfill cravings (e.g. *Have a Meal together*).
- Availability depends on the **location** and its **state** (raining, time of day, etc.).

### Play Actions

- Games Guy plays **with** the girl — video games, board games, word games, etc. **No minigame** is played by the player; a Play resolves from the selection and the girl's state.
- **Gated by Mood** — richer Plays require higher Mood.
- Fill **Enjoyment**; the amount depends on **aligning the chosen Play with her Mood, statuses, cravings, and Affection level**.
- **Scoring is per-Play** — each Play defines its **own calculation**, reading different statuses. There is no single global formula.

### Sub-Actions

- Optional actions performed **inside** a Location Action or Play — they cost **no extra AP**.
- **Affect the result** of the parent action.
- Availability is gated by **Skills, Affection level, Mood**, etc., and can depend on **location state**.
- **Not all actions have sub-actions.**

---

## Costs & Requirements

- **AP** — always, per action.
- Some actions additionally require **Money**, specific **inventory items**, or **Skills**.
- **Only the girl's Mood gates actions.** Guy's Mood does **not** gate anything inside a date.

---

## Rewards & Progression

- **Every action** grants a **small amount of Affection**.
- **Filling the Enjoyment bar** is the real goal, paying out the largest rewards: **Affection**, the **biggest Motivation boosts**, **items**, and potentially **extending the date** into the next stage or **triggering special events**.
- **Affection level-up** requires **both**, within a **single date**:
  1. The girl's **Affection bar at 100/100**, and
  2. The date's **Enjoyment counter** reaching that level's required threshold.

  → At most **one Affection level per date**, earned in one sitting.
- **Overflow (TBD):** Affection gains may convert directly into Guy's **Motivation** when the girl's Affection bar is already full. To be decided later.

---

## The Date Plan (summary)

The intended player experience:

1. **Scout** — read her carried-in cravings, statuses, Mood, your Affection level, and current location states.
2. **Plan** — decide how to ration AP between building Mood and cashing Enjoyment.
3. **Initiate** the date.
4. **Build** — spend AP on Location Actions (fulfilling cravings) to push Mood into favorable/elevated ranges.
5. **Cash** — spend the elevated Mood on Play Actions aligned to her state to fill Enjoyment repeatedly.
6. **Payoff** — bank Enjoyment fills for Affection, Motivation, items, and — if the single-date counter clears the threshold — an Affection level-up, special event, or date extension.

---

## TBD

- Numeric gates: the ask-out Affection level, per-level Enjoyment-counter thresholds, Mood caps (outside vs. date), Enjoyment fill cost.
- Per-Play scoring formulas (with skills and statuses) — like the Talk formula, pending the finalized skill/status list.
- The concrete lists of **Date Location Actions** and **Play Actions**.
- **Special date endings** and their time-rule exceptions.
- Per-girl date content: which locations, preferred Plays, and craving types fit each girl.

---
*[Status: System design confirmed. Numeric values, per-Play scoring, concrete action lists, special endings, and per-girl content TBD.]*
