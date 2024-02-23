# Overview
### Changelogs
For a complete list of past update changes read this [Wiki Page](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Changelog)
### Work In Progress
This changelog is not set in stone, things may change, and more changes will likely be added as development progresses.  
You can give feedback on the discussions under [feedback](https://github.com/northwesttrees-gaming/CCTV-Craft/discussions/categories/feedback) if you think something might be better.

# BETA
## 4.8.0 | Forge 1.19.4
This update overhauls the drone feature in the mod from something grid-based to something dynamic using entities.
The entire system has been redesigned from the ground up. In addition, more features are planned for drones as well.

### Added:
- Added command for CCTV Craft
- Added drone entity
- Added drone entity avoidance system
- Added drone entity dye support
- Added drone entity energy system
- Added drone entity key binds
- Added drone entity movement controls
- Added drone entity support for the wooden drone charger
- Added drone entity upgrade slots
- Added models for drone entities
- Added new advancements
- Added new 16x16 textures for blocks, items and entities
- Added raw tin, tin ingot, tin nugget and Aluminum Battery items
- Added tin armor
- Added wooden drone charger, wooden solar panel, wooden battery, tin ore, deepslate tin ore, tin block and tin cable blocks


### Changes:
- Changed some advancements
- Changed the Solar Panel tags to 'cctvcraft:solar_panel/wooden'
- Changed some element tag names

### Removed:
- Removed drone block support
- Removed drone charger block
- Removed Solar Panel block

### Forge Energy
- Added wooden battery support for receiving 64 FE/t
- Added wooden battery support for sending 64 FE/t
- Added wooden battery support for storing 64,000 FE
- Added wooden drone charger support for receiving 64 FE/t
- Added wooden drone charger support for sending 32 VE/t 'Variable Energy'
- Added wooden drone charger support for storing 640 FE
- Added wooden solar panel support for receiving 64 FE/t
- Added wooden solar panel support for sending 64 FE/t
- Added wooden solar panel support for storing 0 FE

### Notes:
- Command is used for drone script
- Drone entity energy is impacted by health, height, weather, and movement speed
- Changed Drone Charger textures, it now uses the 16x16 image size
- Changed the Drone Charger tags to 'cctvcraft:drone_charger/wooden'
- Changed the Drone Charger FE input side to the bottom of the block
- Added an 'on' state for the Wooden Solar Panels
- Tin Ore will only generate at or above Y level 0 in the overworld
- Tin Ore and Deepslate Tin Ore Generate between Y level -32 and 0

## 4.9.0 | Forge 1.20.1
This will be a simple port from 1.19.4 to 1.20.1