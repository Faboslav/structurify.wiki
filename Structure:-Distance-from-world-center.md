Distance from world center ensures that structures only generate within the specified distance from the world center (0, 0). When enabled, generation is skipped if the structure would generate closer than the min. distance or farther than the max. distance.

It can be enabled or disabled globally, per specific namespace, or per specific structure. Global settings act as the default, but they can be overridden. For example, it can be enabled globally while still being disabled for specific structure namespaces or individual structures.

These settings can be configured through the [structure settings screen](structures-settings).

## Settings

* **Mode**: The mode based on how the distance from the world center is measured.
  * **Circle**: Distance is measured as a radius in every direction, creating a circular area around the world center.
  * **Square**: Distance is measured along the X and Z axes, creating a square area around the world center.
* **Min. distance (in blocks)**: The structure will only generate if it is farther than the specified min. distance from the world center. It has to be enabled with the "Enable" toggle next to it.
* **Max. distance (in blocks)**: The structure will only generate if it is closer than the specified max. distance from the world center. It has to be enabled with the "Enable" toggle next to it.

Both distances can be enabled at the same time, the structure will then generate only in the ring (or square ring) between the min. and max. distance.

## Configuring the distance from world center for namespace structures

You can configure the distance from world center for all structures within a specific namespace using the namespace settings. Enable the "Override global settings" toggle first, otherwise the global settings are used.

## Configuring the distance from world center for specific structure

You can configure the distance from world center for an individual structure using the structure’s settings. Enable the "Override global settings" toggle first, otherwise the global or namespace settings are used.

For example, to keep the ancient city at least 2000 blocks away from the world center, enable the min. distance in the "minecraft:ancient_city" structure settings and set it to 2000.
