# Girl Interactions

Interactions are actions Guy can perform with a girl. Available interactions depend on **Affection level** and **Story Progression**.

Talk, Gift, and Small Gestures are **overworld** interactions. The **Date** is a separate, self-contained session with its own action set — see [`date.md`](date.md).

---

## Talk (Basic)

- **Cost**: 1 Action Point
- **Limit**: Once per girl per Time Stage — no other restrictions
- **Available**: All girls have Talk from the start (Affection Level 1)

### How It Works
Talk is a **proactive, player-driven choice**. Guy selects a conversation direction from the girl's topic list, and the outcome is determined by how well that topic fits her current state.

#### Topic List
- Each girl has **5–6 conversation topics**, fixed and always visible to the player
- Topics represent natural conversation directions (e.g., "Work", "Relaxing Places", "Music"), not scripted lines
- Topics are unique per girl and reflect her personality and interests

#### Outcome Preview
- Before confirming a topic, the player receives a **visible signal** of how the girl will receive it
- This signal is based on her current Mood and active statuses (e.g., "she perks up", "she seems distracted", "she looks uncomfortable")
- No hidden rolls — the player makes an informed decision

#### Outcome Calculation
The result of a Talk interaction has two components:

1. **Topic-situation match** — how appropriate the topic is given her mood/statuses at that moment
   - A poorly-matched topic can result in a negative outcome (bad mood status applied, no Affection gain)
   - A well-matched topic results in a positive outcome (mood improvement, Affection gain, etc.)

2. **Skill amplification** — Guy's relevant skills determine the *magnitude* of the outcome
   - Each topic has associated skills; higher aggregated skill levels = stronger positive (or softer negative) results
   - Skills raise the ceiling of good outcomes — they do not convert bad choices into good ones
   - Exact skill-to-outcome formula TBD as the skill list is finalized

#### Example
Girl has low Mood and a negative "Stressed" status:
- Choosing **"Work"** → poor match → negative status applied, no gains
- Choosing **"Relaxing Places"** → good match → "Stressed" negated, Mood raised, Affection gained; magnitude scales with Guy's relevant skills

### Talk Outcomes (General)
Positive outcomes may yield: girl Mood improvement, Affection XP, Guy Motivation gain
Negative outcomes may yield: girl negative status, no gains, potential Mood drop for Guy
Exact reward tiers and values TBD

---

## Gift

- **Cost**: Item from inventory
- **Limit**: Limited number of gifts per day (exact limit TBD)
- Each girl has a **preferred gifts list**
- Reward based on gift preference match:
  - Preferred gift → larger Mood and/or Affection gain
  - Non-preferred gift → smaller or neutral effect
- Exact preference tiers and reward values TBD

---

## Small Gestures

Quick, lightweight social actions performed with a girl.

- **Cost**: 1 Action Point + potential Mood or Affection requirements (varies by gesture)
- **Limit**: Per-Time-Section gesture cap (exact number TBD)

### Examples of Gestures
- Giving a Kiss
- Holding Hands
- Telling a Joke
- *(More to be defined)*

### Requirements
- Each gesture may have minimum Mood (Guy's or Girl's) or minimum Affection requirements
- Higher-intimacy gestures unlock at higher Affection levels

---

## Date

The flagship interaction — a **planned, self-contained session** played against an Action Point budget, where Guy builds the girl's Mood and cashes it into **Enjoyment** for major relationship progression.

Inside a Date, Talk, Gift, and Small Gestures are **unavailable**; Guy interacts only through Date Location Actions and Play Actions.

**Full design: [`date.md`](date.md).**

---
*[Status: Talk redesigned and stable. Date fully designed (see `date.md`). Gift limits and gesture list still incomplete. Talk skill-to-outcome formula TBD when skill list is finalized.]*
