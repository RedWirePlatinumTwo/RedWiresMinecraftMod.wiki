# Entity image
![grenade entity image](https://user-images.githubusercontent.com/85127483/203431505-497f666e-5b70-4dcc-a073-50345a75953d.png)
# Description
- Spawns if a [Grenade](_Grenade) touches the ground, either from throwing the item or launching it with a [Grenade Launcher](_Grenade-Launcher)
# Stats
- Health: 1
- Damage Immunity: everything (besides commands)
# Change History
- [4.2.11](Changelog#4211): Introduced entity.
- [4.2.13](Changelog#4213): Removed hurt/death sounds from the entity.
- [4.3.0](Changelog#430): The entity will no longer float, no longer despawns after 4 seconds, and explodes on death.
- [4.3.0](Changelog#430): Decreased max health from 99 -> 1.
- [4.5.1](Changelog#451): Increased max health from 1 -> 5.
- [4.5.1](Changelog#451): This entity is no longer immune to fire, lightning, player attacks, arrows, falling anvils, explosions, and [Tridents](https://minecraft.fandom.com/wiki/Trident).
- [5.4.0](Changelog#540): The grenade entity now uses an "ExplodeTime" number variable in ForgeData for the explosion countdown.