# Parameters
- check - Sends a message saying whether or not you are using the latest version of my mod.
- check autonotify - Sends a message saying if autoNotify is enabled or not.
- check autonotify `[notif]` - Sets autoNotify to `[notif]`.
- download - Downloads the latest version of my mod (if not using the latest version), waiting for a max of 10 seconds to retrieve the jar file from GitHub. If successful, `RedWiresMod.jar` will delete itself and `RedWiresMod_new.jar` will rename itself to `RedWiresMod.jar` once minecraft closes.
# Description
- This command allows you to simply check for the current version of my mod, and download the latest update.
- Requires cheats: no
# Changelog
- [5.1.0](Changelog#510): Introduced command.
- [5.1.1](Changelog#511): Increased timeout from 5s -> 10s.
- [5.6.0](Changelog#560): Added a `RedWiresMod.jar` file check for downloading.
- [6.0.0](Changelog#600): This command can only be used in singleplayer worlds.