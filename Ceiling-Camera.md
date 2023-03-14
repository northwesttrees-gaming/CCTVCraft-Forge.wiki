# Overview
| ![Ceiling Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/blob/main/Wiki/Images/wiki_ceiling_camera.png) |
| --- |
  
** _Please take a look below for known changes to this item and older pages._**  
  
This is a sub-page of the wiki page for [cameras](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Cameras).

### Remote Floppy Disk
When the block is ON you can right-click the camera with a [Remote Floppy Disk](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Remote-Floppy-Disk) to store the position of the camera. This can later be added to a [Monitor](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Monitors) which will allow you to view the camera from a distance.

### Viewing And Controls
All camera blocks are viewed in the spectator mode at a fixed position. Players viewing the camera can zoom in and out cycle to different cameras on the monitor, and even set the display mode to night vision or normal. Also, players can exit the camera view at any time. See [keybinds](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Key-Binds) for more information on the Camera View controls.

### Permissions
Cameras like many other devices use permissions. When the block is added permissions are already configured for the player that placed the block. They will be set to admin and member roles. You can use the [Permission Card](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Permission-Card) to edit the permissions for this block.

### Rotation
You can use a [Screwdriver](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Screwdriver) to rotate the block without breaking the block and ping it down again, this will keep all its variables and settings.

### Naming
You can name the block using a [Name USB](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Name-USB) or while the block is linked to a monitor you can edit the name of the block via the Naming menu using a command.

### Jammers
All camera blocks are affected by signal disruption from Jammer blocks. When the [Jammer](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Jammers) is on near the camera the camera will stop working. If the jammer is broken the default state before the jammer was placed will be set to the camera. When the jammer is turned off the camera will be turned on.

### Remotes
You can use a [Remote](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Remote) to toggle the camera on and off remotely.

## Recipes
### Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 |   | A |   |
| Row 2 | A | A | B |
| Row 3 | C | A | D |

| ID | Name | Tag |
| --- | --- | --- |
| A | [Metal Plate](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Metal-Plate) | cctvcraft:recipe/metal_plate|
| B | [Gold Ingot](https://minecraft.fandom.com/wiki/Gold_Ingot) | cctvcraft:recipe/gold_ingot |
| C | [Lense](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Lense) | cctvcraft:recipe/lense |
| D | [Copper Wire](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Copper-Wire) | cctvcraft:recipe/copper_wire |

### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | cameras |

## Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Block/item | cctvcraft:cameras/ceiling_camera | Mechanics and recipes |
| Block/item | cctvcraft:cameras/ceiling_camera/off | Mechanics and recipes |
| Block/item | cctvcraft:cameras/ceiling_camera/on | Mechanics and recipes |
| Block/item | cctvcraft:cameras | Mechanics and recipes |
| Block/item | cctvcraft:cameras/off | Mechanics and recipes |
| Block/item | cctvcraft:cameras/on | Mechanics and recipes |

## Forge NBT
| Variable Type | Type | Name | Use |
| --- | --- | --- | --- |
| String | Block | State | Sets the blocks on/off state |
| String | Block | Name | Sets the blocks display name |
| String | Block | JammedState | Used to know the jammer block state |
| Logic | Block | IsBlockJammed | Used to know the jammer block state |
| Number | Block | ViewX | Sets the view position for the block |
| Number | Block | ViewY | Sets the view position for the block |
| Number | Block | ViewZ | Sets the view position for the block |
| Number | Block | JammerPosX | Sets the position for the jammer block |
| Number | Block | JammerPosY | Sets the position for the jammer block |
| Number | Block | JammerPosZ | Sets the position for the jammer block |

# Changes
- 4.6.0
  - Added support for screwdrivers
  - Added support for remotes
  - Updated the crafting recipe
  - Updated the recipe group
  - Updated the camera's Name variable to use a lowercase N instead.
- 4.5.0
  - Unknown