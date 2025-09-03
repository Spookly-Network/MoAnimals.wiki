The **Butterfly** is a peaceful ambient mob concept inspired by real-life butterflies.  
They add atmosphere and immersion to Minecraft’s world by fluttering around flowers, meadows, and forests.  
Butterflies exist in multiple color variants and bring life to natural biomes.  


## Behavior
- **Passive mob:** Butterflies never attack players.  
- **Flower attraction:** Often circles and lands near flowers.  
- **Flock spawns:** Appear in small groups, creating a lively atmosphere in flower-rich biomes.  
- **Despawn naturally:** They have a limited lifespan and will eventually disappear, simulating their fragile existence.  


## Variants

### Monarch Butterfly
<img width="309" height="180" alt="image" src="https://github.com/user-attachments/assets/288c8977-44db-4744-b13b-b1d30a3f506d" />

- **Appearance:** Bright orange wings with black borders and white spots.  
- **Biomes:**  
  - Plains → Wide open spaces filled with flowers.  
  - Forests → Access to nectar-rich plants.  
  - Beaches → Open areas
- **Real-life Reference:** Based on the **Monarch (Danaus plexippus)**, one of the most iconic butterflies of North America. Known for its long migrations.  


### Emperor Butterfly
<img width="309" height="180" alt="image" src="https://github.com/user-attachments/assets/bd3e66f4-8ba6-41b8-be73-f33ec18d6848" />

- **Appearance:** Deep blue wings with a shimmering, elegant texture.  
- **Biomes:**  
  - Jungle → Dense, humid habitats filled with tropical flowers.  
- **Real-life Reference:** Inspired by the **Emperor Butterfly (Morpho menelaus / Apatura species)**, known for its striking blue iridescence and regal appearance.  


### Common White Butterfly
<img width="309" height="180" alt="image" src="https://github.com/user-attachments/assets/c9d3b99b-5b6b-43ab-b5c8-2a9a8f88ea48" />

- **Appearance:** White wings with small black spots.  
- **Biomes:**  
  - Plains → Wide open spaces filled with flowers.  
  - Forests → Access to nectar-rich plants.  
- **Real-life Reference:** Modeled after the **Cabbage White (Pieris rapae)**, a common butterfly often found in gardens worldwide. 

### Common Rose Butterfly
<img width="337" height="196" alt="image" src="https://github.com/user-attachments/assets/66568465-5b18-40dd-80be-ca61a2395c00" />
 
- **Appearance:** Black wings with bright red spots, giving a striking contrast.  
- **Biomes:**  
  - Flower Forest → Bright blossoms attract them in large numbers.  
  - Mangrove Swamps → Humid, warm and dense.  
  - Jungles → Humid, flower-dense environments suit their colors.  
- **Real-life Reference:** Inspired by the **Common Rose (Pachliopta aristolochiae)**, a tropical swallowtail butterfly found in South and Southeast Asia. Known for its red markings and toxic defense, warning predators to stay away.  


## Overview
| Variant             | Appearance                          | Biomes                          |
|---------------------|-------------------------------------|---------------------------------|
| Monarch             | Orange wings, black borders         | Plains, Forests, Beach          |
| Emperor             | Shimmering deep blue, black edges   | Jungle                          |
| Common White        | White wings, small black dots       | Plains, Forests                 |
| Common Rose         | Black wings with pink spots         | Flower forest, Mangroves, Jungle|

## Adding New Variants
Butterfly variants are **fully data-driven**. This means new types can be added via datapacks or extensions without changing the base mod.  

To add a new variant, define it in a JSON file inside your datapack, and put it there:  
```
NewButterflyVariantDatapack/
├─ pack.mcmeta
└─ data/
   └─ moanimals/
      └─ butterfly_variant/
         └─ swallowtail.json
```

Next create the json file
```json
{
  "texture": "moanimals:textures/entity/butterfly/swallowtail.png",
  "biomes": [
    "minecraft:flower_forest",
    "minecraft:plains"
  ]
}
```
- texture → Points to the wing texture of the butterfly.
- biomes → A list of biome IDs where this butterfly can spawn.

Once the datapack is loaded, the new butterfly variant will automatically appear in the game, just like the built-in ones.

## Drops
- **None** – Butterflies are ambient mobs and cannot be harvested for items.  
- Their role is purely **aesthetic and atmospheric**.  


## Real-life References
- **Monarch (Danaus plexippus):** Famous for migrations, bright orange patterned wings.  
- **Emperor Butterfly (Morpho menelaus / Apatura species):** Tropical butterfly with shimmering iridescent blue.  
- **Cabbage White (Pieris rapae):** Common butterfly, often considered a garden visitor or pest.  


## Trivia
- Butterflies despawn naturally, reflecting their short real-life lifespan.  
- Variants are biome-tied to mirror real-world butterfly habitats, multiple varíants can spawn per biome.  
- Their fluttering animation is designed to enhance the world’s ambience without adding combat or utility mechanics.  
