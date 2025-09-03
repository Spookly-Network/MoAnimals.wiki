A small, peaceful butterfly that brings color and life to your world. It flutters gently through the air, occasionally lands to rest, and avoids players. Different visual variants appear depending on the biome.

## Overview
- Passive ambient creature
- Appears mainly in fair weather in selected biomes
- Gently flies, sometimes sits on the ground
- Avoids players and seeks shelter when it rains
- Not tameable, not breedable

## Behavior
- Skittish: Keeps distance and flutters away when approached too closely.
- Airborne: Flies and hovers, doesn’t take fall damage, avoids water.
- Landing: Occasionally sits on the ground before taking off again.
- Weather-aware: During rain it tries to find cover and is less visible outdoors.

Tips for observing:
- Move slowly and keep a little distance.
- Best found in fair weather and flower-rich biomes.

## What it does
- Atmosphere: Adds life, motion, and color to your world.
- Variety: Multiple color/pattern variants for explorers and screenshot enthusiasts.
- Purely ambient: No combat, taming, or breeding—just enjoy the wildlife.

Included examples (depending on mod version): Monarch, Emperor, Rose, White.

## How it works
- Spawning
  - Weather: Favors clear weather; during rain butterflies retreat to shelter.
  - Ground and surroundings: Spawns on suitable surfaces/environments defined by the mod.
  - Biomes: Specific biomes are set up for spawning; the variant is chosen to match the biome.
- Movement
  - Gentle, meandering flight; avoids players; occasional land-and-rest behavior.
- Variant selection
  - A variant is chosen when the butterfly spawns (often influenced by biome and internal weighting).

## Creating your own variants
You can add custom butterfly variants using a Resource Pack (textures) and a Datapack (variant definitions). No programming required.

1) Prepare an image
- Create a PNG texture for your variant (e.g., butterfly_aurora.png).

2) Add the texture in your Resource Pack
- Path: assets/moanimals/textures/entity/butterfly/
- Example: assets/moanimals/textures/entity/butterfly/butterfly_aurora.png

3) Define the variant in your Datapack
- Path: data/moanimals/moanimals/butterfly_variant/
- Create a file like aurora.json to describe your variant:
```json
{
  "id": "moanimals:aurora",
  "texture": "moanimals:textures/entity/butterfly/butterfly_aurora.png"
}
```


Optional fields (if supported by your version):
- biomes: List of biomes where the variant may spawn.
- weight: Relative frequency compared to other variants.

Example with options:
```json
{
  "id": "moanimals:aurora",
  "texture": "moanimals:textures/entity/butterfly/butterfly_aurora.png",
  "biomes": [
    "minecraft:flower_forest",
    "minecraft:meadow"
  ],
  "weight": 5
}
```


4) Enable and test
- Activate your Resource Pack and Datapack, then reload/restart.
- Search in the specified biomes during fair weather.

Troubleshooting:
- Not spawning? Check file paths and names (no spaces, .png), biome entries, and weather.
- Missing or pink/black texture? Ensure the texture path exactly matches the “texture” entry.

## FAQ
- Can I tame or feed butterflies?
  - No. They are purely ambient.
- Do they attack or drop special items?
  - No. They are peaceful and decorative.
- Why don’t I see any right now?
  - It might be raining, you may be in an unsupported biome, or you’re too close and they’re flying away.