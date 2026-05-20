# Game Systems Overview

## Core systems

The game needs the following systems:

1. Overworld movement
2. Map collision
3. Interaction system
4. Dialogue system
5. Warp system
6. Battle system
7. Monster data
8. Move data
9. Type chart
10. Wild encounters
11. Trainer battles
12. Party system
13. Inventory system
14. Save/load
15. Route Master rewards
16. Landmark Guardian battles
17. Mythbreaker story events
18. Heritage Forms
19. Guardian Blessings
20. Difficulty settings

These should not be built all at once.

## Build priority

### First priority

- Movement
- Collision
- Camera
- Dialogue
- Warps

### Second priority

- Monster data
- Move data
- Simple battle
- HP
- Win/loss
- Return to map

### Third priority

- Town
- Route 1
- Wild encounters
- Trainer battles
- Save/load

### Fourth priority

- Route Master
- Route 2
- Landmark Guardian placeholder
- Mythbreaker scene

### Fifth priority

- Heritage Form test
- Guardian Blessing test
- Basic menus

## Systems to delay

Delay these until the first demo works:

- Full abilities
- Full held item catalogue
- IVs
- EVs
- Natures
- Double battles
- Weather
- Complex AI
- Online features
- Full storage boxes
- Full Pokédex
- Full 150+ roster

## Overworld system

The overworld should support:

- Tile-based movement
- Collision
- NPC interaction
- Signs
- Doors
- Warps
- Encounter zones
- Story flags
- Item pickups
- Cutscene triggers

## Battle system

The first battle system should support:

- One player monster
- One enemy monster
- Four moves
- HP
- Move selection
- Damage
- Type effectiveness
- Fainting
- Win/loss
- Return to overworld

Later battle features:

- Switching
- Items
- Catching
- Abilities
- Held items
- Status
- Weather
- Double battles
- Better AI

## Save/load system

Save early.

Minimum save data:

- Current map
- Player position
- Player facing
- Party
- Inventory
- Story flags
- Defeated trainers
- Collected items

## Progression system

The game uses open-route progression with set levels.

This means:

- Areas do not scale to the player
- Routes have fixed level bands
- NPCs warn about dangerous areas
- Some areas are blocked until key events
- Strong players can attempt harder areas early

## Difficulty system

Add later.

Possible modes:

### Simple

- Lower enemy levels
- Easier trainer teams
- More healing items
- Optional type hints

### Normal

- Intended balanced experience
- Medium challenge
- Standard trainer AI

### Challenge

- Stronger trainer teams
- Better held items
- Level caps
- Smarter AI
- Harder bosses
