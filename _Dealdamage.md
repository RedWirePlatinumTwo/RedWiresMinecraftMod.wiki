# Required Parameters
- `[entity]` - The entities to be effected by this command.
- `[dmg]` - The damage to be dealt to the entities.
# Parameters
- `[ignorearmor]` - Whether or not the damage taken should ignore armor points or not. True by default.
# Description
- Deals `[dmg]` to `[entity]`.
- Requires cheats: yes
# Change History
- [3.10.0](Changelog#3100): Introduced command.
- [3.15.0](Changelog#3150): Added the `[ignorearmor]` parameter.
- [4.5.0](Changelog#450): `[ignorearmor]` is now optional instead of required, being true by default.
- [4.8.3](Changelog#483): Armor reduction is now accurate and not manually calculated. Additionally, `[ignorearmor]` is now false by default.