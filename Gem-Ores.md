### Gem Ores

Gem Ores are a more advanced type of ore.  A Gem Ore doesn't drop itself on mining, rather it drops an item.  Vanilla examples of this are things like coal, redstone, lapis, and coal.

In addition to the values that can be defined for metal ores, gem ores can also define:
* Drops - What the ore drops when mined.
  * Drops can either be a string such as "minecraft:diamond" or
  * A JSON Object defining a custom item that the ore will drop.  See [here](https://github.com/RoMiMoCo/Ores/wiki/Custom-Drops) for examples.


Variant gem ores are affected by fortune differently.
* poor - Not affected by fortune, drops 0-1
* low - Not affected by fortune, drops 0-2
* moderate - affected by fortune, drops 0-2 (before fortune bonus) 
* high - affected by fortune, drops 0-3 (before fortune bonus)
* rich - affected by fortune, drops 0-4 (before fortune bonus)

If using a string to define a drop from vanilla or another mod, the syntax "modid:item/meta" can be used to specify what metadata the drop should have.  For example, Lapis would be "minecraft:dye/4"