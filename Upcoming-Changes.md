# Overview
### Changelogs
For a complete list of past update changes read this [Wiki Page](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Changelog)
### Work In Progress
This changelog is not set in stone, things may change, and more changes will likely be added as development progresses.  
You can give feedback on the discussions under [feedback](https://github.com/northwesttrees-gaming/CCTV-Craft/discussions/categories/feedback) if you think something might be better.

# BETA
## 4.6.0 | Forge 1.19.2
This update focuses on proximity sensors, sound blocks and alarm systems. There is some QOL and bug fixes in this update too. A new system for NBT variables has been added to help manage the variable names. Local variables are also getting an overhaul with prefix names to help with the new NBT name system. Older elements that use NBT will require another update to add them to this system converting procedures takes a lot of time but new blocks, items and entities will all use this new system so it is easier to manage in the future.

* Added Aluminum Ore generation
* Added A way to override sounds from Sound Blocks using the Alarm System.
* Added Support for renaming Alarm Systems and Sound Blocks.
* Added a new variable naming system to help manage NBT names in the future.
* Added better Camera View icons when viewing cameras from monitors
* Added blocks for Aluminum Ore, Sound Block, and Wall and Floor Alarm Systems.
* Added items for Raw Aluminum, Copper Wire, Speaker, Aluminum Ingots and the Hand Saw
* Added recipes for Alarm System, Raw Aluminum, Copper Wire, Sound Blocks, Speaker, and the Hand Saw
* Added tags for Copper Wire, Aluminum Ore, Raw Aluminum, Aluminum Ingot, Speaker, Hand Saw, and Sound Blocks
* Added Copper Wire resourced to replace Redstone Dust in recipes
* Added block name to the message tag for Sound Blocks, Monitors, Cameras, and Jammers
* Added on/off state to the Sound Block
* Added on/off sound to both Jammer blocks
* Added Permission Card support to the Sound Block
* Added a Name USB support to the Sound Block
* Added five Sound block alarm sounds
* Added Sound Block and Alarm System GUIs
* Added Out Of Rage text to monitor's connections page when a camera is out of range
* Added remote support for cameras, monitors, and sound blocks
* Added an easy way to update variables for Sound Blocks and Alarm Systems
* Added distance, pitch and minimum volume control for Alarm System for even more customizability.
* Added the drone name to "Drone View" mode.
* Updated Remote Floppy Disk Forge NBT tags
* Updated the camera's Name variable to use a lowercase N instead.
* Updated several recipes
* Updated several recipe groups for items
* Updated several textures for items and blocks
* Updated the Permission Card and Remote Floppy Disk recipes
* Updated some of the block and item textures
* Removed old recipe unlocking system, this will be replaced using advancements
* Removed fence gate and double fence gate AlternateRotation Forge NBT variable
* Monitors now read the new NBT variables from Remote Floppy Disks
* Capped camera view distance to fix a bug
* Camera view distance now is between 0 and 320 blocks between the monitor and camera
* Max camera distance no longer runs on world tick update, it now runs after the game rule command for it is executed
* Jammers now have proper hitboxes
* Monitors now are toggled on/off without sneaking
* Opening the monitor GUI now requires you to sneak
* Cameras, Monitors, Jammers, Drones, and Sound Blocks now use their localization for the default block name
* Improved the permission card script, not it uses just one tag
* Players using screwdrivers now require admin block permission to rotate the block.
* Made custom model and texture for the Sound Block
* Sound Blocks have an on/off pixel to indicate the state
* Barbed Wire and Electric Fences no longer damage items.
* Barbed Wire is now seen as "open" for pathfinding entities.
* Fixed player in creative mode flying after exiting the camera view mode
* Fixed monitor on/off display message
* Fixed monitor GUI being able to be opened when the monitor was off
* Fixed issue with the fence gates and double fence gates rotating when the block was clicked on the side.