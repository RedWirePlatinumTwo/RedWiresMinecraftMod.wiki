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
## Parameters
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

# CmdRepeat
## Parameters
- `[timestorepeat]` - The amount of times to repeat the command. Maximum 1,000.
- `[cmdmessage]` - The command to repeat. Using `[iterator]` within a command string will replace `[iterator]` with the iteration number for the command loop. (ex: using `/cmdrepeat 4 "give @s apple [iterator]"` will give you 10 apples since it gives 1,2,3, then 4 apples)
- stop - Ends all looping commands (if using 1 tick delay)
- `[shouldtick]` - whether or not the command to be repeated should have a 1-tick delay between each repetition. true by default.
## Description
- Executes `[cmdmessage]` `[timestorepeat]` times with a 1-tick wait delay.
- Requires cheats: yes
## Change History
- [3.8.0](Changelog#380): Introduced command.
- [3.8.3](Changelog#383): Reduced max command use times from 50,000 -> 1,000.
- [3.8.3](Changelog#383): The command will not execute if it uses the same command.
- [4.4.5](Changelog#445): This command will now wait 1 tick between each command repeat instead of repeating the same command all at once.
- [4.4.5](Changelog#445): Increased max command use from 1,000 -> 1,200.
- [4.4.6](Changelog#446): Fixed command repeater thing being dumb.
- [4.4.6](Changelog#446): Added an `[entity]` command because commands with `execute as` or `execute at` or anything of that sort will not work.
- [4.4.7](Changelog#447): Repeating commands effecting multiple entities no longer effect one entity at a time.
- [4.4.7](Changelog#447): A command repeating for a specific entity will stop if the entity dies.
- [4.5.0](Changelog#450): Removed the `[entity]` parameter.
- [4.5.0](Changelog#450): The command message now has to be in quotes to work.
- [4.5.1](Changelog#451): Added the `[delaytime]` parameter.
- [4.5.1](Changelog#451): Removed the whole "using a cmdrepeat within a cmdrepeat" limit. You may now use multiple cmdrepeats within cmdrepeats at your own risk.
- [4.5.3](Changelog#453): The first command repeated is no longer slightly delayed.
- [5.1.0](Changelog#510): Using `[iterator]` within a command string will replace `[iterator]` with the iteration number for the command loop.
- [5.1.2](Changelog#512): Added the stop sub-command.
- [5.1.2](Changelog#512): Changed `delaytime` to `tickdelay`.
- [5.1.3](Changelog#513): _**FUCK**_
- [5.1.4](Changelog#514): Revived the stop sub-command :)
- [5.2.0](Changelog#520): Increased max command use from 1,200 -> 50,000.
- [6.0.0](Changelog#600): This command can no longer be used to execute sub-commands that players should not have permissions to use (ex: kick, ban). Additionally, `tickdelay` has been renamed to `shouldtick`.

# CustomName
## Parameters
- `[entities]` - The entities to rename.
- `[name]` - The (plain string) name to be given.
## Description
- Lets you change the display name for entities but simplified because... uhh.. why not.
- Requires cheats: yes
## Change History
- [6.0.0](Changelog#600): Introduced command.

# CustomPotion
## Parameters
- `[potiontype]` - The type of potion to create.
- `[effects]` - The effect(s) to add to the potion. Can be multiple if separated by a comma (ex: `strength,speed`).
- `[seconds/infinite]` - Defines the time to give the effect(s). Default is 30s, max 2,147,483,646.
- `[amplifier]` - The amplifier to give to the effect(s), max 124.
- `[showParticles]` - Defines if the potion should show the potion particles when applied.
- `[customName]` - Simply gives the potion a name, works the same way as re-naming something with an Anvil.
- `[R]` `[G]` `[B]` - Changes the color of the potion to the given RGB value.
## Description
- You *can* make custom potions without using this specific command, this just makes potion-making simpler.
- Requires cheats: yes.
## Change History
- [5.5.0](Changelog#550): Introduced command.
- [5.5.2](Changelog#552): Improved command, allowing effects from other (forge) mods to be used with potions.
- [5.5.3](Changelog#553): Decreased amplifier cap from 255 -> 127. (byte value moment)
- [5.5.3](Changelog#553): Namespaces for effects are no longer required.
- [5.5.4](Changelog#554): Decreased amplifier cap from 127 -> 124.
- [6.0.0](Changelog#600): if a custom name isn't specified, the name of the potion given will be based on the effects (using potion name if possible).
- [7.0.0](Changelog#700): Removed the RGB command args because the current neoforge version doesn't have an easy way to set custom potion colors.
- [9.0.0](Changelog#900): Re-added the RGB command args.
- [11.1.10](Changelog2#11110): 
- The custompotion command first parameter has been changed to a list with only potion, splash_potion, and lingering_potion instead of a number from 1-3 representing each item respectively. Additionally, hideParticles will now properly hide particles (It was changing the ambient field the entire time)
- Both custompotion and forceeffect have a slightly improved result message + a failure message if the string effect list is invalid.
- [11.1.11](Changelog2#11111): Added an extra failure message for custompotion if anyone attempts to put in a non-potion id ~~like a moron~~ to prevent misuse.

# Despawn
## Parameters
- `[entity]` - The entities to be effected by this command, automatically excludes players.
## Description
- Despawns `[entity]`, basically [/kill](https://minecraft.fandom.com/wiki/Commands/kill) but if you don't want to hear the death sound (like [Wolves](https://minecraft.wiki/w/Wolf) or something lmao).
- Requires cheats: yes
## Change History
- [3.10.0](Changelog#3100): Introduced command.

# Durability
## Parameters
- `[entity]` - the specified entities to be effected by this command.
- reset - Resets the damage points on the item.
- set `[amount]` - Sets an items durability to `[amount]` (subtracted from the items max durability amount).
- damage `[amount]`- Damages an item by `[amount]`, will deal less damage if the item has [Unbreaking](https://minecraft.fandom.com/wiki/Unbreaking) + the enchantment levels.
## Description
- Effects the item that the given entities are holding in their main hand.
- Requires cheats: yes
## Change History
- [3.3.0](Changelog#330): (Re)introduced command.
- [3.13.0](Changelog#3130): The command now requires you specify what `entity` to affect.
- [8.4.3](Changelog#843): Uhhh yeah idk
- [9.0.2](Changelog#902): /durability set now changes the durability amount for the main-hand item starting from the max damage of the item instead of from 0.

# Explosion
## Parameters
- `[pos]` - The position of the explosion.
- `[explosionpower]` - The powerfulness of the explosion, minimum 1, maximum 128.
## Description
- Creates an explosion at `[pos]` with an explosion power of `[explosionpower]`.
- Requires cheats: yes
## Change History
- [3.13.0](Changelog#3130): Introduced command.

# Fling
## Parameters
- `[tofling]` - The specified amount of entities to fling.
## Description
- Flings the specified entities.
## Change History
- [3.8.0](Changelog#380): Introduced command.
- [3.13.1](Changelog#3131): The command no longer affects players.
- [11.2.0](Changelog2#1120): The command now works with players

# ForceEffect
## Parameters
- `[effect]` - The effect(s) to be force-applied. Can be multiple if separated by a comma (ex: `speed,strength`).
- `[seconds/infinite]` - Defines the time to give the effect. Default is 30s, max 2,147,483,646.
- `[amplifier]` - The amplifier to give to the effect, max 2,147,483,646.
- `[hideParticles]` - Defines if the potion should hide the potion particles.
## Description
- Basically the exact same as `effect give`, except you can also apply effects to entities that are normally immune, such as the Wither or Ender Dragon. Additionally, multiple effects can be applied without writing the command multiple times + the amplifier number cap is *much* higher.
- Requires cheats: yes.
## Change History
- [5.5.0](Changelog#550): Introduced command.
- [5.5.2](Changelog#552): Improved command, allowing effects from other (forge) mods to be force-applied.
- [5.5.3](Changelog#553): Namespaces are no longer required when writing effects.
- [5.5.3](Changelog#553): Multiple effects can now be force-applied.
- [11.1.10](Changelog2#11110): Both custompotion and forceeffect have a slightly improved result message + a failure message if the string effect list is invalid.

# GroundItem
## Parameters
- `[item]` - The item that will be spawned as a ground item.
- `[pos]` - The position for the item.
- `[amount]` - The stack of items that will be in `[item]`, minimum 1, maximum 64.
- `[pickupdelayinticks]` - How long it takes for this item to be picked up in [ticks](https://minecraft.fandom.com/wiki/Tick).
- `[candespawn]` - Whether or not this item will be able to despawn after a while.
## Description
- Creates `[item]` as a ground item at `[pos]`.
- Requires cheats: yes
## Change History
- [3.15.0](Changelog#3150): Added /grounditem command, basically /summon Item ~ ~ ~ {Item:{id:"minecraft:diamond_sword",Count:1b}} but simplified.. kind of.
- [3.15.1](Changelog#3151): Slightly changed the positions of the safe item drop + grounditem command.

# Health
## Parameters
- `[entity]` - The specified entities to be effected by this command.
- set `[health]` Setting this above an entities max health simply gives them max health.
- add `[health]` - Adds a specific amount of health to an entity. Can be negative to "damage" entities instead.
- max - Restores max health to the entity.
## Description
- Allows you to simply set, add, or restore max health to `[entity]`.
- Requires cheats: yes
## Change History
- [3.8.0](Changelog#380): Introduced command.
- [4.5.1](Changelog#451): You can now kill entities with this command and have it count as a death.
- [5.0.0](Changelog#500): Revamped command, adding a few extra parameters.
- [5.6.4](Changelog#564): Setting an entities health to 0 with this command will now manually trigger the `LivingDeathEvent` event.

# Hunger
## Parameters
- `[plrs]` - The specified players to be effected by this command.
- set `[hunger]` Setting this above an entities max hunger simply gives them max hunger.
- add `[hunger]` - Adds a specific amount of hunger to an entity. Can be negative.
- max - Restores max hunger to the entity.
## Description
- Allows you to simply set, add, or restore max hunger to `[plrs]`.
- Requires cheats: yes
## Change History
- [3.12.0](Changelog#3120): Introduced command.
- [3.13.0](Changelog#3130): Fixed feedback message.
- [5.0.0](Changelog#500): Revamped command, adding a few extra parameters.
- [5.3.0](Changelog#530): Fixed bug where 2/3 of the command didn't work after revamping because I didn't playtest it.

# InfBlockPlacing
## Parameters
- none - sends a chat with what Infblockplacing is currently set as.
- `[boolean]` - false turns infblockplacing off, true turns it on
## Description
- When enabled, the [Block Placing Bow](Block-Placing-Bow) and [Auto-Bridger](Auto-Bridger) will not consume blocks in your off-hand.
- Requires cheats: yes
## Change History
- [2.6.0](Changelog#260): Introduced command.
- [4.2.0](Changelog#420): This command now also affects the [Auto-Bridger](_Auto-Bridger).

# MultiCommand
## Parameters
- `[cmds]` - The list of commands to execute.
## Description
- Allows you to execute a list of commands in order, using `/` to seperate each command. For example: `/multicommand "summon wolf/effect give @e[type=wolf] glowing"` will spawn a [Wolf](https://minecraft.wiki/w/Wolf) and then give all wolves the [Glowing](https://minecraft.wiki/w/Glowing) effect. To use quotes within quotes, use a backslash. Example: `/multicommand "cmdrepeat 2 \"give @s apple\""`
- Requires cheats: yes
## Change History
- [4.5.0](Changelog#450): Introduced command.
- [4.5.1](Changelog#451): Removed the [cmdrepeat](cmdrepeat) limit with this command because it was dumb.
- [5.4.0](Changelog#540): Slightly improved command.
- [6.0.0](Changelog#600): Fixed command not executing anything if only 1 command is listed. Additionally, this command can no longer be used to execute sub-commands that players should not have permissions to use (ex: kick, ban).

# Paintbrush
## Parameters
- type paintontop - Sets the paintbrush to place the block in your offhand above whatever block you're hovering over.
- type replaceblock - Sets the paintbrush to replace the block you're hovering over with the block in your offhand.
- radius `[radius]` - Sets the max block reach of the [Paintbrush](Paintbrush) to the given `[radius]`.
## Description
- Customization stuff for the [Paintbrush](Paintbrush)... that's basically it.
- Requires cheats: yes
## Change History
- [7.0.0](Changelog#700): Introduced command.

# Pos
## Parameters
- save `[posname]` - Saves your current position as `[posname]`. This cannot be another name that already exists.
- goto `[posname]` - Teleports you to a saved position. This can only be used if cheats are enabled.
- get `[posname]` - Sends a chat with the position name, dimension, and coordinates.
- getall - Sends a chat with all position names, dimensions, and coordinates.
- remove `[posname]` - Removes the saved position from savedpositions.json.
- rename `[posname]` `[newname]` - Renames `[posname]` to `[newname]`. This _also_ cannot be an already existing name.
- update `[posname]` - Updates `[posname]` with your current position.
## Description
- This command allows you to edit any positions you saved so you don't need to write it down somewhere else.
- Requires cheats: no
- Positions are saved per-player in a compoundtag
## Change History
- [4.8.4](Changelog#484): (Re-)introduced command.
- [5.0.0](Changelog#500): Added parameter `overwrite`.
- [11.2.0](Changelog2#1120): Revamped position-saving to use a compoundtag instead of a file stored in the worlds file path

# Paintbucket
## Parameters
- block get  - Sends a chat with the name of the block used for replacing.
- block set `[block]` - Changes the replacement block to `[block]`.
- size get - Sends a chat with the maximum area of blocks that will be replaced when right-clicking an area.
- size set `[x]` - Changes the x, y, and z values to `[x]`.
- size set `[x]` `[y]` `[z]` - Changes the paint bucket size to the respective values.
## Description
- This command allows simply configures the values used for the [Paint Bucket](Paint-Bucket) item.
- The minimum size is 1x1x1 and the maximum is 63x63x63.
- Requires cheats: yes
## Change History
- [5.0.0](Changelog#500): Introduced command.
- [6.0.0](Changelog#600): `getsize` has been changed to `size get` and `setsize` to size set. Same applies to the old `getblock` and `setblock` parameters. The display name of the block will be used when `block get` is used instead of the registry name.
- [6.0.1](Changelog#601): Re-named command to `paintbucket`.

# Redsmod
## Parameters
- check - Sends a message saying whether or not you are using the latest version of my mod.
- check autonotify - Sends a message saying if autoNotify is enabled or not.
- check autonotify `[notif]` - Sets autoNotify to `[notif]`.
- download - Sends a link with the raw RedWiresMod.jar file on GitHub. Clicking it will simply allow you to download the jar file yourself.
## Description
- This command allows you to simply check for the current version of my mod, and download the latest update.
- Requires cheats: no
## Change History
- [5.1.0](Changelog#510): Introduced command.
- [5.1.1](Changelog#511): Increased timeout from 5s -> 10s.
- [5.6.0](Changelog#560): Added a `RedWiresMod.jar` file check for downloading.
- [6.0.0](Changelog#600): This command can only be used in singleplayer worlds.
- [9.0.0](Changelog#900): The download mechanic of this command has been changed, instead posting a chat with the link to the jar file.

# SetEnchantmentLevel
## Parameters
- `[lvl]` - The number to change the enchantment level(s) to.
- `[enchantid]` - The specific enchantment to modify. If not specified, will change all enchantment levels instead.
## Description
- Modifies the enchantment level(s) of the item in your-mainhand to `[lvl]`.
- Requires cheats: yes.
## Change History
- [5.4.0](Changelog#540): Introduced command.
- [5.4.9](Changelog#549): Slightly changed `[enchantmentid]` so that the string id no longer needs to be quoted.
- [6.0.0](Changelog#600): The namespace for an enchantment id is no longer required. For example, `minecraft:sharpness` can be written as just `sharpness`.
- [11.1.7](Changelog2#1117): Performance-wise, /setenchantmentlevel with a specific enchantment ID will no longer loop through the entire enchantment registry for each applied enchantment on the item in main-hand as that was pretty redundant.

# Smite
## Parameters
- `[pos]` - The position of the lightning to strike.
## Description
- Strikes lightning at `[pos]`.
- Requires cheats: yes
## Change History
- [3.13.0](Changelog#3130): Introduced command.
- [5.1.2](Changelog#512): Renamed command to smite.

# Target
## Parameters
- `[targeters]` - The entity(s) to do the attacking.
- `[victim]` - The entity to be attacked.
## Description
- Attempts to make `[targeter]` attack `[victim]` if possible.
- Requires cheats: yes
## Change History
- [4.4.0](Changelog#440): Introduced command.
- [4.4.2](Changelog#442): This command now requires cheats to be enabled.
- [4.4.8](Changelog#448): Changed `[targeter]` to `[targeters]`.
- [4.4.8](Changelog#448): More than one entity can attack `[victim]` instead of only 1 entity.
- [5.0.2](Changelog#502): This command can no longer be used to make an entity attack itself.

# WeaponSpam
## Parameters
- none - Sends a chat with what weaponspam is currently set to.
- `[boolean]` - Value to set weaponspam to
## Description
- When enabled, disables the cooldowns for ranged items such as the [Freeze Bow](Freeze-Bow) or [Grenade Launcher](Grenade-Launcher)
- Requires cheats: yes
## Change History
- [3.1.9](Changelog#319): Renamed `/bowspam` to `/weaponspam`.
- [3.1.9](Changelog#319): The [Sniper](Sniper) and [Grenade](Grenade) are now affected by this command.
- [3.6.1](Changelog#361): If set to true, the [Freeze Bow](Freeze-Bow) can stack freeze time on Withers.

# FlyNoclip
## Parameters
- none - Sends a chat with what the flynoclip variable is set to
- `[bool]` - Value to set flynoclip to
## Descriptions
- When enabled, you will be able to noclip past blocks whilst flying and in Creative mode
- Requires cheats: yes
## Change History
- [11.0.0](Changelog2#1100): (Re-)introduced command