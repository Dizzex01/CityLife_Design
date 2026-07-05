# World Structure

## Overview
The world is composed of discrete **screens**, each representing one area of the city map. The player navigates by moving left/right within a screen and interacting with transition points to move between screens.

## Screen Navigation
- Moving between screens is done by walking to a **transition area** and interacting with it
- Example: Walk to the door of Guy's apartment → interact → transition to apartment stairway
- Navigation is deliberate and action-gated (not automatic walking off the edge)

## Interaction Points
- Specific areas/objects on a screen that can be interacted with
- May require stats, skills, time of day, weekday, or story conditions to become available
- Types include: transitions (doors, paths), activities (gym equipment, desk), and NPCs (girls)

## Location Structure
- Locations are organized in a **two-tier hierarchy**:
  - **Primary locations** — major city destinations (e.g., Gym, Mall)
  - **Sub-locations** — smaller screens within a primary location (e.g., Mall → Clothing Store, Bookshop)
- Sub-locations have their own screens, interaction points, actions, and events
- The list of sub-locations per primary grows as mechanics and content are designed

## Known Locations (Current)

| Primary Location | Notes | Known Sub-locations |
|---|---|---|
| Apartment Complex | Guy's home building | Guy's Apartment, Stairway, *(more TBD)* |
| Workplace | Guy's IT office | *(TBD)* |
| Gym | Fitness training | *(TBD)* |
| Mall | Shopping hub with multiple stores | *(stores TBD)* |
| Bar | Social/nightlife venue | *(TBD)* |
| Park | Outdoor public space | *(TBD)* |
| Convenience Store | Quick errands, everyday items | Storage Room, *(more TBD)* |

> The city is intended to be fully explorable. This list will expand as game mechanics and content are refined.

---
*[Status: Foundational structure defined. Individual location screens, their interactions, and sub-location details are TBD and will be added incrementally.]*
