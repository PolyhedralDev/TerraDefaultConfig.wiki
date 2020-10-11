This page discusses the configuration of Block Palettes. For information on Block Palettes, see the [About Block
Palettes](./Block-Palettes) page.

Palette configurations are in the `palettes/` directory within a config pack.  

### id
The ID of the palette. Any string will work as an ID, though it is generally recommended to use UPPER_SNAKE_CASE for
object IDs.

### layers
A list of palette layers. Each layer has a block layout, and can be configured to repeat for a number of blocks.
####Layer options
* `materials` - A [weighted pool](./Weighted-Pools) of materials and their weights.
* `layers` The number of blocks to repeat this layer for. (The "depth" of this layer). The actual depth of this layer is
equal to the sum of the depths of all previous layers.

### seed
The seed used in the pseudorandom number generator/Simplex generator. If the seed for two palettes is the same, and they
have an equal number of materials in each layer, the materials in the palettes will line up.

### simplex
Whether to use Simplex noise in this palette. If true, the palette will use a Simplex noise generator to pull blocks
from layers. If false or not included, a pseudorandom number generator will be used.

### frequency
The frequency to use for the Simplex generator. Lower values produce more "blob-like" selections. Defaults to 0.02.
