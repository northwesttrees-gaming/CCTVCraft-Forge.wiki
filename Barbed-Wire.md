# Overview
Barbed Wire was added in beta 4.1.0. Barbed wire is a block that can be placed down that connects to other barbed wire blocks.  
The block deals damage to the entity that comes in contact with the block.

# Recipes
> Currently this block is not craftable. This will be fixed in 4.3.0

| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 |  | A |  |
| Row 2 | A |  | A |
| Row 3 |  | A |  |
- A = Metal Wire

### Recipe tags
- A: cctvcraft:recipe/metal_wire

### Recipe namespace
- cctvcraft

### Recipe group
- barbed_wire

# Damage
- Entities will take damage when they collide inside the block.  
- Entities will only take damage if they are moving more than 0.003 velocities in any axis direction.  
- Entities will take a total of 2 damage (1 heart) when they move.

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