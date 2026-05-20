# Battle System Plan

## Battle style

The battle system should be decently close to Gen 3 Pokémon at first, then gain unique systems later.

First priority:

- Basic 1v1 battles
- Four moves
- HP
- Type effectiveness
- Turn order
- Win/loss
- Return to overworld

## First battle prototype

The first test battle should include:

- Player monster
- Enemy monster
- Four moves
- Fixed or simple damage
- HP bars
- Text box
- Fight menu
- End condition

No catching, abilities, items, weather, or gimmicks at first.

## Battle state machine

Recommended states:

```text
START_BATTLE
INTRO_TEXT
PLAYER_CHOOSE_ACTION
PLAYER_CHOOSE_MOVE
ENEMY_CHOOSE_MOVE
CALCULATE_TURN_ORDER
PLAYER_ATTACK
ENEMY_ATTACK
CHECK_FAINT
GAIN_EXP
END_BATTLE
RETURN_TO_OVERWORLD
```

## First commands

Start with:

```text
Fight
Run
```

Add later:

```text
Bag
Pokémon
```

## Damage system stages

### Stage 1 — Fixed damage

Every move does fixed damage.

Purpose:

- Test menus
- Test HP
- Test fainting

### Stage 2 — Basic formula

Use:

- Level
- Attack or Special Attack
- Defense or Special Defense
- Move power

### Stage 3 — Type effectiveness

Add:

- Super effective
- Not very effective
- No effect
- Same-type attack bonus

### Stage 4 — Accuracy

Add:

- Move accuracy
- Misses
- Accuracy/evasion later

### Stage 5 — Status

Add later:

- Poison
- Burn
- Paralysis
- Sleep
- Freeze/confusion later if desired

## Battle UI

The battle UI should include:

- Enemy sprite
- Player sprite
- Enemy HP box
- Player HP box
- Text box
- Command menu
- Move menu
- Type labels
- PP display later

## Enemy AI stages

### Stage 1

Enemy picks random move.

### Stage 2

Enemy avoids moves with no effect.

### Stage 3

Enemy prefers super-effective moves.

### Stage 4

Bosses use better move logic.

### Stage 5

Challenge mode improves AI.

## Trainer battle rules

Trainer battles should:

- Trigger from line of sight or interaction
- Lock player movement
- Start battle
- End with reward
- Set defeated flag
- Not repeat after defeat unless designed to

## Wild battle rules

Wild battles should:

- Trigger only in encounter zones
- Use encounter tables
- Allow running
- Allow catching later
- Return player to exact position after battle

## First Route Master battle

The first Route Master should:

- Be stronger than route trainers
- Use a simple team
- Reward a held item or EXP item
- Set a defeated flag
- Teach that Route Masters are optional mini-bosses

## First Guardian battle

The first Guardian battle should:

- Use boss-style presentation
- Have slightly higher HP or stronger stats
- Reward a Guardian Blessing placeholder
- Link to regional mystery

## Heritage Form battle test

The first Heritage Form test should support:

- One selected fakemon
- Once per battle activation
- Three-turn duration
- One stat boost
- One stat nerf
- UI indicator
- Expiry message
