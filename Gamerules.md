# autoIgnitedCreepers
## Description
- If enabled, [Creepers](https://minecraft.fandom.com/wiki/Creeper) will exist just to explode... basically. Combined with [InstaExplosionCreepers](Gamerules#InstaExplosionCreepers), the game becomes hell.
## Change History
- [3.1.0](Changelog#310): Introduced gamerule.

# autoKillCreepers
## Description
- Instantly kills [Creepers](https://minecraft.wiki/w/Creeper) upon targeting a player when enabled.
## Change History
- [6.0.0](Changelog#600): Re-introduced command because I mis-read a warning text in devlog a LOOONG time ago.

# craftSpecialItems
## Description
- When enabled, lets you craft a bunch of items that you shouldn't, whether it's OP or just because why not. [Click here for the list of recipes.](craftSpecialItems-Recipes)
## Change History
- [3.9.0](Changelog#390): Introduced gamerule.

# damageGoBrr
## Description
- When enabled, sets your attack speed attribute to the highest value *BUT* also removes i-frames for all entities.
- This is a half-shitpost half-serious thing ngl.
## Change History
- [5.4.0](Changelog#540): Introduced gamerule.

# deathButFunny
## Description
- So basically, when this is enabled it takes [Flowey's death in the Undertale Genocide Package](https://www.youtube.com/watch?v=JfyXB2JHkoM&t=62) and turns it into an absolute joke. This is originally a shitpost roblox exploit script I made, but I re-made it for my mod because yeah. What this actually does is play the flowey audio, disables AI for the entities, and then "kills" it like 7 more times while spawning red carpets that cannot be picked up (fake blood). When an entity is doing the death thing, all damage source types are blocked *except* `generic_kill`.
- **Warning:** Slimes/Magma cubes cannot be (initially) spawned with No AI when this is enabled. I have this set to turn off on spawn because if a larger slime is killed, the smaller slimes will also spawn in with no AI.
- While the entity does the modified death, `isAlive()` and `canBeSeenAsEnemy()` for the entity will always return `false`.
## Change History
- [5.4.0](Changelog#540): Introduced gamerule.
- [5.4.1](Changelog#541): Creepers will no longer detonate themselves during the funny death phase.
- [5.4.2](Changelog#542): This gamerule no longer applies to the Ender Dragon.
- [5.4.8](Changelog#548): Entities about to do the funny death will have the Glowing effect for 4s before getting damaged.
- [5.6.2](Changelog#562): Zombie Villagers can no longer be (initially) spawned with AI disabled if this gamerule is enabled.
- [8.1.3](Changelog#813): Entities doing the custom death will no longer be "attacked" by other entities considering that it's already dead.
- [8.1.4](Changelog#814): Changed exiting and rejoining a world while an entity is doing the custom death so it will drop its loot on death depending on the custom death phase.
- [10.0.0](Changelog#1000): Slightly improved custom death.
- [11.0.0](Changelog2#1100): Custom death no longer applies to players.

# displayEntityHealth
## Description
- Uses the entity nametag system to display the name of entity as well as its health. The current health part scales from green -> yellow -> red based on it's max HP.
## Display image
<img width="532" height="267" alt="image" src="https://github.com/user-attachments/assets/dfa2df5c-0ef3-42e0-96ce-b48d7eba0900" />

## Change History
- [11.0.0](Changelog2#1100): Introduced gamerule.
- [12.0.2](Changelog2#1202): Restored proper color interpolation for the Display Health gamerule (after having accidentally silently kneecapping it in a previous update)

# doFunnyVineBoom
## Description
- If enabled, the vine boom sound effect will play every time you get damaged.
## Change History
- [2.5.0](Changelog#250): Added a 0.5s cooldown for the vine boom sound.
- [3.9.13](Changelog#3913): MCreator decided to make tag-checking EXCLUSIVELY for custom tags so I couldn't use "HurtTime" so.. yeah
- [3.13.5](Changelog#3135): The vine boom sound will no longer play in certain situations where you don't actually take damage.
- [3.13.10](Changelog#31310): The vine boom sound will no longer play twice if damaged with the [Fragility](Fragility) effect.

# doSlimeSpawning
## Description
- If disabled, slimes will simply not spawn.
- If disabled via a command, all slimes straight up die.
## Change History
- [2.3.0](Changelog#230): Introduced gamerule.
- [2.4.6](Changelog#246): Changing this gamerule to false will instantly kill all slimes.
- [3.8.2](Changelog#382): Decreased Y axis teleportation for slimes from -128 -> -2,000
- [4.2.0](Changelog#420): This gamerule no longer affects Magma Cubes.
- [4.8.0](Changelog#480): The "entity spawns" event will be canceled if a slime spawns and this gamerule is enabled instead of teleporting a slime to Y -2,000.

# everyoneDiesMode
## Description
- If enabled, applies the following effects at an infinite time to you:
* [Strength](https://minecraft.wiki/w/Strength) 2,147,483,646
* [Haste](https://minecraft.wiki/w/Haste) 2,147,483,646
* [Speed](https://minecraft.wiki/w/Speed) 5
* [Debuff Immunity](Debuff-Immunity)
* [Invincibility](Invincibility)
* [Regeneration](https://minecraft.wiki/w/Regeneration) 2,147,483,646
* [Invincibility](Invincibility)
* [Uno Reverse](Uno-Reverse)
- Because why not release your anger on block game.
## Change History
- [2.7.0](Changelog#270): Introduced gamerule.
- [2.15.1](Changelog#2151): The effects obtained from this gamerule re-apply when you respawn.
- [2.15.1](Changelog#2151): You will additionally get the [Time Reversing](Time-Reversing) effect.
- [4.8.0](Changelog#480): Swapped Resistance and [Flying](Flying) for [Invincibility](Invincibility).
- [5.5.8](Changelog#558): Improved gamemode just because :3
- [11.2.0](Changelog2#1120): Renamed gamemode to "EveryoneDiesMode"

# insanityMode
## Description
- If enabled, all hostile mobs (*not* neutrals, such as endermen or piglins) will constantly target the nearest player.
## Change History
- [2.7.0](Changelog#270): Introduced gamerule.
- [5.4.7](Changelog#547): Entirely changed gamerule. Instead of applying [Fragility](Fragility) at max level, all hostile mobs will instead constantly target the nearest player.
- [11.1.5](Changelog2#1115): Revised functionality as of the (undocumented) change in v11. Entities are now pinged every 200th world tick instead of only when an entity spawns.
- [11.1.8](Changelog2#1118): Improved performance for Universal Hatred and Insanity Mode (Universal Hatred, instead of looping all entities on effect application, then looping through all entities again to target, will instead use a global boolean flag alongside the world tick checker. The same has also been added to Insanity Mode which "pings" all hostile mobs immediately on player join)

# instaExplosionCreepers
## Description
- If enabled, [Creepers](https://minecraft.wiki/w/Creeper) will automatically explode instead of having an explosion delay of 1.5s
## Change History
- [3.1.0](Changelog#310): Introduced gamerule.
- [5.2.2](Changelog#522): Setting this to true will now set the Fuse time of Creepers to 1 (ticks) instead of 0.

# keepPoints
## Description
- If disabled, your points will reset to 0, your block mining price will reset to 5, entity killing price will reset to 10, and multiplier price will be reset to 1000 on death.
## Change History
- [2.4.9](Changelog#249): Replaced keepCoins with keepPoints.
- [3.18.2](Changelog#3182): Dying will also reset PointsToCollect (a deprecated variable) to 0.
- [4.2.15](Changelog#4215): Dying will additionally reset the block mining and entity killing prices back to their default values.
- [5.4.5](Changelog#545): The multiplier price will also be reset on death.

# passiveAggressiveness
## Description
- If enabled, passive entities will now shoot arrows that deal 3 damage (2 for players, apparently) at whoever is attacking them every 2 seconds, sprinting towards them when shooting. Passive entities can also automatically target any other entity targeting them within 100 blocks.
## Change History
- [5.6.0](Changelog#560): Introduced gamerule.
- [5.6.1](Changelog#561): Improved targeting-related stuff.
- [5.6.2](Changelog#562): Ocelots, Cats, Wolves, and Foxes no longer shoot arrows when this gamerule is enabled.
- [5.6.3](Changelog#563): Passive entities will no longer set to their attack targets to players in creative mode.
- [6.0.0](Changelog#600): Passive entities will now only auto-target entities targeting it if within line of sight.

# relentlessFire
## Description
- If enabled, entities on fire will keep creating fire blocks below them until extinguished, and magma blocks can set you on fire.
## Change History
- [2.8.0](Changelog#280): Introduced gamerule.
- [2.17.0](Changelog#2170): Entities can no longer spread fire if they have the [Fire Resistance](https://minecraft.wiki/w/Fire_Resistance) effect.
- [4.8.1](Changelog#481): Entities can no longer spread fire if they have [Invincibility](Invincibility).
- [8.3.1](Changelog#831): Entities on fire with this gamerule enabled will no longer spread if it's raining (unless there's something covering the sky).

# respawnLastClickedBed
## Description
- If enabled, you will respawn to where-ever you last used a bed, whether or not the bed is destroyed. Make sure you don't accidentally set yourself up to be loop-killed.
## Change History
- [2.3.0](Changelog#230): Introduced gamerule.
- [4.8.4](Changelog#484): Drinking a [Recall Potion](Recall-Potion) and having this gamerule disabled will teleport it to the vanilla player spawn point instead of wherever a bed was last right-clicked.

# strongerFarmland
## Description
- When enabled, crops will no longer be destroyed if it gets trampled.
## Change History
- [4.8.0](Changelog#480): Introduced gamerule.

# tameableMonsters
<details>
<summary>Click to show gamerule info</summary>

## Description
- Allows you to tame most monsters (except for slimes + magma cubes and the ender dragon) when enabled. The items needed to tame said monster mostly correspond with the item(s) they drop on death, but the list of entities/items are as such:
----
- Zombie/Zombie Villager/Husk/Drowned - Rotten Flesh
- Skeleton/Wither Skeleton/Stray - Bone
- Blaze - Blaze Powder
- Spider/Cave Spider - Spider Eye
- Guardian/Elder Guardian - Prismarine Shard
- Enderman/Endermite - Carved Pumpkin
- Illusioner/Ravager/Evoker/Pillager - Emerald
- Ghast - Ghast Tear
- Creeper - Gunpowder
- Phantom - Phantom Membrane
- Piglin/Piglin Brute/Zombified Piglin - Gold Ingot
- Shulker - Shulker Shell
- Silverfish - Cobblestone
- Warden - Sculk Catalyst
----
- Monsters that get tamed will have their `generic:movement_speed` modified to 0.35 (if lower), will deal +2 damage (increases the `generic:attack_damage` attribute by 2).
- When an Undead Monster is tamed:
   - `canBeSeenAsEnemy()` always returns `false`
   - `canAttackType(EntityType)` always returns `false`
   - `isSunBurnTick()` is cancelled so undead tamed monster can be by your side
   - `isPreventingPlayerRest(ServerLevel, Player)` always returns false
   - `canTargetEntity(Entity)` for the `Warden` will only return `true` if the entity has the same UUID as the wardens "MonsterTarget" UUID NBT
- Tamed Monsters will not be able to convert to another entity to prevent losing its modded behavior (Ex: Zombie Villager to Villager, Zombie to Drowned, etc.)
## Entities that can attack creepers
- Creeper
- Guardian/Elder Guardian
- Stray/Skeleton/Wither Skeleton
- Blaze
- Illusioner
- Evoker
- Pillager
- Ghast
- Phantom
## Change History
- [5.2.0](Changelog#520): Introduced gamerule.
- [5.2.1](Changelog#521): Tamed monsters will not follow/teleport to you if attacking an entity that attacked you.
- [5.2.2](Changelog#522): Tamed monsters will not follow/tp if in a different dimension and will not *specifically* tp to you if damaged recently.
- [5.2.3](Changelog#523): Iron Golems and Snow Golems will (mostly) not target tamed monsters and will be unable to damage them (unless the monster is attacking it also).
- [5.2.3](Changelog#523): A message will appear if any tamed monster dies.
- [5.2.5](Changelog#525): Tamed entities will no longer target tamed monsters.
- [5.2.5](Changelog#525): If you attack an entity (excludes naturally tamed entities + tamed monsters), your tamed monsters will also attack (instead of just being attacked).
- [5.2.5](Changelog#525): If a tamed monster is attacked, it will fight back (excludes yourself).
- [5.2.6](Changelog#526): If a tamed monster gets attacked, all of your other tamed monsters within a 16 block radius will also fight the entity that attacked.
- [5.2.6](Changelog#526): Tamed monsters will now only attack an entity that you attacked if it is not tamed at *all* (instead of checking if you're *not* the owner of the entity you hit).
- [5.3.1](Changelog#531): The death message for tamed monsters now includes custom item names.
- [5.4.0](Changelog#540): Creepers can now be tamed, but Slimes and Magma Cubes can no longer be tamed.
- [6.0.0](Changelog#600): Most entity checks for this gamerule will check if an entity actually exists instead of checking if a UUID string NBT tag is empty or not.
- [6.0.1](Changelog#601): Replaced a couple other empty string checks to entity checks.
- [8.1.3](Changelog#813):
1. When taming a monster, a modified version of that entity will be spawned and the original will be despawned. The modified entity will not attack players and iron golems, will not burn in the sun, and also will not be seen as an enemy (by iron golems and such).
2. Tamed monsters will no longer despawn.
3. Tamed monsters will have their `generic:movement_speed` and `generic:attack_damage` attributes modified on tame instead of giving the strength and swiftness potion effects. This also no longer excludes creepers.
4. The display name for tamed monsters will also include the health stat.
5. Tamed monsters can be fed to increase their health. Rotten flesh will increase health by 8.
- [8.1.4](Changelog#814): Tamed monsters will no longer (try to) attack themselves because they were previously attacking you.
- [8.1.5](Changelog#815):
1. Entities that are targeting you whilst your tamed monsters are attacking it will re-focus its attention on the monsters (based on whoever hits it first).
2. Tamed monsters will no longer attacked another tamed monster when it was previously untamed and attacking you.
3. Wardens can no longer be tamed.
4. Tamed monsters will no longer target you if you accidentally (or intentionally) attack it.
- [8.1.6](Changelog#816):
1. Tamed monsters will no longer players from sleeping.
2. Wardens can once again become tamed, and will only target entities with the UUID from its AttackEnt data tag.
- [8.1.7](Changelog#817): Tamed monsters will no longer target Creepers and Ghasts.
- [8.1.8](Changelog#818):
1. Soooo turns out the whole "modded entities can't burn in the sun" for tamed monsters only applies to zombies, so.. all undead tamed monsters will have the fire resistance effect applied for an infinite time when taming and reloading the world.
2. A handful of monsters will be able to attack creepers (all monsters that can use ranged attacks instead of melee).
3. Withers can no longer be tamed (hard to "control" and also makes the client laggy for some reason)
4. Hoglins/Zoglins can no longer be tamed (They don't attack when given a target)
- [8.2.0](Changelog#820): Changed Enderman taming item from Ender Pearl to Carved Pumpkin.
- [8.3.2](Changelog#832): Tamed monsters can no longer be converted to another entity.
- [8.4.5](Changelog#845): Improved checking if a tamed monster has an owner + getting the owner.
- [11.1.6](Changelog2#1116): The death message that sends if a Tamed Monster dies will now use stylized components instead of plain text.
- [11.1.8](Changelog2#1118): Improved the tamed monster death message (again) by directly using `getLocalizedDeathMessage` from the damage source on death.
</details>

# totalChaos
## Description
- If enabled, every entity (except for the player) gets [Universal Hatred](Universal-Hatred) for an infinite amount of time. Why? why not.
## Change History
- [5.6.0](Changelog#560): Introduced gamerule.
- [5.6.1](Changelog#561): Added warning text in the description for this gamerule.
- [5.6.4](Changelog#564): Removed warning text.

# wolfExplodeWhenCookie
# Description
- If enabled, allows wolves to explode after you feed them a cookie just for comedic purposes. [Video uploading demonstrating it just for funsies](https://www.youtube.com/watch?v=LKuh6gYWE0s)
# Change History
- [8.1.1](Changelog#811): Introduced gamerule.