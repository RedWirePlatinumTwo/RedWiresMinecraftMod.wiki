# Required Parameters
- none - Sends a chat with the option to teleport to the last location you died at, or sends a failure message if you haven't died.
# Description
- Simply lets you go _back_ to where you died.
- Requires cheats: yes
# Change History
- [2.17.0](Changelog#2170): Introduced command.
- [3.11.0](Changelog#3110): Added a "HasDied" variable in case you happen to die exactly at 0,0,0.
- [4.2.16](Changelog#4216): Added a confirmation GUI.
- [4.2.16](Changelog#4216): Made the message that appears if you haven't died slightly more threatening.
- [4.2.16](Changelog#4216): Added the `autoconfirm` optional parameter.
- [4.6.0](Changelog#460): The confirmation GUI for this command now shows the dimension you died at.
- [4.8.4](Changelog#484): Changed `autoconfirm` to `confirmTP`, additionally making it sync to all worlds.
- [5.3.0](Changelog#530): This command now uses already-existing NBT values for the death dimension + coords instead of global variables.
- [9.0.0](Changelog#900):
1. Back has been changed. You will now get a chat with the option to press [YES] to teleport back to your spot; However, the command now can only be used with cheats.
2. Removed the back autoconfirm parameters.
- [9.0.3](Changelog#903): Slightly adjusted back.