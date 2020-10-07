# What
Biome configs are found in the Terra/biomes directory. They are what brings together Flora, Palette, Ore, Tree, and Carver configs to create a section of the world, called a biome. They are found in the `biomes` folder within a config pack.

# How
### `extends`
This option is optional. If it is included, it must hold the ID of an abstract biome to extend. If an abstractable option is missing from the current biome, the option from the super biome will be used.  
**This option can NOT be abstracted.**  
**This option is optional.**  

### `id`
The ID of the biome. For example, `PLAINS`.   
**This option can NOT be abstracted.**  
**This option is REQUIRED.**   

### `name`
The "friendly name" of the biome. This option is likely to be removed.  
**This option can NOT be abstracted.**  
**This option is REQUIRED.**   

### `noise-equation`
The noise equation is arguably the most important part of the biome's config. It determines the appearance of the base terrain of the biome. It can be manipulated to crate anything you can possibly think of, floating islands, an underground Nether-like world, or simpler things like mountains or plains. More information, as well as a tutorial, can be found [here](./My-First-Noise-Equation).  
**This option can be abstracted.**  
**This option is REQUIRED.**   

### `vanilla`
The ID of the Vanilla biome to assign to this Terra biome. A list of valid IDs can be found [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html).   
**This option can NOT be abstracted.**  
**This option is REQUIRED.**  

### `palette`
A list of BlockPalettes to be used in the biome. List entries are parsed as `PALETTE_ID: MAX_Y_LEVEL`. This means that one palette *must* have a Y-Level of 255, then any others can be used to change the palette at different levels.  
Example:
```yaml
palette:
  - "BLOCK:minecraft:bedrock": 0
  - BEDROCK_MOST: 1
  - BEDROCK_HALF: 2
  - BEDROCK_LITTLE: 3
  - RIVER_BOTTOM: 61
  - RIVER_SHORE: 62
  - GRASSY: 255
```
This palette config has a solid bedrock layer at Y=0, then a palette called BEDROCK_MOST at Y=1, BEDROCK_HALF at Y=2, and BEDROCK_LITTLE at Y=3. Then, from Y=4 to Y=61, the palette RIVER_BOTTOM is used, at Y=62, RIVER_SHORE is used, then at Y=63 and above, GRASSY is used.  
This option is incredibly useful for things such as:
* Creating bedrock at the top/bottom of the world
* Defining custom blocks under sea-level
* Biomes such as Mesa, where the type of block depends on Y-level.   

Palette IDs can be prefixed with `BLOCK:` to signify a single-block palette. This way, you do not need to create a file for a palette containing just one layer and one block. For example, `BLOCK:minecraft:grass_block` would be interpreted as a palette containing just Grass Blocks.   
**This option can be abstracted.**   
**This option is REQUIRED.**   

### `flora-chance`
The percent chance that any valid flora spawn in the biome will generate flora.  
**This option can be abstracted.**  
**This option is optional.** (Defaults to 0)   

### `flora-attempts`
The number of attempts to make generating Flora at an X/Z coordinate. This value is usually not required and defaults to 1, but if you have many Flora objects with different Y-level requirements, or different spawn material requirements, it may be necessary to raise this value to get a proper density of Flora.   
**This option can be abstracted.**  
**This option is optional.** (Defaults to 1)   

### `flora`
The Flora to generate in this biome. Flora objects are selected from a [weighted pool](./Weighted-Pools).
```yaml
flora:
  # Flora ID
  TALL_GRASS:
    # Pool weight
    weight: 15
    y:
      # The minimum Y-level this Flora is allowed to generate
      min: 62
      # The maximum Y-level this Flora is allowed to generate
      max: 255
  GRASS:
    weight: 85
    y:
      min: 62
      max: 255
```
For Flora IDs, you may either use the IDs of [included flora](./Included-Flora), or the ID of a configured [Custom Flora](./Flora-Configuration) object.  
**This option can be abstracted.**  
**This option is optional.**   

### `tree-density`
The number of trees to attempt to generate per chunk. At high values, the actual number of trees generated will be significantly less, due to spawn requirements not being met at high densities.
**This option can be abstracted.**  
**This option is optional.** (Defaults to 0)   

### `tree-chance`
The percent chance that a chunk will attempt to generate trees. This option is useful for making trees very sparse, by having a `tree-density` of 1, and a `tree-chance` of 50, only 50% of chunks will generate one tree.
**This option can be abstracted.**  
**This option is optional.** (Defaults to 0)   

### `trees`
Weighted pool of trees to generate in this biome Configured like Flora. Valid tree IDs can be found [here](./Terra-Tree-Types).
```yaml
trees:
  # Tree ID
  BIRCH:
    # Pool weight
    weight: 1
    y:
      # Minimum Y value tree is allowed to generate
      min: 58
      # Maximum Y value tree is allowed to generate
      max: 84
  OAK:
    weight: 19
    y:
      min: 58
      max: 84
```
The above configuration would generate OAK trees 95% of the time, and BIRCH the other 5%.  
**This option can be abstracted.**  
**This option is optional.**   

### `carving`
List of [Carvers](./Carver-Configuration) that are able to carve a chunk, and the chance they will carve any chunk. **This is not a weighted pool** Multiple carvers can carve a single chunk.
```yaml
carving:
  - CAVE_SWAMP: 50
  - CAVE: 25
```
In the above example, the chunk has a 50% chance of being carved by CAVE_SWAMP, and a 25% chance of being carved by CAVE. The two carvers *could* carve the same chunk, if their chances overlap.   
**This option can be abstracted.**  
**This option is optional.**   

### `ores`
[Ores](./Ore-Configuration) that can generate in the chunk. Each ore is generated independently, with a minimum and maximum number of veins per chunk, and a minimum and max height.
```yaml
ores:
  DIRT:
    min: 0
    max: 2
    min-height: 0
    max-height: 128
  COAL_ORE:
    min: 5
    max: 15
    min-height: 0
    max-height: 128
  IRON_ORE:
    min: 2
    max: 8
    min-height: 0
    max-height: 64
```
The above example would generate 0-2 veins of an [Ore Config](./Ore-Configuration) with ID DIRT at Y-level 0 to 128, 5-15 veins of Ore with ID COAL at Y=0-128, and 2-8 veins of Ore with ID IRON at Y=0-64.   
**This option can be abstracted.**  
**This option is optional.**   
### `ocean`
Various ocean configurations.
```yaml
ocean:
  # Sea level. If terrain is empty below this level, it will be filled with the provided ocean palette.
  level: 62
  # Palette to use for ocean generation.
  palette: "BLOCK:minecraft:water"
```
**This option can be abstracted.**  
**This option is optional.** (The options shown above are the defaults)   