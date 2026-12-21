For changes v10 and earlier, see [Changelog](Changelog)
# 14.1.1
- Removed a handful of forge-namespaced tags from my mod as they are no longer needed
- Fix bug where armors could be upgraded up to diamond with only 1 of a given item material. Additionally, each material count requirement has been upped by 1 to match the crafting recipe
- Migrated (and removed) several separate global player variables into grouped compoundtag data variables
- The arrow crafting recipe for the [Water](Water-Arrow), [Lava](Lava-Arrow), and [Freeze Bow](Freeze-Arrow) have been changed to 1 item relating to the bow element + 8 surrounding arrows (The previous recipe, which was just 1 item + 1 arrow, should've been shapeless but I never made it that way)
- Moved /infblockplacing to [/autobridge](Commands#Autobridge). /autobridge now requires cheats to be used.
- The [Auto Bridger](Auto-Bridger) will now only create bridges with a width higher than 1 while in creative mode
# 14.1.0
The "I-just-wanted-to-simplify-my-autobridger-crafting-recipe-but-my-brain-went-into-overdrive" update
- The [Auto Bridger](Auto-Bridger) crafting recipe has been simplified to a shapeless recipe with only Paper + Wooden Pickaxe
- The [Time Bomb](Time-Bomb) crafting recipe has been simplified to a shapeless recipe with only a clock + TNT (reduced explosion power from 8 -> 4 as it no longer needs 7 gunpowder)
- Replaced the 2 strings with iron ingots for the [Portal Gun](Portal-Gun) crafting recipe
- The custom Magma Block recipe has been changed from a shapeless recipe (1 lava bucket + 1 netherrack = 4 magma blocks) to a shaped recipe (1 lava bucket + 8 netherrack = 8 magma blocks)
- Changed sponge crafting recipe: 4 yellow wool + 1 bucket -> 4 horn corral block + 1 [Mod Item](Mod-Item)
- The Elytra no longer requires a [Mod-Item](Mod-Item) to be crafted at the expense of it being (obviously) more expensive (1 stick + 6 feathers + 1 Mod Item -> 1 end rod + 2 membranes + 4 feathers)
- Added a custom bread recipe: 3 Hay blocks = 9 bread
- Tree saplings can be crafted with a stick and a leaf block corresponding to that tree type (Including Mangrove Propagule, although not quite sapling)
- The Iron Golem + Wither can now be crafted as a spawn egg, because why not
- Each dead coral block can be turned back to normal with 8 of said block + a water bucket in a crafting table
- Coral blocks can now be turned to/from Corals in the crafting table. Same applies to Corals and Coral Fans
- Certain spawn eggs craftable with the [Mod Item](Mod-Item) no longer requires another mod item if the recipe contains another spawn egg (additionally, moved all recipes to the Redstone category instead of misc)
- Added the following mob spawn egg ([special](craftSpecialItems)) crafting recipes: Sniffer, Silverfish, Witch, Husk, Stray, Dolphin, Armadillo, Cod, Axolotl, Bee, Bogged, Endermite, Ravager, Evoker, Piglin, Piglin Brute, Hoglin, Breeze, Rabbit
- Have too many seeds on hand? Burn them! Wheat, Melon, and Pumpkin seeds can now be used as furnace fuel, sharing the same smelt time as sticks
- Gave [disableVoidDarkness](Gamerules#disableVoidDarkness) a proper gamerule description
- Added [disableCreativePickupLoss](Gamerules#disableCreativePickupLoss), which prevents items being discarded when you "pick" them up with a full inventory when enabled.
- Wet Sponges can have the water extracted by right clicking it with an empty Bucket
- [relentlessFire](Gamerules#relentlessFire) also checks if Fire Resistance or [Invincibility](Invincibility) is applied before spreading fire, and requires gamerule doFireTick to be enabled
- Punching a full-grown wheat crop will drop 2-5 wheat (just like Potatoes and Carrots) alongside the Fortune enchantment boost
# 14.0.1
Much-needed food saturation changes, because I didn't realize how comically bad 2022-me made the values (because of a huge misunderstanding when new to MCreator) until making them in-game recently.
- Increased [Cooked Egg](Cooked-Egg) saturation from 0.25 -> 6
- Increased [Cooked Cactus](Cooked-Cactus) saturation from 0.25 -> 6
- Increased [Baguette](Baguette) saturation from 0.5 -> 12
- Increased [Burger](Burger) saturation from 0.65 -> 14
# 14.0.0
- Bumped NeoForge 1.21.1 version to `21.1.265`
- Flying while the [Crawl toggle](Crawl-Keybind) is active will now automatically disable it
- Re-added Caves + Floating Islands (and Biome customization for the two) to the world preset options on game creation
- The slabToBlock map builder that runs once on world load will no longer log each block and its corresponding stair type
- Added gamerule [disableVoidDarkness](DisableVoidDarkness), which simply disables the lower-half of the games skybox being black when below y=63, and black fog scaling when falling into the void
- The [Crawl Keybind](Crawl-Keybind) itself is no longer placed under an untranslated `key.category.redwiresmod.movement` category (thanks, MCreator)
- The [GetModItem](GetModItem) command now optionally lets you choose a number between 1-64 for the amount of [Mod Item](Mod-Item) that you want. By default it's still 64
# 13.0.1
- Fixed a minor issue where `UncraftTypeIterator` could exceed `UncraftTypeMax` when shifting to/from different recipe patterns in the [Uncrafting Table](Uncrafting-Table)
- Slight improvement to Key-state tracking
# 13.0.0
After some consideration, I've decided to keep this mod on Neoforge 1.21.1 instead of constantly chasing newer versions that MCreator adds. Not only is it primarily considered a popular mod version, but also it means I don't have to suffer constantly porting my code every time. Unless a newer version surpasses 1.21.1 in popularity, it's staying on 1.21.1. Also, due to the significant difference between world save data in 26.x.x and 1.21.x, newer worlds will unfortunately be unloadable.

Tl;dr: I downgraded mod to 1.21.1 for maintainability and potential compatibility with other mods
- Downgraded Neoforge version to `1.21.1 - 21.1.232`
- Updated the [Illusioner Spawn Egg](Spawn-Eggs#Illusioner-Spawn-Egg) texture to fit the old egg textures
- The [Market Block](Market-Block) crafting recipe has been changed to 1 plank (any) + 4 emeralds
- Fixed issues with the [Uncrafting Table](Uncrafting-Table) unintentionally introduced due to internal code changes
- Re-added a `LivingFallEvent` cancellation when landing on a Slime Block whilst crouching (that was fixed in 1.21.2)
- Added a custom crafting recipe(s): Any 2 slabs can be crafted into its full-block counterpart by placing them vertically in a crafting grid. (Uncrafting Table does not recognize this as a recipe, but tbf you already have 6 slabs -> 3 blocks anyway)
# 12.0.2
- Restored proper color interpolation for the [Display Health](Display-Entity-Health) gamerule (after having accidentally silently kneecapping it in a previous update)
- Bump Neoforge version to `26.1.2.95`
# 12.0.1
- Fixed broken game rule localization keys
# 12.0.0
- Upgraded minecraft version to v26.1.2
# 11.2.4
- The [Jetpack](Jetpack) will now only be damaged based on cumulative flight time + reduced unnecessary NBT sync calls when idle
# 11.2.3
- Restored smoothness for the [Jetpack](Jetpack) fuel display. Additionally, there is now a health display so it's easier to monitor the jetpack's status as it's being used
# 11.2.2
- Fixed [Jetpack](Jetpack) durability draining during usage after the 11.2.0 NBT change. The fuel display isn't as smooth as it should be, but I also literally have no idea why it's like that
# 11.2.1
- Removed the Auto-Stairer as a separate item. The [Auto Bridger](Auto-Bridger) can still be toggled to/from stair mode as it's now part of the items functionality.
# 11.2.0
- Sanitized some of the chat messages and variables used in this mod to be more MCreator platform-friendly.
- The shit block is now named as [turd](Turd). Unlike my previous registry id re-names, I'm actually using `Registry.addAlias` so the block survives the id rename.
- The imFuckingPissedMode is now [everyoneDiesMode](everyoneDiesMode)
- All entity NBT tags that were used with my mod are now in a sub-category to prevent collision. Any existing tags are now stale + this also technically un-tames existing [tamed monsters](tameableMonsters).
- The [pos](pos) system now works by saving the position data to a per-player global compoundtag. If `savedpositions.json` still exists, it will automatically undergo a one-time conversion to compoundtag.
- [Pos overwrite](pos) is now `pos update`
- Revamped the [Portal Gun](Portal-Gun) system. Instead of 18 separate number variables (x,y,z for blue, another for orange, repeated for nether and end), the portal positions are also saved in a compoundtag. Any existing portal blocks placed down will still work, but will not be despawned.
- Added a `VarsBackup` global player variable which saves a snapshot of all player variables when leaving the world. This will make variable migration easier instead of basically killing the old system for any changes in the future.
- The registry ID of [Jetpack](Jetpack) is now `redwiresmod:jetpack`
- The [Fling](Fling) command now works with players
# 11.1.11
One.
- Added an extra failure message for [custompotion](custompotion) if anyone attempts to put in a non-potion id ~~like a moron~~ to prevent misuse.
# 11.1.10
- The [custompotion](custompotion) command first parameter has been changed to a list with only `potion`, `splash_potion`, and `lingering_potion` instead of a number from 1-3 representing each item respectively. Additionally, `hideParticles` will now *properly* hide particles (It was changing the `ambient` field the entire time)
- Both [custompotion](custompotion) and [forceeffect](forceeffect) have a slightly improved result message + a failure message if the string effect list is invalid.
- Removed some global variables in exchange for runtime-temporary per-player variables (This should change nothing in-game, but now there's less clutter for me specifically)
# 11.1.9
- Added a 1-tick delay for the hatredPing + insanityPing global boolean field resets to ensure all entities get iterated
# 11.1.8
- Improved the [tamed monster](tameableMonsters) death message (again) by directly using `getLocalizedDeathMessage` from the damage source on death.
- Improved performance for [Universal Hatred](Universal-Hatred) and [Insanity Mode](InsanityMode) (Universal Hatred, instead of looping all entities on effect application, then looping through all entities *again* to target, will instead use a global boolean flag alongside the world tick checker. The same has also been added to Insanity Mode which "pings" all hostile mobs immediately on player join)
# 11.1.7
- Minor code improvements across the mod
- Performance-wise, [/setenchantmentlevel](setEnchantmentLevel) with a specific enchantment ID will no longer loop through the entire enchantment registry for each applied enchantment on the item in main-hand as that was pretty redundant.
- Added a Mixin to provide instant roman numeral replacements for enchantment and potion levels (Only really visible through creative mode gameplay, but still)
# 11.1.6
- The death message that sends if a [Tamed Monster](tameableMonsters) dies will now use stylized components instead of plain text.
# 11.1.5
- Revised functionality for [Universal Hatred](Universal-Hatred) and [Insanity Mode](InsanityMode) post 11.0.0.
    - Although I didn't list it in the major v11 changes, Universal Hatred was changed to use a global array list to save and remove entities with the effect, which "pings" entities only when an entity is added or when an entity joins the world. This wasn't very effective, and I have a feeling it causes a crash that I've been noticing recently (although not 100% sure). Now, it'll "ping" entities when the effect is applied for the first time on an entity, and then it'll periodically ping all entities every 200th world tick automatically.
- The same thing applied for Insanity Mode, as it would only "ping" all entities to target you when an entity joined the world and nowhere else. Now, it'll ping all entities only every 200th world tick as well.
# 11.1.4
- The [Entity to Spawn Egg Converter](Entity-To-Spawn-Egg-Converter) now directly uses `SpawnEggItem.byId` as opposed to running a command that attempts to give an item under the `minecraft` or `redwiresmod` namespace.
- Fixed said item mentioned not giving a [Grenade](Grenade) if attempting to convert a [Grenade Entity](Grenade-Entity) to a spawn egg.
# 11.1.3
- Fixed thing I overlooked where not having the "Obtain Ancient Debris" advancement would let you buy Netherite Ingots from the [Market block](Market-block).
# 11.1.2
- Moved `PlayerMixin` in `mixins.redwiresmod.json` to the common mixins list
- Added a `KeyStateTracker` C2S packet for true client-server cooperation.
- The [Crawl keybind](Crawl-Keybind) is now toggleable from a combo Sneak + itself instead of Shift + itself.
- Re-worked how the [Market block](Market-block) shop GUI works internally, using an actual database of shop items as opposed to faking it with procedures.
# 11.1.1
- Updated the texture of the [Illusioner Egg](Spawn-Eggs#Illusioner-Spawn-Egg) to fit with the 1.21.5+ spawn egg texture changes. The egg also now works perfectly like how other spawn eggs work (By making it a subclass of `SpawnEggItem`, as opposed to trying to mimick the behaviors in a procedure).
- Fixed [Time Reversing](Time-Reversing) and [Time Advancing](Time-Advancing) affecting itself when it shouldn't (I was comparing `Holder<MobEffect>` instead of the `MobEffect`s themselves. woops).
# 11.1.0
- Fixed [Time Reversing](Time-Reversing) effect duration-setting + can no longer affect itself (again).
- Added [Time Advancing](Time-Advancing), the negative counterpart of [Time Reversing](Time-Reversing) in which effects expire faster.
- Added [Amplifier Decreaser](Amplifier-Decreaser), the negative counterpart of [Amplifier Increaser](Amplifier-Increaser) which decreases the level of active potion effects with a minimum of 0.
# 11.0.1
- Fixed the [Jetpack](Jetpack) not working with the version change (+ Re-worked how it functions)
# 11.0.0
- Upgraded mod version to NeoForge 1.21.8-21.8.31
- Changed several, and I mean *SEVERAL* procedures for performance boost (Primarily, a majority of things are now handled server-side only, instead of attempting to handle in both client and server).
- [Iron Key](Iron-Key) no longer auto-closes doors after opening said doors.
- Removed mod recipe auto-unlock in exchange for said recipes now properly having their own advancement requirements to unlock
- Removed gamerule tamedPetAutoAttack
- Improved functionality of the [Soul Furnace](Soul-Furnace) with infinite fuel source, but reduced smelt speed from x3 -> x2.5
- [Jetpack](Jetpack) and [Soul Furnace](Soul-Furnace) now have a smoother visual progress
- The [Trash](Trash) now requires a Bundle before clearing trash instead of just deleting said items
- Added gamerule [Display Entity Health](Display-Entity-Health)
- Added an advancement system (Still kind of a W.I.P. though)
- The [Uncrafting Table](Uncrafting-Table) now lets you filter between recipes containing tagged items as ingredients
- Removed Reforger. All armor/weapon upgrading "recipes" have been moved to the Anvil
- Removed the Tamed Monster HP display per-tick in favor of the [Display Health](Display-Entity-Health) gamerule
- [Slime Boots](Slime-Boots) no longer require the Mod Item to be crafted, has a re-worked durability system. Boots take 1 damage each time it nullifies fall damage, plus 1 for each 10 block height (offset from 3)
- Slightly adjusted [Trash](Trash) and [Safe](Safe) blocks to have them still work if something very specific happens
- [Illusioner Egg](Spawn-Eggs#Illusioner-Spawn-Egg) now changes spawn of both regular Spawner and Trial Spawner
- Removed Special Milk 
- Fixed [Safe](Safe) block-break particles appearing twice as much as normal
- Brought back the [/back](Back) GUI and un-did the perm level 2 requirements for using the command. However, you can now only teleport back *once* per-death
- [deathButFunny](deathButFunny) no longer applies to Players
- Removed javassist from the mod jar. Methods for entities are now modified with Mixins instead of making a class at runtime
- [tameableMonsters](tameableMonsters) now use UUID NBT tags to define the owners and attack targets instead of string UUIDs
- [tameableMonsters](tameableMonsters) will no longer gain infinite fire resistance + will no longer burn in the sun (not just for zombies this time) + will be extinguished immediately when tamed
- Updated Crawl keybind: now shows visually on the server instead of being client-only
- Point-earning on block mine now only applies to ores
	- Coal and Copper earns you the Block price x1
	- Iron and Emerald ore earns x2
	- Redstone, Lapis Lazuli, and Gold ore earns x5
	- Diamond ore earns x10
	- Ancient Debris earns x20
- Point-earning on entity attack is now capped to current health of the attacked entity before damage (Ex: Dealing 10 damage to an entity with only 4 HP earns you 4 x Entity kill price)
- Removed earning points upon leveling up
- [Market Block](Market-Block) sub-GUIs will now re-open the main menu upon closing it
- Re-added the [/flynoclip](FlyNoclip) command thanks to mixins 😎
- Doubled the amount of feathers earned in the wool + sticks crafting recipe
- Fixed block duplication glitch with [Block Swapper](Block-Swapper)
- The [Block Swapper](Block-Swapper) can no longer break blocks (at all) + reverted swapping back to left-click
- Added gamerule [sugarCaneMaxHeight](sugarCaneMaxHeight)
- The fire rate of the [Fire Extinguisher](Fire-Extinguisher) and [Flamethrower](Flamethrower) has been improved significantly.
- Improved on the No-AI on spawn if [deathButFunny](deathButFunny) is set to true. Slimes still cannot be spawned with no AI with the gamerule enabled, but all converted entities will properly turn on AI if the former entity had it off from the custom death.
- Decreased [Fragility](Fragility) bonus damage from 50% per level -> 25%.
# 10.0.5
- Golden tools and armor are now properly modified on game-start to have [the same durability as their iron counterpart](Vanilla-Changes) instead of modding max damage when in an entities inventory.
# 10.0.4
- The [Uncrafting Table](Uncrafting-Table) now allows selecting multiple recipes if an item has more than one way to craft it.
- Slightly changed the recipe for the Rose Bush, Lilac and Peony so its no longer shapeless and also gives 3 of said item.
- The [Uncrafting Table](Uncrafting-Table) recipe has been changed.
- The [Uncrafting Table](Uncrafting-Table) can once again un-craft items if damaged since it now needs the [Mod Item](Mod-Item).
- The crafting recipe for Vine has been changed to 4 ladders and 1 grass instead of 4 grass and 1 ladder.
# 10.0.3
- Fixed output items blinking out of existence for a single tick occasionally for the [Uncrafting Table](Uncrafting-Table).
# 10.0.2
- Due to an issue with the [Market Block](Market-Block) shop GUI arrows not re-appearing when it should, both arrows are now always visible.
- Decreased [Market Block](Market-Block) item sell price from 80% -> 70% of the buying price (excluding discounts).
- The [Market Block](Market-Block) item sell price will no longer lower itself if the sell price ends up being higher than the buying price.
- The [Uncrafting Table](Uncrafting-Table) is now automatic.
# 10.0.1
- The [Reforger](Reforger) and [Market Block](Market-Block) are no longer block entities.
- Fixed the [Reforger](Reforger) (as of 7.0.0) basically creating the upgraded item disguised as the item-to-upgrade instead of.. yknow.. actually upgrading the item.