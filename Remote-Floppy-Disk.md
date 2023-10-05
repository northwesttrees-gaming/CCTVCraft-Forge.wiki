# Overview
| ![Remote Floppy Disk](https://github.com/northwesttrees-gaming/CCTV-Craft/blob/main/Wiki/Images/wiki_remote_floppy_disk.png) |
| --- |
  
**_See below for known changes to this item and older pages._**
  
The Remote Floppy Disk is an item that stores the position of the camera for later use in the monitor.  
Monitors use this item to read the position of the camera for connecting to the camera.

## Saving Devices
- The device must be in its "ON" state if it has the option to be turned on or off.
- Right-clicking on a camera, while it's on, will copy the position of the camera.

### Saving Supported
- [Camera Block](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Camera-Block)
- [Ceiling Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Ceiling-Camera)
- [Small Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Small-Camera)

## Using With Devices
- The device must be in its "On State" if it has the option to be turned on or off.
- Right-click on a monitor will add the Remote Floppy Disk to the monitor's inventory.
### Loading Supported
- [Monitor](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Monitors)

## Recipe
### Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 | A | C | A |
| Row 2 | A | B | A |
| Row 3 | A | A | A |

| ID | Name | Tag |
| --- | --- | --- |
| A | [Green Dye](https://minecraft.fandom.com/wiki/Dye) | forge:dyes/green |
| B | [Magnetic Coated Disk](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Magnetic-Coated-Disk) | cctvcraft:recipe/magnetic_coated_disk |
| C | [Metal Plate](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Metal-Plate) | cctvcraft:recipe/metal_plate |

### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | remote_floppy_disk |

## Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Item | cctvcraft:tools/remote_floppy_disk | mechanics and recipes |

## Forge NBT
| Type | NBT Name | Use |
| --- | --- | --- |
| String | name | Stores the block's name |
| Number | posX | Stores the block's X position |
| Number | posY | Stores the block's Y position |
| Number | posZ | Stores the block's Z position |

# Changes
- 4.8.0
  - Updated tags for some resources
  - Updated some of the crafting recipes to use new tags
- 4.6.0
  - Updated the texture
  - Updated the recipe group
  - Updated Forge NBT tags by removing the Camera in the name.
  - Monitors now get the new forge variable tags from the item.
- [4.5.0](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Remote-Floppy-Disk/6196de30c95bf4a6ccb73e6f2fa0c869e57c8c8c)
  - Unknown