Structurify keeps backups of the [configuration file](configuration-file), so a broken config can be restored easily.

Every time the config is saved, the previous `structurify.json` file is moved to the `config/structurify` directory as `structurify_backup_<datetime>.json`, for example `structurify_backup_2026-09-15_13-00-00.json`. Only the last 5 backups are kept, older backups are deleted automatically.

When the save fails, the latest backup is restored automatically.

## Restoring a backup manually
1. Close the game (or stop the server).
2. Delete or rename the `config/structurify.json` file.
3. Copy the chosen backup from the `config/structurify` directory to the `config` directory and rename it to `structurify.json`.
4. Start the game (or the server) again.

## Resetting the config
To reset all settings to the defaults, delete the `config/structurify.json` file and start the game again, a fresh config file will be generated. Specific settings can be reset in the configuration screens with the reset button next to the option.
