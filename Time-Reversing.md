# Effect icon
![hourglass upscaled](https://user-images.githubusercontent.com/85127483/201574765-b36b638a-329a-4292-88b9-9652f4c04573.png)
# Obtaining
- This effect can be obtained with an [Hourglass](Brewing-Items#Hourglass) and an Awkward Potion

![time reversing recipe](https://user-images.githubusercontent.com/85127483/201574813-c5af9aed-f53e-45af-99b2-325f63b26935.png)
# Description
- Increases the time of all applied effects by `2 + effect amplifier`.
# Changelog
- [2.15.0](Changelog#2150): Introduced effect.
- [2.15.1](Changelog#2151): The effect no longer increases its own time.
- [2.16.0](Changelog#2160): This effect can now be brewed with an [Hourglass](Brewing-Items#Hourglass)
- [2.16.3](Changelog#2163): Changed effect icon to the [Hourglass icon](Brewing-Items#Hourglass).
- [3.3.3](Changelog#333): This effect now also reverses the time of [Item Duping](Item-Duping), [Agony](Agony) and [Uno Reverse](Uno-Reverse).
- [3.4.0](Changelog#340): This effect increases the [Frozen](Frozen) effect time.
- [4.2.0](Changelog#420): This effect no longer reverses the time of [Death Countdown](Death-Countdown).
- [4.3.2](Changelog#432): Reverted 2.15.1 and 4.2.0.
- [4.8.1](Changelog#481): This effect now reverses [Horny](Horny), [Universal Hatred](Universal-Hatred), and [Invincibility](Invincibility).
- [5.4.0](Changelog#540): Improved the effect.
- [11.1.0](Changelog2#1110): Fixed potion effect duration-setting (v11.0.0 code overlook) + can no longer reverse itself (again).
- [11.1.1](Changelog2#1111): Fixed Time Reversing and Time Advancing affecting itself when it shouldn't (I was comparing `Holder<MobEffect>` instead of the `MobEffect`s themselves. woops).