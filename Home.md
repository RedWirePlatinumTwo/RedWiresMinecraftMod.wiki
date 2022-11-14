# How do I install this mod?
1. Download Minecraft v1.19.2 - 43.1.47 on https://files.minecraftforge.net/net/minecraftforge/forge/ (If you don't have it, click on this link, which will directly download the installer https://maven.minecraftforge.net/net/minecraftforge/forge/1.19.2-43.1.47/forge-1.19.2-43.1.47-installer.jar)
2. Run the installer jar file with java. If you don't have it, you can install java from here https://www.java.com/en/download/
3. Go to the Java Edition install directory (C:\Users\username\AppData\Roaming\\.minecraft) and find a folder named "mods" (or make one)
4. Copy (or cut) and Paste RedWiresMod.jar into that folder
5. you're done :)))

# What is this mod about?
- Nothing.. really. I guess you could call this a quality-of-life mod with a side of shitposting.
# How was this mod made?
- This mod was made entirely in [MCreator](https://mcreator.net/).. because I don't know anything about java coding LOL.
# What if I encounter a bug/glitch?
Report it on https://github.com/RedWirePlatinumTwo/RedWiresMinecraftMod/issues please and ty.
#
For info on items, see the Table of Contents.
(also this wiki is currently under re-construction)
# Other random mod details
- Bonemeal is useable on sugarcanes.
- Overwritten the magma block and cactus smelting recipes. Making green dye is done through the crafting table instead of the furnace.
- Regeneration potions can be made into Poison potions with a fermented spider eye.
- Killing entities gives you points based on their max health x10, except for the wither which gives 9,000,000 points and the ender dragon giving 27,000,000.
- Crying obsidian can be smelted or blasted into regular obsidian
- If weaponspam is set to true, freeze time will stack for withers.
- Harvesting wheat with an item with the Fortune command will give you more wheat instead of just more seeds.
- Armor Swapping. This works by right clicking with an armor item in your hand, and it'll swap out the current item you're wearing and equip the item in your hand.
# InfBridging command
- Toggles whether blocks should be consumed when you use the auto-bridger.
# Clearitems command
- Literally just '/kill @e[type=item]' but shortened.
# Weaponspam command
- Lets you choose whether to keep the cooldowns for modded bows + guns off or on.
# Infblockplacing command
- Toggles whether blocks should be consumed when you shoot the block placing bow.
# Back command
- Teleports you back to your last death spot. Apparently this was a thing in early Minecraft versions, so I simply added it back.
# Durability command
Similar to the /enchantment command, this is based on the whatever entities are holding in their main hand.
- durability `[entity]` set `[amount]` - Sets the item durability to the given amount
- durability `[entity]` damage `[amount]` - damages the item by the given amount.
- durability `[entity]` reset - makes the item good as new.
# Fling command
- Flings specified entities.
# Cmdrepeat command
- Lets you repeat a command a given amount of times, max 1,000.
# Sethealth command
- Lets you set the health of specified entities. Minimum health limit is 1.
# Despawn command
- Lets you despawn certain entities if you don't want to hear their death sound (like wolves). Will ignore players.
# Dealdamage command
- Deals a specified amount of damage to the given entities.
# Sethunger command
- Lets you set the hunger to specified players.
# Canbuild command
- Lets you choose whether to let players build or not.
# Explosion command
- Lets you make an explosion at a specified position with a specified explosion power.
# Lightning command
- Smite your enemies.
# Mount command
- Makes the first entity in the command ride the second entity.
# Grounditem command
- Required params: `item` and `pos`
- Optional params:
- `amount`: the stack size of the ground item.
- `pickupdelayinticks`: the pick up delay.. in ticks. just as it says.
- `candespawn`: whether or not this item will despawn after a while.