# Overview
Barbed Wire was added in beta 4.1.0. Barbed wire is a block that can be placed down that connects to other barbed wire blocks. The block deals damage to the entity that comes in contact with the block.

# Damage
- Entities will take damage when they collide inside the block.  
- Entities will only take damage if they are moving more than 0.003 velocities in any axis direction.  
- Entities will take a total of 2 damage (1 heart) when they move.

# Recipes
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 |  | A |  |
| Row 2 | A |  | A |
| Row 3 |  | A |  |

| ID | Name | Tag |
| --- | --- | --- |
| A | Metal Wire | cctvcraft:recipe/metal_wire |

| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | barbed_wire |

# Properties
- Rotation: Player-side S/W/N/E
- Transparency type: Cutout
- Water logging: true
- Hardness: 10
- Resistance: 25
- Can Wal though the block: true
- Tool to break: Pickaxe
- Tool harvest level: Iron
- Requires tool: true
- Sound: Chain
- Drop: it's self
- Creative tab: CCTV Craft
- Tickrate: 1
- Map color: Iron
- Piston Reaction: Block
- Ai Pathfinding: Blocked
- Tile entity: true
- Generation: none

# Tags
| Type | Tag |
| --- | --- |
| Block / Item | cctvcraft:barbed_wire |

# Notes
- Barbed wire did not have a recipe until version 4.3.0.