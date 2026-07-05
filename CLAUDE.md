# City Life — Design Documentation Index

Romance sidescroller game. Guy lives in a city, is depressed, works as an IT programmer, wants to meet girls and find love. Sidescroller world with screen-based navigation.

## File Map

### Core Concept
- [`core/premise.md`](core/premise.md) — Game concept, protagonist, core loop, tone

### World
- [`world/world-structure.md`](world/world-structure.md) — Screen system, navigation, interaction points
- [`world/time-system.md`](world/time-system.md) — 4 time stages, day structure, transition rules

### Player (Guy)
- [`player/primary-stats.md`](player/primary-stats.md) — Action Points, Mood, Money, Motivation (full detail with examples)
- [`player/secondary-skills.md`](player/secondary-skills.md) — Skill system, XP/leveling, known skills index
- [`player/skills/cooking.md`](player/skills/cooking.md) — Cooking skill (max level 4, meals, food gifts)
- [`player/work.md`](player/work.md) — Work mechanic: Intensity tiers, skill multiplier, Standard Delivery vs. minigame, reward formula

### Girls
- [`girls/girls-overview.md`](girls/girls-overview.md) — What defines a girl, what all girls share; roster table
- [`girls/girl-stats.md`](girls/girl-stats.md) — Mood (two-ceiling), Affection mechanics
- [`girls/interactions.md`](girls/interactions.md) — Talk, Gift, Small Gestures (overworld interactions)
- [`girls/date.md`](girls/date.md) — Date: flagship AP-budgeted session; Build Mood → cash Enjoyment; progression engine
- [`girls/story-progression.md`](girls/story-progression.md) — Per-girl story arc system
- [`girls/jules.md`](girls/jules.md) — Jules: Convenience Store worker, tutorial girl
- [`girls/diana.md`](girls/diana.md) — Diana: novelist, Park regular

---

## Key Design Rules (Quick Reference)

| Rule | Detail |
|---|---|
| AP resets | Every time stage transition |
| AP range | 3–8 (upgradeable) |
| Mood floor | Level 0 (cannot go negative) |
| Money floor | 0 (cannot go negative) |
| Motivation | No floor decay, unlimited cap |
| Skills | No cap, none mutually exclusive, 100 XP/level |
| Affection | 0/100 bar + 5 levels; level-up needs bar 100/100 **and** a single-date Enjoyment threshold |
| Talk limit | Once per girl per time section |
| Date | Flagship interaction; consumes a whole Time Stage; AP is the only in-date currency; 1/day (lifts at higher Affection) |

---

## Incomplete / TBD Areas

These areas are acknowledged in the design but not yet specified:

- [x] World map structure — **two-tier hierarchy (primary + sub-locations); known primaries: Apartment Complex, Workplace, Gym, Mall, Bar, Park, Convenience Store; sub-locations TBD per location**
- [x] Girl roster — **2 girls: Jules (Convenience Store, tutorial girl) and Diana (Park, novelist); core personalities defined; schedules, topics, gifts, affection conditions TBD per girl**
- [ ] Complete skill list and per-skill max levels
- [x] Affection levels — **5 levels (numbered, no names), universal across all girls; each level triggers event scene + unlocks new interactions; level-up requires bar 100/100 AND a single-date Enjoyment threshold; per-girl conditions TBD**
- [x] Talk mechanic — **redesigned: player selects from 5–6 static visible topics per girl; outcome determined by topic-situation match (girl mood/statuses) + skill amplification; transparent outcome preview; once per Time Stage, no other limits**
- [x] Date interaction design — **see `girls/date.md`; AP-budgeted session, whole Time Stage; two-phase loop (Build Mood via Date Location Actions → cash via Play Actions to fill Enjoyment); Enjoyment counter drives Affection level-ups; cravings/statuses carried in; free movement; only girl's Mood gates; per-Play scoring, numbers, action lists & special endings TBD**
- [ ] Small Gestures full list and per-gesture requirements
- [ ] Gift daily limit value
- [x] Mood Level effects — **active threshold: gates actions by minimum Mood requirement; scales effectiveness of actions (e.g. more XP when learning at higher Mood); Level 0 = depressed baseline with meaningful restrictions**
- [x] Win conditions — **Sandbox, no defined ending**
- [x] Work mechanic — **see player/work.md; marketing dept, Work Intensity tiers (Casual/Normal/Focused/All-In), skill multiplier, Standard Delivery vs. minigame (2–3 types), Mood Level 1 gate**
- [ ] Economy values (prices, rent, income)
- [x] Art style — **pixel art throughout**
- [x] Day/calendar structure — **Mon–Sun weekly cycle, repeating indefinitely; weekday affects girl schedules and location availability**
