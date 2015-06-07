These are manuals for older 1.x versions, provided for archive purpose only.  
For the latest manual go here: [[Orca]]  

[skip to videos](#videos)

The written manual here is for version 1.1 specifically. It can be still useful for 1.2 and 1.3, just be aware there was a number of changes made in order to make it work with both grids and arcs. 

For v1.2 and v1.3 there are video tutorials that cover 90% of functionality:  
general tutorial: http://youtu.be/y4wsSWVYdYk  
scale editing: http://youtu.be/jvoNrqSKrSs

For v1.3 you can also use these as a reference:
  
![module](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/module.jpg)
![arcs](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/arcs.jpg)
![grid main layout](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/grid_main.jpg)
![grid scale edit mode](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/grid_scale.jpg)

# Orca v1.1 manual

Orca is an alternate firmware designed to run on the monome white whale module using a monome arc as a controller. It supports both arc4 and arc2.

**WARNING**: before you try it make sure to update your white whale with the original firmware. This will help to eliminate any issues that are not Orca specific.

In a nutshell, Orca is a polyrhythmic probabilistic CV and trigger generator. It generates 2 CVs and 4 triggers (all synced to the clock) based on an algorithm that can be controlled with the arc encoders. While you could use the CV outputs to control anything you want Orca is specifically designed to generate 2 complimentary melody lines, so you could use CV A for the main lead and CV B for the bass part, for instance.

**Here is how the CVs and triggers generated**. Imagine 4 step sequencers, all running at different divisions of the main clock. Each sequencer can only have 2 values - on and off, and they constantly flip between the two. Each ring on the arc displays a sequencer track, with the "on" steps indicated by lit LEDs. The brightest LED shows the current step. Since it's impossible to evenly split 64 LEDs into some of the divisions (say, clock/5) Orca will continue redrawing the sequence as it moves forward. To make it less distracting the redrawing point is always on the opposite side of the current step, and gets dimmer the further away it is.

These 4 sequencers are responsible for choosing which notes are output on CV A and B. As mentioned above, each can be "on" or "off". "Off" value is always 0. "On" value is different for each sequencer, going left to right it's 1, 2, 4 and 8. To determine which note gets output simply add all 4 values for the current step.

Example: say, sequencer 1 and 3 are off, and 2 and 4 are on. This gives us a total value of 0+2+0+8=10. This is the number of the note it will use from a preselected scale - each scale has 16 predefined notes and the 4 sequencers can produce 16 different numbers (from 0 to 15).

In practical terms you probably won't need to remember any of this - you can simply play with different divisions until you get something you like, the one thing to remember - ring #1 will produce smallest changes and ring #4 biggest.

**To make things more interesting** what actually happens is that CV A and CV B might not use all of the sequencers. This is controlled by the encoder #4 - it selects one of the pre-defined 16 mixing settings (1 means that sequencer is included when calculating the note):

**CV A CV B**  
0111 1000  
1011 0100  
1101 0010  
1110 0001  
  
0101 1010  
1010 0101  
1001 0110  
0110 1001  
  	
0111 1110  
1110 0111  
1101 1011  
1101 1101  
  
1111 1100  
1111 0110  
1111 0011  
1111 1001

Mixing settings were chosen to provide interesting and useful variations. First 4 settings are for more traditional "lead/bass" set up where CV A is used for lead and CV B is used for bass, and CV B is only affected by one ring. In the first 8 mixing settings each ring affects either CV A or B exclusively. The last 8 mixing settings there is some overlap so both CV A and B can be affected by the same ring, providing interesting variations.

I saved the easiest bit for last - for triggers they are simply produced whenever the corresponding sequencer changes from on to off or vice versa.

First 2 encoders affect the rhythm.

**Encoder #1 selects the phase**, and each sequencer gets shifted by a multiple of that phase. Default value is 0, so nothing is shifted. Now if you change it to 1 the first sequencer still runs without any offset, the second one is shifted by 1, the third one is shifted by 2 and the forth one is shifted by 3. If you set the phase to 2 everything will be shifted by 0/2/4/6, etc etc. This creates interesting variations even when using binary clock divisions.

**Encoder #2 switches between 16 predefined sets of divisions** for the step sequencers. They are arranged in such manner that the last 8 are the reflections of the first 8. This lets you try things where the fastest sequencer has the smallest influence and the slowest sequencer has the biggest influence - or the exact opposite. Phase, however, is always applied in the same order, so when you start combining different phase with different division presets the number of possible combinations is huge.

Here are the predefined division sets:
  
1, 2, 3, 4  
1, 2, 4, 8  
2, 4, 8, 16  
2, 3, 4, 5  
  
2, 3, 5, 7  
2, 3, 5, 8  
3, 5, 7, 9  
3, 6, 9, 12  
  
12, 9, 6, 3  
9, 7, 5, 3  
8, 5, 3, 2  
7, 5, 3, 2  
  
5, 4, 3, 2  
16, 8, 4, 2  
8, 4, 2, 1  
4, 3, 2, 1  
  
**This leaves encoder #3 - this is where you control chance**. Chance can be set between 0 and 32, and at the maximum value there is a 50% chance a step will not be counted. Basically it'll be as if the step sequencer for that step is off. All the triggers are affected by chance, as well as CV A and CV B.

All of the current encoder values can be saved to flash - to do so press and hold the front panel button. Once you 
save it to flash the settings will be automatically loaded next time you turn the module on. You will notice whenever you turn the encoder it will display the current value instead of the step sequencer - it will switch back automatically once the value is settled. While the changes in values are displayed immediately they won't actually affect triggers and CVs until the next clock - this is done to avoid abrupt changes. You can also take a quick look at the current values by pressing the front panel button. The display works different on arc2 - see the section below.

There are 16 predefined scales available. The scale is selected by the module param knob. The scale is not saved in flash memory. Also, unlike the parameters controlled by encoders scale change is not quantized to the clock - you will hear it immediately. Here is the list of scales:

ionian  
dorian  
phrygian  
lydian  
mixolydian  
aeolian  
locrian  
Ukrainian Dorian  
Persian  
Hungarian  
enigmatic  
Phrygian dominant  
Tritone   
Acoustic   
Altered   
Hirajoshi   
  
**Arc2**: Orca will happily work with arc2 with full functionality. The only changes are in how things are controlled and displayed. First of all, you can only see 2 sequencers at any time. Use the front panel button to switch between the sequencers 1&2 and 3&4. For the values all 4 values (phase/divisions/chance/mixing) are controlled by the 2 encoders in a slightly unconventional manner - encoder #1 controls phase when turned clockwise, or divisions when turns CCW. Encoder #2 controls chance CW and mixing CCW. Unfortunately this does mean that if you skip the value you need you will have to go through the whole range again. The good news is you still get full output with 4 triggers and 2 CVs, fully controllable!

Hope you enjoy - would love to see what you do with it, and any feedback and further ideas are very much appreciated.

###videos###  

Tutorial video:   
https://www.youtube.com/watch?v=0_EvQ329MEI  
  
Demo videos:  
https://www.youtube.com/watch?v=upeqYIQH97E  
https://www.youtube.com/watch?v=SPSOnDi9H7M  
https://www.youtube.com/watch?v=Kx04OjNDQ9I  
