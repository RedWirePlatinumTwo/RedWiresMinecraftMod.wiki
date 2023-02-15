# Required Parameters
- none
# Optional Parameters
- autoconfirm - Sends a chat with the autoconfirm value.
- autoconfirm `[bool]` - Turns autoconfirm on or off.
# Description
- Opens up a confirmation GUI and -if pressed Yes-  teleports you back to the dimension and location of wherever you died. If autoconfirm is enabled, you can skip the confirmation GUI and teleport back to your death spot immediately.
- Requires cheats: no
# Change History
- [2.17.0](Changelog#2170): Introduced command.
- [3.11.0](Changelog#3110): Added a "HasDied" variable in case you happen to die exactly at 0,0,0.
- [4.2.16](Changelog#4216): Added a confirmation GUI.
- [4.2.16](Changelog#4216): Made the message that appears if you haven't died slightly more threatening.
- [4.2.16](Changelog#4216): Added the `autoconfirm` optional parameter.