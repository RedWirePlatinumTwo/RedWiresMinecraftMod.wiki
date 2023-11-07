# Effect icon
![cranking 90s upscaled](https://user-images.githubusercontent.com/85127483/201584806-95033782-7ce1-4fdf-bda7-bdcf689a1ebc.png)
# Obtaining
- This effect can be obtained with an [Auto Bridger](_Auto-Bridger) and a [Seizure](_Seizure) Potion

![cranking 90s recipe](https://user-images.githubusercontent.com/85127483/228096713-08ea19ab-5faf-4251-a612-8d6000c5543f.png)
# Description
- Places down an Oak Plank below an entity, increases their y position by 1, and randomly increases or decreases their x and z values by 1 for each tick.
# Change History
- [2.12.0](Changelog#2120): Introduced effect.
- [2.12.2](Changelog#2122): Slightly changed the effect icon and slightly increased potion durations.
- [2.12.2](Changelog#2122): When the effect expires, an oak plank will be placed below you.
- [2.16.3](Changelog#2163): Oak planks that get placed while the effect is active (NOT when the effect ends) will destroy themselves after a second.
- [3.2.10](Changelog#3210): Increased max height from 255 -> 319.
- [3.2.10](Changelog#3210): Increased potion durations.
- [3.13.7](Changelog#3137): Replaced the vine boom sound with a build spam sound.
- [4.2.0](Changelog#420): Reverted 2.16.3 due to the game sometime crashing.
- [4.2.0](Changelog#420): Reduced potion durations by 5s.
- [4.5.0](Changelog#450): Changed brewing recipe to Auto-Bridger and Seizure potion.
- [5.4.0](Changelog#540): Fixed bug where this effect removes [Debuff Immunity](Debuff-Immunity) instead of itself when an entity reaches the maximum block height.