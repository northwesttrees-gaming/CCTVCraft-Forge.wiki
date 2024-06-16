> [!NOTE]
> This page is currently updated to CCTVCraft 4.8.0 and above.

# GUI Texture
| ![Lens](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/blob/main/Wiki/Images/wiki_lense.png) |
| --- |

# General
The Lens is mainly a crafting resource for CCTVCraft.
### Obtaining
The Lens can be obtained by crafting only.
### Usage
In CCTVCraft the item is used to make Camera Blocks which can be viewed by the player using a Monitor Block.

# Recipes
## Crafting Recipe
| Crafting table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 | A | B | A |
| Row 2 | A |   | A |
| Row 3 | A | B | A |

| ID | Name | Tag |
| --- | --- | --- |
| A | Aluminum Plate | forge:plates/aluminum |
| B | Glass | forge:glass/colorless |

### Recipe Information
- **Recipe namespace:** cctvcraft
- **Recipe registry name:** lens_crafting
- **Recipe group name:** lens
- **Recipe book category:** MISC
- **Is shapeless:** false

### Recipe Unlocks
The recipe will unlock when the player has done the following:
1. Craft CCTVCraft Aluminum Plate
2. Craft Minecraft Glass

# Minecraft Tags
This item can be found in the following Minecraft tags.
| Type | Tag | Use |
| --- | --- | --- |
| Item | cctvcraft:resources/lens | Used in cctvcraft recipes. |

# Scoreboard
As of 4.8.0, this item recipe is unlocked using scoreboards and objectives.  
Before 4.8.0 recipes were unlocked using procedures.
> [!IMPORTANT]
> This still needs to be implemented.  

### Used Objectives
These objectives are used in the unlocking of the item's recipe.
| Name | Type | Score | Source | For |
| --- | --- | --- | --- | --- |
| cctvcraftRecipe03 | Crafting | 1 or higher | cctvcraft:aluminum_plate | cctvcraft:lens |
| cctvcraftRecipe06 | Crafting | 1 or higher | minecraft:glass | cctvcraft:lens |

### Objectives
These objectives are used to unlock other item's recipes.
| Name | Type | Score | Source | For |
| --- | --- | --- | --- | --- |
| cctvcraftRecipe10 | Crafting | 1 or higher | cctvcraft:lens | cctvcraft:camera_block |
| cctvcraftRecipe10 | Crafting | 1 or higher | cctvcraft:lens | cctvcraft:ceiling_camera |
| cctvcraftRecipe10 | Crafting | 1 or higher | cctvcraft:lens | cctvcraft:small_camera |

# Related Pages
1. [Aluminum Plate](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Aluminum-Plate)
2. [Cameras](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Cameras)
3. [Monitors](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Monitor)

# External Links
1. [Minecraft Wiki - Glass](https://minecraft.wiki/w/Glass)

# Changes
- 4.8.0
  - Added a new recipe unlock system.
  - Readded lens item to fix spelling error from 'lense' to 'lens'.
  - Updated texture for the lens.
  - Updated tags for some resources
  - Updated some of the crafting recipes to use new tags
- 4.6.0
  - Updated the crafting recipe.
  - Updated the texture.
  - Updated the recipe group.
- 4.5.0
  - Unknown