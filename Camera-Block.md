# Overview
This is a sub-page of the wiki page for [cameras](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Cameras).

### Remote Floppy Disk
When the block is ON you can right-click the camera with a [Remote Floppy Disk]() to store the position of the camera. This can later be added to a [Monitor]() which will allow you to view the camera from a distance.

### Viewing And Controls
All camera blocks are viewed in the spectator mode at a fixed position. Players viewing the camera can zoom in and out cycle to different cameras on the monitor, and even set the display mode to night vision or normal. Also, players can exit the camera view at any time. See [keybinds]() for more information on the Camera View controls.

### Permissions
Cameras like many other devices use permissions. When the block is added permissions are already configured for the player that placed the block. They will be set to admin and member roles. You can use the [Permission Card]() to edit the permissions for this block.

### Rotation
You can use a [Screwdriver]() to rotate the block without breaking the block and ping it down again, this will keep all its variables and settings.

### Naming
You can name the block using a [Name USB]() or while the block is linked to a monitor you can edit the name of the block via the Naming menu using a command.

### Jammers
All camera blocks are affected by signal disruption from Jammer blocks. When the [Jammer]() is on near the camera the camera will stop working. If the jammer is broken the default state before the jammer was placed will be set to the camera. When the jammer is turned off the camera will be turned on.

### Remotes
You can use a [Remote]() to toggle the camera on and off remotely.

## Recipes
### Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 | A | A | A |
| Row 2 | A | B | A |
| Row 3 | C | D | C |

| ID | Name | Tag |
| --- | --- | --- |
| A | Iron Ingot | cctvcraft:recipe/iron_ingot |
| B | Lense | cctvcraft:recipe/lense |
| C | Redstone Dust | cctvcraft:recipe/redstone_dust |
| D | Gold Ingot | cctvcraft:recipe/gold_ingot |

### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | cameras |

## Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Block/item | cctvcraft:cameras/camera_block | Mechanics and recipes |
| Block/item | cctvcraft:cameras/camera_block/off | Mechanics and recipes |
| Block/item | cctvcraft:cameras/camera_block/on | Mechanics and recipes |
| Block/item | cctvcraft:cameras | Mechanics and recipes |
| Block/item | cctvcraft:cameras/off | Mechanics and recipes |
| Block/item | cctvcraft:cameras/on | Mechanics and recipes |

## Forge NBT
| Type | Tag | Use |
| --- | --- | --- |
# Changes
- 4.6.0
  - Added support for screwdrivers
  - Added support for remotes
  - Updated the crafting recipe
  - Updated the recipe group