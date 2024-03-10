# Recipe Unlocker Boot Script
This function is linked to the "minecraft:load" function tag.  
Its main use is to create the scoreboard objectives for unlocking recipes.

```
# This script will run when the world is loaded or reloaded.
# | Sets up recipe triggers for when a ITEM IS BROKEN | minecraft.broken:namespace.registry
# | Sets up recipe triggers for when CUSTOM TRIGGER HAPPENS | minecraft.custom:namespace.registry
# | Sets up recipe triggers for when a ITEM IS CRAFTED | minecraft.crafted:namespace.registry
scoreboard objectives add cctvcraftRecipe02 minecraft.crafted:cctvcraft.aluminum_ingot
scoreboard objectives add cctvcraftRecipe03 minecraft.crafted:cctvcraft.aluminum_plate
scoreboard objectives add cctvcraftRecipe04 minecraft.crafted:cctvcraft.hand_saw
scoreboard objectives add cctvcraftRecipe05 minecraft.crafted:cctvcraft.wooden_board
scoreboard objectives add cctvcraftRecipe06 minecraft.crafted:cctvcraft.aluminum_wire
scoreboard objectives add cctvcraftRecipe07 minecraft.crafted:cctvcraft.aluminum_nugget
scoreboard objectives add cctvcraftRecipe08 minecraft.crafted:cctvcraft.copper_wire
# | Sets up recipe triggers for when a ITEM IS DROPPED | minecraft.dropped:namespace.registry
# | Sets up recipe triggers for when a ENTITY IS KILLED | minecraft.killed:namespace.registry
# | Sets up recipe triggers for when a ENTITY IS KILLED BY | minecraft.killed_by:namespace.registry
# | Sets up recipe triggers for when a BLOCK IS MINED | minecraft.mined:namespace.registry
scoreboard objectives add cctvcraftRecipe01 minecraft.mined:cctvcraft.aluminum_ore
# | Sets up recipe triggers for when a ITEM IS PICKED UP | minecraft.picked_up:namespace.registry
# | Sets up recipe triggers for when a ITEM IS USED | minecraft.used:namespace.registry
```

# Recipe Unlocker Reward Script
This function is linked to the "minecraft:tick" function tag.  
The main use is to test if the player has met the criteria to unlock a recipe in CCTV Craft.

```
# This script will run every tick using the "minecraft:tick" tag.
# | Unlocks when the player mines "cctvcraft:aluminum_ore"
execute as @a if score @s cctvcraftRecipe01 matches 1.. run recipe give @s cctvcraft:aluminum_ingot_blasting
execute as @a if score @s cctvcraftRecipe01 matches 1.. run recipe give @s cctvcraft:aluminum_ingot_smelting
# | Unlocked when the player crafts "cctvcraft:aluminum_ingot"
execute as @a if score @s cctvcraftRecipe02 matches 1.. run recipe give @s cctvcraft:aluminum_nugget_blasting
execute as @a if score @s cctvcraftRecipe02 matches 1.. run recipe give @s cctvcraft:aluminum_nugget_smelting
execute as @a if score @s cctvcraftRecipe02 matches 1.. run recipe give @s cctvcraft:aluminum_nugget_crafting
execute as @a if score @s cctvcraftRecipe02 matches 1.. run recipe give @s cctvcraft:aluminum_plate_crafting
execute as @a if score @s cctvcraftRecipe02 matches 1.. run recipe give @s cctvcraft:copper_plate_crafting
# | Unlocked when the player crafts "cctvcraft:aluminum_plate"
execute as @a if score @s cctvcraftRecipe03 matches 1.. run recipe give @s cctvcraft:display_crafting
execute as @a if score @s cctvcraftRecipe03 matches 1.. run recipe give @s cctvcraft:hand_saw_crafting
execute as @a if score @s cctvcraftRecipe03 matches 1.. run recipe give @s cctvcraft:lens_crafting
# | Unlocked when the player crafts "cctvcraft:hand_saw"
execute as @a if score @s cctvcraftRecipe04 matches 1.. run recipe give @s cctvcraft:wooden_board_crafting
# | Unlocked when the player crafts "cctvcraft:wooden_board"
execute as @a if score @s cctvcraftRecipe05 matches 1.. run recipe give @s cctvcraft:aluminum_wire_crafting
execute as @a if score @s cctvcraftRecipe05 matches 1.. run recipe give @s cctvcraft:copper_wire_crafting
# | Unlocked when the player crafts "cctvcraft:aluminum_wire"
execute as @a if score @s cctvcraftRecipe06 matches 1.. run recipe give @s cctvcraft:chain_fence_crafting
execute as @a if score @s cctvcraftRecipe06 matches 1.. run recipe give @s cctvcraft:barbed_wire_crafting
# | Unlocked when the player crafts "cctvcraft:aluminum_nugget"
execute as @a if score @s cctvcraftRecipe07 matches 1.. run recipe give @s cctvcraft:aluminum_ingot_crafting
# | Unlocked when the player crafts "cctvcraft:copper_wire"
execute as @a if score @s cctvcraftRecipe08 matches 1.. run recipe give @s cctvcraft:electric_chain_fence_crafting
execute as @a if score @s cctvcraftRecipe08 matches 1.. run recipe give @s cctvcraft:name_usb_crafting
# | Unlocked when the player crafts "cctvcraft:display"
# | Unlocked when the player crafts "cctvcraft:lens"
```

# Main Tick Script
This function is linked to the "minecraft:tick" function tag.  
The main use is to run a script that would have required to be used on "player tick update" or "world tick update" triggers.  
This will hopefully decrease the demand on TPS for the mod.

# Related Pages
- [Scoreboards](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Scoreboards)

# Changes
- 4.8.0
  - Added Recipe Unlocker Boot Script
  - Added Recipe Unlocker Reward Script
  - Added Main Tick Script