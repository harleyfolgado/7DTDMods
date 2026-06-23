# 7DTD Save Guard 1.0.0

Initial public release.

7DTD Save Guard is a Windows backup and restore utility for 7 Days to Die saves, generated worlds, and modded installs.

## Included

- Self-contained Windows x64 executable.
- Save scanning for detected 7 Days to Die save folders.
- Backup modes for one save, one save with GeneratedWorlds, one save with Mods, and all saves.
- Restore flow with overwrite confirmation and safety backup creation.
- Installed mod listing from the Mods folder.
- Optional SHA256 hash generation for backup manifests.
- Bug report ZIP generator with logs, installed mod list, diagnostics, and app logs.
- Game-running warning and restore block while 7 Days to Die is open.

## Notes

- This is a desktop utility, not a gameplay mod.
- The normal release executable is self-contained and does not require a separate .NET install.
- Close 7 Days to Die before backing up or restoring saves.
- For non-Steam installs, set the game root manually if auto-detect does not find it.
