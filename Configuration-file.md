All settings configured in game are saved to the `config/structurify.json` file. The file can be also edited manually, for example on a dedicated server without the client. The game (or the server) has to be restarted after the manual change.

Only values different from the defaults are saved, so a fresh config file is almost empty. The default values of all loaded structures, structure sets and template pools can be exported with the [dump command](commands) to the `config/structurify_dump.json` file, which has the same format.

The default content of the `structurify.json` file looks like this:

```json
{
	"config_version": "2.0.36",
	"config_datetime": "2026-09-15_13-00-00",
	"general": {},
	"structure_namespaces": [],
	"structures": [],
	"structure_sets": [],
	"structure_template_pools": []
}
```

## general

The general section contains settings that apply globally across all structures and structure sets, see [Global settings](global-settings) and [Spacing and Separation modifier](structure-set-spacing-and-separation-modifier).

| Key                                           | Description                                    | Default value | Examples                    |
|-----------------------------------------------|------------------------------------------------|---------------|-----------------------------|
| disable_all_structures                        | Disables all structures                        | `false`       | `true` <br> `false`         |
| prevent_structure_overlap                     | Enables the overlap prevention                 | `false`       | `true` <br> `false`         |
| overlap_padding                               | Overlap prevention padding (in chunks)         | `0`           | `0` <br> `2` <br> `4`       |
| enable_global_spacing_and_separation_modifier | Enables global spacing and separation modifier | `false`       | `true` <br> `false`         |
| global_spacing_and_separation_modifier        | The global spacing and separation modifier     | `1.0`         | `0.5` <br> `1.0` <br> `2.0` |

```json
"general": {
	"disable_all_structures": false,
	"prevent_structure_overlap": true,
	"overlap_padding": 2,
	"enable_global_spacing_and_separation_modifier": true,
	"global_spacing_and_separation_modifier": 1.5
}
```

The global checks (distance from world center, flatness check and biome check) are saved as a structure namespace entry with the `global` name, see below.

## structure_namespaces

All structure namespace related settings are saved to the `structure_namespaces` field, see [Structure namespace settings](structure-namespace-settings). Every namespace entry has a `name` and can contain the `is_disabled` key and any of the check keys listed below. The entry with the `global` name contains the [global settings](global-settings) of the checks.

```json
"structure_namespaces": [
	{
		"name": "global",
		"enable_flatness_check": true,
		"flatness_check_mode": "AUTO"
	},
	{
		"name": "minecraft",
		"is_disabled": false,
		"exclude_from_overlap_prevention": true
	}
]
```

## structures

All structure related settings are saved to the `structures` field, see [Specific structure settings](specific-structure-settings).

| Key                                 | Description                                                             | Default value | Examples                                   |
|-------------------------------------|-------------------------------------------------------------------------|---------------|--------------------------------------------|
| name                                | Structure identifier                                                    | `-`           | `minecraft:shipwreck`                      |
| is_disabled                         | Disables the structure                                                  | `false`       | `true` <br> `false`                        |
| whitelisted_biomes                  | Array of biome identifiers added to the structure                       | `[]`          | `["minecraft:plains"]`                     |
| blacklisted_biomes                  | Array of biome identifiers removed from the structure                   | `[]`          | `["minecraft:deep_cold_ocean"]`            |
| step                                | Generation step                                                         | `-`           | `surface_structures`                       |
| terrain_adaptation                  | Terrain adaptation                                                      | `-`           | `none` <br> `beard_thin` <br> `bury`       |
| size                                | Size (depth) of the jigsaw structure                                    | `-`           | `6` <br> `20`                              |
| max_horizontal_distance_from_center | Max. horizontal distance from structure center (in blocks)              | `-`           | `80` <br> `128`                            |
| max_vertical_distance_from_center   | Max. vertical distance from structure center (in blocks)                | `-`           | `80` <br> `128`                            |
| start_height                        | Start height provider in the vanilla format                             | `-`           | `{"absolute": 0}`                          |
| project_start_to_heightmap          | Heightmap the structure start is projected to                           | `-`           | `WORLD_SURFACE_WG` <br> `NONE`             |

```json
"structures": [
	{
		"name": "minecraft:village_plains",
		"is_disabled": false,
		"whitelisted_biomes": ["minecraft:sunflower_plains"],
		"blacklisted_biomes": [],
		"size": 8,
		"override_global_flatness_check": true,
		"enable_flatness_check": true,
		"flatness_check_mode": "MANUAL",
		"flatness_check_max_height_difference": 10
	}
]
```

### Check keys

The following keys can be used in the structure namespace entries and in the structure entries. The `override_global_*` keys are ignored by the `global` namespace entry.

| Key                                        | Description                                                  | Default value | Examples                                        |
|--------------------------------------------|--------------------------------------------------------------|---------------|-------------------------------------------------|
| override_global_distance_from_world_center | Overrides the global distance from world center settings     | `false`       | `true` <br> `false`                             |
| distance_from_world_center_mode            | Distance from world center mode                              | `CIRCLE`      | `CIRCLE` <br> `SQUARE`                          |
| enable_min_distance_from_world_center      | Enables the min. distance from world center                  | `false`       | `true` <br> `false`                             |
| min_distance_from_world_center             | Min. distance from world center (in blocks)                  | `0`           | `1000`                                          |
| enable_max_distance_from_world_center      | Enables the max. distance from world center                  | `false`       | `true` <br> `false`                             |
| max_distance_from_world_center             | Max. distance from world center (in blocks)                  | `0`           | `10000`                                         |
| exclude_from_overlap_prevention            | Excludes the namespace or structure from overlap prevention  | `false`       | `true` <br> `false`                             |
| override_global_overlap_padding            | Overrides the global overlap padding                         | `false`       | `true` <br> `false`                             |
| overlap_padding                            | Overlap prevention padding (in chunks)                       | `2`           | `0` <br> `2` <br> `4`                           |
| override_global_flatness_check             | Overrides the global flatness check settings                 | `false`       | `true` <br> `false`                             |
| enable_flatness_check                      | Enables the flatness check                                   | `false`       | `true` <br> `false`                             |
| flatness_check_allow_non_solid_blocks      | Allows non solid blocks in the flatness check                | `false`       | `true` <br> `false`                             |
| flatness_check_mode                        | Flatness check mode                                          | `AUTO`        | `AUTO` <br> `MANUAL`                            |
| flatness_check_max_height_difference       | Max. height difference (in blocks) for the manual mode       | `21`          | `5` <br> `10`                                   |
| override_global_biome_check                | Overrides the global biome check settings                    | `false`       | `true` <br> `false`                             |
| enable_biome_check                         | Enables the biome check                                      | `false`       | `true` <br> `false`                             |
| biome_check_mode                           | Biome check mode                                             | `BLACKLIST`   | `STRICT` <br> `BLACKLIST`                       |
| biome_check_blacklisted_biomes             | Array of blacklisted biome identifiers or biome tags         | see below     | `["#minecraft:is_ocean", "minecraft:river"]`   |

The default blacklisted biomes are `#minecraft:is_river`, `#c:is_river`, `#minecraft:is_ocean` and `#c:is_ocean`.

## structure_sets

All structure sets related settings are saved to the `structure_sets` field, see [Structure sets settings](structure-sets-settings).

| Key                                             | Description                                                | Default value | Examples                             |
|-------------------------------------------------|------------------------------------------------------------|---------------|--------------------------------------|
| name                                            | Structure set identifier                                   | `-`           | `minecraft:villages`                 |
| is_disabled                                     | Disables the structure set                                 | `false`       | `true` <br> `false`                  |
| salt                                            | [Salt](structure-set-salt)                                 | `-`           | `10387312`                           |
| frequency                                       | [Frequency](structure-set-frequency)                       | `-`           | `1.0` <br> `0.5`                     |
| override_global_spacing_and_separation_modifier | Overrides the global spacing and separation modifier       | `false`       | `true` <br> `false`                  |
| spacing                                         | [Spacing](structure-set-spacing-and-separation)            | `-`           | `34` <br> `8` <br> `60`              |
| separation                                      | [Separation](structure-set-spacing-and-separation)         | `-`           | `8` <br> `4` <br> `40`               |
| placement_attempts                              | [Placement attempts](structure-set-placement-attempts)     | `1`           | `1` <br> `3`                         |
| structure_weights                               | [Structure weights](structure-set-structure-weights)       | `-`           | `{"minecraft:village_plains": 2}`    |

```json
"structure_sets": [
	{
		"name": "minecraft:villages",
		"is_disabled": false,
		"salt": 10387312,
		"frequency": 1.0,
		"override_global_spacing_and_separation_modifier": true,
		"spacing": 50,
		"separation": 20,
		"placement_attempts": 3,
		"structure_weights": {
			"minecraft:village_plains": 2,
			"minecraft:village_desert": 1
		}
	}
]
```

## structure_template_pools

All template pool related settings are saved to the `structure_template_pools` field, see [Structure template pools settings](structure-template-pools-settings). Every entry has a `name` of the template pool and `element_weights` with the weight of each element.

```json
"structure_template_pools": [
	{
		"name": "minecraft:village/plains/town_centers",
		"element_weights": {
			"minecraft:village/plains/town_centers/plains_fountain_01": 50,
			"minecraft:village/plains/town_centers/plains_meeting_point_1": 50,
			"minecraft:village/plains/town_centers/plains_meeting_point_2": 50,
			"minecraft:village/plains/town_centers/plains_meeting_point_3": 50
		}
	}
]
```

## Backups

Every time the config is saved, the previous `structurify.json` file is moved to the `config/structurify` directory, see [Configuration backups](configuration-backups).
