This page discusses the configuration of Biomes. For information on Biomes, see the [About Biomes](./Biomes) page.

Biome configurations are in the `biomes/` directory within a config pack.  

# Main options

## id
The ID of the biome. Any string will work as an ID, though it is generally recommended to use UPPER_SNAKE_CASE for
object IDs.

## extends
This key holds the ID of the abstract biome this biome extends. It is optional. If included, any abstractable keys
missing from this biome will be pulled from the super biome.

## noise-equation
Noise equation to generate terrain with. Positive values produce solid terrain, negative values produce negative
terrain. Variables and functions:
* `x` - Current x-coordinate
* `y` - Current y-coordinate
* `z` - Current z-coordinate
* `noise2(x, z)` - Get 2D noise at an X and Z value. (Parameters can be expressions, e.g. `noise2(x/5, z*2)`).
* `noise2(x, y, z)` - Get 3D noise at an X, Y and Z value. (Parameters can be expressions,
e.g. `noise2(x/5, y^2, z*2)`).
* Most standard functions are included (trig functions, `max(a, b)`, `min(a, b)`, `floor(x)`, `ceil(x)`, `round(x)`,
etc.) If you want another function implemented, submit a PR to our
[Parsii fork](https://github.com/PolyhedralDev/parsii), or create an issue requesting it.    

More info about setting up equations [here](./My-First-Noise-Equation).   
This value must be included, and can be abstracted.

## vanilla
The ID of the Vanilla biome to use for this custom biome. A list of IDs can be found
[here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html).

## erodible
A boolean value that defines whether this biome can be eroded.

## structures
A list of structure config IDs that can generate in this biome.

#Subsections

## palette
A list of Palettes to use in the biome. Each list entry contains a single key-value pair, with the key being the
palette ID, and the value being the Y-level at which the palette *starts* to generate.   

A shortcut exists for palettes that only contain a single block. Instead of creating a palette file for a
single-block palette, you may simply include `BLOCK:minecraft:block_id` as a palette ID in this list.

<details>
<summary>Example Configuration</summary>

```yaml
palette:
  - "BLOCK:minecraft:bedrock": 0
  - GRASSY: 255
```

This palette configuration generates the `GRASSY` palette at Y level 255 and down, until it reaches Y=0, where
a single-block palette containing just Bedrock will be generated.
</details>

## snow
A list of Snow configurations to use in the biome. This allows you to configure different amounts of snow at different
Y-levels.

TODO: flora, trees, carvers, structures, ores