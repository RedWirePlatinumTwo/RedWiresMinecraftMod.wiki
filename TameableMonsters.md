# Description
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
# Entities that can attack creepers
- Creeper
- Guardian/Elder Guardian
- Stray/Skeleton/Wither Skeleton
- Blaze
- Illusioner
- Evoker
- Pillager
- Ghast
- Phantom
# Change History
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