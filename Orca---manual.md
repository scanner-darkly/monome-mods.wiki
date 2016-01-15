This is the latest manual for v2.5+. For previous versions see [[Orca v2.4]] and [[Orca v1]].

_work in progress - updating for v2.5 features and consistent terminology._  
_this notice will be removed once it's done._  

###CONTENTS
- [INTRODUCTION](#introduction)
- [UPDATING FIRMWARE](#updating-firmware)
- [CORE CONCEPT](#core-concept)
- [TRACK PARAMETERS](#track-parameters)
- [CV A | CV B](#cv-a--cv-b)
- [SCALES](#scales)
- [TRIGGERS | WEIGHTS](#triggers--weights)
- [MUTATE | RANDOMIZE](#mutate--randomize)
- [PRESETS](#presets)
- [ROTATE SCALE SEQUENCER](#rotate-scale-sequencer)
- [ROTATE WEIGHTS SEQUENCER](#rotate-weights-sequencer)
- [MUTATE SEQUENCER](#mutate-sequencer)
- [GLOBAL RESET](#global-reset)
- [USING ARCS](#using-arcs)
- [TELETYPE INTEGRATION](#teletype-integration)
- [USB STORAGE](#usb-storage)
- [MODULE CONTROLS](#module-controls)
- [TIPS AND TRICKS](#tips-and-tricks)
 
###INTRODUCTION

Orca is an open source alternative firmware for the monome White Whale module. Technically, it's a polyrhythmic CV and trigger generator. But to get a better idea it might be just easier to describe what it's capable of: 
 
- It's great for quickly coming up with 'grooves' (great for acid style tracks!). You can easily manipulate and mutate them, all live, and then come back to the original sequence just as easily. A lot of consideration went into making it very performance oriented and easy to use live.
 
- You could do the opposite - use it as an automatic note generator in your chosen scale that will produce two interrelated (almost never repeating, if needed) sequences, that can slowly mutate over time.
 
- You can also use it as a plain dual sequencer with up to 16 steps. You can define up to 1024 sequences which can be easily assigned to either CV output at any point without stopping the clock. These sequences can be stored in flash memory (or on a USB stick) so you won't lose them when the module is powered down.
 
- There are also 4 triggers or gates generated that are great for triggering drums and/or envelopes.
You can also control which tracks are used for each CV individually, so only those tracks that are currently active will be used to determine the note number for that CV. This makes it easy to generate two different sequences that are complimentary to each other in a way that is not easy to recreate with other sequencers.

It might also be easier to understand what Orca does this way: there are 16 fixed notes in a sequence. The tracks determine how Orca steps through those 16 notes. It's similar to [Make Noise René](http://www.makenoisemusic.com/rene.shtml) module in that regard except that René uses a coordinates system to determine the path to step through.
 
Before we talk about anything else let's make sure you're comfortable navigating the grid layout. It's split into 2 main parts - the top 4 rows stay the same no matter what page you're on, and the bottom 4 rows are used for the currently selected page.

The top part is divided in 3 parts: on the left is where you select a page, with the button for the currently selected page highlighted. On the right is where you [select active tracks for CV A and B](#cv-a--cv-b). The rest is used for visualizing the 4 tracks - pressing here won't have any effect.

Video tutorial: https://www.youtube.com/watch?v=hJNcCkiw8OY

![general layout](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/general25.png)
 
###TRACK PARAMETERS
 
Tracks switch between 'on' and 'off' on different divisions of the incoming clock. Normally all 4 tracks run off the main clock (internal or external) but [using Teletype](#teletype-integration) you can clock them individually too.
 
There are 4 parameters that define when and how a track switches between 'on' and 'off'. The first 4 pages is where you edit these parameters - divisors, phase, resets and chance. Each page displays the selected parameter for all of 4 tracks, with the bottom 4 rows representing the values for the 4 tracks. Simply press to set the value. Pressing the current value resets it to zero for those parameters that can be zero.

The divisor as the name implies divides the incoming clock. It can be set to a value between 1 to 16. Say, we set it to 4 (the first tick is on the right to match how it's visualized on the grid):

`clock: ----------------`  
`track: ¯¯¯¯----¯¯¯¯----`
 
Further variation can be added by using the track phase. Phase shifts the track behind the master clock by the specified amount. Using the example above and setting the phase to 2 (note how the track is now behind - shifted to the left):

`clock: ----------------`  
`track: ¯¯----¯¯¯¯----¯¯`
 
Tracks continue running without resetting (even if you change divisors or phase - Orca will recalculate its current counters to keep everything running smoothly). The 3rd parameter - reset - can be useful for creating variations or locking in shorter sequences. Let's set it to 5:

`clock: ----------------`  
`track: ¯---¯¯---¯¯---¯¯`  
`reset: ^----^----^-----`
 
This allows creating sequences that wouldn't be possible with a simple clock divider. Let's change phase to 3. We get a track that is 'on' for 3 ticks and 'off' for 2:

`clock: ----------------`  
`track: ¯--¯¯¯--¯¯¯--¯¯¯`  
`reset: ^----^----^-----`
 
Last track parameter is chance. It randomly deactivates tracks, higher value making it happen more often. This is a good way to add non destructive variation.
 
What happens if the divisor is greater than the reset? The track will never be 'on' - it just doesn't have the time to reach the 'on' state as it resets before it happens. Some combinations of the parameters might result in these 'dead' tracks and this is where phase comes in handy. Let's set the divisor to 4, phase and reset to zero. This will generate the following sequence:
 
`clock: ----------------`  
`track: ¯¯¯¯----¯¯¯¯----`
 
Now let's change the reset to 3. The sequence becomes:
 
`clock: ----------------`  
`track: ----------------`  
`reset: ^--^--^--^--^---`
 
We've got a dead track. Let's set phase to 1 to 'revive' it:

`clock: ----------------`  
`track: ¯--¯--¯--¯--¯--¯`  
`reset: ^--^--^--^--^---`

Playing with divisors, phase and reset is a great way to try different variations ([which can be automated too](#mutate-sequencer)). Small changes can have drastic results. And since you can set parameters for each track individually this is a very quick and intuitive way to try different polyrhythms. And remember, you can also clock each track individually via [Teletype](#teletype-integration), so you could drive it with something like Zorlon Cannon, Triggerman, Knit Rider etc.
 
Track parameters can also be affected by [mutate | randomize](#mutate--randomize) and [mutate sequencer](#mutate-sequencer) features.
  
Video tutorial: https://www.youtube.com/watch?v=hJNcCkiw8OY
 
###CV A | CV B
![general layout](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/general25.png)
 
The 4 tracks are shared between CV A and B. The 2 rightmost columns in the top 4 rows is where you select which tracks are active for each CV. Simply press to select/deselect a track. If you want a track to always be treated as 'on' (so it always gets counted regardless of what state it's actually in) double press the corresponding button. To remove it just press the button again.
 
You can assign a different scale to each CV - see the following section.
 
###SCALES
![scales](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/scale_selection25.png)

![scales](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/scale_editing25.png)
A 'scale' in Orca's meaning is a set of 16 predefined notes. The 4 tracks decide which note out of the 16 notes in the currently selected scale gets played. There are 16 scales in total, which are included in Orca's presets, so each preset can have its own set of 16 scales.
 
To edit the scales press the button in column 2, row 1 (I will refer to it as the scale mode button). This is also how you select the current scale - press and hold the scale mode button, and the bottom 4 rows will change to display a dot on the bottom and a gradient line in row 6. The dot is your currently selected scale. To choose a different one just press the corresponding button while still holding the scale mode button. The gradient mode represents available scale presets - press any button in that row while holding the scale mode button, and the corresponding scale preset will be loaded into your current scale. The following presets are available:
 
- 1 Ionian
- 2 Dorian
- 3 Phrygian
- 4 Lydian
- 5 Mixolydian
- 6 Aeolian
- 7 Locrian
- 8 Ukrainian Dorian
- 9 Persian
- 10 Hungarian
- 11 Enigmatic
- 12 Phrygian dominant
- 13 Tritone
- 14 Acoustic
- 15 Altered
- 16 Chromatic
 
You can also use the param knob on the module itself to select the current scale. **NEW in 2.4**: user scales are defined per preset. Starting with v2.4 you also have 16 shared user scales - that's the row just above the bottom row. Pressing in this row will copy that scale into your currently selected scale. You can copy your own scale into one of the shared scales by holding the scale mode button, then holding the scale you want to copy, and finally pressing the shared scale you want to copy to. You can also copy the 16 predefined scales into the shared scales the same way.
 
Back to editing - when you're on the scale editing page the bottom 4 rows are divided into the scale 4x4 block on the left and the note editing area on the right. The editing area displays the 4 notes from the currently selected row - simply press anywhere in the scale block to select a different row. The notes are represented vertically in the editing area to give you access to a full octave. The currently selected note for CV A is highlighted in the scale block (as well as the editing area if it's within the currently selected row). This is actually a good way to see how different tracks affect which note gets selected - try changing track parameters and which tracks are active for CV A and you'll see what I mean.
 
Editing notes is easy - simply select a note in the editing area. This gives you 12 different notes, a full octave. You do have more than one octave available though - just press the same note again to rotate through 3 octaves. The notes start with C but the actual tuning will depend on your oscillator settings. The lowest C does correspond to 0 volts. **Note**: this was changed starting with v.2.4 - Orca now supports a 5 octave range, and to switch octaves you press and hold the note and then press the button above or to the right to go octave up, and you press the button below or to the left to go octave down. The old way to rotate through octaves is disabled.
 
You might not want to wait for the sequence to hit your note though, which is why there is a CV preview mode available. To enter it just press the scale mode button again (it will blink while the CV preview mode is active). To exit press the scale mode button again. In CV preview mode all triggers simply follow the master clock, and both CV A and CV B output the currently selected note, and the tracks are ignored. It's much easier to hear which notes are which in this mode - to hear a note just press on it. You can also select the current note by pressing on it in the scale block on the left. Trigger mutes also work when in CV preview mode (it'll disable CV preview when you switch to trigger settings but once you switch back to scale page CV preview will be active again).
 
Scales can also be modified by the [rotate scale sequencer](#rotate-scale-sequencer). When in CV preview mode rotate scale and rotate weights sequencers are temporarily disabled.
 
**BIG UPDATE v2.5**: I will clean up this section once the dust settles, for now I will just describe a major change starting with v2.5 - now you have the ability to choose different scales for CV A and CV B. It should be pretty intuitive for the most part, but some changes were required. You still select a scale by holding the scale mode button and then selecting a scale, but now the rows on the scale selection page are like this:
- scale presets
- shared scales
- currently selected scale for CV A
- currently selected scale for CV B
 
You'll notice that either CV A or B scale is brighter - this is the scale that will be open for editing on the scale edit page. Basically, it always edits the scale that was selected last. Also to make it easier to see which scale you are editing either CV A or CV B will be completely off once you're on the scale edit page, and you can switch between CV A and B by simply pressing on the CV track selection buttons. It really is simpler than the description - just play with it and you should get a hang of it quickly.
 
Another nice thing about this update - in order to make it more useful I also added the ability to copy between user scales (same way as copying into the shared scales, just press and hold the destination scale and then press the source scale). So now you can copy CV A scale to whatever scale CV B uses and then start modifying them. Also, you can now transpose a row of notes (the currently selected row with 4 notes) by a semitone or an octave - simply press anywhere in the row, hold and then press the button above/to the right to transpose a semitone up, or left/below for a semitone down. To go octave up/down press and hold and then press a 2nd button to the right/left/below/above.  So now you can assign different scales to CV A and B, copy one to another and easily transpose one of them!
 
Finally, when you press on a preset scale or a shared scale it will update whatever scale was last selected.
 
**Video tutorial** (please note it's for v2.3 or lower - need to update it...): https://www.youtube.com/watch?v=oOWmvpT-aCc

###TRIGGERS | WEIGHTS
![settings](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/triggers_weights25.png)
Orca generates 4 triggers. By default each trigger follows the corresponding track, but they can be configured to follow any other tracks or a combination of tracks. To configure select the settings page (it's also used for track-weights described below).
 
The left 8 columns on the settings page are used for trigger configuration. Each trigger gets a row where you can select which tracks are used for that trigger and how they are combined. You can also mute each trigger individually.
 
Press the trig/gate button to select between the following trigger/gate types:
- fire a trigger whenever the selected track changes its state from one to another
- fire a trigger whenever the selected track changes its state to 'on'
- a gate that follows the track state (high when the track is on, low when it's off)
 
The 'and/or' switch controls how multiple tracks are combined. By default it's 'or' (button unlit), which for the above trigger types would mean:
- fire a trigger whenever either one of the selected tracks changes its state
- fire a trigger whenever either one of the selected tracks changes to 'on'
- a gate that is high whenever either one of the tracks is 'on'
 
If you select 'and' (the button is lit) it will change to the following:
- fire a trigger only when all of the selected tracks change their state
- fire a trigger only when all of the tracks change to 'on'
- a gate is high only when all of the tracks are 'on'
 
The 'not' button inverses the logic.
 
The track selection area is highlighted when the corresponding track is on. Also, the mute and trig/gate type buttons are highlighted when the corresponding trigger is fired (or when the gate is high).
 
The right 8 columns on the settings page is where you set the track weights. Each row represents the weight assigned to the corresponding track, and the row is highlighted when the track is on.
 
By default Orca assigns binary numbers (1, 2, 4, 8). Depending on the notes changing any number even a little bit can make for interesting variations. This actually works well as a performance tool, so don't see the settings page as something you would just set and forget - it can change the generated notes and triggers dramatically. Track weights can also be affected by the [rotate weights sequencer](#rotate-weights-sequencer).

**Video tutorial**: https://youtu.be/WjQ5IX4DiBE
 
###MUTATE | RANDOMIZE
![randomize](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/mutate_randomize25.png)

Randomize feature allows you to randomize different track parameters. Simply select the randomize mode and press anywhere in the bottom 4 rows.
 
The horizontal position determines the range of possible values between 1 and 16. The higher range will not necessarily provide more interesting or varied values - often the opposite is true. Some combinations of parameters can result in "dead" tracks - this is usually when a track has a divisor that is greater than the track's reset. If this happens Orca will try to come up with a different combination. This means that if you also have a global reset enabled some of the values might be limited to that (as having a divisor greater than the global reset might result in dead track as well). The vertical position determines how many track parameters are changed (1-4) - it will randomly select from the 4 divisors | phase | resets.
 
Scale notes, CV, weight and trigger settings are not changed. If you want something completely random double press the randomize mode button. This will generate a completely random preset where every single parameter is selected randomly. In this particular case Orca will not try and redo "dead" tracks. More often than not the results are not that interesting but might be a good starting point.
 
**Video tutorial**: https://www.youtube.com/watch?v=-O6W1BDFjlg
 
###PRESETS
![presets](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/presets25.png)
**NOTE: **in v2.1 the preset system was completely redone. The following is for v2.1 strictly. If you're on v2 I strongly recommend upgrading - you'll get 4 times as many presets, and you'll be able to use presets with arcs.
 
The entire state, including all of the track parameters, CV and trigger settings, track weights, rotate and mutate sequencers and the global reset - everything can be stored in a preset.
 
There are 8 banks of 8 presets available. To save or load a preset switch to the preset mode by using the preset button.
 
The first 2 rows in the editing area show 8 banks (they look kinda like folders) with the currently selected bank highlighted. The bottom 2 rows show 8 squares representing the 8 presets in the current bank. To switch between presets or banks simply press on the bank or preset you want to switch to. Display will switch immediately while CVs and triggers will get updated at the next clock.

Any changes you make get recorded into the preset, but not permanently until you save everything to flash. You can also switch between different banks and presets without losing your work, when you switch back your changes will be there (it will even remember the currently selected preset for each bank). What if you don't want to save changes? Simply reload the preset or the bank by double pressing it. This will reload it from flash (assuming you stored it previously). This is also important if you're using rotation or mutate features - they will modify certain parameters, and if you store to flash it will store the version that was mutated/rotated. If you don't want that make sure to reload the preset / bank from flash before you store! This might seem like a downside, but the benefit is - whenever you store to flash you store exactly what you're hearing. My advice is - if you created a preset you like simply copy it to another (or copy the whole bank) and then apply rotation / mutate to that - basically, have one preset or bank as your template, and then use another one as your performance one.

To copy a preset press the source and while holding the button press the destination. You can copy to more than one preset at once, just press whichever presets you want to copy to while holding the button on the source preset. Same technique applies to copying banks.

You can also select presets with arcs - the 4th encoder on arc4 or the CW movement on the 2nd encoder on arc2 selects a preset - you can select from all 64 presets available. First presets in each bank are highlighted to make it easier to see where you are.

To store all of the 8 banks in flash memory double press the preset mode button. The sides of the grid will flash to confirm. You can also do this by pressing and holding the front button on the module. Stored presets will be automatically loaded next time you power up the module, and it will remember which bank and preset you were on.
 
**Video tutorial**: https://www.youtube.com/watch?v=-O6W1BDFjlg
 
###ROTATE SCALE SEQUENCER
![rotate](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/rotate25.png)
This one is an interesting one. What you have here is a 16 step sequencer that continues looping through the 16 steps, and on each step you can select a value of -2, -1, 1 or 2 (to remove a value just press on it again). When a step is reached that has a non zero value what happens is - the current scale is shifted up or down by the specified amount (it's wrapped, so when shifting up note #0 will be shifted to note #15).
 
This might sound just like one more parameter to FSU but in reality it sounds really interesting and distinct from every other parameter or variation Orca provides. This is perfect for creating self playing sequences.
 
To see the effect easier just switch to the scale mode - the scale mode button is directly to the left from the rotate scale mode button, so it's easy to remember. When you're not on the rotate scale page and rotation is applied the rotate mode button will blink to remind you it's active. So if your scale all of a sudden shifts while you're trying to edit it see if you have rotation enabled!
 
To remove all steps at once double press the rotate scale mode button.
 
**Video tutorial**: https://youtu.be/9nqQTGpJcEA
 
###ROTATE WEIGHTS SEQUENCER
![rotate](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/rotate25.png)
Rotate weights works similarly to rotate scale - you have a 16 step sequencer where you can select values between -2 and 2, but instead of rotating the scale the active step will rotate the track weights. Since there are only 4 tracks having both -2 and 2 doesn't make sense as they both will have the same result, but I left it like this to make it consistent with rotate scale.
 
Again, to see the effect just press the button to the left from the rotate weights mode button - that's the settings page which will show you the track weights.
 
To remove all steps at once double press the rotate weights mode button.
 
**Video tutorial**: https://youtu.be/9nqQTGpJcEA
 
###MUTATE SEQUENCER
![mutate](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/mutate_seq25.png)
Mutate feature is a 64 step sequencer where each step can be on or off. When a step is on it triggers a mutation, which changes one randomly selected track parameter (divisor | phase | reset) by 1, either up or down.
 
Mutate is another good feature for creating long slowly evolving sequences. Sometimes changes can result in "dead" tracks when a track is constantly off or on. Orca will actually make sure to avoid such changes as much as it can. It'll try up to 40 times, if it still can't mutate it will skip it but will try again next time.
 
To remove all steps double press the mutate mode button.
 
**Video tutorial**: https://youtu.be/9nqQTGpJcEA
 
###GLOBAL RESET
![global reset](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/global_reset25.png)
By default Orca is free running. You can reset individual track counters by using track resets, but you also have the global reset available which can be anywhere between 1 and 64. This is useful if you want to take advantage of the polyrhythmic nature of Orca while still having a repeatable pattern. It's even more interesting when used together with the individual track resets.
 
Global reset will also reset the sequencers for rotate and mutate features.
 
To return to free running mode just press the selected value again. Double pressing the global reset mode button resets all counters to 0.
 
**Video tutorial**: https://youtu.be/9nqQTGpJcEA
 
###USING ARCS
![arcs](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/arcs25.png)
To be added. For now check out the video tutorial: https://youtu.be/kyHGi3n2CK8
 
**CHANGED IN v2.1**: Chance control has been removed and replaced with CV A and B mixing. For arc4 the 4th encoder (or the 2nd encoder using CW movement for arc2) now selects a preset. There are 64 presets in total available (8 banks of 8 presets each, first preset in each bank is highlighted). Not only you can define presets with grids and then switch to arcs to select them, you can also use arcs to modify track parameters and the changes are applied to the currently selected preset - if you switch to a different one and then switch back your changes will be there! And you can store all presets to flash, so you can now use preset system without using a grid. Another change in v2.1 - a single press on the front panel button would show the current values for 1 second on arc4 - now it will switch between showing the tracks and showing the values, so if you prefer to see the current values (very helpful when dealing with presets) you can just see them without the display switching back to tracks.
 
**CHANGED IN v2.5**: Scale selection with the module knob is now disabled. The front panel button is now used to scroll through the pages, for arc 4 it will switch between showing tracks | showing currently selected sets and preset | showing currently selected scales for CV A and B. For arc 2 it will switch between showing tracks 1&2 | tracks 3&4 | scales. The scales page is easy to recognize as it will use inverted brightness. So, basically, instead of selecting a scale for both A and B with the knob you can now select them individually with encoders.
 
###TELETYPE INTEGRATION
 
**IMPORTANT:** you will need to update both Teletype and Orca firmwares (the next official Teletype firmware will include Orca support). You will lose your Teletype scenes (as well as the default ones) and Orca presets, unfortunately, but you can restore the default Teletype scenes by re-uploading the official firmware.
 
If you have your white whale connected to Teletype module you can now control Orca from both grid/arc and Teletype. There are still things you can only do on a grid, but Teletype will let you do stuff you wouldn't be able to achieve by using Orca alone. Please note that you should be able to have 2 white whales connected at the same time, one running the white whale firmware and another one running Orca, and both should work and respond to their respective commands - I haven't tried that yet, but the code was done with such scenario in mind.
 
The main feature that TT integration brings is the ability to individually clock each track, so now you are free to run them on completely independent triggers instead of just having divisions of the master clock. The master clock will still advance all four tracks, so you can use it in addition to individual clocks to create even more complex sequences. If you don't want that simply insert a dummy patch cable into the clock input. The master clock will also be used for the rotate and mutate sequencers and the global length defined using the grid.
 
Another difference - certain changes affect the outputs immediately when done through the Teletype, as opposed to the grid/arc where they are applied at the next master clock. The idea is that when using a controller quantizing to the clock helps avoid abrupt changes to make for a smoother performance, and with Teletype it's more likely to be tightly synced with the rest of a patch. Having said that if you don't want it quantized when performing this is one way to achieve that - connect your Walk or Pressure Points or some other manual gate generator to Teletype and use Orca remote commands.
 
As with normal Orca operation any changes made by the remote commands will get stored if you save to flash. If you don't want that you will need to reload each preset or bank that was changed (double press preset/bank buttons to reload). You can also reload a preset, a complete bank or all 8 banks with the OR.RELOAD command - this is a good candidate for your Initial script so that any changes from the remote commands can be reset by simply reloading the scene.
 
All values are wrapped automatically, unless specified otherwise. For instance, the valid range for OR.PRESET is 1..8 so if you specify 9 it'll simply select preset 0, 10 will select preset 1 etc etc. This allows you to re-use other variables without scaling them. You can even use 0 or negative values, but those are wrapped in the opposite direction: 0 will select preset 2, -1 will select preset 3 etc. This can be used to an interesting effect if you, say, do a loop from a negative number to a positive. So, basically, any value is okay to use, and the ranges specified below are simply to show what the normal range is for that particular command. [actually, looks like there might be a bug in TT where negative values passed to remote commands are wrong, you can still use them but they won't be wrapped as described above, i will investigate]
 
**II OR.CLK [track 1..4]** - advance specified track
**II OR.RST [track 1..4]** - reset specified track
**II OR.GRST [any number]** - reset all tracks (parameter doesn't matter but needs to be provided)
 
**II OR.TRK [track # 1..4]** - select track to be modified by the following commands
**II OR.DIV [value 1..16]** - set the divisor for selected track
**II OR.PHASE [value 0..16]** - set the phase for selected track
**II OR.WGT [value 1..8]** - set the weight for selected track
**II OR.MUTE [0 to unmute, any other value to mute]** - mute | unmute selected trigger
**II OR.SCALE [value 1..16]** - select scale (starting with v2.5 you can select individual scales for CV A and B - just combine them into one number: 105 will select scale 1 for CV A and scale 5 for CV B. don't pad CV A scale with leading 0s!)
 
**II OR.BANK [value 1..8]** - select bank
**II OR.PRESET [value 1..8]** - select preset
**II OR.RELOAD [0 - current preset, 1 - current bank, 2 - all banks]** - reload preset or bank
 
**II OR.ROTS [value -15..15]** - rotate scale by specified amount, positive values rotate up, negative values rotate down
**II OR.ROTW [value -3..3]** - rotate weight by specified amount, positive values rotate up, negative values rotate down
 
**II OR.CVA  [value]** - select tracks for CV A, see note below
**II OR.CVB  [value]** - select tracks for CV B, see note below
For CV selection positive numbers are converted to binary with each bit specifying a track, so, for instance, 12 gets converted to binary 1100 so tracks 1&2 are included and tracks 3&4 are excluded. Negative numbers are actually treated kinda like binary representation, so using the example above you could alternatively specify it as -1100. Negative numbers also give you the ability to specify when a track is constantly on - just use 2 instead of 1, so if you use do II OR.CVA -2001 CVA will be affected by track 4 and will act as if track 1 is always on, and tracks 2&3 will not be used. (note: there seems to be a bug in TT currently with negative numbers, so negative numbers currently won't work).
 
**Video demo**: https://www.youtube.com/watch?v=poFGoD5L_uU
 
###USB STORAGE
 
Starting with v2.4 you can store Orca presets to a USB stick. There are several ways to do so. If you insert a USB stick into the USB port before powering up here is what will happen when you turn it on:
- Orca will load the content of flash memory
- Orca will save it to a file on USB stick
- if there is a file called orca.txt it will load it, otherwise it will use whatever was in flash.
Orca won't start until reading/writing is done which can take 30-60 seconds - it helps to have a USB stick with LED indicating activity.
 
You can also store to a USB stick at any time by inserting it and then pressing and holding the front panel button - this will save to both the flash memory and the USB stick. You can do this at any time. Orca might slow down a bit while it's saving.
 
Orca saves everything - all 64 presets as well as the predefined sets for arc and the 16 shareable scales. USB stick is expected to be FAT32 formatted (same as Teletype). It will store into files named orca_s0.txt all the way up to orca_s9.txt. If you continue saving after that it will just keep overwriting orca_s9.txt, so if you expect to save more often make sure to move your files from USB stick to a hard drive. For loading it will look for a file named orca.txt, so just copy one of the saved files with that name and it will load it.
 
It's also easy to edit it or create your own file as it's a text format which can be edited with a notepad (it doesn't use Windows style line endings, so if it looks like one line try opening it in something like notepad++). The file format is pretty self explanatory:
- all spaces and tabs are ignored, even within words or numbers
- any unrecognized keywords are ignored as well
- the parameter and the value must be separated by a colon
- sets must be separated by commas
- any values below the normal range will be given the smallest possible value (or the largest if above)
- values for parameters like track or gate selection must be padded binary numbers where the digits from the left to the right represent tracks 1-4 (so 1100 means tracks 1&2 are selected, tracks 3&4 are not)
- rotate weights and rotate scales should have 16 comma separated values in the range -2...2
- scales are represented using numbers covering 5 octaves (0..59) where 0 translates into 0V output
- bank and preset parameters simply tell Orca which preset is being described
- you don't have to specify all 64 presets, it will simply update whichever ones are included
- when saving it will always save all 64 presets
 
Here is an example:
 
`orca v2.4`
 
`shared scale  1: 0, 2, 4, 5, 7, 9, 11, 12, 14, 16, 17, 19, 21, 23, 24, 26`
`shared scale  2: 0, 2, 3, 5, 7, 9, 10, 12, 14, 15, 17, 19, 21, 22, 24, 26`
`shared scale  3: 0, 1, 3, 5, 7, 8, 10, 12, 13, 15, 17, 19, 20, 22, 24, 25`
`shared scale  4: 0, 2, 4, 6, 7, 9, 11, 12, 14, 16, 18, 19, 21, 23, 24, 26`
`shared scale  5: 0, 2, 4, 5, 7, 9, 10, 12, 14, 16, 17, 19, 21, 22, 24, 26`
`shared scale  6: 0, 2, 4, 5, 7, 9, 10, 12, 14, 16, 17, 19, 21, 22, 24, 26`
`shared scale  7: 0, 1, 3, 5, 6, 8, 10, 12, 13, 15, 17, 18, 20, 22, 24, 25`
`shared scale  8: 0, 2, 3, 6, 7, 9, 10, 12, 14, 15, 18, 19, 21, 22, 24, 26`
`shared scale  9: 0, 1, 4, 5, 6, 8, 11, 12, 13, 16, 17, 18, 20, 23, 24, 25`
`shared scale 10: 9, 11, 12, 15, 16, 17, 19, 21, 23, 24, 27, 28, 29, 31, 33, 35`
`shared scale 11: 7, 8, 11, 13, 15, 17, 18, 19, 20, 23, 25, 27, 29, 30, 31, 32`
`shared scale 12: 0, 1, 4, 5, 7, 8, 10, 12, 13, 16, 17, 19, 20, 22, 24, 25`
`shared scale 13: 0, 1, 4, 6, 8, 10, 12, 13, 16, 18, 20, 22, 24, 25, 28, 30`
`shared scale 14: 0, 2, 4, 6, 7, 9, 10, 12, 14, 16, 18, 19, 21, 22, 24, 26`
`shared scale 15: 0, 1, 3, 4, 6, 8, 10, 12, 13, 15, 16, 18, 20, 22, 24, 25`
`shared scale 16: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15`
 
`arc div sets  1: 1, 2, 3, 4`
`arc div sets  2: 1, 2, 4, 8`
`arc div sets  3: 2, 4, 8, 16`
`arc div sets  4: 2, 3, 4, 5`
`arc div sets  5: 2, 3, 5, 7`
`arc div sets  6: 2, 3, 5, 8`
`arc div sets  7: 3, 5, 7, 9`
`arc div sets  8: 3, 6, 9, 12`
`arc div sets  9: 12, 9, 6, 3`
`arc div sets 10: 9, 7, 5, 3`
`arc div sets 11: 8, 5, 3, 2`
`arc div sets 12: 7, 5, 3, 2`
`arc div sets 13: 5, 4, 3, 2`
`arc div sets 14: 16, 8, 4, 2`
`arc div sets 15: 8, 4, 2, 1`
`arc div sets 16: 4, 3, 2, 1`
 
`arc phase sets  1: 0, 0, 0, 0`
`arc phase sets  2: 0, 1, 2, 3`
`arc phase sets  3: 1, 2, 3, 4`
`arc phase sets  4: 2, 3, 4, 5`
`arc phase sets  5: 0, 2, 4, 8`
`arc phase sets  6: 0, 3, 6, 9`
`arc phase sets  7: 0, 1, 3, 5`
`arc phase sets  8: 0, 2, 3, 5`
`arc phase sets  9: 5, 3, 2, 0`
`arc phase sets 10: 5, 3, 1, 0`
`arc phase sets 11: 9, 6, 3, 0`
`arc phase sets 12: 8, 4, 2, 0`
`arc phase sets 13: 5, 4, 3, 2`
`arc phase sets 14: 4, 3, 2, 1`
`arc phase sets 15: 3, 2, 1, 0`
`arc phase sets 16: 1, 1, 1, 1`
 
`arc cv sets  1: 0111, 1000`
`arc cv sets  2: 1011, 0100`
`arc cv sets  3: 1101, 0010`
`arc cv sets  4: 1110, 0001`
`arc cv sets  5: 0101, 1010`
`arc cv sets  6: 1010, 0101`
`arc cv sets  7: 1001, 0110`
`arc cv sets  8: 0110, 1001`
`arc cv sets  9: 0111, 1110`
`arc cv sets 10: 1110, 0111`
`arc cv sets 11: 1101, 1011`
`arc cv sets 12: 1011, 1101`
`arc cv sets 13: 1111, 1100`
`arc cv sets 14: 1111, 0110`
`arc cv sets 15: 1111, 0011`
`arc cv sets 16: 1111, 1001`
 
`current bank: 1`
`bank: 1`
`    current preset: 1`
`    preset: 1`
`        arc div set: 16`
`        arc phase set: 10`
`        arc cv set: 16`
`        div: 1, 2, 3, 4`
`        phase: 1, 2, 3, 4`
`        reset: 1, 2, 3, 4`
`        chance: 1, 2, 3, 4`
`        weight: 1, 2, 3, 4`
`        gate type: 0, 0, 0, 0`
`        gate muted: 0, 0, 0, 0`
`        gate and/or: 0, 0, 0, 0`
`        gate not: 0, 0, 0, 0`
`        gate tracks: 1000, 0100, 0010, 0001`
`        selected scale A: 1`
`        selected scale B: 1`
`        scale  1: 12, 13, 26, 15, 13, 14, 15, 16, 14, 27, 28, 17, 15, 16, 17, 18`
`        scale  2: 0, 2, 3, 5, 7, 9, 10, 12, 14, 15, 17, 19, 21, 22, 24, 26`
`        scale  3: 0, 1, 3, 5, 7, 8, 10, 12, 13, 15, 17, 19, 20, 22, 24, 25`
`        scale  4: 0, 2, 4, 6, 7, 9, 11, 12, 14, 16, 18, 19, 21, 23, 24, 26`
`        scale  5: 0, 2, 4, 5, 7, 9, 10, 12, 14, 16, 17, 19, 21, 22, 24, 26`
`        scale  6: 0, 2, 4, 5, 7, 9, 10, 12, 14, 16, 17, 19, 21, 22, 24, 26`
`        scale  7: 0, 1, 3, 5, 6, 8, 10, 12, 13, 15, 17, 18, 20, 22, 24, 25`
`        scale  8: 0, 2, 3, 6, 7, 9, 10, 12, 14, 15, 18, 19, 21, 22, 24, 26`
`        scale  9: 0, 1, 4, 5, 6, 8, 11, 12, 13, 16, 17, 18, 20, 23, 24, 25`
`        scale 10: 9, 11, 12, 15, 16, 17, 19, 21, 23, 24, 27, 28, 29, 31, 33, 35`
`        scale 11: 7, 8, 11, 13, 15, 17, 18, 19, 20, 23, 25, 27, 29, 30, 31, 32`
`        scale 12: 0, 1, 4, 5, 7, 8, 10, 12, 13, 16, 17, 19, 20, 22, 24, 25`
`        scale 13: 0, 1, 4, 6, 8, 10, 12, 13, 16, 18, 20, 22, 24, 25, 28, 30`
`        scale 14: 0, 2, 4, 6, 7, 9, 10, 12, 14, 16, 18, 19, 21, 22, 24, 26`
`        scale 15: 0, 1, 3, 4, 6, 8, 10, 12, 13, 15, 16, 18, 20, 22, 24, 25`
`        scale 16: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15`
`        tracks for CV A: 1000`
`        tracks for CV B: 0100`
`        on for CV A: 0000`
`        on for CV B: 0000`
`        rotate scale: 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0`
`        rotate weights: 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0`
`        mutate: 00000000, 00000000, 00000000, 00000000, 00000000, 00000000, 00000000, 00000000`
`        global reset: 1  `
 
###MODULE CONTROLS
![module](https://github.com/scanner-darkly/monome-mods/blob/master/orca/docs/module25.png)
 
The front panel button does different things depending on how it's pressed.

Single press:
- on arc2 it switches between

switches the display between tracks 1&2 and 3&4
- on arc4 shows the currently selected arc presets for divisors / phase / CVA&B and chance
- on grid will show current counter values - to return just select any other page



 
 
  It's worth noting that the front panel button shares the same function for both grids and arcs when:
- pressed and held - will save to flash memory
- double pressed - will remove resets and mutations and reset counters to 0
 
But a single press has different functions for different devices:
 
**UPDATED in v2.5**: the knob scale selection is now disabled, and there is an additional page for scale selection when you press the front button while using arc:
- on arc2 it switches between tracks 1&2, 3&4 and scales
- on arc4 it switches between tracks, currently selected sets and scales
 
###TIPS AND TRICKS
 
**Linear sequencer**
 
You can use Orca as a basic linear sequencer with up to 16 steps. This could also be a good starting point before you start mutating the sequence.
- clear the rotate and mutate sequencers by double pressing their page buttons
- open [Triggers | Weights page](#triggers--weights) and set track weights to 1, 2, 4 and 8, starting from the top
- set divisors to 1, 2, 4 and 8 as well
- set phase, reset and chance for each track to 0
- select all 4 tracks for whatever CV you are using
- that's it! now Orca should step through the scale notes consecutively
- you can use the global reset to specify the number of steps
- remember, you can assign different scales for CV A and B, so you can have 2 different sequences
 
..more will be added 
