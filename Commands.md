Structurify includes several useful commands that can help with modpack development, configuration, and debugging structure generation or placement.

All commands require at least the gamemaster permission level (level 2), the config commands require the owner permission level (level 4).

## Locate structure command:
This command behaves mostly the same as the vanilla locate command, with one important difference: it runs asynchronously.
As a result, the world is not blocked while the command is executing.

```
/structurify locate structure <structure>
```

For example to locate any village, you can use the
```
/structurify locate structure #minecraft:village
```

Disabled structures can not be located.

## Structure list command:
This command lists all structures at your current position. Each structure in the list is clickable, enabled structures are green and can be disabled with a click, disabled structures are red and can be enabled with a click. The coordinates next to the structure suggest a teleport command.

```
/structurify structure list
```

## Structure enable/disable commands:
These commands enable or disable the generation of a specific structure, the same as the "Is disabled" toggle in the [structure settings](structures-settings). The change is saved to the config file.

```
/structurify structure enable <structure>
/structurify structure disable <structure>
```

For example to disable the plains village, you can use the
```
/structurify structure disable minecraft:village_plains
```

## Config commands:
These commands sync the config between the client and the server, see [How to sync settings to the server](how-to-sync-settings-to-server).

```
/structurify config sync toServer
/structurify config sync fromServer
/structurify config status
```

## Dump command:
This command creates a `structurify_dump.json` file in your config directory.
The file contains the default settings for all currently loaded structures, structure namespaces, structure sets and template pools, including all the biomes. It has the same format as the [configuration file](configuration-file).

```
/structurify dump
```

## Debug command:
Debug is the most complex command of the mod, it can be enabled
```
/structurify debug enable
```

disabled
```
/structurify debug disable
```

and then configured further with:
```
/structurify debug debug_mode <none|biome|flatness|overlap>
/structurify debug sampling_mode <minimal|merged_samples|final>
```

For more details continue to the [Debugging](debugging) page.