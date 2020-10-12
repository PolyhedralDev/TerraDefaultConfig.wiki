This page discusses the configuration of Biome Grids. For information on Biome Grids, see the
[Biome Selection](./Biome-Selection#biome-grids) page.   

## Configuration
### id
The ID of the Grid. Any string will work as an ID, though it is generally recommended to use UPPER_SNAKE_CASE for
object IDs.

### grid
A 2D array of Biome IDs that make up the grid. See the example below for the specific layout.   
For each location in the world, the two Grid noise functions defined in the [Pack Config](pack.yml-Options#frequencies)
choose an X and Z coordinate in the array, and pick the biome in the corresponding cell.

***

## Example
<details>
<summary>Example Grid</summary>

An example Grid. its ID is `LAND`, and its layout is the same as the example table shown in the
[Biome Selection](./Biome-Selection#biome-grids) page.
```yaml
grid:
  - ["PLAINS", "PLAINS", "OAK_FOREST", "OAK_FOREST"]
  - ["PLAINS", "PLAINS", "BIRCH_FOREST", "BIRCH_FOREST"]
  - ["DESERT", "DESERT", "SAVANNA", "SAVANNA"]
  - ["DESERT", "DESERT", "SAVANNA", "SAVANNA"]
id: LAND
```

</details>