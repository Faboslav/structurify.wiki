Jigsaw structures are structures assembled from multiple pieces (template pools), for example villages, bastions, ancient cities, trail ruins and most of the modded structures. Structurify allows you to change the jigsaw settings of these structures, which are otherwise available only in the datapacks.

You can change these values in the [specific structure settings](specific-structure-settings), the "Jigsaw settings" are shown only for jigsaw structures.

## Size
The size (depth) of the jigsaw structure to generate, 20 is the biggest structure and 1 is the smallest structure. For example villages use the size of 6 by default, bigger size means bigger villages.

## Start height
The height at which the structure starts to generate. The "Start height type" option chooses the height provider:

* **Constant**: Specify a constant height.
* **Uniform**: Random value in a uniform distribution between the minimum and maximum height.
* **Biased To Bottom**: Random value between the minimum and maximum height, biased towards the bottom.
* **Very Biased To Bottom**: Random value between the minimum and maximum height, very biased towards the bottom.
* **Trapezoid**: Random value between the minimum and maximum height, isosceles trapezoidal distribution.

The height values use the "Vertical Anchor type":

* **Absolute**: An absolute height as seen on the F3 screen.
* **Above Bottom**: A relative height starting at the bottom of the world.
* **Below Top**: A relative height starting at the top of the world. Higher values move the height down.

Depending on the type, the "Height", "Minimum height", "Maximum height", "Bias strength" and "Plateau" options are available.

## Max. distance from structure center
The maximum horizontal and vertical distance from the structure center (in blocks), where can part of the structure (jigsaw piece) be generated. Pieces which would generate farther are not placed, so lower values make the structure more compact and higher values allow it to spread more. The vertical distance is available since Minecraft 1.21.9, older versions use a single value for both.

## Project start to heightmap
Structure's starting height to match the terrain surface after initial placement. When set, the start height is projected to the selected heightmap, for example `WORLD_SURFACE_WG` places the structure on the terrain surface regardless of the start height. Set it to "None" to use the start height as it is, which is how the underground structures like the ancient city are placed.

## Modded structures
Jigsaw settings are also supported for structures from [YUNG's API](https://modrinth.com/mod/yungs-api), [Repurposed Structures](https://modrinth.com/mod/repurposed-structures-fabric), [Lithostitched](https://modrinth.com/mod/lithostitched) and [Cataclysm](https://modrinth.com/mod/l_enders-cataclysm), see [Mod compatibility](mod-compatibility).
