# Overworld Plan

## Overworld feel

The overworld should feel like a Gen 3-style Pokémon game rebuilt for 1080p PC.

The player should move on a clear grid, explore routes, talk to NPCs, enter buildings, trigger wild battles in grass, and interact with story events.

## Movement rules

- Tile-based movement
- One tile per movement input
- Input locks during movement
- Player turns before moving when changing direction
- Running can be added after walking works
- Movement must never desync from the grid

## Collision rules

Blocked tiles:

- Trees
- Walls
- Water
- Buildings
- Rocks
- Cliffs
- Map edges
- Closed gates
- Landmark barriers

Walkable tiles:

- Paths
- Grass
- Floors
- Bridges
- Open doors
- Short ledges when moving downward, if ledges are used

## Map layers

Recommended map layers:

```text
Ground
Decoration
Collision
AbovePlayer
Encounter
Interaction
Event
```

## Interaction system

The player should interact with the tile they are facing.

Interactable objects:

- Signs
- NPCs
- Doors
- Items
- Story objects
- Guardian objects
- Mythbreaker blockers
- Route Master triggers

## Dialogue rules

Dialogue should:

- Pause player movement
- Use readable text
- Close cleanly
- Support multiple pages
- Support simple choices later
- Support flags later

## Warp rules

Each warp should store:

```text
source_map
source_position
target_map
target_position
target_facing_direction
```

Quality checks:

- Entering works
- Exiting works
- Player returns to correct tile
- Player faces correct direction
- No double trigger
- No softlock

## Wild encounter zones

Wild encounters should only happen in:

- Tall grass
- Cave floors
- Water
- Special encounter zones

For the first demo, use tall grass only.

## Starting town plan

The starting town should include:

- Player house
- Professor/lab building
- Healing building
- NPC house
- Route 1 exit
- Route 2 exit blocked or delayed
- Landmark teaser in the distance

Purpose:

- Teach movement
- Introduce starter
- Introduce region
- Introduce first mystery hint
- Send player to Route 1

## Route 1 plan

Route 1 should include:

- Short path
- Tall grass
- One item
- One trainer
- One NPC tip
- Easy wild encounters
- Return path to town

Purpose:

- Teach wild battles
- Teach simple trainer battle
- Teach item pickup

## Route 2 plan

Route 2 should include:

- More grass
- Two trainers
- Slightly stronger encounters
- Optional side path
- First Route Master
- Blocked landmark path

Purpose:

- Show the game is opening up
- Introduce slightly harder battles
- Tease Landmark Guardians

## Landmark area placeholder

The first Landmark Guardian area should be tiny.

It should include:

- Entrance path
- Mythbreaker warning NPC
- Guardian object/sprite
- Boss trigger
- Reward screen

Do not make it a huge dungeon in the first demo.
