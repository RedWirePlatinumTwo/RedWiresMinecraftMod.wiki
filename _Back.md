# Required Parameters
- none
# Optional Parameters
- confirmTP - Sends a chat with the autoconfirm value.
- confirmTP `[bool]` - Turns autoconfirm on or off.
# Description
- Opens up a confirmation GUI and -if pressed Yes-  teleports you back to the dimension and location of wherever you died. 
- If confirmTP is disabled, you can skip the confirmation GUI and teleport back to your death spot immediately.
- confirmTP is on by default. It's saved in `\config\redsmodconfig.json` (the file will be created upon using the command)
# Confirmation GUI
- This will only show if `confirmTP` is on.

![backgui](https://user-images.githubusercontent.com/85127483/230699016-b5a08631-db3c-4763-9760-25b600608313.png)
- Requires cheats: no
# Change History
- [2.17.0](Changelog#2170): Introduced command.
- [3.11.0](Changelog#3110): Added a "HasDied" variable in case you happen to die exactly at 0,0,0.
- [4.2.16](Changelog#4216): Added a confirmation GUI.
- [4.2.16](Changelog#4216): Made the message that appears if you haven't died slightly more threatening.
- [4.2.16](Changelog#4216): Added the `autoconfirm` optional parameter.
- [4.6.0](Changelog#460): The confirmation GUI for this command now shows the dimension you died at.
- [4.8.4](Changelog#484): Changed `autoconfirm` to `confirmTP`, additionally making it sync to all worlds.