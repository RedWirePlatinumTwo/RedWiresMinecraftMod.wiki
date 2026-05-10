# Parameters
- `[lvl]` - The number to change the enchantment level(s) to.
# Optional Parameters
- `[enchantid]` - The specific enchantment to modify. If not specified, will change all enchantment levels instead.
# Description
- Modifies the enchantment level(s) of the item in your-mainhand to `[lvl]`.
- Requires cheats: yes.
# Change History
- [5.4.0](Changelog#540): Introduced command.
- [5.4.9](Changelog#549): Slightly changed `[enchantmentid]` so that the string id no longer needs to be quoted.
- [6.0.0](Changelog#600): The namespace for an enchantment id is no longer required. For example, `minecraft:sharpness` can be written as just `sharpness`.
- [11.1.7](Changelog2#1117): Performance-wise, /setenchantmentlevel with a specific enchantment ID will no longer loop through the entire enchantment registry for each applied enchantment on the item in main-hand as that was pretty redundant.