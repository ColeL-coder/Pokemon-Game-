# Scope and Milestones

## Long-term ambition

The long-term target is a large private-use Pokémon fan game with:

- 150+ total monsters
- A mixture of Pokémon and fakemon
- Multiple towns
- Multiple routes
- Gyms
- Landmark Guardians
- Route Masters
- Mythbreaker story bosses
- Heritage Forms
- Guardian Blessings
- Medium-to-challenging difficulty
- Optional settings to reduce or increase complexity

## Important scope warning

Do not build the long-term version first.

The first target must be small and stable.

## First playable release target

The first playable release should include:

- Starting town
- Route 1
- Route 2
- Simple battle system
- Placeholder sprites
- Basic wild encounters
- One basic trainer battle
- One Route Master
- One Mythbreaker scene
- One Landmark Guardian placeholder
- One Guardian Blessing placeholder
- One Heritage Form test
- Save/load
- Keyboard/mouse support

## Milestone 0 — Project setup

Goal:

- Create private GitHub repository
- Create Godot project
- Set 1920×1080 resolution
- Add basic input actions
- Add folder structure

Done when:

- The project opens in Godot
- The repo is private
- The first commit exists
- The project has a clean folder layout

## Milestone 1 — Movement test

Goal:

- Tile-based player movement
- Facing direction
- Collision
- Camera follow
- Placeholder player sprite

Done when:

- Player moves one tile at a time
- Player cannot walk through walls
- Camera follows cleanly
- No blurry scaling

## Milestone 2 — Interaction test

Goal:

- Text box
- Sign interaction
- NPC interaction
- Door warp
- Interior map

Done when:

- Player can talk to NPCs
- Player can read signs
- Player can enter and exit a building
- Player cannot move while dialogue is open

## Milestone 3 — Battle test

Goal:

- Battle screen
- One player Pokémon/fakemon
- One enemy Pokémon/fakemon
- Four moves
- HP bars
- Basic damage
- Win/loss
- Return to overworld

Done when:

- Battle starts
- Moves deal damage
- Enemy can faint
- Player can faint
- Game returns to overworld safely

## Milestone 4 — Town and Route 1

Goal:

- Starting town blockout
- Route 1 blockout
- Wild encounter grass
- One trainer
- One item
- Basic healing

Done when:

- Player can leave town
- Wild battles only happen in grass
- Trainer battle works
- Player can return and heal

## Milestone 5 — Save/load

Goal:

- Save map
- Save position
- Save facing direction
- Save party
- Load correctly

Done when:

- Player can save
- Player can close and reopen
- Player loads in correct location
- Controls still work after loading
- Party data is preserved

## Milestone 6 — Route Master

Goal:

- Add one mini-boss trainer
- Add reward after victory
- Add post-battle flag

Done when:

- Route Master challenges player
- Route Master does not repeat after defeat
- Reward is received once
- Reward is saved

## Milestone 7 — Route 2

Goal:

- Add second route
- Harder wild encounters
- Two trainers
- Optional side path
- Blocked future landmark path

Done when:

- Route 2 is playable
- Difficulty increases slightly
- No collision issues
- Route connects correctly

## Milestone 8 — Landmark Guardian placeholder

Goal:

- Add small landmark area
- Add guardian overworld placeholder
- Add boss battle
- Add reward screen
- Add Guardian Blessing placeholder

Done when:

- Guardian event triggers
- Guardian battle works
- Blessing is awarded
- Blessing appears in menu or debug display

## Milestone 9 — Mythbreaker intro

Goal:

- Add Mythbreaker NPC scene
- Add one Mythbreaker battle
- Establish their motivation

Done when:

- Player understands Mythbreakers want to protect landmarks
- Mythbreaker battle works
- Scene does not overrun the small demo

## Milestone 10 — Heritage Form test

Goal:

- Add one Heritage Form
- Add one boost
- Add one nerf
- Add 3-turn duration
- Add UI indicator

Done when:

- Form activates once per battle
- Boost works
- Nerf works
- Form expires correctly
- UI clearly shows active form

## Milestone 11 — First demo quality pass

Goal:

- Stabilise everything
- Fix bugs
- Clean visuals
- Add basic polish

Done when:

- Another person can play the demo without instructions
- No major softlocks
- Save/load works
- Battles work
- Wild encounters work
- Route Master works
- Guardian placeholder works
