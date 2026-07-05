# Work Mechanic

## Context
Guy works at an **IT Company in the marketing department**. His job involves building and executing marketing plans, drawing on a variety of skills rather than purely IT knowledge.

## Requirements
- **Mood Level 1 minimum** — Guy cannot work if his Mood Level is 0 (too depressed to function professionally)

---

## Work Intensity

Before starting work, the player selects a **Work Intensity tier**. This is a single decision that bundles time cost (AP) and energy cost (Motivation) together.

| Tier | AP Cost | Motivation Cost | Reward Multiplier |
|---|---|---|---|
| Casual | 1 | 0 | ×1.0 |
| Normal | 2 | 10 | ×1.4 |
| Focused | 3 | 25 | ×2.0 |
| All-In | 4 | 40 | ×3.0 |

- Tiers that cost Motivation are **locked** if Guy doesn't have enough Motivation
- Higher tiers are always more efficient — the trade-off is resource availability, not efficiency

---

## Skill Modifier

Guy's work-relevant skills apply a **points multiplier** to his final reward.

- Each relevant skill contributes to the multiplier based on its level
- The full list of work-relevant skills is TBD as the skill system is expanded
- Known relevant skill domains: IT/Tech, Marketing, Communication, and others TBD

---

## Standard Delivery vs. Going the Extra Mile

### Standard Delivery (Skip)
- If Guy has **sufficient skill coverage** for the current work task, he can choose **Standard Delivery**
- This represents competent, professional work — he knows what he's doing and just does it
- Earns a **solid, reliable reward** without playing a minigame
- This is not a penalty for skipping — it is a legitimate, comfortable baseline

### Going the Extra Mile (Minigame)
- Player plays one of the **work minigames**
- Performance determines a **score**, which is converted to reward points on top of the base
- A skilled player who performs well earns **more than Standard Delivery**
- The gap between Standard Delivery and a perfect minigame run should feel like a meaningful bonus for extra effort, not a punishment for skipping

---

## Minigames

Work minigames rotate to keep the activity fresh. The set is deliberately small and well-designed rather than large and shallow.

- **Target count: 2–3 distinct minigames**
- Each minigame represents a different type of marketing work (e.g., creative brainstorming, client presentation, data analysis)
- Specific minigame designs TBD

---

## Reward Calculation

```
Final Reward = Base Reward per AP
             × AP spent (from Intensity tier)
             × Skill Multiplier
             × Intensity Tier Multiplier
             × Minigame Score Multiplier (if minigame played; else Standard Delivery value)
```

Primary reward is **Money**. Additional secondary rewards (XP for relevant skills, Motivation) TBD.

---
*[Status: Structure defined. Work-relevant skill list, minigame designs, exact reward values, and Standard Delivery skill threshold not yet defined.]*
