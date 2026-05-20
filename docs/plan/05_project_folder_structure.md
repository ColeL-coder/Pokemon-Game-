# Project Folder Structure

## Root structure

Recommended project root:

```text
PokemonFanGame/
  docs/
    plan/
  project/
  assets_source/
  references/
  exports/
  backups/
```

## Godot project folder

Inside `project/`:

```text
project/
  assets/
  data/
  scenes/
  scripts/
  audio/
  shaders/
  ui/
  saves/
```

## Assets folder

```text
assets/
  pokemon/
    official/
      front/
      back/
      icons/
    fakemon/
      front/
      back/
      icons/
      shiny/
        front/
        back/
        icons/
  tilesets/
    official/
    custom/
    placeholder/
  characters/
    player/
    npcs/
    trainers/
  battle_backgrounds/
  ui/
    boxes/
    buttons/
    icons/
    type_badges/
  effects/
  placeholders/
```

## Data folder

```text
data/
  monsters/
    pokemon/
    fakemon/
  moves/
  types/
  abilities/
  items/
  trainers/
  encounters/
  maps/
  story_flags/
  blessings/
  heritage_forms/
```

## Scenes folder

```text
scenes/
  core/
  overworld/
    maps/
    objects/
    player/
    npcs/
  battle/
  ui/
    menus/
    dialogue/
    battle_ui/
    party/
    bag/
  transitions/
```

## Scripts folder

```text
scripts/
  core/
  overworld/
  battle/
  ui/
  data/
  save/
  debug/
```

## Example fakemon asset paths

```text
assets/pokemon/fakemon/front/name_front.png
assets/pokemon/fakemon/back/name_back.png
assets/pokemon/fakemon/icons/name_icon.png
assets/pokemon/fakemon/shiny/front/name_front_shiny.png
assets/pokemon/fakemon/shiny/back/name_back_shiny.png
assets/pokemon/fakemon/shiny/icons/name_icon_shiny.png
```

## Example data paths

```text
data/monsters/fakemon/name.json
data/moves/basic_moves.json
data/types/type_chart.json
data/trainers/route_1_trainers.json
data/encounters/route_1_encounters.json
data/blessings/guardian_blessings.json
data/heritage_forms/heritage_forms.json
```

## Naming rules

Use lowercase snake case for files:

```text
route_1.tscn
route_1_encounters.json
youngster_milo.json
forest_guardian.json
```

Use clear names for scenes and classes:

```text
BattleManager.gd
SaveManager.gd
DataManager.gd
PlayerController.gd
DialogueBox.gd
```

## Placeholder policy

It is fine to use placeholders.

Use explicit placeholder names:

```text
placeholder_player.png
placeholder_grass_tile.png
placeholder_enemy_front.png
```

Do not name placeholders as final assets.

## Private asset reminder

If official Pokémon assets are used, keep the repository private and do not distribute the build or assets publicly.
