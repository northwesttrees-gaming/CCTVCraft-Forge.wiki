# Overview
Cameras are a block that can be linked to monitoring blocks using remote floppy disks and then viewed within a reasonable distance from the monitor.

## Camera types
There are three kinds of cameras all with different view perspectives.
* [Block Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Camera-Block)
* [Ceiling Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Ceiling-Camera)
* [Small Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Small-Camera)

## Toggling on/off
Right-clicking a camera block will turn the camera on or off. A green light will indicate if the camera is on and a red light indicating if the camera is off.

## Remote Floppy Disks
You can use a [Remote Floppy Disk](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Remote-Floppy-Disk) when right-clicking on a camera that is "ON" to save the position of the camera. Once this is done you can turn on a [Monitor](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Monitors) and right-click the monitor with the saved camera position, this should update the monitor's screen to include an image. If there are already six images on the screen the monitor's slots are full and you will need a new monitor to add the floppy disk to. Once the floppy disk is in the camera's inventory you can access the monitor's GUI and press the view button to view the camera.

## Permissions
Using a [Permission Card](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Permission-Card) You can edit the permission for players that can use the camera. Keep in mind that in order to use the Permission Card on the camera you must be an Admin of the device.

## Signal Jammers
[Jammers](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Jammers) that are turned on affect cameras in their area. Jammers will turn cameras off when a jammer is turned on. When the jammer is turned off the cameras turn back on. If the jammer is broken then the camera will return to its original state before the jammer was used. When jammers are blocking the camera's signal the connections tab in the monitor will add a tag to the camera jammed.

## Camera Numbers
When viewing a camera you will see a red number on the top right position of the screen. This number lists the camera you are viewing from the monitor. The name of the camera will also be displayed on the top right of the screen. If there are any errors such as the camera being out of range this will show below the camera's name. You can change the camera you are viewing by pressing "A" and "D" to go between the cameras installed on the monitor.

| Key Bind | Use |
| --- | --- |
| A | Previous camera |
| D | Next camera |

| Camera Nuber | Inventory Slot |
| --- | --- |
| Off | N/A |
| 1 | Slot 0 |
| 2 | Slot 1 |
| 3 | Slot 2 |
| 4 | Slot 3 |
| 5 | Slot 4 | 
| 6 | Slot 5 |

## Modes
Night vision mode is one of the features for cameras when your viewing cameras. You can press "M" to turn on or off night vision for the camera.

| Key Bind | Use |
| --- | --- |
| M | Toggle night vision on/off |

## Zooming
You can also zoom in when viewing a camera. Pressing "W" will set the view position of the player forward a few blocks. Pressing "S" will zoom back out. Keep in mind that if there is something obstructing the camera from moving the entity forward the zoom will not function. The cyan bars when viewing the camera indicate the zoom level.

| Key Bind | Use |
| --- | --- |
| W | Zoom in |
| S | Zoom out |

| Zoom Bar | Level |
| --- | --- |
| 0 | Level 0 (Default) |
| 1 | Level 1 |
| 2 | Level 2 |
| 3 | Level 3 |
| 4 | Level 4 |
| 5 | Level 5 |

## Camera Distance
As of 4.6.0 camera distance has been capped at 320 blocks. This was in order to fix an issue with them not displaying properly. Each camera distance increases by 64 blocks or 4 chunks. The coordinate with the highest distance is the distance used. When viewing the camera you will see green bars that indicate the distance of the camera.

| Distance Bars | To | From |
| --- | --- | --- |
| 5 | 0 | 63 |
| 4 | 64 | 127 |
| 3 | 128 | 191 |
| 2 | 192 | 255 |
| 1 | 256 | 320 |
| 0 | < 0 | > 320 |