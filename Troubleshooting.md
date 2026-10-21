Solutions for the most common problems. If your problem is not listed here, feel free to [report it via GitHub issues](https://github.com/Faboslav/structurify/issues) or ask on the [Discord server](https://discord.com/invite/QGwFvvMQCn).

## The structure still generates after it was disabled
Structure settings are applied during the world load and affect only the newly generated chunks. Already generated chunks will not change, explore a new area or create a new world. Also bear in mind that each structure may still be enabled or disabled by individual mods and datapacks, some mods use their own placement logic which ignores the structure settings.

## The settings work in singleplayer but not on the server
The settings are applied on the server side, the `structurify.json` file must be also present in the server’s `config` directory, see [How to sync settings to the server](how-to-sync-settings-to-server). Check the state with the `/structurify config status` command.

## The settings were reset
The config file is loaded during the game start, when the file is not valid (for example after a manual edit), the game logs an error and the settings are not loaded. Check the game log for "Structurify" errors and restore the last [backup](configuration-backups).

## The structure spread did not change as expected
The separation value cannot be greater than the spacing value, check both values. Bear in mind that each structure set may have unique placement rules and overrides defined by individual mods and datapacks, which means that changing this value might not always produce the intended structure spread.

## There are less structures after enabling the checks
The [flatness check](structure-flatness-check), [biome check](structure-biome-check) and [overlap prevention](structure-overlap-prevention) skip the generation of structures which fail the check. Increase the [placement attempts](structure-set-placement-attempts) of the structure set, so the skipped structures can generate at another position, or make the checks less strict.

## The structure is not in the list
Only the structures loaded during the game start are listed. Structures from datapacks placed in the world directory are loaded only after the world is loaded, use one of the supported [datapack loaders](mod-compatibility) to load them globally.

## The config button is missing on Fabric
The [Mod Menu](https://modrinth.com/mod/modmenu) mod is required to open the configuration screen on Fabric, see [How to use the mod on Fabric](how-to-use-the-mod-on-fabric).

## Where can I see why the structure was not generated?
Enable the [debug](debugging) renderer, it renders the results of the checks directly in the world.
