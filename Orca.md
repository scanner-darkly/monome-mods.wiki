Note: this manual is for v2. For v1.x please see [[Orca archive]]  

###INTRODUCTION

Orca is, technically speaking, a polyrhythmic non linear note and beat generator. Speaking non technically, Orca can generate long, almost never repeating sequences which can slowly mutate over time on their own. But just as easily it can be used to create shorter grooves which you can alter on the fly and then easily bring back, perfect for live performances.
  
You could use it as a plain boring sequencer too, but it's much more fun to morph your sequences in a way that is not possible with ordinary sequencers.
  
Orca is an alternative firmware designed to run on monome white whale module using either a grid or an arc as a controller. Big shout-out to monome for making their platform open source which made developing Orca not just possible, but easy and fun. And they're nice people too!
  
Some highlights:
  
- can be used with grids as well as arcs, and you can hot swap them at any time without losing a beat
- generates 2 CVs which are primarily intended to be used for pitch - 2 voices can be set to compliment each other in a way that is not easily achieved on other sequencers
- there are also 4 triggers generated with many different options which are great for driving drums
- works equally well left alone or used as a performance tool
- you can start with a simple sequence and very quickly morph it in many different ways
- can be clocked internally or externally
- 16 scales are available with the ability to edit each one
- 16 presets are available which store the entire state including 16 scales, and switching between presets is instantaneous 
- all presets can be stored in flash memory and will be loaded on power up
  
It might be easier to see what's going on in a video - there are specific tutorial videos which are linked in their respective sections, here is the complete playlist if you prefer to watch them in the appropriate order:
  
https://www.youtube.com/playlist?list=PLMZROl1GNSMHJHpEsBsqqDx-G9nn9uAVI
  
If you want to see what Orca would sound like in the context of a track take a look at these:  

https://youtu.be/_SWJ90IlUSo  
https://youtu.be/UHqt6QZfBww  
https://youtu.be/Kx04OjNDQ9I  
  
###FIRMWARE UPDATE

Download the latest Orca release from here: https://github.com/scanner-darkly/monome-mods/releases
  
I strongly suggest trying to upload the official white whale firmware first to make sure you are familiar with the procedure and everything is set up properly. Follow the official instructions located here: http://monome.org/docs/modular/update/
  
Once you are able to upload the official firmware you can try and upload Orca. For Mac I've included flash.command, so just follow the official instructions but run it from the folder where you placed the Orca release. For Windows instead of the commands listed in the official instructions execute this instead:
  
`dfu-programmer at32uc3b0256 erase`  
`dfu-programmer at32uc3b0256 flash D:\Projects\monome\monome-mods\orca\orca.hex --suppress-bootloader-mem`  
`dfu-programmer at32uc3b0256 start`  
  
Once it's uploaded re-power the module and connect a grid or an arc. The following instructions assume you have a grid connected, for arc skip to [this chapter](#arcs). It's still helpful to read on though to understand the concepts behind Orca. Or just turn the encoders and see what happens!
  
###MAIN CONCEPT

Orca (and its predecessor [BinaryArc](https://github.com/scanner-darkly/b-docs/wiki/Binary-Arc)) was inspired by the Blacet Binary Zone module. It's the old modular trick of mixing the outputs of several clock dividers to create a sequencer of sorts. Orca takes this concept much further by letting you control different parameters of the clock dividers to advance it beyond the basic binary structure.

Here is how it works: there are 4 clock dividers, which I will refer to as 'tracks'. Each track runs on a different division of the master clock. They are like step sequencers in that they can be either 'on' or 'off'. Whichever tracks are 'on' on the current step get to decide which note gets played.

There are 16 notes in a scale, so let's number them from 1 to 16. When no tracks are active note #1 is played. Each track has a weight assigned to it. This weight gets added to the note number when the track is 'on'. Here is an example: let's say the four tracks have weights of 1, 2, 4 and 8. Tracks #1 and #3 are currently active. That means that the note number will be 1 (the weight of track #1) + 4 (the weight of track #3). Note #5 will be played as the result.

This simple concept can provide for a surprising number of combinations - and that's even before we add the ability to control different track parameters.  
  
Before we talk about anything else let's make sure you're comfortable navigating the grid layout. No matter which screen you're on the grid is divided into 2 main parts. The top 4 rows stay the same no matter what page you're on. The bottom 4 rows are used for editing whatever page you have currently selected. 
  
The top part is divided into 3 main parts. The 3 columns on the left select one of the 12 modes, with the current mode highlighted so you know where you are. The 2 columns on the right is where you select which tracks are active for CV A and CV B (more info in the [CV](CV-A-|-CV-B) section). The rest is used to display the tracks to make it easier to visualize the effect of changing track parameters. The current step is on the right, 3rd column from the right.
![general layout](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_general.png)  
###TRACK PARAMETERS
  
![scales](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_scales.png)
![settings](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_settings.png)
![randomize](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_randomize.png)
![presets](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_presets.png)
![rotate](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_rotate.png)
![mutate](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_mutate.png)
![global reset](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_globalreset.png)
![module](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_front.png)
![arcs](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/orcav2_arcs.png)

