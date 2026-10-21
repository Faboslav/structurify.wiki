A few recommendations based on how the mod works, which can save you some time.

## Start with the global settings
Most of the time it is enough to configure the [global settings](global-settings) and the [global spacing and separation modifier](structure-set-spacing-and-separation-modifier). Configure the specific namespaces or structures only when the global settings does not fit them.

## Use the dump command to find the default values
The [dump command](commands) exports the default values of all loaded structures and structure sets to the `config/structurify_dump.json` file. It is the easiest way to find the original spacing, separation, salt, biomes or template pools of any structure.

## Combine the checks with placement attempts
The [flatness check](structure-flatness-check), [biome check](structure-biome-check) and [overlap prevention](structure-overlap-prevention) skip the generation of structures which fail the check, so there will be less structures in the world. Increase the [placement attempts](structure-set-placement-attempts) of the structure set to give the skipped structures another chance to generate.

## Keep the separation lower than the spacing
The [separation](structure-set-spacing-and-separation) value cannot be greater than the spacing value. When you increase the spacing to make a structure more rare, it is usually enough to keep the separation as it is.

## Test with a new world
Structure settings are applied during the world load and affect only the newly generated chunks. Always test the settings in a new world or in a not yet explored area, already generated chunks will not change.

## Use the debug renderer
When a structure does not generate where you expect it, enable the [debug](debugging) and check the result of the checks directly in the world.

## Keep the config in sync with the server
The settings are applied on the server side, so the `structurify.json` file must be the same on the client and on the server, see [How to sync settings to the server](how-to-sync-settings-to-server).

## Back up the config
The mod keeps the last 5 [backups](configuration-backups) of the config file in the `config/structurify` directory, but it is still a good idea to back up the `structurify.json` file together with the modpack.
