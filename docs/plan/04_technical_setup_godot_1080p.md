# Technical Setup — Godot 1080p

## Target setup

- Engine: Godot
- Platform: PC
- Window resolution: 1920×1080
- Visual style: Gen 3-inspired pixel art
- Controls: Keyboard/mouse first
- Controller: Later priority

## Display approach

The game should use a 1080p presentation while keeping pixel-art discipline.

This means:

- Window size is modern
- Art remains low-resolution
- Sprites are scaled cleanly
- Tiles remain grid-based
- No blurry filtering
- UI is designed for 1080p

## Recommended scaling

Source art sizes:

```text
Tiles: 16×16
Battle sprites: 64×64
Icons: 32×32
Overworld character sprites: 16×24 or 16×32
```

Display sizes:

```text
Tiles displayed at 48×48 or 64×64
Battle sprites displayed at 3× or 4×
UI panels designed around 1080p
```

Recommended start:

```text
16×16 tiles displayed at 48×48
64×64 battle sprites displayed at 3×
```

## Project settings checklist

Set the project to:

```text
Window width: 1920
Window height: 1080
Resizable: optional, but fixed is easier early
Stretch: test carefully
Pixel snapping: enabled where useful
Texture filtering: nearest/pixel style
```

## Input actions

Create these actions first:

```text
move_up
move_down
move_left
move_right
confirm
cancel
menu
run
debug_battle
```

Suggested keyboard mapping:

```text
W / Up Arrow = move_up
S / Down Arrow = move_down
A / Left Arrow = move_left
D / Right Arrow = move_right
Z / Enter = confirm
X / Backspace = cancel
Esc = menu
Shift = run
B = debug_battle
```

## Early scene structure

Recommended early scenes:

```text
scenes/core/Game.tscn
scenes/overworld/Overworld.tscn
scenes/overworld/Player.tscn
scenes/ui/DialogueBox.tscn
scenes/battle/BattleScene.tscn
```

## Autoloads

Add later when needed:

```text
GameState
SceneTransition
SaveManager
DataManager
AudioManager
InputManager
```

Do not add all autoloads immediately. Add them when they solve a real problem.

## Pixel-art rules

- No smooth scaling
- No anti-aliased fakemon sprites
- No HD gradients in pixel sprites
- No inconsistent outline thickness
- No mixed-resolution assets unless intentionally scaled
- Camera should not cause half-pixel jitter

## 1080p UI principles

The UI should not look like a stretched GBA screen.

Use:

- Larger readable text boxes
- Gen 3-style panels
- Type badges
- Clean status boxes
- Pixel borders
- Plenty of spacing
- Consistent menu cursor
- Modern readability with retro styling

## Quality checks

After setup, confirm:

- Window opens at 1920×1080
- Placeholder sprite looks crisp
- Tile grid is clean
- UI text is readable
- No blurry sprites
- Movement feels aligned to grid
