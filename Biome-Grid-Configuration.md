# What
A Biome Grid defines how biomes are distributed. They are 2D (hence the name "grid") tables of biomes. Here is a simple example of a Biome Grid you may use in your world:
|   | 0       | 1       | 2            | 3            |
|---|---------|---------|--------------|--------------|
| 0 | PLAINS  | PLAINS  | OAK_FOREST   | OAK_FOREST   |
| 1 | PLAINS  | PLAINS  | BIRCH_FOREST | BIRCH_FOREST |
| 2 | DESERT  | DESERT  | SAVANNA      | SAVANNA      |
| 3 | DESERT  | DESERT  | SAVANNA      | SAVANNA      | 

(This grid is only 4x4. Terra's grids are arbitrarily sized)

### So how does it work?
2 continuous noise functions are used to determine the biome at a location. This means that biomes adjacent on the grid will generate next to each other in the world. For example, if, for a pair of coordinates in the world, noise function X has a value of 3, and noise function Z has a value of 2, the biome at that location would be SAVANNA. Then, if Z shifts to 1, the biome would change to BIRCH_FOREST.  

Generally, the X and Z axis are assigned "scales." For example, in the above example, the X axis may be the Vegetation scale, as biomes with higher X values have more vegetation, and Z may be the Temperature scale, as biomes with higher Z values are warmer. This allows you to group similar biomes together.

# How
Biome Grids have only 2 config options!
### `grid`
a 2D array containing IDs of the Biomes making up the grid. This array can be arbitrarily sized, and does not need to be square. The only requirement is that all rows are the same length. The above example would look like this:
```yaml
grid:
  - ["PLAINS", "PLAINS", "OAK_FOREST", "OAK_FOREST"]
  - ["PLAINS", "PLAINS", "BIRCH_FOREST", "BIRCH_FOREST"]
  - ["DESERT", "DESERT", "SAVANNA", "SAVANNA"]
```   
**This option is REQUIRED.**
### `id`
The ID of the grid.   
**This option is REQUIRED.**