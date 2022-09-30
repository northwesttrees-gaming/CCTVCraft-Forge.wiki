# Connecting Cameras v4.0

## Camera Range Requirements 
Cameras have a range distance to be viewed within, the range is 2048 blocks away from the [Monitor](https://github.com/cctvcraft/modification/wiki/Monitor) it's being viewed from.
    
Cameras that are out of range will not be possible to connect to and may be skipped over when trying to view them when using the keybinds to cycle cameras. If the out of range camera is in the first slot of the monitors inventory then you will not be able to enter the camera view mode for that monitor block.

## Connection
Cameras can be linked by right clicking on the camera with a remote floppy disk, then going to the monitor with a available camera screen then right clicking on the monitor with the same floppy disk. This will make copy of the [Remote Floppy Disk](https://github.com/cctvcraft/modification/wiki/Remote-Floppy) and add it to the corresponding slot for that display and camera number.
    
## Viewing Cameras
Once you have a camera connected you can connect to the camera via the view button for the monitor, take note that the monitor must be in its on state, this can be done by right-clicking the monitor while sneaking, this will turn on/off the monitor state. Read the monitor page for more information for the options monitors have.

## Filter
There are a few layers of overlays for the camera mode these are filters that display a custom texture over the screen.  
There is 4 base images these cycle on a 10 tick timer to animate the overlay background.    
There is then Vignette overlays which indicate the distance of the camera.  
And then there are mode overlays mainly the night-vision mode that gives a green tint over the screen.

* Vignette Filter Layers
    * **Layer 1:** _0 to 512 Blocks from the monitor._
    * **Layer 2:** _513 to 1024 Blocks from the monitor._
    * **Layer 3:** _1025 to 1536 Blocks from the monitor._
    * **Layer 4:** _1357 to 2048 Blocks from the monitor._
    * **OUT OF RANGE:** _2049 and >_

# Connecting Cameras v3.0

## Camera Range Requirements 
Cameras have range requirements for connection, the range of the camera is based on the camera block and requires to be in a specific range to be able to link and view or it will not be able to connect to the [Monitor](https://github.com/cctvcraft/modification/wiki/Monitor).
    
* **Camera:** _This camera can be used up to 5120 blocks away (320 chunks)._
* **Ceiling Camera:** _This camera can be used up to 5120 blocks away (320 chunks)._
* **Small Camera:** _This camera can be used up to 5120 blocks away (320 chunks)._

## Connection
Cameras can be linked to Monitors in a couple of ways, one way is through [Remote Floppies](https://github.com/cctvcraft/modification/wiki/Remote-Floppy) the other way is through Remote Connection. You can also use the Remote Connections screen to connect to your camera via coordinates. This makes it easier to connect to cameras from a far distance away.    
    
## Permissions for Connecting
Anyone can connect a camera to a monitor they own however if the camera is private then the camera can not be viewed by anyone other than its owner. See the camera page for information on permissions for one of the three types of cameras ([Camera Block](https://github.com/cctvcraft/modification/wiki/Camera), [Ceiling Camera](https://github.com/cctvcraft/modification/wiki/Ceiling-Camera), or [Small Camera](https://github.com/cctvcraft/modification/wiki/Small-Camera)) for more information. Permissions can be changed with the [Security Floppy](https://github.com/cctvcraft/modification/wiki/Security-Floppy) disk.

## Filter
Based on the camera range the camera will have a specific filter that makes visibility harder to see. Every mode has this filter so it will still happen when using Night Vision Mode.

* Filter Layers
    * **Layer 1:** _0 to 160 Blocks from the monitor._
    * **Layer 2:** _161 to 320 Blocks from the monitor._
    * **Layer 3:** _321 to 640 Blocks from the monitor._
    * **Layer 4:** _641 to 1280 Blocks from the monitor._
    * **Layer 5:** _1281 to 2560 Blocks from the monitor._
    * **Layer 6:** _2561 to 5120 Blocks from the monitor._
    * **OUT OF RANGE:** _5121 and >_