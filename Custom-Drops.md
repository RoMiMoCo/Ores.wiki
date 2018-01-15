### Custom Drops

Custom drops can be defined for Gem ores.  These are items that the gem ore will drop when mined.

The definition for the custom drop is a JSON object in which the following values can be defined.
* Type - What type of item this is.  Current options are gem, dust or fuel
* Cut - defines what the drop will look like.  The different cuts are displayed [here](https://github.com/RoMiMoCo/Ores/wiki/Cuts).
* BurnTime - How long the item will burn in a furnace (vanilla coal burns for 800)

Armor and tools will only be created if the items type is "gem"
The custom drop will be ore-dicted as "type""Name", so a drop of type fuel name epicAwesomeCoal will be ore-dicted as fuelEpicAwesomeCoal