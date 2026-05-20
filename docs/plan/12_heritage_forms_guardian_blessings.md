# Heritage Forms and Guardian Blessings

## System philosophy

These systems should be simple, strategic, and linked to the region.

Do not make them too complicated.

The first demo only needs:

- One Heritage Form test
- One Guardian Blessing placeholder

## Heritage Forms

Heritage Forms are the main unique gimmick.

### Core idea

Some Pokémon/fakemon have ancient regional forms connected to historic landmarks and Guardian power.

### Simple rules

```text
Only selected Pokémon/fakemon can use Heritage Forms.
Can be activated once per battle.
Lasts 3 turns.
Gives one boost.
Gives one nerf.
May change type or ability later.
```

### Why nerfs matter

The nerf prevents Heritage Forms from being a simple power button.

Each form should create a tactical tradeoff.

Examples:

- More Defense, less Speed
- More Speed, more frailty
- More healing, worse Fire weakness
- Better offense, worse accuracy
- Stronger special moves, weaker physical defense

## First Heritage Form prototype

Use one fakemon.

Prototype effect:

```text
Activate Heritage Form
Defense increases
Speed decreases
Lasts 3 turns
Can only be used once per battle
```

Minimum UI:

```text
Heritage active: 3 turns
Heritage active: 2 turns
Heritage active: 1 turn
Heritage faded
```

## Heritage Form examples

### Quarry Heritage Form

```text
Type: Rock → Rock/Steel
Boost: Defense increases
Nerf: Speed decreases
Identity: slow tank
```

### Moorland Heritage Form

```text
Type: Dark → Dark/Fairy
Boost: Special Defense increases
Nerf: Defense decreases
Identity: tricky special wall
```

### Forest Heritage Form

```text
Type: Grass/Bug → Grass/Fairy
Boost: healing moves stronger
Nerf: Fire damage becomes more dangerous
Identity: sustain/support
```

### Storm Heritage Form

```text
Type: Electric/Flying
Boost: Speed increases
Nerf: Rock-type damage increases
Identity: fast risky attacker
```

## Guardian Blessings

Guardian Blessings are a secondary reward system.

### Core idea

Defeating important Landmark Guardians grants a blessing.

### Simple rules

```text
Only one Guardian Blessing can be equipped at a time.
Blessings are passive.
Blessings are small.
Blessings should not be required to win.
```

## First Guardian Blessing prototype

Use one blessing.

Example:

```text
Stoneward Blessing:
Once per battle, slightly reduce damage from the first super-effective hit.
```

This is useful, clear, and not too complex.

## Example Blessings

| Guardian | Blessing | Effect |
|---|---|---|
| Quarry Guardian | Stoneward Blessing | Once per battle, reduce damage from a super-effective hit slightly |
| Forest Guardian | Greenroot Blessing | First healing item restores slightly more |
| Canal Guardian | Flowing Blessing | Water moves gain a small bonus in rain |
| Castle Guardian | Old Spirit Blessing | Once per battle, block flinch/fear-style effects |
| Moor Guardian | Mistveil Blessing | First status move has slightly better accuracy |
| Storm Guardian | Thunderhead Blessing | Electric-type Pokémon gain a small speed boost on entry once per battle |

## Implementation order

### Stage 1

- Add Blessing data file
- Add one Blessing
- Add debug equip
- Show current Blessing in debug menu

### Stage 2

- Reward Blessing after Guardian fight
- Save equipped Blessing
- Apply effect in battle

### Stage 3

- Add Blessing menu
- Allow player to equip one
- Add more Blessings slowly

## Complexity limits

Do not allow:

- Multiple Blessings equipped early
- Blessings with long explanations
- Blessings that require many hidden conditions
- Blessings stronger than Pokémon moves/items
- Heritage Forms for every Pokémon immediately
