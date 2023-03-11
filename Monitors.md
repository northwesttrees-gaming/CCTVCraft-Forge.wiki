# Overview
| ![Monitor](https://github.com/northwesttrees-gaming/CCTV-Craft/blob/main/Wiki/Images/wiki_monitor.png) |
| --- |
  
**_See below for known changes to this item and older pages._**

The monitor is used for viewing cameras. 
You can add Remote Floppy Disks to the monitor with stored camera locations to view them from afar. 
Cameras and the monitor must be turned on to view the cameras.

## Rotation
You can use a [Screwdriver](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Screwdriver) to rotate the block without removing it. This will rotate the block along its allowed rotation sides without changing its Forge NBT variables or editing its slot items.

## Turning On/Off
To turn the block on or off, while sneaking, right-click the monitor to toggle the block's state.  
Jammers can turn off cameras automatically when they are on.  

* As of 4.5.0, the state of the camera can be seen on the monitor under the connection screen of the monitor.  
* As of 4.6.0, monitors will no longer require you to sneak to turn on or off the block.

## Inventory
The monitor has a total of six slots for [Remote Floppy Disk](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Remote-Floppy-Disk).  
You can use the remote floppy disk on [cameras](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Cameras). by right-clicking them without sneaking to copy the position and data.  
Once you have done that simply right-click on the monitor without sneaking to add the remote floppy disk to the monitor.  
Right-clicking on the monitor holding a remote floppy disk while sneaking will remove the highest number slot remote floppy disk. The monitor will update the screen to show a new image based on how many slots are being used.  

* As of 4.6.0, monitors require you to sneak to open the user interface.

## GUI
The monitor has three menus.
- Main Menu
- Connections
- Naming
  
Each screen will give you all the options for the different screens.
- Main Menu - View Main Menu
- Connections - View Connections Menu
- Naming - View Naming Menu
- View - Enter Camera View
  
### Main menu
This menu has just the basic options but also displays green/red lights based on the number of connections to cameras the monitor has.

### Connections menu
This menu can be configured using the naming menu and some text commands.  
At the moment the camera names don't hold any real use other than a reference.  
Green/red lights will indicate what connections you have green being linked and red being not linked.

### Naming menu
You can change the name of the cameras and monitor from the Name screen of the GUI.   
As of release 4.5.0, it is possible to rename cameras and monitors from the GUI name menu.

| Command | Use |
| --- | --- |
| /name monitor \<name\> | Renames the monitor |
| /name camera1 \<name\> | Will rename camera 1 if it's connected |
| /name camera2 \<name\> | Will rename camera 2 if it's connected |
| /name camera3 \<name\> | Will rename camera 3 if it's connected |
| /name camera4 \<name\> | Will rename camera 4 if it's connected |
| /name camera5 \<name\> | Will rename camera 5 if it's connected |
| /name camera6 \<name\> | Will rename camera 6 if it's connected |

## Key binds
### Camera View
| Default Key | Use |
| --- | --- |
| W | Zoom in |
| S | Zoom out |
| A | Previous camera |
| D | Next camera |
| M | Camera mode |
| X | Exit camera view |

### Camera modes
At the moment there is only a night vision mode for camera views.  
You can toggle this mod using the key bind M.

## Recipes
### Crafting Recipe
| Crafting Table | Column 1 | Column 2 | Column 3 | 
| --- | --- | --- | --- | 
| Row 1 | A | A | A |
| Row 2 | B | C | D |
| Row 3 | A | A | A |

| ID | Name | Tag |
| --- | --- | --- |
| A | Iron Ingot | cctvcraft:recipe/iron_ingot |
| B | Display | cctvcraft:recipe/display |
| C | Redstone Dust | cctvcraft:recipe/redstone_dust |
| D | Gold Ingot | cctvcraft:recipe/gold_ingot |

### Recipe Group
| Information | Value |
| --- | --- |
| Namespace | cctvcraft |
| Recipe Group | monitor |

## Tags
| Type | Tag |
| --- | --- |
| Block / Item | cctvcraft:monitors/monitor |
| Block / Item | cctvcraft:monitors/monitor/off |
| Block / Item | cctvcraft:monitors/monitor/on |
| Block / Item | cctvcraft:monitors |
| Block / Item | cctvcraft:monitors/off |
| Block / Item | cctvcraft:monitors/on |

# Changes
- 4.5.0
  - Added custom buttons to the monitor screens
  - The monitor connection tab now shows camera tags eg. Jammed, On, or Off
  - Monitor lights now indicate if the camera is on or off
  - Monitor switches now indicate if the floppy slot is full or not
  - Compacted models for monitors
  - Fixed the monitor screen name text
  - Fixed the monitor screen connection text
  - Fixed camera zoom for North, East, South-East and North-East directions
  - Fixed monitor GUI lights not unblinking when the camera is missing
- [4.4.0](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Monitors/d1cb20455c66917edb5023186b0a466a4a200832) and prior
  - Unknown