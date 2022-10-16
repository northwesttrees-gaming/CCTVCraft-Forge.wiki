# Overview
Drones are basically moveable cameras.

# Movement and rotation
Drones can be moved and rotated using key binds, rotation of the drone requires the drone to not be moving.

# Modes
Drones also have modes you can use modes by pressing the "M" key to cycle through a couple of modes
* None
* Flashlight
* Night Vision

# Actions
Drones also have actions consisting of the following actions.
* Bombs
* Guns
* Move Block
* Break Block
* Place Block
  
# Jammers
Drones are affected by the jammer block and will turn off if they come near an active jammer.
This will render the drone useless and require you to retrieve the drone.

# Turning on/off
Drones can be turned on or off.
When the drone is off drone does not consume energy.
Also when the drone is off it can not be controlled with the [Drone Controller](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Drone-Controller)
Dones in the off state is available to open the drone inventory through right shift-clicking the drone.

# Permissions and naming
Drones also support custom names using the Name USB.
Also, they support setting permissions through the permission card like other cameras.

# Energy
Drones require energy provided by a [Drone Charger]() block.
The drone must be placed directly on top of the block to start charging.
The overlay when controlling the drone will show a yellow bar, when this bar is full the drone is fully charged.
Drones will turn off when they run out of energy, this will kick the player from controlling the drone.

# Inventory
Drones have two inventory sections, the left side has 18 slots that can be used for building and block breaking.
The 6 slots on the right side are used for drone ammunition (bombs and rounds).
The size slots on the right are used according to the top left to the bottom right slots.
The slots for building can be cycled through to change your selected slot.

## Supported Ammo
- Regular Rounds
- Blindness Rounds
- Poison Rounds
- Flame Rounds
- Explosive Rounds
- Normal Bombs
- Piercing Bombs
- Poison Bombs
- Flame Bombs
- Water Bombs
- Lava Bombs

# Drone Controls
| Key | Use |
| --- | --- |
| W | Move Forward |
| S | Move Backward |
| A | Move Left |
| D | Move Right |
| X | Exit Drone Mode |
| M | Cycle Mode |
| UP | Faster Action Speed |
| END | Previous Inventory SLot |
| HOME | Next Inventory Slot |
| DOWN | Slower Action Speed |
| LEFT | Toggle Action On/Off |
| RIGHT | Cycle Action |
| SPACE | Move Up |
| R-CTRL | Slower Move Speed |
| R-SHIFT | Faster Move Speed |
| L-SHIFT | Move Down |

# Recipes
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 | A | B | A |
| Row 2 | B | C | B |
| Row 3 | A | B | A |

| ID | Name | Tag |
| --- | --- | --- |
| A | Drone Blade | cctvcraft:recipe/drone_blade |
| B | Metal Plate | ctvcraft:recipe/metal_plate |
| C | Dye | cctvcraft:recipe/dye/\<color> |

| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | drone |

# Tags
| Type | Tag |
| --- | --- |
| Block / Item | cctvcraft:drone |
| Block / Item | cctvcraft:drone/off |
| Block / Item | cctvcraft:drone/on |
| Block | cctvcraft:drone/\<color> |
| Block | cctvcraft:drone/\<color>/off |
| Block | cctvcraft:drone/\<color>/on |