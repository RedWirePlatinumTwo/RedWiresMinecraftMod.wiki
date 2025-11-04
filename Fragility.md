# Effect icon
![fragility upscaled](https://user-images.githubusercontent.com/85127483/201568889-fb97c1f2-18cd-4f2b-abd6-d58618b005a0.png)
# Obtaining
- This effect can be obtained with a [Resistance](https://minecraft.wiki/w/Resistance) potion and a [Fermented Spider Eye](https://minecraft.wiki/w/Fermented_Spider_Eye)

![fragility recipe](https://user-images.githubusercontent.com/85127483/201569113-0d898dd4-b391-4f04-aea3-4938de7159e5.png)
# Description
- Effected entities deal 25% more damage for each effect level. The default is 125%.
# Change History
- [2.5.0](Changelog#250): Introduced effect.
- [2.7.4](Changelog#274): Improved effect to have certain enchantments such as [Fire Aspect](https://minecraft.wiki/w/Fire_Aspect) still apply when entities die.
- [2.11.0](Changelog#2110): Changed effect icon.
- [3.4.0](Changelog#340): If a [Blaze](https://minecraft.wiki/w/Blaze) is hit with a [Freeze Bow](Freeze-Bow), this effect will also be applied.
- [3.9.6](Changelog#396): Attempted to fix issue where extra damage taken would bypass armor.
- [3.9.9](Changelog#399): Decreased Fragility damage bonuses per level from 100% -> 50%.
- [3.9.12](Changelog#3912): Added a death message if someone dies while having this effect. 
- [3.13.9](Changelog#3139): *Actually* fixed issue where extra damage would bypass armor.
- [4.3.1](Changelog#431): Added a death message if someone dies from another entity while having this effect applied.
- [4.8.3](Changelog#483): Armor reduction is now accurate and not manually calculated.
- [5.4.3](Changelog#543): Bonus damage from this effect will now use the same damage source instead of defaulting to `mob_attack`.
- [6.0.0](Changelog#600): Re-worked this effect to simply change the number of damage dealt instead of damaging it in the same tick but with a higher amount.
- [11.0.0](Changelog2#1100): Decreased bonus damage per-level from 50% -> 25%