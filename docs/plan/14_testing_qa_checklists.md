# Testing and QA Checklists

## Daily quick test

Run this after every development session:

- Open project
- Start game
- Move in all four directions
- Interact with sign
- Talk to NPC
- Enter building
- Exit building
- Start test battle
- Win battle
- Return to overworld
- Save
- Load
- Move after loading

## Movement QA

Check:

- Player moves one tile at a time
- Player cannot move during dialogue
- Player cannot move during battle
- Player cannot move during transitions
- Player cannot leave map boundaries
- Player cannot clip through corners
- Player cannot get stuck between tiles
- Running does not break grid alignment

## Collision QA

Check:

- Trees block movement
- Buildings block movement
- Water blocks movement
- Rocks block movement
- Walls block movement
- Doors are enterable
- Ledges work only in correct direction if used
- No invisible walls
- No missing barriers
- No incorrect hitboxes

## Warp QA

Check:

- Door enters correct interior
- Interior exits to correct tile
- Player faces correct direction after warp
- Warp does not trigger twice
- Save/load after warp works
- Player never appears inside wall

## Dialogue QA

Check:

- Text box opens
- Text advances
- Text closes
- Player cannot move while reading
- NPC faces player if implemented
- Long text wraps properly
- Dialogue flags work later

## Wild encounter QA

Check:

- Battles only trigger on encounter tiles
- No battles on normal paths
- Encounter rates feel reasonable
- Encounter table uses correct monsters
- Player returns to same position after battle
- No instant repeat battle after returning

## Trainer battle QA

Check:

- Trainer sees player or interacts correctly
- Battle starts once
- Battle rewards money/item
- Trainer does not repeat after defeat
- Defeated state saves
- Post-battle dialogue works

## Battle QA

Check:

- Move selection works
- HP decreases correctly
- Fainting works
- Win state works
- Lose state works
- Type effectiveness works
- Turn order works
- Text messages appear in correct order
- No softlocks if both monsters faint
- Battle exits cleanly

## Save/load QA

Check:

- Current map saves
- Player position saves
- Facing direction saves
- Party saves
- Inventory saves
- Defeated trainers save
- Collected items save
- Route Master reward saves
- Guardian reward saves
- Player can move after loading
- No duplicate NPCs after loading
- No frozen controls after loading

## Route Master QA

Check:

- Route Master battle starts
- Route Master team loads
- Reward is given
- Reward is not duplicated
- Defeated flag saves
- Optional rematch is disabled unless designed

## Guardian QA

Check:

- Guardian event triggers
- Guardian battle starts
- Guardian reward appears
- Blessing unlocks
- Guardian does not repeat incorrectly
- Guardian state saves

## Heritage Form QA

Check:

- Only eligible monster can activate
- Activation works once per battle
- Boost applies
- Nerf applies
- Duration counts down
- Form expires
- Effects reset after battle
- UI indicator updates correctly

## Guardian Blessing QA

Check:

- Blessing unlocks after Guardian
- Only one Blessing equipped
- Blessing saves
- Blessing loads
- Blessing effect triggers once or correctly
- Effect is not too strong

## 1080p visual QA

Check:

- Window opens at 1920×1080
- Sprites are crisp
- No blurry filtering
- UI is readable
- Text is not too small
- Battle sprites are large enough
- Menus are not stretched awkwardly
- Tiles align cleanly

## First demo final QA

Before calling the first demo complete:

- Play from start to end twice
- Save and load at least three times
- Test losing a battle
- Test winning every battle
- Test talking to every NPC
- Test every door
- Test every item
- Test every route boundary
- Test returning from battle
- Test after closing and reopening game
