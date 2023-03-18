# Overview
| ![Double Chain Fence Gate](https://github.com/northwesttrees-gaming/CCTV-Craft/blob/main/Wiki/Images/wiki_double_chain_fence_gate.png) |
| --- |
  
** _Please take a look below for known changes to this item and older pages._**  
  
Double Chain Fences Gates are defence blocks that can keep out entities. They connect to [Chain Fences](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Chain-Fence) and [Electric Chain Fences](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Electric-Chain-Fence). These are actually two blocks that open and close at the same time.

### Climbing
When the gate is closed you can climb the fence gate.

### Pathfinding
When the gate is closed entities see this block as a "Fence" and they will generally not try to pathfind over the block. When the gate is open entities will treat the block as "Open" for pathfinding.

## Recipes
### Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 | A | B | A |
| Row 2 | A | B | A |
| Row 3 | A | B | A |

| ID | Name | Tag |
| --- | --- | --- |
| A | [Metal Plate](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Metal-Plate) | cctvcraft:recipe/metal_plate |
| B | [Metal Wire](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Metal-Wire) | cctvcraft:recipe/metal_wire |


### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | chain_fences_gates |

## Minecraft Tags
| Type | Tag | Use |
| --- | --- | --- |
| Block/item | cctvcraft:double_chain_fence_gate | Recipes and some mechanics |
| Block | cctvcraft:double_chain_fence_gate/bottom | Mainly mechanics |
| Block | cctvcraft:double_chain_fence_gate/top | Mainly mechanics |

## Forge NBT
| Variable Type | Type | Name | Use |
| --- | --- | --- | --- |
| Logic | Block | isPlaced | Helps with the placement of the block. |
| Logic | Block | beingUsed | This is toggled before and after the blocks are replaced |

# Changes
- 4.6.0
  - Added isPlaced Forge NBT variable
  - Added beingUsed| Forge NBT variable
  - Updated the crafting recipe
  - Updated the block and item textures
  - Updated the recipe group.
  - Removed AlternateRotation Forge NBT variable
  - Fixed issue with the fence rotating when the block was clicked on the side.
- 4.5.0
   - Before 4.6.0 Metal Wire was Iron Nuggets.
   - Before 4.6.0 Metal Plates were Iron Ingots.