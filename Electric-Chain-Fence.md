# Overview
| ![Electric Chain Fence](https://github.com/northwesttrees-gaming/CCTV-Craft/blob/main/Wiki/Images/wiki_electric_chain_fence.png) |
| --- |
  
**_See below for known changes to this item and older pages._**  
  
Chain Fences are a defence block that can be used to keep out entities.

### Damage
When an entity collides with the block it will take some damage from electricity. This makes climbing tall fences deadly.

### Climbing
Chain Fences can be climbed and do no damage when the entity is going over the blocks. Some entities might walk into the fence and start to climb the blocks naturally such as spiders.

### Farming
Because spiders naturally climb walls, it is possible to place the [Barbed Wire](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Barbed-Wire) on the top of the fence so that when they climb to the top of the fence they take damage. This will then over time kill the entity and have drop items. When used in a specific way you could use this for farming resources.

### Defence
Barbed wire can be placed on top of the fence to deal damage to entities that try climbing over the fence.

### Pathfinding
This block is seen by entities as a "Fence" and they will generally not try to pathfind over the block.

## Recipes
### Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 | A |   | A |
| Row 2 | B | A | B |
| Row 3 | A |   | A |

| ID | Name | Tag |
| --- | --- | --- |
| A | [Metal Wire](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Metal-Wire) | cctvcraft:recipe/metal_wire |
| B | [Copper Wire](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Copper-Wire) | cctvcraft:recipe/copper_wire |

### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | chain_fences |

## Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Block/item | cctvcraft:electric_chain_fence | Recipes and some mechanics |

## Forge NBT
- None

# Changes
- 4.6.0
  - Made items not take damage from the fence.
  - Updated the recipe group it now uses "chain_fences"
  - Updated the item and block textures.
  - Recipe now requires Copper Wire for Redstone Dust
- [4.3.0](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Electric-Chain-Fence/8827739b7716930ae11c710a367ff0f046a9126c)
   - Before 4.3.0 Metal Wire was Iron Ingots.