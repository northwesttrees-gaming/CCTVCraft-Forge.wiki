> [!NOTE]
> This page is currently updated to CCTVCraft 4.8.0 and above.

# GUI Texture
| ![Barbed Wire](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/blob/main/Wiki/Images/wiki_barbed_wire.png) |
| --- |
  
# General
Barbed wire is a defence block that can deal damage to any entity that goes through the block. 

### Obtaining
Barbed Wire is crafted from Aluminum Wires.

### Damage
While the entity is going through the block they will deal 1 hear when they are moving in the block. This block can be useful when placed on top of a fence as it will slow down the player or mob from climbing the fence.
- Entities will take damage when they collide inside the block.  
- Entities will only take damage if they move more than 0.003 velocities in any axis direction.  
- Entities will take 2 damage (1 heart) when they move. 

### Pathfinding
This block is seeded by AI pathfinding as a walkable block so they will not have any problem pathfinding to the location on another side.

### Effects
While the entity is going through the block it will slow down like how cobwebs work. Trying to jump out of the block with this effect is nearly impossible without potions or third-party modifications.

# Recipes
## Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 |   | A |   |
| Row 2 | A |   | A |
| Row 3 |   | A |   |

| ID | Name | Tags |
| --- | --- | --- |
| A | Aluminum Wire | forge:wires/aluminum |

### Recipe Group
- Namespace: cctvcraft
- Recipe Group: barbed_wire
- Recipe Category: MISC

# Minecraft Tags
- ``cctvcraft:barbed_wire``
  - Tag Type: Item & Block
  - Uses: Used in recipes mainly.

# Forge NBT
This block does not have Block NBT but it does apply entity NBT to the entity when they collide with the block.
| Variable Type | Type | Name | Use |
| --- | --- | --- | --- |
| Number | Entity | PosX | Used to check position differences |
| Number | Entity | PosY | Used to check position differences |
| Number | Entity | PosZ | Used to check position differences |

# Related Pages
- [Aluminum Wire](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Aluminum-Wire)
- [Chain Fence](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Chain-Fence)
- [Electric Chain Fence](https://github.com/northwesttrees-gaming/CCTVCraft-Forge/wiki/Electric-Chain-Fence)

# Changes
- 4.8.0
  - Fixed an issue where barbed wire was not listed in the item tag.
  - Updated crafting recipe to use Aluminum Wire now.
  - Updated the block's texture again.
- 4.6.0
  - Made items not take damage from the block
  - Changed pathfinding to use "open" like gates or doors.
  - Updated item and block textures
- 4.3.0
  - Added barbed wire.