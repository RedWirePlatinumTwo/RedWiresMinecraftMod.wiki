# Block image
![uncrafting table image](https://github.com/user-attachments/assets/36ebfa61-14fb-4ca7-9521-f6bf9446caa3)
# GUI Image
<img width="349" height="371" alt="uncrafting gui" src="https://github.com/user-attachments/assets/92fec5fa-7cdf-4bd3-a6f5-f68bcde9047e" />
# Obtaining
- This block can be obtained by crafting 4 Warped Hyphaes and 1 [Mod Item](Mod-Item) together in a Crafting Table.

![uncrafting table recipe](https://github.com/user-attachments/assets/c4f36bcd-8fa3-4474-9963-aa2dfbc824ca)
# Mechanic
- Uses the same mechanics as a regular Crafting Table, except you put the item to uncraft in the 1x1 slot, and the output items will appear in the 3x3 slots. Damaged items (for the sake of not re-creating the same item infinitely) will not be able to be un-crafted unless cheats are on.
# Stats
- Max Stack Size: 64
- Hardness: 2.5
- Blast Resistance: 2.5
# Change History
- [8.1.0](Changelog#810): Introduced block.
- [8.1.1](Changelog#811): Fixed shaped recipes so they appear as they should in a regular crafting table. Additionally, a crafting recipe for this block has been added.
- [8.1.2](Changelog#812): The Uncrafting Table is no longer a block entity.
- [9.0.1](Changelog#901): Uncrafting Table broke thanks to code changes post 9.0.0, but has been fixed.
- [9.0.2](Changelog#902): The Uncrafting Table will no longer be able to un-craft items with damage dealt to it unless cheats are enabled.
- [10.0.2](Changelog2#1002): The Uncrafting Table is now automatic, no longer needing the "Uncraft" button to uncraft items.
- [10.0.3](Changelog2#1003): Fixed output items blinking out of existence for a single tick occasionally.
- [10.0.4](Changelog2#1004): The Uncrafting Table now allows selecting multiple recipes if an item has more than one way to craft it. Crafting recipe has also been changed. Reverted 9.0.2 due to the fact it now needs the [Mod Item](Mod-Item).
- [11.0.0](Changelog2#1100): Added GUI option to filter for recipes containing tagged items as ingredients
- [13.0.0](Changelog3#1300): Fixed issues with the Uncrafting Table unintentionally introduced due to internal code changes
- [13.0.1](Changelog2#1301): Fixed a minor issue where UncraftTypeIterator could exceed UncraftTypeMax when shifting to/from different recipe types in the Uncrafting Table