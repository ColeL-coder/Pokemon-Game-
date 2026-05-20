# Fakemon and Asset Pipeline

## Asset direction

The game uses Gen 3-style graphics.

Fakemon should match Gen 3 battle sprite style as closely as possible.

## Important sprite sizes

Recommended:

```text
Front sprite: 64×64
Back sprite: 64×64
Icon: 32×32
Shiny front: 64×64
Shiny back: 64×64
Shiny icon: 32×32
```

## Fakemon asset paths

```text
assets/pokemon/fakemon/front/name_front.png
assets/pokemon/fakemon/back/name_back.png
assets/pokemon/fakemon/icons/name_icon.png
assets/pokemon/fakemon/shiny/front/name_front_shiny.png
assets/pokemon/fakemon/shiny/back/name_back_shiny.png
assets/pokemon/fakemon/shiny/icons/name_icon_shiny.png
```

## Fakemon production order

For each fakemon:

1. Concept role
2. Name
3. Type
4. Evolution stage
5. Silhouette
6. Colour palette
7. Front sprite
8. Back sprite
9. Icon
10. Shiny version
11. Base stats
12. Moveset
13. Ability later
14. Heritage Form eligibility later

## First fakemon roles

Start with 10–20, but design by gameplay role.

Recommended first batch:

| Slot | Role |
|---|---|
| 1 | Grass starter |
| 2 | Fire starter |
| 3 | Water starter |
| 4 | Early Normal-type |
| 5 | Early Flying-type |
| 6 | Early Bug-type |
| 7 | Early Electric-type |
| 8 | Cave/Rock-type |
| 9 | Forest Grass-type |
| 10 | Poison or Dark route fakemon |
| 11 | Rare Route 1 encounter |
| 12 | Route 2 stronger encounter |
| 13 | Rival ace |
| 14 | First Route Master ace |
| 15 | First Landmark Guardian |
| 16–20 | Evolutions or optional extras |

## Sprite quality checklist

Each fakemon sprite should pass:

- 64×64 canvas
- Transparent background
- Clear silhouette
- Strong outline
- Limited palette
- No smooth AI blur
- No anti-aliasing
- Reads clearly at 3× scale
- Front and back sprites match
- Type is visually understandable
- Does not look too similar to an existing Pokémon

## AI-generated fakemon cleanup

If using AI-generated sprites:

1. Generate concept or pixel sprite.
2. Remove background.
3. Resize/crop to 64×64.
4. Clean edges manually.
5. Reduce colours if needed.
6. Fix outline.
7. Remove anti-aliasing.
8. Ensure transparent background.
9. Check at game scale.
10. Save with correct filename.

## Placeholder policy

It is okay to use placeholders first.

Use placeholders for:

- Trainers
- Fakemon not ready yet
- Guardian sprites
- UI icons
- Battle backgrounds

Do not block programming progress because final art is unfinished.

## Official asset reminder

If official Pokémon assets are used, keep them private and do not distribute the game publicly.
