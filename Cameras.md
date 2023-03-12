# Overview
Cameras are a block that can be linked to monitoring blocks using remote floppy disks and then viewed within a reasonable distance from the monitor.

## Camera types
There are three kinds of cameras all with different view perspectives.
* [Block Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Camera-Block)
* [Ceiling Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Ceiling-Camera)
* [Small Camera](https://github.com/northwesttrees-gaming/CCTV-Craft/wiki/Small-Camera)

## Toggling on/off
Cameras can be turned on and off by snaking and right-clicking on the block.  
Cameras must be on in order to view the camera.  
A red pixel will show when the camera is off, or if it the camera is on a green one will show.

## Remote Floppy use
You can use a remote floppy to store the location of the camera and link it to a monitor.  
Using a remote floppy disk when the camera is off will not store the camera's location.  
Make sure the camera is in the "on" state to copy the camera's location.  
In order to add it to the monitor the monitor must be in the on the state as well.

## Jammers
Jammers that are turned on near cameras will temporarily turn off all cameras around them.  
When the Jammer is turned off or broken the cameras turn back on.

## Camera Range
As of 4.6.0, the camera range has been overhauled. The game rule responsible for setting the distance has been turned into a multiplier that ranges from 1 to 10. When the game rule is set to 1 the maximum camera distance is 320 blocks away. Setting the value to 2 will make the maximum distance 640 blocks. All of the different bars now are automatically calculated to work with this multiplier. See below for exact ranges.

- Bar ranges are the maximum distances for each range.
- Bar 1 always starts with (0) to (Bar 1)
- Bar 2 is (> Bar 1) to  (Bar 2)
- Bar 3 is (> Bar 2) to (Bar 3)
- Bar 4 is (> Bar 3) to (Bar 4)
- Bar 5 is (> Bar 4) to (Bar 5)
- Out of range is (> Bar 5)

| Multiplier | Bar 1 | Bar 2 | Bar 3 | Bar 4 | Bar 5 |
| --- | --- | --- | --- | --- | --- |
| 1 | 64 | 128 | 192 | 256 | 320 |
| 2 | 128 | 256 | 384 | 512 | 620 |
| 3 | 192 | 384 | 576 | 768 | 960 |
| 4 | 256 | 512 | 768 | 1024 | 1280 |
| 5 | 320 | 640 | 960 | 1280 | 1600 |
| 6 | 384 | 768 | 1152 | 1536 | 1920 |
| 7 | 448 | 896 | 1344 | 1792 | 2240 |
| 8 | 512 | 1024 | 1536 | 2048 | 2560 |
| 9 | 576 | 1152 | 1728 | 2304 | 2880 |
| 10 | 640 | 1280 | 1920 | 2560 | 3200 |