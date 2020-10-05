# What
A Palette represents a vertical "slice" of blocks in the world. It is used to define what blocks generate at which *relative* Y-levels.   
   
For example, take this (simplified) palette:
```yaml
GRASS_BLOCK: 1
DIRT: 2
STONE: 1
```
In this example, let keys represent Material IDs, and values represent the number of layers. In this palette, Grass Blocks generate at the surface, then 2 layers of dirt underneath, then the rest is Stone (Subsequent layers default to the last layer in the palette, which in this case is Stone).  
Palettes, combined with the height options in Biome configs, allow you to take complete control over the blocks in your world!  
# How
### `blocks`
A list of layers in the palette. Each layer contains: 
* A `materials` key with a weighted pool of blocks.
* A `layers` key with the number of blocks deep the layer is.
Here is the above example implemented in Terra:
```yaml
blocks:
  - materials:
      - "minecraft:grass_block": 1
    layers: 1
  - materials:
      - "minecraft:dirt": 1
    layers: 2
  - materials:
      - "minecraft:stone": 1
    layers: 1
```

A more complex example, that generates 80% grass and 20% coarse dirt on the top layer:
```yaml
blocks:
  - materials:
    - "minecraft:grass_block": 4
    - "minecraft:coarse_dirt": 1
    layers: 1
  - materials:
      - "minecraft:dirt": 1
    layers: 2
  - materials:
      - "minecraft:stone": 1
    layers: 1
```
**This option is REQUIRED**  
### `id`
The ID of the palette.  
**This option is REQUIRED**  
### `simplex`
Whether to use Simplex noise to select blocks from layers' pools. (true/false)   
Simplex selection causes blocks to be distributed in "blobs" rather than randomly scattered.
**This option is optional.** (Defaults to `false`)  
### `frequency`
The frequency to use for the Simplex noise, if enabled. Lower values correspond to larger "blobs."   
**This option is optional.** (Defaults to `0.02`)  