# Development Workflow and GitHub Desktop

## Repository rule

The repository should be private.

This project is for private use and should not be publicly distributed if it contains official Pokémon assets, names, or other protected material.

## Commit philosophy

Commit after every small working step.

A good commit should represent one working improvement.

Bad commit:

```text
fixed stuff
```

Good commit:

```text
Add tile-based player movement
```

## Branch strategy

For the early project, use simple branches.

Recommended branches:

```text
main
movement-prototype
battle-prototype
town-route1
save-load
guardian-prototype
```

Once a branch works, merge it back into `main`.

## Basic GitHub Desktop flow

1. Open GitHub Desktop.
2. Select the repository.
3. Check changed files.
4. Write a clear commit message.
5. Commit to current branch.
6. Push if needed.
7. If working on a feature branch, merge after testing.

## Commit sequence for setup

### Commit 1

```text
Create initial project folders
```

### Commit 2

```text
Create Godot project
```

### Commit 3

```text
Configure 1080p project settings
```

### Commit 4

```text
Add input actions
```

### Commit 5

```text
Add base scene structure
```

## Commit sequence for movement

### Commit 1

```text
Add placeholder player sprite
```

### Commit 2

```text
Add tile-based movement
```

### Commit 3

```text
Add facing direction
```

### Commit 4

```text
Add movement collision checks
```

### Commit 5

```text
Add camera follow
```

## Commit sequence for interaction

### Commit 1

```text
Add dialogue textbox
```

### Commit 2

```text
Add sign interaction
```

### Commit 3

```text
Add NPC interaction
```

### Commit 4

```text
Add door warp
```

### Commit 5

```text
Add interior map test
```

## Commit sequence for battle

### Commit 1

```text
Create battle scene layout
```

### Commit 2

```text
Add test battle trigger
```

### Commit 3

```text
Add fight menu
```

### Commit 4

```text
Add basic damage
```

### Commit 5

```text
Add speed-based turn order
```

### Commit 6

```text
Add battle win and lose states
```

## Commit sequence for first playable slice

### Commit 1

```text
Block out starting town
```

### Commit 2

```text
Add Route 1 blockout
```

### Commit 3

```text
Add wild encounters
```

### Commit 4

```text
Add first trainer battle
```

### Commit 5

```text
Add first Route Master
```

### Commit 6

```text
Add Route 2 blockout
```

### Commit 7

```text
Add save and load
```

### Commit 8

```text
Add first demo quality pass
```

## Before every commit

Check:

- Project opens
- No script errors
- Player can move
- Main test scene runs
- No obvious broken files
- Change matches the commit message

## Before every merge into main

Check:

- New game works
- Movement works
- Dialogue works
- Battle test works if battle files changed
- Save/load works if save files changed
- No missing dependencies
