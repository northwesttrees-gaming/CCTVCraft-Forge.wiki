# Overview
### Changelogs
For a complete list of past update changes read this [Wiki Page](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Changelog)
### Work In Progress
This changelog is not set in stone, things may change, and more changes will likely be added as development progresses.  
You can give feedback on the discussions under [feedback](https://github.com/northwesttrees-gaming/CCTV-Craft/discussions/categories/feedback) if you think something might be better.

# BETA
## 4.8.0 | Forge 1.19.4
### NOTES
- Had to roll back workspace to 4.5.0.

### Blocks
- Readded Aluminum Ore, and Sound Blocks.

### Command
- Added CCTVCraft command to help relieve some of the TPS lag.

### Items
- Added items for Aluminum Plates, Aluminum Wire and Copper Plates.
- Readded items for Raw Aluminum, Hand Saw and Copper Wire.
- Removed item for Metal Plate and Metal Wire

### Overlays
- Removed the unused blood overlay.

### Particles
- Removed the unused particles.

### Recipes
- Added crafting recipe for Aluminum Plate, Aluminum Wire, Copper Plate, and Copper Wire.
- Updated crafting recipes for the display

### Tags
- Added biome tag called 'cctvcraft:ores/aluminum' for cross-mod and mod pack support for biome generation.
- Added block tag called 'forge:ores/aluminum'.
- Added function tag for 'minecraft:tick', and 'minecraft:load'.
- Added item tag called 'forge:ingots/aluminum'.
- Added item tag called 'forge:glass/colorless'.
- Added item tag called 'forge:gear/aluminum'.

### Changes
- Aluminum ore is not as common anymore.
- Added config file for ore distribution so mod packs have better control over ore generation.
- The default aluminum ore distribution chance is 10.
- Aluminum ore will be generated in the overworld using the 'cctvcraft:ores/aluminum' tag.
- Recipes are now unlocked using scoreboard objectives and functions for future optimizations.