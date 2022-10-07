# BETA

## 4.4.0 | Forge 1.19.2 | Upcoming Version
* Ported to Minecraft Forge 1.19.2 (planned)

## 4.3.0 | Forge 1.18.2 | Upcoming Version
* Added Drones
* Added CCTV Craft Tools, Items, and Blocks Creative Tabs
* Added Gun projectiles
* Added Bomb projectiles
* Added new blocks "Drone Charging Station, Solar Panel, 16 Drones"
* Added Items "Solar Cell, Metal Plate, Wooden Board, Drone Blade, Metal Wire, and Motor"
* Added recipes for new resource items.
* Added Barbed Wire recipe.
* Added modes to drones "Night Vision, Flashlight"
* Added many key binds to drones
* Added drone actions "Move Block, Break Block, Place Block, Gun, and Bomb"
* Added support to use the Name USB to name drones.
* Added support for permission cards for drones.
* Added tags for new recipes
* Added new recipes
* Added drone inventory screen
* Added key binds for drone slot selection.
* Added key binds to rotate drones left or right.
* Added key binds to move the drone up, down, left, right, forward, and backward.
* Added key binds to increase the drone movement speed up or down.
* Added new overlay for drones when controlling them
* Added new overlay icons for drones
* Cleaned up overlays for the original camera view mode to add support for drones.
* Drones use existing key binds for Modes "M" and exiting camera view "X"
* Drones have a total of 18 storage slots and 6 ammo slots.
* Drones will shut off when energy points reach 0.
* Drones can't fly anywhere other than air blocks.
* Drones docked on top of charging stations will convert FE into energy points for the drone.
* Moved items and blocks from the old creative tab to the new ones.
* Permission Cards now use a block tag for allowed blocks.
* Removed original creative tab.
* Solar Panel Blocks will charge better in clear weather while thundering will lower charge.
* The drone flashlight mode can reach a total of 24 blocks away.
* The drone action "Move Block" will grab blocks in front of the drone and move them.
* Updated recipe group names.
* Updated and added some confirmation messages for blocks and items.
* Fixed issue with the previous camera button when six cameras are stored.
* Fixed an issue with the flashlight crashing the game due to a sync mismatch.
* Fixed an issue where zooming was possible behind the camera in some cases.
* Fixed issue where inventories were cleared.

## 4.2.1 | Forge 1.18.2

* Fixed some message issues with some items and blocks.
* Fixed issues with blocks and right-click events when holding items such as blocks.

## 4.2.0 | Forge 1.18.2

* Ported CCTV Craft to Minecraft Forge 1.18.2

## 4.1.0 | Forge 1.16.5 & 1.17.1

* Added "cctvcraft:recipe/dye/cyan" item tag.
* Added "cctvcraft:recipe/gold_nugget" item tag.
* Added Barbed Wire blocks.
* Added Barbed Wire crafting recipe.
* Added blood overlay.
* Added Camera Name to the camera view overlay.
* Added Chain Fence blocks.
* Added Chain Fence crafting recipe.
* Added crafting resource for cameras called "lense".
* Added crafting resource for floppy disks called "magnetic coated disk".
* Added crafting resource for monitors called "display".
* Added Electric Chain Fence blocks.
* Added Electric Chain Fence crafting recipe.
* Added new camera name to the camera view overlay.
* Added new camera numbers to the camera view overlay.
* Added new range bars to the camera view overlay.
* Added Permission Card for editing camera members and admins.
* Added Permission Card crafting recipe.
* Added Screwdriver crafting recipe.
* Added Screwdriver tool for rotating some blocks.
* Admin permissions are a list of people that can set permissions.
* Camera Names now auto-fill to the monitor when adding a remote floppy disk to the monitor.
* Fences, Electric Fences, and Barbed Wire now have a chain-placed sound when they are rotated.
* If the block has no members anyone can use the block.
* If the block has no admins anyone can set permissions for both admin and members.
* It is now possible to rotate monitors and cameras with the screwdriver.
* It is now possible to set admin and member permissions to cameras and monitors.
* Maximum Camera distance can now be changed using Game Rules!
* Member permissions are a list of people that can use the block.
* Monitors and cameras now have a button sound when turning on/off the blocks.
* Monitors and cameras now have a metal place sound when they are rotated.
* Name USB menu text fields now get and fill the text field with the display name of the Name USB.
* On/Off states for monitors and blocks now use strings.
* Screw drivers now have a sound when the tool breaks.
* Fixed being able to view a camera that is outside of the view distance.
* Fixed major issue with flickering overlays when the camera was outside of rendering distance.
* Fixed Name USB menu not closing when a name has been set.
* Fixed Name USB menu opening when right-clicking on a camera.
* Fixed range icons from not displaying.
* Fixed zoom when switching between cameras.
* Remote Floppy Disks may need to be relinked to cameras if you have downloaded 4.0.0.
* Changes have been made to the linking system to make the system more stable.
* Members support has been added and in the early stages of development for a permission-based system, there may be some bugs still with it.

## 4.0.0 | Forge 1.16.5

* Added Camera Block blocks.
* Added Ceiling Camera blocks.
* Added Small Camera blocks.
* Added Monitor blocks.
* Added both item and block tags for all blocks.
* Added on/off states for all blocks, they can be toggled by Sneaking + Right-clicking the block.
* Cameras do not work if they are in the off state.
* Added Remote Floppy Disk item.
* Added Name USB item.
* Name USB can set names to the camera that will mask the Remote Floppy Disk display name for the camera when linked.
* Remote Floppy Disks can be right-clicked on cameras to store the camera's data and position so that it can be linked to the monitor.
* Remote Floppy Disks can be added to monitors by right-clicking with the item in the main hand on the monitor.
* Added a creative tab for CCTV Craft.
* Added all cameras, monitors, floppy disks, and USBs to the creative tab.
* Added crafting recipes for Naming USB, Remote Floppy Disk, All Cameras, and the Monitor.
* Added a recipe unlocking system so players can unlock recipes once they have an item in their inventories.
* Recipe crafting items now use tags.
* Added key binds for zooming in and out when viewing cameras. The default is "W" for zooming in and "S" for zooming out.
* Added key binds for cycling between cameras when viewing cameras. The default is "A" for the previous and "D" for the next.
* Added key binds for changing mods when viewing cameras. The default is "M".
* Added key binds for exiting camera view mode. The default mode is "X".
* Added based overlay for the camera view mode.
* Added vignette overlay based on the distance of the connected camera.
* Added night vision overlay for when the night-vision mode is active.
* The base overlay is now animated.
* Added Monitor GUI screens (Main Menu, Connections, Naming)
* Added Name USB GUI screen.
* Added support for viewing cameras
* Added support for keeping track of who places blocks using the NBT variable "Owner" and the player's display name.
* Cameras now have view positions.
* Cameras and monitors can now be toggled on/off.
* Camera slots can be named but do not hold any particular use at this point in time.
* Fixed a crash when a monitor exploded when the player was viewing the camera causing the player to not be able to rejoin the world.
* Fixed night vision mode flickering due to a potion duration issue.

## 3.0.0 | Forge 1.14.4 & 1.15.2

This version is not compatible with 1.0.0 
This mod now requires my MMP UUID client mod for permissions!

* Remade the entire mod mechanics.
* Viewing is now through spectator mode.
* Cameras and monitors can now be made private or public.
* You can now link cameras using the remote floppy.
* You can now change permissions with the security floppy.
* You can now remove cameras from monitors using the action floppy
* You can now remove blocks using the action floppy.
* Monitors can now store up to six cameras at a time.
* Cameras and monitors can't be destroyed by survival/adventure players.
* Cameras can be connected to monitors up to 5120 blocks away.
* View mode now has a filter over the screen.
* Filter blur now varies depending on the distance of the camera.
* Cameras that are private can't be viewed by other people but by the owner of them.
* Monitors that are private can't be used by other people but by the owner of them.
* Added support / ported to 1.14.4.

## 1.1.0 | Forge 1.14.4

* Added Vyper Camera 1900 Camera View Overlay
* Texture Silico Cobalt Chip has been re-textured!
* Bug Fix "F5 Bug" due to using the wrong NBT element. (The same issue as the "Camera Pitch Bug")
* Bug Fix Potential exploit from Spectator Now uses adventure with potion effects of invisibility.
* Bug Fix "Variable Names" all variables now use "cctvcraft" before their tag or name so it's more compatible with mods.

## 1.0.0 | Forge 1.14.4

* Added Silico Wireless Receiver (Crafting Item)
* Added Silico Cobalt Chip (Lowest Tier Crafting Item)
* Added Centro Monitor 2000 (Lowest Tier Monitor)
* Added Vyper Camera 1900 (Lowest Tier Camera)
* Added Viewing Mechanics to the camera and support for future cameras and monitors.
* Added Key binds to move the camera and point the direction to view the camera.