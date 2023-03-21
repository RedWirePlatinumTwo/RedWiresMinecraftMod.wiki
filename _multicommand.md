# Required Parameters
- `[cmds]` - The list of commands to execute.
# Description
- Allows you to execute a list of commands in order, using `/` to seperate each command. For example: `/multicommand "summon wolf/effect give @e[type=wolf] glowing"` will spawn a [Wolf](https://minecraft.fandom.com/wiki/Wolf) and then give all wolves the [Glowing](https://minecraft.fandom.com/wiki/Glowing) effect. To use quotes within quotes, use a backslash. Example: `/multicommand "cmdrepeat 2 \"give @s apple\""`
- Requires cheats: yes
# Changelog
- [4.5.0](Changelog#450): Introduced command.
- [4.5.1](Changelog#451): Removed the [cmdrepeat](_cmdrepeat) limit with this command because it was dumb.