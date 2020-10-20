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
This value is optional (defaults to false) and **cannot** be abstracted,

## structures
A list of structure config IDs that can generate in this biome.   
This value is optional (defaults to an empty list) and can be abstracted.

#Subsections

## palette
A list of Palettes to use in the biome. Each list entry contains a single key-value pair, with the key being the
palette ID, and the value being the Y-level at which the palette *starts* to generate.   

A shortcut exists for palettes that only contain a single block. Instead of creating a palette file for a
single-block palette, you may simply include `BLOCK:minecraft:block_id` as a palette ID in this list.    
This value must be included, and can be abstracted.

<details>
<summary>Example Palette Configuration</summary>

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
Y-levels. Each entry defined the minimum Y-value, maximum Y-value, and amount of snow to generate within that range.    
This value must be included, and can be abstracted.

<details>
<summary>Example Snow Configuration</summary>

```yaml
snow:
  - min: 0
    max: 120
    chance: 50
  - min: 120
    max: 140
    chance: 75
  - min: 140
    max: 255
    chance: 100
```

This snow configuration generates 50% snow from Y=0-120, then 75% snow from Y=121-140, and 100% snow above Y=141.
</details>

## flora
Various options that define the Flora to generate in this biome.    
This value must be included, and can be abstracted.   
Options:
* `chance` - The chance each block will attempt to generate Flora. (Optional, defaults to 0).
* `attempts` - The amount of times to attempt Flora generation (Optional, defaults to 1).   
    This value is useful when a biome has many Flora types with conflicting heights/spawn criteria, since if spawning
    fails, another type of Flora will attempt to generate.
* `items` - Contains definitions for the types of Flora to generate in this biome, along with their weights and height
    restrictions.
    * `FLORA_ID` - The ID of a Flora object to generate in this biome. This can be either
    [pre-included](./Included-Flora) flora, or a [custom](./Flora-Configuration) Flora object ID. Any number of Flora
    objects may be defined in a biome.
        * `weight` - The weight of this Flora object in this biome's Flora [pool](./Weighted-Pools).
        * `y` - Height restrictions for this Flora object. 
            * `min` - The minimum height at which this Flora object can generate.
            * `max` - The maximum height at which this Flora object can generate.    


<details>
<summary>Example Flora Configuration</summary>

```yaml
flora:
  chance: 60
  attempts: 1
  items:
    TALL_GRASS:
      weight: 29
      y:
        min: 62
        max: 84
    GRASS:
      weight: 70
      y:
        min: 62
        max: 84
    SUNFLOWER:
      weight: 1
      y:
        min: 62
        max: 84
```

A standard Flora configuration, using all included Flora. All Flora items have the same height restrictions; they can
only generate from Y levels 62 to 84.   
`GRASS` is the most common, with a weight of 70/100 (70%).   
`TALL_GRASS` has a weight of 29/100 (29%)    
`SUNFLOWER` has a weight of 1/100 (1%).    

Every block in this biome has a 60% chance of generating Flora, and generation will only be attempted once.
</details>


TODO: trees, carvers, structures, ores