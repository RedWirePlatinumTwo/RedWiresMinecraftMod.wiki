# Effect icon
![target icon upscaled](https://user-images.githubusercontent.com/85127483/233555425-59563cc1-3df0-4a88-97db-abc434a3bf10.png)
# Obtaining
- This effect can be obtained with an [Angry Emoji](Brewing-Items#Angry-Emoji) and an Awkward potion.

![hatred recipe](https://github.com/RedWirePlatinumTwo/RedWiresMinecraftMod/assets/85127483/17fbd88a-75a5-46a2-a16e-250d123d0a93)
# Description
- When an entity is effected, all neutral and hostile entities will immediately start targeting it.
# Change History
- [4.7.0](Changelog#470): Introduced effect.
- [4.8.3](Changelog#483): Entities will stop attacking if they're targeting an already-dead entity due to this effect.
- [4.8.3](Changelog#483): This effect will immediately be removed if applied to a player in creative mode.
- [5.0.0](Changelog#500): Added a recipe for this effect.
- [5.6.2](Changelog#562): Slightly improved effect.
- [5.6.3](Changelog#563): If multiple entities have this effect applied, other entities will now target the nearest entity with this effect.
- [11.1.5](Changelog2#1115): Revised functionality in an undocumented change in v11. Entities are now pinged to target on first effect application and every 200th world tick.
- [11.1.6](Changelog2#1118): Improved performance for Universal Hatred and Insanity Mode (Universal Hatred, instead of looping all entities on effect application, then looping through all entities again to target, will instead use a global boolean flag alongside the world tick checker. The same has also been added to Insanity Mode which "pings" all hostile mobs immediately on player join)