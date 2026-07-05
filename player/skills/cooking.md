# Skill: Cooking

## Overview
Allows Guy to prepare meals for self-consumption or as gift items for girls.

## Skill Details
| | |
|---|---|
| **Max Level** | 4 |
| **XP Source** | Studying (cookbook — costs AP + Motivation) |
| **Cook Action Cost** | AP + small Money amount (no ingredients) |

---

## Level Progression

All levels improve meal quality and strengthen Guy's Mood buff on consumption.

| Level | Unlock |
|---|---|
| 1 | Basic meals — small Guy Mood buff; food item can be given as gift |
| 2 | Better meals — medium Guy Mood buff |
| 3 | Quality meals — large Guy Mood buff; **affix selection available at cook time** |
| 4 | Advanced meals — large Guy Mood buff; affixes become stronger |

---

## How Affixes Work

At **Level 3+**, when cooking Guy selects one optional affix to embed into the food item. The affix is stored on the item and triggers on consumption (whether Guy eats it or he gives it to a girl).

---

## Effects

### Self-use (Guy eats the meal)
- Applies a **Mood buff** — magnitude scales with Cooking level
- At Level 3+: applies the chosen **Guy affix**

**Guy affixes:**
| Affix | Effect |
|---|---|
| `energized` | Motivation gain or recovery boost |
| `relaxed` | Mood recovery rate improved |
| `focused` | XP gain bonus for other skills (quality nutrition) |

*(Affix magnitudes and durations TBD. Level 4 versions are stronger.)*

---

### Girl use (given as gift)

Cooked food **counts against the daily gift limit**.

The primary purpose of food as a girl gift is **utility**, not broad buffing:
- Cures or prevents the `hungry` status
- Provides a small Mood boost on consumption
- Optionally applies one narrow girl-specific affix

**Girl affixes:**
| Affix | When applicable | Effect |
|---|---|---|
| `fully sated` | Level 3+ affix option | Applied after a quality meal; positively affects a limited set of interactions |

Girl food affixes are intentionally narrow. Food is a practical and personal gesture — broader girl-affix territory belongs to other skills and gift types.

---

*[Status: First draft. Specific Mood buff values, affix magnitudes, AP cost value, Money cost value, XP per study session, and full interaction list for `fully sated` are TBD.]*
