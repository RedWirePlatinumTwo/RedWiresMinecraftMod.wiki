# Description
- If disabled, slimes will insantly be teleported into the void (despawning on spawn will just have the slime model exist in the world, but the entity won't exactly.. be there).
- If disabled via a command, all slimes straight up die.
# Change History
- [2.3.0](Changelog#230): Introduced gamerule.
- [2.4.6](Changelog#246): Changing this gamerule to false will instantly kill all slimes.
- [3.8.2](Changelog#382): Decreased Y axis teleportation for slimes from -128 -> -2,000
- [4.2.0](Changelog#420): This gamerule no longer affects Magma Cubes.
- [4.8.0](Changelog#480): The "entity spawns" event will be canceled if a slime spawns and this gamerule is enabled instead of teleporting a slime to Y -2,000.