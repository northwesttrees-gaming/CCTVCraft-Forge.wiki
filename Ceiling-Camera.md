> [!NOTE]
> This page is currently updated to CCTVCraft 4.8.0 and above.  
> This is a sub-page of the wiki page for [cameras](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Cameras).

# GUI Texture
| ![Ceiling Camera](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/blob/main/Wiki/Images/wiki_ceiling_camera.png) |
| --- |

# General
## Remote Floppy Disk
When the block is ON you can right-click the camera with a Remote Floppy Disk to store the position of the camera. This can later be added to a Monitor which will allow you to view the camera from a distance.

## Viewing And Controls
All camera blocks are viewed in the spectator mode at a fixed position. Players viewing the camera can zoom in and out cycle to different cameras on the monitor and even set the display mode to night vision or normal. Also, players can exit the camera view at any time. Read the keybinds page for more information on the Camera View controls.

## Permissions
Cameras like many other devices use permissions. When the block is added permissions are already configured for the player that placed the block. They will be set to admin and member roles. You can use the Permission Card to edit the permissions for this block.

## Rotation
You can use a Screwdriver to rotate the block without breaking the block and ping it down again, this will keep all its variables and settings.

## Naming
You can name the block using a Name USB or while the block is linked to a monitor you can edit the name of the block via the Naming menu using a command.

## Jammers
All camera blocks are affected by signal disruption from Jammer blocks. When the Jammer is on near the camera the camera will stop working. If the jammer is broken the default state before the jammer was placed will be set to the camera. When the jammer is turned off the camera will be turned on.

## Remotes
You can use a Remote to toggle the camera on and off remotely.

# Properties
- Tool: Pickaxe
- Harvest level: IRON or better
- Drops: Itself
- Hardness: 5
- Resistance: 15
- Map colour: White, (Quartz)
- Piston: Block
- Pathfinding: Blocked
- Ticks: true, (1)
- Tile entity: true

# Recipes
## Crafting recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 |   | A |   |
| Row 2 | A | A | B |
| Row 3 | C | A | D |

| ID | Name | Tag |
| --- | --- | --- |
| A | Aluminum Plate | forge:plates/aluminum |
| B | Gold Ingot | forge:ingots/gold |
| C | Lens | cctvcraft:resources/lens |
| D | Copper Wire | forge:wires/copper |

### Recipe Information
- **Recipe namespace:** cctvcraft
- **Recipe registry name:** ceiling_camera_crafting
- **Recipe group name:** cameras
- **Recipe book category:** MISC
- **Is shapeless:** false

### Recipe Unlocks
The recipe will unlock when the player has done the following:
1. Craft CCTVCraft Lens

# Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Block/item | cctvcraft:cameras/ceiling_camera | Mechanics and recipes |
| Block/item | cctvcraft:cameras/ceiling_camera/off | Mechanics and recipes |
| Block/item | cctvcraft:cameras/ceiling_camera/on | Mechanics and recipes |
| Block/item | cctvcraft:cameras | Mechanics and recipes |
| Block/item | cctvcraft:cameras/off | Mechanics and recipes |
| Block/item | cctvcraft:cameras/on | Mechanics and recipes |

# Forge NBT
| Variable Type | Type | Name | Use |
| --- | --- | --- | --- |
| String | Block | State | Sets the blocks on/off state |
| String | Block | name | Sets the blocks display name |
| String | Block | JammedState | Used to know the jammer block state |
| Logic | Block | IsBlockJammed | Used to know the jammer block state |
| Number | Block | ViewX | Sets the view position for the block |
| Number | Block | ViewY | Sets the view position for the block |
| Number | Block | ViewZ | Sets the view position for the block |
| Number | Block | JammerPosX | Sets the position for the jammer block |
| Number | Block | JammerPosY | Sets the position for the jammer block |
| Number | Block | JammerPosZ | Sets the position for the jammer block |

# Scoreboard
As of 4.8.0, this item recipe is unlocked using scoreboards and objectives.  
Before 4.8.0 recipes were unlocked using procedures.
> [!IMPORTANT]
> This still needs to be implemented.  

### Used Objectives
These objectives are used in the unlocking of the item's recipe.
These objectives are used to unlock other item's recipes.
| Name | Type | Score | Source | For |
| --- | --- | --- | --- | --- |
| cctvcraftRecipe10 | Crafting | 1 or higher | cctvcraft:lens | cctvcraft:ceiling_camera |

### Objectives
These objectives are used to unlock other item's recipes.
| Name | Type | Score | Source | For |
| --- | --- | --- | --- | --- |
| | | | | |

# Related Pages
1. [Aluminum Plate](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Aluminum-Plate)
2. [Copper Wire](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Copper-Wire)
3. [Jammer](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Jammers)
4. [Keybinds](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Key-Binds)
5. [Lens](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Lens)
6. [Monitor](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Monitors)
7. [Name USB](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Name-USB)
8. [Permission Card](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Permission-Card)
9. [Remote](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Remote)
10. [Remote Floppy Disk](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Remote-Floppy-Disk)
11. [Screwdriver](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Screwdriver)

# External Links
1. [Minecraft Wiki - Gold Ingot](https://minecraft.wiki/w/Gold_Ingot)

# Changes
- 4.8.0
  - Added a new recipe unlock system.
  - Updated tags for some resources
  - Updated some of the crafting recipes to use new tags
- 4.6.0
  - Added support for screwdrivers
  - Added support for remotes
  - Updated the crafting recipe
  - Updated the recipe group
  - Updated the camera's Name variable to use a lowercase N instead.
- 4.5.0
  - Unknown