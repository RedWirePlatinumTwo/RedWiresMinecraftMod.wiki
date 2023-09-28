# Parameters
- `[entity]` - The entities to be affected by this command.
- `[nbtname]` - The NBT name within ForgeData.
- `[boolval]` `[numval]` `[stringval]` - the type of value you want to change.
# Description
- Changes the ForgeData `[nbtname]` within `[entity]` to `[boolval]`, `[numval]` or `[stringval]`.
- Requires cheats: yes
# Change History
- [4.3.0](Changelog#430): Introduced command.
- [4.5.0](Changelog#450): If changing a forgedata string value to something with multiple words, it will now have to be in quotes. Example: `/setforgedata @s StringValue "testing testing 123"`
- [5.2.3](Changelog#523): `[numval]` is now automatically rounded.