# Description
- Makes Minecraft harder but in a different way than [insanityMode](insanityMode).
- This is purely an idea suggested by someone I knew, here's what this mode does:
***
* Gives you [Death Countdown](Death-Countdown) for 20 minutes. Chests are scattered around the map that have the [Death Pushback](Death-Pushback) potion that instantly increases the countdown by 3 minutes.
* Begin with 10 health points instead of 20. Increasing your max health is by equipping armor and gaining armor values over 10.
* [Creepers](https://minecraft.fandom.com/wiki/Creeper) have an explosion force of 64 instead of 3.
* Raw meat has a 90% chance to give you poison III for 50 seconds.
* Cooked meat has a 5% chance to give you poison I for 20 seconds.
* Being lit on fire gives you the [Fragility](Fragility) effect for 60 seconds.
* [Raid captains](https://minecraft.fandom.com/wiki/Raid_Captain) wield [Chainsaws](Chainsaw).
* The [market block](Market) cannot be used.
* Taking drowning damage (or any damage while drowning) pushes you into the water, similar to early Minecraft versions.
* [Spiders](https://minecraft.fandom.com/wiki/Spider) can latch onto you, dealing constant damage like fire. However, it makes spiders able to be insta-killed.
* [Wardens](https://minecraft.fandom.com/wiki/Warden) deal no damage but have knockback 1000.
* The [Ender Dragon](https://minecraft.fandom.com/wiki/Ender_Dragon) has a 10% to knock you off the map on attack.
* All hostile monsters will constantly pursue the closest player regardless of distance.
* [Zombies](https://minecraft.fandom.com/wiki/Zombie) will have a 20% chance to not take damage. The shield block sfx will play when it blocks damage.
* Oh... and don't try drinking milk to get rid of the death countdown effect. That's only going to kill you faster.
# Change History
- [2.17.0](Changelog#2170): Introduced gamerule.
- [2.17.1](Changelog#2171): Having this gamerule enabled will change universalAnger to true and forgiveDeadPlayers to false
- [2.17.8](Changelog#2178): Made drowning slightly less brutal.
- [2.17.12](Changelog#21712): Players can no longer use the [Market Block](Market-Block) when this gamerule is enabled.
- [3.5.0](Changelog#350): Spiders can now latch onto players.
- [3.9.12](Changelog#3912): Added a death message when dying from a Spider latching onto a player.
- [3.9.13](Changelog#3913): Fixed bug where getting killed by a latched spider would cause the game to crash.
- [3.10.0](Changelog#3100): Spiders no longer re-latch onto players when they respawn.
- [3.13.1](Changelog#3131): The [Ender Dragon](https://minecraft.fandom.com/wiki/Ender_Dragon) will no longer have a 10% chance to knock you off the map due to indirect attacks (dragons breath mainly) being able to fling you.
- [4.0.0](Changelog#400): [Wardens](https://minecraft.fandom.com/wiki/Warden) will now have 0 attack damage but 1000 attack knockback.
- [4.5.0](Changelog#450): This gamerule will no longer change other gamerules on world load.
- [4.5.0](Changelog#450): The [Ender Dragon](https://minecraft.fandom.com/wiki/Ender_Dragon) once again has a 10% chance to knock you off the map on attack.
- [4.5.3](Changelog#453): All hostile monsters will now constantly pursue the closest player regardless of distance.
- [4.5.3](Changelog#453): [Zombies](https://minecraft.fandom.com/wiki/Zombie) will have a 20% chance to not take damage.
- [4.5.4](Changelog#454): Fixed game crashing when loading a world with this gamerule on.
- [4.8.0](Changelog#480): Changed zombie damage-blocking method. The shield block sfx will also play if a zombie blocks damage.
- [4.8.0](Changelog#480): Changing this gamerule to false via command sets your health to max.