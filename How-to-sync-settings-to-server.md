After configuring the settings, a `structurify.json` file will be generated in the `config` directory. This file contains all configured settings.

To ensure the same behavior on a server, the `structurify.json` file must also be copied to the server’s `config` directory.

## Syncing with commands
Instead of copying the file manually, the settings can be synced in game with the [config commands](commands). The commands require the owner permission level (level 4) and Structurify installed on your client. Players without Structurify can still join the server, the mod is required only on the server side.

To upload your local settings to the server:
```
/structurify config sync toServer
```

To download the server settings to your local config:
```
/structurify config sync fromServer
```

To check whenever your local settings are the same as the server settings:
```
/structurify config status
```

Bear in mind that the server has to be restarted after the settings are synced, since the structure settings are applied during the world load.
