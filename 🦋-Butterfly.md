A small, peaceful ambient creature that adds color and life to your world. Butterflies gently flutter through the air, occasionally land to rest, and avoid players. Different visual variants appear depending on the biome.

---

## 📌 Overview
- Passive ambient mob (no taming, no breeding, no combat)
- Mostly appears in fair weather
- Gently flies and sometimes lands
- Avoids players; seeks shelter when it rains
- Multiple visual variants per biome

Included examples (depending on mod version): Monarch, Emperor, Rose, White.

---

## 🧠 Behavior
- Skittish: Keeps distance and flutters away when approached too closely.
- Airborne: Flies/hovers, takes no fall damage, avoids water.
- Rest stops: Occasionally sits on the ground before taking off again.
- Weather-aware: During rain, butterflies hide and are less visible outdoors.

Tips for observing:
- Move slowly and keep a little distance.
- Best found in fair weather and flower-rich or bright biomes.

---

## 🌱 Spawning
- Weather: Favors clear weather; during rain, butterflies retreat to shelter.
- Environment: Spawns on suitable surfaces/environments defined by the mod.
- Biomes: Specific biomes are set for spawning. The variant is usually chosen to match the biome.

Note: If you don’t see any, check the weather, your biome, or keep a bit more distance.

---

## 🎨 Variants
Butterflies come in multiple color and pattern variants. Which one appears typically depends on the biome. This creates natural diversity and makes exploring and screenshots more rewarding.

Examples (depending on mod version):
- Monarch
- Emperor
- Rose
- White

---

## 🔧 How it works
- On spawn, a variant is selected based on context (e.g., biome).
- Butterflies are intentionally “ambient”: no attacks, no feeding/taming, no breeding.
- Movement is light and cautious; they respond to players and weather.

---

## 🧩 Create your own variants (for players)
You can add custom butterfly variants without coding—using:
- a Resource Pack (for the texture)
- a Datapack (for the variant definition)

Step-by-step:
1) Create a texture
- Make a PNG file for your variant (e.g., butterfly_aurora.png).

2) Add the texture to your Resource Pack
- Path: assets/moanimals/textures/entity/butterfly/
- Example: assets/moanimals/textures/entity/butterfly/butterfly_aurora.png

3) Define the variant in your Datapack
- Path: data/moanimals/moanimals/butterfly_variant/
- Create a file, e.g., aurora.json, that declares the variant name and texture:
```json
{
  "id": "moanimals:aurora",
  "texture": "moanimals:textures/entity/butterfly/butterfly_aurora.png"
}
```


Optional (if supported by your version):
- biomes: List of biomes where your variant should spawn.
- weight: How frequently this variant appears compared to others.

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
- Activate your Resource Pack and Datapack, then reload the world/game.
- Look for your variant in the specified biomes during fair weather.

Troubleshooting:
- Not spawning? Check paths/filenames (no spaces, .png), biome entries, and weather.
- Pink/black texture? Ensure the texture path exactly matches the “texture” entry.

---

## ❓ FAQ
- Can I tame or feed butterflies?
  - No. They are purely ambient.
- Do they attack or drop special items?
  - No. They are peaceful and decorative.
- Why can’t I see any right now?
  - It might be raining, you may be in an unsupported biome, or you’re too close and they’re flying away.