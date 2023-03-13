# Overview
| ![Jammer](https://github.com/northwesttrees-gaming/CCTV-Craft/blob/main/Wiki/Images/wiki_jammer.png) |
| --- |
  
**_See below for known changes to this item and older pages._**
  
Jammers have a short-range signal that can disrupt camera states. When the jammer is off all cameras in the area will not be affected. 

### Range
Jammers affect a cube area of 65, 65, 65, or 32 blocks in radius.

### Breaking 
If the jammer is broken in the on-state cameras will automatically go back to the default state they were in. 

### Turning on/off
Jammers can be turned on/off by right-clicking the block. When the jammer is turned on any camera in the range will turn off. When Jammer were on and turned off cameras will automatically go back to the default state they were in.

### Affected blocks
- [Camera Block](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Camera-Block)
- [Ceiling Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Ceiling-Camera)
- [Small Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Small-Camera)
- [Drones](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Drones)

## Recipes
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 |   | A |   |
| Row 2 | B | C | B |
| Row 3 | B | D | B |

| ID | Name | Tag |
| --- | --- | --- |
| A | [Antenna](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Antenna) | cctvcraft:recipe/antenna |
| B | [Metal Plate](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Metal-Plate) | ctvcraft:recipe/meta_plate |
| C | [Copper Wire](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Copper-Wire) | cctvcraft:recipe/copper_wire |
| D | [Gold Ingot](https://minecraft.fandom.com/wiki/Gold_Ingot) | cctvcraft:recipe/gold_ingot |

### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | jammer |

## Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Block/item | cctvcraft:jammer |  Mechanics and recipes |

## Forge NBT
| Type | Name | Use |
| --- | --- | --- |
| String | State | The state of the block "on" or "off" |

# Changes
- 4.6.0
  - Updated the crafting recipe
  - Jammers now only affect a 32-block radius so a cube of 65 around the block.
- [4.5.0](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Jammers/82086da9d7a2a2e03a9ee09ce28289f3b43ff5fb)
  - Added on/off models with unique textures for the block.
- 4.3.0
  - Added Minecraft tags