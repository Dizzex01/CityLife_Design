# Player Primary Stats

## Action Points (AP)

- **What it is**: The number of actions Guy can take per time stage
- **Range**: 3 (starting) to 8 (maximum upgradeable)
- **Reset**: Fully resets at every time stage transition
- **Spent on**: Talking to girls, working, improving skills, small gestures, dates, etc.
- **Upgradeable**: Guy can increase his maximum AP through in-game progression

---

## Mood

- **What it is**: Guy's overall emotional state, affecting what he can do and how well he does it
- **Representation**: A 0–100 bar + a **Mood Level** integer (cannot drop below Level 0)
- **Default**: 0/100, Level 1

### Overflow / Underflow
| Event | Result |
|---|---|
| Mood bar reaches 100 | Level +1, overflow carries over to new 0/100 bar |
| Mood bar drops below 0 | Level -1, underflow is removed from new 100/100 bar |
| Level would drop below 0 | Clamped at Level 0 |

### Status System
- Mood is modified by **statuses** (buffs/debuffs), not direct value changes
- Each status has: a magnitude (+ or –), a duration (in time sections, or "end of day", or "all day")
- Statuses stack; the sum of all active statuses = current mood modifier
- Statuses can be removed prematurely by specific in-game situations

### Mood Examples
1. **Well Rested** (+20, all day): Sleep → 0/100 L1 → 20/100 L1. Removed next morning.
2. **Happy Talk** (+10, 2 time sections): At 95/100 L1 → 5/100 L2. Removed after 2 sections.
3. **Digestive Problem** (–30, end of day): At 10/100 L1 → 80/100 L0. Removed at day end.

### Mood Effects

Mood acts as an **active threshold** system using both the bar value (0–100) and the Level:

#### Gating Actions
- Actions have a **minimum Mood requirement** (expressed as a Level + bar value threshold)
- If Guy's current Mood is below the requirement, the action is unavailable
- Example: Asking a girl on a date might require Mood Level 1, 50/100 — Guy cannot do it at Level 0 or Level 1 with only 20/100

#### Scaling Effectiveness
- Higher Mood improves the **quality and rewards** of many actions
- The scaling uses the combined Mood state (Level + bar), not just the bar alone
- Examples:
  - **Learning actions** (reading, practicing a skill) grant more XP at higher Mood
  - **Conversation** outcomes are better when Guy is in good spirits
  - **Work performance** may yield better results or bonuses at high Mood
- The exact scaling formula per action is defined alongside each action

#### Level 0 State
- Mood Level 0 represents Guy at his lowest — a depressed baseline
- At Level 0, a meaningful set of actions becomes unavailable or heavily penalized
- Specific Level 0 restrictions TBD as actions are designed

---

## Money

- **What it is**: Guy's funds
- **Floor**: Cannot drop below 0
- **Cap**: Unlimited
- **Earned by**: Work, lucky finds, and other sources
- **Spent on**: Gifts, books, rent, gym membership, other purchases

---

## Motivation

- **What it is**: A resource earned through successful girl interactions
- **Floor**: Cannot drop below 0
- **Cap**: Unlimited
- **Does not decay** on its own
- **Spent on**: Useful self-improvement activities (gym training, working hard, etc.)
- **Earned by**: Successful interactions with girls

---
*[Status: Mostly defined — Mood Level mechanical effects beyond the bar wrapping not yet specified]*
