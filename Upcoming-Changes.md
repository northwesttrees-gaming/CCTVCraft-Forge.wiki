# Overview
### Changelogs
For a complete list of past update changes read this [Wiki Page](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Changelog)
### Work In Progress
This changelog is not set in stone, things may change, and more changes will likely be added as development progresses.  
You can give feedback on the discussions under [feedback](https://github.com/northwesttrees-gaming/CCTV-Craft/discussions/categories/feedback) if you think something might be better.

# RELEASE
## 4.8.0 | Forge 1.19.4
### CHANGES DONE
- Had to roll back workspace to 4.5.0.
- Added Aluminum Helmet, Chestplate, Leggings, and Boots.
- Added Aluminum Axe, Fishing Rod, Hoe, Pickaxe, Shovel, and Sword.
- Added CCTVCraft command to help relieve some of the TPS lag.
- Added config file for ore distribution so mod packs have better control over ore generation.
- Added items for Aluminum Nuggets, Aluminum Plates, Aluminum Wire and Copper Plates.
- Added jammer support for drone blocks.
- Added blockstate support for Solar Panels and Monitors.
- Readded lens item to fix spelling error from 'lense' to 'lens'.
- Readded some blocks and items from 4.7.0.
- Reworked Aluminum Ore generation.
- Reworked recipe unlocking system using scoreboard objectives.
- Reworked recipe tags for the recipes so they use as many forge tags as possible.
- Removed item for Metal Plate and Metal Wire.
- Removed the unused particles.
- Removed the unused blood overlay.
- Removed all monitor on block versions.
- Removed both Solar Panels blocks and replaced them with one single block to support the new blockstates.
- Optimized the drone flashlight script.
- Fixed an issue with monitor renaming system which could lead to a crash.
- Fixed an issue with the double gate not breaking the opposite block.
- Fixed issue with double gate breaking.
- Fixed issue with double gate rotating when clicked on the side.
- Fixed issue with drone move action for left and right replacing blocks in some cases.
- Fixed issue with drone not being affected by jammer blocks.
- Fixed issue with drone overlay being under the CCTV line overlay.
- Fixed issue with drone overlay of HUD not being in the top left corner, it should now snap to the top left corner.
- Fixed issue with drone view not being at the home position when the drone returns home.
- Fixed issue with drones not returning home after using the drone controller home command.
- Fixed issue with drones moving themselves when going backwards and using the move action.
- Fixed issue with movement for drones.
- Fixed issues with piercing, flame, water, and lava bombs not working as they should have.

### Notes
- Some blocks will require to be replaced. Breaking the block will drop a new version of the block. This is in place to allow players to replace their tech before the next release. Keep in mind that this will only take effect for 4.8.0 and 4.9.0 before the older blocks are removed.
- Blocks that are affected by these mechanics are Solar Panels, and All Monitor on blocks.
- More blocks may be affected later on as I progress with this update.
- Breaking the block will always drop the new block and any inventory contents they have.
- Monitors can be turned to the off state which the registry should remain in place leaving the block intact when porting.

### Tasks Done
- Tested all drone ammo.
- Tested all drone modes 'night vision and flashlights'.
- Tested all drone controller commands with a drone.

### WORK IN PROGRESS
- Testing drones and resolving issues.
- Retest drone movement controls.
- All drone actions need to be tested.
- Added action for rotating blocks.

## 4.9.0 | Forge 1.20.1
> To be done still
- Ported the mod from 4.8.0 forge 1.19.4 to forge 1.20.1