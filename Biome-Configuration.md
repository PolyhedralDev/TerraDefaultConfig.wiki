# What
Biome configs are found in the Terra/biomes directory. They are what brings together Flora, Palette, Ore, Tree, and Carver configs to create a section of the world, called a biome.

# How
## Overview of options

### `extends`
This option is optional. If it is included, it must hold the ID of an abstract biome to extend. If an abstractable option is missing from the current biome, the option from the super biome will be used.  
**This option can NOT be abstracted.**

### `id`
The ID of the biome. For example, `DEFAULT_CONFIG:PLAINS`. A namespace is not *required*, but is recommended to prevent config conflicts when mixing configs.  
**This option can NOT be abstracted.**  

### `name`
The "friendly name" of the biome. This option is likely to be removed.  
**This option can NOT be abstracted.**  

### `noise-equation`
The noise equation is arguably the most important part of the biome's config. It determines the appearance of the base terrain of the biome. It can be manipulated to crate anything you can possibly think of, floating islands, an underground Nether-like world, or simpler things like mountains or plains. More information, as well as a tutorial, can be found [here](../My-First-Noise-Equation).  
**This option can be abstracted.**

### `palette`
A list of BlockPalettes to be used in the biome. List entries are parsed as `PALETTE_ID: MAX_Y_LEVEL`. This means that one palette *must* have a Y-Level of 255, then any others can be used to change the palette at different levels.  
Example:
```yaml
palette:
  - BEDROCK: 0
  - BEDROCK_MOST: 1
  - BEDROCK_HALF: 2
  - BEDROCK_LITTLE: 3
  - RIVER_BOTTOM: 61
  - RIVER_SHORE: 62
  - GRASSY: 255
```
This palette config has a palette called BEDROCK at Y=0, then BEDROCK_MOST at Y=1, BEDROCK_HALF at Y=2, and BEDROCK_LITTLE at Y=3. Then, from Y=4 to Y=61, the palette RIVER_BOTTOM is used, at Y=62, RIVER_SHORE is used, then at Y=63 and above, GRASSY is used.
**This option can be abstracted.**
