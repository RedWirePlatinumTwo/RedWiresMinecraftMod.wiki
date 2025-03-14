# Effect icon
![flying icon upscaled](https://user-images.githubusercontent.com/85127483/201563741-b2e0467f-810a-4d2f-be37-930887d05d89.png)
# Obtaining
- This effect can be obtained with a [Shulker Box](https://minecraft.wiki/w/Shulker_Box) and an Awkward Potion

![flying recipe](https://user-images.githubusercontent.com/85127483/201564193-f72582b1-cd5d-4ff2-aff8-3fe7e2ed8898.png)
# Description
- Lets you fly, but in survival mode! Makes you stop flying once the effect expires (if not in creative mode).
- Nullifies fall damage every tick.
- Entities with this effect can fly towards an entity that they are targeting. Fly speed is affected by [Swiftness](https://minecraft.wiki/w/Swiftness) and [Slowness](https://minecraft.wiki/w/Slowness). Entities can also noclip through blocks just to reach their target because funny.
# Change History
- [1.13.0](Changelog#1130): Changed registry name from `flying_effect` to `flying`.
- [1.13.0](Changelog#1130): Changed potion recipe from Any Potion + [Shulker Box](https://minecraft.wiki/w/Shulker_Box) to Awkward Potion + [Shulker Box](https://minecraft.wiki/w/Shulker_Box).
- [2.15.2](Changelog#2152): Having the [Time Reversing](Time-Reversing) effect and this effect applied simultaneously previously made it impossible to stop flying. The "automatically flying when mid-air" thing was disabled as a work-around.
- [2.15.3](Changelog#2153): Fixed issue again with [Time Reversing](Time-Reversing) and this effect being applied, re-enabling the "automatically flying when mid-air" feature.
- [3.0.0](Changelog#300): Nullified fall damage for all entities instead of just the player when applied.
- [3.5.0](Changelog#350): This effect will *only* not attempt to make you fly mid-air if you have the [Time Reversing](Time-Reversing) or [Infinite Time](Infinite-Time) effect applied.
- [4.5.0](Changelog#450): Fixed bug where having this effect applied and leaving+rejoining a world will make players unable to fly.
- [4.6.0](Changelog#460): Entities with this effect can now fly towards an entity that they are targeting. Fly speed is affected by [Swiftness](https://minecraft.wiki/w/Swiftness) and [Slowness](https://minecraft.wiki/w/Slowness).
- [4.7.0](Changelog#470): Slightly improved entity flying.
- [8.3.0](Changelog#830): Reverted change in [1.13.0](Changelog#1130) due to the fact it causes a crash when trying to save the game after giving yourself the effect with [custompotion](custompotion).
- [8.4.0](Changelog#840):
1. Fixed the Flying effect not allowing you to fly when swapping to/from Creative mode.
2. Flying entities targeting another entity will now be able to noclip through walls to get to their target instead of being stuck behind walls.
- [9.0.0](Changelog#900): Changed `redwiresmod:flying_effect` back to `redwiresmod:flying`.