# Block image
![2022-11-13_12 46 07](https://user-images.githubusercontent.com/85127483/201552520-9dc98b4a-d2b2-4fed-b323-28c5e060c965.png)
# Obtaining
- This block is unobtainable, but can be placed with the [Portal Gun](_Portal-Gun).
# Mechanic
- If a player steps on this and there is an [Orange Portal Block](_Orange-Portal-Block) placed down, the player will get teleported to it. The player will also get "launched" on teleportation based on fall speed, granting temporary immunity to fall damage until landing.
# Stats
- Max Stack Size: 64
- Hardness: -1
- Blast Resistance: 3,600,000
- Portal Cooldown: 0.5s for players, 2s for other entities
# Change History
- [3.11.0](Changelog#3110): Introduced block.
- [3.11.1](Changelog#3111): Fixed bug where placing down this block where the same block previously had been makes it destroy itself.
- [3.11.2](Changelog#3112): Improved block cooldown after being teleported.
- [3.11.2](Changelog#3112): Players can now get launched from this block on teleportation.
- [3.12.0](Changelog#3120): Players can only teleport in portals they placed down.
- [3.12.1](Changelog#3121): Fixed inconsistency with player launching on teleportation, *but* launching only works if the player isn't in creative mode.
- [3.13.4](Changelog#3134): Improved block launch velocity.
- [3.19.0](Changelog#3190): The block now uses a flat block model instead of a pressure plate model. 
- [4.2.5](Changelog#425): Fixed issue where players would be granted temporarily fall damage immunity if they hardly got launched or didn't get launched at all.
- [4.5.9](Changelog#459): Removed portal launching.
- [4.5.10](Changelog#4510): Revived portal launching AND you can get launched from portals in creative mode and/or with effects that disable fall damage.
- [4.7.0](Changeglog#470): Re-worked portal teleportation, allowing all entities to be effected by this block. This undoes v3.12.0.
- [4.7.0](Changeglog#470): Removed portal launching *again* because the launching isn't 100% consistent and that bugs me.
- [4.8.4](Changelog#484): Revived portal launching again, now (HOPEFULLY) being consistent with launching.
- [4.8.4](Changelog#484): Players will have a 0.5s cooldown for portals, but other entities will have a 2s cooldown.
- [4.8.5](Changelog#485): Only living entities will be teleported through portals.
- [4.8.8](Changelog#488): Portals can no longer be stacked on other portals with the [Portal Gun](_Portal-Gun).
- [4.8.8](Changelog#488): Moved both portal blocks to the Redstone category (instead of no category).
- [4.8.8](Changelog#488): Portals can no longer be directly broken, but can be indirectly broken (ex: breaking the block under a portal, or from explosions that break the block under).