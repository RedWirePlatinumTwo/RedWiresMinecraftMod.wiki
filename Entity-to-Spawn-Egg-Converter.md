# Item texture
![entity spawn egg converter upscaled](https://user-images.githubusercontent.com/85127483/201546501-fb454472-533f-42b1-ba68-ca5cb56bfb73.png)
# Obtaining
- This item is only obtainable through creative mode or with commands.
# Mechanic
- Converts entities into their corresponding spawn eggs. If attempting to convert the [Grenade entity](Grenade-Entity) into a spawn egg, you'll simply get a [Grenade item](Grenade) instead.
- Does not convert the [Ender Dragon](https://minecraft.wiki/w/Ender_Dragon) into a spawn egg because she's simply built different. (I actually don't know why but it just won't work)
# Stats
- Max Stack Size: 1
# Fun fact
- The item id is shortened to `entity_egg_converter` because typing out the full name would be a pain.
# Change History
- [2.13.0](Changelog#2130): Introduced item.
- [3.3.0](Changelog#330): Added item to the [Market Block](Market-Block) for 2,147,483,647 points.
- [3.8.4](Changelog#384): The item will only attempt to convert living entities into spawn eggs.
- [3.9.6](Changelog#396): Increased item price from 2,147,483,647 -> 9,223,372,036,854,775,807 points.
- [4.2.0](Changelog#420): Removed item from the [Market Block](Market-Block).
- [4.2.7](Changelog#427): Improved the spawn egg conversion method.
- [4.2.8](Changelog#428): This item no longer affects players.
- [4.4.0](Changelog#440): Using this item on a [grenade entity](Grenade-entity) will give a [grenade](grenade) instead of a spawn egg.
- [6.0.2](Changelog#602): The Entity To Spawn Egg Converter can once again be used for the illusioner spawn egg from my mod because I stupidly thought removing that part in 6.0.1 was a good idea.
- [11.1.4](Changelog2#1114): The Entity to Spawn Egg Converter now directly uses `SpawnEggItem.byId` as opposed to running a command that attempts to give an item under the `minecraft` or `redwiresmod` namespace.