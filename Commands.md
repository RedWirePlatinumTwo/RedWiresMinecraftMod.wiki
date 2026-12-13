# AutoBridge
## Parameters
- width get - Sends a message with the width value used for the [Auto-bridger](Auto-bridger) item.
- width set `width` - Sets the width value to the given number. Min 1, max 30.
## Description
- Allows you to edit the width of the autobridger/autostairer, at the cost of consuming more blocks if not in creative mode.
- Requires cheats: no
## Change History
- [6.0.0](Changelog#600): Introduced command.

# Back
## Required Parameters
- none - Opens a GUI with the option to teleport to the last location you died at, or sends a failure message if you haven't died.
- `nogui` - Skips GUI prompt and attempts to teleport you to your last death location if
  - 1. You've died (obviously)
  - 2. You haven't already teleported back
## GUI Image
<img width="350" height="291" alt="backgui" src="https://github.com/user-attachments/assets/212f6a2c-2b05-4f04-80e7-af85246373fb" />

## Description
- Simply lets you go _back_ to where you died, but only once.
- Requires cheats: no
## Change History
- [2.17.0](Changelog#2170): Introduced command.
- [3.11.0](Changelog#3110): Added a "HasDied" variable in case you happen to die exactly at 0,0,0.
- [4.2.16](Changelog#4216):
1. Added a confirmation GUI.
2. Made the message that appears if you haven't died slightly more threatening.
3. Added the `autoconfirm` optional parameter.
- [4.6.0](Changelog#460): The confirmation GUI for this command now shows the dimension you died at.
- [4.8.4](Changelog#484): Changed `autoconfirm` to `confirmTP`, additionally making it sync to all worlds.
- [5.3.0](Changelog#530): This command now uses already-existing NBT values for the death dimension + coords instead of global variables.
- [9.0.0](Changelog#900):
1. Back has been changed. You will now get a chat with the option to press [YES] to teleport back to your spot; However, the command now can only be used with cheats.
2. Removed the back autoconfirm parameters.
- [9.0.3](Changelog#903): Slightly adjusted back.
- [11.0.0](Changelog2#1100): Re-added the GUI instead of just sending a chat with the option to tp back. No longer requires cheats to use (again).

# ClearItems
## Parameters
- none
## Description
- It's literally "/kill @e[type=item]", just shortened.
- Requires cheats: yes
## Change History
- [2.4.0](Changelog#240): Introduced command.
- [2.4.1](Changelog#241): Me realizing I broke the command on release 😔
- [2.4.10](Changelog#2410): *Actually* fixed command.
- [2.5.0](Changelog#250): Added feedback.
- [3.10.0](Changelog#3100): This command now requires cheats to be enabled.

# Clone
## Parameters
- `[toclone]` - The list of entities to be cloned (does not work with players).
## Description
- Summons a clone from the list of entities, copying the NBT values onto the clone as well.
- Requires cheats: yes
## Change History
- [5.3.0](Changelog#530): Introduced command.