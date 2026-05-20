# First Demo Build Checklist

## Purpose

This checklist defines the first playable demo.

The demo should prove the game works before expanding into a full region.

## Demo content

The first demo should include:

- 1080p PC project
- Keyboard/mouse controls
- Starting town
- Route 1
- Route 2
- Simple battle system
- Placeholder sprites
- Wild encounters
- One trainer battle
- One Route Master
- One Mythbreaker intro scene
- One Landmark Guardian placeholder
- One Guardian Blessing placeholder
- One Heritage Form test
- Save/load

## Build 1 — Project setup

Tasks:

- Create private GitHub repository
- Create Godot project
- Set 1920×1080 window
- Add input actions
- Add folder structure
- Add placeholder scene

Commit after each working step.

Done when:

- Project opens
- Main scene runs
- No script errors
- Repo has first commits

## Build 2 — Movement

Tasks:

- Add placeholder player
- Add tile movement
- Add facing direction
- Add collision test
- Add camera follow

Done when:

- Player moves tile-by-tile
- Player cannot walk through walls
- Camera is smooth
- Sprites are not blurry

## Build 3 — Interaction

Tasks:

- Add dialogue box
- Add sign
- Add NPC
- Add door warp
- Add interior map

Done when:

- Signs work
- NPC dialogue works
- Doors work
- Player cannot move during dialogue

## Build 4 — Battle prototype

Tasks:

- Create battle scene
- Add test battle trigger
- Add player/enemy sprites
- Add HP boxes
- Add Fight menu
- Add basic damage
- Add win/loss

Done when:

- Battle starts and ends
- HP changes
- Fainting works
- Game returns to overworld

## Build 5 — Starting town

Tasks:

- Block out town
- Add player house
- Add lab/professor building
- Add healing building
- Add NPCs
- Add Route 1 exit
- Add Route 2 blocked exit

Done when:

- Town is navigable
- Buildings have collision
- Doors work
- NPCs have basic dialogue

## Build 6 — Route 1

Tasks:

- Block out Route 1
- Add grass
- Add encounter tiles
- Add one trainer
- Add one item
- Add route connection

Done when:

- Wild encounters happen only in grass
- Trainer battle works
- Item pickup works
- Player can return to town

## Build 7 — Save/load

Tasks:

- Save map
- Save position
- Save facing direction
- Save party
- Save inventory
- Save defeated trainer flags

Done when:

- Save works
- Load works
- Player can move after loading
- Party/inventory are preserved

## Build 8 — Route Master

Tasks:

- Add Route Master NPC
- Add stronger battle
- Add reward
- Add defeated flag
- Add post-battle dialogue

Done when:

- Route Master can be defeated
- Reward is received once
- State persists after save/load

## Build 9 — Route 2

Tasks:

- Block out Route 2
- Add stronger wild encounters
- Add two trainers
- Add optional side path
- Add blocked landmark route

Done when:

- Route 2 works
- Difficulty is slightly higher
- No bad collisions
- Landmark path is teased

## Build 10 — Landmark Guardian placeholder

Tasks:

- Add small landmark area
- Add guardian placeholder sprite
- Add Mythbreaker warning
- Add guardian battle
- Add reward screen
- Add Blessing placeholder

Done when:

- Guardian event triggers
- Battle works
- Blessing is awarded
- State saves

## Build 11 — Mythbreaker intro

Tasks:

- Add Mythbreaker NPC
- Add short scene
- Add one Mythbreaker battle
- Explain their motivation briefly

Done when:

- Player understands Mythbreakers protect landmarks
- Battle works
- Scene does not break flow

## Build 12 — Heritage Form test

Tasks:

- Add one Heritage Form
- Add once-per-battle activation
- Add 3-turn duration
- Add one boost
- Add one nerf
- Add UI indicator

Done when:

- Heritage Form activates
- Effects work
- Form expires
- Battle continues normally

## First demo acceptance checklist

The demo is accepted only if:

- New game works
- Movement works
- Collision works
- Text works
- Warps work
- Wild battles work
- Trainer battles work
- Route Master works
- Guardian placeholder works
- Mythbreaker scene works
- Save/load works
- No freezing after load
- No battles outside encounter tiles
- No invisible barriers
- No missing collision on trees/buildings
- No blurry sprites
- No tiny screen issue
