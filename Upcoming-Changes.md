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
**Commands:**
  - Added command for CCTV Craft to handle script for the drone.
  
**Drone Block:**
- Removed Drone block support
  
**Drone Entity:**
  - Added Drone Entity support
  - Added Drone Entity movement controls
  - Added Drone Entity key binds
  - Added Drone Entity avoidance system
  - Added Drone Entity energy system
  - Added three new slots to the Drone Entity's inventory for upgrades
  - Added a new Drone Entity model for the entity version
  - Drone Entity energy is now impacted by health, height, weather, and movement speed
  
**Drone Charger:**
  - Removed Drone Charger block
  
**Wooden Drone Charger:**
  - Added Wooden Drone Charger block
  - Changed Drone Charger textures, it now uses the 16x16 image size
  - Changed the Drone Charger tags to 'cctvcraft:drone_charger/wooden'
  - Changed the Drone Charger FE input side to the bottom of the block
  - Drone Entities can now be charged at the Drone Charger
  - Wooden Drone Chargers can send up to 32 VE/t
  - Wooden Drone Chargers can receive up to 32 FE/t
  - Wooden Drone Chargers can store 416 FE 
  
**Solar Panel:**
  - Removed Solar Panel block
  
**Wooden Solar Panel:**
  - Added Wooden Solar Panel blocks
  - Added an 'on' state for the Wooden Solar Panels
  - Changed Solar Panel textures, it now uses the 16x16 image size
  - Changed the Solar Panel tags to 'cctvcraft:solar_panel/wooden'
  - Wooden Solar Panel blocks can now generate 0-2 FE/t when it's raining and thundering
  - Wooden Solar Panel blocks can now generate 2-4 FE/t when it's raining or thundering
  - Wooden Solar Panel blocks can now generate 4-8 FE/t when it's clear
  - Wooden Solar Panel blocks no longer store energy.
  - Wooden Solar Panel blocks no longer receive energy.
  
**Wooden Battery:**
  - Added a Wooden Battery block
  - Wooden Battery blocks can send or receive 32 FE points for each tick
  - Wooden Battery blocks can store 40,000 FE points  

## 4.9.0 | Forge 1.20.1
This will be a simple port from 1.19.4 to 1.20.1