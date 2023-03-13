# Overview
| ![Barbed Wire](https://github.com/northwesttrees-gaming/CCTV-Craft/blob/main/Wiki/Images/wiki_barbed_wire.png) |
| --- |
  
**_See below for known changes to this item and older pages._**  
  
Barbed wire is a defence block that can deal damage to any entity that goes through the block. 

### Damage
While the entity is going through the block they will deal 1 hear when they are moving in the block. This block can be useful when placed on top of a fence as it will slow down the player or mob from climbing the fence.
- Entities will take damage when they collide inside the block.  
- Entities will only take damage if they are moving more than 0.003 velocities in any axis direction.  
- Entities will take a total of 2 damage (1 heart) when they move. 

### Pathfinding
This block is seeded by AI pathfinding as a walkable block so they will not have any problem pathfinding to the location on another side.

### Effects
While the entity is going through the block it will slow down like how cobwebs work. With this effect trying to jump out of the block is near impossible without potions or third-party modifications.

## Recipes
### Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 |   | A |   |
| Row 2 | A |   | A |
| Row 3 |   | A |   |

| ID | Name | Tag |
| --- | --- | --- |
| A | Metal Wire | cctvcraft:recipe/metal_wire |

### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | barbed_wire |

## Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Block / Item | cctvcraft:barbed_wire | Used in mechanics and recipes |

## Forge NBT
This block does not have Block NBT but it does apply entity NBT to the entity when they collide with the block.
| Variable Type | Type | Name | Use |
| --- | --- | --- | --- |
| Number | Entity | PosX | Used to check position differences |
| Number | Entity | PosY | Used to check position differences |
| Number | Entity | PosZ | Used to check position differences |

# Notes
- 4.6.0
  - Made items not take damage from the block
  - Changed pathfinding to use "open" like gates or doors.
  - Updated item and block textures
- [4.3.0](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Barbed-Wire/11212d6ff6238a5d911bdf6f28b05b1002c39254)
  - Added barbed wire.