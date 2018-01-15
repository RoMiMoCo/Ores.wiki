### Gem Ores

Gem Ores are a more advanced type of ore.  A Gem Ore doesn't drop itself on mining, rather it drops an item.  Vanilla examples of this are things like coal, redstone, lapis, and coal.

The following values can be defined for gem ores:
* Name  - What the ores name will be.  The ore will also be ore-dicted as oreName.
* Color - The hexadecimal value of the color of the ore.  This color will be applied to the ore and associated items.
* Hardness - A decimal number that defines: 
  * How long the ore takes to mine (vanilla diamond is hardness 4.5)
  * How much durability tools created from this ore have 
  * How much damage weapons created from this ore do 
  * The amount of damage reduction armor provides 
  * The amount of durability armor has
  * All of these values are balanced around iron.  An ore with the same hardness as iron will have similar stats for it's items.
* Drops - What the ore drops when mined.
  * Drops can either be a string such as "minecraft:diamond" or
  * A JSON Object defining a custom item that the ore will drop
* Harvestlevel - What level of pickaxe is needed to mine this ore.  1=wood, 2=stone, 3=iron, 4=diamond.  A tool created from this ore will be able to mine blocks of Harvestlevel+1.
* Generation - A JSON object defining how this ore should spawn (currently overworld only)
  * MinY - the minimum Y level for the ore.
  * MaxY - the maximum Y level for the ore.
  * SpawnChance - How many times per chunk the ore will attempt to spawn.
  * VeinSize - How many blocks will be spawned in a single vein.
  * Rarities - A JSON Object containing a key-value pair for one, many, or all variants.
    * Key: "Poor", "Low", "Moderate","High","Rich"
    * Value: An integer value indicating what percentage of all ores of that type the current variant will be.
  * Biomes - A JSON Array of biome names that the ore will spawn in.  This is the registry name of the biome without the prefix.