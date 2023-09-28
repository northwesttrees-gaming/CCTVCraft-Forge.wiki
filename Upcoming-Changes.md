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

### Changes
- Added drone entity support
- Added drone entity movement controls
- Added drone entity key binds
- Added drone entity avoidance system
- Added drone entity energy system
- Added three new slots to the drone's inventory for upgrades
- Added a new drone entity model for the entity version
- Added a solar panel 'on' block when the solar panel is active.
- Added command for CCTV Craft to handle script for the drone.
- Added a Wooden Battery block
- Added a Wooden Drone Charger
- Added Wooden Solar Panel blocks
- Wooden Drone Charger can send up to 32 FE/t
- Changed the solar panel tags to 'cctvcraft:solar_panel/wooden'
- Changed the drone charger tags to 'cctvcraft:drone_charger/wooden'
- Changed solar panel now outputs random values based on the weather thunder+rain 0~2 rain/thunder 2~4, and clear 4~8 FE/t
- Changed solar panel textures, it now uses the 16x16 image size
- Changed drone charger textures, it now uses the 16x16 image size
- Removed drone block support
- Removed drone charger block
- Removed solar panel block
- Drone energy is now impacted by health, height, weather, and movement speed
- Wooden Battery blocks can send or receive 32 FE points for each tick
- Wooden Battery blocks can store 40,000 FE points

## 4.9.0 | Forge 1.20.1
This will be a simple port from 1.19.4 to 1.20.1