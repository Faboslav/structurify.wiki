Every structure has a list of biomes in which it will be generated. The list is loaded from the structure itself (mod or datapack), Structurify allows you to add or remove biomes from it.

You can change the list in the [specific structure settings](specific-structure-settings) in the "Biomes" option. Biomes can be added with the "+" button and picked from the dropdown, which contains all loaded biomes including the modded ones. An empty list means the structure will not generate anywhere.

For example, to have the plains village also in the sunflower plains, open the "minecraft:village_plains" structure settings and add the "minecraft:sunflower_plains" biome to the list. To have no villages in the meadow, open the "minecraft:village_plains" structure settings and remove the "minecraft:meadow" biome from the list.

Bear in mind that the list only controls where the structure can start, parts of the structure can still extend to the neighbouring biomes. Use the [biome check](structure-biome-check) to prevent that.

Only the changes are saved to the [configuration file](configuration-file), added biomes as `whitelisted_biomes` and removed biomes as `blacklisted_biomes`, so the list stays up to date when the mod or datapack changes its biomes.

The default biomes of all structures can be found in the file created by the [dump command](commands).
