# Parameters
- `[effect]` - The effect(s) to be force-applied. Can be multiple if separated by a comma (ex: `speed,strength`).
# Optional Parameters
- `[seconds/infinite]` - Defines the time to give the effect. Default is 30s, max 2,147,483,646.
- `[amplifier]` - The amplifier to give to the effect, max 2,147,483,646.
- `[hideParticles]` - Defines if the potion should hide the potion particles.
# Description
- Basically the exact same as `effect give`, except you can also apply effects to entities that are normally immune, such as the Wither or Ender Dragon. Additionally, multiple effects can be applied without writing the command multiple times + the amplifier number cap is *much* higher.
- Requires cheats: yes.
# Change History
- [5.5.0](Changelog#550): Introduced command.
- [5.5.2](Changelog#552): Improved command, allowing effects from other (forge) mods to be force-applied.
- [5.5.3](Changelog#553): Namespaces are no longer required when writing effects.
- [5.5.3](Changelog#553): Multiple effects can now be force-applied.
- [11.1.10](Changelog2#11110): Both custompotion and forceeffect have a slightly improved result message + a failure message if the string effect list is invalid.